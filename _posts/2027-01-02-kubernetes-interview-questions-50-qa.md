---
title: "50 Kubernetes Interview Questions & Answers: A Practical Troubleshooting Guide"
date: 2027-01-02 08:00:00 +0100
categories: [Tech, Kubernetes, Career]
tags: [kubernetes, interview, troubleshooting, sre, devops, kubectl]
toc: true
---
{% raw %}
Interview questions in Kubernetes are rarely about definitions. They are about **what you do when something is broken**. This guide collects 50 questions in the style of real senior interviews – each with a structured answer, the commands you would run, and the takeaway.

The questions are grouped into five categories:

1. Deployment & Rollout
2. Networking & DNS
3. Storage & StatefulSets
4. Security & RBAC
5. Operations & Troubleshooting

---

## 1. Deployment & Rollout

### Q1: A Deployment rollout is stuck at 3 of 10 Pods Ready. Users still get traffic. How do you debug it without making it worse?

1. **Protect traffic first.** Confirm old ReplicaSet pods are still Ready and serving; check error rate and latency; pause the rollout if it is eating capacity. Do not delete old pods to "force" progress.
2. **Get the rollout picture.** Run `kubectl rollout status`, `kubectl get deploy,rs,pods -o wide`, and `kubectl describe deployment`. Note `maxSurge`, `maxUnavailable`, `progressDeadlineSeconds`, and which ReplicaSet owns the stuck pods.
3. **Split the stuck pods by state.**
   - `Pending` → scheduling: node capacity, taints, affinity, PVC, quota.
   - `ImagePullBackOff` → registry, tag, or pull secret.
   - `CrashLoopBackOff` → app starts and dies; `kubectl logs --previous`.
   - `Running` but not Ready → readiness probe, port, or dependency checks failing.
4. **Read events before changing anything.** `kubectl describe pod` shows FailedScheduling, probe failures, OOMKilled, and mount errors with timestamps. Correlate the first failure with the image, config, secret, or resource change in this release.
5. **Fix the cause, not the signal.** Do not just raise probe timeouts or mark pods Ready. If it is capacity, scale nodes or fix requests. If it is a bad config or image, roll back with `kubectl rollout undo` and verify the old version recovers fully.
6. **Verify and close the loop.** Watch Ready count reach 10/10, endpoints update, and user-facing errors stay flat. Add an alert on rollout progress stalled and a pre-release check for the failure you just found.

**Takeaway:** Ready is a signal. Read why it is false before you touch the rollout.

---

### Q2: A rollout is stuck at 0 of 5 Pods Ready and the old pods are still running. What do you check first?

1. `kubectl rollout status deployment/<name>` – is it `ProgressDeadlineExceeded`?
2. `kubectl get rs` – which ReplicaSet has the new pods?
3. `kubectl describe pod <new-pod>` – Events section first.
4. Check `maxSurge`/`maxUnavailable` – is the rollout allowed to proceed?
5. Check readiness probe – is the new pod failing it?
6. If the new version is broken, `kubectl rollout undo` and verify.

**Takeaway:** The old pods are your safety net. Do not delete them until the new ones are proven.

---

### Q3: A rollout is progressing but very slowly. How do you diagnose it?

1. Check `kubectl get pods -w` – are pods cycling?
2. Check `kubectl describe deployment` – `progressDeadlineSeconds` and events.
3. Check node capacity – is the scheduler waiting for resources?
4. Check image pull times – large images or slow registry?
5. Check readiness probe `initialDelaySeconds` – is it too conservative?
6. Check `kubectl get events --sort-by=.lastTimestamp` for patterns.

**Takeaway:** Slow rollouts are usually capacity or probe timing – not a bug in the app.

---

### Q4: A Deployment has `maxUnavailable: 0` and `maxSurge: 1`, but the rollout is stuck. Why?

1. With `maxUnavailable: 0`, the old pods cannot be terminated until new ones are Ready.
2. If the new pod never becomes Ready, the rollout cannot proceed.
3. Check the readiness probe – is it failing?
4. Check `kubectl describe pod` – is the pod Pending (no capacity for the surge pod)?
5. Check resource requests – is the cluster full?
6. Either fix the readiness issue or temporarily allow `maxUnavailable: 1` if capacity is the constraint.

