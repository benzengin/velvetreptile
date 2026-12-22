---
title: "Understanding the OpenShift Pod Lifecycle: From Creation to Termination"
description: "A practical guide to Kubernetes and OpenShift Pod lifecycle, scheduling, container startup, health checks, termination, and real-world troubleshooting with oc commands."
date: 2026-12-22 08:30:00 +0100
categories: [Kubernetes, OpenShift, Troubleshooting]
tags: [kubernetes, openshift, pods, pod-lifecycle, oc, kubectl, devops, troubleshooting, containers]
---

# Understanding the OpenShift Pod Lifecycle: From Creation to Termination

Every OpenShift engineer must understand how a Pod moves through its lifecycle.

At first glance, the process looks straightforward:

```text
Pod Created
     |
     v
  Pending
     |
     v
  Running
   /    \
  v      v
Succeeded Failed
```

But what happens between these stages?

Why does a Pod remain in `Pending`? Why does a container repeatedly restart? What causes `ImagePullBackOff`, `CrashLoopBackOff`, or `OOMKilled`? And how can we identify the actual root cause instead of simply deleting and recreating the Pod?

Understanding Pod states is relatively easy. Understanding why a Pod enters a particular state is the real operational skill.

In this guide, we will explore the Pod lifecycle from an infrastructure and troubleshooting perspective. We will use OpenShift's `oc` command-line interface to inspect Pods, analyze events, examine container logs, and investigate common production failures.

The objective is to develop a systematic troubleshooting approach that can be applied to real enterprise clusters.

## 1. Understanding the Pod Lifecycle

A Pod is the smallest deployable unit in Kubernetes and OpenShift.

It represents one or more containers that share resources such as networking and, when configured, storage volumes.

Pods are designed to be relatively ephemeral. They can be created, replaced, restarted, or removed during normal cluster operations.

Understanding their lifecycle helps engineers distinguish between expected behaviour and genuine operational problems.

### 1.1 What Happens When a Pod Is Created?

When a user creates a Pod directly or deploys an application through a higher-level resource such as a Deployment, the Kubernetes API server receives the requested configuration.

The API server validates the request and stores the accepted object in the cluster's data store.

The scheduler then evaluates available nodes and selects an appropriate location for the Pod.

The selected node's kubelet takes responsibility for preparing the Pod and starting its containers.

Several components participate in this process:

- **API Server:** Accepts and validates the Pod specification.
- **Scheduler:** Selects a suitable worker node.
- **Kubelet:** Manages the Pod on its assigned node.
- **Container Runtime:** Creates and executes containers.
- **CNI Plugin:** Provides the Pod's network connectivity.
- **CSI Drivers:** Provide persistent storage when required.

In OpenShift, these components operate as part of the Kubernetes platform, with additional OpenShift-specific operators and integrations.

### Example: Creating a Pod and Observing Its Lifecycle

Create a simple Pod:

```bash
oc run lifecycle-demo \
  --image=nginx:1.27 \
  --port=80
```

Check its status:

```bash
oc get pods
```

You might initially see:

```text
NAME             READY   STATUS    RESTARTS   AGE
lifecycle-demo   0/1     Pending   0          2s
```

After scheduling and container startup:

```text
NAME             READY   STATUS    RESTARTS   AGE
lifecycle-demo   1/1     Running   0          15s
```

Inspect the Pod:

```bash
oc describe pod lifecycle-demo
```

Pay attention to:

- Node assignment.
- Container image.
- Container state.
- Readiness information.
- Events at the bottom of the output.

**Workflow:**

1. Create the Pod.
2. Observe its initial status.
3. Check whether a node has been assigned.
4. Inspect container startup information.
5. Review the Pod events.
6. Confirm that the Pod reaches `Running`.

This simple exercise introduces the relationship between the API server, scheduler, kubelet, and container runtime.

### 1.2 Understanding the Five Official Pod Phases

Kubernetes defines five Pod phases.

