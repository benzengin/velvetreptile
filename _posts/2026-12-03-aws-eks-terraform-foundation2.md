---
layout: post
title: "Part 2: Kubernetes Workloads, IRSA & Persistent Storage on AWS EKS with Terraform"
date: 2026-12-03 09:00:00 +0100
categories: [AWS, Terraform, Kubernetes, DevOps]
tags: [aws, eks, terraform, kubernetes, irsa, ebs-csi, storage, iac]
description: "A technical reference and production guide covering Kubernetes workload deployment via YAML and Terraform, IAM Roles for Service Accounts (IRSA), and persistent block storage using the AWS EBS CSI Driver."
---

In **Part 1**, we built a production-aligned AWS EKS foundation with a 3-tier VPC, remote state locking, and managed private node groups. Once the cluster control plane and worker nodes are operational, the next challenge is deploying workloads securely and managing stateful data.

In **Part 2**, we focus on:
1. **Kubernetes Core Workload Abstractions** (`Deployment`, `Service`, `ConfigMap`, `Secret`)
2. **Managing Kubernetes Resources with Terraform** (Kubernetes & Helm Providers)
3. **IAM Roles for Service Accounts (IRSA)** — least-privilege AWS IAM permissions at the Pod level
4. **Persistent Storage with the AWS EBS CSI Driver** — dynamic provisioning, volume retention, resizing, and deploying a stateful MySQL workload

---

## 1. Kubernetes Core Abstractions & Workload Architecture

Before automating Kubernetes manifests with Terraform, it is essential to keep the relationship between core Kubernetes API objects clear:

```
+-------------------------------------------------------------------+
| Kubernetes Namespace (e.g., default / app-prod)                   |
|                                                                   |
|  +-----------------------+      +------------------------------+  |
|  | Service (ClusterIP /  | ---> | Deployment                   |  |
|  | LoadBalancer)         |      |  +------------------------+  |  |
|  +-----------------------+      |  | ReplicaSet             |  |  |
|                                 |  |  +------------------+  |  |  |
|  +-----------------------+      |  |  | Pod              |  |  |  |
|  | ServiceAccount        | <--- |  |  |  +------------+  |  |  |  |
|  | (Annotated with IAM   |      |  |  |  | Container  |  |  |  |  |
|  |  Role ARN via IRSA)   |      |  |  |  +------------+  |  |  |  |
|  +-----------------------+      |  |  +------------------+  |  |  |
|                                 |  +------------------------+  |  |
|  +-----------------------+      |             |                |  |
|  | PersistentVolumeClaim | <----+-------------+                |  |
|  | (PVC)                 |                                     |  |
|  +-----------------------+                                     |
+-------------------------------------------------------------------+
             |
             v
+-------------------------------------------------------------------+
| Cluster-Scoped Storage Layer                                      |
|  StorageClass (ebs-sc) ---> CSI Driver ---> AWS EBS Volume (gp3)  |
+-------------------------------------------------------------------+
```

### Quick Reference: Core Workload Resources

| Resource | API Group / Version | Purpose & Operational Behavior |
| :--- | :--- | :--- |
| **`Deployment`** | `apps/v1` | Manages stateless Pod replicas, rolling updates, and rollbacks via ReplicaSets. |
| **`Service`** | `v1` | Provides a stable virtual IP and DNS name (`<svc>.<ns>.svc.cluster.local`) across dynamic Pod IPs. |
| **`ServiceAccount`** | `v1` | Provides an identity for processes running inside a Pod to authenticate with the Kubernetes API and AWS IAM (via IRSA). |
| **`PersistentVolumeClaim`** | `v1` | Requests durable storage of a specific size and access mode (`ReadWriteOnce`) from a `StorageClass`. |
| **`StorageClass`** | `storage.k8s.io/v1` | Defines the provisioner (`ebs.csi.aws.com`), volume type (`gp3`), reclaim policy, and expansion behavior. |

---

## 2. Declarative YAML vs. Terraform Kubernetes Provider

In enterprise workflows, teams often combine **Terraform** (for infrastructure and cluster add-ons) with **Kubernetes YAML manifests / Helm** (for application workloads). However, Terraform's `kubernetes` provider allows you to manage foundational Kubernetes resources directly within your IaC state—eliminating manual `kubectl apply` steps during cluster bootstrap.

### Configuring the Terraform Kubernetes Provider

Never hardcode cluster certificates or tokens. Instead, retrieve cluster metadata dynamically via data sources and use `aws eks get-token` for short-lived authentication:

```hcl
data "aws_eks_cluster" "cluster" {
  name = var.cluster_name
}

data "aws_eks_cluster_auth" "cluster" {
  name = var.cluster_name
}

provider "kubernetes" {
  host                   = data.aws_eks_cluster.cluster.endpoint
  cluster_ca_certificate = base64decode(data.aws_eks_cluster.cluster.certificate_authority[0].data)
  token                  = data.aws_eks_cluster_auth.cluster.token
}

provider "helm" {
  kubernetes {
    host                   = data.aws_eks_cluster.cluster.endpoint
    cluster_ca_certificate = base64decode(data.aws_eks_cluster.cluster.certificate_authority[0].data)
    token                  = data.aws_eks_cluster_auth.cluster.token
  }
}
```

> **Production Caveat:** Avoid creating an EKS cluster and deploying `kubernetes_*` resources inside the **exact same Terraform root module** if possible. Splitting the **Cluster Foundation** (Layer 1) from **Cluster Add-Ons & Workloads** (Layer 2) via `terraform_remote_state` prevents provider initialization errors before the EKS API endpoint exists.

### Deploying a Deployment & Service in HCL

```hcl
resource "kubernetes_deployment_v1" "nginx_app" {
  metadata {
    name      = "web-frontend"
    namespace = "default"
    labels = {
      app = "web-frontend"
    }
  }

  spec {
    replicas = 2

    selector {
      match_labels = {
        app = "web-frontend"
      }
    }

    template {
      metadata {
        labels = {
          app = "web-frontend"
        }
      }

      spec {
        container {
          name  = "nginx"
          image = "nginx:1.27-alpine"

          port {
            container_port = 80
          }

          resources {
            requests = {
              cpu    = "100m"
              memory = "128Mi"
            }
            limits = {
              cpu    = "250m"
              memory = "256Mi"
            }
          }
        }
      }
    }
  }
}

resource "kubernetes_service_v1" "nginx_svc" {
  metadata {
    name      = "web-frontend-svc"
    namespace = "default"
  }

  spec {
    selector = {
      app = kubernetes_deployment_v1.nginx_app.metadata[0].labels.app
    }

    port {
      port        = 80
      target_port = 80
    }

    type = "ClusterIP"
  }
}
```

---

## 3. IAM Roles for Service Accounts (IRSA)

### Why Node-Level IAM Roles Are an Anti-Pattern

Without IRSA, Pods inherit permissions from the underlying EC2 worker node's IAM Instance Profile. If one Pod needs S3 write access and another needs EBS management, attaching both policies to the node role grants **every Pod on that node** excessive permissions—violating the Principle of Least Privilege.

### How IRSA Works Under the Hood

1. Every EKS cluster exposes an **OpenID Connect (OIDC) Identity Provider** URL.
2. You register this OIDC URL in AWS IAM (`aws_iam_openid_connect_provider`).
3. You create an IAM Role whose **Trust Policy** restricts `sts:AssumeRoleWithWebIdentity` to a specific Kubernetes `namespace` and `ServiceAccount` name.
4. You annotate the Kubernetes `ServiceAccount` with `eks.amazonaws.com/role-arn: <IAM_ROLE_ARN>`.
5. The EKS Pod Identity Webhook automatically mounts a projected OIDC JWT token into the Pod and injects `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE` environment variables, which the AWS SDK uses transparently.

### Step 1: Register the Cluster OIDC Provider (`irsa-oidc.tf`)

```hcl
data "tls_certificate" "eks_oidc" {
  url = data.aws_eks_cluster.cluster.identity[0].oidc[0].issuer
}

resource "aws_iam_openid_connect_provider" "eks" {
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = [data.tls_certificate.eks_oidc.certificates[0].sha1_fingerprint]
  url             = data.aws_eks_cluster.cluster.identity[0].oidc[0].issuer

  tags = {
    Name = "${var.cluster_name}-eks-oidc"
  }
}
```

### Step 2: Create a Scoped IAM Role for a Specific ServiceAccount

Below is the exact pattern used to grant the **AWS EBS CSI Controller** (`kube-system:ebs-csi-controller-sa`) permission to manage EBS volumes without touching node IAM roles:

```hcl
locals {
  oidc_provider_arn = aws_iam_openid_connect_provider.eks.arn
  oidc_provider_url = replace(aws_iam_openid_connect_provider.eks.url, "https://", "")
}

data "aws_iam_policy_document" "ebs_csi_assume_role" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [local.oidc_provider_arn]
    }

    condition {
      test     = "StringEquals"
      variable = "${local.oidc_provider_url}:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "${local.oidc_provider_url}:sub"
      values   = ["system:serviceaccount:kube-system:ebs-csi-controller-sa"]
    }
  }
}

resource "aws_iam_role" "ebs_csi_driver" {
  name               = "${var.cluster_name}-ebs-csi-driver-role"
  assume_role_policy = data.aws_iam_policy_document.ebs_csi_assume_role.json
}

resource "aws_iam_role_policy_attachment" "ebs_csi_policy" {
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy"
  role       = aws_iam_role.ebs_csi_driver.name
}
```

> **Architecture Note (IRSA vs. EKS Pod Identity):** AWS also offers **EKS Pod Identity** (`eks-pod-identity-agent`), which simplifies cross-cluster role reuse without per-cluster OIDC trust conditions. However, **IRSA** remains the universal standard across existing EKS clusters, Terraform community modules, and AWS certification exams.

---

## 4. Persistent Block Storage with the AWS EBS CSI Driver

Containers are ephemeral by design; when a Pod restarts or is rescheduled, local container filesystem changes are lost. For databases and stateful services, EKS relies on the **Container Storage Interface (CSI)** to dynamically provision **Amazon EBS** volumes.

### Self-Managed Helm Add-On vs. EKS Managed Add-On

There are two ways to install the AWS EBS CSI Driver:

| Approach | Provisioning Method | Best Use Case |
| :--- | :--- | :--- |
| **EKS Managed Add-On** (`aws_eks_addon`) | AWS manages lifecycle, version compatibility, and security patches directly via the EKS API. | **Recommended for production** clusters for simplified upgrades and AWS support alignment. |
| **Self-Managed via Helm** (`helm_release`) | Installed from `https://kubernetes-sigs.github.io/aws-ebs-csi-driver` with custom Helm values. | Useful when fine-grained chart customization or air-gapped Helm repositories are required. |

### Option A: EKS Managed Add-On (Recommended)

```hcl
resource "aws_eks_addon" "ebs_csi" {
  cluster_name             = var.cluster_name
  addon_name               = "aws-ebs-csi-driver"
  addon_version            = "v1.37.0-eksbuild.1" # Match compatible EKS version
  service_account_role_arn = aws_iam_role.ebs_csi_driver.arn

  resolve_conflicts_on_create = "OVERWRITE"
  resolve_conflicts_on_update = "PRESERVE"

  depends_on = [
    aws_iam_role_policy_attachment.ebs_csi_policy
  ]
}
```

### Option B: Self-Managed Helm Release

```hcl
resource "helm_release" "ebs_csi_driver" {
  name       = "aws-ebs-csi-driver"
  repository = "https://kubernetes-sigs.github.io/aws-ebs-csi-driver"
  chart      = "aws-ebs-csi-driver"
  namespace  = "kube-system"
  version    = "2.37.0"

  set {
    name  = "controller.serviceAccount.create"
    value = "true"
  }

  set {
    name  = "controller.serviceAccount.name"
    value = "ebs-csi-controller-sa"
  }

  set {
    name  = "controller.serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = aws_iam_role.ebs_csi_driver.arn
  }
}
```

---

## 5. Production StorageClass: `gp3`, Reclaim Policies & Volume Expansion

The default in-tree `gp2` StorageClass is legacy. In production, always define a custom `gp3` `StorageClass` with **`WaitForFirstConsumer`** binding, **`Retain`** reclaim policy for critical databases, and **`allow_volume_expansion = true`**.

```hcl
resource "kubernetes_storage_class_v1" "ebs_gp3_retain" {
  metadata {
    name = "ebs-gp3-retain"
    annotations = {
      "storageclass.kubernetes.io/is-default-class" = "true"
    }
  }

  storage_provisioner    = "ebs.csi.aws.com"
  reclaim_policy         = "Retain"
  volume_binding_mode    = "WaitForFirstConsumer"
  allow_volume_expansion = true

  parameters = {
    type      = "gp3"
    encrypted = "true"
    iops      = "3000"
    throughput = "125"
  }
}
```

### Why These Settings Matter in Production

1. **`volume_binding_mode = "WaitForFirstConsumer"`:** EBS volumes are **Availability Zone-bound**. If a volume is provisioned immediately (`Immediate`), it might be created in `eu-central-1a` while the Pod is scheduled in `eu-central-1b`, causing scheduling deadlocks. `WaitForFirstConsumer` delays EBS creation until the Pod is scheduled to a specific node/AZ.
2. **`reclaim_policy = "Retain"`:** With `Delete`, deleting a `PersistentVolumeClaim` permanently destroys the underlying AWS EBS volume and all data. `Retain` preserves the EBS volume even if the PVC or namespace is accidentally deleted.
3. **`allow_volume_expansion = true`:** Allows you to increase storage capacity live by editing `spec.resources.requests.storage` in the PVC without recreating the volume. (Note: AWS enforces a 6-hour cooldown between successive modifications on the same EBS volume.)