**Takeaway:** `maxUnavailable: 0` is safe but can deadlock if the new pod cannot become Ready.

---

### Q5: A Deployment rollout is stuck and you need to roll back urgently. What is the exact sequence?

1. `kubectl rollout undo deployment/<name>` – rolls back to the previous revision.
2. `kubectl rollout status deployment/<name>` – verify it completes.
3. `kubectl get pods` – confirm old pods are running.
4. Check error rate and latency – confirm traffic is healthy.
5. `kubectl rollout history deployment/<name>` – note the revision you rolled back from.
6. Investigate the failed revision offline – do not retry until you know why.

**Takeaway:** Rollback is a controlled recovery, not a defeat. Practice it before you need it.

---

### Q6: A rollout is stuck at 3 of 10 Pods Ready. You suspect the readiness probe is too aggressive. How do you confirm without changing production?

1. `kubectl describe pod <pod>` – look for `Readiness probe failed` events.
2. Check the probe configuration: `httpGet` path, port, `initialDelaySeconds`, `timeoutSeconds`, `periodSeconds`, `failureThreshold`.
3. Exec into the pod: `kubectl exec -it <pod> -- curl localhost:<port>/health` – does it respond?
4. Compare with the old pods – are they using the same probe?
5. Check application startup time – does it exceed `initialDelaySeconds`?
6. If confirmed, adjust the probe in a staging environment first, then roll out.

**Takeaway:** A failing readiness probe is a configuration mismatch, not a Kubernetes bug.

---

### Q7: A rollout is stuck at 3 of 10 Pods Ready. The new pods are Running but not Ready. What is the most likely cause?

1. Readiness probe failing – check `kubectl describe pod`.
2. Application not listening on the expected port.
3. Dependency not available (database, cache, external API).
4. Missing environment variable or ConfigMap.
5. Resource limits too low – application is slow to start.
6. Check `kubectl logs <pod>` for startup errors.

**Takeaway:** Running ≠ Ready. The readiness probe is the gate between them.

---

### Q8: A rollout is stuck at 3 of 10 Pods Ready. The new pods are in `Pending`. What do you check?

1. `kubectl describe pod <pod>` – Events section shows `FailedScheduling`.
2. Check node capacity: `kubectl describe nodes` – CPU/memory available?
3. Check taints and tolerations – is the pod tolerating the node taints?
4. Check node affinity/anti-affinity – is the pod constrained to specific nodes?
5. Check PVCs – is a PersistentVolumeClaim pending?
6. Check ResourceQuota – is the namespace quota exhausted?

**Takeaway:** Pending means the scheduler cannot place the pod. The event tells you why.

---

### Q9: A rollout is stuck at 3 of 10 Pods Ready. The new pods are in `ImagePullBackOff`. What do you check?

1. `kubectl describe pod <pod>` – exact image reference and error message.
2. Does the image exist in the registry? Check tag and repository name.
3. Is the imagePullSecret configured and valid?
4. Can the node reach the registry? Check network policies and firewall.
5. Is the registry rate-limiting?
6. Fix the image reference or secret, then delete the stuck pods to retry.

**Takeaway:** ImagePullBackOff is almost always image name, tag, or credentials.

---

### Q10: A rollout is stuck at 3 of 10 Pods Ready. The new pods are in `CrashLoopBackOff`. What do you check?

1. `kubectl logs <pod> --previous` – logs from the last crash.
2. `kubectl describe pod <pod>` – exit code (137 = OOMKilled, 1 = app error).
3. Check resource limits – is memory too low?
4. Check liveness probe – is it killing the pod too aggressively?
5. Check application config – missing env var, wrong entrypoint?
6. Fix the cause, then `kubectl rollout restart deployment/<name>`.

**Takeaway:** CrashLoopBackOff means the app starts and dies. The previous logs tell you why.

---

## 2. Networking & DNS

### Q11: A Service has no endpoints. How do you debug it?

1. `kubectl get endpoints <service>` – is it empty?
2. `kubectl get pods --show-labels` – do the pod labels match the Service selector?
3. `kubectl describe service <service>` – check the selector.
4. Are the pods Ready? Only Ready pods are added to endpoints.
5. Check namespace – is the Service in the same namespace as the pods?
6. Fix the selector or the pod labels, then verify endpoints populate.

**Takeaway:** A Service without endpoints is a label mismatch – not a networking problem.

