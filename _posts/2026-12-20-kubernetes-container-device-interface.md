---
title: "Kubernetes Container Device Interface (CDI): From Fundamentals to Enterprise Implementation"
description: "A practical, step-by-step guide to understanding, configuring, integrating, securing, and operating the Container Device Interface in Kubernetes environments."
author: "Your Name"
date: 2026-12-20
categories: [Kubernetes, Containers, DevOps]
tags: [kubernetes, cdi, container-device-interface, containerd, cri-o, gpu, device-plugins, dra, devops]
toc: true
comments: true
---

# Kubernetes Container Device Interface (CDI): From Fundamentals to Enterprise Implementation

## Introduction

Modern container platforms increasingly run workloads that need more than CPU, memory, and storage. Applications may require GPUs, FPGAs, high-performance network adapters, or other specialized hardware.

Making these devices available to containers is not always straightforward. Hardware vendors often provide their own drivers, libraries, runtime integrations, and configuration mechanisms. Without a common approach, container runtimes and device vendors must maintain complex, runtime-specific integrations.

The **Container Device Interface (CDI)** addresses this challenge. It defines a standardized way to describe the configuration changes required to expose a device to a container.

CDI is particularly important in Kubernetes environments because hardware allocation and container configuration involve several independent components. Kubernetes determines which resources a workload receives, while the container runtime applies the configuration that makes those resources accessible.

This ebook explores the architecture, implementation, and operational practices behind CDI. It starts with fundamental concepts and gradually moves toward advanced hardware integration and enterprise deployment.

### What you will learn

By completing this course, you will be able to:

- Explain why CDI exists and which problems it solves.
- Understand how CDI interacts with Kubernetes, CRI, OCI, and container runtimes.
- Read, create, and validate CDI specifications.
- Integrate hardware through Kubernetes device plugins and Dynamic Resource Allocation.
- Deploy GPU-enabled and other hardware-dependent workloads.
- Troubleshoot runtime, device allocation, and specification problems.
- Apply security, automation, and operational practices to CDI-enabled clusters.

### A fundamental architectural distinction

Before beginning, understand the responsibilities of the main components:

| Component | Primary responsibility |
|---|---|
| Kubernetes scheduler | Selects a suitable node for a Pod. |
| Device plugin or DRA driver | Discovers and allocates specialized hardware. |
| Kubelet | Coordinates Pod lifecycle and resource allocation on a node. |
| Container Runtime Interface (CRI) | Defines communication between kubelet and the container runtime. |
| Container runtime | Creates containers and applies their runtime configuration. |
| CDI | Describes the device-related changes required in a container. |

CDI does not independently discover, schedule, or allocate hardware. It provides a standardized description of how an allocated device should be exposed to a container.

---

# Part I — Foundations and Core Concepts

## 1. Introduction to Container Device Interface

### 1.1 The evolution of hardware access in containers

Containers provide process isolation and application portability, but they do not automatically provide access to every physical device on the host.

Linux exposes hardware through device nodes, kernel interfaces, libraries, and other system resources. A container that needs a GPU, for example, may require access to device nodes, driver libraries, and supporting configuration.

Historically, administrators and vendors handled these requirements through manual device mappings, runtime-specific hooks, and custom scripts.

These approaches work, but they can become difficult to maintain across different container runtimes and Kubernetes clusters.

**Value of this subsection**

- Understand why hardware access requires additional configuration.
- Recognize the limitations of manually exposing devices.
- Identify the operational problems CDI is designed to reduce.

#### Example: Understanding GPU access without CDI

Imagine a Kubernetes worker node with an NVIDIA GPU. An application container needs to execute a machine-learning workload.

A simplified investigation looks like this:

1. Check whether the host recognizes the GPU:

   ```bash
   nvidia-smi
   ```

2. Inspect available GPU device nodes:

   ```bash
   ls -l /dev/nvidia*
   ```

3. Identify the required NVIDIA libraries and supporting components.

4. Examine how the container runtime exposes those resources.

5. Start a test container and verify whether the GPU is visible.

The important observation is that exposing `/dev/nvidia0` alone may not be sufficient. The application can also require supporting libraries and configuration.

This illustrates why a standardized device description is valuable.

### 1.2 What CDI is and why it exists

The Container Device Interface is an open specification that allows hardware vendors and other device providers to describe how their devices should be made available inside containers.

Instead of requiring every container runtime to understand every hardware vendor's configuration, CDI provides a common device description that compatible runtimes can consume.

A CDI specification can describe changes such as:

- Environment variables.
- Device nodes.
- Filesystem mounts.
- OCI runtime hooks.

For example, an NVIDIA GPU may require device nodes, driver-related libraries, and additional configuration. A CDI specification describes the necessary changes so that a compatible runtime can apply them.

**Value of this subsection**

- Understand CDI's role as an interoperability mechanism.
- Recognize how CDI reduces runtime-specific integration work.
- Learn why vendors can provide device configuration independently of the runtime.

#### Example: Comparing manual configuration with CDI

Consider a platform team supporting two container runtimes.

**Without CDI:**

1. The team creates runtime-specific GPU configuration.
2. It maintains separate instructions for each runtime.
3. Runtime upgrades require compatibility testing.
4. Configuration differences increase operational complexity.

**With CDI:**

1. The hardware provider generates a CDI specification.
2. The specification describes the device configuration.
3. Each compatible runtime discovers the specification.
4. The runtime applies the required configuration when the device is requested.

CDI does not remove every vendor dependency. Drivers and hardware-specific tools are still necessary. It standardizes the interface through which device configuration is described and consumed.

### 1.3 CDI terminology and fundamental concepts

Understanding CDI terminology makes its architecture easier to follow.

A **CDI specification** is a JSON or YAML document describing one or more devices and the configuration changes associated with them.

A **CDI kind** identifies the vendor or device namespace. A **device name** identifies a specific device or device grouping within that namespace.

For example:

```text
nvidia.com/gpu=all
nvidia.com/gpu=0
```

The first name refers to all GPUs described by the specification, while the second identifies a particular GPU.

The fully qualified device name is important because it provides a consistent identifier that a container runtime or Kubernetes integration can use.

**Value of this subsection**

- Learn the vocabulary used in CDI specifications and tooling.
- Understand the relationship between device kinds and device names.
- Distinguish device identification from device allocation.

#### Example: Interpreting a CDI device name

Consider:

```text
nvidia.com/gpu=0
```

Interpret it step by step:

1. `nvidia.com` identifies the vendor namespace.
2. `gpu` identifies the device kind.
3. `0` identifies the requested device.
4. The complete name identifies the CDI device that the runtime should resolve.

A device plugin or another integration can communicate this name to the container runtime.

The runtime then looks for the corresponding CDI definition and applies its configuration.

---

## 2. Container and Kubernetes Architecture Fundamentals

### 2.1 How Kubernetes starts containers

Kubernetes does not create containers directly. It coordinates several components that work together to turn a Pod definition into running processes.

The API server receives the Pod request and stores the desired state. The scheduler selects a suitable node. The kubelet on that node then coordinates the Pod lifecycle and communicates with the container runtime.

The container runtime creates the required container environment and starts the application.

Understanding this sequence is essential because CDI integration happens near the container creation stage, not during the initial scheduling decision.

**Value of this subsection**

- Understand the responsibilities of Kubernetes control-plane and worker-node components.
- Follow the lifecycle of a Pod from API request to running container.
- Identify where hardware allocation and CDI configuration enter the process.

#### Example: Following a Pod through Kubernetes

Create a simple application:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cdi-introduction
spec:
  containers:
    - name: app
      image: nginx:stable