| Phase | Meaning |
|---|---|
| `Pending` | The Pod has been accepted, but one or more containers are not yet ready to run. |
| `Running` | The Pod is assigned to a node and its containers have been created; at least one is running or starting. |
| `Succeeded` | All containers completed successfully and will not be restarted. |
| `Failed` | All containers terminated, and at least one failed. |
| `Unknown` | The cluster cannot determine the Pod's current state. |

It is important not to confuse Pod phases with the status labels shown by `oc get pods`.

For example:

- `CrashLoopBackOff` describes a container repeatedly failing and being restarted with a backoff delay.
- `ImagePullBackOff` indicates repeated image retrieval failures with increasing retry delays.
- `Terminating` is a displayed status indicating that deletion is in progress.

These are not additional official Pod phases.

### Example: Inspecting Pod Phases

Display Pods with additional information:

```bash
oc get pods -o wide
```

For a more detailed view, query the Pod status:

```bash
oc get pod lifecycle-demo -o jsonpath='{.status.phase}{"\n"}'
```

You can also inspect the full status:

```bash
oc get pod lifecycle-demo -o yaml
```

Look for:

```yaml
status:
  phase: Running
```

The distinction matters because a Pod can have the phase `Running` while its application is not ready to receive traffic.

**Workflow:**

1. Identify the displayed status using `oc get pods`.
2. Retrieve the actual phase.
3. Inspect the container states.
4. Review the readiness conditions.
5. Determine whether the Pod is merely running or actually ready.

## 2. The Pending Phase: Scheduling and Container Preparation

The `Pending` phase is one of the most important stages to understand.

It means that Kubernetes has accepted the Pod, but one or more containers have not yet been prepared to run.

A Pod may remain pending because it has not been scheduled, or because its assigned node is still preparing its containers.

Typical causes include:

- Insufficient CPU or memory.
- Node selector mismatches.
- Untolerated taints.
- Unavailable persistent volumes.
- Image download delays.
- Storage attachment problems.
- Network or runtime preparation failures.

### 2.1 Understanding Pod Scheduling

The scheduler evaluates the Pod's requirements and identifies a suitable worker node.

It considers several factors:

- Available CPU and memory.
- Resource requests.
- Node selectors and affinity rules.
- Taints and tolerations.
- Scheduling constraints.
- Storage topology and other placement requirements.

If no node satisfies the Pod's requirements, the Pod remains unscheduled.

A common enterprise example is a workload requesting more memory than any available worker node can provide.

### Example: Troubleshooting an Unschedulable Pod

Create a Pod with an unrealistic memory request:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scheduling-demo
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      resources:
        requests:
          memory: "128Gi"
          cpu: "2"
```

Apply the configuration:

```bash
oc apply -f scheduling-demo.yaml
```

Inspect the Pod:

```bash
oc get pods
```

Then investigate:

```bash
oc describe pod scheduling-demo
```

You may find an event similar to:

```text
Warning  FailedScheduling
0/3 nodes are available:
Insufficient memory.
```

The scheduler is explaining why the Pod cannot be assigned to a node.

**Workflow:**

1. Check the Pod status.
2. Run `oc describe pod`.
3. Locate the `Events` section.
4. Identify the scheduling failure.
5. Inspect available node resources.
6. Review resource requests and placement constraints.
7. Correct the Pod specification.

Useful commands:

```bash
oc get nodes
oc describe nodes
oc adm top nodes
oc get pods -o wide
```

The key lesson is that deleting an unschedulable Pod does not solve a resource allocation problem. The underlying scheduling requirements must be corrected.

### 2.2 Understanding Image Pulling and Container Preparation

After a Pod is scheduled, the kubelet prepares the containers.

One of its responsibilities is retrieving the required container images.

If the image cannot be downloaded, the container cannot start.

Common causes include:

- Incorrect image name or tag.
- Private registry authentication failures.
- Registry connectivity problems.
- Missing image pull secrets.
- Registry certificate or TLS problems.
- Network restrictions.

### Example: Troubleshooting ImagePullBackOff

Create a Pod referencing a non-existent image:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: image-error-demo
spec:
  containers:
    - name: nginx
      image: nginx:does-not-exist
```

