---
title: "A Kubernetes Alert Fires: A Systematic Troubleshooting Guide"
date: 2026-12-30 10:20:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, troubleshooting, sre, observability, incident-response, devops]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: Triage & Change Correlation](#section-1-triage--change-correlation)
  - [1.1 Alert & Triage: Understand the Impact](#11-alert--triage-understand-the-impact)
    - [Example](#example)
  - [1.2 Recent Changes: Check Deployments & Configuration](#12-recent-changes-check-deployments--configuration)
    - [Example](#example-1)
- [Section 2: Observability & Workload Diagnostics](#section-2-observability--workload-diagnostics)
  - [2.1 Observability: Metrics, Logs & Traces](#21-observability-metrics-logs--traces)
    - [Example](#example-2)
  - [2.2 Workloads: Pods, Probes & Resources](#22-workloads-pods-probes--resources)
    - [Example](#example-3)
- [Section 3: Infrastructure & External Dependencies](#section-3-infrastructure--external-dependencies)
  - [3.1 Cluster & Network: Nodes, DNS & Services](#31-cluster--network-nodes-dns--services)
    - [Example](#example-4)
  - [3.2 Dependencies: Databases, Caches & APIs](#32-dependencies-databases-caches--apis)
    - [Example](#example-5)
- [Section 4: Mitigation, Recovery & Learning](#section-4-mitigation-recovery--learning)
  - [4.1 Mitigate: Roll Back, Fail Over or Scale](#41-mitigate-roll-back-fail-over-or-scale)
    - [Example](#example-6)
  - [4.2 Validate Recovery: Confirm System Health](#42-validate-recovery-confirm-system-health)
    - [Example](#example-7)
  - [4.3 RCA & Postmortem: Learn and Prevent Recurrence](#43-rca--postmortem-learn-and-prevent-recurrence)
    - [Example](#example-8)

---

## Section 1: Triage & Change Correlation

*Resist the instinct to restart pods immediately. Start by defining the blast radius and checking what changed.*

### 1.1 Alert & Triage: Understand the Impact

When a production alert fires, jumping straight into `kubectl delete pod` can destroy forensic evidence and mask the real cause. Effective triage establishes *who* is impacted, *how severely*, and *which service* is failing.

- **Prevents panic fixes:** Focuses effort on user-facing impact rather than noisy secondary alerts.
- **Preserves evidence:** Keeps failing pod state intact for root-cause investigation.
- **Guides escalation:** Tells you immediately whether the issue is a minor degradation or a P1 outage.

#### Example

Respond calmly when a `HighErrorRate5xx` alert fires for the checkout service:

1. **Identify Scope:** Check whether errors affect all regions/customers or only one namespace or endpoint.
2. **Declare Severity:** Classify the incident (e.g., SEV-2 if checkout latency spikes, SEV-1 if all payments fail).
3. **Notify Stakeholders:** Post a brief status update in the incident channel with the start time and current impact.
4. **Pause Blind Restarts:** Instruct the team not to delete failing pods until logs and events are captured.

### 1.2 Recent Changes: Check Deployments & Configuration

In production Kubernetes clusters, the majority of sudden outages follow a recent deployment, ConfigMap edit, Secret rotation, or cluster upgrade. Checking change history first often cuts Mean Time to Resolution (MTTR) in half.

- **Fast correlation:** Matches the exact alert timestamp against rollout timestamps.
- **Catches silent drift:** Surfaces manual `kubectl edit` changes or updated Helm values.
- **Simplifies decisions:** Makes rollback an informed choice instead of a guess.

#### Example

Correlate an error spike against recent cluster activity:

1. **Check Rollout History:** Run `kubectl rollout history deployment/checkout-api -n prod`.
2. **Inspect Revision Details:** Compare the latest image tag and environment variables against the previous stable revision.
3. **Review CI/CD & GitOps:** Check recent merges in GitHub Actions or sync events in Argo CD within the last 60 minutes.
4. **Check Config Changes:** Inspect `ConfigMap` and `Secret` timestamps with `kubectl get cm,secret -n prod --sort-by=.metadata.creationTimestamp`.

---

## Section 2: Observability & Workload Diagnostics

*Use telemetry to narrow down where requests are failing, then inspect Kubernetes workload health.*

### 2.1 Observability: Metrics, Logs & Traces

Metrics tell you *that* something is broken, logs tell you *what* happened inside a container, and distributed traces show *where* the request stalled across microservices.

- **Rapid isolation:** Distinguishes application exceptions from infrastructure saturation.
- **No guesswork:** Pinpoints exact error messages, stack traces, and slow downstream spans.
- **Cross-service clarity:** Connects frontend timeouts to the specific backend pod causing them.

#### Example

Investigate a sudden spike in `502 Bad Gateway` and `504 Gateway Timeout` errors:

1. **Check Golden Signals:** Open Grafana and compare request rate, error rate, duration (latency), and saturation (CPU/memory) before and after the alert.
2. **Filter Logs:** Query centralized logs (e.g., Loki/ELK) for `level=error` or `timeout` in the `checkout-api` service.
3. **Inspect Previous Container Logs:** For restarted pods, run `kubectl logs <pod-name> --previous -n prod` to read the crash reason.
4. **Follow a Trace:** Open a slow request in Jaeger/Tempo to identify which microservice span consumed the timeout budget.

### 2.2 Workloads: Pods, Probes & Resources

Once you know which service is misbehaving, inspect the Kubernetes objects running it. Misconfigured readiness/liveness probes, missing Secrets, and tight memory limits (`OOMKilled`) are among the most common workload failures.

- **Exposes scheduling issues:** Immediately flags `Pending`, `ImagePullBackOff`, or `CrashLoopBackOff` states.
- **Detects resource throttling:** Reveals CPU throttling and memory limits triggering kills.
- **Catches probe loops:** Identifies aggressive liveness probes that restart healthy-but-slow pods.

#### Example

Diagnose a pod stuck in `CrashLoopBackOff` in production:

1. **List Pod Status:** Run `kubectl get pods -n prod -o wide` to check readiness, restarts, and assigned nodes.
2. **Inspect Pod Events:** Run `kubectl describe pod <pod-name> -n prod` and read the `Events` section at the bottom.
3. **Check Exit Code:** Look for `Last State: Terminated` with `Reason: OOMKilled` (`Exit Code 137`) or application crash (`Exit Code 1`).
4. **Verify Live Usage:** Run `kubectl top pod -n prod` to compare real CPU and memory consumption against configured `requests` and `limits`.

---

## Section 3: Infrastructure & External Dependencies

*When pods look healthy individually, look outward at nodes, cluster networking, DNS, and external services.*

### 3.1 Cluster & Network: Nodes, DNS & Services

A healthy application container cannot serve traffic if its underlying node is under disk pressure, CoreDNS fails to resolve names, or a `Service` selector stops matching pod labels.

- **Separates app from platform:** Proves whether the issue is inside your code or the cluster fabric.
- **Resolves silent routing failures:** Catches mismatched selectors, endpoints, and NetworkPolicies.
- **Spots node exhaustion:** Identifies `DiskPressure`, `MemoryPressure`, or `NotReady` worker nodes.

#### Example

Verify cluster health and internal service routing when requests fail with connection errors:

1. **Check Node Status:** Run `kubectl get nodes` and `kubectl describe node <node-name>` for `Conditions` warnings.
2. **Confirm Service Endpoints:** Run `kubectl get endpoints checkout-api -n prod` to verify active pod IPs are registered.
3. **Test Internal DNS:** Launch a temporary debug pod and run `nslookup checkout-api.prod.svc.cluster.local` to validate CoreDNS resolution.
4. **Inspect Ingress/Policies:** Check `NetworkPolicy` and Ingress rules to ensure traffic is not blocked on the target port.

### 3.2 Dependencies: Databases, Caches & APIs

Kubernetes workloads rarely operate in isolation. Connection pool exhaustion on PostgreSQL, Redis eviction storms, or a third-party payment API outage will make healthy pods fail health checks.

- **Prevents false restarts:** Stops teams from restarting stateless pods when the database is the bottleneck.
- **Pinpoints upstream failures:** Confirms whether latency originates outside the cluster.
- **Protects recovery:** Avoids overwhelming a struggling database with restart-induced connection spikes.

#### Example

Diagnose elevated API latency when pods show low CPU and zero restarts:

1. **Test Reachability:** From a pod in the same namespace, test TCP connectivity to the database or cache port.
2. **Check Database Metrics:** Inspect active connections, lock waits, slow queries, and CPU utilization on PostgreSQL/RDS.
3. **Check Cache Health:** Verify Redis hit rates, memory usage, and eviction counts.
4. **Check External Status:** Confirm third-party APIs (Stripe, Auth0, etc.) are not reporting degraded status or returning `429 Rate Limit` responses.

---

## Section 4: Mitigation, Recovery & Learning

*Restore service safely first, confirm recovery with real metrics, and capture the lessons permanently.*

### 4.1 Mitigate: Roll Back, Fail Over or Scale

During an active incident, the goal is restoring service reliability as safely and quickly as possible—not shipping a rushed code fix to production.

- **Restores SLA fast:** Prioritizes known-good stability over live debugging.
- **Matches fix to cause:** Applies rollback for bad releases, scaling for traffic spikes, or failover for regional outages.
- **Minimizes risk:** Reduces the chance of introducing a second bug mid-incident.

#### Example

Apply the right mitigation based on your confirmed findings:

1. **Roll Back Bad Release:** Run `kubectl rollout undo deployment/checkout-api -n prod` if a recent deployment introduced the bug.
2. **Scale for Saturation:** Run `kubectl scale deployment/checkout-api --replicas=10 -n prod` if healthy pods are simply overwhelmed by traffic.
3. **Drain Unhealthy Node:** Run `kubectl cordon <node>` and `kubectl drain <node> --ignore-daemonsets` if a single node is faulty.
4. **Fail Over Traffic:** Shift traffic to a healthy region or enable a feature flag to degrade non-critical features gracefully.

### 4.2 Validate Recovery: Confirm System Health

Running a rollback command does not mean the incident is over. You must verify that error rates return to baseline, latency stabilizes, and user journeys succeed end-to-end.

- **Prevents premature closure:** Catches secondary issues like stale caches or stuck queues.
- **Builds confidence:** Proves mitigation actually resolved the user-facing symptom.
- **Clean handoff:** Documents the exact recovery timestamp for SLA reporting.

#### Example

Confirm full recovery before declaring the incident resolved:

1. **Watch Rollout Status:** Run `kubectl rollout status deployment/checkout-api -n prod` until all pods report `Ready`.
2. **Verify Metrics:** Confirm 5xx error rates, p95 latency, and pod restart counts stay flat at baseline for at least 10–15 minutes.
3. **Run Smoke Test:** Execute a synthetic check or real test transaction against the affected endpoint.
4. **Close Incident Channel:** Post a resolution summary with the root cause, mitigation applied, and exact recovery time.

### 4.3 RCA & Postmortem: Learn and Prevent Recurrence

Fixing the incident is only half the job. Understanding *why* it happened—and what systemic gap allowed it to reach production—turns every outage into long-term reliability.

- **Eliminates repeat outages:** Translates incident findings into concrete engineering tickets.
- **Blameless culture:** Focuses on improving tooling, guardrails, and alerts instead of blaming individuals.
- **Sharper monitoring:** Tunes noisy or missing alerts so the next issue is caught earlier.

#### Example

Run a structured blameless postmortem within 48 hours of resolution:

1. **Build Timeline:** Record when the change shipped, when the alert fired, what checks ran, and when recovery completed.
2. **Identify Root Cause (5 Whys):** Trace beyond the symptom (e.g., `OOMKilled`) to the underlying gap (e.g., missing load test and unbounded cache size).
3. **Create Action Items:** Assign owners and due dates for preventative fixes—such as right-sizing memory limits, adding canary rollouts, or improving readiness probes.
4. **Update Runbooks:** Add the exact diagnostic commands that worked into your team's Kubernetes runbook for the next on-call engineer.
{% endraw %}