```

Apply it:

```bash
kubectl apply -f pod.yaml
```

Follow the workflow:

1. The API server stores the Pod specification.
2. The scheduler selects a worker node.
3. The kubelet on that node detects the assigned Pod.
4. The kubelet asks the container runtime to prepare the container.
5. The runtime creates and starts the container.
6. Kubernetes reports the Pod status.

Inspect the result:

```bash
kubectl get pod cdi-introduction -o wide
kubectl describe pod cdi-introduction
```

This basic workflow provides the foundation for understanding what changes when a Pod requires specialized hardware.

### 2.2 Understanding the OCI container runtime specification

The Open Container Initiative (OCI) defines standards used by container runtimes.

The OCI runtime specification describes how a container should be configured, including its process, namespaces, mounts, environment, and Linux-specific settings.

CDI interacts with this model by describing modifications that must be applied to the container configuration when a device is requested.

This is an important architectural detail: CDI does not replace OCI. It provides a standardized way to describe device-related changes to an OCI container configuration.

**Value of this subsection**

- Understand the difference between container image standards and runtime configuration.
- Learn how mounts, devices, and environment variables affect containers.
- Understand how CDI contributes to the final OCI runtime configuration.

#### Example: Inspecting a container's runtime configuration

Start a container:

```bash
docker run -d --name cdi-test nginx:stable
```

Inspect its configuration:

```bash
docker inspect cdi-test
```

Review fields related to:

- Mounts.
- Environment variables.
- Device mappings.
- Runtime configuration.

The exact output depends on the runtime and container configuration.

Now consider a container requesting a CDI device. The runtime resolves the CDI definition and merges its requested configuration into the container's runtime specification before the container starts.

This helps explain why CDI is a runtime-level mechanism rather than a Kubernetes scheduling mechanism.

### 2.3 Hardware resources in Kubernetes

Kubernetes provides resource management for CPU and memory by default. Specialized hardware requires additional integration.

The traditional device plugin framework allows hardware vendors to advertise resources to kubelet. These resources can then be requested through a Pod's resource requests and limits.

A GPU-enabled workload might request:

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

The resource name is advertised by the installed device plugin.

Kubernetes can then account for the requested resource during scheduling and allocation.

**Value of this subsection**

- Understand extended resources and hardware resource accounting.
- Learn why Kubernetes needs device plugins or DRA drivers.
- Distinguish resource requests from device configuration.

#### Example: Requesting a GPU resource

Assume a cluster has an NVIDIA device plugin installed and GPU resources are advertised.

Create a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-workload
spec:
  restartPolicy: Never
  containers:
    - name: gpu-test
      image: ubuntu:24.04
      command: ["sleep", "3600"]
      resources:
        limits:
          nvidia.com/gpu: 1
```

Apply the manifest:

```bash
kubectl apply -f gpu-workload.yaml
```

Inspect resource availability:

```bash
kubectl describe node <worker-node>
```

Then inspect the Pod:

```bash
kubectl describe pod gpu-workload
```

The device plugin is responsible for making the GPU resource available to Kubernetes. CDI may be used later in the allocation process to configure the container's access to the selected device.

---

## 3. CDI Architecture and Internal Workflow

### 3.1 CDI architecture and its main components

CDI connects hardware-specific device descriptions with container runtimes that understand the CDI specification.

The vendor or device provider describes the configuration needed for a device. The CDI specification is stored in a location that the runtime can discover. When a container requests the device, the runtime resolves its CDI name and applies the associated changes.

This separation allows device providers to describe their hardware without requiring every runtime to implement custom vendor-specific configuration.

**Value of this subsection**

- Understand the responsibilities of CDI producers and consumers.
- Identify the relationship between specification files and container runtimes.
- Recognize the importance of compatible runtime implementations.

#### Example: Mapping the CDI architecture

Imagine an organization operating GPU-enabled Kubernetes nodes.

The architecture can be understood in five steps:

1. NVIDIA drivers expose the GPU to the host operating system.
2. NVIDIA Container Toolkit discovers the available devices.
3. The toolkit generates a CDI specification.
4. The container runtime discovers the specification.
5. A workload requests a CDI device, and the runtime applies the associated configuration.

This architecture separates hardware discovery from container configuration and orchestration.

### 3.2 The CDI device injection lifecycle

Device injection describes how the runtime makes an already-selected device available inside a container.

The process typically involves resolving a fully qualified CDI device name, locating its specification, validating the requested device, and applying the relevant container edits.

The runtime then continues with normal container creation.

A failure at any stage can prevent the container from starting or result in an incomplete device configuration.

**Value of this subsection**

- Understand the sequence of CDI device resolution and injection.
- Learn where configuration errors can occur.
- Build a foundation for systematic troubleshooting.

#### Example: Following a CDI device request

Consider a container requesting:

```text
nvidia.com/gpu=0
```

The process is:

1. The container creation request includes the CDI device name.
2. The runtime searches its configured CDI specification directories.
3. It locates the specification defining `nvidia.com/gpu`.
4. It resolves the device named `0`.
5. It applies the device-specific container edits.
6. It creates the container using the resulting configuration.

If the specification does not exist or the device name cannot be resolved, the runtime cannot complete the CDI request.

### 3.3 CDI and the OCI specification

CDI describes modifications to the OCI runtime configuration.

The specification can define environment variables, device nodes, mounts, and hooks. These edits are applied according to whether the requested device matches the device definition.

This makes CDI flexible enough to support different types of hardware and their supporting software requirements.

However, CDI specifications must be treated as privileged configuration. They can influence the resources and host paths exposed to containers.

**Value of this subsection**

- Understand how CDI edits become part of the OCI configuration.
- Learn the main types of container edits.
- Recognize the security implications of device configuration.

#### Example: Understanding a simplified CDI specification

The following example is illustrative. It demonstrates the structure of a CDI device definition rather than a complete hardware integration:

```yaml
cdiVersion: "0.6.0"
kind: "example.com/device"

devices:
  - name: "accelerator0"
    containerEdits:
      env:
        - "ACCELERATOR_ENABLED=true"
      deviceNodes:
        - path: "/dev/example-accelerator"
          hostPath: "/dev/example-accelerator"
          permissions: "rw"
```

Read it step by step:

1. `cdiVersion` identifies the specification format.
2. `kind` defines the vendor namespace and device class.
3. `devices` lists the devices that can be requested.
4. `name` identifies the individual device.
5. `containerEdits` defines the changes required inside the container.
6. `deviceNodes` describes the host device node and its container path.

The runtime applies the edits when the corresponding CDI device is requested.

---

# Part II — CDI Specifications and Runtime Integration

## 4. Understanding and Working with CDI Specifications

### 4.1 CDI specification structure

A CDI specification is the contract between a device provider and a compatible container runtime.

It describes a device namespace, available device names, and the configuration changes required for each device.

The specification can also define common container edits that apply when any device from that specification is requested.

CDI supports both JSON and YAML representations. The format is intended to be machine-readable and suitable for automated generation.

**Value of this subsection**

- Learn the structure of a CDI specification.
- Understand the difference between specification-level and device-level edits.
- Become comfortable inspecting vendor-generated CDI files.

#### Example: Inspecting a CDI specification

Generate an NVIDIA specification on a suitable GPU-enabled host:

```bash
sudo nvidia-ctk cdi generate \
  --output=/etc/cdi/nvidia.yaml
```

Inspect the file:

```bash
less /etc/cdi/nvidia.yaml
```

Review these fields:

1. `cdiVersion` — the specification version.
2. `kind` — the device namespace.
3. `devices` — the list of available devices.
4. `containerEdits` — the configuration changes associated with devices.

Do not assume that a generated specification will be identical across different GPU models, driver versions, or toolkit releases.

### 4.2 Device naming and identification

CDI device names provide a consistent way to refer to hardware.

A fully qualified device name contains a kind and a device identifier. For example:

```text
nvidia.com/gpu=0
```

The name is meaningful only when a matching CDI specification is available to the runtime.

Device names can represent individual devices or logical groupings, depending on the provider's implementation.

**Value of this subsection**

- Understand CDI naming conventions.
- Learn how device providers identify individual hardware resources.
- Avoid naming inconsistencies between specifications and workloads.

#### Example: Identifying available NVIDIA devices

Run:

```bash
nvidia-ctk cdi list
```

On a suitable host, the output may contain entries such as:

```text
nvidia.com/gpu=all
nvidia.com/gpu=0
```

Interpret the results:

1. Identify the vendor namespace.
2. Identify the device class.
3. Identify the available device names.
4. Compare the names with the generated CDI specification.
5. Use the appropriate name in a container or runtime request.

The output depends on the hardware and configuration detected by the toolkit.

### 4.3 Creating and validating CDI specifications

