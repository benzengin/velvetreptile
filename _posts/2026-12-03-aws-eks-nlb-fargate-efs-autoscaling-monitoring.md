---
layout: post
title: "Part 4: Advanced AWS EKS Operations — Network Load Balancers, Fargate, Shared EFS, Autoscaling & Observability"
date: 2026-12-03 09:15:00 +0100
categories: [AWS, Terraform, Kubernetes, DevOps]
tags: [aws, eks, nlb, fargate, efs, autoscaling, hpa, vpa, monitoring, terraform]
description: "The final part of our production AWS EKS series covering Layer-4 Network Load Balancers with TLS, serverless compute with AWS Fargate, shared POSIX storage via EFS CSI, multi-tier autoscaling (Cluster Autoscaler, HPA, VPA), and CloudWatch Container Insights."
---

Across **Parts 1 through 3**, we engineered a multi-tier VPC, provisioned an Amazon EKS cluster with managed private node groups, secured workload and user identities via IRSA and EKS Access Entries, configured persistent block storage with EBS CSI, and exposed HTTP/HTTPS applications via Application Load Balancers and ExternalDNS.

In **Part 4 (Final Part)**, we complete our production blueprint by covering five advanced operational capabilities required in enterprise EKS environments:

1. **Layer-4 Traffic Routing with AWS Network Load Balancers (NLB)** — TCP/UDP pass-through, TLS termination at the NLB, internal NLBs, and ExternalDNS integration.
2. **Serverless Kubernetes with AWS Fargate** — Fargate Profiles, mixed EC2 + Fargate workloads, and Fargate-only EKS clusters.
3. **Shared Elastic File Storage with the AWS EFS CSI Driver** — Static and dynamic `ReadWriteMany` provisioning, including EFS mounts for Fargate pods.
4. **Three-Dimensional Kubernetes Autoscaling** — Cluster Autoscaler (CA), Horizontal Pod Autoscaler (HPA), and Vertical Pod Autoscaler (VPA).
5. **Production Monitoring & Logging** — Metrics Server, CloudWatch Container Insights, and Fluent Bit log aggregation via Terraform.

---

## 1. Layer-4 Traffic Routing with AWS Network Load Balancers (NLB)

While Application Load Balancers (ALBs) operate at Layer 7 (HTTP/HTTPS), **Network Load Balancers (NLBs)** operate at **Layer 4 (TCP/UDP/TLS)**—delivering ultra-low latency, static IP addresses (Elastic IPs), source IP preservation, and support for non-HTTP protocols (gRPC, MQTT, custom TCP databases/brokers).

With the **AWS Load Balancer Controller** installed (from Part 3), you provision an NLB directly from a Kubernetes `Service` of `type: LoadBalancer` using `service.beta.kubernetes.io/aws-load-balancer-*` annotations.

### Essential NLB Service Annotations Reference

| Annotation | Purpose & Behavior |
| :--- | :--- |
| `service.beta.kubernetes.io/aws-load-balancer-type: external` | Delegates NLB provisioning to the AWS Load Balancer Controller instead of the legacy in-tree controller. |
| `service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip` | Routes traffic directly to Pod IPs (mandatory for Fargate and recommended for EC2 with VPC CNI). |
| `service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing` | Creates a public NLB in public subnets. Set to `internal` for private VPC-only NLBs. |
| `service.beta.kubernetes.io/aws-load-balancer-ssl-cert` | Attaches an ACM certificate ARN for TLS termination directly on the NLB. |
| `service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "443"` | Specifies which listener ports perform TLS termination before forwarding decrypted TCP traffic to Pods. |
| `external-dns.alpha.kubernetes.io/hostname` | Instructs ExternalDNS to create a Route 53 ALIAS record pointing to the NLB DNS name. |

### Public NLB with TLS Termination & ExternalDNS (`nlb-service.tf`)

