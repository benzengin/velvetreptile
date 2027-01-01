---
title: "Kubernetes Troubleshooting: 12 Errors, What to Run & What to Check"
date: 2027-01-01 07:23:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, troubleshooting, sre, kubectl, interview-prep, devops]
toc: true
---
{% raw %}
## Table of Contents

* [Section 1: Container & Startup Failures](#section-1-container--startup-failures)

  * [1.1 CrashLoopBackOff](#11-crashloopbackoff)

    * [Example](#example)

  * [1.2 ImagePullBackOff](#12-imagepullbackoff)

    * [Example](#example-1)

  * [1.3 CreateContainerConfigError](#13-createcontainerconfigerror)

    * [Example](#example-2)

* [Section 2: Scheduling, Memory & Readiness Issues](#section-2-scheduling-memory--readiness-issues)

  * [2.1 Pending](#21-pending)

    * [Example](#example-3)

  * [2.2 OOMKilled (Exit 137)](#22-oomkilled-exit-137)

    * [Example](#example-4)

  * [2.3 Running but Not Ready](#23-running-but-not-ready)

    * [Example](#example-5)

* [Section 3: Networking, DNS & Ingress Failures](#section-3-networking-dns--ingress-failures)

  * [3.1 Service Has No Endpoints](#31-service-has-no-endpoints)

    * [Example](#example-6)

  * [3.2 Ingress 503 / 404](#32-ingress-503--404)

    * [Example](#example-7)

  * [3.3 DNS Lookup Fails](#33-dns-lookup-fails)

    * [Example](#example-8)

* [Section 4: Node Pressure & Rollout Stalls](#section-4-node-pressure--rollout-stalls)

  * [4.1 Node NotReady](#41-node-notready)

    * [Example](#example-9)

  * [4.2 Evicted](#42-evicted)

    * [Example](#example-10)

  * [4.3 Rollout Stuck](#43-rollout-stuck)

    * [Example](#example-11)

## Section 1: Container & Startup Failures

*Diagnosing why containers fail to start, pull, or initialize—always following the `Status -> Events -> Logs` order with `-n <namespace>`.*

### 1.1 CrashLoopBackOff

A **CrashLoopBackOff** means the container starts, exits, and is repeatedly restarted by kubelet with an increasing backoff delay. It rarely points to a Kubernetes bug—usually an application exception, missing config, or failing probe.

* **Fast root-cause capture:** `--previous` reveals the stack trace from the container that just died.

* **Probe visibility:** `describe` shows whether a liveness probe killed a healthy-but-slow app.

* **Interview readiness:** Demonstrates disciplined triage before guessing at restarts.

#### Example

Investigate a backend Pod stuck in `CrashLoopBackOff`:

1. **Read Previous Logs:** Run `kubectl logs <pod> --previous -n <namespace>` to capture the crash output.

2. **Inspect Events:** Run `kubectl describe pod <pod> -n <namespace>` and check exit codes and probe failures.

3. **Verify Config:** Confirm required environment variables and startup commands are valid.

4. **Fix & Re-Deploy:** Patch the bug or probe threshold in Git and confirm restarts stop.

### 1.2 ImagePullBackOff

**ImagePullBackOff** occurs when kubelet cannot download the container image from the registry. Common culprits are typos in the image name/tag, private registry auth failures, or network egress blocks.

* **Stops bad rollouts early:** Surfaces registry and tag mismatches before pods run.

* **Verifies credentials:** Confirms `imagePullSecrets` or node IAM permissions exist.

* **Prevents tag drift:** Encourages immutable tags over unverified `:latest` pushes.

#### Example

Resolve an image pull failure on a private deployment:

1. **Inspect Pull Error:** Run `kubectl describe pod <pod> -n <namespace>` and read the exact registry error in `Events`.

2. **Check Secrets:** Run `kubectl get secrets -n <namespace>` to verify the registry pull secret is present.

3. **Validate Tag:** Confirm the image repository and tag actually exist in the registry.

4. **Re-Apply:** Update the Deployment manifest with the verified image URI and watch the Pod transition to `Running`.

### 1.3 CreateContainerConfigError

**CreateContainerConfigError** means Kubernetes cannot assemble the container's runtime environment before starting it—typically due to a missing `ConfigMap`, missing `Secret`, or wrong key name.

* **Instant config audit:** Pinpoints broken references without touching application code.

* **Safer GitOps syncs:** Catches partial manifest applies across namespaces.

* **Clearer handoffs:** Prevents silent env-var omissions in production.

#### Example

Fix a Pod blocked by a missing secret key:

1. **Describe Pod:** Run `kubectl describe pod <pod> -n <namespace>` to see which `ConfigMap` or `Secret` key is missing.

2. **List Config Objects:** Run `kubectl get configmap,secret -n <namespace>` to verify object names.

3. **Create or Fix Key:** Add the missing key or align the `envFrom` / `secretKeyRef` reference in your manifest.

4. **Confirm Startup:** Watch `kubectl get pods -n <namespace>` until the Pod moves past `CreateContainerConfigError`.

## Section 2: Scheduling, Memory & Readiness Issues

*Tracking down pods that cannot find a node, exceed RAM limits, or stay hidden behind failing readiness checks.*

### 2.1 Pending

A **Pending** Pod has been accepted by the API server but has not been scheduled onto a node. Most often, no node has enough CPU/memory, taints block scheduling, or a `PersistentVolumeClaim` remains unbound.

* **Capacity awareness:** Highlights cluster autoscaling or quota bottlenecks immediately.

* **Storage verification:** Catches missing `StorageClass` bindings before workloads fail.

* **Placement clarity:** Reveals taints, tolerations, and node selector mismatches.

#### Example

Unblock a Pod stuck in `Pending`:

1. **Inspect Scheduler Events:** Run `kubectl describe pod <pod> -n <namespace>` for `FailedScheduling` messages.

2. **Check Storage:** Run `kubectl get pvc -n <namespace>` to see if any volume claim is still `Pending`.

3. **Adjust Requests/Nodes:** Lower over-provisioned CPU/memory requests, add matching tolerations, or scale the node group.

4. **Verify Placement:** Confirm the Pod binds to a node and reaches `Running`.

### 2.2 OOMKilled (Exit 137)

**OOMKilled (Exit 137)** indicates the Linux kernel terminated the container because its memory usage exceeded the configured `limits.memory` (or node memory pressure).

* **Prevents silent crashes:** Separates memory exhaustion from normal app exceptions.

* **Guides right-sizing:** Pairs live usage metrics with historical limit settings.

* **Protects neighbors:** Stops one leaking service from starving co-located pods.

#### Example

Diagnose and resolve a memory-killed microservice:

1. **Confirm Termination:** Run `kubectl describe pod <pod> -n <namespace>` and look for `Last State: Terminated` with `Reason: OOMKilled`.

2. **Check Live Usage:** Run `kubectl top pod <pod> -n <namespace>` to compare actual RSS usage against limits.

3. **Profile Leaks:** Check heap/cache settings or unbounded queues in the application.

4. **Tune Limits:** Raise `resources.limits.memory` appropriately in the Deployment and verify stability under load.

### 2.3 Running but Not Ready

A Pod can be `Running` yet still fail its **readiness probe**, meaning Kubernetes removes its IP from Service endpoints so it receives no user traffic.

* **Protects user requests:** Keeps broken or warming instances out of live rotation.

* **Exposes startup gaps:** Flags wrong probe paths, ports, or slow DB migrations.

* **Clarifies outages:** Explains why `kubectl get pods` looks active while traffic drops.

#### Example

Fix a Pod stuck at `0/1 READY`:

1. **Inspect Probe Status:** Run `kubectl describe pod <pod> -n <namespace>` and read the `Readiness probe failed` event.

2. **Check App Logs:** Run `kubectl logs <pod> -n <namespace>` to see if dependencies (like DB/Redis) are still connecting.

3. **Verify Path & Port:** Confirm the probe `path` and `port` match the container's actual readiness route.

4. **Confirm Endpoints:** Once fixed, verify `READY` flips to `1/1` and traffic resumes.

## Section 3: Networking, DNS & Ingress Failures

*Tracing requests from external Ingress rules through Services, endpoints, and cluster DNS.*

### 3.1 Service Has No Endpoints

If a `Service` has no endpoints, traffic hits a dead end. This usually happens when label selectors do not match any Pod labels or Pods are not `Ready`.

* **Fast wiring check:** Proves whether routing is broken between Service and Pods.

* **Catches label typos:** Surfaces mismatches between Deployment templates and Service selectors.

* **Prevents 503s:** Keeps load balancers aligned with healthy backends.

#### Example

Reconnect a Service that is dropping requests:

1. **Check Endpoints:** Run `kubectl get endpointslices -n <namespace>` (or `endpoints`) to verify target IPs exist.

2. **Inspect Pod Labels:** Run `kubectl get pods --show-labels -n <namespace>` and compare against the Service `selector`.

3. **Fix Selector or Readiness:** Align the labels or resolve failing readiness probes on the target Pods.

4. **Re-Verify:** Confirm endpoints populate and internal `curl` calls succeed.

### 3.2 Ingress 503 / 404

**404** and **503** errors at the edge typically indicate a missing host/path rule, wrong backend Service/port, unready IngressClass, or a failing controller.

* **Edge isolation:** Distinguishes Ingress routing mistakes from application bugs.

* **Controller visibility:** Confirms the right Ingress controller is serving the manifest.

* **Faster cutovers:** Speeds up debugging during domain and TLS changes.

#### Example

Debug a `404` or `503` on an external route:

1. **Inspect Ingress:** Run `kubectl describe ingress <name> -n <namespace>` to verify host, path, Service name, and port.

2. **Check IngressClass:** Run `kubectl get ingressclass` to confirm the referenced class exists.

3. **Validate Backend:** Ensure the target Service has healthy endpoints on the declared port.

4. **Retest Route:** Send a request to the host/path and confirm `200 OK`.

### 3.3 DNS Lookup Fails

When pods cannot resolve `<service>.<namespace>.svc.cluster.local`, internal microservices fail immediately. Causes include unhealthy CoreDNS pods, namespace typos, or restrictive `NetworkPolicy` rules blocking UDP/TCP port `53`.

* **Cluster-wide signal:** Separates name-resolution failures from TCP connection refusals.

* **Policy verification:** Surfaces blocked egress traffic to `kube-dns` / CoreDNS.

* **Rapid recovery:** Confirms whether control-plane DNS pods are healthy.

#### Example

Verify internal service name resolution from inside a Pod:

1. **Test DNS Resolution:** Run `kubectl exec <pod> -n <namespace> -- nslookup <svc>`.

2. **Check CoreDNS:** Run `kubectl get pods -n kube-system` to verify CoreDNS replicas are `Running`.

3. **Audit NetworkPolicies:** Confirm egress rules allow DNS traffic to `kube-system` on port `53`.

4. **Confirm Recovery:** Re-run `nslookup` and verify the cluster IP resolves cleanly.

## Section 4: Node Pressure & Rollout Stalls

*Handling unhealthy worker nodes, evicted pods, and stuck deployments with confidence.*

### 4.1 Node NotReady

A **Node NotReady** state means the control plane has stopped receiving healthy heartbeats from that worker—often due to kubelet crashes, container runtime hangs, CNI network issues, or disk exhaustion.

* **Blast-radius clarity:** Explains why multiple Pods on one host fail simultaneously.

* **Infrastructure focus:** Directs engineers to node/runtime logs instead of app code.

* **Safer drains:** Guides cordoning and replacing degraded capacity.

#### Example

Triage a worker node reporting `NotReady`:

1. **List Nodes:** Run `kubectl get nodes` to spot which node is `NotReady`.

2. **Inspect Conditions:** Run `kubectl describe node <node>` and check `Conditions` (`Ready`, `MemoryPressure`, `DiskPressure`, `PIDPressure`).

3. **Check Runtime & Kubelet:** Inspect kubelet/container runtime status and CNI networking on the host.

4. **Mitigate Safely:** Cordon and drain workloads if needed so Pods reschedule onto healthy nodes.

### 4.2 Evicted

**Evicted** Pods were forcefully removed by kubelet to protect the node—most commonly because ephemeral storage or memory crossed eviction thresholds.

* **Protects cluster stability:** Explains why healthy-looking Pods vanish from active rotation.

* **Highlights disk/RAM leaks:** Surfaces unrotated logs or unbounded temp files.

* **Cleans clutter:** Helps teams prune evicted Pods and fix root thresholds.

#### Example

Investigate and clean up evicted Pods:

1. **Describe Pod:** Run `kubectl describe pod <pod> -n <namespace>` to read the exact eviction reason (e.g., ephemeral storage or memory).

2. **Inspect Node Pressure:** Run `kubectl describe node <node>` to verify current resource conditions.

3. **Fix Root Cause:** Add log rotation, cap temp writes, or adjust memory requests/limits.

4. **Clean Up:** Remove evicted Pods once the underlying pressure is resolved.

### 4.3 Rollout Stuck

A **Rollout Stuck** state occurs when a `Deployment` update never finishes—often due to a bad image, failing readiness probes, strict `PodDisruptionBudget` rules, or insufficient cluster capacity for new replicas.

* **Prevents half-shipped releases:** Surfaces stalled progress before traffic shifts completely.

* **Fast escape hatch:** `rollout undo` restores the previous known-good version quickly.

* **Clearer CI gates:** Pairs naturally with timed `kubectl rollout status` checks.

#### Example

Recover a stalled Kubernetes Deployment:

1. **Watch Rollout:** Run `kubectl rollout status deploy/<name> -n <namespace>` to observe progress and timeouts.

2. **Check ReplicaSets:** Inspect new vs. old Pods for `ImagePullBackOff`, `Pending`, or failed probes.

3. **Roll Back Safely:** Run `kubectl rollout undo deploy/<name> -n <namespace>` to revert to the last healthy revision.

4. **Verify Health:** Confirm the previous ReplicaSet is back to full readiness before fixing the release in Git.
{% endraw %}