In production environments, CDI specifications should be generated or maintained through controlled processes.

Manual editing is useful for learning and testing, but vendor-generated specifications are generally preferable for complex hardware because they capture hardware-specific configuration requirements.

Validation should include syntax checks, runtime discovery, device resolution, and a real container test.

**Value of this subsection**

- Learn how to validate CDI configuration before deployment.
- Understand why generated specifications should be managed carefully.
- Establish repeatable validation procedures.

#### Example: Validating a generated NVIDIA specification

On a supported GPU node:

1. Generate the specification:

   ```bash
   sudo nvidia-ctk cdi generate \
     --output=/etc/cdi/nvidia.yaml
   ```

2. Check that the file exists:

   ```bash
   sudo ls -l /etc/cdi/
   ```

3. Inspect the YAML:

   ```bash
   sudo less /etc/cdi/nvidia.yaml
   ```

4. List the devices recognized by the NVIDIA CDI tooling:

   ```bash
   nvidia-ctk cdi list
   ```

5. Run a container test using a CDI-capable runtime.

A successful file-generation command is not sufficient proof that the runtime can consume the specification. Always test the complete path.

---

## 5. Container Runtime Integration

### 5.1 CDI support in container runtimes

CDI is useful only when the container runtime or its integration layer supports consuming CDI specifications.

Runtime support and configuration can vary. Common container environments include containerd, CRI-O, Podman, and Docker configurations using NVIDIA Container Toolkit.

Administrators should verify the exact runtime version, CDI support, and configuration before building a Kubernetes integration.

**Value of this subsection**

- Understand the relationship between CDI and container runtimes.
- Identify compatibility requirements.
- Avoid assuming that every runtime supports CDI in the same way.

#### Example: Comparing runtime environments

Consider a team evaluating containerd and CRI-O for a Kubernetes platform.

The team should:

1. Identify the runtime version installed on each worker node.
2. Consult the runtime's CDI documentation.
3. Verify whether CDI is enabled.
4. Identify the configured CDI specification directories.
5. Test a CDI device request outside Kubernetes.
6. Record the supported configuration for the platform standard.

This process prevents Kubernetes troubleshooting from becoming unnecessarily complicated by an incorrectly configured runtime.

### 5.2 CDI directories and runtime configuration

Container runtimes need to know where CDI specification files are stored.

Two common directories are:

```text
/etc/cdi
/var/run/cdi
```

The first is commonly used for persistent configuration, while the second is often used for dynamically generated specifications.

The exact directories depend on the runtime configuration. Administrators must verify the configured locations rather than assume that every runtime uses identical defaults.

**Value of this subsection**

- Understand CDI specification discovery.
- Learn how runtime configuration controls specification directories.
- Recognize the importance of permissions and specification lifecycle management.

#### Example: Configuring CDI directories with containerd

For containerd versions and configurations that use the CRI plugin settings, inspect:

```bash
sudo containerd config dump
```

Review the CRI plugin configuration for CDI settings.

A typical configuration includes:

```toml
[plugins."io.containerd.grpc.v1.cri"]
  enable_cdi = true
  cdi_spec_dirs = ["/etc/cdi", "/var/run/cdi"]
```

Then:

1. Confirm the configuration matches the installed containerd version.
2. Ensure the directories exist.
3. Verify that the runtime can read the specification files.
4. Apply the configuration according to your operating system and runtime management procedures.
5. Restart containerd only when required by the configuration change and your maintenance process.
6. Validate CDI functionality with a test container.

Do not copy configuration from a different containerd major version without checking its configuration schema.

### 5.3 Testing CDI outside Kubernetes

Testing CDI directly with a container runtime isolates runtime-level problems from Kubernetes problems.

If a CDI device cannot be used in a standalone container, deploying it through Kubernetes will not solve the underlying issue.

A successful standalone test verifies that the specification can be discovered and the runtime can apply its device configuration.

**Value of this subsection**

- Establish a reliable baseline before Kubernetes integration.
- Separate runtime problems from device plugin problems.
- Develop practical runtime troubleshooting skills.

#### Example: Testing NVIDIA CDI with Podman

On a host with a supported NVIDIA GPU, driver, toolkit, and Podman CDI support:

1. Generate the specification if it is not already available:

   ```bash
   sudo nvidia-ctk cdi generate \
     --output=/etc/cdi/nvidia.yaml
   ```

2. List available devices:

   ```bash
   nvidia-ctk cdi list
   ```

3. Start a container requesting all available GPUs:

   ```bash
   podman run --rm \
     --device nvidia.com/gpu=all \
     ubuntu:24.04 \
     nvidia-smi -L
   ```

4. Compare the container output with the host's GPU inventory.
5. Investigate any missing device or runtime error.

This test demonstrates CDI device injection without involving Kubernetes scheduling or device plugins.

---

## 6. Kubernetes Device Plugins and CDI Integration

### 6.1 Understanding the Kubernetes device plugin framework

Kubernetes uses device plugins to extend its resource management capabilities beyond CPU and memory.

A device plugin runs on a worker node and communicates with kubelet. It discovers hardware, registers itself, reports device health, and provides allocation information when a workload requests a device.

The plugin advertises resources such as:

```text
nvidia.com/gpu
```

Kubernetes can then account for those resources when scheduling and allocating workloads.

**Value of this subsection**

- Understand how Kubernetes discovers specialized hardware.
- Learn the role of device plugin registration and allocation.
- Distinguish device discovery from CDI device injection.

#### Example: Inspecting device plugin resources

On a GPU-enabled Kubernetes cluster:

1. Verify that the device plugin is running:

   ```bash
   kubectl get pods -A
   ```

2. Identify the relevant device plugin Pod.
3. Inspect its logs:

   ```bash
   kubectl logs -n <namespace> <device-plugin-pod>
   ```

4. Inspect the worker node:

   ```bash
   kubectl describe node <worker-node>
   ```

5. Find the advertised resource under capacity and allocatable resources.

If `nvidia.com/gpu` is absent, investigate the device plugin, host drivers, and hardware discovery before investigating CDI injection.

### 6.2 How device plugins use CDI

Kubernetes device plugins can return CDI device names as part of their allocation response.

This allows a device plugin to communicate which CDI devices should be injected into a container.

The device plugin is responsible for identifying and allocating the device. CDI provides the runtime with the configuration required to expose it.

Kubernetes introduced the `DevicePluginCDIDevices` feature as alpha in v1.28, beta in v1.29, and generally available in v1.31.

The feature requires compatible kubelet and API server behavior. Verify the Kubernetes version and vendor implementation when planning a deployment.

**Value of this subsection**

- Understand how CDI names travel from device plugins to the runtime.
- Learn the responsibilities of kubelet and the container runtime.
- Recognize the Kubernetes version requirements for this integration.

#### Example: Tracing a device plugin allocation

Assume a device plugin advertises an accelerator and a workload requests one unit.

The workflow is:

1. The device plugin registers with kubelet.
2. The plugin reports the available devices.
3. Kubernetes schedules the workload onto a suitable node.
4. Kubelet coordinates the device allocation.
5. The plugin returns an allocation response containing the required device information, potentially including a CDI device name.
6. Kubelet passes the container configuration through CRI.
7. The runtime resolves the CDI device name and applies the corresponding edits.

The key point is that the plugin selects and allocates the resource; CDI describes how the runtime exposes it.

### 6.3 Kubernetes CDI support and feature maturity

Kubernetes features evolve through defined maturity stages. Alpha, beta, and stable features have different support and compatibility expectations.

The `DevicePluginCDIDevices` feature became stable in Kubernetes v1.31. This provides a standard mechanism for device plugins to communicate CDI device names through their allocation responses.

Production administrators should still verify the complete compatibility matrix, including the Kubernetes distribution, kubelet, API server, CRI implementation, and device plugin.

**Value of this subsection**

- Understand Kubernetes feature maturity.
- Learn how to assess compatibility before deployment.
- Avoid relying on outdated feature-gate instructions.

#### Example: Preparing a Kubernetes CDI compatibility check

Before deploying a CDI-based device plugin:

1. Check the Kubernetes version:

   ```bash
   kubectl version
   ```

