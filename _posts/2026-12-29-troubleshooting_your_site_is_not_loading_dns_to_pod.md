---
title: "Kubernetes Troubleshooting: Your Site Is Not Loading — Follow the Request Path (DNS to Pod)"
date: 2026-12-29 08:35:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, troubleshooting, ingress, service, endpointslices, dns, http-502, http-503, http-504, sre, devops]
lang: en
mermaid: true
---

> **TL;DR:** When a website hosted on Kubernetes stops loading, most engineers jump straight into Pod logs—even though the request may **never have reached the Pod**. Follow the traffic path in order (**DNS → Load Balancer → Ingress → Service → Pod**) and check one thing at each stop to pinpoint the outage in minutes.
{: .prompt-info }

## 1. The Request Path: Check One Stop at a Time

Every external request travels through five distinct layers before your application handles it. Debug from the outside in:

```mermaid
flowchart LR
    DNS["1. DNS<br/>(nslookup)"] --> LB["2. Load Balancer<br/>(curl -I)"]
    LB --> ING["3. Ingress / Gateway<br/>(kubectl get ingress)"]
    ING --> SVC["4. Service<br/>(kubectl get endpointslices)"]
    SVC --> POD["5. Pod<br/>(kubectl get pods)"]

    DNS -.->|"Wrong IP / NXDOMAIN"| E1["Fix DNS Record"]
    LB -.->|"Timeout / TLS Error"| E2["Fix LB / Security Group"]
    ING -.->|"404 / Default Backend"| E3["Fix Host / Path Rule"]
    SVC -.->|"Empty Endpoints (503)"| E4["Fix Selector or Readiness"]
    POD -.->|"Crash / Wrong Port (502/504)"| E5["Fix App / targetPort"]
```

## 2. Step-by-Step Diagnostic Checklist

### 1. DNS — Does the Name Resolve to the Right Address?

```bash
nslookup app.example.com
# or with dig for detailed records
dig +short app.example.com
```

Confirm it points to your Load Balancer's public IP or CNAME (not a stale address).

### 2. Load Balancer — Does Anything Answer?

```bash
curl -Iv https://app.example.com
```

Check whether you get a TCP timeout (Security Group / firewall), a TLS certificate error, or an HTTP status code (`502`, `503`, `504`).

### 3. Ingress — Is There a Rule for This Host and Path?

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>
```

Verify that the `HOSTS`, `PATHS`, `CLASS`, and backend `SERVICE:PORT` match your request exactly. *(If using Gateway API, check `kubectl get httproute -n <namespace>` and its `Accepted`/`Programmed` conditions.)*

### 4. Service — Does It Have Any Pods Behind It?

```bash
kubectl get svc <service-name> -n <namespace>
kubectl get endpointslices -l kubernetes.io/service-name=<service-name> -n <namespace>
```

### 5. Pod — Is It Running and Ready?

```bash
kubectl get pods -n <namespace> -o wide
kubectl logs <pod-name> -n <namespace> --tail=100
```

## 3. The Stop Most People Miss: Empty Service Endpoints

If `kubectl get endpointslices` shows **no endpoints** (or `<none>`), your Service has nowhere to send traffic—even if the Pods show `Running`. There are two usual causes:

1. **Label Mismatch:** The labels on the Pods do not match the Service's `spec.selector`.
2. **Not Ready (`0/1`):** The Pods are `Running`, but failing their `readinessProbe`, so Kubernetes automatically removes them from the Service endpoints.

```bash
# Quick comparison: Service selector vs. Pod labels
kubectl get svc <service-name> -n <namespace> -o jsonpath='{.spec.selector}{"\n"}'
kubectl get pods -n <namespace> --show-labels
```

## 4. What HTTP 502, 503, and 504 Often Mean

| Status Code | What It Usually Means | First Thing to Check |
| :--- | :--- | :--- |
| **`502 Bad Gateway`** | The app closed the connection, crashed mid-request, or is listening on a different port | Compare Service `targetPort` vs. container's actual listening port and check Pod logs |
| **`503 Service Unavailable`** | No `Ready` Pods exist behind the Service | Run `kubectl get endpointslices` and check Pod `READY` status / selectors |
| **`504 Gateway Timeout`** | The app (or a downstream DB/API) is too slow to respond before the timeout | Check Pod CPU throttling, slow queries, and Ingress/ALB timeout annotations |

> **First-Response Tip:** Save this checklist for your next on-call outage. Working sequentially from **DNS → Load Balancer → Ingress → Service → Pod** turns chaotic firefighting into a repeatable 3-minute triage.
{: .prompt-tip }

> **Related Posts:** *How to Debug a Stuck Kubernetes Rollout: Image Pulls, Probes, Scheduling & Recovery* and *AWS ALB TLS Termination Explained: X-Forwarded-Proto, Redirect Loops & End-to-End Encryption*.
{: .prompt-info }