---

### Q12: A pod cannot resolve DNS. How do you debug it?

1. `kubectl exec -it <pod> -- nslookup kubernetes.default` – does it resolve?
2. Check CoreDNS pods: `kubectl get pods -n kube-system -l k8s-app=kube-dns`.
3. Check CoreDNS logs: `kubectl logs -n kube-system -l k8s-app=kube-dns`.
4. Check the pod's `/etc/resolv.conf` – is the nameserver correct?
5. Check Network Policies – is DNS (port 53) allowed?
6. Check the service name – is it in the same namespace?

**Takeaway:** DNS failures are usually CoreDNS health or Network Policy blocking port 53.

---

### Q13: A pod cannot reach an external API. How do you debug it?

1. `kubectl exec -it <pod> -- curl -v https://api.example.com` – what is the error?
2. Check egress Network Policies – is outbound traffic allowed?
3. Check the node's egress – does the node have internet access?
4. Check DNS resolution – does the external hostname resolve?
5. Check proxy settings – is `HTTP_PROXY` set correctly?
6. Check firewall/security groups – is outbound 443 allowed?

**Takeaway:** External connectivity is a chain: pod → network policy → node → firewall → internet.

---

### Q14: A pod cannot be reached from outside the cluster. How do you debug it?

1. `kubectl get svc <service>` – what type is it? (ClusterIP, NodePort, LoadBalancer)
2. `kubectl get endpoints <service>` – are there endpoints?
3. `kubectl describe ingress <ingress>` – is the host/path correct?
4. Check the ingress controller logs.
5. Check the load balancer – is it healthy and routing to the right target group?
6. Check network policies – is inbound traffic allowed?

**Takeaway:** External access is a chain: ingress → service → endpoints → pod.

---

### Q15: A pod is running but the Service returns 503. What do you check?

1. `kubectl get endpoints <service>` – are the pods Ready?
2. `kubectl describe pod <pod>` – is the readiness probe failing?
3. Check the Service port – does it match the container port?
4. Check the target port in the Service – is it correct?
5. Check the ingress controller – is it routing to the right Service?
6. Check the pod logs – is the app returning errors?

**Takeaway:** 503 from a Service usually means no Ready endpoints.

---

### Q16: A Network Policy is blocking traffic. How do you debug it?

1. `kubectl get networkpolicy -n <namespace>` – which policies exist?
2. `kubectl describe networkpolicy <name>` – what is allowed?
3. Check the pod labels – do they match the policy selector?
4. Check the policy types – ingress, egress, or both?
5. Test connectivity: `kubectl exec -it <pod> -- curl <target>`.
6. Temporarily allow all traffic to confirm the policy is the cause, then narrow it down.

**Takeaway:** Network Policies are default-deny once applied. Check both directions.

---

### Q17: A pod cannot reach a database in another namespace. How do you debug it?

1. Check the database Service – does it exist in the other namespace?
2. Check the DNS name – is it `<service>.<namespace>.svc.cluster.local`?
3. Check Network Policies in both namespaces – is cross-namespace traffic allowed?
4. Check the database pod – is it Ready and listening?
5. Check credentials – is the connection string correct?
6. Test from the pod: `kubectl exec -it <pod> -- nc -zv <db-host> <port>`.

**Takeaway:** Cross-namespace traffic needs DNS, Network Policy, and the Service to all line up.

---

### Q18: A pod is getting `connection refused` when calling another service. What do you check?

1. Is the target Service running? `kubectl get svc <name>`.
2. Are there endpoints? `kubectl get endpoints <name>`.
3. Is the target port correct? Check `kubectl describe svc <name>`.
4. Is the target pod listening on that port? `kubectl exec -it <pod> -- ss -tulpn`.
5. Is a Network Policy blocking the traffic?
6. Is the target pod Ready?

**Takeaway:** Connection refused means the target is reachable but not listening – or the port is wrong.

---

### Q19: A pod is getting `connection timed out` when calling another service. What do you check?

1. Is the target Service reachable? `kubectl exec -it <pod> -- nc -zv <host> <port>`.
2. Is a Network Policy dropping packets? Check policies in both namespaces.
3. Is the target pod running? `kubectl get pods -n <namespace>`.
4. Is the DNS resolution working? `nslookup <service>`.
5. Is the node's network healthy? Check CNI logs.
6. Is a firewall or security group blocking traffic?

