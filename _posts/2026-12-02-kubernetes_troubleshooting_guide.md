---
layout: post
title: "Kubernetes Troubleshooting: Real-World Scenarios & Fixes"
description: "A practical quick-reference guide covering the most common Kubernetes production issues, diagnostic workflows, and proven resolutions."
date: 2026-12-02
categories: [DevOps, Kubernetes]
tags: [kubernetes, troubleshooting, kubectl, containers, cloud-native, sre]
toc: true
---

A practical, quick-reference guide covering the most common Kubernetes production issues, diagnostic workflows, and proven resolutions.

## Table of Contents
{: .no_toc }

* TOC
{:toc}

---

## General Diagnostic Workflow

When an issue occurs in a cluster, **what command should you run FIRST?**

Start broad to narrow down the failing resource, then inspect its state and events:

1. **Check overall status:**
   ```bash
   kubectl get pods -A
   # Or within a specific namespace:
   kubectl get pods -n <namespace> -o wide
   ```

2. **Inspect pod events & configuration (The most informative first deep-dive):**
   ```bash
   kubectl describe pod <pod-name> -n <namespace>
   ```

3. **Check application logs:**
   ```bash
   kubectl logs <pod-name> -n <namespace>
   # If the container already crashed/restarted, check the previous instance:
   kubectl logs <pod-name> -n <namespace> --previous
   ```

---

## Case 1: Pod Restarting Frequently (`CrashLoopBackOff` / `OOMKilled`)

### Symptoms
* `kubectl get pods` shows a high `RESTARTS` count and status `CrashLoopBackOff` or `Error`.
* The application starts, runs briefly, and abruptly terminates.

### Root Causes
1. **Out Of Memory (`OOMKilled`):** The container exceeded its defined memory `limits` (Exit Code `137`).
2. **Application Crash:** Unhandled runtime exception, missing environment variables, or bad configuration (Exit Code `1`).

### Diagnosis
```bash
kubectl describe pod <pod-name>
```
Look under `Last State` for `Reason: OOMKilled` and `Exit Code: 137`. Check real-time usage if the pod stays up long enough:
```bash
kubectl top pod <pod-name>
```

### Fix
Increase the memory limits (and adjust requests accordingly) in the Deployment manifest:
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"   # Increased from a too-restrictive limit (e.g., 128Mi)
    cpu: "500m"
```
Apply the changes:
```bash
kubectl apply -f deployment.yaml
```

---

## Case 2: High Traffic & Auto Scaling (`HPA`)

### Symptoms
* Application latency spikes or drops requests under sudden load.
* Pod replica count remains static despite high CPU/memory consumption.

### Root Causes
1. No **Horizontal Pod Autoscaler (HPA)** is configured.
2. **Metrics Server** is missing or unhealthy in the cluster.
3. Pod containers lack `resources.requests` (HPA cannot calculate utilization percentages without baseline CPU/memory requests).

### Diagnosis
```bash
kubectl get hpa
kubectl describe hpa <hpa-name>
kubectl top nodes   # Verifies if Metrics Server is working
```
Look for `<unknown>` in the `TARGETS` column of `kubectl get hpa`.

### Fix
1. Ensure the **Metrics Server** is installed and running in `kube-system`.
2. Define CPU/Memory **requests** on your Deployment pods.
3. Create or update the HPA resource:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

## Case 3: Application Not Accessible via Browser

### Symptoms
* Pods are `Running` and `Ready`, yet accessing the external URL or NodePort results in `Connection Refused`, `502 Bad Gateway`, or a timeout.

### Root Causes
1. **Service Selector Mismatch:** The Service `spec.selector` labels do not match the Pod template labels.
2. **Port Mismatch:** The Service `targetPort` does not match the actual port the container listens on (`containerPort`).
3. **Ingress / Firewall / NetworkPolicy:** Misconfigured Ingress routing rules or restrictive NetworkPolicies blocking ingress traffic.

### Diagnosis
Check if the Service has actually discovered any Pod IPs:
```bash
kubectl get endpoints <service-name>
```
*If `ENDPOINTS` shows `<none>`, your Service selector does not match your Pod labels.*

Inspect Service and Ingress details:
```bash
kubectl describe svc <service-name>
kubectl describe ingress <ingress-name>
```

### Fix
Align the Service `selector` with the Deployment's `spec.template.metadata.labels`, and verify `targetPort`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-app-svc
spec:
  type: LoadBalancer # or NodePort / ClusterIP (with Ingress)
  selector:
    app: web-app     # Must match Pod labels exactly
  ports:
    - protocol: TCP
      port: 80         # Port exposed by the Service
      targetPort: 8080 # Port your application listens on inside the container
```

---

## Case 4: `ImagePullBackOff` Error

### Symptoms
* Pod stays in `ErrImagePull` or `ImagePullBackOff` status and never starts.

### Root Causes
1. Typo in the container image name or tag (e.g., `ngnix:latest` or non-existent version tag).
2. Pulling from a **private container registry** without valid credentials (`imagePullSecrets`).
3. Registry rate limits (e.g., Docker Hub anonymous pull limits) or network/DNS issues on the worker node.

### Diagnosis
```bash
kubectl describe pod <pod-name>
```
Check the `Events` section at the bottom for exact error messages such as `manifest unknown` or `pull access denied`.

### Fix
1. **Fix image name/tag** in the Deployment:
   ```bash
   kubectl set image deployment/<deployment-name> <container-name>=<correct-image>:<tag>
   ```

