---
title: "Mastering Kubernetes CoreDNS: From Service Discovery to Production Troubleshooting"
date: 2027-01-01 08:31:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, coredns, dns, networking, troubleshooting, sre, prometheus]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: CoreDNS Foundations & Why Service Discovery Matters](#section-1-coredns-foundations--why-service-discovery-matters)
  - [1.1 The Problem CoreDNS Solves](#11-the-problem-coredns-solves)
    - [Example](#example)
  - [1.2 Anatomy of the DNS Resolution Flow](#12-anatomy-of-the-dns-resolution-flow)
    - [Example](#example-1)
  - [1.3 CoreDNS Architecture & The Plugin Model](#13-coredns-architecture--the-plugin-model)
    - [Example](#example-2)
- [Section 2: Internal Cluster DNS & Record Resolution](#section-2-internal-cluster-dns--record-resolution)
  - [2.1 Resolving Standard Services (ClusterIP)](#21-resolving-standard-services-clusterip)
    - [Example](#example-3)
  - [2.2 Headless Services & Pod DNS Records](#22-headless-services--pod-dns-records)
    - [Example](#example-4)
  - [2.3 Controlling Pod DNS Policies](#23-controlling-pod-dns-policies)
    - [Example](#example-5)
- [Section 3: External Domains, Forwarding & the ndots:5 Trap](#section-3-external-domains-forwarding--the-ndots5-trap)
  - [3.1 Upstream DNS Forwarding & Loop Protection](#31-upstream-dns-forwarding--loop-protection)
    - [Example](#example-6)
  - [3.2 Demystifying /etc/resolv.conf and ndots:5](#32-demystifying-etcresolvconf-and-ndots5)
    - [Example](#example-7)
  - [3.3 Mitigating External Lookup Overhead](#33-mitigating-external-lookup-overhead)
    - [Example](#example-8)
- [Section 4: Customizing, Scaling & Securing CoreDNS](#section-4-customizing-scaling--securing-coredns)
  - [4.1 Customizing the Corefile Safely](#41-customizing-the-corefile-safely)
    - [Example](#example-9)
  - [4.2 Scaling CoreDNS for High-Traffic Clusters](#42-scaling-coredns-for-high-traffic-clusters)
    - [Example](#example-10)
  - [4.3 NetworkPolicies & DNS Security](#43-networkpolicies--dns-security)
    - [Example](#example-11)
- [Section 5: Observability & Monitoring CoreDNS](#section-5-observability--monitoring-coredns)
  - [5.1 Key CoreDNS Metrics with Prometheus](#51-key-coredns-metrics-with-prometheus)
    - [Example](#example-12)
  - [5.2 Logging & Alerting Strategies](#52-logging--alerting-strategies)
    - [Example](#example-13)
- [Section 6: Step-by-Step DNS Troubleshooting Playbook](#section-6-step-by-step-dns-troubleshooting-playbook)
  - [6.1 Verifying CoreDNS Health & Endpoints](#61-verifying-coredns-health--endpoints)
    - [Example](#example-14)
  - [6.2 Live Testing from a Debug Pod](#62-live-testing-from-a-debug-pod)
    - [Example](#example-15)
  - [6.3 Solving Classic Real-World Failure Scenarios](#63-solving-classic-real-world-failure-scenarios)
    - [Example](#example-16)

## Section 1: CoreDNS Foundations & Why Service Discovery Matters

*Understanding the "why" behind cluster DNS before diving into configuration files.*

### 1.1 The Problem CoreDNS Solves

Kubernetes Pods are ephemeral. They crash, scale, and reschedule with new IP addresses constantly, so hardcoding IPs between microservices fails immediately.

**CoreDNS** acts as the cluster's dynamic phonebook. It runs inside `kube-system` behind the `kube-dns` Service (kept for backward compatibility), translating human-readable Service names into stable ClusterIPs automatically.

- **Dynamic discovery:** Connects microservices reliably even as Pods churn and reschedule.
- **Zero hardcoded IPs:** Keeps application configs clean across `dev`, `staging`, and `prod`.
- **Cluster-wide standard:** Works out of the box on EKS, AKS, GKE, OpenShift, and self-managed clusters.

#### Example

Inspect how CoreDNS is deployed and exposed inside your cluster:

1. **Check CoreDNS Pods:** Run `kubectl get pods -n kube-system -l k8s-app=kube-dns`.
2. **Inspect the Service:** Run `kubectl get svc kube-dns -n kube-system` to view the cluster DNS virtual IP (often `10.96.0.10`).
3. **Verify Ports:** Confirm the Service listens on `53/UDP`, `53/TCP`, and `9153/TCP` (Prometheus metrics).
4. **Understand the Role:** Every Pod created in the cluster is automatically pointed at this `kube-dns` IP.

### 1.2 Anatomy of the DNS Resolution Flow

Whenever a Pod makes an HTTP request by hostname, the Linux resolver sends a DNS query to CoreDNS before opening a TCP socket.

CoreDNS checks whether the name belongs to the internal cluster zone (`.cluster.local`). If it does, it answers directly from Kubernetes API memory; if it is an external domain, it forwards the lookup upstream.

- **Predictable path:** Separates internal Service discovery from external internet resolution.
- **Sub-millisecond internal answers:** Resolves cluster names locally without leaving the cluster.
- **Clear debugging boundaries:** Lets you isolate whether a failure happened inside the Pod, CoreDNS, or upstream DNS.

#### Example

Trace how a payment Pod resolves both an internal API and an external gateway:

1. **Internal Lookup:** The Pod requests `orders-svc`. CoreDNS recognizes the local search domain and returns the `ClusterIP` of `orders-svc`.
2. **External Lookup:** The Pod requests `api.stripe.com`. CoreDNS sees it does not match `cluster.local`.
3. **Upstream Forward:** CoreDNS forwards the query to the node's or cloud provider's upstream DNS server (e.g., AWS VPC Resolver).
4. **Cached Return:** CoreDNS caches the answer briefly and returns the external IP to the Pod.

### 1.3 CoreDNS Architecture & The Plugin Model

CoreDNS is built around a clean, extensible **plugin chain**. Every incoming DNS query flows top-to-bottom through plugins configured in the `Corefile`.

Plugins handle specific jobs: `errors` logs failures, `health` exposes liveness checks, `kubernetes` answers cluster records, `forward` routes external queries, `cache` stores responses, and `loop` stops infinite forwarding cycles.

- **Modular design:** Add or tune DNS behavior by editing a single ConfigMap.
- **Hot reloads:** The `reload` plugin picks up Corefile updates automatically without manual restarts.
- **Built-in resilience:** Health, readiness, and loop-detection plugins are active by default.

#### Example

Read your cluster's live Corefile to see the exact plugin pipeline:

1. **Dump the ConfigMap:** Run `kubectl get configmap coredns -n kube-system -o yaml`.
2. **Locate the Server Block:** Find `.:53 { ... }` inside the `Corefile` data field.
3. **Trace the Chain:** Note the order: `errors`, `health`, `ready`, `kubernetes cluster.local`, `prometheus :9153`, `forward . /etc/resolv.conf`, `cache 30`, `loop`, and `reload`.
4. **Check Reload Interval:** Notice `reload` checks for ConfigMap changes automatically every few seconds.

## Section 2: Internal Cluster DNS & Record Resolution

*Mastering how Pods discover Services, other Pods, and StatefulSets inside the cluster.*

### 2.1 Resolving Standard Services (ClusterIP)

For standard `ClusterIP` Services, CoreDNS publishes predictable DNS records following the format `<service>.<namespace>.svc.cluster.local`.

Inside the *same* namespace, you can use the short name (`<service>`). Across *different* namespaces, you must include at least `<service>.<namespace>`.

- **Namespace isolation:** Allows `dev` and `prod` to both run an `api` Service without colliding.
- **Stable endpoints:** Always resolves to the virtual ClusterIP regardless of how many backend Pods exist.
- **Rich record types:** Supports `A` / `AAAA` records for IPs and `SRV` records for named ports.

#### Example

Test same-namespace and cross-namespace resolution from a temporary Pod:

1. **Launch Debug Pod:** Run `kubectl run dns-test --rm -it --image=busybox:1.36 -- sh`.
2. **Short-Name Lookup:** Inside namespace `default`, run `nslookup my-svc` to resolve a Service in the same namespace.
3. **Cross-Namespace Lookup:** Run `nslookup my-svc.payments.svc.cluster.local` to resolve a Service inside `payments`.
4. **Compare Output:** Confirm both return the exact `CLUSTER-IP` shown by `kubectl get svc -A`.

### 2.2 Headless Services & Pod DNS Records

Stateful workloads like PostgreSQL primaries/replicas or Kafka brokers need to address **individual Pods** directly—not a random load-balanced ClusterIP.

Setting `clusterIP: None` creates a **Headless Service**. Instead of returning one virtual IP, CoreDNS returns the individual `A` records of every healthy Pod behind it.

- **Direct peer discovery:** Enables Raft, Paxos, and database replication rings to find specific nodes.
- **Predictable hostnames:** Pairs with StatefulSets to create `<pod-name>.<service>.<ns>.svc.cluster.local`.
- **Zero proxy overhead:** Clients connect directly to the target Pod IP.

#### Example

Expose individual database Pods via a Headless Service:

1. **Set `clusterIP: None`:** Create a Service named `pg-headless` matching your StatefulSet labels (`app: postgres`).
2. **Bind to StatefulSet:** Set `serviceName: "pg-headless"` inside the StatefulSet spec.
3. **Query the Headless Name:** From a debug Pod, run `nslookup pg-headless.db.svc.cluster.local` to see all Pod IPs returned.
4. **Address One Replica:** Run `nslookup postgres-0.pg-headless.db.svc.cluster.local` to reach Pod `postgres-0` directly.

### 2.3 Controlling Pod DNS Policies

Every Pod inherits DNS behavior from its `dnsPolicy`. The default, `ClusterFirst`, checks CoreDNS for internal names and falls back upstream for external ones.

When a Pod uses `hostNetwork: true`, Kubernetes switches it to `Default` (the node's DNS) unless you explicitly set `ClusterFirstWithHostNet`. For full custom control, use `dnsPolicy: None` paired with `dnsConfig`.

- **Fine-grained overrides:** Customize nameservers or search domains for one Pod without touching the cluster Corefile.
- **Host-network safety:** Keeps DaemonSets and ingress controllers resolving internal Services reliably.
- **Clean migration:** Helps legacy apps point to specialized upstream resolvers during transitions.

#### Example

Override `ndots` and search options for a single high-throughput Pod:

1. **Keep `ClusterFirst`:** Set `dnsPolicy: ClusterFirst` in the Pod spec.
2. **Add `dnsConfig`:** Append `options: [{ name: ndots, value: "2" }]` under `spec.dnsConfig`.
3. **Deploy the Pod:** Apply the manifest and verify with `kubectl exec <pod> -- cat /etc/resolv.conf`.
4. **Confirm Override:** Verify the Pod now uses `ndots:2` instead of the cluster default `ndots:5`.

## Section 3: External Domains, Forwarding & the `ndots:5` Trap

*Understanding how traffic leaves the cluster for external APIs and how to prevent hidden latency.*

### 3.1 Upstream DNS Forwarding & Loop Protection

CoreDNS uses the `forward` plugin to pass non-cluster queries upstream—by default reading `/etc/resolv.conf` on the node.

If a node's resolver accidentally points back to CoreDNS, queries bounce forever and saturate CPU. The `loop` plugin detects that self-referential query on startup and halts the CoreDNS Pod (`CrashLoopBackOff`) so you spot the misconfiguration immediately.

- **Clean external routing:** Leverages your cloud VPC resolver or corporate DNS automatically.
- **Fast failure:** Loop protection stops silent CPU storms before they cascade across nodes.
- **Protocol flexibility:** Supports forwarding over UDP, TCP, or DNS-over-TLS (`tls://`).

#### Example

Verify upstream forwarding configuration safely:

1. **Inspect Corefile Forward Rule:** Confirm `forward . /etc/resolv.conf` exists inside the `coredns` ConfigMap.
2. **Check Upstream Target:** On a worker node, inspect `/etc/resolv.conf` to confirm it points to a real upstream IP (not the ClusterIP of `kube-dns`).
3. **Watch for Loop Errors:** Run `kubectl logs -n kube-system -l k8s-app=kube-dns | grep -i loop` if CoreDNS Pods enter `CrashLoopBackOff`.
4. **Fix Upstream:** Replace `/etc/resolv.conf` with an explicit upstream IP (e.g., `forward . 169.254.169.253`) when loop issues arise.

### 3.2 Demystifying `/etc/resolv.conf` and `ndots:5`

By default, Kubernetes writes `options ndots:5` into every Pod's `/etc/resolv.conf`. This means **any hostname with fewer than 5 dots** is treated as a *relative* internal name first.

When your app calls `api.example.com` (only 2 dots), the resolver appends every search domain in `/etc/resolv.conf`—generating **multiple wasted DNS queries** before finally querying `api.example.com.` as an external FQDN.

- **Hidden latency:** Multiplies round-trips on every outbound API call.
- **CoreDNS saturation:** Turns 1,000 outbound requests/sec into 4,000+ DNS lookups/sec.
- **Instant diagnosis:** Checking `/etc/resolv.conf` explains sudden DNS spikes under load.

#### Example

Observe the `ndots:5` amplification inside a live Pod:

1. **Inspect `resolv.conf`:** Run `kubectl exec <pod> -- cat /etc/resolv.conf` and note the `search` line and `options ndots:5`.
2. **Count the Dots:** `api.example.com` has **2 dots** (`2 < 5`), so the resolver tries `api.example.com.default.svc.cluster.local`, `.svc.cluster.local`, and `.cluster.local` first.
3. **Watch the Extra Lookups:** Run `dig api.example.com` and observe the extra `NXDOMAIN` attempts before the final answer arrives.
4. **Compare FQDN:** Notice how adding a trailing dot (`api.example.com.`) jumps straight to external resolution in **one query**.

### 3.3 Mitigating External Lookup Overhead

You do not have to accept 4x DNS overhead on outbound-heavy microservices. Three practical techniques eliminate unnecessary search-domain expansion cleanly.

Use trailing dots in app configs for quick wins, lower `ndots` per Pod via `dnsConfig`, or deploy **NodeLocal DNSCache** to answer cached queries directly on each worker node.

- **Lower p99 latency:** Cuts wasted DNS round-trips on external HTTPS calls.
- **Conntrack relief:** Reduces UDP packet storms that trigger Linux conntrack race conditions.
- **Lower CoreDNS CPU:** Keeps cluster DNS headroom available for critical internal lookups.

#### Example

Optimize an external-API-heavy microservice in three steps:

1. **Use Trailing Dots:** Update external hostnames in app config where supported (e.g., `api.stripe.com.`).
2. **Lower `ndots`:** Set `dnsConfig.options: [{ name: ndots, value: "2" }]` on the Deployment spec so `api.stripe.com` (2 dots) resolves externally on the first try.
3. **Verify Reduction:** Run `kubectl logs` or check Prometheus `coredns_dns_responses_total{rcode="NXDOMAIN"}` to confirm wasted lookups drop sharply.

## Section 4: Customizing, Scaling & Securing CoreDNS

*Moving from default installations to resilient, production-grade DNS infrastructure.*

### 4.1 Customizing the Corefile Safely

Hybrid-cloud teams often need Pods to resolve private corporate domains (like `*.corp.internal`) without altering application code.

CoreDNS supports adding custom server blocks (`corp.internal:53`) inside the `Corefile` to conditionally forward specific domains, or using the `hosts` / `rewrite` plugins for static overrides.

- **Hybrid-cloud ready:** Connects Kubernetes seamlessly to on-prem Active Directory or private VPC DNS.
- **Zero app changes:** Microservices keep calling standard corporate hostnames.
- **Zero-downtime reloads:** The `reload` plugin applies valid changes cleanly.

#### Example

Add conditional forwarding for a private domain `corp.internal`:

1. **Back Up Corefile:** Run `kubectl get cm coredns -n kube-system -o yaml > coredns-backup.yaml`.
2. **Add Server Block:** Append `corp.internal:53 { errors; cache 30; forward . 10.20.0.2 }` to the `Corefile`.
3. **Apply Update:** Run `kubectl apply -f coredns-updated.yaml` and wait ~30 seconds for hot reload.
4. **Verify Resolution:** From a debug Pod, run `nslookup db.corp.internal` and confirm it forwards to `10.20.0.2`.

### 4.2 Scaling CoreDNS for High-Traffic Clusters

The default two CoreDNS replicas work fine for small clusters, but fail quickly when hundreds of nodes generate thousands of queries per second.

Pairing **Cluster Proportional Autoscaler** with tuned `cache` TTLs—and **NodeLocal DNSCache** for very large fleets—keeps DNS fast under sudden traffic spikes.

- **Automatic sizing:** Scales CoreDNS replicas up as node count and CPU cores grow.
- **Higher cache hit ratio:** Reduces upstream pressure and latency for repeated lookups.
- **Fault tolerance:** Spreads CoreDNS Pods across different worker nodes and zones.

#### Example

Harden CoreDNS capacity for a growing production cluster:

1. **Check Current Replicas:** Run `kubectl get deploy coredns -n kube-system` and verify `replicas` is at least `2–3` for HA.
2. **Spread Across Nodes:** Add `podAntiAffinity` so CoreDNS replicas never land on the same single worker node.
3. **Check Cache TTL:** Confirm `cache 30` (or tuned positive/negative TTLs) is enabled in the Corefile.
4. **Monitor CPU Headroom:** Run `kubectl top pods -n kube-system -l k8s-app=kube-dns` during peak traffic to ensure replicas stay well below CPU limits.

### 4.3 NetworkPolicies & DNS Security

A classic self-inflicted outage happens when a team applies a strict `default-deny-egress` `NetworkPolicy` to a namespace and forgets to allow **port 53** to CoreDNS.

Always include an explicit DNS egress rule allowing UDP and TCP port `53` to `kube-system` so workloads remain reachable by name while locking down everything else.

- **Zero accidental lockouts:** Prevents strict security policies from breaking every internal hostname.
- **Supports large responses:** Allowing both `UDP` and `TCP` port `53` ensures DNS fallback works for large records.
- **Defense in depth:** Restricts egress tightly without disrupting service discovery.

#### Example

Allow DNS cleanly inside a zero-trust namespace:

1. **Define Egress Rule:** Create a `NetworkPolicy` permitting egress to `namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } }`.
2. **Specify DNS Ports:** Allow both `protocol: UDP, port: 53` and `protocol: TCP, port: 53`.
3. **Apply Policy:** Run `kubectl apply -f allow-dns-egress.yaml -n prod`.
4. **Test Immediately:** Verify a Pod inside `prod` can still resolve both `my-svc` and external domains.

## Section 5: Observability & Monitoring CoreDNS

*Seeing DNS bottlenecks and failures before your users report timeouts.*

### 5.1 Key CoreDNS Metrics with Prometheus

CoreDNS exposes rich Prometheus metrics on port `9153` by default. Tracking request volume, response codes (`NOERROR`, `NXDOMAIN`, `SERVFAIL`), and request duration reveals issues long before users complain.

- **Pinpoints root cause:** Distinguishes internal DNS overload from failing upstream forwarders.
- **Highlights `ndots:5` waste:** High `NXDOMAIN` ratios immediately expose excessive search-domain retries.
- **Tracks SLA latency:** Monitors p95 and p99 DNS lookup duration in milliseconds.

#### Example

Query core DNS health signals in Prometheus:

1. **Total Query Rate:** Check `sum(rate(coredns_dns_requests_total[5m]))` to spot sudden traffic spikes.
2. **Error Breakdown:** Check `sum by (rcode) (rate(coredns_dns_responses_total[5m]))` for rising `SERVFAIL` or `NXDOMAIN` rates.
3. **Lookup Latency:** Check `histogram_quantile(0.99, sum(rate(coredns_dns_request_duration_seconds_bucket[5m])) by (le))`.
4. **Correlate Upstream:** Compare CoreDNS duration against upstream forwarder latency to isolate where delays originate.

### 5.2 Logging & Alerting Strategies

Enabling full query logging (`log` plugin) permanently in production generates massive log volume and slows I/O. Keep only `errors` enabled by default, toggle `log` temporarily during debugging, and rely on Prometheus alerts for continuous coverage.

- **Low overhead:** Keeps logging costs and disk usage minimal during normal operation.
- **Early warnings:** Alerts on `SERVFAIL` spikes and CoreDNS Pod restarts before outages cascade.
- **Faster triage:** Gives on-call engineers immediate context when DNS degrades.

#### Example

Set up three practical Prometheus alerts for CoreDNS:

1. **CoreDNS Down:** Alert if available replicas in `kube-system` drop below `2` for more than `2m`.
2. **High `SERVFAIL` Rate:** Alert if `SERVFAIL` responses exceed `1%` of total DNS requests over `5m`.
3. **Elevated Latency:** Alert if p99 DNS response duration crosses `100ms` over `5m`.

## Section 6: Step-by-Step DNS Troubleshooting Playbook

*A repeatable diagnostic workflow for interviews and real-world production incidents.*

### 6.1 Verifying CoreDNS Health & Endpoints

When a Pod suddenly cannot connect to anything by name, start at the control plane of DNS: confirm CoreDNS Pods are running, healthy, and registered behind the `kube-dns` Service.

- **Fast baseline check:** Rules out a crashed or unready CoreDNS deployment in seconds.
- **Validates wiring:** Ensures the `kube-dns` Service actually has active endpoints.
- **Prevents wild goose chases:** Confirms cluster DNS is alive before debugging app code.

#### Example

Run the first three commands of any Kubernetes DNS incident:

1. **Check Pods:** Run `kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide`.
2. **Check Endpoints:** Run `kubectl get endpoints kube-dns -n kube-system` (or `endpointslices`) to verify active Pod IPs.
3. **Read Recent Errors:** Run `kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50`.
4. **Check Resource Usage:** Run `kubectl top pods -n kube-system -l k8s-app=kube-dns` to rule out CPU throttling or OOM kills.

### 6.2 Live Testing from a Debug Pod

Once CoreDNS looks healthy, test resolution **from inside the cluster** using a temporary debug Pod. Running both internal and external lookups quickly proves where the chain is breaking.

- **Interprets exact codes:** `NXDOMAIN` means the name does not exist; `SERVFAIL` means upstream/CoreDNS failed; timeout means network/NetworkPolicy dropped UDP 53.
- **Tests real Pod path:** Uses the exact same `/etc/resolv.conf` and Service network as your apps.
- **Zero app restarts:** Leaves production workloads untouched during testing.

#### Example

Isolate internal vs. external DNS failures in under one minute:

1. **Launch Debug Pod:** Run `kubectl run dns-debug --rm -it -n <namespace> --image=busybox:1.36 -- sh`.
2. **Test Internal Service:** Run `nslookup my-svc.my-ns.svc.cluster.local` to verify cluster DNS resolution.
3. **Test External Domain:** Run `nslookup example.com` to verify upstream forwarding.
4. **Bypass CoreDNS (If Needed):** Run `nslookup example.com 8.8.8.8` to distinguish a CoreDNS bug from a firewall/egress block.

### 6.3 Solving Classic Real-World Failure Scenarios

Production DNS bugs often look mysterious until you recognize the classic patterns: intermittent 5-second timeouts from Linux conntrack UDP race conditions, broken Corefile reloads, and `ndots:5` lookup storms under peak load.

- **Recognizes intermittent timeouts:** Points to conntrack races instead of blaming random app restarts.
- **Protects reloads:** Always validates Corefile syntax before applying ConfigMap edits.
- **Interview-ready depth:** Demonstrates real production troubleshooting mastery.

#### Example

Resolve intermittent 5-second DNS timeouts under heavy traffic:

1. **Check Symptom:** Applications experience occasional, exact **5-second** pauses when resolving internal or external names.
2. **Inspect `resolv.conf`:** Look for `options ndots:5` and test whether adding `single-request-reopen` or lowering `ndots` reduces collisions.
3. **Deploy NodeLocal DNSCache:** Run a local DNS cache DaemonSet so Pods talk over TCP/localhost instead of racing UDP conntrack entries.
4. **Verify Fix:** Monitor p99 DNS latency and confirm 5-second timeout spikes disappear under load.
{% endraw %}