**Takeaway:** Timeout means packets are being dropped – usually a Network Policy or firewall.

---

### Q20: A pod cannot reach the Kubernetes API server. How do you debug it?

1. `kubectl exec -it <pod> -- curl -k https://kubernetes.default.svc` – does it respond?
2. Check the service account token – is it mounted?
3. Check RBAC – does the service account have permissions?
4. Check Network Policies – is egress to the API server allowed?
5. Check the API server endpoint – is it reachable from the node?
6. Check the kubelet logs – is the pod's network namespace healthy?

**Takeaway:** API server access is RBAC + network policy + service account token.

---

## 3. Storage & StatefulSets

### Q21: A StatefulSet pod is stuck in Pending because of a PVC. How do you debug it?

1. `kubectl get pvc -n <namespace>` – what is the status? (Pending, Bound, Lost)
2. `kubectl describe pvc <name>` – Events section shows why it is not binding.
3. Check the StorageClass – does it exist and is it the default?
4. Check the provisioner – is it running? `kubectl get pods -n <storage-namespace>`.
5. Check capacity – is the storage backend full?
6. Check the access mode – is the PVC requesting RWO/RWX correctly?

**Takeaway:** A Pending PVC is a provisioning problem – the event tells you which layer failed.

---

### Q22: A pod is stuck in `ContainerCreating` because of a volume mount. What do you check?

1. `kubectl describe pod <pod>` – Events section shows mount errors.
2. `kubectl get pvc` – is the PVC Bound?
3. Check the volume mount path – does it exist in the container?
4. Check the volume type – is it a ConfigMap, Secret, PVC, or hostPath?
5. Check the node – is the volume attached to the node?
6. Check the CSI driver logs – is the mount failing?

**Takeaway:** ContainerCreating with a volume error means the storage layer failed – not the app.

---

### Q23: A database pod is running but data is lost after a restart. What do you check?

1. Is the database using a PersistentVolume? `kubectl get pod <pod> -o yaml` – check volumes.
2. Is the PVC Bound and mounted at the right path?
3. Is the database writing to the mounted path, not to the container filesystem?
4. Check the StatefulSet `volumeClaimTemplates` – is it configured?
5. Check the storage class reclaim policy – is it `Delete` or `Retain`?
6. Check the database logs – is it writing to a temporary directory?

**Takeaway:** Data loss on restart means the database was not writing to a persistent volume.

---

### Q24: A StatefulSet pod is stuck in `Terminating`. How do you debug it?

1. `kubectl describe pod <pod>` – check the finalizers.
2. `kubectl get pod <pod> -o yaml` – look at `metadata.finalizers`.
3. Check the PV – is it still attached to the node?
4. Check the node – is the kubelet healthy?
5. Check the CSI driver – is it failing to detach the volume?
6. If stuck, remove the finalizer manually (carefully) and verify data integrity.

**Takeaway:** Terminating stuck is usually a finalizer or a volume detach problem.

---

### Q25: A PVC is in `Lost` state. What does that mean and what do you do?

1. `Lost` means the PV was deleted or is no longer bound to the PVC.
2. Check `kubectl get pv` – is the PV still there?
3. Check the storage backend – was the volume deleted?
4. If the data is critical, restore from backup.
5. Recreate the PVC and PV if needed.
6. Prevent this with `Retain` reclaim policy for critical volumes.

**Takeaway:** Lost PVC means the storage backend lost the volume – backups are your only recovery.

---

### Q26: A pod is running out of disk space. How do you debug it?

1. `kubectl exec -it <pod> -- df -h` – which mount is full?
2. `kubectl exec -it <pod> -- du -sh /path/*` – what is consuming space?
3. Check the ephemeral storage limit – is the pod hitting it?
4. Check the node disk – is the node full? `kubectl describe node`.
5. Check logs – is the app writing too much to disk?
6. Increase the volume size or clean up logs/data.

**Takeaway:** Disk pressure is either app logs, ephemeral storage, or node capacity.

---

### Q27: A pod is evicted due to disk pressure. How do you prevent it?