2. Identify the container runtime on each worker node:

   ```bash
   kubectl get nodes \
     -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.containerRuntimeVersion
   ```

3. Check the device plugin's CDI support documentation.
4. Verify that the runtime supports CDI.
5. Confirm that CDI specification directories are configured.
6. Verify that the Kubernetes components support the required device plugin API behavior.
7. Test allocation on a dedicated worker node.

This compatibility check should be part of the platform's hardware onboarding procedure.

---

# Part III — Practical Hardware Integration

## 7. GPU Integration with CDI

### 7.1 Understanding GPU access in Kubernetes

GPUs are among the most common specialized devices used in containerized infrastructure.

They provide parallel computing capabilities for machine learning, scientific computing, image processing, and other workloads.

A Kubernetes GPU environment usually includes:

- Physical GPU hardware.
- Host GPU drivers.
- Container-compatible GPU libraries.
- NVIDIA Container Toolkit or an equivalent vendor integration.
- A Kubernetes device plugin or DRA driver.
- A compatible container runtime.

CDI can standardize how the runtime receives the configuration required to expose the selected GPU.

**Value of this subsection**

- Understand the components of a GPU-enabled Kubernetes node.
- Learn the dependencies between host drivers, runtime tooling, and Kubernetes.
- Identify which layer to investigate when GPU access fails.

#### Example: Checking GPU readiness on a worker node

On a suitable NVIDIA GPU worker:

1. Check whether the GPU is detected:

   ```bash
   nvidia-smi
   ```

2. Check the installed driver version:

   ```bash
   nvidia-smi --query-gpu=driver_version \
     --format=csv
   ```

3. Inspect device nodes:

   ```bash
   ls -l /dev/nvidia*
   ```

4. Check whether NVIDIA Container Toolkit is installed:

   ```bash
   nvidia-ctk --version
   ```

5. Verify the available CDI devices:

   ```bash
   nvidia-ctk cdi list
   ```

6. Confirm that the container runtime supports CDI.

A healthy host is the starting point for a healthy GPU-enabled Pod.

### 7.2 NVIDIA Container Toolkit and CDI

The NVIDIA Container Toolkit provides tools for integrating NVIDIA GPUs with container environments.

Its `nvidia-ctk` command can generate CDI specifications that describe the GPU devices available on a host.

For example:

```bash
sudo nvidia-ctk cdi generate \
  --output=/etc/cdi/nvidia.yaml
```

The generated specification may contain individual GPU identifiers and additional configuration required by the NVIDIA container stack.

Recent NVIDIA Container Toolkit versions can also use the `nvidia-cdi-refresh` systemd service to generate and refresh CDI specifications automatically under supported conditions.

**Value of this subsection**

- Understand how NVIDIA tooling generates CDI specifications.
- Learn how to inspect available CDI devices.
- Recognize when specifications need regeneration.

#### Example: Generating and inspecting an NVIDIA CDI specification

On a supported GPU worker node:

1. Verify that the NVIDIA driver is installed.
2. Verify that the NVIDIA Container Toolkit is installed.
3. Generate the CDI specification:

   ```bash
   sudo nvidia-ctk cdi generate \
     --output=/etc/cdi/nvidia.yaml
   ```

4. List the available CDI devices:

   ```bash
   nvidia-ctk cdi list
   ```

5. Inspect the specification:

   ```bash
   less /etc/cdi/nvidia.yaml
   ```

6. Test the device with a CDI-capable container runtime.

Regenerate the specification after relevant changes to the hardware or driver configuration. For example, changes to MIG configuration can require regeneration.

### 7.3 Deploying and validating GPU-enabled workloads

A GPU-enabled Pod needs more than a CDI specification. Kubernetes must also know that the resource exists and must allocate it to the workload.

The NVIDIA device plugin or an appropriate DRA driver provides the Kubernetes integration. The runtime then handles device configuration, potentially through CDI.

This distinction is essential: a valid CDI file does not automatically make GPUs schedulable in Kubernetes.

**Value of this subsection**

- Deploy a real GPU-enabled Kubernetes workload.
- Understand the complete device allocation and injection process.
- Verify that the application can use the allocated GPU.

#### Example: Deploying an NVIDIA GPU workload

Assume the following prerequisites are satisfied:

- NVIDIA GPU drivers are installed on the worker node.
- NVIDIA Container Toolkit is configured.
- The container runtime supports CDI.
- The NVIDIA device plugin is deployed and advertises GPU resources.
- The Kubernetes environment supports the device plugin's CDI integration.

Create a test Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nvidia-gpu-test
spec:
  restartPolicy: Never
  containers:
    - name: gpu-test
      image: nvidia/cuda:12.4.1-base-ubuntu22.04
      command: ["nvidia-smi"]
      resources:
        limits:
          nvidia.com/gpu: 1
