---
title: "How to Debug a Stuck Kubernetes Rollout: Image Pulls, Probes, Scheduling & Recovery"
date: 2026-12-29 08:25:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, troubleshooting, rollout, deployment, readiness-probe, imagepullbackoff, kubectl, sre, devops]
lang: en
mermaid: true
---

> **TL;DR:** A Kubernetes `Deployment` rollout can stall completely while your application **keeps serving traffic** from the old `ReplicaSet`. This practical incident runbook walks through diagnosing stalled rollouts—covering **`ImagePullBackOff`**, **failed `readinessProbe` checks**, **scheduling bottlenecks (`Pending`)**, **`ProgressDeadlineExceeded`**, and safe **`kubectl rollout undo`** recovery.
> {: .prompt-info }

## 1. Why a Rollout Stalls While Users Stay Online

With Kubernetes' default **`RollingUpdate`** strategy, the Deployment controller creates a new `ReplicaSet` and scales it up gradually. It will **not** terminate old, healthy Pods until the new Pods pass their **`readinessProbe`** checks. That protects uptime—but leaves your rollout silently stuck if the new revision can't start.

```mermaid
flowchart LR
    APPLY["kubectl apply<br/>(New Deployment Revision)"] --> RS["New ReplicaSet<br/>Created"]
    RS --> SCHED{"Pod Scheduled?"}
    SCHED -->|"No (Pending)"| S_ERR["Fix Scheduling:<br/>CPU/RAM, Taints, Affinity"]
    SCHED -->|"Yes"| PULL{"Image Pulled?"}
    PULL -->|"No (ImagePullBackOff)"| P_ERR["Fix Registry:<br/>Tag, imagePullSecrets, Network"]
    PULL -->|"Yes"| PROBE{"Readiness Probe<br/>Passing?"}
    PROBE -->|"No (0/1 Ready)"| R_ERR["Fix App / Probe:<br/>Path, Port, Config, Env Vars"]
    PROBE -->|"Yes (1/1 Ready)"| DONE["Old Pods Terminated<br/>Rollout Complete ✅"]
```

## 2. Step-by-Step Diagnostic Workflow

### Step 1: Confirm the Rollout Status & Deadline
Start by checking whether the rollout is actively progressing or has already timed out (`ProgressDeadlineExceeded`).

```bash
kubectl rollout status deployment/<app-name> -n <namespace>
kubectl get deployment <app-name> -n <namespace> -o wide
kubectl describe deployment <app-name> -n <namespace> | grep -A 15 "Conditions:"
```

### Step 2: Compare Old vs. New ReplicaSets & Pods
Identify which `ReplicaSet` belongs to the stuck revision and inspect the exact status of its Pods.

```bash
kubectl get rs -l app=<app-name> -n <namespace>
kubectl get pods -l app=<app-name> -n <namespace> -o wide
```

Look for the `STATUS` and `READY` columns:
* **`Pending`** → Scheduling failure (never assigned to a node).
* **`ImagePullBackOff` / `ErrImagePull`** → Container registry or image tag problem.
* **`Running` but `0/1` Ready** → Failing `readinessProbe`.
* **`CrashLoopBackOff`** → Container starts and immediately exits.

### Step 3: Inspect Events & Container Logs
Zoom in on the failing Pod from the new `ReplicaSet`:

```bash
# Check scheduling, image pull, and probe events
kubectl describe pod <new-pod-name> -n <namespace> | grep -A 20 "Events:"

# Check current logs (and previous crash logs if restarting)
kubectl logs <new-pod-name> -n <namespace> --tail=100
kubectl logs <new-pod-name> -n <namespace> --previous
```

## 3. Common Root Causes & Fast Fixes

| Symptom | Root Cause | Fast Verification & Fix |
| :--- | :--- | :--- |
| **`ImagePullBackOff` / `ErrImagePull`** | Typo in image tag, private registry auth missing, or rate limit | Verify exact tag in `describe pod`; check `imagePullSecrets` and registry connectivity |
| **`Pending` (`FailedScheduling`)** | Insufficient CPU/RAM requests, untolerated taint, or unmatched `nodeSelector` | Run `kubectl describe pod` for the exact predicate error; right-size `requests` or scale nodes |
| **`Running` (`0/1` Ready)** | `readinessProbe` hits wrong port/path, slow startup, or missing DB/dependency | Test endpoint inside Pod (`kubectl exec`); adjust `initialDelaySeconds` or add a `startupProbe` |
| **`CrashLoopBackOff`** | Missing ConfigMap/Secret key, bad command/args, or unhandled app exception | Inspect `kubectl logs --previous` and `kubectl describe pod` exit code (e.g., `137` = OOMKilled) |
| **`ProgressDeadlineExceeded`** | New revision failed to make progress within `progressDeadlineSeconds` (default `600s`) | Fix the underlying Pod issue or trigger an immediate rollback |

> **Watch Out for `startupProbe` vs. `readinessProbe`:** If an application takes 45 seconds to warm up (e.g., JVM/Spring Boot), a tight `readinessProbe` or `livenessProbe` can trap it in a restart loop. Add a dedicated **`startupProbe`** to give slow-starting containers safe breathing room without slowing down ongoing health checks.
> {: .prompt-warning }

## 4. Safe Rollout Recovery & Rollback

When production incidents need immediate resolution, roll back to the last known-good revision first—then debug the broken image in staging:

```bash
# 1. Inspect rollout history
kubectl rollout history deployment/<app-name> -n <namespace>

# 2. Undo to the previous healthy revision
kubectl rollout undo deployment/<app-name> -n <namespace>

# 3. Verify the rollback completed cleanly
kubectl rollout status deployment/<app-name> -n <namespace>
```

You can also target a specific revision with `--to-revision=<N>` if needed.

> **GitOps Note (Argo CD / Flux):** If your Deployment is managed by GitOps, a manual `kubectl rollout undo` will be overwritten on the next sync! Always revert the bad commit or image tag in Git (or pause auto-sync temporarily during an active incident).
> {: .prompt-tip }

> **Related Posts:** *Inside kube-scheduler: Filtering, Scoring, Binding & Debugging Pending Pods* and *OpenShift Operator Troubleshooting: Why Is My Custom Resource Not Reconciling?*
> {: .prompt-info }