```hcl
resource "kubernetes_service_v1" "nlb_tls_service" {
  metadata {
    name      = "grpc-gateway-nlb"
    namespace = "default"

    annotations = {
      "service.beta.kubernetes.io/aws-load-balancer-type"            = "external"
      "service.beta.kubernetes.io/aws-load-balancer-nlb-target-type" = "ip"
      "service.beta.kubernetes.io/aws-load-balancer-scheme"          = "internet-facing"
      "service.beta.kubernetes.io/aws-load-balancer-ssl-cert"        = var.acm_certificate_arn
      "service.beta.kubernetes.io/aws-load-balancer-ssl-ports"       = "443"
      "external-dns.alpha.kubernetes.io/hostname"                    = "nlb.cloud-platform.example.com"
    }
  }

  spec {
    type = "LoadBalancer"

    selector = {
      app = "grpc-gateway"
    }

    port {
      name        = "https"
      port        = 443
      target_port = 8080
      protocol    = "TCP"
    }
  }
}
```

> **Internal NLB Pattern:** To expose a TCP service exclusively to internal VPC consumers (or peered VPCs via Transit Gateway), simply switch `aws-load-balancer-scheme` to `"internal"`. Ensure your private subnets carry the `kubernetes.io/role/internal-elb = "1"` tag covered in Part 1.

---

## 2. Serverless Compute with AWS Fargate

**AWS Fargate** removes the operational overhead of provisioning, patching, and scaling EC2 worker nodes. Each Fargate Pod runs inside its own isolated micro-VM boundary with right-sized vCPU and memory.

### How EKS Fargate Profiles Work

An **EKS Fargate Profile** defines which Pods run on Fargate based on **Namespace** and optional **Kubernetes Labels**:

```
+-------------------------------------------------------------------------+
| Amazon EKS Control Plane                                                |
|                                                                         |
|  Pod Scheduled ---> Matches Fargate Profile (Namespace + Labels)?       |
|                       |                                 |               |
|                      YES                               NO               |
|                       v                                 v               |
|        +-----------------------------+   +---------------------------+  |
|        | AWS Fargate Micro-VM        |   | EC2 Managed Node Group    |  |
|        | - Isolated Pod Execution    |   | - Shared EC2 Instance     |  |
|        | - Private Subnets Only      |   | - DaemonSets Supported    |  |
|        | - No DaemonSets / EBS       |   | - EBS + EFS Supported     |  |
|        +-----------------------------+   +---------------------------+  |
+-------------------------------------------------------------------------+
```

### Key Architectural Constraints of EKS on Fargate

1. **Private Subnets Only:** Fargate Pods cannot be scheduled into public subnets; they require private subnets with outbound NAT Gateway (or VPC Endpoint) connectivity.
2. **No DaemonSets or Privileged Containers:** Node-level agents (such as `kube-proxy` DaemonSets or host-network Fluent Bit DaemonSets) do not run on Fargate. Fargate uses built-in logging routers instead.
3. **Storage Support:** Fargate **does not support Amazon EBS** (`ReadWriteOnce` block devices), but **fully supports Amazon EFS** (`ReadWriteMany` shared file systems).
4. **Load Balancer Target Type:** All ALBs and NLBs routing to Fargate Pods **must** use `target-type: ip`.

### Provisioning a Fargate Profile in Terraform (`eks-fargate.tf`)

```hcl
resource "aws_iam_role" "eks_fargate_pod_execution" {
  name = "${var.cluster_name}-fargate-pod-execution-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Service = "eks-fargate-pods.amazonaws.com"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "fargate_pod_execution" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSFargatePodExecutionRolePolicy"
  role       = aws_iam_role.eks_fargate_pod_execution.name
}

resource "aws_eks_fargate_profile" "serverless_apps" {
  cluster_name           = var.cluster_name
  fargate_profile_name = "fp-serverless-apps"
  pod_execution_role_arn = aws_iam_role.eks_fargate_pod_execution.arn
  subnet_ids             = var.private_subnet_ids

  selector {
    namespace = "serverless-apps"
    labels = {
      compute-type = "fargate"
    }
  }

  depends_on = [
    aws_iam_role_policy_attachment.fargate_pod_execution
  ]
}
```