```

Apply it:

```bash
kubectl apply -f gpu-test.yaml
```

Inspect its execution:

```bash
kubectl get pod nvidia-gpu-test
kubectl describe pod nvidia-gpu-test
kubectl logs nvidia-gpu-test
```

A successful execution should display the GPU information from inside the container.

The exact image and CUDA version must be compatible with the host driver. The example demonstrates the workload pattern; it is not a universal driver compatibility guarantee.

---

## 8. Beyond GPUs — Other Hardware Devices

### 8.1 FPGAs and hardware accelerators

Field Programmable Gate Arrays (FPGAs) are programmable hardware devices used in specialized computing environments.

They can accelerate workloads such as signal processing, encryption, data transformation, and low-latency computation.

An FPGA integration may require access to device nodes, vendor libraries, firmware-related resources, and configuration tools.

CDI can describe the container configuration required to expose the selected FPGA device.

**Value of this subsection**

- Understand how CDI applies beyond GPU environments.
- Identify the configuration requirements of specialized accelerators.
- Learn how vendor tooling can generate device-specific CDI specifications.

#### Example: Planning an FPGA-enabled container

Imagine a telecommunications company running packet-processing workloads on FPGA-equipped worker nodes.

A practical integration workflow is:

1. Install the FPGA vendor's host drivers.
2. Confirm that the operating system recognizes the FPGA.
3. Identify the device nodes and supporting libraries.
4. Obtain or generate a CDI specification using the vendor's supported tooling.
5. Verify that the container runtime can discover the specification.
6. Start a test container requesting the FPGA device.
7. Run a vendor-provided diagnostic utility inside the container.

The application should be tested only after the hardware and runtime integration have been validated.

### 8.2 High-performance networking devices

Specialized networking hardware can provide capabilities such as high throughput, low latency, hardware offload, and direct access to network interfaces.

Examples include InfiniBand adapters and specialized network interface cards.

These technologies often require integration between the host kernel, vendor drivers, network configuration, and Kubernetes networking components.

CDI may be used to expose device-related resources, while other Kubernetes components manage network attachment and workload configuration.

**Value of this subsection**

- Understand the relationship between hardware access and network configuration.
- Identify the role of device plugins and networking components.
- Avoid treating CDI as a replacement for Kubernetes networking.

#### Example: Planning an InfiniBand-enabled workload

Assume a research organization operates Kubernetes nodes with InfiniBand adapters.

A simplified investigation looks like this:

1. Confirm that the host detects the adapter.
2. Inspect the available interfaces:

   ```bash
   ibv_devices
   ```

3. Review the vendor driver and userspace library requirements.
4. Identify the Kubernetes networking integration being used.
5. Determine whether the device provider uses CDI for container device configuration.
6. Deploy a test workload using the documented network and device allocation method.
7. Validate connectivity and performance using the appropriate vendor or application tools.

CDI addresses device configuration where supported. It does not configure the entire InfiniBand network or replace a network device plugin or CNI integration.

### 8.3 Building a vendor-neutral device integration model

Enterprise platforms rarely use only one hardware technology.

A cluster may contain GPUs, accelerators, specialized network adapters, and other devices from different vendors.

Without consistent integration standards, each hardware type can introduce its own configuration and maintenance requirements.

CDI provides a common specification model that allows different vendors to describe their device configuration in a consistent way.

**Value of this subsection**

- Understand the benefits of vendor-neutral integration.
- Create consistent device onboarding standards.
- Reduce duplicated runtime-specific configuration.

#### Example: Establishing a device onboarding standard

A platform team wants to support three hardware categories:

- NVIDIA GPUs.
- FPGA accelerators.
- Specialized networking devices.

The team defines a common onboarding process:

1. Document the hardware and host driver requirements.
2. Identify the vendor's CDI support.
3. Define the device namespace and naming conventions.
4. Generate or maintain the CDI specification.
5. Configure the supported container runtimes.
6. Integrate the device with Kubernetes allocation mechanisms.
7. Test access from a workload.
8. Document security, monitoring, and upgrade requirements.

The result is a repeatable process that can be used whenever a new hardware provider joins the platform.

---

## 9. Dynamic Resource Allocation and CDI

### 9.1 Introduction to Kubernetes Dynamic Resource Allocation

Dynamic Resource Allocation (DRA) is a Kubernetes resource management mechanism designed for more flexible allocation of specialized resources.

Traditional device plugins advertise resources and allocate them through a relatively fixed model. DRA introduces resource claims, resource classes, and drivers that can express more advanced allocation requirements.

DRA is particularly useful when workloads need resource selection based on device attributes, sharing requirements, or more complex allocation policies.

DRA became stable in Kubernetes v1.35. Earlier releases introduced the feature and evolved its API and implementation.

**Value of this subsection**

- Understand why Kubernetes introduced DRA.
- Learn the purpose of ResourceClaims and ResourceClasses.
- Recognize the limitations of traditional device plugin allocation.

#### Example: Understanding a resource claim

Imagine an AI platform where a team needs a GPU with a specific memory capacity.

With a traditional device plugin, the workload might request a fixed resource count:

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

This requests one GPU but does not, by itself, express sophisticated device selection criteria.

With DRA, the platform can define resource classes and claims that describe the device requirements.

The conceptual workflow is:

1. A platform administrator defines an available device class.
2. A workload operator creates or references a resource claim.
3. A DRA driver evaluates available devices.
4. Kubernetes allocates a suitable device.
5. The driver configures the device for the workload, potentially using CDI.
6. The Pod runs with access to the allocated resource.

The exact manifests depend on the Kubernetes release and DRA driver implementation.

### 9.2 How DRA interacts with CDI

DRA and CDI solve different but complementary problems.

DRA manages resource discovery, selection, and allocation through Kubernetes APIs and drivers.

CDI describes how the selected device should be configured inside the container.

A DRA driver can use a CDI device name when attaching a device to a workload. The runtime then resolves that name and applies the corresponding CDI edits.

**Value of this subsection**

- Understand how Kubernetes allocation connects to runtime injection.
- Distinguish DRA responsibilities from CDI responsibilities.
- Learn how device drivers can use CDI as part of their integration.

#### Example: Tracing a DRA allocation

Consider a workload that requires a specialized accelerator.

1. The device driver publishes information about available devices.
2. Kubernetes makes the device information available through DRA resources.
3. The workload references a resource claim.
4. Kubernetes allocates a compatible device.
5. The driver configures the allocated device.
6. The driver supplies the relevant CDI device configuration.
7. The container runtime applies the CDI specification when creating the container.

If the resource cannot be allocated, investigate the DRA driver and resource claim.

If the resource is allocated but the runtime cannot resolve its CDI name, investigate the CDI specification and runtime configuration.

### 9.3 Choosing between device plugins and DRA

Device plugins remain useful for many hardware integrations. They provide a straightforward model for advertising and allocating extended resources.

DRA provides a richer resource management model, especially when resource selection, sharing, and allocation policies become more complex.

The correct choice depends on the Kubernetes version, device vendor support, workload requirements, and operational maturity of the platform.

**Value of this subsection**

- Compare the two resource allocation models.
- Select an approach based on actual workload requirements.
- Avoid introducing unnecessary complexity into simple hardware integrations.

#### Example: Selecting an allocation strategy

A company operates two types of workloads.

**Workload A:** A simple application needs one GPU.

A traditional device plugin may be sufficient:

1. The plugin advertises GPUs.
2. The Pod requests one GPU.
3. Kubernetes allocates the resource.
4. The runtime exposes the selected device.

**Workload B:** A machine-learning platform needs devices selected according to attributes and more advanced allocation policies.

DRA may be more appropriate:

1. The platform defines device classes.
2. Workloads create resource claims.
3. The DRA driver evaluates device properties.
4. Kubernetes allocates suitable resources.
5. The driver configures the devices, potentially through CDI.

The important design principle is to choose the simplest allocation model that satisfies the platform's requirements.

---

# Part IV — Operations, Security, and Troubleshooting

## 10. CDI Troubleshooting and Diagnostics

### 10.1 Diagnosing CDI specification problems

A CDI-enabled container runtime depends on valid and discoverable specification files.

Problems can arise when a specification is missing, malformed, outdated, or references resources that no longer exist.

For example, a driver upgrade or hardware configuration change may invalidate previously generated device information.

Administrators should begin by checking the specification itself before investigating higher-level Kubernetes components.

**Value of this subsection**

- Identify common specification errors.
- Understand CDI device resolution failures.
- Build a repeatable first-level diagnostic process.

#### Example: Troubleshooting a missing NVIDIA CDI device

Assume a container runtime reports that it cannot find:

```text
nvidia.com/gpu=0
```

Follow this workflow:

1. Check whether the specification exists:

   ```bash
   ls -l /etc/cdi/
   ```

2. Check whether the NVIDIA toolkit recognizes the device:

   ```bash
   nvidia-ctk cdi list
   ```

3. Inspect the specification:

   ```bash
   less /etc/cdi/nvidia.yaml
   ```

4. Verify the runtime's configured CDI directories.
5. Check file permissions.
6. Regenerate the specification if the hardware or driver configuration has changed.
7. Repeat the container-level test.

This approach separates specification discovery problems from hardware and Kubernetes allocation problems.

### 10.2 Troubleshooting Kubernetes and runtime integration

A CDI-enabled Kubernetes workload depends on several components working together.

A Pod may fail because the device plugin is unhealthy, the resource is unavailable, the kubelet cannot complete allocation, the runtime cannot resolve a CDI device, or the host hardware is not ready.

The most efficient troubleshooting method is to inspect the system layer by layer.

**Value of this subsection**

- Understand how to trace failures across Kubernetes components.
- Learn which logs and commands provide useful evidence.
- Avoid changing several configuration layers simultaneously.

#### Example: Investigating a GPU Pod that will not start

Assume a GPU workload is stuck in a startup failure.

Follow this sequence:

1. Inspect the Pod:

   ```bash
   kubectl describe pod <pod-name>
   ```

2. Review its events:

   ```bash
   kubectl get events --sort-by=.lastTimestamp
   ```

3. Check the device plugin:

   ```bash
   kubectl get pods -A
   ```

4. Inspect the plugin logs:

   ```bash
   kubectl logs -n <namespace> <device-plugin-pod>
   ```

5. Check node resource availability:

   ```bash
   kubectl describe node <worker-node>
   ```

6. Connect to the worker node and inspect the runtime:

   ```bash
   sudo journalctl -u containerd -n 100 --no-pager
   ```

7. Verify the CDI specification:

   ```bash
   nvidia-ctk cdi list
   ```

8. Test the same device with a standalone container runtime.

Use the evidence to determine whether the failure occurs during resource allocation, CDI resolution, or container startup.

### 10.3 Building a systematic troubleshooting workflow

Troubleshooting becomes more effective when engineers follow a consistent diagnostic process.

Instead of immediately changing configuration, collect evidence, identify the failing component, and test one hypothesis at a time.

A useful diagnostic model includes hardware, operating system, driver, CDI specification, container runtime, Kubernetes integration, and application layers.

**Value of this subsection**

- Develop structured problem-solving skills.
- Reduce unnecessary configuration changes.
- Produce repeatable incident reports and root-cause analysis.

#### Example: Creating a CDI incident report

Imagine a production workload fails after a worker-node driver upgrade.

Use the following workflow:

1. Record the affected node and workload.
2. Capture the Pod events and container state.
3. Verify host hardware and driver health.
4. Check whether the CDI specification was regenerated.
5. Verify that the runtime can discover the specification.
6. Test the device outside Kubernetes.
7. Compare the failing node with a healthy worker node.
8. Identify the root cause.
9. Apply the corrective action.
10. Document the prevention steps.

A useful incident report should contain:

- Symptoms.
- Impacted workloads and nodes.
- Relevant logs and command output.
- Root cause.
- Corrective action.
- Preventive action.

This turns an isolated troubleshooting exercise into reusable operational knowledge.

---

## 11. Security and Isolation

### 11.1 Understanding CDI security implications

CDI can introduce host resources into a container's environment. These resources may include device nodes, host filesystem mounts, and executable hooks.

Such configuration can increase the container's access to host resources.

A CDI specification should therefore be treated as privileged infrastructure configuration rather than ordinary application data.

The trustworthiness of the specification producer and the permissions of the container runtime are important security considerations.

**Value of this subsection**

- Understand the security impact of device exposure.
- Recognize why CDI specifications require controlled management.
- Identify potentially dangerous configuration changes.

#### Example: Reviewing a CDI specification for security risks

Assume a team receives a CDI specification from a third-party hardware provider.

Review it step by step:

1. Identify the specification's source.
2. Inspect the declared device nodes.
3. Review host paths referenced by mounts.
4. Examine environment variables.
5. Inspect configured hooks and their executable paths.
6. Check file ownership and permissions.
7. Validate the specification in a controlled environment.
8. Approve it through the organization's configuration management process.

Pay particular attention to host filesystem paths and hooks because they can introduce powerful host-level behavior.

### 11.2 Applying Kubernetes security controls

Kubernetes provides several mechanisms for controlling workload privileges.

These include Pod Security Standards, Linux capabilities, seccomp, SELinux, and AppArmor.

CDI does not replace these security mechanisms. A CDI device configuration must work within the security requirements of the container runtime and the host operating system.

Some hardware integrations require additional permissions or specific security settings. These should be narrowly scoped and documented.

**Value of this subsection**

- Understand how CDI interacts with container security.
- Apply least-privilege principles to hardware workloads.
- Avoid unnecessary privileged containers.

#### Example: Reviewing a GPU workload's security configuration

Consider a GPU-enabled Pod.

Start by inspecting the Pod's security settings:

```bash
kubectl get pod <pod-name> -o yaml
```

Review:

1. Whether the container runs as root.
2. Whether privileged mode is enabled.
3. Which Linux capabilities are added.
4. Whether a seccomp profile is applied.
5. Whether the host uses SELinux or AppArmor restrictions.
6. Whether the device integration requires additional permissions.

Then:

- Remove unnecessary privileges.
- Use the narrowest supported device access.
- Follow the hardware vendor's security guidance.
- Test the workload under the intended production security policy.

Do not disable SELinux, AppArmor, or other security controls globally simply to make a device integration work.

### 11.3 Multi-tenant hardware environments

In multi-tenant Kubernetes environments, several teams may share worker nodes and specialized hardware.

Device allocation must prevent conflicting resource assignments and unauthorized access.

Kubernetes resource management helps control which workloads receive devices. However, the security boundary also depends on the device driver, runtime, operating system, hardware isolation capabilities, and platform policy.

CDI itself does not provide tenant isolation.

**Value of this subsection**

- Understand the difference between device allocation and security isolation.
- Design safer shared-hardware environments.
- Identify the controls required for multi-tenant infrastructure.

#### Example: Sharing GPU infrastructure between teams

Imagine an organization operates a shared GPU cluster for development and machine-learning teams.

A practical governance workflow is:

1. Define which teams can request GPU resources.
2. Use namespaces and RBAC to control workload deployment.
3. Configure the supported device allocation mechanism.
4. Apply resource quotas where appropriate.
5. Restrict privileged workloads.
6. Review host device access and runtime configuration.
7. Monitor resource utilization and unusual access patterns.
8. Test whether the hardware supports the required isolation model.

For workloads requiring strong tenant isolation, evaluate hardware-supported partitioning and isolation features rather than relying solely on Kubernetes namespace boundaries.

---

## 12. CDI Lifecycle Management and Reliability

### 12.1 Managing CDI specification updates

CDI specifications describe the hardware and configuration available on a particular system.

Changes to drivers, devices, firmware, or device partitioning can make an existing specification outdated.

For this reason, specification generation should be part of the hardware lifecycle process.

Some vendor tools provide automatic refresh mechanisms, while other integrations require administrators or automation systems to regenerate specifications explicitly.

**Value of this subsection**

- Understand when CDI specifications need updating.
- Prevent stale device definitions.
- Integrate specification management into infrastructure maintenance.

#### Example: Updating CDI after a GPU driver upgrade

A worker node receives a new NVIDIA driver.

Follow this workflow:

1. Schedule the node for maintenance.
2. Drain workloads according to the cluster's maintenance policy.
3. Upgrade the GPU driver.
4. Verify the host GPU:

   ```bash
   nvidia-smi
   ```

5. Regenerate the CDI specification when required:

   ```bash
   sudo nvidia-ctk cdi generate \
     --output=/etc/cdi/nvidia.yaml
   ```

6. Verify the device list:

   ```bash
   nvidia-ctk cdi list
   ```

7. Test a container-level GPU request.
8. Return the node to service.
9. Validate a Kubernetes GPU workload.

If automatic specification refresh is used, verify that it completed successfully and that the resulting specification matches the current hardware configuration.

### 12.2 Node lifecycle and recovery

Worker nodes can experience reboots, driver failures, runtime restarts, and hardware changes.

CDI-enabled environments must recover consistently after these events.

The device plugin should detect kubelet restarts and re-register as required. The container runtime must be able to discover valid CDI specifications after its own restart.

A reliable node lifecycle process should verify all dependencies before returning the node to production.

**Value of this subsection**

- Understand recovery requirements after node and runtime restarts.
- Develop safe worker-node maintenance procedures.
- Reduce the risk of returning partially configured nodes to service.

#### Example: Recovering a worker node after reboot

Assume a GPU worker node has restarted.

Perform these checks:

1. Confirm that the node is ready:

   ```bash
   kubectl get nodes
   ```

2. Verify the GPU driver:

   ```bash
   nvidia-smi
   ```

3. Confirm that CDI devices are available:

   ```bash
   nvidia-ctk cdi list
   ```

4. Verify the container runtime:

   ```bash
   sudo systemctl status containerd
   ```

5. Check that the device plugin is running:

   ```bash
   kubectl get pods -A
   ```

6. Inspect node resource availability:

   ```bash
   kubectl describe node <worker-node>
   ```

7. Run a controlled test workload.

Only return the node to normal workload scheduling after the required hardware and runtime checks succeed.

### 12.3 Monitoring and operational visibility

Monitoring helps platform teams identify hardware and runtime problems before they affect large numbers of workloads.

A CDI-enabled environment should monitor more than Pod status. It should include hardware health, driver status, device plugin availability, resource utilization, and relevant runtime errors.

Prometheus and Grafana can provide useful visibility when the hardware provider exposes suitable metrics.

**Value of this subsection**

- Identify hardware failures and resource pressure early.
- Build operational dashboards.
- Connect hardware health with Kubernetes workload health.

#### Example: Monitoring a GPU-enabled worker node

A practical monitoring workflow might include:

1. Deploy the vendor-supported GPU metrics exporter.
2. Configure Prometheus to scrape its metrics.
3. Create Grafana dashboards for GPU utilization and memory.
4. Monitor device plugin availability.
5. Collect relevant container runtime and kubelet logs.
6. Define alerts for hardware failures and resource exhaustion.
7. Test the alerts by simulating an appropriate failure in a non-production environment.

Useful metrics may include GPU utilization, memory usage, temperature, power consumption, and device health.

The exact metrics depend on the hardware and exporter being used. CDI itself does not provide a monitoring system.

---

# Part V — Enterprise Architecture and Advanced Applications

## 13. Designing CDI for Enterprise Kubernetes

### 13.1 Planning a CDI-enabled cluster architecture

A production CDI environment requires more than a working specification file.

Platform engineers must consider hardware placement, Kubernetes compatibility, runtime support, driver management, security, and workload requirements.

A common enterprise design uses dedicated worker-node pools for different hardware categories.

For example, a cluster may contain general-purpose workers, GPU workers, and specialized networking workers.

**Value of this subsection**

- Translate CDI concepts into an enterprise architecture.
- Identify infrastructure and compatibility dependencies.
- Establish clear responsibilities for platform and application teams.

#### Example: Designing a GPU worker-node pool

A company wants to provide GPU resources to several application teams.

The architecture workflow is:

1. Identify GPU hardware and capacity requirements.
2. Select compatible server models and operating systems.
3. Define the supported Kubernetes and container runtime versions.
4. Install and maintain host drivers.
5. Configure CDI support on the runtime.
6. Deploy the device plugin or supported DRA driver.
7. Label and organize GPU worker nodes.
8. Define workload access policies.
9. Configure monitoring and alerting.
10. Document upgrade and recovery procedures.

This creates a repeatable platform capability rather than a collection of manually configured GPU servers.

### 13.2 Automation and configuration management

Manual configuration is difficult to maintain across large Kubernetes clusters.

Automation helps ensure that driver installation, runtime configuration, CDI specification generation, and validation are performed consistently.

Tools such as Ansible, Helm, and GitOps can support different parts of this process.

Ansible is useful for host-level configuration. Helm can package Kubernetes components. GitOps can manage the desired state of cluster resources.

**Value of this subsection**

- Reduce configuration drift.
- Make hardware onboarding repeatable.
- Integrate CDI into infrastructure-as-code practices.

#### Example: Automating CDI preparation with Ansible

A simplified Ansible task could create the CDI directory and generate the specification:

```yaml
- name: Ensure CDI directory exists
  ansible.builtin.file:
    path: /etc/cdi
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Generate NVIDIA CDI specification
  ansible.builtin.command:
    cmd: >
      nvidia-ctk cdi generate
      --output=/etc/cdi/nvidia.yaml
  changed_when: true