---

## 6. End-to-End Stateful Workload: MySQL with EBS Persistence in Terraform

To tie everything together, here is how a stateful **MySQL 8.0** database consumes a dynamic EBS volume via a `PersistentVolumeClaim` and exposes itself internally via a `ClusterIP` Service:

```hcl
resource "kubernetes_secret_v1" "mysql_credentials" {
  metadata {
    name      = "mysql-db-secret"
    namespace = "default"
  }

  data = {
    MYSQL_ROOT_PASSWORD = var.mysql_root_password
    MYSQL_DATABASE      = "usermgmt"
  }

  type = "Opaque"
}

resource "kubernetes_persistent_volume_claim_v1" "mysql_pvc" {
  metadata {
    name      = "mysql-ebs-pvc"
    namespace = "default"
  }

  spec {
    access_modes       = ["ReadWriteOnce"]
    storage_class_name = kubernetes_storage_class_v1.ebs_gp3_retain.metadata[0].name

    resources {
      requests = {
        storage = "20Gi"
      }
    }
  }
}

resource "kubernetes_deployment_v1" "mysql" {
  metadata {
    name      = "mysql"
    namespace = "default"
  }

  spec {
    replicas = 1

    selector {
      match_labels = {
        app = "mysql"
      }
    }

    strategy {
      type = "Recreate" # Mandatory for ReadWriteOnce EBS volumes to prevent multi-attach conflicts
    }

    template {
      metadata {
        labels = {
          app = "mysql"
        }
      }

      spec {
        container {
          name  = "mysql"
          image = "mysql:8.0"

          env_from {
            secret_ref {
              name = kubernetes_secret_v1.mysql_credentials.metadata[0].name
            }
          }

          port {
            container_port = 3306
          }

          volume_mount {
            name       = "mysql-persistent-storage"
            mount_path = "/var/lib/mysql"
          }
        }

        volume {
          name = "mysql-persistent-storage"
          persistent_volume_claim {
            claim_name = kubernetes_persistent_volume_claim_v1.mysql_pvc.metadata[0].name
          }
        }
      }
    }
  }
}

resource "kubernetes_service_v1" "mysql_svc" {
  metadata {
    name      = "mysql"
    namespace = "default"
  }

  spec {
    selector = {
      app = "mysql"
    }

    port {
      port        = 3306
      target_port = 3306
    }

    type = "ClusterIP"
  }
}
```

> **Critical Deployment Strategy Note:** Notice `strategy { type = "Recreate" }`. Because an EBS volume is `ReadWriteOnce` (attachable to only one EC2 node at a time), a default `RollingUpdate` would spin up a new Pod before terminating the old one—resulting in a `Multi-Attach error for volume` if scheduled onto another node.

---

## 7. Verification & Troubleshooting Commands

```bash
# 1. Verify OIDC provider and EBS CSI controller pods
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver

# 2. Check StorageClass, PVC, and dynamically provisioned PV
kubectl get sc
kubectl get pvc,pv

# 3. Inspect EBS volume details in AWS CLI
aws ec2 describe-volumes \
  --filters "Name=tag:kubernetes.io/created-for/pvc/name,Values=mysql-ebs-pvc" \
  --query "Volumes[*].[VolumeId,Size,VolumeType,AvailabilityZone,State]" \
  --output table

# 4. Test live PVC expansion (edit storage from 20Gi to 30Gi)
kubectl patch pvc mysql-ebs-pvc -p '{"spec":{"resources":{"requests":{"storage":"30Gi"}}}}'
```

---

## Summary & Next Steps

In **Part 2**, we moved beyond infrastructure provisioning into workload orchestration, Pod-level AWS security via **IRSA**, and durable block storage with the **AWS EBS CSI Driver**—including critical production safeguards like `WaitForFirstConsumer`, `Retain` policies, `gp3` performance tuning, and `Recreate` rollout strategies for single-attach volumes.

In **Part 3**, we will cover **EKS Identity & Access Management (IAM Users, Roles, Groups, `aws-auth` / EKS Access Entries, and Kubernetes RBAC)** alongside **Production Traffic Routing with the AWS Load Balancer Controller, Ingress, TLS, and ExternalDNS**.