1. Check `kubectl describe pod` – why was it evicted?
2. Check node disk usage: `kubectl describe node <node>`.
3. Check ephemeral storage requests/limits – are they set?
4. Configure log rotation – `containerLogMaxSize` and `containerLogMaxFiles`.
5. Clean up unused images – configure image garbage collection.
6. Set `ephemeral-storage` requests/limits for pods that write to disk.

**Takeaway:** Eviction is the kubelet protecting the node – fix the disk consumer, not the pod.

---

### Q28: A pod cannot mount a ConfigMap. What do you check?

1. `kubectl get configmap <name> -n <namespace>` – does it exist?
2. Is it in the same namespace as the pod?
3. Check the volume mount path – does it match the ConfigMap key?
4. Check the pod spec – is the volume defined correctly?
5. Check the pod events – `kubectl describe pod`.
6. Check if the ConfigMap was updated after the pod started – mounted ConfigMaps update eventually, but env vars do not.

**Takeaway:** ConfigMap mount failures are usually namespace mismatch or wrong key.

---

### Q29: A pod cannot mount a Secret. What do you check?

1. `kubectl get secret <name> -n <namespace>` – does it exist?
2. Is it in the same namespace?
3. Check the secret type – is it `Opaque` or `kubernetes.io/tls`?
4. Check the volume mount path and key.
5. Check the pod events.
6. Check RBAC – does the service account have permission to read the secret?

**Takeaway:** Secret mount failures are namespace, key, or RBAC – same as ConfigMap, plus permissions.

---

### Q30: A StatefulSet pod is not getting a stable network identity. What do you check?

1. Is the StatefulSet using `serviceName`? Check the spec.
2. Is the headless Service created? `kubectl get svc <serviceName>`.
3. Is the headless Service selecting the StatefulSet pods?
4. Check the pod's hostname – `kubectl exec -it <pod> -- hostname`.
5. Check DNS – `nslookup <pod>.<serviceName>.<namespace>.svc.cluster.local`.
6. Check the Service – is `clusterIP: None` set for headless?

**Takeaway:** StatefulSet network identity requires a headless Service with the right selector.

---

## 4. Security & RBAC

### Q31: A pod is running as root. How do you fix it?

1. Check the pod spec – `securityContext.runAsNonRoot: true`.
2. Check the container image – does it have a non-root user?
3. Add `runAsUser` and `runAsGroup` to the securityContext.
4. Set `allowPrivilegeEscalation: false`.
5. Drop all capabilities: `capabilities.drop: ["ALL"]`.
6. Verify with `kubectl exec -it <pod> -- id`.

**Takeaway:** Running as root is a default, not a requirement – fix it in the securityContext.

---

### Q32: A ServiceAccount has too many permissions. How do you reduce them?

1. `kubectl get clusterrolebinding,rolebinding -A | grep <sa-name>` – what is bound?
2. `kubectl describe clusterrole <name>` – what permissions?
3. Identify the minimum required – verbs, resources, namespaces.
4. Create a new Role/ClusterRole with only those permissions.
5. Bind the ServiceAccount to the new Role.
6. Remove the old binding and verify the app still works.

**Takeaway:** Least privilege is a process – start from what is needed, not from what is granted.

---

### Q33: A pod can read secrets it should not. How do you debug it?

1. `kubectl auth can-i get secrets --as=system:serviceaccount:<namespace>:<sa>` – does it have permission?
2. Check the Role/ClusterRole bindings for the ServiceAccount.
3. Check the pod's `serviceAccountName` – is it the right one?
4. Check if the secret is mounted as a volume – is it needed?
5. Check RBAC for other pods in the namespace – are they using the same SA?
6. Create a dedicated ServiceAccount with minimal permissions for each workload.

**Takeaway:** If a pod can read secrets it should not, the ServiceAccount has too much RBAC.

---

### Q34: A pod is running with `privileged: true`. How do you fix it?

1. Check why it needs privileged – is it a CNI, storage, or monitoring agent?
2. If it is an app pod, remove `privileged: true` and test.
3. Use specific capabilities instead of privileged: `capabilities.add: ["NET_ADMIN"]`.
4. Use `securityContext` with `allowPrivilegeEscalation: false`.
5. If it is a system pod, use a dedicated namespace and PodSecurityPolicy/Admission.
6. Verify with `kubectl get pod <pod> -o yaml`.

**Takeaway:** Privileged is almost never needed for application pods – use specific capabilities.

---