```

A production role should also:

1. Verify that the required GPU driver is installed.
2. Verify that `nvidia-ctk` is available.
3. Check the generated specification.
4. Validate the CDI device list.
5. Handle failures explicitly.
6. Record the toolkit and driver versions.
7. Integrate with the node maintenance process.

The example demonstrates the automation pattern. Production automation should use appropriate idempotency checks and avoid regenerating files unnecessarily.

### 13.3 Capacity planning and resource governance

Specialized hardware is often expensive and limited.

A platform team must understand the relationship between physical device capacity, Kubernetes allocation, workload demand, and actual utilization.

A GPU resource request does not automatically describe every performance or sharing characteristic of the hardware.

Capacity planning should therefore combine Kubernetes resource accounting with hardware-level monitoring.

**Value of this subsection**

- Improve hardware utilization.
- Establish fair resource allocation.
- Support informed infrastructure investment decisions.

#### Example: Planning GPU capacity

Assume a platform has eight worker nodes, each equipped with two GPUs.

The theoretical inventory is:

```text
8 nodes × 2 GPUs = 16 GPUs
```

The team should then:

1. Verify that all GPUs are healthy.
2. Identify hardware reserved for maintenance or system workloads.
3. Review actual workload demand.
4. Monitor GPU utilization and memory usage.
5. Identify workloads that hold GPUs without using them.
6. Define allocation policies for different teams.
7. Plan additional capacity based on observed demand.

The distinction between installed hardware and usable capacity is important. Failed devices, maintenance windows, and scheduling constraints can reduce the resources available to applications.

---

## 14. Advanced Use Cases and Integration Patterns

### 14.1 AI and machine-learning infrastructure

AI platforms frequently depend on specialized accelerators for training and inference.

Kubernetes provides workload orchestration, while device plugins or DRA drivers make the hardware available. CDI can provide the runtime configuration required to expose the selected accelerator.

The complete platform may also include model-serving frameworks, distributed training systems, persistent storage, and monitoring.

**Value of this subsection**

- Understand CDI's role in AI infrastructure.
- Connect hardware access with real application workloads.
- Design reusable GPU-enabled deployment patterns.

#### Example: Deploying an AI inference workload

Assume a platform team wants to deploy a GPU-enabled inference service.

The workflow is:

1. Prepare GPU worker nodes.
2. Validate drivers and CDI specifications.
3. Confirm that Kubernetes advertises GPU resources.
4. Build or select a compatible inference container image.
5. Create a Deployment that requests the required GPU resource.
6. Expose the service through an appropriate Kubernetes Service.
7. Monitor GPU utilization and application latency.
8. Scale the workload according to capacity and performance requirements.

A successful deployment must validate both hardware access and application behavior. A visible GPU does not automatically guarantee that the inference framework can use it correctly.

### 14.2 Specialized infrastructure and edge computing

Edge environments often operate with different hardware configurations, limited resources, and distributed operational constraints.

Some nodes may contain accelerators or specialized network devices, while others provide only general-purpose compute.

CDI can help standardize device configuration across compatible container runtimes, but the platform must still manage hardware discovery, allocation, connectivity, and lifecycle.

**Value of this subsection**

- Understand CDI in heterogeneous infrastructure.
- Identify the challenges of distributed hardware management.
- Design consistent deployment practices for edge nodes.

#### Example: Supporting hardware-enabled edge nodes

Imagine an industrial organization operating Kubernetes clusters at several remote sites.

Some nodes contain specialized accelerators used for image processing.

The platform engineering workflow is:

1. Define supported hardware profiles.
2. Standardize the operating system and driver versions.
3. Generate CDI specifications for each supported device configuration.
4. Configure the container runtime on each node.
5. Deploy the appropriate Kubernetes device integration.
6. Label nodes according to their hardware capabilities.
7. Deploy workloads to compatible nodes.
8. Monitor device health and connectivity.
9. Automate updates through a controlled maintenance process.

The key challenge is maintaining consistency across geographically distributed systems.

### 14.3 Extending CDI through vendor and platform integrations

CDI is designed to make device configuration more interoperable, but it does not remove the need for hardware-specific integration.

Vendors may provide tools that discover devices and generate CDI specifications. Kubernetes device plugins or DRA drivers then integrate those devices with Kubernetes resource management.

Platform teams can package these integrations using operators, Helm charts, or other automation systems.

**Value of this subsection**

- Understand the relationship between vendor tooling and Kubernetes operators.
- Learn how to integrate CDI into platform engineering workflows.
- Evaluate the trade-offs of custom integrations.

#### Example: Onboarding a new hardware vendor

A company wants to introduce a new accelerator into an existing Kubernetes platform.

Use this process:

1. Review the vendor's driver and runtime requirements.
2. Confirm whether the vendor supports CDI.
3. Identify how CDI specifications are generated and updated.
4. Review the device plugin or DRA driver.
5. Test the integration on a dedicated worker node.
6. Validate security and runtime compatibility.
7. Package the installation and configuration process.
8. Integrate monitoring and troubleshooting procedures.
9. Document supported versions.
10. Approve the integration for production use.

This approach reduces the risk of introducing hardware that works in a standalone test but cannot be maintained reliably at cluster scale.

---

## 15. Capstone Projects and Real-World Implementation

The final section combines the concepts from the previous chapters into practical implementation projects.

Each project introduces a larger part of the CDI architecture. Participants should document their configuration, validation results, and troubleshooting decisions.

### 15.1 Project 1 — Build a CDI-enabled container environment

The first project focuses on the container runtime.

Participants will configure CDI on a suitable Linux host, generate or inspect a device specification, and launch a container with access to a supported hardware device.

This project deliberately avoids Kubernetes so that runtime integration can be understood independently.

**Value of this subsection**

- Apply CDI fundamentals in a working environment.
- Understand specification generation and discovery.
- Validate runtime-level device injection.

#### Example: Building a standalone NVIDIA CDI environment

**Prerequisites**

- A Linux host with a supported NVIDIA GPU.
- A compatible NVIDIA driver.
- NVIDIA Container Toolkit.
- A CDI-capable container runtime.

**Workflow**

1. Verify the GPU:

   ```bash
   nvidia-smi
   ```

2. Verify the toolkit:

   ```bash
   nvidia-ctk --version
   ```

3. Generate a CDI specification:

   ```bash
   sudo nvidia-ctk cdi generate \
     --output=/etc/cdi/nvidia.yaml
   ```

4. List the available devices:

   ```bash
   nvidia-ctk cdi list
   ```

5. Launch a test container using the runtime's CDI device request syntax.

   For Podman:

   ```bash
   podman run --rm \
     --device nvidia.com/gpu=all \
     ubuntu:24.04 \
     nvidia-smi -L
   ```

6. Verify that the GPU is visible inside the container.
7. Record the runtime version and CDI configuration.
8. Document any issues and their resolution.

**Expected result:** A container can request and access an available GPU through CDI.

### 15.2 Project 2 — Integrate CDI into Kubernetes

The second project introduces Kubernetes resource management.

Participants will prepare a worker node, configure the container runtime, deploy a compatible device plugin, and run a workload that requests hardware resources.

This project demonstrates the distinction between Kubernetes allocation and CDI-based container configuration.

**Value of this subsection**

- Understand the complete Kubernetes-to-runtime integration.
- Deploy a hardware-enabled Pod.
- Troubleshoot problems across multiple infrastructure layers.

#### Example: Deploying a GPU-enabled Kubernetes workload

**Prerequisites**

- A working Kubernetes cluster.
- At least one suitable GPU worker node.
- Compatible host drivers and NVIDIA Container Toolkit.
- A CDI-enabled container runtime.
- A compatible NVIDIA device plugin.
- Kubernetes support for the required device plugin CDI integration.

**Workflow**

1. Verify the worker-node hardware:

   ```bash
   nvidia-smi
   ```

2. Verify CDI devices:

   ```bash
   nvidia-ctk cdi list
   ```

3. Verify the container runtime configuration.
4. Deploy the supported NVIDIA device plugin using its documented installation method.
5. Confirm that the node advertises GPU resources:

   ```bash
   kubectl describe node <worker-node>
   ```

6. Create a GPU workload:

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: gpu-validation
   spec:
     restartPolicy: Never
     containers:
       - name: gpu-test
         image: nvidia/cuda:12.4.1-base-ubuntu22.04
         command: ["nvidia-smi"]
         resources:
           limits:
             nvidia.com/gpu: 1
   ```