Apply it:

```bash
oc apply -f image-error-demo.yaml
```

Inspect the status:

```bash
oc get pods
```

You may see:

```text
NAME              READY   STATUS             RESTARTS
image-error-demo  0/1     ImagePullBackOff    0
```

Investigate:

```bash
oc describe pod image-error-demo
```

Look for events such as:

```text
Failed to pull image
ErrImagePull
ImagePullBackOff
```

**Workflow:**

1. Check the image name and tag.
2. Verify that the image exists in the registry.
3. Check whether the registry requires authentication.
4. Inspect the Pod's `imagePullSecrets`.
5. Verify registry connectivity and certificates.
6. Correct the image reference or authentication configuration.
7. Observe the next pull attempt.

For private registries, inspect the configured pull secret:

```bash
oc get pod image-error-demo \
  -o jsonpath='{.spec.imagePullSecrets}'
```

The important distinction is that an image retrieval problem is not necessarily an application problem. The container has not successfully started yet.

## 3. The Running Phase: Container Startup and Execution

Once the Pod has been assigned to a node and its containers have been created, it can enter the `Running` phase.

The kubelet works with the container runtime to start and manage the containers.

However, `Running` does not automatically mean that the application is healthy.

A container may be running while:

- The application is still initializing.
- A dependency is unavailable.
- The application is unable to serve requests.
- A readiness probe is failing.
- The application is repeatedly restarting.

This is why engineers must understand container states and Pod conditions in addition to the overall Pod phase.

### 3.1 Understanding Container States

Kubernetes tracks three primary container states:

| Container state | Meaning |
|---|---|
| `Waiting` | The container is waiting for an operation required before execution. |
| `Running` | The container is currently executing. |
| `Terminated` | The container has stopped, either successfully or unsuccessfully. |

A Pod can contain multiple containers, each with its own state.

For example, an application container and a sidecar container may have different startup or runtime conditions.

### Example: Inspecting Container States

Run:

```bash
oc describe pod lifecycle-demo
```

Look for the container information:

```text
Containers:
  nginx:
    State:          Running
    Ready:          True
    Restart Count:  0
```

To inspect the state programmatically:

```bash
oc get pod lifecycle-demo \
  -o jsonpath='{.status.containerStatuses[*].state}'
```

Inspect restart counts:

```bash
oc get pod lifecycle-demo \
  -o jsonpath='{.status.containerStatuses[*].restartCount}'
```

**Workflow:**

1. Identify the Pod.
2. Inspect each container.
3. Check the current container state.
4. Review restart counts.
5. Verify readiness.
6. Compare the container state with the overall Pod phase.

This is especially useful when troubleshooting multi-container Pods.

### 3.2 Understanding Init Containers

Init containers run before the application containers start.

They are useful for preparation tasks such as:

- Checking whether a required service is available.
- Preparing configuration files.
- Setting up shared directories.
- Performing initialization operations.

An application container does not start until its regular init containers have completed successfully.

### Example: Using an Init Container

Create the following manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
    - name: prepare
      image: busybox:1.36
      command:
        - sh
        - -c
        - echo "Preparing application environment"

  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Deploy the Pod:

```bash
oc apply -f init-demo.yaml
```

Inspect the Pod:

```bash
oc get pods
```

Review its startup events:

```bash
oc describe pod init-demo
```

Check the init container logs:

```bash
oc logs init-demo -c prepare
```

**Workflow:**

1. Create a Pod with an init container.
2. Observe the init container starting.
3. Inspect its logs.
4. Confirm that it completes.
5. Verify that the application container starts afterward.

If an init container fails repeatedly, the application container may never start.

This makes init container logs an important part of startup troubleshooting.

## 4. Health Checks: Knowing Whether an Application Is Healthy

A running container is not necessarily a healthy application.