### Q35: A pod cannot pull an image from a private registry. What do you check?

1. `kubectl describe pod <pod>` – the error message.
2. Is `imagePullSecrets` set in the pod spec?
3. Does the secret exist in the namespace? `kubectl get secret <name>`.
4. Is the secret type `kubernetes.io/dockerconfigjson`?
5. Are the credentials correct? Test with `docker login`.
6. Is the registry reachable from the node?

**Takeaway:** Private registry pulls need the right secret, in the right namespace, with the right type.

---

### Q36: A pod is failing the PodSecurity admission. How do you debug it?

1. `kubectl describe pod <pod>` – look for PodSecurity violations.
2. Check the namespace labels – what PodSecurity level is enforced?
3. Check the pod spec – `securityContext`, `privileged`, `hostNetwork`, `hostPath`.
4. Fix the pod spec to comply with the level.
5. If the pod needs elevated privileges, use a dedicated namespace with a lower level.
6. Verify with `kubectl get namespace <ns> -o yaml`.

**Takeaway:** PodSecurity admission is namespace-level – check the labels before the pod.

---

### Q37: A pod is using a hostPath volume. Is that a security risk?

1. Yes – hostPath mounts a directory from the node into the pod.
2. It can expose node filesystem, secrets, or other pods' data.
3. Check the pod spec – is hostPath used?
4. Check the path – is it a sensitive directory?
5. Replace with a PVC or ConfigMap if possible.
6. If hostPath is required (e.g., for node agents), restrict with `readOnly: true` and a specific path.

**Takeaway:** hostPath is a node-level access – use it only for node agents, never for apps.

---

### Q38: A pod is running with `hostNetwork: true`. What is the risk?

1. The pod shares the node's network namespace.
2. It can access node services, other pods' traffic, and the node's IP.
3. Check the pod spec – is `hostNetwork: true` needed?
4. If it is a CNI or monitoring agent, it may be required.
5. For app pods, remove it and use a Service instead.
6. Verify with `kubectl get pod <pod> -o yaml`.

**Takeaway:** hostNetwork is for node-level agents – not for application pods.

---

### Q39: A pod is running with `automountServiceAccountToken: true` but does not need the API. How do you fix it?

1. Check the pod spec – is `automountServiceAccountToken` set?
2. Set it to `false` if the pod does not call the Kubernetes API.
3. If the pod needs the API, use a dedicated ServiceAccount with minimal RBAC.
4. Verify with `kubectl exec -it <pod> -- ls /var/run/secrets/kubernetes.io/serviceaccount`.
5. Check the ServiceAccount – is it the default one?
6. Create a dedicated ServiceAccount per workload.

**Takeaway:** If a pod does not call the API, it does not need a token – disable automount.

---

### Q40: A pod can access the Kubernetes API with too many permissions. How do you debug it?

1. `kubectl auth can-i --list --as=system:serviceaccount:<ns>:<sa>` – what can it do?
2. Check the Role/ClusterRole bindings.
3. Check the ServiceAccount – is it the default?
4. Check the pod spec – is `serviceAccountName` set correctly?
5. Check if the pod needs API access at all – if not, disable automount.
6. Create a dedicated SA with minimal permissions.

**Takeaway:** API access is RBAC – list what the SA can do, then reduce it.

---

## 5. Operations & Troubleshooting

### Q41: A node is `NotReady`. How do you debug it?

1. `kubectl describe node <node>` – Conditions and Events.
2. SSH into the node – is it reachable?
3. Check kubelet: `systemctl status kubelet`.
4. Check kubelet logs: `journalctl -u kubelet -n 100`.
5. Check disk pressure, memory pressure, PID pressure.
6. Check the container runtime: `systemctl status containerd` or `docker`.

**Takeaway:** NotReady is a node-level problem – kubelet, runtime, or resources.

---

### Q42: A node is `Ready` but pods are being evicted. What do you check?

1. `kubectl describe node <node>` – Conditions (DiskPressure, MemoryPressure).
2. `kubectl get events --sort-by=.lastTimestamp` – eviction events.
3. Check node disk usage: `df -h`.
4. Check node memory: `free -m`.
5. Check kubelet eviction thresholds.
6. Fix the resource consumer or increase node capacity.

**Takeaway:** Eviction is the kubelet protecting the node – fix the resource, not the pod.

---