7. Apply the manifest:

   ```bash
   kubectl apply -f gpu-validation.yaml
   ```

8. Inspect the Pod:

   ```bash
   kubectl describe pod gpu-validation
   ```

9. Review the application output:

   ```bash
   kubectl logs gpu-validation
   ```

10. Confirm that the workload can access the allocated GPU.

**Expected result:** Kubernetes allocates a GPU to the Pod, and the container runtime makes the device available using the configured integration.

The exact behavior depends on the device plugin and runtime implementation. Confirm that the selected integration actually uses CDI rather than assuming that every GPU-enabled Pod uses CDI.

### 15.3 Project 3 — Design an enterprise CDI solution

The final project focuses on platform engineering.

Participants will design a repeatable solution for managing hardware-enabled workloads across multiple worker nodes.

The objective is not simply to make one GPU container work. It is to create an architecture that can be deployed, maintained, secured, monitored, and upgraded.

**Value of this subsection**

- Apply CDI concepts to enterprise infrastructure.
- Combine automation, Kubernetes integration, and operational practices.
- Produce an architecture and implementation plan suitable for review.

#### Example: Building an enterprise CDI platform

Assume an organization wants to support GPU and specialized accelerator workloads across several Kubernetes clusters.

**Workflow**

1. **Define requirements**
   - Identify hardware types and workload requirements.
   - Define supported Kubernetes and runtime versions.
   - Document vendor driver dependencies.

