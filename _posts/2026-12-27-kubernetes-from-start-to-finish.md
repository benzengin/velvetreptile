---
title: "Kubernetes: How It Works from Start to Finish"
date: 2026-12-27 07:00:00 +0100
categories: [Kubernetes, Cloud Native]
tags: [kubernetes, architecture, control-plane, kubelet, scheduler, etcd, containers, networking, devops, troubleshooting]
---

# Kubernetes: How It Works from Start to Finish

## Introduction

Kubernetes is often introduced as a container orchestration platform. However, understanding Kubernetes requires more than knowing how to create Pods, Deployments, and Services.

The real value comes from understanding what happens behind the scenes when you submit a Kubernetes manifest.

Consider a simple operation:

```bash
kubectl apply -f deployment.yaml
```

This command looks straightforward. But several Kubernetes components participate in processing the request, storing the desired state, scheduling workloads, starting containers, configuring networking, and continuously monitoring the result.

This guide explains that complete workflow.

By the end, you will understand:

- How Kubernetes processes API requests.
- How the control plane coordinates the cluster.
- How controllers maintain the desired state.
- How the scheduler selects suitable worker nodes.
- How kubelet and the container runtime start containers.
- How CNI and Services provide application networking.
- How Kubernetes detects failures and recovers workloads.
- How to investigate problems using practical commands and workflows.

The central concept is simple:

**You declare the desired state. Kubernetes continuously works to make the actual state match it.**

---

## Table of Contents