### Building a Fargate-Only EKS Cluster

If you omit EC2 Managed Node Groups entirely (`Fargate-Only Cluster`), `CoreDNS` pods in `kube-system` will remain `Pending` until you:
1. Create a Fargate Profile matching `namespace = "kube-system"`.
2. Patch the `coredns` Deployment to remove the `eks.amazonaws.com/compute-type: ec2` annotation so the Fargate scheduler picks it up:

```bash
kubectl patch deployment coredns -n kube-system \
  --type json \
  -p='[{"op": "remove", "path": "/spec/template/metadata/annotations/eks.amazonaws.com~1compute-type"}]'
```

---

## 3. Shared Storage with the AWS EFS CSI Driver

Unlike Amazon EBS (which is locked to a single Availability Zone and single EC2 node via `ReadWriteOnce`), **Amazon Elastic File System (EFS)** provides a serverless, multi-AZ, POSIX-compliant NFS file system supporting **`ReadWriteMany` (RWX)** across multiple Pods simultaneously—and works seamlessly with both **EC2 nodes and AWS Fargate**.

### Step 1: EFS File System, Mount Targets & Security Group (`efs.tf`)

```hcl
resource "aws_security_group" "efs" {
  name        = "${var.cluster_name}-efs-sg"
  description = "Allow NFS (TCP 2049) from EKS VPC CIDR"
  vpc_id      = var.vpc_id

  ingress {
    description = "NFS from VPC"
    from_port   = 2049
    to_port     = 2049
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr_block]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_efs_file_system" "eks_shared" {
  creation_token = "${var.cluster_name}-efs"
  encrypted      = true

  lifecycle_policy {
    transition_to_ia = "AFTER_30_DAYS"
  }

  tags = {
    Name = "${var.cluster_name}-shared-efs"
  }
}

resource "aws_efs_mount_target" "eks_private" {
  for_each = toset(var.private_subnet_ids)

  file_system_id  = aws_efs_file_system.eks_shared.id
  subnet_id       = each.value
  security_groups = [aws_security_group.efs.id]
}
```

### Step 2: Install EFS CSI Driver via IRSA & Helm (`efs-csi.tf`)

```hcl
# Attach AmazonEFSCSIDriverPolicy to an IRSA role bound to kube-system:efs-csi-controller-sa
resource "helm_release" "aws_efs_csi_driver" {
  name       = "aws-efs-csi-driver"
  repository = "https://kubernetes-sigs.github.io/aws-efs-csi-driver/"
  chart      = "aws-efs-csi-driver"
  namespace  = "kube-system"
  version    = "3.1.0"

  set {
    name  = "controller.serviceAccount.create"
    value = "true"
  }

  set {
    name  = "controller.serviceAccount.name"
    value = "efs-csi-controller-sa"
  }

  set {
    name  = "controller.serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = aws_iam_role.efs_csi_driver.arn
  }
}
```

### Static vs. Dynamic EFS Provisioning

| Mode | Mechanism | Best Use Case |
| :--- | :--- | :--- |
| **Static Provisioning** | Pre-create an `aws_efs_access_point`, define a `PersistentVolume` (`volumeHandle: <fs-id>::<access-point-id>`), and bind a `PersistentVolumeClaim` to it. | Mounting existing shared datasets, CMS media directories, or pre-populated configuration trees across Fargate or EC2 Pods. |
| **Dynamic Provisioning** | Define a `StorageClass` with `provisioner: efs.csi.aws.com` and `provisioningMode: efs-ap`. Creating a `PVC` automatically provisions an isolated EFS Access Point per claim. | Self-service multi-tenant applications requiring automatic directory and UID/GID isolation per PVC. |

