---
title: "Inside kube-scheduler: Filtering, Scoring, Binding & Debugging Pending Pods"
date: 2026-12-29 08:04:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, kube-scheduler, scheduling, taints, affinity, troubleshooting, eks, platform-engineering, devops]
lang: en
mermaid: true
---

> **TL;DR:** Most engineers know `kube-scheduler` assigns Pods to Nodes—fewer understand how it makes that decision at scale. Knowing whether a `Pending` Pod failed during **Filtering** (hard constraint) or struggled during **Scoring / Binding** cuts production debugging time in half. This guide breaks down the three scheduling phases with a Mermaid flow, practical YAML constraints, and a fast `kubectl` troubleshooting checklist.
> {: .prompt-info }

## 1. The `kube-scheduler` Decision Cycle

Whenever a Pod is created without a `spec.nodeName`, `kube-scheduler` picks it up from the scheduling queue and runs a **three-phase pipeline**:

```mermaid
flowchart LR
    Q["Pending Pod<br/>(spec.nodeName empty)"] --> F["1. Filtering<br/>(Predicates)"]
    F -->|"Feasible Nodes"| S["2. Scoring<br/>(Priorities 0–100)"]
    S -->|"Highest Score Wins"| B["3. Binding<br/>(Write spec.nodeName)"]
    F -.->|"0 Nodes Match"| FAIL["Stuck in Pending<br/>(FailedScheduling Event)"]
```

### Phase 1: Filtering (Hard Constraints / Predicates)
Eliminates every node that **cannot** run the Pod. If zero nodes survive Filtering, scheduling stops immediately and Kubernetes emits a `FailedScheduling` event. Common checks include:

* **Resource Requests:** Does the node have enough unallocated CPU and memory (`NodeResourcesFit`)?
* **Taints & Tolerations:** Does the node carry a `NoSchedule` taint the Pod does not tolerate (`TaintToleration`)?
* **Node Selectors & Required Affinity:** Does the node match `nodeSelector` or `requiredDuringSchedulingIgnoredDuringExecution`?
* **Volume & Port Limits:** Are required PersistentVolumes available in the node's AZ, and is any `hostPort` already taken?

### Phase 2: Scoring (Soft Preferences / Priorities)
Ranks all remaining feasible nodes on a scale from `0` to `100` to find the **best fit**:

* **Balanced Resource Allocation:** Avoids packing all CPU-heavy Pods onto one node while memory sits idle.
* **Preferred Affinity & Spread:** Honors `preferredDuringSchedulingIgnoredDuringExecution` and `topologySpreadConstraints` across Availability Zones.
* **Image Locality:** Gives higher scores to nodes that already have the container image cached locally.

### Phase 3: Binding
Selects the highest-scoring node (breaking ties randomly) and sends a `Binding` request to the Kubernetes API Server. Once `spec.nodeName` is recorded, the node's `kubelet` takes over to pull images and start containers.

## 2. Production YAML: Controlling Filtering & Scoring

Combine **Taints/Tolerations**, **Node Affinity**, and **Topology Spread Constraints** to keep workloads resilient across Availability Zones:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout-api
  template:
    metadata:
      labels:
        app: checkout-api
    spec:
      tolerations:
        - key: "workload"
          operator: "Equal"
          value: "critical"
          effect: "NoSchedule"
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 80
              preference:
                matchExpressions:
                  - key: node.kubernetes.io/instance-type
                    operator: In
                    values: ["m6i.large", "m7i.large"]
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: checkout-api
      containers:
        - name: api
          image: ghcr.io/your-org/checkout-api:1.4.2
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
```

## 3. Debugging `Pending` Pods: Filtering vs. Binding

| `FailedScheduling` Message | Phase | Fast Fix |
| :--- | :--- | :--- |
| `Insufficient cpu` / `Insufficient memory` | **Filtering** | Right-size `requests`, add cluster nodes, or verify Cluster Autoscaler / Karpenter logs |
| `had untolerated taint` | **Filtering** | Add a matching `toleration` to the Pod or adjust the node taint |
| `didn't match Pod's node affinity/selector` | **Filtering** | Verify node labels with `kubectl get nodes --show-labels` |
| `didn't match pod topology spread constraints` | **Filtering** | Ensure enough healthy nodes exist in each AZ or change `DoNotSchedule` → `ScheduleAnyway` |
| `volume node affinity conflict` | **Filtering / Binding** | Confirm the PVC's AZ matches the target node group AZ |

## 4. Essential `kubectl` Diagnostic Commands

```bash
# 1. Inspect the exact FailedScheduling event on a Pending Pod
kubectl describe pod <pod-name> -n <namespace> | grep -A 10 "Events:"

# 2. Check node labels and taints across the cluster
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# 3. Inspect remaining allocatable CPU & memory per node
kubectl describe nodes | grep -E "Name:|Allocated resources:" -A 5

# 4. List all Pending Pods across every namespace
kubectl get pods -A --field-selector=status.phase=Pending
```

> **Pro Tip — Don't Confuse `Pending` with `ContainerCreating`:** If a Pod is in `Pending`, `kube-scheduler` has not bound it to a node yet (or the image pull hasn't started). Once it reaches `ContainerCreating`, Filtering, Scoring, and Binding have all **succeeded**—focus your debugging on `kubelet`, CNI networking, image registries, or volume mounts instead.
> {: .prompt-tip }

> **Related Posts:** *Kubernetes Pod Internals & Scheduling Deep Dive* and *OpenShift Operator Troubleshooting: Why Is My Custom Resource Not Reconciling?*
> {: .prompt-info }