- [1. Understanding the Kubernetes Architecture](#1-understanding-the-kubernetes-architecture)
  - [1.1 Control Plane and Worker Nodes](#11-control-plane-and-worker-nodes)
  - [1.2 Kubernetes Components and Their Responsibilities](#12-kubernetes-components-and-their-responsibilities)
- [2. Defining the Desired State](#2-defining-the-desired-state)
  - [2.1 Understanding Kubernetes YAML Manifests](#21-understanding-kubernetes-yaml-manifests)
  - [2.2 Deployments, ReplicaSets, and Pods](#22-deployments-replicasets-and-pods)
- [3. Submitting Requests to the Kubernetes API](#3-submitting-requests-to-the-kubernetes-api)
  - [3.1 How kubectl Communicates with the API Server](#31-how-kubectl-communicates-with-the-api-server)
  - [3.2 Authentication, Authorization, and Admission Control](#32-authentication-authorization-and-admission-control)
- [4. Understanding etcd and Cluster State](#4-understanding-etcd-and-cluster-state)
  - [4.1 Why Kubernetes Uses etcd](#41-why-kubernetes-uses-etcd)
  - [4.2 Desired State and Actual State](#42-desired-state-and-actual-state)
- [5. Controllers and the Reconciliation Loop](#5-controllers-and-the-reconciliation-loop)
  - [5.1 How Kubernetes Controllers Work](#51-how-kubernetes-controllers-work)
  - [5.2 The ReplicaSet Controller in Action](#52-the-replicaset-controller-in-action)
- [6. How the Kubernetes Scheduler Works](#6-how-the-kubernetes-scheduler-works)
  - [6.1 Scheduling Decisions and Node Selection](#61-scheduling-decisions-and-node-selection)
  - [6.2 Requests, Limits, Taints, and Affinity](#62-requests-limits-taints-and-affinity)
- [7. Kubelet and the Container Runtime](#7-kubelet-and-the-container-runtime)
  - [7.1 Understanding the Kubelet](#71-understanding-the-kubelet)
  - [7.2 How Containers Are Created and Started](#72-how-containers-are-created-and-started)
- [8. Kubernetes Container Networking](#8-kubernetes-container-networking)
  - [8.1 CNI and Pod Networking](#81-cni-and-pod-networking)
  - [8.2 Services and Traffic Routing](#82-services-and-traffic-routing)
- [9. Application Health and Pod Lifecycle](#9-application-health-and-pod-lifecycle)
  - [9.1 Pod Phases, Conditions, and Container States](#91-pod-phases-conditions-and-container-states)
  - [9.2 Liveness, Readiness, and Startup Probes](#92-liveness-readiness-and-startup-probes)
- [10. Continuous Monitoring and Self-Healing](#10-continuous-monitoring-and-self-healing)
  - [10.1 How Kubernetes Detects Failures](#101-how-kubernetes-detects-failures)
  - [10.2 How Kubernetes Recovers Workloads](#102-how-kubernetes-recovers-workloads)
- [11. Troubleshooting the Complete Kubernetes Workflow](#11-troubleshooting-the-complete-kubernetes-workflow)
  - [11.1 Investigating a Pod That Does Not Start](#111-investigating-a-pod-that-does-not-start)
  - [11.2 Investigating an Application That Is Unavailable](#112-investigating-an-application-that-is-unavailable)
- [12. Advanced Kubernetes Architecture Concepts](#12-advanced-kubernetes-architecture-concepts)
  - [12.1 High Availability and Scalability](#121-high-availability-and-scalability)
  - [12.2 Extending Kubernetes with Operators and Custom Resources](#122-extending-kubernetes-with-operators-and-custom-resources)
- [13. End-to-End Practical Project](#13-end-to-end-practical-project)
  - [13.1 Deploying a Complete Application](#131-deploying-a-complete-application)
  - [13.2 Observing and Troubleshooting the Deployment](#132-observing-and-troubleshooting-the-deployment)
- [14. Final Thoughts](#14-final-thoughts)

---

## 1. Understanding the Kubernetes Architecture

Before investigating individual Kubernetes components, we need to understand how the cluster is organized.

Kubernetes follows a distributed architecture. Its responsibilities are divided between the control plane and worker nodes.

The control plane manages the cluster. Worker nodes execute application workloads.

This separation allows Kubernetes to coordinate many machines while providing a consistent interface for deploying and managing applications.

### 1.1 Control Plane and Worker Nodes

The control plane is responsible for making cluster-wide decisions and maintaining the desired state.

Its primary components include:

- **API Server:** The central entry point for Kubernetes API requests.
- **etcd:** Stores the persistent cluster state.
- **Scheduler:** Assigns newly created Pods to suitable worker nodes.
- **Controller Manager:** Runs controllers that monitor and reconcile resources.

Worker nodes provide the environment in which application containers run.

Their main components include:

- **Kubelet:** Communicates with the control plane and manages Pods on the node.
- **Container Runtime:** Creates and manages containers.
- **CNI Plugin:** Configures Pod networking.
- **Kube-proxy or an alternative dataplane:** Implements Service networking, depending on the cluster configuration.

Understanding this separation helps when investigating problems.

For example, if a Pod remains in `Pending`, the issue might involve scheduling, resource availability, storage, or node configuration rather than the application itself.

#### Example: Identify the Control Plane and Worker Nodes

**Objective:** Understand which machines participate in the Kubernetes cluster.

**Step 1: List the cluster nodes.**

```bash
kubectl get nodes -o wide
```

**Step 2: Inspect an individual node.**

```bash
kubectl describe node <node-name>
```

Review:

- Node conditions.
- Available CPU and memory.
- Allocatable resources.
- Pod capacity.
- Node labels.
- Taints.

**Step 3: Identify the roles of the nodes.**

```bash
kubectl get nodes \
  -L node-role.kubernetes.io/control-plane
```

**Step 4: Review system components.**

```bash
kubectl get pods -n kube-system -o wide
```

**Expected result:** You should be able to identify the control plane, worker nodes, and important system workloads.

**Why this matters:** When a production workload fails, knowing which part of the cluster is responsible for a particular operation makes troubleshooting significantly faster.

### 1.2 Kubernetes Components and Their Responsibilities

Kubernetes works because its components cooperate through well-defined interfaces.

The API Server exposes the Kubernetes API. Controllers observe resource changes. The scheduler makes placement decisions. Kubelet executes workload instructions on individual nodes.

These components do not operate as one sequential program. They communicate asynchronously and continuously react to changes.

For example, creating a Deployment does not directly instruct a worker node to start a container.

Instead, the request creates an object in the Kubernetes API. Controllers then create the required resources, the scheduler assigns Pods to nodes, and kubelet starts them.

#### Example: Explore Kubernetes System Components

**Objective:** Discover the components responsible for managing the cluster.

**Step 1: List system Pods.**

```bash
kubectl get pods -n kube-system
```

**Step 2: Inspect the API Server.**

```bash
kubectl get pods -n kube-system \
  | grep kube-apiserver
```

**Step 3: Inspect the scheduler.**

```bash
kubectl get pods -n kube-system \
  | grep kube-scheduler
```

**Step 4: Inspect the controller manager.**

```bash
kubectl get pods -n kube-system \
  | grep kube-controller-manager
```

The exact component deployment model depends on the Kubernetes distribution. Some environments use static Pods, while managed Kubernetes providers may operate control-plane components outside the customer-visible cluster.

**Step 5: Review node-level components.**

```bash
kubectl get pods -n kube-system -o wide
```

**Expected result:** You should understand which components belong to cluster management and which provide node-level functionality.

---

## 2. Defining the Desired State

Kubernetes uses a declarative management model.

Instead of manually instructing a server to start a container, you describe the state you want Kubernetes to maintain.

This description is usually written in YAML.

The Kubernetes control plane processes the declaration and coordinates the resources required to achieve it.

### 2.1 Understanding Kubernetes YAML Manifests

A Kubernetes manifest describes an API resource.

Most manifests contain four important fields:

- `apiVersion`: Identifies the API version.
- `kind`: Defines the resource type.
- `metadata`: Contains the resource name, namespace, labels, and annotations.
- `spec`: Describes the desired configuration.

Consider this example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

This manifest describes a Pod containing an NGINX container.

It does not describe exactly how Kubernetes should execute every internal operation. It declares the desired result.

#### Example: Create Your First Kubernetes Pod

**Objective:** Submit a declarative workload definition to Kubernetes.

**Step 1: Create a manifest.**

```bash
mkdir kubernetes-learning
cd kubernetes-learning

nano nginx-pod.yaml
```

Add the YAML configuration shown above.

**Step 2: Validate the manifest.**

```bash
kubectl apply --dry-run=server -f nginx-pod.yaml
```

This performs server-side validation without persisting the object.

**Step 3: Create the Pod.**

```bash
kubectl apply -f nginx-pod.yaml
```

**Step 4: Check the result.**

```bash
kubectl get pods
```

**Step 5: Inspect the Pod.**

```bash
kubectl describe pod nginx-pod
```

**Step 6: Review its configuration.**

```bash
kubectl get pod nginx-pod -o yaml
```

**Expected result:** Kubernetes accepts the manifest and begins processing the Pod creation request.

**Why this matters:** Declarative manifests provide repeatability, version control, automation, and a consistent way to manage infrastructure.

### 2.2 Deployments, ReplicaSets, and Pods

In production environments, directly managing individual Pods is rarely sufficient.

A Pod is relatively disposable. If it disappears, Kubernetes does not automatically recreate it unless another controller manages it.

A Deployment provides a higher-level abstraction for managing stateless application workloads.

The relationship is:

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
    |
    v
Containers
```

The Deployment manages the desired application configuration and rollout strategy.

The ReplicaSet ensures that the required number of matching Pods exists.

The Pods host the actual containers.

#### Example: Deploy NGINX Using a Deployment

**Objective:** Create an application with three replicas.

**Step 1: Create a Deployment manifest.**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Save it as `nginx-deployment.yaml`.

**Step 2: Apply the manifest.**

```bash
kubectl apply -f nginx-deployment.yaml
```

**Step 3: Inspect the Deployment.**

```bash
kubectl get deployments
```

**Step 4: Inspect the ReplicaSet.**

```bash
kubectl get replicasets
```

**Step 5: Inspect the Pods.**

```bash
kubectl get pods -o wide
```

**Step 6: Scale the application.**

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

**Step 7: Verify the new replica count.**

```bash
kubectl get pods
```

**Expected result:** Kubernetes maintains five application replicas through the Deployment and its ReplicaSet.

**Real-world application:** This approach is commonly used for web applications and stateless API services that require horizontal scaling and controlled updates.

---

## 3. Submitting Requests to the Kubernetes API

The Kubernetes API Server is the central communication point of the cluster.

Tools such as `kubectl`, automation systems, CI/CD pipelines, controllers, and operators communicate with Kubernetes through its API.

Understanding this request path is essential for diagnosing authorization problems, invalid manifests, and failed resource creation.

### 3.1 How kubectl Communicates with the API Server

When you execute:

```bash
kubectl apply -f deployment.yaml
```

kubectl reads the manifest and communicates with the Kubernetes API Server.

The API Server processes the request, performs validation and authorization checks, and coordinates persistence of the resource.

Other Kubernetes components then observe the resulting resource changes.

A simplified request flow looks like this:

```text
kubectl apply
      |
      v
Kubernetes API Server
      |
      v
Authentication
      |
      v
Authorization
      |
      v
Admission Control
      |
      v
Validation and Processing
      |
      v
etcd Persistence
      |
      v
Controllers Observe Changes
```

The actual implementation contains additional details, but this model provides a useful foundation.

#### Example: Observe Kubernetes API Activity

**Objective:** Understand the API Server as the entry point for cluster operations.

**Step 1: Check the current cluster context.**

```bash
kubectl config current-context
```

**Step 2: Inspect API resources.**

```bash
kubectl api-resources
```

**Step 3: Inspect the Kubernetes API versions.**

```bash
kubectl api-versions
```

**Step 4: Execute a request with verbose output.**

```bash
kubectl get pods -v=8
```

Verbose output helps reveal API request activity. Be careful when sharing verbose logs because they may contain sensitive environment information.

**Step 5: Inspect the API Server endpoint.**

```bash
kubectl cluster-info
```

**Expected result:** You should understand that kubectl does not communicate directly with kubelet or the container runtime. It interacts with the Kubernetes API.

### 3.2 Authentication, Authorization, and Admission Control

Before a request can change cluster resources, Kubernetes applies several security controls.

**Authentication** identifies the requesting user or workload identity.

**Authorization** determines whether that identity has permission to perform the requested operation.

**Admission control** evaluates requests before they are persisted. Admission controllers can validate, reject, or modify objects.

These controls are important in enterprise Kubernetes environments.

For example, a developer might be permitted to create Deployments in a project namespace but prohibited from modifying cluster-wide resources.

#### Example: Investigate an RBAC Permission Problem

**Objective:** Determine whether a user can create Deployments.

**Step 1: Check the current identity and context.**

```bash
kubectl config current-context
kubectl auth whoami
```

The `kubectl auth whoami` command is available in supported Kubernetes versions.

**Step 2: Check whether the identity can create Deployments.**

```bash
kubectl auth can-i create deployments -n default
```

**Step 3: Check additional permissions.**

```bash
kubectl auth can-i get pods -n default
kubectl auth can-i delete pods -n default
kubectl auth can-i create secrets -n default
```

**Step 4: Inspect namespace RoleBindings.**

```bash
kubectl get rolebindings -n default
```

**Step 5: Inspect ClusterRoleBindings if cluster-wide permissions are relevant.**

```bash
kubectl get clusterrolebindings
```

**Expected result:** You can distinguish between a request that fails because of insufficient permissions and one that fails for another reason.

**Real-world application:** RBAC troubleshooting is particularly important in shared clusters where platform engineers, application teams, and automation accounts have different responsibilities.

---

## 4. Understanding etcd and Cluster State

Kubernetes needs a reliable way to store information about the resources that make up a cluster.

This is the responsibility of etcd.

etcd is a distributed key-value store used by Kubernetes to persist cluster state.

It stores information about objects such as Pods, Deployments, Services, ConfigMaps, Secrets, and other API resources.

### 4.1 Why Kubernetes Uses etcd

The API Server uses etcd as its backing data store.

When a resource is successfully created or updated, its persistent state is stored through the API Server.

This allows Kubernetes to recover and coordinate its operations using the stored resource definitions.

For example, if a Deployment specifies three replicas, Kubernetes can use that stored configuration to determine whether additional Pods are required.

etcd is therefore a critical component of the control plane.

In production, it requires careful attention to:

- Availability.
- Storage performance.
- Backup and recovery.
- Network connectivity.
- Access security.
- Version compatibility.

#### Example: Understand Resource Persistence

**Objective:** Observe how Kubernetes resources remain available through the API.

**Step 1: Create a ConfigMap.**

```bash
kubectl create configmap application-config \
  --from-literal=environment=production
```

**Step 2: Retrieve the ConfigMap.**

```bash
kubectl get configmap application-config -o yaml
```

**Step 3: Update its configuration.**

```bash
kubectl patch configmap application-config \
  --type merge \
  -p '{"data":{"environment":"staging"}}'
```

**Step 4: Retrieve it again.**

```bash
kubectl get configmap application-config -o yaml
```

**Step 5: Delete the object.**

```bash
kubectl delete configmap application-config
```

**Important:** These commands demonstrate API-level persistence and updates. They do not directly expose etcd internals.

Direct etcd access should normally be restricted to authorized cluster administrators.

### 4.2 Desired State and Actual State

Kubernetes maintains two important concepts:

- **Desired state:** What the user or controller declares should exist.
- **Actual state:** What currently exists in the cluster.

For example, a Deployment may request five replicas while only four Pods are running.

This difference represents a state mismatch.

Kubernetes controllers continuously observe these differences and attempt to correct them.

The process is known as reconciliation.

```text
Desired State: 5 Pods
        |
        v
Actual State: 4 Pods
        |
        v
Controller Detects Difference
        |
        v
Controller Creates Another Pod
        |
        v
Desired State: 5 Pods
Actual State: 5 Pods
```

#### Example: Observe Desired State Reconciliation

**Objective:** Understand how Kubernetes reacts when the actual state changes.

**Step 1: Create a Deployment with three replicas.**

```bash
kubectl create deployment web \
  --image=nginx:1.27 \
  --replicas=3
```

**Step 2: Check the running Pods.**

```bash
kubectl get pods -l app=web
```

**Step 3: Delete one Pod manually.**

```bash
kubectl delete pod <pod-name>
```

**Step 4: Observe the Deployment.**

```bash
kubectl get pods -l app=web -w
```

**Step 5: Inspect the Deployment status.**

```bash
kubectl get deployment web
```

**Expected result:** The ReplicaSet controller detects that fewer Pods exist than requested and creates a replacement.

**Why this matters:** Kubernetes is not simply a tool for starting containers. It is a system for continuously maintaining declared infrastructure and application state.

---

## 5. Controllers and the Reconciliation Loop

Controllers are among the most important concepts in Kubernetes architecture.

They continuously observe the state of resources and take action when the actual state differs from the desired state.

A controller does not need to be told every individual operation to perform. It evaluates the current situation and determines what action is necessary.

### 5.1 How Kubernetes Controllers Work

A Kubernetes controller typically follows this process:

1. Observe resources through the Kubernetes API.
2. Compare the observed state with the desired state.
3. Identify differences.
4. Perform actions to correct those differences.
5. Repeat the process.

This is an asynchronous control loop.

Different controllers manage different resource types.

Examples include:

- Deployment controller.
- ReplicaSet controller.
- Node controller.
- Job controller.
- EndpointSlice controller.
- StatefulSet controller.

The controller manager runs several built-in controllers.

Other controllers can be deployed separately, including custom controllers and operators.

#### Example: Observe a Deployment Controller

**Objective:** See how controllers respond to changes in the desired state.

**Step 1: Create a Deployment.**

```bash
kubectl create deployment frontend \
  --image=nginx:1.27 \
  --replicas=2
```

**Step 2: Observe the Deployment.**

```bash
kubectl get deployment frontend -w
```

**Step 3: Increase the replica count.**

```bash
kubectl scale deployment frontend --replicas=4
```

**Step 4: Observe the Pods.**

```bash
kubectl get pods -l app=frontend -w
```

**Step 5: Review the ReplicaSet.**

```bash
kubectl get rs
```

**Expected result:** The controller system responds to the updated desired state by creating additional Pods.

### 5.2 The ReplicaSet Controller in Action

A ReplicaSet ensures that a specified number of matching Pods are maintained.

It uses label selectors to identify the Pods it manages.

If the number of matching Pods falls below the requested replica count, the controller creates replacements.

If there are too many matching Pods, it removes the excess.

This behavior is particularly useful when application instances fail or are accidentally deleted.

#### Example: Trigger Automatic Pod Replacement

**Objective:** Demonstrate self-healing at the ReplicaSet level.

**Step 1: Create a Deployment with three replicas.**

```bash
kubectl create deployment api \
  --image=nginx:1.27 \
  --replicas=3
```

**Step 2: List the Pods.**

```bash
kubectl get pods -l app=api
```

**Step 3: Select one Pod and delete it.**

```bash
kubectl delete pod <pod-name>
```

**Step 4: Watch the replacement process.**

```bash
kubectl get pods -l app=api -w
```

**Step 5: Verify the replica count.**

```bash
kubectl get deployment api
```

**Expected result:** A replacement Pod is created to maintain the desired replica count.

**Important distinction:** A ReplicaSet maintains Pod count, not application correctness. Application health requires additional mechanisms such as probes, monitoring, and appropriate rollout strategies.

---

## 6. How the Kubernetes Scheduler Works

The scheduler decides where unscheduled Pods should run.

When a Pod is created without a node assignment, the scheduler evaluates available nodes and selects a suitable destination.

It considers resource requirements, scheduling constraints, node conditions, and other placement rules.

### 6.1 Scheduling Decisions and Node Selection

The scheduler evaluates candidate nodes using filtering and scoring processes.

Filtering removes nodes that cannot satisfy the Pod's requirements.

Scoring ranks the remaining suitable nodes.

The scheduler then selects a node and records the binding through the Kubernetes API.

Common scheduling considerations include:

- CPU and memory requests.
- Node selectors.
- Node affinity.
- Taints and tolerations.
- Pod affinity and anti-affinity.
- Topology spread constraints.
- Storage and volume constraints.

A Pod that cannot be assigned to any node generally remains in the `Pending` phase.

#### Example: Schedule a Pod on a Specific Node

**Objective:** Understand how node selection works.

**Step 1: List nodes and labels.**

```bash
kubectl get nodes --show-labels
```

**Step 2: Add a custom label to a worker node.**

```bash
kubectl label node <worker-node> \
  workload=application
```

**Step 3: Create a Pod manifest.**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scheduled-pod
spec:
  nodeSelector:
    workload: application
  containers:
    - name: nginx
      image: nginx:1.27
```

**Step 4: Apply the manifest.**

```bash
kubectl apply -f scheduled-pod.yaml
```

**Step 5: Identify the assigned node.**

```bash
kubectl get pod scheduled-pod -o wide
```

**Expected result:** The Pod is scheduled on a node matching the required label.

### 6.2 Requests, Limits, Taints, and Affinity

Scheduling decisions depend heavily on resource requests and placement constraints.

A CPU or memory request represents the amount of resource Kubernetes uses when evaluating whether a node can accommodate a Pod.

A limit defines the maximum resource usage permitted by the container runtime and kernel enforcement mechanisms.

Taints and tolerations control which Pods can be scheduled on particular nodes.

Affinity and anti-affinity provide more advanced placement preferences or requirements.

#### Example: Configure Resource Requests and Limits

**Objective:** Define resource requirements for an application.

**Step 1: Create a resource configuration.**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      resources:
        requests:
          cpu: "250m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

**Step 2: Apply the configuration.**

```bash
kubectl apply -f resource-demo.yaml
```

**Step 3: Inspect the Pod.**

```bash
kubectl describe pod resource-demo
```

**Step 4: Review node resource allocation.**

```bash
kubectl describe node <node-name>
```

Look at the allocated resources section.

**Step 5: Investigate scheduling failures.**

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Expected result:** You can identify whether resource requirements or scheduling constraints prevent a Pod from being placed.

**Real-world application:** Resource requests and limits help platform teams manage capacity, reduce resource contention, and improve workload stability.

---

## 7. Kubelet and the Container Runtime

Once the scheduler assigns a Pod to a worker node, node-level components take responsibility for making the workload run.

The kubelet is the primary node agent.

It communicates with the Kubernetes API and ensures that the Pods assigned to its node are running according to their specifications.

### 7.1 Understanding the Kubelet

The kubelet runs on every worker node.

Its responsibilities include:

- Observing Pod specifications assigned to its node.
- Coordinating container creation through the container runtime.
- Managing container lifecycle operations.
- Running configured health probes.
- Reporting Pod and node status.
- Mounting required volumes.
- Managing Pod-related resources.

The kubelet does not independently decide which node should host a Pod. That decision belongs to the scheduler.

Instead, kubelet acts on the node assignment and manages the local workload lifecycle.

#### Example: Inspect Kubelet Activity on a Worker Node

**Objective:** Understand the relationship between kubelet and Pod execution.

**Step 1: Connect to a worker node.**

```bash
ssh <worker-node>
```

**Step 2: Check the kubelet service.**

```bash
sudo systemctl status kubelet
```

**Step 3: Review kubelet logs.**

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

**Step 4: Follow logs in real time.**

```bash
sudo journalctl -u kubelet -f
```

**Step 5: Return to your administration terminal and inspect the node.**

```bash
kubectl describe node <worker-node>
```

**Expected result:** You should be able to connect node-level events with the status reported through the Kubernetes API.

**Note:** Access to worker-node operating systems depends on your cluster environment. Managed Kubernetes services may restrict direct access.

### 7.2 How Containers Are Created and Started

Kubernetes uses the Container Runtime Interface (CRI) to communicate with compatible container runtimes.

Common runtimes include containerd and CRI-O.

The kubelet communicates with the runtime through the CRI interface.

The runtime is responsible for creating and managing containers.

A simplified execution flow is:

```text
Pod Assigned to Node
        |
        v
Kubelet Observes Pod
        |
        v
Kubelet Uses CRI
        |
        v
Container Runtime
        |
        v
Container Created and Started
        |
        v
Kubelet Reports Status
```

The runtime also works with lower-level operating system facilities to provide container isolation and execution.

#### Example: Inspect Container Runtime Information

**Objective:** Identify the runtime used by a Kubernetes node.

**Step 1: Inspect node details.**

```bash
kubectl get nodes -o wide
```

**Step 2: Review the container runtime field.**

```bash
kubectl describe node <worker-node>
```

Look for:

```text
Container Runtime Version
```

**Step 3: Connect to the worker node if permitted.**

For containerd environments:

```bash
sudo crictl info
```

**Step 4: List running containers.**

```bash
sudo crictl ps
```

**Step 5: List Kubernetes Pod sandboxes.**

```bash
sudo crictl pods
```

**Expected result:** You should understand which runtime executes containers and how to inspect its local state.

**Important:** Docker Engine is not itself a CRI-compatible runtime in modern Kubernetes configurations. Docker-built images can still be used by compatible runtimes because they follow supported container image formats.

---

## 8. Kubernetes Container Networking

A container running on a worker node needs network connectivity.

Kubernetes defines a networking model in which Pods receive network identities and can communicate across the cluster.

The Container Network Interface (CNI) is a standard interface used by container runtimes and network plugins to configure container networking.

### 8.1 CNI and Pod Networking

The CNI plugin is responsible for configuring Pod network connectivity.

Depending on the implementation, it can configure:

- Pod network interfaces.
- IP address allocation.
- Routes.
- Network connectivity between nodes.
- Network policy enforcement.
- Overlay or routed networking.

Popular Kubernetes networking solutions include:

- Calico.
- Cilium.
- Flannel.
- Antrea.

The exact implementation differs between plugins.

For example, Flannel commonly provides cluster Pod networking, while Calico and Cilium provide additional networking and policy capabilities.

#### Example: Inspect Pod IP Addresses

**Objective:** Understand how Kubernetes exposes Pod network identities.

**Step 1: List Pods with their IP addresses.**

```bash
kubectl get pods -o wide
```

**Step 2: Inspect a particular Pod.**

```bash
kubectl describe pod <pod-name>
```

**Step 3: Identify the CNI implementation.**

```bash
kubectl get pods -n kube-system -o wide
```

Look for networking components such as Calico, Cilium, or Flannel.

**Step 4: Inspect network-related resources.**

```bash
kubectl get networkpolicies -A
```

**Step 5: Test connectivity from a temporary Pod.**

```bash
kubectl run network-test \
  --image=busybox:1.36 \
  --restart=Never \
  -- sleep 3600
```

Then:

```bash
kubectl exec -it network-test -- sh
```

Inside the container, test a known reachable destination:

```bash
ip addr
ip route
```

**Expected result:** You should understand that Pod networking is configured through the cluster's networking implementation, rather than being created directly by the scheduler.

### 8.2 Services and Traffic Routing

Pods are temporary resources. Their IP addresses can change when they are recreated.

Applications therefore need a stable way to discover and communicate with other workloads.

Kubernetes Services provide this abstraction.

A Service selects matching Pods and exposes them through a stable virtual network identity.

Common Service types include:

- **ClusterIP:** Exposes a Service inside the cluster.
- **NodePort:** Exposes a Service through a port on cluster nodes.
- **LoadBalancer:** Requests an external load-balancing integration where supported.
- **ExternalName:** Maps a Service name to an external DNS name.

Service traffic is implemented by the cluster's networking dataplane. This may use kube-proxy with iptables or IPVS, or an alternative such as an eBPF-based implementation.

#### Example: Expose an NGINX Deployment Through a Service

**Objective:** Provide stable internal access to an application.

**Step 1: Create a Deployment.**

```bash
kubectl create deployment nginx \
  --image=nginx:1.27 \
  --replicas=2
```

**Step 2: Expose it internally.**

```bash
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

**Step 3: Inspect the Service.**

```bash
kubectl get service nginx
```

**Step 4: Inspect its EndpointSlices.**

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx
```

**Step 5: Start a temporary client Pod.**

```bash
kubectl run curl-client \
  --image=curlimages/curl \
  --restart=Never \
  -- sleep 3600
```

**Step 6: Test the Service.**

```bash
kubectl exec curl-client -- \
  curl -I http://nginx
```

**Expected result:** The client can access NGINX through the stable Service name rather than connecting directly to individual Pod IP addresses.

**Real-world application:** Services provide reliable internal communication between microservices, even when Pods are recreated or scaled.

---

## 9. Application Health and Pod Lifecycle

A Pod can exist in the Kubernetes API without being ready to serve application traffic.

Understanding the Pod lifecycle is therefore essential.

Kubernetes reports different Pod phases, conditions, and container states to describe what is happening.

### 9.1 Pod Phases, Conditions, and Container States

The main Pod phases are:

- `Pending`
- `Running`
- `Succeeded`
- `Failed`
- `Unknown`

These phases provide a high-level view of the Pod lifecycle.

They should not be confused with individual container states.

Containers can have states such as:

- `Waiting`
- `Running`
- `Terminated`

For example, a Pod can have the `Running` phase while its application container is not ready to receive traffic.

A Pod's conditions provide additional information about scheduling, initialization, and readiness.

#### Example: Investigate Pod Lifecycle Information

**Objective:** Understand how Kubernetes reports Pod status.

**Step 1: Create a test Pod.**

```bash
kubectl run lifecycle-demo \
  --image=nginx:1.27
```

**Step 2: Inspect the Pod phase.**

```bash
kubectl get pod lifecycle-demo
```

**Step 3: Inspect detailed conditions.**

```bash
kubectl describe pod lifecycle-demo
```

**Step 4: Retrieve the Pod status as YAML.**

```bash
kubectl get pod lifecycle-demo -o yaml
```

Look for:

```yaml
status:
  phase: Running
  conditions:
```

**Step 5: Inspect container status.**

```bash
kubectl get pod lifecycle-demo \
  -o jsonpath='{.status.containerStatuses}'
```

**Expected result:** You should be able to distinguish the overall Pod phase from the detailed status of its containers.

### 9.2 Liveness, Readiness, and Startup Probes

Kubernetes uses probes to evaluate application health.

These probes have different responsibilities.

**Liveness probe:** Determines whether a container should be restarted.

**Readiness probe:** Determines whether a container should receive normal Service traffic.

**Startup probe:** Gives an application additional time to start before liveness and readiness checks take effect.

Incorrect probe configuration can create production incidents.

For example, an overly aggressive liveness probe can repeatedly restart an application that simply needs more time to initialize.

#### Example: Configure Application Health Probes

**Objective:** Configure Kubernetes to monitor an NGINX container.

**Step 1: Create a Deployment manifest.**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-health
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-health
  template:
    metadata:
      labels:
        app: nginx-health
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
            failureThreshold: 12
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10
```

**Step 2: Apply the manifest.**

```bash
kubectl apply -f nginx-health.yaml
```

**Step 3: Inspect the Deployment.**

```bash
kubectl get deployment nginx-health
```

**Step 4: Inspect the Pod conditions and events.**

```bash
kubectl describe pods -l app=nginx-health
```

**Step 5: Observe readiness.**

```bash
kubectl get pods -l app=nginx-health -w
```

**Expected result:** Kubernetes performs the configured health checks and uses their results to manage container restarts and traffic eligibility.

**Real-world application:** Health probes are essential for reliable rollouts, traffic management, and automated recovery.

---

## 10. Continuous Monitoring and Self-Healing

Kubernetes does not simply start an application and forget about it.

It continuously monitors the state of the cluster through node agents, controllers, probes, and API updates.

When a failure occurs, Kubernetes uses its control loops to respond.

However, self-healing has limits. Kubernetes can restart containers or recreate Pods, but it cannot automatically fix every application defect or infrastructure problem.

### 10.1 How Kubernetes Detects Failures

Kubernetes can detect different types of failures.

Examples include:

- A container exits unexpectedly.
- A liveness probe fails.
- A worker node becomes unreachable.
- A Pod cannot be scheduled.
- An application becomes unready.
- A Deployment cannot achieve its desired replica count.

Different mechanisms detect different failure types.

Kubelet monitors containers on its node. Controllers monitor resource state. The node controller monitors node health. Probes evaluate application health.

#### Example: Simulate an Application Container Failure

**Objective:** Observe how Kubernetes reacts when a container terminates.

**Step 1: Create a Deployment.**

```bash
kubectl create deployment failure-demo \
  --image=nginx:1.27 \
  --replicas=1
```

**Step 2: Identify the Pod.**

```bash
kubectl get pods -l app=failure-demo
```

**Step 3: Inspect the container.**

```bash
kubectl describe pod <pod-name>
```

**Step 4: Observe restart information.**

```bash
kubectl get pods -l app=failure-demo
```

**Step 5: Inspect container restart counts.**

```bash
kubectl get pods -l app=failure-demo \
  -o jsonpath='{.items[*].status.containerStatuses[*].restartCount}'
```

For a controlled failure test, use a dedicated test workload with a command that exits. Do not terminate production containers to test this behavior.

**Expected result:** You should understand that container restarts and Pod replacements are separate recovery mechanisms.

### 10.2 How Kubernetes Recovers Workloads

Kubernetes provides several self-healing mechanisms.

For example:

- A container can be restarted when its liveness probe fails.
- A ReplicaSet can create a replacement Pod.
- A Deployment can maintain its desired replica count.
- A StatefulSet can recreate a managed Pod using its identity and storage configuration.
- Node lifecycle management can respond when a worker becomes unhealthy.

Recovery behavior depends on the resource controller, restart policy, and failure type.

A key distinction is that Kubernetes does not guarantee application-level recovery.

A database may restart successfully while still requiring transaction recovery. An application may be running but unable to reach a dependent service.

#### Example: Observe Deployment Self-Healing

**Objective:** Demonstrate how Kubernetes maintains the desired number of replicas.

**Step 1: Create a Deployment.**

```bash
kubectl create deployment self-healing \
  --image=nginx:1.27 \
  --replicas=3
```

**Step 2: Verify the replicas.**

```bash
kubectl get deployment self-healing
```

**Step 3: Delete one Pod.**

```bash
kubectl delete pod <pod-name>
```

**Step 4: Watch the replacement.**

```bash
kubectl get pods -l app=self-healing -w
```

**Step 5: Confirm the final replica count.**

```bash
kubectl get deployment self-healing
```

**Expected result:** The Deployment's ReplicaSet maintains the requested number of Pods.

**Why this matters:** Self-healing is one of the fundamental reasons Kubernetes is used for production workloads.

---

## 11. Troubleshooting the Complete Kubernetes Workflow

Understanding the architecture becomes especially valuable when something goes wrong.

A Pod that does not start is not necessarily an application problem.

The failure could occur during API validation, scheduling, image pulling, storage attachment, network configuration, container startup, or application initialization.

The most effective troubleshooting approach follows the Kubernetes execution path.

### 11.1 Investigating a Pod That Does Not Start

A Pod in `Pending`, `ContainerCreating`, or `ImagePullBackOff` may be experiencing very different problems.

The status alone is not enough to identify the root cause.

Start with the Pod description and events.

Useful commands include:

```bash
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl logs <pod-name>
```

For containers that have restarted, previous logs can be useful:

```bash
kubectl logs <pod-name> --previous
```

#### Example: Troubleshoot an ImagePullBackOff Error

**Objective:** Investigate a Pod that cannot download its container image.

**Step 1: Create a Pod using an intentionally invalid image.**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: image-error
spec:
  containers:
    - name: app
      image: nginx:does-not-exist
```

**Step 2: Apply the manifest.**

```bash
kubectl apply -f image-error.yaml
```

**Step 3: Check the Pod status.**

```bash
kubectl get pod image-error
```

**Step 4: Inspect the events.**

```bash
kubectl describe pod image-error
```

Look for image-pulling errors.

**Step 5: Investigate the cause.**

Possible reasons include:

- Incorrect image name.
- Invalid image tag.
- Private registry authentication failure.
- Registry connectivity problems.
- Rate limits or registry availability.

**Step 6: Correct the image reference.**

For example:

```yaml
image: nginx:1.27
```

**Step 7: Reapply the corrected manifest.**

```bash
kubectl apply -f image-error.yaml
```

**Expected result:** The Pod should eventually start if the image is accessible and no other problems exist.

### 11.2 Investigating an Application That Is Unavailable

An application can be running while remaining inaccessible.

Possible causes include:

- Incorrect Service selectors.
- Missing or unhealthy endpoints.
- Incorrect target ports.
- NetworkPolicy restrictions.
- DNS problems.
- Ingress configuration errors.
- External load-balancer problems.

Troubleshooting should follow the traffic path from the client to the application.

#### Example: Troubleshoot a Service With No Endpoints

**Objective:** Identify why a Service cannot route traffic to its Pods.

**Step 1: List Services.**

```bash
kubectl get services
```

**Step 2: Inspect the Service configuration.**

```bash
kubectl describe service <service-name>
```

**Step 3: Inspect its selector.**

```bash
kubectl get service <service-name> -o yaml
```

**Step 4: Inspect the Pods and their labels.**

```bash
kubectl get pods --show-labels
```

**Step 5: Inspect EndpointSlices.**

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=<service-name>
```

**Step 6: Compare the Service selector with the Pod labels.**

A selector mismatch can result in no matching endpoints.

**Step 7: Correct the selector or Pod labels.**

Apply the corrected configuration and inspect the EndpointSlices again.

**Expected result:** The Service should discover matching eligible Pods and publish their endpoints.

**Production troubleshooting principle:** Verify each layer independently. A healthy Pod does not automatically mean a healthy Service, and a healthy Service does not automatically mean external connectivity is working.

---

## 12. Advanced Kubernetes Architecture Concepts

The previous sections explain the core Kubernetes workflow.

Enterprise environments introduce additional architectural requirements, including high availability, scalability, extensibility, security, and operational consistency.

Understanding these topics helps engineers move from basic cluster administration toward platform engineering.

### 12.1 High Availability and Scalability

A production Kubernetes cluster should avoid depending on a single control-plane instance or worker node.

High availability reduces the risk that a single component failure makes the cluster unavailable.

Common design considerations include:

- Multiple control-plane nodes.
- Highly available API Server access.
- etcd redundancy and backups.
- Worker-node distribution.
- Pod disruption budgets.
- Multiple application replicas.
- Failure-domain-aware scheduling.

Scalability involves increasing the capacity of the cluster and its workloads.

This can include adding worker nodes, increasing replica counts, or using autoscaling components.

#### Example: Scale an Application Horizontally

**Objective:** Increase application capacity by adding replicas.

**Step 1: Create a Deployment.**

```bash
kubectl create deployment webapp \
  --image=nginx:1.27 \
  --replicas=2
```

**Step 2: Inspect the current replica count.**

```bash
kubectl get deployment webapp
```

**Step 3: Scale the Deployment.**

```bash
kubectl scale deployment webapp --replicas=5
```

**Step 4: Verify the result.**

```bash
kubectl get pods -l app=webapp -o wide
```

**Step 5: Inspect resource distribution.**

```bash
kubectl get nodes
kubectl describe nodes
```

**Step 6: Consider automatic scaling.**

For suitable workloads, a HorizontalPodAutoscaler can adjust replica counts based on metrics.

For example:

```bash
kubectl autoscale deployment webapp \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

A metrics provider, such as Metrics Server, must be available for CPU-based autoscaling.

**Expected result:** The Deployment can scale between the configured minimum and maximum replica counts when metrics and resource conditions permit.

### 12.2 Extending Kubernetes with Operators and Custom Resources

Kubernetes can be extended beyond its built-in resource types.

Custom Resource Definitions (CRDs) allow administrators and developers to introduce new API resource types.

Operators use controllers and domain-specific logic to manage complex applications.

For example, a database operator might manage:

- Database deployment.
- Configuration.
- Persistent storage.
- Backups.
- Failover.
- Version upgrades.

An operator combines Kubernetes reconciliation principles with application-specific operational knowledge.

#### Example: Discover Custom Resources in a Cluster

**Objective:** Identify how Kubernetes has been extended.

**Step 1: List installed CRDs.**

```bash
kubectl get crds
```

**Step 2: Inspect a specific CRD.**

```bash
kubectl describe crd <crd-name>
```

**Step 3: List available API resources.**

```bash
kubectl api-resources
```

**Step 4: Identify operator-related workloads.**

```bash
kubectl get deployments -A
```

**Step 5: Inspect a relevant operator Pod.**

```bash
kubectl describe pod <operator-pod> -n <namespace>
```

**Expected result:** You should understand how Kubernetes can be extended through APIs and controllers.

**Real-world application:** Operators are widely used to automate the lifecycle of databases, monitoring systems, service meshes, and other complex platform components.

---

## 13. End-to-End Practical Project

The best way to understand Kubernetes architecture is to build something and observe how the platform behaves.

In this project, you will deploy a small NGINX application, expose it through a Service, inspect the underlying resources, and test Kubernetes self-healing.

### 13.1 Deploying a Complete Application

**Objective:** Build a small application environment using Kubernetes manifests.

The project includes:

- A Deployment.
- Two application replicas.
- Resource requests and limits.
- Health probes.
- A ClusterIP Service.

**Step 1: Create a project directory.**

```bash
mkdir kubernetes-end-to-end
cd kubernetes-end-to-end
```

**Step 2: Create the Deployment manifest.**

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-web
  template:
    metadata:
      labels:
        app: demo-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
```

**Step 3: Create the Service manifest.**

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-web-service
spec:
  type: ClusterIP
  selector:
    app: demo-web
  ports:
    - port: 80
      targetPort: 80
```

**Step 4: Deploy the application.**

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

**Step 5: Inspect the resources.**

```bash
kubectl get deployment
kubectl get replicasets
kubectl get pods -o wide
kubectl get services
```

**Step 6: Verify Service endpoints.**

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=demo-web-service
```

**Step 7: Test the application.**

```bash
kubectl run test-client \
  --image=curlimages/curl \
  --restart=Never \
  -- sleep 3600
```

Then:

```bash
kubectl exec test-client -- \
  curl -I http://demo-web-service
```

**Expected result:** The application should be accessible through its Kubernetes Service from another Pod in the cluster.

### 13.2 Observing and Troubleshooting the Deployment

Now investigate the application as a Kubernetes administrator would.

**Step 1: Inspect the Deployment.**

```bash
kubectl describe deployment demo-web
```

**Step 2: Inspect the ReplicaSet.**

```bash
kubectl get replicasets
```

**Step 3: Inspect the Pods.**

```bash
kubectl get pods -l app=demo-web -o wide
```

**Step 4: Inspect application logs.**

```bash
kubectl logs -l app=demo-web
```

**Step 5: Delete one application Pod.**

```bash
kubectl delete pod <pod-name>
```

**Step 6: Watch the replacement process.**

```bash
kubectl get pods -l app=demo-web -w
```

**Step 7: Scale the application.**

```bash
kubectl scale deployment demo-web --replicas=4
```

**Step 8: Verify the Service.**

```bash
kubectl get service demo-web-service
kubectl get endpointslices \
  -l kubernetes.io/service-name=demo-web-service
```

**Step 9: Review recent events.**

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

**Step 10: Clean up the environment.**

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete pod test-client
```

**Expected result:** You should be able to explain how the Deployment, ReplicaSet, Pods, kubelet, container runtime, networking components, and Service work together.

---

## 14. Final Thoughts

Kubernetes is not simply a collection of commands and YAML files.

It is a distributed system built around APIs, persistent state, controllers, scheduling, node agents, container runtimes, and networking components.

Understanding the complete workflow changes how you approach Kubernetes administration and troubleshooting.

When you execute:

```bash
kubectl apply -f deployment.yaml
```

you are initiating a sequence of coordinated activities:

1. kubectl submits a request to the API Server.
2. The API Server authenticates, authorizes, and processes the request.
3. The desired resource state is persisted.
4. Controllers observe the new resource.
5. The ReplicaSet controller ensures the required Pods exist.
6. The scheduler selects suitable worker nodes.
7. Kubelet observes the assigned Pods.
8. The container runtime creates and starts containers.
9. The CNI plugin configures Pod networking.
10. Service networking makes application endpoints discoverable and reachable.
11. Kubelet reports workload status.
12. Controllers continue reconciling the cluster.

These operations are asynchronous and may overlap. Kubernetes continuously works toward the desired state rather than executing one fixed sequence from beginning to end.

**The most important lesson: Learn the architecture behind the commands.**

Once you understand how Kubernetes works internally, you can investigate failures systematically, design more reliable platforms, and make better architectural decisions in real production environments.

Keep learning. Keep experimenting. Build practical solutions.