```hcl
resource "kubernetes_storage_class_v1" "efs_dynamic" {
  metadata {
    name = "efs-sc-dynamic"
  }

  storage_provisioner = "efs.csi.aws.com"

  parameters = {
    provisioningMode = "efs-ap"
    fileSystemId     = aws_efs_file_system.eks_shared.id
    directoryPerms   = "700"
    basePath         = "/dynamic_provisioning"
  }

  depends_on = [helm_release.aws_efs_csi_driver]
}
```

---

## 4. Three-Dimensional Kubernetes Autoscaling

A resilient production cluster scales dynamically across three distinct dimensions:

| Autoscaler | Scaling Axis | Trigger Signal | Infrastructure Impact |
| :--- | :--- | :--- | :--- |
| **Horizontal Pod Autoscaler (HPA)** | **Pod Count** (Replicas out/in) | CPU/Memory utilization (via Metrics Server) or custom metrics (KEDA/Prometheus). | Adjusts `Deployment` / `StatefulSet` `spec.replicas`. |
| **Vertical Pod Autoscaler (VPA)** | **Pod Size** (CPU & Memory requests/limits) | Historical container resource usage telemetry. | Recommends or updates container `resources.requests`. |
| **Cluster Autoscaler (CA)** | **EC2 Node Count** (Nodes out/in) | `Pending` Pods that cannot be scheduled due to insufficient cluster CPU/RAM. | Scales AWS EC2 Auto Scaling Groups (`min_size` to `max_size`). |

### Step 1: Install Kubernetes Metrics Server (Required for HPA & VPA)

```hcl
resource "helm_release" "metrics_server" {
  name       = "metrics-server"
  repository = "https://kubernetes-sigs.github.io/metrics-server/"
  chart      = "metrics-server"
  namespace  = "kube-system"
  version    = "3.12.2"
}
```

### Step 2: Horizontal Pod Autoscaler (`hpa.tf`)

```hcl
resource "kubernetes_horizontal_pod_autoscaler_v2" "web_app_hpa" {
  metadata {
    name      = "web-frontend-hpa"
    namespace = "default"
  }

  spec {
    scale_target_ref {
      api_version = "apps/v1"
      kind        = "Deployment"
      name        = "web-frontend"
    }

    min_replicas = 2
    max_replicas = 10

    metric {
      type = "Resource"
      resource {
        name = "cpu"
        target {
          type                = "Utilization"
          average_utilization = 70
        }
      }
    }
  }

  depends_on = [helm_release.metrics_server]
}
```

### Step 3: Cluster Autoscaler with IRSA & Helm (`cluster-autoscaler.tf`)

```hcl
data "aws_iam_policy_document" "cluster_autoscaler" {
  statement {
    effect = "Allow"
    actions = [
      "autoscaling:DescribeAutoScalingGroups",
      "autoscaling:DescribeAutoScalingInstances",
      "autoscaling:DescribeLaunchConfigurations",
      "autoscaling:DescribeScalingActivities",
      "autoscaling:DescribeTags",
      "ec2:DescribeImages",
      "ec2:DescribeInstanceTypes",
      "ec2:DescribeLaunchTemplateVersions",
      "ec2:GetInstanceTypesFromInstanceRequirements",
      "eks:DescribeNodegroup"
    ]
    resources = ["*"]
  }

  statement {
    effect = "Allow"
    actions = [
      "autoscaling:SetDesiredCapacity",
      "autoscaling:TerminateInstanceInAutoScalingGroup"
    ]
    resources = ["*"]
    condition {
      test     = "StringEquals"
      variable = "aws:ResourceTag/k8s.io/cluster-autoscaler/${var.cluster_name}"
      values   = ["owned"]
    }
  }
}

resource "helm_release" "cluster_autoscaler" {
  name       = "cluster-autoscaler"
  repository = "https://kubernetes.github.io/autoscaler"
  chart      = "cluster-autoscaler"
  namespace  = "kube-system"
  version    = "9.43.2"

  set {
    name  = "autoDiscovery.clusterName"
    value = var.cluster_name
  }

  set {
    name  = "awsRegion"
    value = var.aws_region
  }

  set {
    name  = "rbac.serviceAccount.name"
    value = "cluster-autoscaler"
  }

  set {
    name  = "rbac.serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = aws_iam_role.cluster_autoscaler.arn
  }

  set {
    name  = "extraArgs.balance-similar-node-groups"
    value = "true"
  }

  set {
    name  = "extraArgs.skip-nodes-with-system-pods"
    value = "false"
  }
}
```