2. **For private registries**, create a Docker registry secret and reference it in the Pod spec:
   ```bash
   kubectl create secret docker-registry regcred \
     --docker-server=<your-registry-server> \
     --docker-username=<your-username> \
     --docker-password=<your-password>
   ```
   ```yaml
   spec:
     imagePullSecrets:
       - name: regcred
     containers:
       - name: app
         image: private-registry.example.com/my-app:1.0.0
   ```

---

## Case 5: Readiness Probe Failing

### Symptoms
* Pod status shows `Running`, but `READY` stays `0/1`.
* The Service does not route any traffic to the pod (pod IP is excluded from `Endpoints`).

### Root Causes
1. Wrong HTTP path, port, or command defined in `readinessProbe`.
2. Application takes longer to initialize than `initialDelaySeconds` + `failureThreshold * periodSeconds`.
3. Upstream dependency (e.g., database connection) required for the health endpoint is unreachable.

### Diagnosis
```bash
kubectl describe pod <pod-name>
```
Look for event warnings like: `Readiness probe failed: HTTP probe failed with statuscode: 404` or `connection refused`.

### Fix
Verify the health endpoint inside the pod (`kubectl exec -it <pod-name> -- curl localhost:<port>/health`) and tune the probe parameters in the Deployment:
```yaml
readinessProbe:
  httpGet:
    path: /healthz     # Ensure this endpoint exists and returns HTTP 200-399
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
```

---

## Case 6: Pods Evicted Due to `DiskPressure`

### Symptoms
* Pods show status `Evicted`.
* `kubectl describe node <node-name>` shows condition `DiskPressure = True`.
* New pods fail to schedule onto the affected node.

### Root Causes
1. Node root filesystem or container runtime storage (`/var/lib/docker` or `/var/lib/containerd`) exceeded kubelet eviction thresholds (commonly 85%–90% disk usage).
2. Excessive container logs, uncleaned unused container images, or pods writing large temporary files to `emptyDir` / ephemeral storage without limits.

### Diagnosis
```bash
kubectl get nodes
kubectl describe node <node-name> | grep -A 5 Conditions
```
SSH into the affected worker node to inspect disk usage:
```bash
df -h
du -sh /var/log/* /var/lib/containerd/* 2>/dev/null
```

### Fix
1. **Immediate cleanup on the node:** Remove unused images and stopped containers:
   ```bash
   crictl rmi --prune   # For containerd/CRI-O
   # or: docker system prune -af
   ```

2. **Prevent recurrence:** Set `ephemeral-storage` requests and limits on pods so a single noisy pod gets evicted before starving the entire node:
   ```yaml
   resources:
     requests:
       ephemeral-storage: "1Gi"
     limits:
       ephemeral-storage: "2Gi"
   ```

3. **Clean up evicted pod objects** left behind in the namespace:
   ```bash
   kubectl get pods --field-selector=status.phase=Failed -o name | xargs kubectl delete
   ```

---

## Case 7: Deployment Rollout Stuck

### Symptoms
* After updating a Deployment, new pods stay in `Pending`, `ContainerCreating`, or `CrashLoopBackOff`, while old pods remain active (or rollout hangs indefinitely).

### Root Causes
1. **Insufficient Cluster Resources:** New pods are `Pending` due to `Insufficient cpu` or `Insufficient memory`.
2. **Broken New Version:** New ReplicaSet pods fail Readiness Probes or hit `ImagePullBackOff`, halting the `RollingUpdate` strategy (`maxUnavailable` / `maxSurge` prevents killing remaining healthy pods).
3. **Strict `progressDeadlineSeconds`:** Rollout exceeded its deadline without making progress.

### Diagnosis
```bash
kubectl rollout status deployment/<deployment-name>
kubectl get rs   # Inspect both the old and new ReplicaSets
kubectl describe pod <new-pod-name>
```

### Fix
1. **Immediate mitigation (Rollback to previous working version):**
   ```bash
   kubectl rollout undo deployment/<deployment-name>
   ```

2. **Resolve root cause:** Fix the broken image tag, probe configuration, or scale up cluster nodes/free up resources, then re-trigger the deployment.

---

## Quick Reference Cheat Sheet

| Symptom / Error | Primary Command | Common Root Cause | Quick Fix |
| :--- | :--- | :--- | :--- |
| **`OOMKilled` (Exit 137)** | `kubectl describe pod <pod>` | Memory usage > `resources.limits.memory` | Increase memory `limits` |
| **HPA shows `<unknown>`** | `kubectl describe hpa <hpa>` | Missing Metrics Server or pod `requests` | Install Metrics Server & add CPU/Mem `requests` |
| **App unreachable** | `kubectl get endpoints <svc>` | Label selector or `targetPort` mismatch | Match Service `selector` to Pod labels & fix port |
| **`ImagePullBackOff`** | `kubectl describe pod <pod>` | Wrong image/tag or missing registry secret | Fix image tag or attach `imagePullSecrets` |
| **`Running` but `0/1 Ready`** | `kubectl describe pod <pod>` | Failing `readinessProbe` path/port/timing | Fix health check path/port or raise `initialDelaySeconds` |
| **Pod `Evicted`** | `kubectl describe node <node>` | Node `DiskPressure` (full disk/ephemeral storage) | Prune unused images on node & set `ephemeral-storage` limits |
| **Rollout Stuck** | `kubectl rollout status deploy/<name>` | Insufficient cluster CPU/Mem or bad new release | Run `kubectl rollout undo deploy/<name>` & fix issue |