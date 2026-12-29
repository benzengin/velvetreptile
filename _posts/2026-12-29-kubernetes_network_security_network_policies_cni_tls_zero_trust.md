---
title: "Kubernetes Network Security: Network Policies, Calico/Cilium, TLS & Zero Trust Networking"
date: 2026-12-29 08:09:00 +0100
categories: [DevOps, Kubernetes & Security]
tags: [kubernetes, security, network-policy, cilium, calico, zero-trust, mtls, ingress, devops, devsecops]
lang: en
mermaid: true
---

> **TL;DR:** By default, Kubernetes clusters operate on a **flat network**—every Pod can freely talk to every other Pod across every namespace. If a single container is compromised, attackers can move laterally unchecked. This practical guide breaks down the **five pillars of Kubernetes Network Security**—**Network Policies (Default Deny)**, **CNI Security (Calico / Cilium)**, **Secure Service Exposure**, **Service-to-Service TLS (mTLS)**, and **Zero Trust Networking**—with ready-to-use YAML manifests and verification commands.
> {: .prompt-info }

## 1. The Zero Trust Kubernetes Network Model

Without explicit controls, your cluster resembles an open office with no locked doors. Hardening cluster networking means applying **Defense in Depth** from the edge load balancer all the way down to individual Pods:

```mermaid
flowchart LR
    EXT["External Client"] -->|"HTTPS / TLS 1.3"| ING["Ingress / Gateway API<br/>(WAF + TLS Termination)"]
    ING -->|"Allowed by NetworkPolicy"| FE["Frontend Pod<br/>(namespace: web)"]
    FE -->|"mTLS :8080<br/>(Explicit Allow)"| BE["Backend API Pod<br/>(namespace: api)"]
    BE -->|"TCP :5432<br/>(Explicit Allow)"| DB["PostgreSQL<br/>(namespace: data)"]
    FE -.->|"❌ BLOCKED<br/>(Default Deny)"| DB
    OTHER["Compromised Pod<br/>(namespace: dev)"] -.->|"❌ BLOCKED<br/>(Default Deny)"| BE
```

## 2. The 5 Key Kubernetes Network Security Practices

| Practice | What It Solves | Production Tooling |
| :--- | :--- | :--- |
| **1. Network Policies** | Controls Pod-to-Pod **Ingress** and **Egress** traffic at L3/L4 | Native `NetworkPolicy`, `CiliumNetworkPolicy` |
| **2. CNI Security** | Enforces policies in the Linux kernel; adds L7 & identity awareness | **Cilium** (eBPF + Hubble), **Calico** |
| **3. Secure Service Exposure** | Exposes only intended HTTP/HTTPS endpoints instead of raw NodePorts | **Gateway API**, NGINX/ALB Ingress, WAF |
| **4. TLS / mTLS Encryption** | Encrypts East-West traffic between Pods and authenticates identities | **Istio**, **Linkerd**, **cert-manager**, Cilium mTLS |
| **5. Zero Trust Networking** | Assumes breach; enforces **Default Deny** and least-privilege flows | Combined Network Policies + mTLS + RBAC |

## 3. Step-by-Step YAML: Default Deny + Explicit Allow

### Step 1: Apply a Default-Deny Policy per Namespace

Start by blocking **all** unapproved Ingress and Egress inside a namespace. Remember: once any `NetworkPolicy` selects a Pod, only explicitly permitted traffic is allowed.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: api
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### Step 2: Allow Only Frontend → Backend API Traffic

Explicitly allow Pods labeled `app: frontend` inside the `web` namespace to reach `app: orders-api` on TCP port `8080`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-orders-api
  namespace: api
spec:
  podSelector:
    matchLabels:
      app: orders-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: web
          podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

### Step 3: Always Allow DNS Egress (Don't Break Service Discovery!)

Because `default-deny-all` blocks Egress, Pods will fail to resolve internal Service names unless UDP/TCP port `53` to `kube-dns` / CoreDNS is explicitly allowed:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: api
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

> **Verify Your CNI Enforces `NetworkPolicy`:** The default `kubenet` plugin (or AWS VPC CNI without Network Policy enabled) **silently ignores** `NetworkPolicy` objects! Always verify that **Calico**, **Cilium**, or **AWS VPC CNI Network Policy Agent** is active before relying on policies in production.
> {: .prompt-warning }

## 4. Quick Verification & Troubleshooting Commands

```bash
# 1. List all NetworkPolicies in a namespace
kubectl get networkpolicy -n api

# 2. Inspect selector, policyTypes, and Ingress/Egress rules
kubectl describe networkpolicy allow-frontend-to-orders-api -n api

# 3. Test allowed vs. blocked connectivity using an ephemeral debug Pod
kubectl run netshoot --rm -it --image=nicolaka/netshoot -n api -- \
  nc -zv -w 3 orders-api.api.svc.cluster.local 8080

# 4. (If using Cilium) Watch live dropped packets in real time
hubble observe --namespace api --verdict DROPPED
```

## 5. Security Checklist Before Going Live

* **No `default` namespace workloads:** Isolate apps into dedicated namespaces (`web`, `api`, `data`).
* **Default-Deny first, allow-list second:** Never rely on implicit allow-all behavior.
* **Separate Edge TLS from East-West mTLS:** Terminating HTTPS at your Ingress/ALB does *not* encrypt traffic between Pods inside the cluster.
* **Restrict egress to external internet:** Limit outbound calls to known CIDRs or DNS FQDNs (via `CiliumNetworkPolicy` or Calico GlobalNetworkPolicy) to block data exfiltration.

> **Related Posts:** *AWS ALB TLS Termination Explained: X-Forwarded-Proto, Redirect Loops & End-to-End Encryption* and *Inside kube-scheduler: Filtering, Scoring, Binding & Debugging Pending Pods*.
> {: .prompt-tip }