2. **Design worker-node architecture**
   - Define hardware-specific node pools.
   - Standardize operating system and driver versions.
   - Establish node maintenance procedures.

3. **Implement CDI**
   - Configure CDI support in the runtime.
   - Define specification directories.
   - Automate specification generation and validation.

4. **Integrate Kubernetes**
   - Deploy device plugins or DRA drivers.
   - Define resource allocation policies.
   - Validate device availability and workload scheduling.

5. **Automate configuration**
   - Use Ansible for host-level configuration.
   - Use Helm or operators for Kubernetes components.
   - Use GitOps for controlled deployment and configuration management.

6. **Implement security**
   - Review CDI specifications and host paths.
   - Apply least-privilege workload configurations.
   - Define tenant access policies.

7. **Implement observability**
   - Monitor hardware health.
   - Collect device plugin and runtime logs.
   - Create dashboards and alerts.

8. **Validate reliability**
   - Test node reboots.
   - Test driver and toolkit upgrades.
   - Test specification regeneration.
   - Verify recovery after runtime failures.

9. **Document the platform**
   - Create installation procedures.
   - Define troubleshooting workflows.
   - Maintain a compatibility matrix.
   - Document ownership and support responsibilities.

**Expected result:** A documented enterprise architecture with a repeatable deployment process, operational controls, and a validated hardware-enabled workload.

---

# Final Thoughts

The Container Device Interface is an important building block for modern container infrastructure. As Kubernetes environments increasingly support GPUs, accelerators, and specialized hardware, a standardized way to describe device configuration becomes more valuable.

The most important lesson is that CDI is only one part of a larger architecture.

Kubernetes manages workloads and resource allocation. Device plugins and DRA drivers integrate hardware with Kubernetes. Container runtimes create containers. CDI provides a standardized description of the device configuration required by those containers.

Understanding these responsibilities makes it easier to design reliable integrations and troubleshoot failures without confusing resource allocation with device injection.

A strong CDI implementation should be:

- **Consistent:** Device configuration follows documented standards.
- **Automated:** Specifications and runtime configuration are maintained through repeatable processes.
- **Secure:** Device access is controlled and reviewed.
- **Observable:** Hardware, runtime, and workload health are monitored.
- **Maintainable:** Driver, toolkit, runtime, and Kubernetes upgrades follow a tested lifecycle.
- **Scalable:** New hardware types and worker nodes can be integrated without reinventing the deployment process.

The goal is not merely to make a device visible inside a container. It is to build a reliable platform where specialized hardware becomes a manageable and well-governed part of the Kubernetes infrastructure.

---

# Further Reading and Official Documentation

The following resources should be treated as the primary technical references when implementing CDI. Always check the documentation for the exact versions deployed in your environment.

1. [CNCF Container Device Interface Specification](https://github.com/cncf-tags/container-device-interface/blob/main/SPEC.md) — The CDI specification, device naming model, and container edits.
2. [Kubernetes Device Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/) — Device discovery, registration, allocation, and CDI device support.
3. [Kubernetes Dynamic Resource Allocation](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/) — Resource claims, device classes, and advanced resource allocation.
4. [Kubernetes: Allocate Devices to Workloads with DRA](https://kubernetes.io/docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra/) — Practical DRA workflows.
5. [NVIDIA Container Toolkit — CDI Support](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html) — NVIDIA CDI generation, automatic refresh, and runtime integration.
6. [containerd CRI Configuration](https://containerd.io/docs/main/cri/config/) — Containerd runtime configuration and CDI specification directories.
7. [CNCF CDI Project](https://github.com/cncf-tags/container-device-interface) — CDI tooling, implementation details, and project development.

---

# Suggested Lab Environment

For a complete learning experience, prepare a Linux environment with the following components:

| Component | Purpose |
|---|---|
| Linux server | Host operating system |
| Kubernetes cluster | Workload orchestration |
| containerd or CRI-O | Container runtime |
| CDI-capable runtime configuration | CDI specification discovery and injection |
| NVIDIA GPU or another supported device | Hardware integration exercises |
| Vendor drivers and device tooling | Hardware discovery and configuration |
| Kubernetes device plugin or DRA driver | Resource discovery and allocation |
| `kubectl` | Kubernetes administration |
| Ansible | Host configuration automation |
| Helm | Kubernetes component deployment |
| Prometheus and Grafana | Monitoring and observability |

**Lab recommendation:** Begin with a standalone container runtime and a supported hardware device. Introduce Kubernetes only after CDI device discovery and runtime injection work independently. This makes the learning process easier and significantly simplifies troubleshooting.


