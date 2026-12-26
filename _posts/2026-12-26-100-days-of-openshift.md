---
title: "100 Days of OpenShift: From Kubernetes Fundamentals to Enterprise Administration"
date: 2026-12-26 07:00:00 +0100
categories: [OpenShift, Kubernetes, DevOps]
tags: [openshift, kubernetes, devops, containers, platform-engineering, redhat, gitops, devsecops]
description: "A practical 100-day OpenShift learning roadmap with hands-on exercises, 10 enterprise projects, and 100 technical questions and answers."
toc: true
---

# 100 Days of OpenShift: From Kubernetes Fundamentals to Enterprise Administration

OpenShift is more than a Kubernetes distribution. It is an enterprise application platform that combines container orchestration, security, networking, storage, automation, monitoring, and developer workflows.

Understanding OpenShift requires more than knowing how to deploy a Pod. Engineers must understand how the platform operates, how its components communicate, how workloads are scheduled, how security is enforced, and how to identify problems when something goes wrong.

This ebook provides a structured, practical learning journey.

By the end of these 100 days, you should be able to:

- Explain the architecture and internal components of OpenShift.
- Deploy and manage containerized applications.
- Understand the relationship between Kubernetes and OpenShift.
- Administer projects, users, roles, and security policies.
- Configure networking, Routes, Ingress, and Services.
- Manage persistent storage and application configuration.
- Understand Operators and cluster lifecycle management.
- Monitor applications and troubleshoot production issues.
- Automate administrative tasks using Bash, Python, and Ansible.
- Implement GitOps workflows using Argo CD.
- Design and operate enterprise-grade OpenShift environments.

The goal is not simply to memorize commands. The goal is to understand why the platform behaves as it does and how to solve problems systematically.

---

## Table of Contents