> **Production Warning (HPA + VPA Interaction):** Never configure both **HPA** and **VPA** in `Auto` update mode on the **same metric** (e.g., CPU) for the same Deployment—they will fight each other by simultaneously scaling replicas out and resizing pod requests. Use VPA in `Off` (recommendation-only) mode alongside HPA, or restrict VPA to memory while HPA scales on CPU.

---

## 5. Production Observability: Monitoring & Logging

Enterprise EKS operations require visibility across three telemetry layers:
1. **Control Plane Logs** (`api`, `audit`, `authenticator`, `controllerManager`, `scheduler`) — enabled directly on `aws_eks_cluster` (Part 1) and delivered to CloudWatch Log Group `/aws/eks/<cluster-name>/cluster`.
2. **Infrastructure & Container Metrics** — collected via **Amazon CloudWatch Container Insights** (`amazon-cloudwatch-observability` EKS Add-On) or Prometheus/Grafana.
3. **Application & Node Logs** — shipped via **Fluent Bit** to CloudWatch Logs (`/aws/containerinsights/<cluster-name>/application`).

### Enabling CloudWatch Observability Add-On via Terraform (`observability.tf`)

```hcl
resource "aws_iam_role_policy_attachment" "cloudwatch_agent" {
  policy_arn = "arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy"
  role       = var.eks_node_role_name
}

resource "aws_iam_role_policy_attachment" "aws_xray" {
  policy_arn = "arn:aws:iam::aws:policy/AWSXrayWriteOnlyAccess"
  role       = var.eks_node_role_name
}

resource "aws_eks_addon" "cloudwatch_observability" {
  cluster_name  = var.cluster_name
  addon_name    = "amazon-cloudwatch-observability"
  addon_version = "v2.5.0-eksbuild.1"

  resolve_conflicts_on_create = "OVERWRITE"
  resolve_conflicts_on_update = "PRESERVE"
}
```

### Operational Verification Commands

```bash
# 1. Inspect real-time node and pod CPU/memory metrics via Metrics Server
kubectl top nodes
kubectl top pods -A

# 2. Check HPA scaling status and target utilization
kubectl get hpa -A

# 3. Monitor Cluster Autoscaler scaling decisions in real time
kubectl logs -n kube-system deployment/cluster-autoscaler -f

# 4. Verify Fargate profile pods and EFS CSI mounts
kubectl get pods -n serverless-apps -o wide
kubectl get pvc,pv
```

---

## Series Conclusion & Architecture Recap

Across this 4-part series, we built a complete, reproducible **Production AWS EKS Reference Architecture** with Terraform:

* **Part 1:** Deterministic HCL workflows, S3 + DynamoDB remote state locking, 3-tier VPC segmentation with EKS discovery tags, bastion security, and private managed node groups.
* **Part 2:** Kubernetes workload orchestration via Terraform, least-privilege Pod authentication with **IRSA**, and resilient block storage using the **AWS EBS CSI Driver** (`gp3`, `Retain`, `WaitForFirstConsumer`).
* **Part 3:** Multi-persona access control (**IAM Groups, Assumable Roles, EKS Access Entries, and Kubernetes RBAC**) alongside Layer-7 ingress routing with the **AWS Load Balancer Controller, ACM TLS, IngressGroups, and ExternalDNS**.
* **Part 4:** Layer-4 **Network Load Balancers**, serverless compute with **AWS Fargate**, multi-AZ shared storage via **AWS EFS CSI**, three-tier autoscaling (**CA, HPA, VPA**), and **CloudWatch Container Insights**.

Together, these patterns represent the core architectural building blocks expected in modern enterprise Kubernetes and Cloud Engineering roles.