### Q43: A pod is `Pending` and no node can schedule it. How do you debug it?

1. `kubectl describe pod <pod>` – Events section: `FailedScheduling`.
2. Check node capacity: `kubectl describe nodes`.
3. Check taints and tolerations.
4. Check node affinity/anti-affinity.
5. Check PVCs – is a PVC pending?
6. Check ResourceQuota – is the namespace quota exhausted?

**Takeaway:** Pending means the scheduler cannot place the pod – the event tells you why.

---

### Q44: A pod is `Unknown`. What does that mean?

1. `Unknown` means the node running the pod is unreachable.
2. Check the node: `kubectl get nodes`.
3. Check kubelet on the node.
4. Check network connectivity to the node.
5. If the node is lost, the pod will be rescheduled by the controller.
6. Check `kubectl describe pod` for events.

**Takeaway:** Unknown = node communication lost – check the node first.

---

### Q45: A pod is `Terminating` for a long time. How do you debug it?

1. `kubectl describe pod <pod>` – check finalizers and events.
2. `kubectl get pod <pod> -o yaml` – `metadata.finalizers`.
3. Check if the pod has a `terminationGracePeriodSeconds` that is too long.
4. Check if a finalizer is stuck (e.g., a controller not responding).
5. Check the node – is kubelet healthy?
6. If needed, remove the finalizer manually (carefully).

**Takeaway:** Terminating stuck is usually a finalizer or a graceful shutdown issue.

---

### Q46: A pod is `Completed` but you expected it to keep running. What do you check?

1. `kubectl describe pod <pod>` – check the container exit code.
2. `kubectl logs <pod>` – what did the app do?
3. Is the pod a Job or a Deployment?
4. Check the container command – did it exit successfully?
5. Check the restart policy – `Always`, `OnFailure`, `Never`.
6. If it is a Deployment, the pod should restart – check the ReplicaSet.

**Takeaway:** Completed means the container exited 0 – check if that is expected.

---

### Q47: A pod is `OOMKilled`. How do you debug it?

1. `kubectl describe pod <pod>` – look for `OOMKilled` in Last State.
2. Check the memory limit – is it too low?
3. Check the app's memory usage – `kubectl top pod`.
4. Check the logs – did the app allocate too much?
5. Increase the memory limit or fix the app's memory leak.
6. Monitor memory usage over time to find the pattern.

**Takeaway:** OOMKilled means the container hit its memory limit – raise it or fix the leak.

---

### Q48: A pod is `Evicted` and you do not know why. How do you debug it?

1. `kubectl describe pod <pod>` – look for the eviction reason.
2. Check node conditions: `kubectl describe node`.
3. Check events: `kubectl get events --sort-by=.lastTimestamp`.
4. Check disk pressure, memory pressure, PID pressure.
5. Check the pod's resource requests – is it requesting too much?
6. Fix the node resource or the pod's requests.

**Takeaway:** Eviction is the kubelet protecting the node – check the node conditions.

---

### Q49: A pod is `CrashLoopBackOff`. How do you debug it?

1. `kubectl logs <pod> --previous` – logs from the last crash.
2. `kubectl describe pod <pod>` – exit code (137 = OOMKilled, 1 = app error).
3. Check the container command – is it correct?
4. Check environment variables – are they set?
5. Check the config – is it valid?
6. Fix the cause, then `kubectl rollout restart deployment/<name>`.

**Takeaway:** CrashLoopBackOff means the app starts and dies – the previous logs tell you why.

---

### Q50: A pod is `ImagePullBackOff`. How do you debug it?

1. `kubectl describe pod <pod>` – exact image reference and error.
2. Does the image exist in the registry?
3. Is the imagePullSecret configured?
4. Can the node reach the registry?
5. Is the registry rate-limiting?
6. Fix the image reference or secret, then delete the pod to retry.

**Takeaway:** ImagePullBackOff is almost always image name, tag, or credentials.

---

## Final Thoughts

These 50 questions cover the scenarios that come up in real senior interviews – not definitions, but decisions under pressure. The common thread: **read the signal before you act.** A Pod is not "broken" – it is telling you something. Your job is to read it correctly.

If you are preparing for a Kubernetes interview, practice the commands. If you are already in production, practice the rollbacks.

**Which question would you add to this list? Let me know in the comments.**
{% endraw %}