Kubernetes provides three important probe types to monitor application health and startup behaviour.

- Startup probes.
- Liveness probes.
- Readiness probes.

Each probe serves a different purpose.

### 4.1 Startup Probes

A startup probe determines whether an application has completed its initialization.

It is especially useful for applications that require a long startup period.

When a startup probe is configured, Kubernetes delays liveness and readiness probe execution until the startup probe succeeds.

### 4.2 Liveness Probes

A liveness probe determines whether a container should be restarted.

For example, an application might become unresponsive because of an internal deadlock.

The container process may still exist, but the application can no longer make progress.

A failing liveness probe can cause the kubelet to restart the container.

### 4.3 Readiness Probes

A readiness probe determines whether an application is ready to receive traffic.

If readiness fails, Kubernetes removes the Pod from the ready endpoints used by Services.

The container can continue running while it is temporarily excluded from application traffic.

### Example: Configuring Application Probes

Create a Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: probe-demo
  template:
    metadata:
      labels:
        app: probe-demo
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80

          startupProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
            failureThreshold: 30

          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
            failureThreshold: 3
```

Apply the Deployment:

```bash
oc apply -f probe-demo.yaml
```

Check its status:

```bash
oc get pods
```

Inspect probe information:

```bash
oc describe pod <POD_NAME>
```

**Workflow:**

1. Deploy the application with all three probes.
2. Observe startup behaviour.
3. Verify that the startup probe succeeds.
4. Inspect readiness conditions.
5. Introduce a controlled failure in a test environment.
6. Observe how liveness and readiness affect the container and traffic.

A poorly configured liveness probe can create unnecessary restarts. A poorly configured readiness probe can cause healthy applications to be removed from service traffic.

Probe configuration should reflect the actual behaviour of the application.

## 5. Troubleshooting Failed Pods

A Pod entering a failure-related status is not automatically a platform failure.

The cause might be inside the application, in its configuration, in its resource allocation, or in the underlying infrastructure.

An effective engineer investigates the evidence before changing the system.

### 5.1 Understanding CrashLoopBackOff

`CrashLoopBackOff` occurs when a container repeatedly starts, exits, and is restarted.

Kubernetes introduces increasing delays between restart attempts to prevent continuous rapid restarts.

Common causes include:

- Application startup errors.
- Missing configuration.
- Incorrect environment variables.
- Missing secrets.
- Incorrect startup commands.
- Dependency failures.
- Failed liveness probes.
- Memory exhaustion.

### Example: Troubleshooting CrashLoopBackOff

Create a Pod that exits immediately:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-demo
spec:
  containers:
    - name: crash
      image: busybox:1.36
      command:
        - sh
        - -c
        - echo "Application starting"; exit 1
```

Apply it:

```bash
oc apply -f crash-demo.yaml
```

Observe the status:

```bash
oc get pods -w
```

Inspect the logs:

```bash
oc logs crash-demo
```

Inspect the previous container instance:

```bash
oc logs crash-demo --previous
```

Inspect events and restart information:

```bash
oc describe pod crash-demo
```

**Workflow:**

1. Identify the Pod with `CrashLoopBackOff`.
2. Check the restart count.
3. Retrieve the current logs.
4. Retrieve previous container logs.
5. Inspect the container exit code.
6. Review Pod events.
7. Check configuration and dependencies.
8. Correct the underlying problem.

The `--previous` option is particularly valuable because the failing container may have already restarted.

### 5.2 Understanding OOMKilled

Containers have resource limits.

When a container exceeds its memory limit, it can be terminated because of memory exhaustion.

The container may show:

```text
Reason: OOMKilled
```

This is different from a normal application exit.

A container can be restarted automatically depending on the Pod's restart policy.

### Example: Investigating Memory Exhaustion

Inspect the Pod:

```bash
oc describe pod <POD_NAME>
```

Look for:

```text
Last State:
  Terminated:
    Reason: OOMKilled
    Exit Code: 137
```

Inspect the container resource configuration:

```bash
oc get pod <POD_NAME> -o yaml
```

Check current resource consumption where metrics are available:

```bash
oc adm top pods
```

For a specific Pod:

```bash
oc adm top pod <POD_NAME>
```

**Workflow:**

1. Identify the container reporting `OOMKilled`.
2. Inspect its memory requests and limits.
3. Compare memory consumption with the configured limit.
4. Review application logs and memory behaviour.
5. Determine whether the application has a memory leak or an undersized limit.
6. Adjust the resource configuration where justified.
7. Monitor the workload after redeployment.

Do not simply increase memory limits without understanding the workload.

A memory leak will continue to consume resources even if the limit is increased.

### 5.3 Understanding Failed Pods

A Pod enters the `Failed` phase when all its containers have terminated and at least one terminated unsuccessfully.

For example, a batch job might fail because of invalid input data or an application exception.

The correct troubleshooting approach depends on the workload.

A failed Job is different from a failed long-running application managed by a Deployment.

### Example: Inspecting a Failed Pod

Retrieve the Pod details:

```bash
oc get pods
```

Inspect the Pod:

```bash
oc describe pod <POD_NAME>
```

Retrieve logs:

```bash
oc logs <POD_NAME>
```

Inspect the container termination details:

```bash
oc get pod <POD_NAME> \
  -o jsonpath='{range .status.containerStatuses[*]}{.name}{" exitCode="}{.lastState.terminated.exitCode}{" reason="}{.lastState.terminated.reason}{"\n"}{end}'
```

**Workflow:**

1. Identify the failed Pod.
2. Determine which container failed.
3. Inspect the termination reason and exit code.
4. Review logs.
5. Check the workload controller.
6. Identify whether the failure is application-related or infrastructure-related.
7. Correct the cause and rerun the workload if appropriate.

## 6. Pod Termination: Understanding the End of a Pod's Life

Pods are not permanent objects.

They may be terminated because of:

- Deployment updates.
- Scaling operations.
- Manual deletion.
- Node maintenance.
- Node failure.
- Eviction.
- Workload replacement.

Understanding graceful termination is important because applications should not lose in-flight requests or corrupt data during shutdown.

### 6.1 Graceful Termination

When a Pod is deleted, Kubernetes normally allows a grace period for the application to shut down.

The default termination grace period is 30 seconds unless configured otherwise.

During termination, Kubernetes coordinates the shutdown process.

The container runtime sends the configured termination signal, normally `SIGTERM`, to the container's main process. A configured `preStop` hook runs as part of the termination process.

The application should respond to termination signals by:

- Stopping acceptance of new work.
- Finishing in-flight requests where possible.
- Closing connections.
- Releasing resources.
- Exiting cleanly.

### Example: Observing Pod Termination

Delete the test Pod:

```bash
oc delete pod lifecycle-demo
```

Observe the remaining Pods:

```bash
oc get pods -w
```

For a Deployment-managed application, deleting an individual Pod usually causes the Deployment controller to create a replacement.

This is expected behaviour.

**Workflow:**

1. Identify whether the Pod is managed by a Deployment, StatefulSet, Job, or another controller.
2. Request deletion.
3. Observe the termination process.
4. Verify whether the workload controller creates a replacement.
5. Check application logs for graceful shutdown messages.

### 6.2 Understanding Termination and Replacement

Deleting a Pod does not necessarily mean deleting the application.

A Deployment maintains the desired number of replicas.

For example, if the desired replica count is three and one Pod is deleted, the controller attempts to create another Pod to restore the desired state.

This is one of the fundamental principles of Kubernetes reconciliation.

### Example: Replacing a Deployment Pod

Create a Deployment:

```bash
oc create deployment web-demo \
  --image=nginx:1.27 \
  --replicas=2
```

Check the Pods:

```bash
oc get pods
```

Select one Pod and delete it:

```bash
oc delete pod <POD_NAME>
```

Check the Deployment:

```bash
oc get deployment web-demo
```

Observe the replacement:

```bash
oc get pods -w
```

**Workflow:**

1. Create a Deployment with two replicas.
2. Verify that both Pods are running.
3. Delete one Pod.
4. Observe the Deployment controller.
5. Confirm that a replacement Pod is created.
6. Verify that the desired replica count is restored.

This demonstrates why production applications should generally be managed by workload controllers rather than created as standalone Pods.

## 7. A Systematic OpenShift Troubleshooting Workflow

Knowing the commands is useful. Knowing which command to execute first is even more important.

When a production Pod fails, engineers should follow a structured investigation rather than randomly restarting workloads.

### 7.1 Start with Pod Status and Placement

Start by identifying the affected namespace:

```bash
oc project
```

List the Pods:

```bash
oc get pods
```

Get additional placement information:

```bash
oc get pods -o wide
```

This provides useful information such as:

- Pod name.
- Ready containers.
- Current displayed status.
- Restart count.
- Pod age.
- Assigned node.
- Pod IP address.

### 7.2 Inspect the Pod Configuration and Events

Run:

```bash
oc describe pod <POD_NAME>
```

Pay attention to:

- Node assignment.
- Container image.
- Environment variables.
- Volume mounts.
- Resource requests and limits.
- Container states.
- Readiness and restart information.
- Warning events.

Events frequently provide the first useful indication of the underlying problem.

### 7.3 Inspect Application Logs

Retrieve the logs:

```bash
oc logs <POD_NAME>
```

For a specific container:

```bash
oc logs <POD_NAME> -c <CONTAINER_NAME>
```

For a previous container instance:

```bash
oc logs <POD_NAME> --previous
```

For multiple containers, always identify the correct container before drawing conclusions.

### 7.4 Investigate the Workload Controller

If the Pod belongs to a Deployment, inspect the Deployment:

```bash
oc get deployments
oc describe deployment <DEPLOYMENT_NAME>
```

Inspect ReplicaSets:

```bash
oc get replicasets
```

Inspect the Deployment's rollout:

```bash
oc rollout status deployment/<DEPLOYMENT_NAME>
```

Review rollout history:

```bash
oc rollout history deployment/<DEPLOYMENT_NAME>
```

This helps determine whether the failure is associated with a recent application release or configuration change.

### Example: A Complete Production Troubleshooting Scenario

Imagine that users report that an application is unavailable after a deployment.

The engineer discovers that one Pod has a restart count of 25.

Follow this investigation:

**Step 1: Identify the affected Pod**

```bash
oc get pods -o wide
```

**Step 2: Inspect its state**

```bash
oc describe pod <POD_NAME>
```

**Step 3: Retrieve the previous container logs**

```bash
oc logs <POD_NAME> --previous
```

**Step 4: Inspect termination information**

```bash
oc get pod <POD_NAME> \
  -o jsonpath='{.status.containerStatuses[*].lastState}'
```

**Step 5: Review recent events**

```bash
oc get events --sort-by=.lastTimestamp
```

**Step 6: Check workload configuration**

```bash
oc describe deployment <DEPLOYMENT_NAME>
```

**Step 7: Compare the deployment with the previous version**

```bash
oc rollout history deployment/<DEPLOYMENT_NAME>
```

**Step 8: Correct the root cause**

The issue might be an invalid environment variable, a missing secret, a failed health check, or a resource constraint.

**Step 9: Validate recovery**

```bash
oc rollout status deployment/<DEPLOYMENT_NAME>
oc get pods -o wide
```

The important principle is simple:

**Observe first, investigate second, change configuration third, and validate the result last.**

## 8. Practical Lab: Building a Pod Lifecycle Troubleshooting Environment

The following lab combines the concepts from this article into a single practical exercise.

We will create a Deployment, inspect its Pods, introduce controlled failures, and investigate the results.

### 8.1 Deploying a Test Application

Create a Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lifecycle-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: lifecycle-lab
  template:
    metadata:
      labels:
        app: lifecycle-lab
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

Deploy it:

```bash
oc apply -f lifecycle-lab.yaml
```

Check the Pods:

```bash
oc get pods -o wide
```

### 8.2 Inspecting the Deployment

Inspect the Deployment:

```bash
oc describe deployment lifecycle-lab
```

Check its ReplicaSets:

```bash
oc get replicasets
```

Inspect the Pods:

```bash
oc get pods --show-labels
```

### 8.3 Introducing a Controlled Failure

Change the container image to a non-existent tag.

```bash
oc set image deployment/lifecycle-lab \
  nginx=nginx:does-not-exist
```

Observe the rollout:

```bash
oc rollout status deployment/lifecycle-lab
```

Inspect the Pods:

```bash
oc get pods
```

Investigate the failure:

```bash
oc describe pod <POD_NAME>
```

The new Pods should report image retrieval problems.

### 8.4 Rolling Back the Deployment

Restore the previous Deployment revision:

```bash
oc rollout undo deployment/lifecycle-lab
```

Wait for recovery:

```bash
oc rollout status deployment/lifecycle-lab
```

Verify the Pods:

```bash
oc get pods
```

This lab demonstrates the relationship between Pod lifecycle, Deployment management, container image retrieval, and rollout recovery.

## 9. Essential OpenShift Commands Reference

The following commands should become part of every OpenShift engineer's daily toolkit.

| Command | Purpose |
|---|---|
| `oc get pods` | List Pods in the current namespace. |
| `oc get pods -o wide` | Display additional Pod and node information. |
| `oc describe pod <name>` | Inspect Pod configuration, status, and events. |
| `oc logs <name>` | Retrieve container logs. |
| `oc logs <name> --previous` | Retrieve logs from the previous container instance. |
| `oc logs <name> -c <container>` | Retrieve logs from a specific container. |
| `oc get events` | Inspect recent namespace events. |
| `oc get nodes` | List cluster nodes. |
| `oc describe node <name>` | Inspect node conditions and resources. |
| `oc adm top nodes` | Display node resource consumption. |
| `oc adm top pods` | Display Pod resource consumption. |
| `oc get deployment` | List Deployments. |
| `oc describe deployment <name>` | Inspect a Deployment. |
| `oc rollout status deployment/<name>` | Monitor a Deployment rollout. |
| `oc rollout history deployment/<name>` | Review rollout revisions. |
| `oc rollout undo deployment/<name>` | Roll back a Deployment. |

## 10. Final Thoughts: Think Beyond Pod Status

Understanding the Pod lifecycle is more than memorizing five phase names.

An effective OpenShift engineer understands how the control plane, scheduler, kubelet, container runtime, networking, storage, and application interact.

When a Pod fails, the visible status is only the starting point.

A `Pending` Pod might indicate a scheduling or storage problem. An `ImagePullBackOff` might point to registry authentication or connectivity. A `CrashLoopBackOff` might reveal an application configuration problem. An `OOMKilled` container might indicate insufficient memory or an application memory leak.

The real skill is identifying the relationship between the symptom and its underlying cause.

Build a troubleshooting habit around four questions:

1. **What is happening?** Identify the Pod status and conditions.
2. **Where is it happening?** Inspect the node, container, and workload.
3. **Why is it happening?** Examine events, logs, configuration, and resource usage.
4. **How do we validate the solution?** Verify the Pod, controller, and application after making a change.

Once this approach becomes routine, troubleshooting becomes less about guessing and more about evidence-based engineering.

**Remember: A Pod status tells you what Kubernetes observes. Your job as an engineer is to understand why.**

---

## Further Reading

- [Kubernetes: Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes: Pod Conditions](https://kubernetes.io/docs/concepts/workloads/pods/pod-condition/)
- [Kubernetes: Container Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Kubernetes: Debugging Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [OpenShift Documentation](https://docs.openshift.com/)
- [OpenShift CLI Reference](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html)

*This article uses Kubernetes concepts and OpenShift CLI examples. Exact command output and available features may vary by OpenShift and Kubernetes version.*