- [Part 1: OpenShift Foundations and Architecture](#part-1-openshift-foundations-and-architecture)
  - [Days 1–10: Understanding the Platform](#days-1-10-understanding-the-platform)
  - [Days 11–20: Kubernetes Workloads and OpenShift Resources](#days-11-20-kubernetes-workloads-and-openshift-resources)
- [Part 2: Cluster Administration](#part-2-cluster-administration)
  - [Days 21–30: Cluster Operations and Administration](#days-21-30-cluster-operations-and-administration)
  - [Days 31–40: Scheduling, Resources, and Scaling](#days-31-40-scheduling-resources-and-scaling)
- [Part 3: Networking and Storage](#part-3-networking-and-storage)
  - [Days 41–50: OpenShift Networking](#days-41-50-openshift-networking)
  - [Days 51–60: Persistent Storage and Application Data](#days-51-60-persistent-storage-and-application-data)
- [Part 4: Security and Platform Engineering](#part-4-security-and-platform-engineering)
  - [Days 61–70: OpenShift Security and Compliance](#days-61-70-openshift-security-and-compliance)
  - [Days 71–80: Operators and Cluster Lifecycle](#days-71-80-operators-and-cluster-lifecycle)
- [Part 5: Automation and Production Operations](#part-5-automation-and-production-operations)
  - [Days 81–90: CI/CD, GitOps, and Automation](#days-81-90-cicd-gitops-and-automation)
  - [Days 91–100: Monitoring, Troubleshooting, and Enterprise Operations](#days-91-100-monitoring-troubleshooting-and-enterprise-operations)
- [10 Real-World OpenShift Projects](#10-real-world-openshift-projects)
- [100 OpenShift Questions and Answers](#100-openshift-questions-and-answers)
- [Recommended Learning Strategy](#recommended-learning-strategy)
- [Final Assessment](#final-assessment)

---

# Part 1: OpenShift Foundations and Architecture

## Days 1–10: Understanding the Platform

The first ten days establish the technical foundation.

Before administering OpenShift, you need to understand what it provides, how it differs from upstream Kubernetes, and how its internal components work together.

### Day 1: What Is OpenShift?

OpenShift is an enterprise Kubernetes-based application platform developed by Red Hat. It provides additional capabilities for deploying, securing, managing, and operating containerized applications.

Explore the relationship between containers, Kubernetes, and OpenShift.

**Practical workflow:**

1. Understand containerization and why organizations use containers.
2. Review Kubernetes architecture and its core components.
3. Identify the additional platform capabilities provided by OpenShift.
4. Explore the OpenShift Web Console.
5. Identify the main administrative and developer perspectives.

**Example:** Imagine an organization migrating a traditional Java application to containers. OpenShift provides a platform to deploy the application, manage its replicas, expose it to users, and monitor its health.

### Day 2: OpenShift Architecture

Understand the architecture before working with individual resources.

Study the control plane, worker nodes, API server, etcd, scheduler, controllers, and Operators.

**Practical workflow:**

1. Identify the control plane and worker nodes.
2. Understand the role of the Kubernetes API server.
3. Explore how etcd stores cluster state.
4. Learn how the scheduler assigns workloads.
5. Understand how controllers maintain the desired state.
6. Identify the role of the Machine Config Operator and Cluster Version Operator.

**Example:** A developer creates a Deployment. The API server receives the request, the Deployment controller creates the required ReplicaSet, and the scheduler assigns the resulting Pod to a suitable node.

### Day 3: Installing and Accessing OpenShift

Learn the different ways to access an OpenShift environment.

Explore development environments, single-node environments, and production installations.

**Practical workflow:**

1. Review the available OpenShift installation options.
2. Install a supported local learning environment or obtain access to a cluster.
3. Install the OpenShift CLI (`oc`).
4. Authenticate using the supplied cluster credentials.
5. Inspect the cluster version and available nodes.

Useful commands:

```bash
oc version
oc whoami
oc get nodes
oc get clusterversion
oc get clusteroperators
```

**Example:** A platform engineer receives access to a newly provisioned cluster. The first task is to verify the cluster version, node readiness, and overall Operator health.

### Day 4: Understanding the OpenShift Web Console

The Web Console provides graphical access to cluster administration and application development.

Learn how the console represents Kubernetes resources and platform operations.

**Practical workflow:**

1. Log in to the Web Console.
2. Explore the Administrator perspective.
3. Switch to the Developer perspective.
4. Navigate through projects and workloads.
5. Inspect Pods, Deployments, Services, Routes, and Events.
6. Compare graphical operations with equivalent `oc` commands.

**Example:** A developer wants to inspect a failing application. Instead of immediately asking an administrator, the developer uses the console to inspect the Pod status, events, and logs.

### Day 5: Mastering the OpenShift CLI

The `oc` command-line tool is essential for daily administration.

It provides access to Kubernetes resources and OpenShift-specific functionality.

**Practical workflow:**

1. Authenticate with `oc login`.
2. Inspect the current user with `oc whoami`.
3. List cluster resources with `oc get`.
4. Inspect resource details with `oc describe`.
5. Retrieve application logs with `oc logs`.
6. Execute commands inside containers with `oc exec`.
7. Explore available commands using `oc help`.

Useful commands:

```bash
oc get pods -A
oc get projects
oc describe pod <pod-name>
oc logs <pod-name>
oc exec -it <pod-name> -- /bin/sh
```

**Example:** An application is unavailable. The administrator checks the Pod status, describes the Pod, reads its logs, and examines its events to identify the failure.

### Day 6: Projects and Namespaces

Projects are an OpenShift abstraction built on Kubernetes namespaces.

They provide a logical boundary for organizing applications, resources, and access permissions.

**Practical workflow:**

1. Create a project.
2. Inspect its namespace metadata.
3. Deploy a simple application.
4. Switch between projects.
5. Explore project resource quotas and limits.
6. Understand how projects support multi-team environments.

Commands:

```bash
oc new-project development
oc project development
oc get projects
oc get namespaces
```

**Example:** An organization separates development, testing, and production workloads into different projects. This simplifies access control, resource allocation, and operational management.

### Day 7: Container Images and Image Registries

Understand how container images are stored, retrieved, and used by OpenShift workloads.

Explore image registries, image tags, image pull policies, and image security.

**Practical workflow:**

1. Understand image layers and container image formats.
2. Inspect a public container image.
3. Deploy an application from an image.
4. Examine the image reference in a Pod specification.
5. Learn the difference between `Always`, `IfNotPresent`, and `Never` pull policies.
6. Understand image pull secrets.

**Example:** A company uses an internal registry to distribute approved application images. Developers deploy workloads using images that have passed security scanning.

### Day 8: Pods and the Pod Lifecycle

Pods are the smallest deployable units in Kubernetes.

Understanding their lifecycle is fundamental to troubleshooting.

Study the progression from creation and scheduling to container startup, readiness, termination, and failure.

**Practical workflow:**

1. Create a Pod using a YAML manifest.
2. Observe its status.
3. Inspect its events.
4. Retrieve container logs.
5. Delete the Pod and observe its termination.
6. Compare manually managed Pods with controller-managed Pods.

Commands:

```bash
oc get pods -w
oc describe pod <pod-name>
oc logs <pod-name>
oc get events --sort-by=.metadata.creationTimestamp
```

**Example:** A Pod remains in `Pending`. The administrator inspects its events and discovers that no suitable node has enough available memory.

### Day 9: Deployments and ReplicaSets

Deployments manage stateless application workloads.

They provide declarative updates, replica management, and rollout capabilities.

**Practical workflow:**

1. Create a Deployment.
2. Configure multiple replicas.
3. Inspect the associated ReplicaSet.
4. Update the container image.
5. Monitor the rollout.
6. Perform a rollback.

Commands:

```bash
oc create deployment web --image=nginx
oc scale deployment/web --replicas=3
oc get deployments
oc rollout status deployment/web
oc rollout history deployment/web
oc rollout undo deployment/web
```

**Example:** An online service experiences increased traffic. The engineering team increases the application replica count to distribute requests across additional Pods.

### Day 10: ConfigMaps and Secrets

Applications should separate configuration from container images.

ConfigMaps store non-sensitive configuration, while Secrets are intended for sensitive values such as credentials and tokens.

**Practical workflow:**

1. Create a ConfigMap.
2. Create a Secret.
3. Inject configuration into a Pod using environment variables.
4. Mount configuration as files.
5. Update the configuration.
6. Understand which changes require application restarts.

**Example:** A database connection endpoint changes between development and production. Instead of building separate container images, the application receives its environment-specific configuration through ConfigMaps and Secrets.

---

## Days 11–20: Kubernetes Workloads and OpenShift Resources

These ten days focus on the resources used to deploy and operate real applications.

### Day 11: Services and Service Discovery

Services provide stable network endpoints for accessing application Pods.

Learn how Services select Pods using labels and selectors.

**Practical workflow:**

1. Deploy an application with multiple replicas.
2. Inspect the Pod labels.
3. Create a ClusterIP Service.
4. Verify the Service selector.
5. Inspect the Service endpoints.
6. Test communication from another Pod.

**Example:** A frontend application communicates with a backend service through a stable DNS name rather than relying on individual Pod IP addresses.

### Day 12: OpenShift Routes

Routes expose applications outside the OpenShift cluster.

Understand hostnames, TLS termination, and how Routes connect external traffic to Services.

**Practical workflow:**

1. Deploy a web application.
2. Expose it using a Service.
3. Create a Route.
4. Access the application through its hostname.
5. Explore edge, passthrough, and re-encrypt TLS termination.
6. Inspect the Route and its associated configuration.

Commands:

```bash
oc expose deployment/web --port=80
oc expose service/web
oc get routes
oc describe route <route-name>
```

**Example:** An organization exposes its customer portal through an HTTPS Route while keeping the application Pods on an internal cluster network.

### Day 13: OpenShift Builds and Image Creation

Understand how application source code becomes a deployable container image.

Explore Dockerfile-based builds, BuildConfigs where supported, and modern external build pipelines.

**Practical workflow:**

1. Create a simple application.
2. Write a Dockerfile.
3. Build the container image.
4. Push it to a registry.
5. Deploy the image on OpenShift.
6. Inspect the resulting workload.

**Example:** A development team builds a Node.js application, publishes the image to an approved registry, and deploys it to a development project.

### Day 14: Source-to-Image (S2I)

Source-to-Image is an OpenShift build approach that combines application source code with a builder image.

It can simplify application image creation without requiring developers to maintain a complete Dockerfile.

**Practical workflow:**

1. Understand the S2I concept.
2. Identify an appropriate builder image.
3. Prepare application source code.
4. Build an application image using an available S2I workflow.
5. Deploy the resulting image.
6. Compare the process with a Dockerfile-based build.

**Example:** A Java development team uses an approved builder image to create application images from source code while maintaining consistent build environments.

### Day 15: StatefulSets

StatefulSets manage applications that require stable identities and persistent storage.

They are commonly used for databases and distributed systems.

**Practical workflow:**

1. Understand the difference between Deployments and StatefulSets.
2. Create a StatefulSet manifest.
3. Configure a headless Service.
4. Observe stable Pod identities.
5. Attach persistent storage.
6. Scale the StatefulSet carefully.

**Example:** A database cluster requires predictable Pod identities and persistent volumes. StatefulSets provide the workload management foundation.

### Day 16: Jobs and CronJobs

Jobs execute tasks that must complete successfully. CronJobs schedule recurring tasks.

**Practical workflow:**

1. Create a Job.
2. Inspect its completion status.
3. Configure retry behavior.
4. Create a CronJob.
5. Schedule a recurring operation.
6. Inspect execution history and failed Jobs.

**Example:** A company schedules a nightly data-processing task using a CronJob instead of maintaining a permanently running application Pod.

### Day 17: Health Probes

Kubernetes provides startup, readiness, and liveness probes to manage application health.

These probes have different responsibilities and should be configured carefully.

**Practical workflow:**

1. Deploy an application with a health endpoint.
2. Configure a readiness probe.
3. Configure a liveness probe.
4. Configure a startup probe where required.
5. Simulate an application failure.
6. Observe how Kubernetes reacts.

**Example:** An application requires 60 seconds to initialize. A startup probe prevents Kubernetes from incorrectly restarting it before initialization is complete.

### Day 18: Resource Requests and Limits

Resource requests and limits help control CPU and memory consumption.

Incorrect resource configuration can cause scheduling failures, throttling, or out-of-memory termination.

**Practical workflow:**

1. Define CPU and memory requests.
2. Configure resource limits.
3. Deploy the application.
4. Inspect its resource allocation.
5. Generate controlled resource consumption.
6. Investigate throttling and OOMKilled events.

**Example:** A memory-intensive application repeatedly restarts because its memory limit is too low. The administrator reviews actual usage and adjusts the resource configuration.

### Day 19: Horizontal Pod Autoscaling

Horizontal Pod Autoscaling adjusts the number of workload replicas based on configured metrics.

**Practical workflow:**

1. Understand the Metrics API.
2. Configure application resource requests.
3. Create an HPA.
4. Generate controlled application load.
5. Observe replica changes.
6. Review scaling events and stabilization behavior.

**Example:** An online shop automatically increases frontend replicas during a traffic peak and reduces them when demand decreases.

### Day 20: Rolling Updates and Rollbacks

Application updates should minimize disruption.

Understand rolling updates, rollout strategies, deployment history, and rollback procedures.

**Practical workflow:**

1. Deploy an initial application version.
2. Update the container image.
3. Observe the rollout.
4. Configure appropriate readiness checks.
5. Introduce a faulty application version in a test environment.
6. Roll back to the previous version.

**Example:** A release introduces a broken application endpoint. The operations team identifies the failed rollout and restores the previous working version.

---

# Part 2: Cluster Administration

## Days 21–30: Cluster Operations and Administration

Move from application-level operations to cluster-level administration.

### Day 21: Cluster Operators

Operators manage important OpenShift platform capabilities.

Learn how Cluster Operators represent the health and availability of platform components.

**Practical workflow:**

1. List Cluster Operators.
2. Inspect their availability, progression, and degradation conditions.
3. Describe an Operator.
4. Inspect relevant events and logs.
5. Understand Operator-managed resources.
6. Identify how an unhealthy Operator can affect applications.

Commands:

```bash
oc get clusteroperators
oc describe clusteroperator <operator-name>
```

**Example:** The Ingress Operator reports a degraded condition. The administrator investigates its status and related ingress resources rather than assuming the application itself is responsible.

### Day 22: Nodes and Machine Management

Nodes provide the compute resources used by application workloads.

Understand node readiness, scheduling eligibility, maintenance, and machine management.

**Practical workflow:**

1. List cluster nodes.
2. Inspect node conditions.
3. Review CPU and memory capacity.
4. Cordon a test node.
5. Drain workloads when appropriate.
6. Uncordon the node after maintenance.

Commands:

```bash
oc get nodes
oc describe node <node-name>
oc adm cordon <node-name>
oc adm drain <node-name> --ignore-daemonsets
oc adm uncordon <node-name>
```

**Example:** A worker node requires maintenance. The administrator prevents new workloads from being scheduled and safely evicts eligible Pods before performing the maintenance.

### Day 23: Control Plane Components

Understand the responsibilities of the control plane and how its components maintain cluster state.

**Practical workflow:**

1. Identify control plane nodes.
2. Explore the API server.
3. Understand etcd.
4. Review scheduler responsibilities.
5. Study controller-manager functions.
6. Inspect control plane health through supported interfaces.

**Example:** Applications cannot create new Pods. The administrator investigates API availability, control plane health, and scheduler behavior.

### Day 24: etcd and Cluster State

etcd is the distributed key-value store used by Kubernetes to maintain cluster state.

Understand its importance, availability requirements, and backup responsibilities.

**Practical workflow:**

1. Learn the role of etcd in the control plane.
2. Understand quorum and distributed consensus.
3. Review the supported OpenShift backup procedure.
4. Understand how etcd backup and restore relate to disaster recovery.
5. Study the consequences of losing quorum.
6. Review backup security and retention.

**Example:** An organization prepares a disaster recovery procedure that includes supported etcd backup and restoration steps.

### Day 25: Cluster Configuration

OpenShift uses declarative resources to manage cluster-wide configuration.

Learn how platform settings are represented and controlled.

**Practical workflow:**

1. Explore cluster configuration resources.
2. Inspect the ClusterVersion resource.
3. Review DNS, networking, and ingress configuration.
4. Identify which settings are managed by Operators.
5. Make a controlled configuration change in a lab.
6. Observe the reconciliation process.

**Example:** An administrator needs to change a cluster-wide configuration. Instead of modifying a managed component manually, the administrator updates the appropriate configuration resource.

### Day 26: Machine Config Operator

The Machine Config Operator manages node-level operating system configuration.

Understand MachineConfig resources, MachineConfigPools, and controlled node updates.

**Practical workflow:**

1. Inspect MachineConfigPools.
2. Review existing MachineConfigs.
3. Understand how configurations are rendered.
4. Study the relationship between MachineConfig and node configuration.
5. Review the impact of a configuration update.
6. Monitor the pool until it returns to an updated state.

**Example:** An organization needs consistent node configuration across worker machines. MachineConfig resources provide a declarative mechanism for managing supported operating system settings.

### Day 27: Authentication and Identity Providers

OpenShift supports authentication through different identity providers.

Understand the authentication configuration and how users gain access to the platform.

**Practical workflow:**

1. Inspect authentication configuration.
2. Understand OAuth and identity providers.
3. Explore local and external identity integration concepts.
4. Review LDAP and Active Directory integration.
5. Test authentication using authorized accounts.
6. Investigate authentication failures.

**Example:** An enterprise integrates OpenShift with its corporate identity provider so employees can use centralized credentials.

### Day 28: RBAC and Role-Based Access Control

RBAC determines which users and service accounts can perform specific actions.

Understand Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings.

**Practical workflow:**

1. Create a test project.
2. Inspect available roles.
3. Create a RoleBinding.
4. Grant a user read-only access.
5. Test permissions using `oc auth can-i`.
6. Remove unnecessary permissions.

Commands:

```bash
oc get roles
oc get rolebindings
oc get clusterroles
oc auth can-i get pods -n development
```

**Example:** Developers should be able to inspect application Pods but must not modify cluster-wide infrastructure resources. RBAC provides the permission boundaries.

### Day 29: ResourceQuotas and LimitRanges

ResourceQuotas restrict the total resource consumption within a namespace.

LimitRanges define constraints for individual resources.

**Practical workflow:**

1. Create a test project.
2. Configure a ResourceQuota.
3. Configure a LimitRange.
4. Deploy workloads.
5. Exceed a configured resource threshold in a controlled test.
6. Inspect the resulting API response and events.

**Example:** A development team receives a defined CPU and memory allocation to prevent one project from consuming resources intended for other teams.

### Day 30: Service Accounts and Workload Identity

Service accounts provide identities for workloads and automation.

Understand service account permissions, tokens, and least-privilege access.

**Practical workflow:**

1. Create a dedicated service account.
2. Inspect its configuration.
3. Assign a limited RoleBinding.
4. Configure a workload to use the service account.
5. Test its authorized API operations.
6. Review token security and rotation behavior.

**Example:** A deployment automation Pod needs permission to read application resources. A dedicated service account provides controlled access without using an administrator's credentials.

---

## Days 31–40: Scheduling, Resources, and Scaling

These days explain how OpenShift decides where workloads run and how resources are distributed.

### Day 31: Kubernetes Scheduler

The scheduler assigns Pods to suitable nodes.

Understand resource availability, node constraints, affinity, and scheduling decisions.

**Practical workflow:**

1. Deploy a Pod with resource requests.
2. Inspect its assigned node.
3. Review node capacity.
4. Configure node selectors.
5. Observe scheduling decisions.
6. Investigate a Pod that cannot be scheduled.

**Example:** A workload requires a node with a particular hardware capability. The scheduler uses the Pod's scheduling constraints to identify eligible nodes.

### Day 32: Node Selectors and Affinity

Node selectors and affinity rules influence workload placement.

Learn the difference between required and preferred scheduling constraints.

**Practical workflow:**

1. Inspect node labels.
2. Apply a test label to a suitable node.
3. Create a Pod with a node selector.
4. Configure node affinity.
5. Compare required and preferred behavior.
6. Remove the test configuration.

**Example:** A team places specialized workloads on nodes with appropriate hardware labels.

### Day 33: Taints and Tolerations

Taints prevent workloads from being scheduled on particular nodes unless they tolerate the corresponding taint.

**Practical workflow:**

1. Understand taint effects.
2. Apply a test taint to a lab node.
3. Attempt to schedule a normal Pod.
4. Add a matching toleration.
5. Verify the scheduling result.
6. Remove the test taint.

**Example:** Dedicated infrastructure nodes are reserved for platform services. Taints and tolerations help control which workloads can use them.

### Day 34: Pod Disruption Budgets

Pod Disruption Budgets help maintain application availability during voluntary disruptions.

**Practical workflow:**

1. Deploy an application with multiple replicas.
2. Create a PodDisruptionBudget.
3. Configure minimum available replicas.
4. Perform a controlled node drain.
5. Observe eviction behavior.
6. Review how disruption budgets influence maintenance.

**Example:** A critical application must maintain a minimum number of available replicas during planned worker-node maintenance.

### Day 35: High Availability

High availability involves removing single points of failure across infrastructure and application layers.

**Practical workflow:**

1. Understand control plane availability.
2. Explore multiple control plane nodes.
3. Review etcd quorum requirements.
4. Deploy workloads across multiple workers.
5. Configure application replicas and disruption budgets.
6. Identify failure domains and recovery requirements.

**Example:** A production application is distributed across several worker nodes so that the loss of one node does not necessarily make the service unavailable.

### Day 36: Cluster Autoscaling

Cluster autoscaling adjusts infrastructure capacity when workloads cannot be scheduled or when resources are no longer required.

**Practical workflow:**

1. Understand the difference between Pod autoscaling and node autoscaling.
2. Explore MachineSets in supported cloud environments.
3. Review MachineAutoscaler configuration.
4. Understand ClusterAutoscaler behavior.
5. Generate controlled scheduling pressure.
6. Observe infrastructure scaling where supported.

**Example:** A cloud-based OpenShift cluster needs additional worker nodes during periods of increased application demand.

### Day 37: Topology Spread Constraints

Topology spread constraints help distribute workloads across infrastructure failure domains.

**Practical workflow:**

1. Inspect node topology labels.
2. Deploy a multi-replica workload.
3. Configure topology spread constraints.
4. Observe Pod distribution.
5. Simulate a node availability change.
6. Review scheduling behavior.

**Example:** An application should distribute replicas across availability zones to reduce the impact of a zone-level infrastructure failure.

### Day 38: Priority Classes and Preemption

Priority Classes influence scheduling order and can allow higher-priority workloads to displace lower-priority workloads.

**Practical workflow:**

1. Create two workload groups.
2. Define a PriorityClass.
3. Assign different priorities.
4. Create resource pressure in a lab.
5. Observe scheduling behavior.
6. Review the operational risks of preemption.

**Example:** Critical platform workloads receive higher scheduling priority than non-critical batch processing workloads.

### Day 39: Resource Optimization

Efficient resource allocation requires understanding actual usage rather than simply increasing limits.

**Practical workflow:**

1. Inspect Pod resource requests and limits.
2. Review available metrics.
3. Identify underutilized workloads.
4. Investigate CPU throttling.
5. Investigate memory pressure.
6. Adjust resource configuration and measure the result.

**Example:** An application consumes far less memory than its configured limit. The team reviews usage history and optimizes its resource allocation.

### Day 40: Application Scaling Strategy

Combine replicas, autoscaling, resource management, and availability controls.

**Practical workflow:**

1. Deploy a representative application.
2. Configure multiple replicas.
3. Add readiness and liveness probes.
4. Configure an HPA.
5. Define resource requests and limits.
6. Perform a controlled load test.
7. Document the scaling behavior.

**Example:** An online service handles normal traffic with a small number of replicas and automatically scales when demand increases.

---

# Part 3: Networking and Storage

## Days 41–50: OpenShift Networking

Networking connects workloads inside the cluster and exposes applications to external users.

### Day 41: Kubernetes Networking Fundamentals

Understand Pod networking, cluster communication, Services, and DNS.

**Practical workflow:**

1. Deploy two test applications.
2. Inspect their Pod IP addresses.
3. Create a Service for one application.
4. Test communication between the applications.
5. Inspect DNS resolution.
6. Review the cluster network architecture.

**Example:** A frontend Pod communicates with a backend Pod through a Service rather than using a hard-coded Pod IP.

### Day 42: OpenShift Software-Defined Networking

Understand the OpenShift networking implementation and its responsibilities.

Study the Container Network Interface, network components, and the supported network plugin for your OpenShift release.

**Practical workflow:**

1. Identify the configured cluster network type.
2. Inspect the Network Operator.
3. Review cluster network configuration.
4. Understand Pod network allocation.
5. Inspect network-related Pods and events.
6. Review the network plugin's documentation.

**Example:** A Pod cannot communicate with another Pod. The administrator investigates network configuration, node health, and network component status.

### Day 43: Services and DNS

Services and cluster DNS provide stable service discovery.

**Practical workflow:**

1. Create a Service.
2. Inspect its cluster IP.
3. Resolve its DNS name from another Pod.
4. Test communication using the Service name.
5. Review namespace-based DNS names.
6. Troubleshoot failed DNS resolution.

**Example:** A backend application is accessed through `database.production.svc.cluster.local` instead of an individual Pod address.

### Day 44: Ingress Controllers

Ingress Controllers manage external HTTP and HTTPS access to applications.

In OpenShift, the Ingress Operator manages the platform ingress infrastructure.

**Practical workflow:**

1. Inspect the Ingress Operator.
2. Review the default IngressController.
3. Understand the relationship between Routes and ingress infrastructure.
4. Inspect ingress-related resources.
5. Review load-balancer integration.
6. Investigate a failed external connection.

**Example:** Several applications are exposed through a shared ingress infrastructure while retaining separate hostnames.

### Day 45: TLS and Certificate Management

TLS protects communication between clients, ingress infrastructure, and application services.

**Practical workflow:**

1. Understand certificate chains and trust.
2. Inspect the default ingress certificate.
3. Create a test TLS Secret.
4. Configure a Route with TLS.
5. Test certificate validation.
6. Understand certificate expiration and renewal.

**Example:** A company exposes an application through a custom domain and uses an approved certificate issued by its corporate certificate authority.

### Day 46: Network Policies

Network Policies control which Pods can communicate with one another.

**Practical workflow:**

1. Deploy frontend and backend workloads.
2. Test unrestricted communication.
3. Create a default-deny policy.
4. Permit frontend-to-backend traffic.
5. Test permitted and denied connections.
6. Document the resulting network boundaries.

**Example:** A database should only accept connections from the application backend, not from every workload in the cluster.

### Day 47: Egress Traffic Management

Egress management controls how workloads communicate with external systems.

Understand egress traffic policies and OpenShift-specific egress controls.

**Practical workflow:**

1. Identify application outbound dependencies.
2. Review the cluster egress architecture.
3. Explore EgressFirewall where supported by the configured network implementation.
4. Configure a controlled test policy.
5. Verify allowed and blocked destinations.
6. Review DNS and proxy dependencies.

**Example:** A production application must communicate with an approved external payment API but should not have unrestricted outbound access.

### Day 48: Load Balancing

Load balancing distributes application traffic across available endpoints.

**Practical workflow:**

1. Deploy multiple application replicas.
2. Expose them through a Service.
3. Create a Route.
4. Inspect the endpoint distribution.
5. Review the role of the external load balancer.
6. Test application availability during a controlled Pod restart.

**Example:** An application receives thousands of requests and distributes them across multiple healthy replicas.

### Day 49: DNS and Custom Domains

Enterprise applications frequently use organization-specific DNS names.

**Practical workflow:**

1. Understand the cluster DNS domain.
2. Inspect Route hostnames.
3. Configure a test custom hostname.
4. Create the required DNS record.
5. Validate external resolution.
6. Test HTTPS connectivity.

**Example:** An organization publishes an application using `portal.example.com` instead of the default generated Route hostname.

### Day 50: Networking Troubleshooting

Learn a structured approach to diagnosing connectivity failures.

**Practical workflow:**

1. Check Pod status.
2. Verify Service selectors and endpoints.
3. Test DNS resolution.
4. Inspect Network Policies.
5. Test internal connectivity.
6. Inspect Route and ingress configuration.
7. Review network component health.

Useful commands:

```bash
oc get pods -o wide
oc get services
oc get endpoints
oc get routes
oc get networkpolicy
oc describe route <route-name>
```

**Example:** A web application is running, but users cannot access it. The administrator checks the Service, endpoints, Route, DNS, TLS configuration, and ingress infrastructure in a logical sequence.

---

## Days 51–60: Persistent Storage and Application Data

Containers are designed to be replaceable. Enterprise applications often require data to survive container and Pod replacement.

### Day 51: Container Storage Fundamentals

Understand the difference between container filesystems and persistent storage.

**Practical workflow:**

1. Create a test Pod.
2. Write a file inside its container.
3. Delete and recreate the Pod.
4. Observe what happens to the file.
5. Introduce a persistent volume.
6. Compare ephemeral and persistent data.

**Example:** A database must retain its data even when its application Pod is recreated.

### Day 52: Persistent Volumes and Claims

PersistentVolumes represent storage resources, while PersistentVolumeClaims request storage for workloads.

**Practical workflow:**

1. Inspect available StorageClasses.
2. Create a PersistentVolumeClaim.
3. Observe dynamic provisioning.
4. Mount the claim into a Pod.
5. Write test data.
6. Recreate the Pod and verify persistence.

**Example:** A PostgreSQL workload uses a PVC to retain database files independently of its container lifecycle.

### Day 53: StorageClasses

StorageClasses describe storage provisioning behavior.

**Practical workflow:**

1. List StorageClasses.
2. Inspect provisioner information.
3. Understand reclaim policies.
4. Review volume binding modes.
5. Create a PVC using a selected StorageClass.
6. Verify the resulting volume.

**Example:** Development workloads use a lower-cost storage class, while production databases use an approved high-performance storage class.

### Day 54: Access Modes and Volume Modes

Understand ReadWriteOnce, ReadOnlyMany, ReadWriteMany, and ReadWriteOncePod where supported.

Also distinguish filesystem and block volume modes.

**Practical workflow:**

1. Review supported access modes.
2. Create test PVCs.
3. Mount volumes using supported access patterns.
4. Compare filesystem and block usage.
5. Inspect scheduling and attachment behavior.
6. Document storage limitations.

**Example:** A shared content-management application requires storage accessible by multiple Pods. The selected storage backend must support the required access pattern.

### Day 55: Stateful Applications and Storage

Combine StatefulSets with persistent storage.

**Practical workflow:**

1. Deploy a StatefulSet.
2. Configure volume claim templates.
3. Create persistent data.
4. Scale the StatefulSet.
5. Inspect generated PVCs.
6. Verify data retention.

**Example:** A database cluster uses individual persistent volumes for its members to maintain predictable data ownership.

### Day 56: Storage Troubleshooting

Storage failures can prevent workloads from starting or accessing application data.

**Practical workflow:**

1. Inspect PVC status.
2. Inspect PV status.
3. Review StorageClass configuration.
4. Check Pod events.
5. Investigate volume attachment and mount errors.
6. Review storage backend health.

Useful commands:

```bash
oc get pvc -A
oc get pv
oc get storageclass
oc describe pvc <claim-name>
oc describe pod <pod-name>
```

**Example:** A Pod remains in `ContainerCreating` because its volume cannot be mounted. The administrator follows the PVC, PV, storage backend, and Pod events to locate the problem.

### Day 57: Backup and Restore Strategies

Persistent storage requires an appropriate backup and recovery strategy.

**Practical workflow:**

1. Identify application data.
2. Define recovery objectives.
3. Review application-consistent backup requirements.
4. Explore supported OpenShift backup tooling.
5. Perform a test backup.
6. Restore into an isolated environment.
7. Validate application data.

**Example:** A production database backup is only considered successful after the team has demonstrated that it can restore the data and start the application.

### Day 58: Volume Snapshots

Volume snapshots provide point-in-time storage copies when supported by the storage driver.

**Practical workflow:**

1. Verify snapshot support.
2. Inspect VolumeSnapshotClasses.
3. Create a test PVC.
4. Write sample data.
5. Create a VolumeSnapshot.
6. Restore a new PVC from the snapshot.
7. Validate the restored data.

**Example:** An application team creates a storage snapshot before a major database maintenance operation.

### Day 59: NFS and Shared Storage

Understand shared filesystem storage and its use cases.

**Practical workflow:**

1. Understand NFS fundamentals.
2. Review the cluster's supported NFS storage integration.
3. Configure an approved NFS-backed storage solution in a lab.
4. Create a PVC.
5. Mount the volume in a workload.
6. Test access from multiple Pods where supported.

**Example:** Multiple application replicas need access to shared document files stored on an NFS-backed volume.

### Day 60: Storage Architecture Design

Combine storage requirements with application architecture.

**Practical workflow:**

1. Classify application data.
2. Identify persistence and performance requirements.
3. Select an appropriate storage backend.
4. Define access modes and capacity.
5. Establish backup and recovery procedures.
6. Document security and availability requirements.

**Example:** A production application uses separate storage approaches for relational database files, shared documents, and temporary cache data.

---

# Part 4: Security and Platform Engineering

## Days 61–70: OpenShift Security and Compliance

Security is a core part of OpenShift architecture, not an optional configuration layer.

### Day 61: OpenShift Security Model

Understand the security controls that protect the cluster and its workloads.

**Practical workflow:**

1. Review the Kubernetes security model.
2. Explore OpenShift security defaults.
3. Understand namespace isolation.
4. Review RBAC.
5. Study Security Context Constraints.
6. Identify the principle of least privilege.

**Example:** A developer application should not require cluster administrator privileges to run. The platform team defines the minimum permissions required.

### Day 62: Security Context Constraints

Security Context Constraints (SCCs) control security-related permissions for Pods in OpenShift.

They influence whether workloads can run as privileged containers, use particular capabilities, or access host resources.

**Practical workflow:**

1. List available SCCs.
2. Inspect the `restricted` SCC.
3. Understand how service accounts are associated with SCC permissions.
4. Deploy a standard application.
5. Inspect its security context.
6. Investigate an application rejected by admission because of an incompatible security configuration.

**Example:** A legacy container expects to run as root. The administrator investigates the requirement and works with the application team to adapt the image rather than immediately granting privileged access.

### Day 63: Linux Capabilities and Container Security

Linux capabilities divide traditionally powerful root privileges into smaller permission units.

Understand how container security contexts influence runtime privileges.

**Practical workflow:**

1. Review Linux user and group concepts.
2. Understand container user IDs.
3. Inspect security context settings.
4. Review Linux capabilities.
5. Test a workload with unnecessary privileges removed.
6. Validate application functionality.

**Example:** A web application does not need privileged access or additional Linux capabilities. Its container configuration should use the minimum permissions required.

### Day 64: Secrets Management

Secrets should be protected throughout their lifecycle.

**Practical workflow:**

1. Identify sensitive application configuration.
2. Create a Kubernetes Secret.
3. Mount the Secret into a workload.
4. Review RBAC permissions.
5. Explore external secrets management integrations.
6. Define a rotation procedure.

**Example:** A database password is stored in an approved secrets system and made available to the application through a controlled integration.

### Day 65: Image Security and Vulnerability Scanning

Container images can introduce vulnerable libraries, outdated operating system packages, and misconfigurations.

**Practical workflow:**

1. Understand image layers.
2. Review container image vulnerability scanning.
3. Inspect image metadata and provenance.
4. Establish an approved base-image policy.
5. Scan a test image.
6. Define remediation and rebuild procedures.

**Example:** A security scan identifies an outdated library in an application image. The development team updates the dependency and rebuilds the image.

### Day 66: Network Security

Network security reduces unnecessary communication between workloads and external systems.

**Practical workflow:**

1. Map application communication flows.
2. Define trust boundaries.
3. Implement Network Policies.
4. Restrict unnecessary egress traffic.
5. Test allowed and denied connections.
6. Document required network paths.

**Example:** A database accepts traffic only from approved backend Pods, while unrelated namespaces are denied access.

### Day 67: Audit Logging

Audit logs provide information about API activity and administrative operations.

**Practical workflow:**

1. Understand Kubernetes API auditing.
2. Review OpenShift audit logging capabilities.
3. Identify relevant audit events.
4. Explore the configured log collection architecture.
5. Define retention requirements.
6. Investigate a simulated unauthorized operation.

**Example:** A security team investigates who changed a production deployment and when the change occurred.

### Day 68: Security Compliance and Configuration

Enterprise environments often require compliance with internal policies and external standards.

**Practical workflow:**

1. Identify organizational security requirements.
2. Review the Compliance Operator where applicable.
3. Explore compliance profiles.
4. Understand scan results.
5. Identify failed controls.
6. Define remediation and exception workflows.

**Example:** A company evaluates its OpenShift configuration against an approved security baseline and tracks findings through a remediation process.

### Day 69: Pod Security and Admission Controls

Admission controls validate or modify resources before they are persisted.

**Practical workflow:**

1. Understand the Kubernetes admission process.
2. Explore validating and mutating admission webhooks.
3. Review Pod Security Admission concepts.
4. Inspect existing admission policies.
5. Test an approved policy in a lab.
6. Evaluate policy impact before enforcement.

**Example:** An organization prevents workloads from requesting privileged container execution unless a documented exception is approved.

### Day 70: Enterprise Security Architecture

Combine identity, RBAC, SCCs, secrets, network security, and auditing.

**Practical workflow:**

1. Define platform administrator roles.
2. Define developer and application operator roles.
3. Establish namespace isolation.
4. Define workload security standards.
5. Integrate approved identity and secrets systems.
6. Create an audit and compliance checklist.

**Example:** A public-sector organization separates platform administration from application development and uses centralized identity, least-privilege permissions, and auditable change procedures.

---

## Days 71–80: Operators and Cluster Lifecycle

Operators automate the installation and ongoing management of complex applications and platform components.

### Day 71: Understanding the Operator Pattern

An Operator extends Kubernetes using application-specific operational knowledge.

**Practical workflow:**

1. Understand declarative resource management.
2. Learn the controller reconciliation loop.
3. Explore Custom Resource Definitions.
4. Understand Custom Resources.
5. Review the relationship between an Operator and its managed application.
6. Inspect an installed Operator.

**Example:** A database Operator can manage database deployment, configuration, and certain lifecycle operations through custom resources.

### Day 72: Operator Lifecycle Manager

Operator Lifecycle Manager (OLM) manages the installation and lifecycle of Operators in supported OpenShift releases.

**Practical workflow:**

1. Explore the OperatorHub.
2. Understand CatalogSources.
3. Review Subscriptions.
4. Inspect InstallPlans.
5. Examine installed ClusterServiceVersions.
6. Understand approval and upgrade strategies.

**Example:** A platform administrator installs a supported monitoring Operator through the OpenShift console and reviews its installation status.

### Day 73: Custom Resource Definitions

CRDs extend the Kubernetes API with new resource types.

**Practical workflow:**

1. List available API resources.
2. Identify installed CRDs.
3. Inspect a CRD schema.
4. Understand the relationship between a CRD and its Custom Resources.
5. Create a test Custom Resource.
6. Observe how the responsible controller reacts.

Commands:

```bash
oc api-resources
oc get crds
oc explain <resource-kind>
```

**Example:** A platform team installs an Operator that introduces a custom resource for managing application database clusters.

### Day 74: Building and Understanding Controllers

Controllers continuously compare the actual state with the desired state.

**Practical workflow:**

1. Understand reconciliation.
2. Explore controller responsibilities.
3. Review events generated by a controller.
4. Study desired-state and actual-state differences.
5. Investigate a controller that cannot reconcile a resource.
6. Review controller logs and status conditions.

**Example:** An Operator detects that a database replica is missing and attempts to restore the desired replica count.

### Day 75: OpenShift Cluster Upgrades

Cluster upgrades require preparation, compatibility checks, and operational planning.

**Practical workflow:**

1. Inspect the current cluster version.
2. Review available update recommendations.
3. Check Cluster Operator health.
4. Review compatibility and deprecation information.
5. Prepare a maintenance and recovery plan.
6. Monitor the upgrade through supported OpenShift procedures.

Commands:

```bash
oc get clusterversion
oc get clusteroperators
oc adm upgrade
```

**Example:** An enterprise plans a minor OpenShift update. Before starting, the team verifies cluster health, reviews release notes, checks application compatibility, and prepares operational communication.

### Day 76: Disconnected OpenShift Environments

Disconnected environments cannot freely access external registries or internet resources.

Understand mirrored release content, internal registries, and disconnected installation and update workflows.

**Practical workflow:**

1. Understand connected and disconnected architectures.
2. Review release image mirroring.
3. Understand the role of an approved internal registry.
4. Explore ImageDigestMirrorSet and related configuration where applicable.
5. Review disconnected Operator catalog management.
6. Design a controlled update process.

**Example:** A restricted enterprise environment mirrors approved OpenShift release images and Operator content into an internal registry before performing updates.

### Day 77: Cluster Backup and Disaster Recovery

Disaster recovery requires more than backing up application manifests.

**Practical workflow:**

1. Identify critical cluster configuration.
2. Review supported etcd backup procedures.
3. Identify application data backup requirements.
4. Document cluster recovery prerequisites.
5. Perform a recovery exercise in an isolated environment.
6. Validate applications and platform health.

**Example:** A platform team practices restoring cluster state and application data after a simulated infrastructure failure.

### Day 78: Cluster Capacity and Performance

Understand how to evaluate cluster resource availability and performance.

**Practical workflow:**

1. Inspect node capacity and allocatable resources.
2. Review workload requests and limits.
3. Examine resource consumption.
4. Identify scheduling bottlenecks.
5. Review cluster scaling options.
6. Create a capacity planning report.

**Example:** A platform team identifies that a cluster is approaching its memory capacity and plans additional worker infrastructure before applications are affected.

### Day 79: Multi-Cluster Architecture

Large enterprises frequently operate multiple OpenShift clusters.

Understand cluster separation, governance, workload placement, and centralized operations.

**Practical workflow:**

1. Understand cluster roles and environments.
2. Design development, test, and production separation.
3. Explore centralized identity and policy concepts.
4. Review multi-cluster monitoring.
5. Study cluster lifecycle consistency.
6. Document a multi-cluster operating model.

**Example:** A company operates separate OpenShift clusters for development, testing, and production to isolate risk and support controlled releases.

### Day 80: Platform Engineering and Standardization

Platform engineering creates reusable capabilities for application teams.

**Practical workflow:**

1. Identify common application deployment requirements.
2. Define approved templates and standards.
3. Establish namespace provisioning procedures.
4. Define resource and security defaults.
5. Automate repetitive administrative operations.
6. Document a self-service application onboarding process.

**Example:** A platform team provides standardized project templates containing approved resource quotas, RBAC, network policies, and deployment conventions.

---

# Part 5: Automation and Production Operations

## Days 81–90: CI/CD, GitOps, and Automation

Modern OpenShift operations rely on repeatable, automated workflows.

### Day 81: CI/CD Fundamentals

Understand the stages of a software delivery pipeline.

**Practical workflow:**

1. Review source control workflows.
2. Understand build and test stages.
3. Build a container image.
4. Scan the image.
5. Publish it to a registry.
6. Prepare a deployment artifact.

**Example:** A developer pushes code to Git. A CI pipeline tests the application, builds its image, scans it, and publishes an approved artifact.

### Day 82: GitLab CI and OpenShift

Connect software delivery pipelines with OpenShift deployment processes.

**Practical workflow:**

1. Create a GitLab project.
2. Store application source code.
3. Create a pipeline configuration.
4. Build and test the application.
5. Publish an image.
6. Deploy using an authorized OpenShift service account.

**Example:** Every approved commit triggers an automated deployment to a development namespace.

### Day 83: OpenShift Pipelines and Tekton

Tekton provides Kubernetes-native pipeline capabilities.

**Practical workflow:**

1. Understand Pipeline, Task, and PipelineRun resources.
2. Review OpenShift Pipelines installation requirements.
3. Create a simple Task.
4. Create a Pipeline.
5. Execute a PipelineRun.
6. Inspect execution results.

**Example:** A platform team builds a reusable pipeline that performs tests, builds an image, and publishes it to an approved registry.

### Day 84: GitOps Fundamentals

GitOps uses Git as the source of truth for declarative infrastructure and application configuration.

**Practical workflow:**

1. Create a Git repository.
2. Store Kubernetes manifests.
3. Understand desired-state management.
4. Make a configuration change.
5. Review the Git history.
6. Understand reconciliation and drift detection.

**Example:** A developer changes the replica count in Git. A GitOps controller detects the change and reconciles the cluster.

### Day 85: Argo CD Architecture

Argo CD automates application delivery using GitOps principles.

**Practical workflow:**

1. Understand the Argo CD architecture.
2. Explore the API server, repository server, and application controller.
3. Connect a Git repository.
4. Create an Application resource.
5. Synchronize an application.
6. Inspect application health and synchronization status.

**Example:** Argo CD continuously monitors a repository and deploys approved application manifests to an OpenShift namespace.

### Day 86: Argo CD Sync, Self-Healing, and Rollback

Understand how synchronization and reconciliation maintain application state.

**Practical workflow:**

1. Deploy an application through Argo CD.
2. Enable automated synchronization where appropriate.
3. Explore pruning and self-healing.
4. Modify a live resource manually.
5. Observe drift detection.
6. Revert the desired state through Git.

**Example:** An administrator manually changes a production Deployment. Argo CD detects the difference and restores the Git-defined configuration when self-healing is enabled.

### Day 87: Helm on OpenShift

Helm packages Kubernetes resources into reusable charts.

**Practical workflow:**

1. Install Helm.
2. Explore a chart structure.
3. Review `Chart.yaml` and `values.yaml`.
4. Install a chart.
5. Override configuration values.
6. Upgrade and uninstall a release.

Commands:

```bash
helm repo add <repository-name> <repository-url>
helm repo update
helm install my-app <chart-name>
helm list
helm upgrade my-app <chart-name>
```

**Example:** A team maintains one Helm chart and uses different values files for development, testing, and production.

### Day 88: Ansible for OpenShift Automation

Ansible can automate repeatable infrastructure and platform operations.

**Practical workflow:**

1. Review Ansible inventory and playbooks.
2. Understand modules and collections.
3. Authenticate to OpenShift using an approved method.
4. Create a project through automation.
5. Apply application configuration.
6. Validate the resulting resources.

**Example:** A platform engineer creates a reusable Ansible playbook to provision namespaces, configure quotas, and establish standard RBAC permissions.

### Day 89: Terraform and OpenShift Infrastructure

Terraform manages infrastructure using declarative configuration.

It can provision the infrastructure on which OpenShift runs and, where appropriate, manage supported resources through providers.

**Practical workflow:**

1. Understand providers and resources.
2. Review infrastructure configuration files.
3. Provision a test cloud resource.
4. Understand Terraform state.
5. Review `plan` and `apply`.
6. Integrate infrastructure provisioning with cluster deployment workflows.

**Example:** An enterprise provisions cloud networking and compute infrastructure using Terraform before deploying or expanding its OpenShift environment.

### Day 90: Infrastructure as Code and GitOps Integration

Combine infrastructure provisioning with application configuration management.

**Practical workflow:**

1. Store infrastructure code in Git.
2. Store application manifests separately.
3. Define clear ownership boundaries.
4. Automate infrastructure validation.
5. Use GitOps for application reconciliation.
6. Establish change approval and rollback procedures.

**Example:** Terraform provisions cloud infrastructure, Ansible configures supporting systems, and Argo CD manages application deployments inside OpenShift.

---

## Days 91–100: Monitoring, Troubleshooting, and Enterprise Operations

The final ten days focus on operating OpenShift in real production environments.

### Day 91: OpenShift Monitoring Architecture

Understand the monitoring stack and its responsibilities.

**Practical workflow:**

1. Explore the OpenShift monitoring architecture.
2. Identify Prometheus and Alertmanager responsibilities.
3. Review monitoring configuration.
4. Explore available metrics.
5. Understand cluster and user workload monitoring.
6. Identify monitoring limitations and retention requirements.

**Example:** A platform engineer uses cluster metrics to identify a worker node experiencing sustained CPU pressure.

### Day 92: Prometheus and Metrics

Prometheus collects and stores time-series metrics.

**Practical workflow:**

1. Understand metric types.
2. Explore PromQL.
3. Query CPU and memory metrics.
4. Review Pod and node metrics.
5. Identify resource usage trends.
6. Build a simple operational dashboard.

**Example:** An application team uses metrics to identify increasing memory consumption before it causes application failures.

### Day 93: Grafana Dashboards

Grafana provides visualization for metrics and operational data.

**Practical workflow:**

1. Understand data sources.
2. Connect an approved Prometheus-compatible data source.
3. Create a dashboard.
4. Add CPU and memory panels.
5. Create application health visualizations.
6. Define dashboard ownership and access permissions.

**Example:** A platform team creates dashboards showing cluster capacity, application availability, and resource consumption.

### Day 94: Alerting and Incident Management

Alerting helps identify operational problems before they become major incidents.

**Practical workflow:**

1. Understand alert rules.
2. Review Alertmanager.
3. Define application availability alerts.
4. Configure resource-related alerts.
5. Review alert routing and notification channels.
6. Test the incident response workflow.

**Example:** An alert is triggered when an application has insufficient available replicas. The operations team receives the notification and begins investigating.

### Day 95: Logging Architecture

Logs provide information about application and infrastructure behavior.

**Practical workflow:**

1. Understand container stdout and stderr.
2. Retrieve logs using `oc logs`.
3. Explore the cluster logging architecture.
4. Understand log collection and forwarding.
5. Review retention and access controls.
6. Correlate logs with metrics and events.

**Example:** An application becomes unavailable after a deployment. The engineer correlates application logs with Pod events and deployment history.

### Day 96: Troubleshooting Failed Pods

Learn a repeatable troubleshooting methodology.

**Practical workflow:**

1. Identify the Pod state.
2. Inspect the Pod specification.
3. Review events.
4. Retrieve container logs.
5. Check image availability.
6. Validate configuration and secrets.
7. Inspect storage and networking dependencies.
8. Document the root cause.

Useful commands:

```bash
oc get pods -o wide
oc describe pod <pod-name>
oc logs <pod-name> --previous
oc get events --sort-by=.metadata.creationTimestamp
```

**Example:** A Pod enters `CrashLoopBackOff`. The engineer checks previous container logs and discovers that the application cannot connect to its database because of an incorrect configuration value.

### Day 97: Troubleshooting Cluster Components

Application failures can originate from platform components.

**Practical workflow:**

1. Inspect Cluster Operator health.
2. Check node conditions.
3. Review API availability.
4. Investigate ingress and DNS.
5. Inspect network and storage components.
6. Review relevant platform events and logs.
7. Escalate issues using the appropriate support process.

**Example:** Several applications become inaccessible simultaneously. Instead of troubleshooting each application independently, the engineer investigates shared ingress infrastructure.

### Day 98: Production Incident Management

Technical troubleshooting must be combined with structured incident management.

**Practical workflow:**

1. Identify the impact and affected services.
2. Establish an incident timeline.
3. Collect relevant logs, metrics, and events.
4. Identify the most likely failure domain.
5. Apply a safe mitigation.
6. Validate service recovery.
7. Document root cause and preventive actions.

**Example:** A worker node becomes unavailable. The operations team evaluates application impact, confirms replica availability, restores infrastructure capacity, and documents the incident.

### Day 99: OpenShift Architecture Review

Combine the knowledge acquired throughout the programme.

**Practical workflow:**

1. Review control plane architecture.
2. Review worker-node responsibilities.
3. Evaluate networking and storage.
4. Review security boundaries.
5. Examine monitoring and alerting.
6. Evaluate backup and recovery.
7. Identify operational risks.
8. Create an architecture improvement plan.

**Example:** An engineering team reviews a production cluster and identifies missing network restrictions, insufficient monitoring, and inadequate recovery testing.

### Day 100: Build and Present an Enterprise OpenShift Environment

The final day combines administration, application deployment, security, automation, and monitoring.

**Practical workflow:**

1. Create a Git repository for the application.
2. Build and publish a container image.
3. Deploy the application to OpenShift.
4. Configure Services and Routes.
5. Define RBAC and Network Policies.
6. Configure resource requests and limits.
7. Add persistent storage if required.
8. Implement monitoring and alerting.
9. Automate deployment using GitOps.
10. Document architecture, troubleshooting, and recovery procedures.

**Example:** Deliver a complete cloud-native application platform with controlled access, repeatable deployments, persistent data, monitoring, and operational documentation.

The final deliverable should demonstrate not only that the application works, but also that it can be operated, secured, monitored, and maintained.

---

# 10 Real-World OpenShift Projects

The following projects transform the theoretical knowledge into practical engineering experience.

Each project represents a realistic enterprise scenario. They can be completed independently or combined into a larger portfolio project.

## Project 1: Deploy a Microservices Application on OpenShift

**Scenario:** An e-commerce application consists of frontend, backend, and database services.

**Objectives:**

- Deploy multiple application components.
- Configure Services and Routes.
- Manage application configuration.
- Implement health checks.
- Monitor application availability.

**Implementation workflow:**

1. Design a simple microservices architecture.
2. Create separate OpenShift projects or namespaces according to the required isolation model.
3. Deploy the frontend application.
4. Deploy backend services.
5. Configure internal Services and service discovery.
6. Deploy the database using an appropriate persistent storage design.
7. Configure ConfigMaps and Secrets.
8. Expose the frontend through a Route.
9. Add readiness and liveness probes.
10. Test application communication and failure behavior.

**Expected result:** A working microservices application deployed and managed through OpenShift resources.

**Suggested technologies:** OpenShift, Docker, Kubernetes, Node.js, React, MySQL, Redis.

## Project 2: Build an Enterprise CI/CD Pipeline

**Scenario:** A development team wants to automate application testing, image creation, and deployment.

**Objectives:**

- Implement automated builds.
- Run application tests.
- Publish container images.
- Deploy to OpenShift.
- Introduce controlled release processes.

**Implementation workflow:**

1. Create a Git repository.
2. Add application source code and a Dockerfile.
3. Create a GitLab CI pipeline.
4. Add linting and unit tests.
5. Build the container image.
6. Scan the image using an approved security tool.
7. Push the image to a registry.
8. Deploy to a development namespace.
9. Introduce a manual approval stage for production.
10. Validate the deployment and retain release history.

**Expected result:** A repeatable CI/CD pipeline that moves application code from Git to OpenShift.

**Suggested technologies:** GitLab CI, Docker, OpenShift, container registry, vulnerability scanning.

## Project 3: Implement GitOps with Argo CD

**Scenario:** An enterprise wants Git to become the authoritative source for application configuration.

**Objectives:**

- Implement GitOps.
- Manage declarative manifests.
- Detect configuration drift.
- Automate synchronization.
- Implement controlled rollback.

**Implementation workflow:**

1. Create a Git repository for Kubernetes manifests.
2. Organize manifests by application and environment.
3. Install or enable the supported Argo CD integration.
4. Connect the repository.
5. Create an Argo CD Application.
6. Deploy the application.
7. Enable automated synchronization where appropriate.
8. Test drift detection by modifying a live resource.
9. Revert the desired state through Git.
10. Document the synchronization and rollback process.

**Expected result:** An application continuously reconciled against its Git-defined desired state.

**Suggested technologies:** OpenShift GitOps, Argo CD, Git, Kustomize, Helm.

## Project 4: Design an Enterprise RBAC and Security Model

**Scenario:** Developers need access to application resources but must not modify cluster infrastructure.

**Objectives:**

- Implement least-privilege access.
- Separate administrative responsibilities.
- Define namespace-level permissions.
- Apply workload security controls.
- Validate permissions.

**Implementation workflow:**

1. Identify platform administrators, developers, and application operators.
2. Create separate test projects.
3. Define the required permissions for each role.
4. Create or reuse appropriate Roles and ClusterRoles.
5. Create RoleBindings and ClusterRoleBindings.
6. Configure workload service accounts.
7. Review SCC assignments.
8. Test permissions using `oc auth can-i`.
9. Verify that developers cannot perform unauthorized operations.
10. Document the access model and approval process.

**Expected result:** A documented and tested enterprise access-control model.

**Suggested technologies:** OpenShift RBAC, SCC, service accounts, LDAP or Active Directory integration.

## Project 5: Configure Persistent Storage for a Stateful Application

**Scenario:** A database must retain data when application Pods restart or move between nodes.

**Objectives:**

- Understand dynamic storage provisioning.
- Configure PVCs.
- Deploy a StatefulSet.
- Test data persistence.
- Implement backup and restore.

**Implementation workflow:**

1. Inspect available StorageClasses.
2. Select an appropriate storage backend.
3. Create a PersistentVolumeClaim.
4. Deploy a database StatefulSet.
5. Mount persistent storage.
6. Insert sample data.
7. Restart the database Pod.
8. Verify that the data remains available.
9. Perform a supported backup.
10. Restore the data in a test environment.

**Expected result:** A stateful application with persistent data and a tested recovery process.

**Suggested technologies:** OpenShift, StatefulSets, PVCs, StorageClasses, PostgreSQL, CSI storage drivers.

## Project 6: Build a Monitoring and Alerting Platform

**Scenario:** The operations team needs visibility into application health and cluster resource consumption.

**Objectives:**

- Collect metrics.
- Build dashboards.
- Define alert rules.
- Detect resource problems.
- Improve incident response.

**Implementation workflow:**

1. Explore the available OpenShift monitoring stack.
2. Identify application metrics.
3. Enable user workload monitoring where required.
4. Deploy or integrate an application exposing metrics.
5. Configure appropriate metric collection.
6. Create dashboards using an approved visualization platform.
7. Define CPU, memory, and availability alerts.
8. Configure notification routing.
9. Simulate an application failure.
10. Verify alert delivery and response procedures.

**Expected result:** An operational monitoring solution that provides visibility into applications and infrastructure.

**Suggested technologies:** Prometheus, Alertmanager, Grafana, OpenShift Monitoring.

## Project 7: Implement Network Segmentation

**Scenario:** A production application consists of frontend, backend, and database components. Each component should communicate only with approved services.

**Objectives:**

- Understand Pod communication.
- Implement Network Policies.
- Restrict unnecessary traffic.
- Validate network boundaries.
- Document allowed communication flows.

**Implementation workflow:**

1. Deploy frontend, backend, and database Pods.
2. Verify initial communication.
3. Define the required traffic flows.
4. Create a default-deny policy where appropriate.
5. Permit frontend-to-backend traffic.
6. Permit backend-to-database traffic.
7. Test prohibited communication.
8. Review egress requirements.
9. Validate application functionality.
10. Document the security architecture.

**Expected result:** A segmented application network with explicitly defined communication paths.

**Suggested technologies:** OpenShift, Kubernetes Network Policies, CNI networking.

## Project 8: Automate OpenShift Administration with Ansible

**Scenario:** A platform team repeatedly provisions projects and applies standard configuration.

**Objectives:**

- Automate administrative tasks.
- Reduce manual configuration errors.
- Create reusable playbooks.
- Implement repeatable provisioning.
- Validate automation results.

**Implementation workflow:**

1. Install Ansible and the required supported collections.
2. Configure an approved authentication method.
3. Create an inventory and project configuration variables.
4. Write a playbook to create a project.
5. Configure resource quotas and limit ranges.
6. Create application service accounts.
7. Apply RBAC permissions.
8. Add network policies.
9. Execute the playbook.
10. Validate the resulting cluster resources.

**Expected result:** A reusable automation workflow for standardized project provisioning.

**Suggested technologies:** Ansible, OpenShift, Kubernetes modules, Git.

## Project 9: Operate a Disconnected OpenShift Environment

**Scenario:** An organization operates OpenShift in a restricted network without direct access to public registries.

**Objectives:**

- Understand disconnected architecture.
- Mirror approved images.
- Manage internal registries.
- Prepare disconnected updates.
- Establish repeatable procedures.

**Implementation workflow:**

1. Review the disconnected environment requirements.
2. Design the internal registry architecture.
3. Configure the required trust and authentication.
4. Mirror approved OpenShift release content using the supported procedure.
5. Configure image mirroring resources where applicable.
6. Review Operator catalog mirroring.
7. Validate image availability from the cluster.
8. Prepare an update plan.
9. Monitor the update process.
10. Document registry recovery and maintenance procedures.

**Expected result:** A documented and validated process for operating and updating a disconnected OpenShift environment.

**Suggested technologies:** OpenShift, internal container registry, release mirroring tools, Operator Lifecycle Manager.

## Project 10: Production Incident Response and Root-Cause Analysis

**Scenario:** A production application is unavailable even though the OpenShift cluster appears healthy.

**Objectives:**

- Investigate application failures.
- Correlate events, logs, and metrics.
- Identify infrastructure dependencies.
- Restore service safely.
- Produce a root-cause analysis.

**Implementation workflow:**

1. Define a controlled failure scenario.
2. Identify the affected application and namespace.
3. Inspect Pod states and restart counts.
4. Review current and previous container logs.
5. Inspect events and rollout history.
6. Check Services, endpoints, Routes, and DNS.
7. Inspect resource usage and storage dependencies.
8. Review relevant Cluster Operators and node conditions.
9. Apply a safe mitigation and verify recovery.
10. Write an incident report containing impact, root cause, resolution, and preventive actions.

**Expected result:** A complete troubleshooting report demonstrating a systematic production incident response.

**Suggested technologies:** OpenShift CLI, Prometheus, Grafana, logging platform, Git, incident management tools.

---

# 100 OpenShift Questions and Answers

These questions are intended for technical revision, self-assessment, and interview preparation.

They progress from fundamental concepts to architecture, administration, security, networking, storage, automation, and troubleshooting.

## Section 1: OpenShift Fundamentals

### 1. What is OpenShift?

OpenShift is an enterprise Kubernetes-based platform that provides container orchestration, application deployment, security, networking, monitoring, and operational management capabilities.

### 2. What is the difference between Kubernetes and OpenShift?

Kubernetes provides the core container orchestration platform. OpenShift builds on Kubernetes with additional enterprise capabilities, including integrated developer workflows, Routes, security controls, Operators, and platform management tools.

### 3. What is a container?

A container is an isolated process environment that packages an application with its required dependencies.

### 4. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and can share storage.

### 5. What is a Node?

A Node is a machine that provides compute resources for running Kubernetes workloads.

### 6. What is a Project in OpenShift?

A Project is an OpenShift abstraction built on a Kubernetes namespace. It provides a logical boundary for organizing resources and managing access.

### 7. What is the OpenShift CLI?

The `oc` CLI is the command-line interface used to interact with OpenShift clusters and manage Kubernetes and OpenShift resources.

### 8. What is the difference between `oc` and `kubectl`?

Both interact with the Kubernetes API. `kubectl` is the standard Kubernetes CLI, while `oc` includes Kubernetes functionality and additional OpenShift-specific commands.

### 9. What is the OpenShift Web Console?

It is a graphical interface for managing cluster resources, applications, configuration, and administrative operations.

### 10. What is a container image?

A container image is an immutable package containing an application and the filesystem layers required to run it.

## Section 2: Architecture and Core Components

### 11. What is the control plane?

The control plane manages the cluster's desired state, API operations, scheduling, and resource reconciliation.

### 12. What is the API Server?

The API Server exposes the Kubernetes API and processes requests to create, read, update, and delete cluster resources.

### 13. What is etcd?

etcd is a distributed key-value store that holds Kubernetes cluster state and configuration data.

### 14. What is the Kubernetes Scheduler?

The scheduler assigns unscheduled Pods to suitable nodes based on resource availability and scheduling constraints.

### 15. What is the Controller Manager?

It runs controllers that monitor cluster resources and work to maintain the desired state.

### 16. What are worker nodes?

Worker nodes provide the environment where application Pods execute.

### 17. What is the Machine Config Operator?

The Machine Config Operator manages supported operating system and machine configuration across OpenShift nodes.

### 18. What is the Cluster Version Operator?

The Cluster Version Operator manages the OpenShift cluster version and coordinates cluster updates.

### 19. What are Cluster Operators?

Cluster Operators manage important platform components and expose their operational health through Kubernetes resources.

### 20. What is the reconciliation loop?

It is a continuous process in which a controller compares actual state with desired state and takes action to reduce differences.

## Section 3: Workloads and Application Deployment

### 21. What is a Deployment?

A Deployment manages stateless application Pods and supports scaling, rolling updates, and rollbacks.

### 22. What is a ReplicaSet?

A ReplicaSet ensures that a configured number of matching Pods are running.

### 23. What is the difference between a Deployment and a StatefulSet?

Deployments are commonly used for interchangeable stateless replicas. StatefulSets provide stable identities and persistent storage associations for stateful workloads.

### 24. What is a DaemonSet?

A DaemonSet ensures that a Pod runs on each selected node, commonly for infrastructure agents and monitoring components.

### 25. What is a Job?

A Job manages Pods that perform tasks intended to complete successfully.

### 26. What is a CronJob?

A CronJob creates Jobs according to a configured schedule.

### 27. What is a ConfigMap?

A ConfigMap stores non-sensitive configuration that can be consumed by applications.

### 28. What is a Secret?

A Secret stores sensitive configuration data such as passwords, tokens, and certificates. Access must still be protected through appropriate security controls.

### 29. What is a readiness probe?

A readiness probe determines whether a container is ready to receive traffic.

### 30. What is a liveness probe?

A liveness probe determines whether a container should be restarted because it is no longer functioning correctly.

## Section 4: Networking

### 31. What is a Kubernetes Service?

A Service provides a stable network endpoint for accessing a group of Pods.

### 32. What is a ClusterIP Service?

A ClusterIP Service provides an internal cluster IP address for accessing application Pods.

### 33. What is an OpenShift Route?

A Route exposes a Service through an externally accessible hostname.

### 34. What is an Ingress Controller?

An Ingress Controller manages external HTTP and HTTPS access to applications based on configured routing rules.

### 35. What is the difference between a Route and a Service?

A Service provides stable access to Pods inside the cluster. A Route exposes a Service through an external hostname.

### 36. What is a Network Policy?

A Network Policy defines rules controlling which Pods can communicate with other Pods or network destinations, subject to the cluster network implementation.

### 37. What is TLS termination?

TLS termination is the point where encrypted HTTPS traffic is decrypted for further processing.

### 38. What is DNS in Kubernetes?

Cluster DNS provides name resolution for Services and other configured cluster resources.

### 39. What is the purpose of an endpoint?

Endpoints represent the network addresses associated with a Service's selected backends. EndpointSlices provide the scalable modern API representation.

### 40. How would you troubleshoot an application that is running but unreachable?

Check the Pod, Service selectors, endpoints, Network Policies, Route or Ingress configuration, DNS, TLS, and ingress infrastructure.

## Section 5: Storage

### 41. What is a PersistentVolume?

A PersistentVolume represents storage available for use by workloads.

### 42. What is a PersistentVolumeClaim?

A PersistentVolumeClaim is a request for storage with specified capacity and access requirements.

### 43. What is a StorageClass?

A StorageClass describes how storage is dynamically provisioned.

### 44. What is dynamic provisioning?

Dynamic provisioning automatically creates storage volumes when a matching PVC is submitted.

### 45. What is the difference between ephemeral and persistent storage?

Ephemeral storage is tied to a temporary workload lifecycle. Persistent storage is designed to retain data independently of individual container or Pod replacement.

### 46. What does ReadWriteOnce mean?

It means a volume can be mounted read-write by a single node at a time. Multiple Pods on that same node may be able to use it, depending on the volume implementation.

### 47. What does ReadWriteMany mean?

It means a volume can be mounted read-write by multiple nodes simultaneously, if supported by the storage driver.

### 48. What is a CSI driver?

A Container Storage Interface driver connects Kubernetes storage operations with an underlying storage system.

### 49. What is a VolumeSnapshot?

A VolumeSnapshot represents a point-in-time copy of a volume when supported by the storage system and CSI driver.

### 50. How would you troubleshoot a PVC stuck in Pending?

Inspect the PVC events, StorageClass, requested capacity, access modes, storage provisioner, and backend availability.

## Section 6: Security and RBAC

### 51. What is RBAC?

Role-Based Access Control manages permissions by assigning roles to users, groups, or service accounts.

### 52. What is a Role?

A Role defines permissions within a specific namespace.

### 53. What is a ClusterRole?

A ClusterRole defines permissions that can apply across the cluster or be bound within a namespace.

### 54. What is a RoleBinding?

A RoleBinding grants the permissions of a Role or ClusterRole to subjects within a namespace.

### 55. What is a ClusterRoleBinding?

A ClusterRoleBinding grants ClusterRole permissions at the cluster level.

### 56. What is a Security Context Constraint?

An SCC is an OpenShift security resource that controls security-related permissions for Pods, including privileged execution and access to certain host resources.

### 57. Why should containers avoid running as root?

Running as a non-root user reduces the impact of container compromise and limits unnecessary privileges.

### 58. What is a service account?

A service account provides an identity for workloads and automated processes that interact with the Kubernetes API.

### 59. How can you check whether a user has permission to perform an operation?

Use `oc auth can-i` to evaluate the requested permission in the relevant context.

### 60. What is the principle of least privilege?

It means granting users and workloads only the permissions they need to perform their responsibilities.

## Section 7: Administration and Operations

### 61. How do you list all Pods in a cluster?

Use:

```bash
oc get pods -A
```

### 62. How do you inspect a Pod?

Use:

```bash
oc describe pod <pod-name>
```

### 63. How do you retrieve application logs?

Use:

```bash
oc logs <pod-name>
```

### 64. How do you view logs from a previous container instance?

Use:

```bash
oc logs <pod-name> --previous
```

This is useful when a container has restarted.

### 65. What does `oc get events` show?

It displays recorded cluster events that can help explain scheduling, image, storage, and application problems.

### 66. What does cordoning a node do?

Cordoning marks a node as unschedulable for new Pods while existing Pods generally continue running.

### 67. What does draining a node do?

Draining evicts eligible workloads from a node so it can undergo maintenance.

### 68. What is a ResourceQuota?

A ResourceQuota limits aggregate resource consumption within a namespace.

### 69. What is a LimitRange?

A LimitRange defines constraints and defaults for individual resources within a namespace.

### 70. What is a PodDisruptionBudget?

A PodDisruptionBudget limits the number of simultaneous voluntary disruptions permitted for selected application Pods.

## Section 8: Operators and Lifecycle Management

### 71. What is an Operator?

An Operator is a Kubernetes controller that automates the management of an application or platform component using application-specific operational knowledge.

### 72. What is a CRD?

A Custom Resource Definition extends the Kubernetes API with a new resource type.

### 73. What is a Custom Resource?

A Custom Resource is an instance of a resource type defined by a CRD.

### 74. What is Operator Lifecycle Manager?

OLM manages the installation and lifecycle of Operators in supported OpenShift environments.

### 75. What is OperatorHub?

OperatorHub is an interface for discovering and installing available Operators.

### 76. What is a Subscription?

A Subscription describes an Operator installation and update relationship with an Operator catalog.

### 77. What is an InstallPlan?

An InstallPlan describes the resources and actions required for an Operator installation or update.

### 78. What is a ClusterServiceVersion?

A ClusterServiceVersion represents an installed Operator version and its associated metadata and requirements in OLM-based environments.

### 79. How do you check Cluster Operator health?

Use:

```bash
oc get clusteroperators
```

### 80. What should you check before upgrading OpenShift?

Review cluster health, supported upgrade paths, release notes, compatibility requirements, storage and application dependencies, backups, maintenance planning, and recovery procedures.

## Section 9: Automation and GitOps

### 81. What is CI/CD?

CI/CD is a collection of practices and automation that build, test, integrate, and deliver software reliably.

### 82. What is GitOps?

GitOps uses Git repositories as the source of truth for declarative infrastructure and application configuration.

### 83. What is Argo CD?

Argo CD is a GitOps continuous delivery tool that synchronizes Kubernetes resources with the desired state stored in Git.

### 84. What is the difference between CI and CD?

Continuous Integration focuses on integrating and validating code changes. Continuous Delivery or Deployment focuses on making validated software available for release or automatically deploying it.

### 85. What is Helm?

Helm is a package manager for Kubernetes that uses charts to define reusable application resources.

### 86. What is a Helm chart?

A Helm chart is a package containing templates, metadata, and configuration values for deploying an application.

### 87. What is Tekton?

Tekton is a Kubernetes-native framework for defining and executing CI/CD pipelines.

### 88. What is Ansible?

Ansible is an automation platform used to configure systems, orchestrate operations, and automate infrastructure tasks.

### 89. What is Infrastructure as Code?

Infrastructure as Code defines infrastructure through machine-readable configuration instead of relying exclusively on manual provisioning.

### 90. Why is Git important in DevOps?

Git provides version history, collaboration, review, traceability, and a reliable foundation for automated delivery workflows.

## Section 10: Monitoring and Troubleshooting

### 91. What is Prometheus?

Prometheus is a monitoring and time-series database system commonly used to collect and query metrics.

### 92. What is Grafana?

Grafana is a visualization platform used to create dashboards from metrics and other data sources.

### 93. What is Alertmanager?

Alertmanager handles alert grouping, routing, deduplication, and notification management for Prometheus alerts.

### 94. What is observability?

Observability is the ability to understand the internal state of a system using information such as metrics, logs, and traces.

### 95. What does CrashLoopBackOff mean?

It indicates that a container repeatedly fails to start or exits, and Kubernetes is applying a backoff delay before another restart attempt.

### 96. What does ImagePullBackOff mean?

It means Kubernetes cannot retrieve a required container image and is retrying with increasing delays.

### 97. What does Pending mean for a Pod?

It means the Pod has not yet reached the running state. It may be waiting for scheduling, storage provisioning, or another prerequisite.

### 98. What does OOMKilled mean?

It means a container was terminated because it exceeded the memory available to it or was otherwise killed by the operating system's out-of-memory mechanism.

### 99. How would you investigate a degraded Cluster Operator?

Inspect its status and conditions, describe the resource, review relevant events and logs, identify dependent resources, and follow the supported remediation procedure.

### 100. What is the most important skill for an OpenShift administrator?

The ability to understand the platform's architecture and systematically investigate failures. Knowing commands is useful, but understanding why a failure occurs is what makes an effective administrator.

---

# Recommended Learning Strategy

A 100-day learning programme should produce practical skills, not just completed reading assignments.

Use the following learning cycle throughout the programme.

## 1. Learn the Concept

Understand the purpose of each Kubernetes or OpenShift resource.

Ask yourself:

- What problem does this component solve?
- Why does OpenShift need it?
- Which components does it communicate with?
- What happens when it fails?

## 2. Implement It

Create a practical example in your lab.

Avoid relying exclusively on the Web Console. Use both YAML manifests and the `oc` CLI to understand the underlying Kubernetes resources.

## 3. Break It Intentionally

Create controlled failures in a non-production environment.

Examples:

- Deploy an image that does not exist.
- Configure an incorrect Service selector.
- Introduce an invalid application configuration.
- Exceed a memory limit.
- Apply a restrictive Network Policy.
- Create a PVC with an unsupported storage requirement.

## 4. Troubleshoot the Failure

Follow a consistent investigation process:

1. Identify the affected resource.
2. Inspect its current status.
3. Read events and logs.
4. Check dependencies.
5. Compare actual and desired state.
6. Identify the root cause.
7. Apply a controlled fix.
8. Verify recovery.

## 5. Document What You Learn

For every practical exercise, maintain:

- Architecture diagrams.
- YAML manifests.
- CLI commands.
- Configuration files.
- Troubleshooting notes.
- Root-cause explanations.
- Lessons learned.

A GitHub repository is an excellent place to maintain this knowledge.

Suggested repository structure:

```text
100-days-of-openshift/
├── README.md
├── day-001/
│   └── README.md
├── day-002/
│   └── README.md
├── ...
├── day-100/
│   └── README.md
├── projects/
│   ├── 01-microservices/
│   ├── 02-cicd-pipeline/
│   ├── 03-gitops-argocd/
│   ├── 04-rbac-security/
│   ├── 05-persistent-storage/
│   ├── 06-monitoring/
│   ├── 07-network-security/
│   ├── 08-ansible-automation/
│   ├── 09-disconnected-openshift/
│   └── 10-incident-response/
├── manifests/
├── scripts/
├── diagrams/
└── troubleshooting/
```

---

# Final Assessment

After completing the programme, evaluate your knowledge through practical demonstrations rather than relying only on theoretical questions.

You should be able to demonstrate the following:

- [ ] Explain OpenShift architecture and the responsibilities of its core components.
- [ ] Deploy and manage application workloads.
- [ ] Configure Services, Routes, and Network Policies.
- [ ] Manage persistent storage and stateful applications.
- [ ] Configure RBAC, service accounts, and workload security.
- [ ] Understand Operators and cluster lifecycle operations.
- [ ] Perform basic cluster administration and maintenance.
- [ ] Troubleshoot failed Pods and degraded platform components.
- [ ] Build CI/CD pipelines for OpenShift applications.
- [ ] Implement GitOps using Argo CD.
- [ ] Automate administrative tasks with Ansible.
- [ ] Monitor applications using Prometheus and Grafana.
- [ ] Explain backup, recovery, and disaster recovery concepts.
- [ ] Design a secure and maintainable enterprise application platform.

## Final Thoughts

OpenShift expertise is not built by memorizing hundreds of commands. It develops through understanding architecture, experimenting with resources, investigating failures, and learning how platform components interact.

A strong OpenShift engineer understands both sides of the platform:

- **The application side:** Deployments, Pods, Services, Routes, storage, configuration, and application availability.
- **The infrastructure side:** Nodes, control plane components, Operators, networking, security, monitoring, upgrades, and automation.

The most valuable skill is the ability to connect these two perspectives.

When an application fails, do not stop at restarting its Pod. Investigate the complete path: application configuration, container image, scheduling, storage, networking, security, and platform health.

That is how you move from simply using OpenShift to understanding and operating it.

**Learn every day. Build something practical. Break it safely. Troubleshoot it systematically. Document what you discover.**

**100 Days. 10 Projects. 100 Questions. One practical journey toward becoming an OpenShift Engineer.**

---

## Further Reading and Official Documentation

- [Red Hat OpenShift Container Platform Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [OpenShift CLI Documentation](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html)
- [OpenShift GitOps Documentation](https://docs.openshift.com/container-platform/latest/cicd/gitops/understanding-openshift-gitops.html)
- [OpenShift Pipelines Documentation](https://docs.openshift.com/pipelines/latest/about/understanding-openshift-pipelines.html)
- [Red Hat Developer](https://developers.redhat.com/)
- [OpenShift Interactive Learning Portal](https://learn.openshift.com/)

**Version note:** OpenShift features, supported APIs, Operator installation procedures, and networking behavior can differ between releases. Always use the documentation matching the version of your cluster.
