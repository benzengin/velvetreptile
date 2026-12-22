---
title: "Kubernetes Cluster Setup on AWS EC2 Using kubeadm"
description: "Build a Kubernetes cluster on AWS EC2 with Ubuntu, containerd, kubeadm, kubelet, kubectl, Flannel CNI, and Bash automation. A practical step-by-step guide."
date: 2026-12-22 08:00:00 +0100
categories: [Kubernetes, AWS, DevOps]
tags: [kubernetes, aws, ec2, kubeadm, containerd, ubuntu, flannel, linux, bash-scripting, devops]
---

# Kubernetes Cluster Setup on AWS EC2 Using kubeadm

## Table of Contents

- [1. Introduction to the Project](#1-introduction-to-the-project)
  - [1.1 Project Objectives](#11-project-objectives)
  - [1.2 Understanding the Cluster Architecture](#12-understanding-the-cluster-architecture)
  - [1.3 Understanding the Kubernetes Components](#13-understanding-the-kubernetes-components)
- [2. Preparing the AWS Infrastructure](#2-preparing-the-aws-infrastructure)
  - [2.1 Designing the EC2 Environment](#21-designing-the-ec2-environment)
  - [2.2 Configuring AWS Security Groups](#22-configuring-aws-security-groups)
  - [2.3 Connecting to the EC2 Instances](#23-connecting-to-the-ec2-instances)
- [3. Preparing Ubuntu for Kubernetes](#3-preparing-ubuntu-for-kubernetes)
  - [3.1 Updating the Operating System](#31-updating-the-operating-system)
  - [3.2 Configuring Kernel Modules and Network Parameters](#32-configuring-kernel-modules-and-network-parameters)
  - [3.3 Disabling Swap and Validating the Environment](#33-disabling-swap-and-validating-the-environment)
- [4. Installing and Configuring containerd](#4-installing-and-configuring-containerd)
  - [4.1 Understanding the Container Runtime](#41-understanding-the-container-runtime)
  - [4.2 Installing containerd](#42-installing-containerd)
  - [4.3 Configuring containerd for Kubernetes](#43-configuring-containerd-for-kubernetes)
- [5. Installing Kubernetes Components](#5-installing-kubernetes-components)
  - [5.1 Understanding kubeadm, kubelet, and kubectl](#51-understanding-kubeadm-kubelet-and-kubectl)
  - [5.2 Configuring the Kubernetes Package Repository](#52-configuring-the-kubernetes-package-repository)
  - [5.3 Installing and Validating Kubernetes Packages](#53-installing-and-validating-kubernetes-packages)
- [6. Initializing the Control Plane](#6-initializing-the-control-plane)
  - [6.1 Understanding kubeadm init](#61-understanding-kubeadm-init)
  - [6.2 Initializing the Kubernetes Cluster](#62-initializing-the-kubernetes-cluster)
  - [6.3 Configuring kubectl Access](#63-configuring-kubectl-access)
- [7. Configuring the Cluster Network with Flannel](#7-configuring-the-cluster-network-with-flannel)
  - [7.1 Understanding Kubernetes Pod Networking](#71-understanding-kubernetes-pod-networking)
  - [7.2 Installing Flannel CNI](#72-installing-flannel-cni)
  - [7.3 Validating Pod Networking](#73-validating-pod-networking)
- [8. Joining Worker Nodes](#8-joining-worker-nodes)
  - [8.1 Understanding the kubeadm Join Process](#81-understanding-the-kubeadm-join-process)
  - [8.2 Joining the Worker Nodes](#82-joining-the-worker-nodes)
  - [8.3 Validating Cluster Membership](#83-validating-cluster-membership)
- [9. Automating the Installation with Bash](#9-automating-the-installation-with-bash)
  - [9.1 Designing an Automation Strategy](#91-designing-an-automation-strategy)
  - [9.2 Automating Node Preparation](#92-automating-node-preparation)
  - [9.3 Automating Kubernetes Installation](#93-automating-kubernetes-installation)
- [10. Testing and Validating the Cluster](#10-testing-and-validating-the-cluster)
  - [10.1 Deploying a Test Application](#101-deploying-a-test-application)
  - [10.2 Testing Pod Communication](#102-testing-pod-communication)
  - [10.3 Testing Scheduling and Workload Recovery](#103-testing-scheduling-and-workload-recovery)
- [11. Troubleshooting Common Problems](#11-troubleshooting-common-problems)
  - [11.1 Diagnosing Node and Control-Plane Problems](#111-diagnosing-node-and-control-plane-problems)
  - [11.2 Troubleshooting Networking and CNI](#112-troubleshooting-networking-and-cni)
  - [11.3 Investigating Container and Workload Failures](#113-investigating-container-and-workload-failures)
- [12. Security, Operations, and Cluster Maintenance](#12-security-operations-and-cluster-maintenance)
  - [12.1 Applying Basic Security Practices](#121-applying-basic-security-practices)
  - [12.2 Understanding Cluster Upgrades](#122-understanding-cluster-upgrades)
  - [12.3 Monitoring and Backup Considerations](#123-monitoring-and-backup-considerations)
- [13. Extending the Project](#13-extending-the-project)
  - [13.1 Introducing Infrastructure as Code](#131-introducing-infrastructure-as-code)
  - [13.2 Integrating CI/CD and GitOps](#132-integrating-cicd-and-gitops)
  - [13.3 Evolving Toward Production Architecture](#133-evolving-toward-production-architecture)
- [14. Final Thoughts](#14-final-thoughts)
- [15. Further Reading](#15-further-reading)

---

## 1. Introduction to the Project

Building a Kubernetes cluster from scratch is one of the most effective ways to understand how Kubernetes works beneath the abstraction of managed platforms.

Services such as Amazon EKS simplify cluster provisioning and management. However, they also hide several important implementation details.

By installing Kubernetes directly on Amazon EC2 instances with `kubeadm`, we gain practical experience with the control plane, worker nodes, container runtime, networking, and cluster bootstrap process.

This project demonstrates how to build a small but functional Kubernetes environment using Ubuntu Linux and AWS infrastructure.

### 1.1 Project Objectives

The objective is to create a Kubernetes cluster consisting of three EC2 instances:

- One control-plane node responsible for cluster management.
- Two worker nodes responsible for running application workloads.
- Ubuntu Linux as the operating system.
- containerd as the container runtime.
- kubeadm for cluster initialization and node registration.
- kubelet for managing Pods on each node.
- kubectl for interacting with the cluster.
- Flannel as the Container Network Interface (CNI) plugin.
- Bash scripts to automate repetitive installation and configuration tasks.

The project provides practical experience in several areas:

- Understanding Kubernetes architecture and component responsibilities.
- Working with AWS EC2 networking and security groups.
- Preparing Linux systems for Kubernetes.
- Installing and configuring a container runtime.
- Bootstrapping a Kubernetes control plane.
- Connecting worker nodes to an existing cluster.
- Configuring Pod networking.
- Automating infrastructure preparation with Bash.
- Diagnosing common installation and runtime problems.

The result is a working Kubernetes environment that can be used for further experiments with Deployments, Services, storage, monitoring, and CI/CD.

### 1.2 Understanding the Cluster Architecture

Before installing anything, it is important to understand how the infrastructure will be organized.

The cluster contains three independent EC2 instances connected through an AWS Virtual Private Cloud (VPC).

Each instance has its own operating system, private IP address, container runtime, and Kubernetes node components.

The control-plane node manages the cluster, while the worker nodes execute application workloads.

```text
                    AWS CLOUD
                        |
                        v
                 Virtual Private Cloud
                        |
             -----------------------
             |          |          |
             v          v          v
        Control      Worker 1    Worker 2
         Plane
             |          |          |
          Ubuntu     Ubuntu     Ubuntu
             |          |          |
          containerd containerd containerd
             |          |          |
           kubelet    kubelet    kubelet
             |          |          |
             +----------+----------+
                        |
                  Kubernetes
                     Cluster
                        |
                   Flannel CNI
                        |
                  Pod Networking
```

The communication between nodes should use private IP addresses.

This avoids unnecessary exposure of Kubernetes control-plane traffic to the public internet and keeps internal cluster communication within the VPC.

A practical learning environment could use the following configuration:

| Component | Control Plane | Worker Nodes |
|---|---:|---:|
| Number of instances | 1 | 2 |
| Operating system | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS |
| Example instance type | t3.medium | t3.medium |
| CPU | 2 vCPUs | 2 vCPUs |
| Memory | 4 GiB | 4 GiB |
| Container runtime | containerd | containerd |
| Kubernetes components | kubeadm, kubelet, kubectl | kubeadm, kubelet, kubectl |

These are example lab specifications, not universal production sizing recommendations. Actual resource requirements depend on the workloads and Kubernetes version.

### 1.3 Understanding the Kubernetes Components

A Kubernetes cluster is composed of several components that work together to maintain the desired state of the environment.

Understanding their responsibilities makes troubleshooting much easier.

**Control-plane components:**

- **kube-apiserver:** Exposes the Kubernetes API and acts as the central communication interface.
- **etcd:** Stores the cluster's configuration and state.
- **kube-scheduler:** Assigns newly created Pods to suitable worker nodes.
- **kube-controller-manager:** Runs controllers that continuously reconcile actual state with desired state.

**Node components:**

- **kubelet:** Communicates with the API server and ensures that assigned Pods are running.
- **containerd:** Provides the container runtime functionality.
- **kube-proxy:** Implements Service networking rules, depending on the cluster configuration.
- **CNI plugin:** Provides networking connectivity for Pods.

The components do not operate independently. They communicate to maintain the cluster's desired state.

For example, when a Deployment requests three replicas, Kubernetes controllers ensure that the required Pods are created. The scheduler selects suitable nodes, and kubelets instruct their container runtimes to start the containers.

### Example: Understanding Component Responsibilities

Imagine deploying an application with three replicas.

1. You submit a Deployment manifest using `kubectl`.
2. The API server validates and stores the requested configuration.
3. The Deployment controller creates a ReplicaSet.
4. The ReplicaSet controller creates the required Pods.
5. The scheduler assigns Pods to worker nodes.
6. Each worker's kubelet requests the container runtime to start the containers.
7. The CNI plugin provides Pod networking.
8. Kubernetes continuously monitors the workload and reconciles its state.

Useful commands:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
kubectl get componentstatuses
```

Note: `kubectl get componentstatuses` is deprecated and does not provide a reliable health assessment for modern clusters. Prefer inspecting Nodes, system Pods, events, and component-specific health endpoints.

---

## 2. Preparing the AWS Infrastructure

Kubernetes requires reliable communication between all cluster nodes.

Before installing Kubernetes, we must create an AWS environment that allows the control plane and workers to communicate securely.

The infrastructure layer includes EC2 instances, VPC networking, subnet configuration, security groups, and SSH access.

### 2.1 Designing the EC2 Environment

Amazon EC2 provides virtual machines that can be used as Kubernetes nodes.

For this project, create three Ubuntu instances in the same VPC and preferably the same Availability Zone to simplify the initial networking setup.

Each instance should have:

- A unique hostname.
- A private IP address.
- Sufficient CPU and memory.
- A suitable EBS root volume.
- SSH access for administration.
- Network connectivity to the other Kubernetes nodes.

Example node inventory:

| Hostname | Role | Example private IP |
|---|---|---|
| k8s-master | Control Plane | 10.0.1.10 |
| k8s-worker-01 | Worker | 10.0.1.11 |
| k8s-worker-02 | Worker | 10.0.1.12 |

The IP addresses are examples. Use the actual private addresses assigned to your EC2 instances.

For a real environment, reserve or otherwise reliably manage the private addresses so that node communication remains predictable.

### Example: Creating the EC2 Instances

1. Open the AWS Management Console.
2. Navigate to EC2.
3. Select Launch Instance.
4. Choose an Ubuntu Server LTS AMI.
5. Select an instance type with sufficient CPU and memory.
6. Configure the VPC and subnet.
7. Assign a security group.
8. Configure an SSH key pair.
9. Configure an appropriate EBS volume.
10. Launch the instance.

Repeat the process for both worker nodes.

After launching the instances, record their private IP addresses.

Connect to each instance and configure a meaningful hostname:

```bash
sudo hostnamectl set-hostname k8s-master
```

On the worker nodes:

```bash
sudo hostnamectl set-hostname k8s-worker-01
```

```bash
sudo hostnamectl set-hostname k8s-worker-02
```

**Why does this matter?**

Kubernetes identifies nodes through their registered node names. Consistent hostnames make cluster administration and troubleshooting easier.

### 2.2 Configuring AWS Security Groups

Security groups act as virtual firewalls for EC2 instances.

A Kubernetes cluster requires several communication paths between the control plane, worker nodes, and administrators.

The most important rule is to allow only the traffic required by the cluster.

Example security-group requirements:

| Port | Protocol | Purpose | Recommended source |
|---|---|---|---|
| 22 | TCP | SSH administration | Trusted administrator IP |
| 6443 | TCP | Kubernetes API server | Worker-node security group and trusted administrators |
| 2379-2380 | TCP | etcd communication | Control-plane nodes only |
| 10250 | TCP | Kubelet API | Control plane and authorized node operations |
| 10257 | TCP | Controller manager | Local control-plane access |
| 10259 | TCP | Scheduler | Local control-plane access |
| 8472 | UDP | Flannel VXLAN backend | Cluster nodes only |
| 30000-32767 | TCP/UDP | NodePort Services, if used | Required client networks only |

Some control-plane component ports are intended for local access rather than broad network exposure. Do not expose them publicly.

Flannel's default VXLAN backend uses UDP port 8472 for node-to-node overlay traffic.

The actual requirements depend on the CNI backend and cluster configuration.

### Example: Configuring a Kubernetes Security Group

1. Open EC2 Security Groups.
2. Create a dedicated security group for the Kubernetes nodes.
3. Add SSH access restricted to your trusted administrator IP.
4. Allow TCP 6443 from the worker-node security group.
5. Allow TCP 10250 from the control-plane security group.
6. Allow UDP 8472 between cluster nodes.
7. Restrict etcd and control-plane internal ports appropriately.
8. Avoid exposing Kubernetes administrative ports to `0.0.0.0/0`.

Where possible, use security-group references instead of maintaining individual IP-based rules.

For a learning environment, one shared node security group can simplify the configuration, but production environments should use more carefully separated administrative and node-to-node access policies.

### 2.3 Connecting to the EC2 Instances

SSH provides administrative access to the Ubuntu instances.

The private key must be protected and should never be committed to a Git repository.

Set appropriate permissions:

```bash
chmod 400 kubernetes-key.pem
```

Connect to the control-plane instance:

```bash
ssh -i kubernetes-key.pem ubuntu@<CONTROL_PLANE_PUBLIC_IP>
```

For the worker nodes:

```bash
ssh -i kubernetes-key.pem ubuntu@<WORKER_01_PUBLIC_IP>
```

```bash
ssh -i kubernetes-key.pem ubuntu@<WORKER_02_PUBLIC_IP>
```

For internal communication, use the private IP addresses rather than public addresses.

### Example: Verifying Internal Connectivity

From the control-plane node:

```bash
ping -c 4 10.0.1.11
ping -c 4 10.0.1.12
```

Test whether the Kubernetes API port is reachable after the control plane has been initialized:

```bash
nc -zv 10.0.1.10 6443
```

Before initialization, this port will not necessarily be listening.

**Workflow:**

1. Connect to each EC2 instance.
2. Verify its hostname.
3. Record its private IP address.
4. Verify connectivity between nodes.
5. Confirm that security-group rules allow the required traffic.
6. Check that the instances can reach required package repositories and container registries.

---

## 3. Preparing Ubuntu for Kubernetes

Kubernetes requires specific Linux kernel and system configurations.

The operating system must support container networking, traffic forwarding, and the resource-management behaviour expected by Kubernetes.

Preparing every node consistently reduces installation problems later.

### 3.1 Updating the Operating System

Start by updating the package index and installing available system updates.

Execute the following commands on all three nodes:

```bash
sudo apt update
sudo apt upgrade -y
```

Install basic administration tools:

```bash
sudo apt install -y \
  curl \
  wget \
  ca-certificates \
  gnupg \
  apt-transport-https \
  vim \
  net-tools \
  iproute2 \
  jq
```

These packages provide utilities for downloading files, managing repositories, inspecting network interfaces, and working with JSON output.

Check the Ubuntu version:

```bash
lsb_release -a
```

Check the kernel:

```bash
uname -r
```

### Example: Standardizing All Nodes

Create a simple checklist:

1. Connect to the control-plane node.
2. Update the package index.
3. Install required utilities.
4. Confirm the Ubuntu version.
5. Repeat the same steps on both workers.
6. Compare the operating-system versions.

Consistent operating-system versions make it easier to reproduce installation steps and troubleshoot differences.

### 3.2 Configuring Kernel Modules and Network Parameters

Kubernetes networking depends on Linux kernel functionality.

The `overlay` module supports overlay filesystems commonly used by container runtimes.

The `br_netfilter` module allows bridged network traffic to be processed by relevant netfilter rules. This is important for configurations using bridge-based CNI networking and iptables-based packet filtering.

Load the modules:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Make the configuration persistent:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

Configure the required network parameters:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify the settings:

```bash
lsmod | grep -E 'overlay|br_netfilter'
```

```bash
sysctl net.ipv4.ip_forward
```

```bash
sysctl net.bridge.bridge-nf-call-iptables
```

### Example: Validating Network Forwarding

1. Load the required kernel modules.
2. Configure persistent module loading.
3. Enable IP forwarding.
4. Apply the sysctl configuration.
5. Verify the values.
6. Repeat on every cluster node.

Without IP forwarding, traffic may not move correctly between network interfaces.

This can result in Pods being unable to communicate with other Pods or external destinations.

The precise kernel requirements depend on the networking plugin and packet-processing mode.

### 3.3 Disabling Swap and Validating the Environment

Kubernetes kubelet requires swap to be disabled by default unless the cluster has been deliberately configured to use supported swap behaviour.

For a conventional kubeadm installation, disable swap:

```bash
sudo swapoff -a
```

To make the change persistent, inspect `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Comment out the swap entry, if present.

Verify:

```bash
free -h
```

The swap line should no longer appear as an active swap device.

Check the system's hostname and IP configuration:

```bash
hostnamectl
ip addr
ip route
```

### Example: Preparing a Node for Kubernetes

Run the following checks on every instance:

```bash
hostnamectl
free -h
lsmod | grep overlay
lsmod | grep br_netfilter
sysctl net.ipv4.ip_forward
```

Confirm that:

- Hostnames are unique.
- The system has sufficient memory.
- Swap is disabled for this installation.
- Required modules are loaded.
- IP forwarding is enabled.
- Nodes can communicate over the private network.

A consistent preparation process prevents many common kubeadm preflight errors.

---

## 4. Installing and Configuring containerd

Kubernetes needs a container runtime to execute containers.

Although Docker is commonly used during development, Kubernetes does not directly use the Docker Engine as its runtime through the old dockershim integration.

containerd is a widely used runtime that implements the Container Runtime Interface (CRI).

### 4.1 Understanding the Container Runtime

The container runtime is responsible for managing container execution.

Its responsibilities include:

- Pulling container images.
- Creating container instances.
- Starting and stopping containers.
- Managing container processes.
- Working with container storage.
- Exposing runtime operations through the CRI interface.

The kubelet communicates with the container runtime through CRI.

This separation allows Kubernetes to work with different compatible container runtimes.

In this project, containerd provides the runtime functionality on every node.

### 4.2 Installing containerd

On Ubuntu, containerd can be installed from the distribution's package repositories.

Update the package index:

```bash
sudo apt update
```

Install containerd:

```bash
sudo apt install -y containerd
```

Check the installed version:

```bash
containerd --version
```

Enable and start the service:

```bash
sudo systemctl enable --now containerd
```

Verify its status:

```bash
sudo systemctl status containerd
```

Repeat these steps on all three nodes.

For a more controlled environment, pin and validate the containerd package version across all nodes.

### Example: Validating the Runtime

1. Install containerd on the control-plane node.
2. Enable the service.
3. Confirm that the service is active.
4. Repeat on both workers.
5. Compare the installed versions.

Useful commands:

```bash
systemctl is-active containerd
systemctl is-enabled containerd
containerd --version
```

The runtime must be operational before kubeadm can successfully initialize the cluster.

### 4.3 Configuring containerd for Kubernetes

containerd needs a configuration that is compatible with kubelet and Kubernetes.

Generate the default configuration:

```bash
sudo mkdir -p /etc/containerd

sudo containerd config default | \
  sudo tee /etc/containerd/config.toml
```

Open the configuration:

```bash
sudo nano /etc/containerd/config.toml
```

Find the `SystemdCgroup` setting under the CRI runtime configuration for `runc`.

Set it to:

```toml
SystemdCgroup = true
```

The exact configuration path depends on the containerd version and generated configuration structure.

The important requirement is that containerd and kubelet use compatible cgroup drivers.

On modern systemd-based Ubuntu systems, using the systemd cgroup driver is generally the appropriate choice.

Restart containerd:

```bash
sudo systemctl restart containerd
```

Verify the service:

```bash
sudo systemctl status containerd
```

### Example: Checking the containerd Configuration

1. Generate the default configuration.
2. Locate the CRI runtime configuration.
3. Set `SystemdCgroup = true`.
4. Save the file.
5. Restart containerd.
6. Check the service status.
7. Repeat on all nodes.

Inspect the CRI plugin:

```bash
sudo crictl info
```

If `crictl` is not installed, install the compatible `cri-tools` package or use the CRI tooling recommended for your Kubernetes version.

The runtime socket commonly used by containerd is:

```text
/run/containerd/containerd.sock
```

This socket will be used by kubelet and kubeadm to communicate with containerd.

---

## 5. Installing Kubernetes Components

With the operating system and container runtime prepared, the next step is installing the Kubernetes components.

The project uses three essential command-line and node-management tools: kubeadm, kubelet, and kubectl.

They have different responsibilities and should not be confused.

### 5.1 Understanding kubeadm, kubelet, and kubectl

**kubeadm**

kubeadm is a cluster bootstrap and lifecycle management tool.

It helps administrators:

- Initialize the control plane.
- Generate certificates.
- Configure essential Kubernetes components.
- Generate worker join instructions.
- Join additional nodes.
- Perform supported upgrade operations.

**kubelet**

kubelet is the node agent.

It runs on every Kubernetes node and ensures that the Pods assigned to that node are running as expected.

**kubectl**

kubectl is the administrative command-line interface.

It allows engineers to communicate with the Kubernetes API server and manage cluster resources.

A useful way to remember the differences:

| Tool | Responsibility |
|---|---|
| kubeadm | Builds and manages cluster bootstrap operations. |
| kubelet | Manages Pods on individual nodes. |
| kubectl | Allows administrators to interact with the cluster. |

### Example: Understanding Their Interaction

Imagine a new worker node joining the cluster.

1. The administrator executes `kubeadm join`.
2. kubeadm performs the joining and registration process.
3. The worker's kubelet communicates with the control plane.
4. The API server registers the worker as a Kubernetes Node.
5. The scheduler can now assign suitable workloads to that node.
6. kubelet ensures the assigned Pods are running.

This illustrates how the three tools contribute to different parts of the cluster lifecycle.

### 5.2 Configuring the Kubernetes Package Repository

Kubernetes packages are distributed through the official `pkgs.k8s.io` repositories.

It is important to select a Kubernetes minor version and install compatible versions of kubeadm, kubelet, and kubectl.

The example below uses Kubernetes v1.38 as a version-selection example. Check the currently supported release and select the minor version appropriate for your environment before executing the commands.

Execute the following on every node:

```bash
sudo apt update

sudo apt install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gpg
```

Create the repository keyring directory:

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
```

Download the signing key:

```bash
curl -fsSL \
  https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key | \
  sudo gpg --dearmor \
  -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Add the repository:

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.38/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Update the package index:

```bash
sudo apt update
```

For another minor version, replace `v1.38` consistently in the repository configuration.

### Example: Selecting a Kubernetes Version

1. Check the Kubernetes release documentation.
2. Select a supported minor version.
3. Configure the matching package repository.
4. Update the package index.
5. Confirm that the repository is accessible.
6. Use the same minor version across all nodes.

Version consistency is particularly important during initial cluster installation.

### 5.3 Installing and Validating Kubernetes Packages

Install the Kubernetes packages:

```bash
sudo apt install -y \
  kubelet \
  kubeadm \
  kubectl
```

Prevent automatic package upgrades from unexpectedly changing the cluster version:

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

Enable kubelet:

```bash
sudo systemctl enable --now kubelet
```

Check the installed versions:

```bash
kubeadm version
kubelet --version
kubectl version --client
```

The kubelet service may repeatedly restart or report configuration-related errors before kubeadm initializes the node. This is expected during parts of the bootstrap process.

### Example: Validating Kubernetes Installation

Run the following commands on every node:

```bash
kubeadm version
kubelet --version
kubectl version --client
```

Confirm that the Kubernetes packages are installed and that their versions are compatible.

The control-plane version and kubelet versions must follow Kubernetes version-skew policies.

Do not assume that installing the newest available version of each package independently will produce a valid cluster.

---

## 6. Initializing the Control Plane

The control-plane node is the management foundation of the Kubernetes cluster.

It hosts the API server, scheduler, controller manager, and, in this single-control-plane design, the etcd database.

The cluster is initialized with kubeadm.

### 6.1 Understanding kubeadm init

The `kubeadm init` command bootstraps the control plane.

During initialization, kubeadm performs several operations:

- Validates the host configuration.
- Generates Kubernetes certificates.
- Creates the required static Pod manifests.
- Configures the API server.
- Configures the scheduler.
- Configures the controller manager.
- Initializes the local etcd instance.
- Creates essential cluster configuration.
- Generates instructions for connecting worker nodes.

The command also requires networking decisions.

Two important network ranges are:

**Pod CIDR:** The IP address range allocated to application Pods.

**Service CIDR:** The IP address range used for Kubernetes Services.

For this project, use:

```text
Pod CIDR:     10.244.0.0/16
Service CIDR: 10.96.0.0/12
```

The Pod CIDR must match the Flannel configuration.

Before selecting these ranges, check that they do not overlap with:

- The AWS VPC CIDR.
- Subnet ranges.
- Other connected networks.
- VPN address ranges.
- Other cluster networks.

### 6.2 Initializing the Kubernetes Cluster

Connect to the control-plane instance.

Identify its private IP address:

```bash
ip -4 addr
```

Initialize the cluster:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=<CONTROL_PLANE_PRIVATE_IP> \
  --pod-network-cidr=10.244.0.0/16
```

Replace the placeholder with the actual private IP address.

The command may take several minutes.

After successful initialization, kubeadm displays instructions for configuring kubectl and joining worker nodes.

Save the generated `kubeadm join` command securely.

It contains a bootstrap token and certificate hash that should not be published in a public repository.

### Example: Initializing the Control Plane

1. Connect to the control-plane node.
2. Verify its private IP address.
3. Confirm that containerd is running.
4. Confirm that the required Kubernetes packages are installed.
5. Verify that the Pod CIDR does not overlap with the VPC.
6. Execute `kubeadm init`.
7. Wait for the initialization process to complete.
8. Save the generated worker join command securely.

Inspect the control-plane containers:

```bash
sudo crictl ps
```

Inspect the Kubernetes system Pods after configuring kubectl:

```bash
kubectl get pods -n kube-system
```

At this point, the cluster control plane has been initialized, but the Pod networking plugin still needs to be installed.

### 6.3 Configuring kubectl Access

kubeadm creates an administrative kubeconfig file:

```text
/etc/kubernetes/admin.conf
```

This file contains credentials that allow an administrator to communicate with the Kubernetes API server.

For the current user, configure kubectl:

```bash
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf \
  $HOME/.kube/config

sudo chown $(id -u):$(id -g) \
  $HOME/.kube/config
```

Verify access:

```bash
kubectl get nodes
```

Initially, the control-plane node may show:

```text
NAME         STATUS     ROLES           AGE   VERSION
k8s-master   NotReady   control-plane   2m    v1.38.x
```

This is expected before installing a CNI plugin.

### Example: Verifying Control-Plane Access

1. Copy the admin kubeconfig.
2. Set the correct file ownership.
3. Execute `kubectl get nodes`.
4. Verify that the API server responds.
5. Inspect the system namespace.

```bash
kubectl cluster-info
kubectl get nodes
kubectl get pods -n kube-system
```

**Security consideration:** `admin.conf` grants powerful administrative access. Never copy it to worker nodes unnecessarily, commit it to GitHub, or distribute it as a general-purpose user credential.

---

## 7. Configuring the Cluster Network with Flannel

Kubernetes requires a Pod networking implementation.

The CNI plugin provides the network connectivity that allows Pods to communicate across different nodes.

This project uses Flannel.

### 7.1 Understanding Kubernetes Pod Networking

Kubernetes expects Pods to have their own network identities.

A Pod should be able to communicate with another Pod without requiring application-level port mappings between every workload.

The CNI plugin provides the necessary network configuration.

Flannel creates an overlay network that connects Pods across the cluster nodes.

In the default VXLAN configuration, traffic can be encapsulated and transported between the node network interfaces.

The general communication path looks like this:

```text
Pod A
  |
  v
Worker Node 1
  |
  v
Flannel VXLAN
  |
  v
Worker Node 2
  |
  v
Pod B
```

Flannel is responsible for Pod network connectivity. It does not replace the Kubernetes API server, scheduler, or container runtime.

### 7.2 Installing Flannel CNI

Flannel should be installed after the control plane has been initialized.

The selected Pod network CIDR must match the value supplied during `kubeadm init`.

For this project:

```text
10.244.0.0/16
```

Apply the Flannel manifest from an appropriate published release:

```bash
kubectl apply -f \
  https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

For reproducible environments, use a specific Flannel release rather than relying on `latest`.

Check the Flannel resources:

```bash
kubectl get pods -n kube-flannel
```

Depending on the manifest version, the namespace and resource names may vary slightly.

Inspect the DaemonSet:

```bash
kubectl get daemonsets -A
```

Flannel normally runs as a DaemonSet, meaning that an agent is scheduled on each eligible node.

### Example: Deploying Flannel

1. Verify that the control plane is initialized.
2. Confirm that the Pod CIDR is `10.244.0.0/16`.
3. Check that the CIDR does not overlap with the VPC.
4. Apply the Flannel release manifest.
5. Inspect the Flannel Pods.
6. Review events if any Flannel Pod fails.
7. Wait for the network components to become ready.

Useful commands:

```bash
kubectl get pods -A
kubectl get daemonsets -A
kubectl describe pods -n kube-flannel
```

Flannel uses UDP 8472 by default for its VXLAN backend. Ensure that the AWS security group allows this traffic between cluster nodes.

### 7.3 Validating Pod Networking

After Flannel is installed, Kubernetes should be able to configure Pod networking.

Check the Nodes:

```bash
kubectl get nodes -o wide
```

Expected result:

```text
NAME            STATUS   ROLES           INTERNAL-IP
k8s-master      Ready    control-plane   10.0.1.10
k8s-worker-01   Ready    <none>          10.0.1.11
k8s-worker-02   Ready    <none>          10.0.1.12
```

The worker nodes will appear after they have joined the cluster.

Inspect CoreDNS:

```bash
kubectl get pods -n kube-system
```

CoreDNS Pods should become ready after the network plugin is working.

### Example: Testing DNS and Pod Connectivity

Deploy a simple test Pod:

```bash
kubectl run network-test \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

Wait for the Pod:

```bash
kubectl wait \
  --for=condition=Ready \
  pod/network-test \
  --timeout=120s
```

Test DNS:

```bash
kubectl exec network-test -- \
  nslookup kubernetes.default
```

Test access to the Kubernetes Service:

```bash
kubectl exec network-test -- \
  wget -qO- --timeout=5 http://kubernetes.default.svc
```

A connection may return an HTTP response or an authentication-related response depending on the endpoint. The important part is that the Service can be resolved and reached.

For a complete network test, create a second Pod and verify communication between the two Pods.

---

## 8. Joining Worker Nodes

The control plane manages the cluster, but the worker nodes provide the capacity needed to execute application workloads.

The `kubeadm join` command connects a prepared machine to an existing Kubernetes cluster.

### 8.1 Understanding the kubeadm Join Process

When a worker node joins the cluster, it must authenticate with the control plane.

The join process uses:

- The API server endpoint.
- A bootstrap token.
- The cluster CA certificate hash.
- The worker's local kubelet configuration.
- A compatible container runtime.

The token allows the worker to authenticate during bootstrap.

The CA hash allows the joining node to verify the identity of the cluster it is joining.

This is an important security mechanism because a node should not blindly trust an arbitrary API server.

### 8.2 Joining the Worker Nodes

After successful control-plane initialization, kubeadm displays a command similar to:

```bash
sudo kubeadm join <CONTROL_PLANE_PRIVATE_IP>:6443 \
  --token <BOOTSTRAP_TOKEN> \
  --discovery-token-ca-cert-hash sha256:<CA_CERT_HASH>
```

Run the command on Worker 1.

Repeat the process on Worker 2.

Use the same valid join information unless the token expires or is rotated.

### Example: Joining Two Worker Nodes

**On Worker 1:**

1. Connect through SSH.
2. Verify that containerd is running.
3. Verify that kubelet and kubeadm are installed.
4. Confirm that the worker can reach the control-plane private IP.
5. Execute the `kubeadm join` command.
6. Wait for the operation to complete.

**On Worker 2:**

Repeat the same steps.

On the control-plane node, check registration:

```bash
kubectl get nodes
```

The output should eventually include all three nodes.

### 8.3 Validating Cluster Membership

Once the workers have joined, verify their status:

```bash
kubectl get nodes -o wide
```

Inspect a specific node:

```bash
kubectl describe node k8s-worker-01
```

Check the system Pods:

```bash
kubectl get pods -A -o wide
```

Verify that Flannel is running on each node:

```bash
kubectl get pods -n kube-flannel -o wide
```

### Example: Investigating a Worker That Does Not Join

Imagine Worker 2 does not appear in the cluster.

Start by checking its kubelet:

```bash
sudo systemctl status kubelet
```

Inspect the logs:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

Test connectivity to the API server:

```bash
nc -zv <CONTROL_PLANE_PRIVATE_IP> 6443
```

Inspect containerd:

```bash
sudo systemctl status containerd
```

Review the AWS security-group configuration.

**Troubleshooting workflow:**

1. Confirm that the worker can reach the control-plane private IP.
2. Verify TCP port 6443 connectivity.
3. Check kubelet logs.
4. Check containerd status.
5. Verify that the join token is valid.
6. Inspect the CA certificate hash.
7. Review the kubeadm error message.
8. Correct the problem and retry the joining process.

---

## 9. Automating the Installation with Bash

Manual installation is useful for understanding each component, but repeating the same commands across multiple machines is inefficient.

Bash scripting provides a simple way to automate operating-system preparation and package installation.

The objective is not to hide the installation process. It is to make it repeatable, consistent, and easier to maintain.

### 9.1 Designing an Automation Strategy

A useful automation design separates the process into logical stages.

For example:

```text
Kubernetes Cluster Setup
          |
          v
   Node Preparation
          |
          v
 Container Runtime Setup
          |
          v
 Kubernetes Installation
          |
          v
 Control Plane Bootstrap
          |
          v
   CNI Installation
          |
          v
   Worker Node Join
          |
          v
    Cluster Validation
```

Instead of writing one large script, create smaller scripts with clearly defined responsibilities.

A possible repository structure:

```text
kubernetes-aws-ec2/
|
+-- scripts/
|   |
|   +-- common.sh
|   +-- prepare-node.sh
|   +-- install-containerd.sh
|   +-- install-kubernetes.sh
|   +-- init-control-plane.sh
|   +-- join-worker.sh
|   +-- validate-cluster.sh
|
+-- manifests/
|   |
|   +-- test-deployment.yaml
|   +-- test-service.yaml
|
+-- docs/
|   |
|   +-- architecture.md
|   +-- troubleshooting.md
|
+-- README.md
```

This structure separates operating-system preparation, runtime installation, cluster initialization, and application deployment.

### 9.2 Automating Node Preparation

The following example automates basic Ubuntu preparation.

Create `prepare-node.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Starting Kubernetes node preparation..."

if [[ "$EUID" -ne 0 ]]; then
    echo "Run this script with sudo."
    exit 1
fi

export DEBIAN_FRONTEND=noninteractive

apt-get update
apt-get upgrade -y

apt-get install -y \
    curl \
    wget \
    ca-certificates \
    gnupg \
    apt-transport-https \
    iproute2 \
    jq

echo "Loading kernel modules..."

modprobe overlay
modprobe br_netfilter

cat <<EOF > /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

echo "Configuring network parameters..."

cat <<EOF > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sysctl --system

echo "Disabling swap..."

swapoff -a

echo "Node preparation completed."
```

Make the script executable:

```bash
chmod +x prepare-node.sh
```

Execute it:

```bash
sudo ./prepare-node.sh
```

The script performs the same preparation steps on each node.

Before using it in a production environment, review how your operating system manages swap and whether its package upgrades require a controlled reboot.

### Example: Preparing All Three Nodes

1. Store the script in the project repository.
2. Connect to the control-plane node.
3. Copy the script to the instance.
4. Execute it with elevated privileges.
5. Repeat on both workers.
6. Validate kernel modules and network parameters.
7. Record the results.

This approach reduces manual errors and creates a repeatable preparation process.

### 9.3 Automating Kubernetes Installation

A second script can install containerd and the Kubernetes packages.

Create `install-kubernetes.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

K8S_MINOR="${K8S_MINOR:-v1.38}"

if [[ "$EUID" -ne 0 ]]; then
    echo "Run this script with sudo."
    exit 1
fi

echo "Installing containerd..."

apt-get update
apt-get install -y containerd

mkdir -p /etc/containerd

containerd config default > /etc/containerd/config.toml

sed -i \
  's/SystemdCgroup = false/SystemdCgroup = true/' \
  /etc/containerd/config.toml

systemctl restart containerd
systemctl enable containerd

echo "Configuring Kubernetes repository..."

mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL \
  "https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key" | \
  gpg --dearmor \
  -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" \
  > /etc/apt/sources.list.d/kubernetes.list

apt-get update

echo "Installing Kubernetes packages..."

apt-get install -y kubelet kubeadm kubectl

apt-mark hold kubelet kubeadm kubectl

systemctl enable kubelet

echo "Kubernetes installation completed."

kubeadm version
kubelet --version
kubectl version --client
```

Make it executable:

```bash
chmod +x install-kubernetes.sh
```

Execute:

```bash
sudo K8S_MINOR=v1.38 ./install-kubernetes.sh
```

**Important:** This is a learning example. The `sed` operation assumes the generated containerd configuration contains the expected setting. A production-quality script should validate that the correct CRI runtime section was modified, check the containerd version, confirm that the CRI plugin is enabled, and fail if the expected configuration is missing.

### Example: Improving Script Reliability

A useful automation script should do more than execute commands.

It should:

- Validate its execution environment.
- Check whether required packages are already installed.
- Detect configuration differences.
- Report meaningful errors.
- Avoid exposing secrets.
- Support controlled reruns.
- Log its operations.
- Validate the final state.

For example, add logging:

```bash
LOG_FILE="/var/log/kubernetes-install.log"

exec > >(tee -a "$LOG_FILE") 2>&1
```

This makes it easier to investigate installation failures after the script has finished.

---

## 10. Testing and Validating the Cluster

A successful kubeadm initialization does not automatically prove that the entire cluster works correctly.

The control plane may be available while networking, DNS, scheduling, or application communication is still broken.

Validation should cover the complete cluster.

### 10.1 Deploying a Test Application

Create a simple Nginx Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Deploy the application:

```bash
kubectl apply -f test-deployment.yaml
```

Check the Pods:

```bash
kubectl get pods -o wide
```

Inspect the Deployment:

```bash
kubectl get deployment nginx-demo
```

Three replicas should eventually become available.

### Example: Validating Application Deployment

1. Apply the Deployment manifest.
2. Wait for the Pods to start.
3. Check their assigned nodes.
4. Confirm that all replicas become ready.
5. Inspect events if any Pod fails.
6. Review container logs.

```bash
kubectl rollout status deployment/nginx-demo
kubectl get pods -o wide
kubectl logs deployment/nginx-demo
```

This verifies that the cluster can schedule and execute application workloads.

### 10.2 Testing Pod Communication

Create a Service:

```bash
kubectl expose deployment nginx-demo \
  --port=80 \
  --target-port=80 \
  --name=nginx-service
```

Inspect the Service:

```bash
kubectl get services
```

Check its endpoints:

```bash
kubectl get endpoints nginx-service
```

On newer Kubernetes versions, EndpointSlices are the preferred API for endpoint information:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

Run a temporary client Pod:

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

Test the Service:

```bash
kubectl exec curl-test -- \
  curl -I http://nginx-service
```

### Example: Testing Service Discovery

1. Deploy three Nginx replicas.
2. Create a ClusterIP Service.
3. Deploy a temporary client Pod.
4. Resolve the Service name.
5. Send an HTTP request.
6. Inspect the response.
7. Review Service endpoints if connectivity fails.

This exercise validates Service discovery, DNS, and application networking.

### 10.3 Testing Scheduling and Workload Recovery

Kubernetes controllers maintain the desired state of workloads.

For example, a Deployment configured with three replicas attempts to keep three Pods available.

Delete one Pod:

```bash
kubectl get pods
```

```bash
kubectl delete pod <POD_NAME>
```

Watch the Deployment:

```bash
kubectl get pods -w
```

The ReplicaSet controller should create a replacement.

You can also inspect node distribution:

```bash
kubectl get pods -o wide
```

The scheduler may distribute workloads across available worker nodes according to resource availability and scheduling rules. It does not guarantee an even distribution unless additional placement constraints are configured.

### Example: Testing Workload Recovery

1. Deploy an application with three replicas.
2. Verify that the replicas are ready.
3. Delete one Pod.
4. Observe the ReplicaSet controller.
5. Confirm that a replacement is created.
6. Verify that the desired replica count is restored.

This is a simple demonstration of Kubernetes self-healing behaviour.

---

## 11. Troubleshooting Common Problems

Cluster installation involves several independent components.

A failure in one layer can affect the behaviour of another.

The most effective troubleshooting approach is to identify the failing component before making configuration changes.

### 11.1 Diagnosing Node and Control-Plane Problems

A node may remain in `NotReady` state because of:

- Missing CNI configuration.
- Kubelet failures.
- Container runtime problems.
- Network connectivity issues.
- Resource pressure.
- Incorrect node configuration.

Start with:

```bash
kubectl get nodes -o wide
```

Inspect the affected node:

```bash
kubectl describe node <NODE_NAME>
```

Check kubelet:

```bash
sudo systemctl status kubelet
```

Inspect logs:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

Check containerd:

```bash
sudo systemctl status containerd
```

### Example: Troubleshooting a NotReady Worker

Imagine that Worker 1 appears in the cluster but remains `NotReady`.

1. Run `kubectl describe node`.
2. Inspect the node conditions.
3. Check whether the Flannel Pod is running on that worker.
4. Inspect kubelet logs.
5. Verify containerd.
6. Check private network connectivity.
7. Verify the Flannel VXLAN security-group rule.
8. Correct the underlying problem.
9. Confirm that the node becomes `Ready`.

Do not immediately reset the node or delete its configuration. First collect evidence.

### 11.2 Troubleshooting Networking and CNI

A common installation problem is that CoreDNS remains in `Pending` or `ContainerCreating`.

This may happen when the CNI plugin is missing or incorrectly configured.

Check system Pods:

```bash
kubectl get pods -n kube-system
```

Check Flannel:

```bash
kubectl get pods -n kube-flannel -o wide
```

Inspect Flannel logs:

```bash
kubectl logs -n kube-flannel \
  <FLANNEL_POD_NAME>
```

Check node Pod CIDRs:

```bash
kubectl get nodes \
  -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR
```

Verify that the Pod CIDR matches the Flannel configuration.

Also check that the required CNI binaries and configuration files are present on the nodes.

### Example: Diagnosing a Flannel Problem

1. Confirm that the Flannel DaemonSet exists.
2. Check whether every eligible node has a Flannel Pod.
3. Inspect the Flannel Pod logs.
4. Verify the node Pod CIDRs.
5. Confirm that the configured network matches `10.244.0.0/16`.
6. Check UDP 8472 between nodes.
7. Inspect kernel module and sysctl configuration.
8. Revalidate Pod networking.

A mismatch between the kubeadm Pod CIDR and Flannel's network configuration can prevent correct Pod connectivity.

### 11.3 Investigating Container and Workload Failures

Once the cluster is operational, application-level failures become part of normal administration.

Typical symptoms include:

- `ImagePullBackOff`
- `CrashLoopBackOff`
- `OOMKilled`
- `ErrImagePull`
- `CreateContainerConfigError`
- Failed readiness probes

Start by listing the Pods:

```bash
kubectl get pods -A
```

Inspect the affected Pod:

```bash
kubectl describe pod <POD_NAME>
```

Retrieve logs:

```bash
kubectl logs <POD_NAME>
```

For a restarted container:

```bash
kubectl logs <POD_NAME> --previous
```

Inspect events:

```bash
kubectl get events --sort-by=.lastTimestamp
```

### Example: Troubleshooting an Application That Will Not Start

Imagine a Deployment has two Pods, but one repeatedly restarts.

1. Identify the affected Pod.
2. Inspect the container state.
3. Check the restart count.
4. Retrieve current logs.
5. Retrieve previous container logs.
6. Inspect the exit code and termination reason.
7. Check environment variables, ConfigMaps, and Secrets.
8. Review resource requests and limits.
9. Correct the configuration.
10. Validate the recovery.

The key lesson is that Kubernetes provides several layers of diagnostic information. Use them together rather than relying on a single status field.

---

## 12. Security, Operations, and Cluster Maintenance

A working cluster is only the beginning.

A reliable Kubernetes environment also requires security controls, maintenance procedures, monitoring, and backup strategies.

Even a small learning cluster should follow good operational practices.

### 12.1 Applying Basic Security Practices

Kubernetes exposes a powerful API.

Anyone with excessive permissions can potentially modify workloads, access sensitive information, or change cluster configuration.

Start with the following practices:

- Restrict SSH access to trusted administrator addresses.
- Never expose the Kubernetes API server publicly without appropriate controls.
- Use private IP addresses for internal node communication.
- Restrict access to etcd.
- Protect kubeconfig files.
- Avoid storing bootstrap tokens in public repositories.
- Use Kubernetes RBAC to control user permissions.
- Apply network policies when supported by the selected CNI and configuration.
- Keep operating-system and Kubernetes packages maintained.

For application workloads, avoid running containers with unnecessary privileges.

Use resource requests and limits to prevent one workload from consuming excessive resources.

### Example: Reviewing Kubernetes Access

List the available cluster roles:

```bash
kubectl get clusterroles
```

Inspect cluster role bindings:

```bash
kubectl get clusterrolebindings
```

Check the current user's permissions:

```bash
kubectl auth can-i create deployments
```

Test whether the user can read Secrets:

```bash
kubectl auth can-i get secrets
```

This helps demonstrate the principle of least privilege.

### 12.2 Understanding Cluster Upgrades

Kubernetes clusters require controlled upgrades.

An upgrade affects several components:

- API server.
- Controller manager.
- Scheduler.
- kubelet.
- kubeadm.
- kubectl.
- Container runtime compatibility.
- CNI plugin compatibility.

A cluster should not be upgraded by blindly installing the newest packages on every node.

Kubernetes follows version-skew policies that define which combinations of component versions are supported.

A typical kubeadm upgrade process includes:

1. Read the release notes.
2. Check version-skew requirements.
3. Back up important cluster data.
4. Upgrade the control-plane components.
5. Upgrade kubelet.
6. Drain worker nodes one at a time.
7. Upgrade worker components.
8. Uncordon the workers.
9. Validate cluster health.

### Example: Preparing for a Cluster Upgrade

Check the current version:

```bash
kubectl version
```

Check the nodes:

```bash
kubectl get nodes
```

Check the kubeadm version:

```bash
kubeadm version
```

Review available upgrade plans:

```bash
sudo kubeadm upgrade plan
```

Do not execute an upgrade until the required intermediate version steps, backups, compatibility requirements, and maintenance window have been reviewed.

A single-control-plane cluster has an availability limitation: control-plane maintenance can interrupt management operations. Plan accordingly.

### 12.3 Monitoring and Backup Considerations

Monitoring provides visibility into the health and performance of the cluster.

Useful metrics include:

- CPU utilization.
- Memory utilization.
- Node conditions.
- Pod restart counts.
- Container resource consumption.
- API server availability.
- Disk utilization.
- Network traffic.

Prometheus and Grafana are common tools for Kubernetes monitoring.

For cluster data protection, etcd backups are essential because etcd stores the cluster's state.

A basic snapshot command on a kubeadm control-plane node is:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot save snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

Verify the snapshot:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot status snapshot.db
```

Use an etcdctl version compatible with the etcd version deployed by the cluster.

A snapshot stored only on the control-plane instance is not a sufficient backup strategy. Copy backups to secure storage outside the instance and test the restoration procedure.

### Example: Establishing a Basic Backup Routine

1. Identify the etcd version.
2. Install a compatible etcdctl utility.
3. Create a snapshot.
4. Verify the snapshot.
5. Transfer it to secure storage.
6. Protect the backup with appropriate access controls.
7. Document the restoration procedure.
8. Test restoration in a separate environment.

A backup is only useful when it can be restored successfully.

---

## 13. Extending the Project

The initial cluster provides a foundation for more advanced Kubernetes and DevOps exercises.

Once the cluster is operational, several improvements can make the project more representative of real enterprise environments.

### 13.1 Introducing Infrastructure as Code

The initial project uses manually created EC2 instances and Bash scripts.

The next step is to manage the AWS infrastructure through Infrastructure as Code (IaC).

Terraform is a suitable choice for this purpose.

It can define:

- VPCs.
- Subnets.
- Route tables.
- Internet gateways.
- Security groups.
- EC2 instances.
- EBS volumes.
- IAM roles and policies.

Instead of manually creating infrastructure through the AWS Console, Terraform describes the desired infrastructure in configuration files.

### Example: Managing the Infrastructure with Terraform

A possible project structure:

```text
terraform/
|
+-- main.tf
+-- variables.tf
+-- outputs.tf
+-- providers.tf
+-- security-groups.tf
+-- ec2.tf
```

A simplified EC2 resource:

```hcl
resource "aws_instance" "k8s_master" {
  ami           = var.ubuntu_ami
  instance_type = "t3.medium"
  subnet_id     = var.subnet_id

  vpc_security_group_ids = [
    aws_security_group.kubernetes_nodes.id
  ]

  tags = {
    Name = "k8s-master"
    Role = "control-plane"
  }
}
```

The example is intentionally simplified. A complete configuration should also address IAM permissions, SSH access, storage, subnet routing, and instance networking.

**Workflow:**

1. Define the VPC.
2. Create the required subnet configuration.
3. Define security groups.
4. Create the EC2 instances.
5. Output private IP addresses.
6. Connect the instances to the configuration-management process.
7. Run the Kubernetes installation workflow.

This separates infrastructure provisioning from Kubernetes configuration.

### 13.2 Integrating CI/CD and GitOps

Once the cluster is running, application delivery can be automated.

A CI/CD pipeline can:

- Build container images.
- Execute automated tests.
- Scan images for vulnerabilities.
- Push images to a container registry.
- Update Kubernetes manifests.
- Trigger application deployments.

GitOps extends this approach by treating Git as the source of truth for the desired cluster state.

Tools such as Argo CD can continuously compare the declared configuration in Git with the actual state of the cluster.

### Example: Deploying an Application Through GitOps

1. Store Kubernetes manifests in a Git repository.
2. Build an application container image.
3. Push the image to a registry.
4. Update the image reference in the deployment manifest.
5. Commit and push the change.
6. Configure Argo CD to monitor the repository.
7. Allow Argo CD to synchronize the desired state.
8. Verify the application in Kubernetes.

This approach reduces manual deployment operations and improves traceability.

### 13.3 Evolving Toward Production Architecture

The three-node cluster is an excellent learning environment, but it should not be considered a highly available production architecture.

Its primary limitation is the single control-plane node.

If that node becomes unavailable, existing workloads may continue running, but cluster management and scheduling operations are affected.

A more advanced architecture could introduce:

- Multiple control-plane nodes.
- A highly available API server endpoint.
- A load balancer.
- External or highly available etcd.
- Private subnets.
- Restricted administrative access.
- Centralized logging.
- Monitoring and alerting.
- Persistent storage.
- Automated node provisioning.
- Disaster recovery procedures.

For AWS environments, it is also worth comparing self-managed kubeadm clusters with Amazon EKS.

EKS reduces the operational burden of managing the Kubernetes control plane, while kubeadm provides direct experience with the underlying components.

### Example: Planning a Highly Available Cluster

A possible next-stage architecture:

```text
                  AWS VPC
                     |
             Load Balancer
                     |
          -----------------------
          |          |          |
          v          v          v
       Master 1   Master 2   Master 3
          |          |          |
          +----------+----------+
                     |
              Kubernetes API
                     |
          -----------------------
          |          |          |
          v          v          v
        Worker 1   Worker 2   Worker 3
```

A production design also requires a deliberate etcd topology, failure-domain planning, backup procedures, and tested recovery operations.

**Workflow:**

1. Identify the single points of failure.
2. Design a highly available control-plane endpoint.
3. Plan the control-plane and etcd topology.
4. Separate administrative and workload network access.
5. Introduce monitoring and alerting.
6. Implement backup and restoration procedures.
7. Test node and control-plane failure scenarios.

The goal is not simply to add more EC2 instances. It is to design an architecture that can tolerate failures without losing control of the environment.

---

## 14. Final Thoughts

Building a Kubernetes cluster on AWS EC2 using kubeadm provides a practical understanding of Kubernetes infrastructure.

Instead of relying on a managed Kubernetes service, this project exposes the components responsible for cluster initialization, node management, container execution, and networking.

The learning process covers several important engineering disciplines:

- AWS infrastructure and network configuration.
- Linux administration.
- Container runtime management.
- Kubernetes architecture.
- Cluster bootstrapping.
- CNI networking.
- Bash automation.
- Troubleshooting and operational maintenance.

The most valuable outcome is not simply having three EC2 instances registered as Kubernetes nodes.

It is understanding how those nodes work together, how Kubernetes maintains the desired state, and how to identify problems when individual components fail.

Start with the manual installation process. Understand every command and configuration. Then automate the repeatable operations with Bash. Finally, extend the project with Terraform, CI/CD, GitOps, monitoring, and high availability.

This progression builds practical skills that can be applied to self-managed Kubernetes environments and larger enterprise platform engineering projects.

**The objective is not just to install Kubernetes. It is to understand, operate, troubleshoot, and continuously improve a Kubernetes platform.**

---

## 15. Further Reading

The following resources provide the official documentation and technical references needed to deepen your understanding.

### Kubernetes Documentation

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Creating a Cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)

### Containerd and Flannel

- [containerd Documentation](https://containerd.io/docs/)
- [Flannel GitHub Repository](https://github.com/flannel-io/flannel)
- [Flannel Kubernetes Installation](https://github.com/flannel-io/flannel#deploying-flannel-manually)

### AWS Documentation

- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [AWS Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)

### Infrastructure Automation

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)

---

*This article describes a self-managed Kubernetes learning environment on AWS EC2. Validate software versions, network requirements, and security configurations against the official documentation before applying the procedures to production infrastructure.*
