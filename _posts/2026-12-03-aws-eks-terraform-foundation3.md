---
layout: post
title: "Part 3: EKS Access Control (IAM & RBAC) and Production Ingress with ALB, TLS & ExternalDNS"
date: 2026-12-03 08:00:00 +0100
categories: [AWS, Terraform, Kubernetes, DevOps]
tags: [aws, eks, iam, rbac, alb, ingress, external-dns, tls, terraform]
description: "A comprehensive architectural guide and technical reference for securing Amazon EKS access using IAM Roles, Groups, EKS Access Entries, and Kubernetes RBAC, followed by production Layer-7 traffic routing with the AWS Load Balancer Controller, ACM TLS, and ExternalDNS."
---

In **Part 1** and **Part 2**, we provisioned an isolated 3-tier VPC, an Amazon EKS cluster, Pod-level IAM authentication via IRSA, and durable block storage with the EBS CSI driver. However, two critical enterprise requirements remain before exposing applications to end users:

1. **Multi-Persona Access Governance:** How platform administrators, developers, and security auditors authenticate via AWS IAM and receive least-privilege authorization inside Kubernetes.
2. **Production Layer-7 Ingress & DNS Automation:** How external and internal HTTP/HTTPS traffic reaches Kubernetes services securely via **AWS Application Load Balancers (ALBs)**, automated **ACM TLS certificates**, and **Route 53 DNS records**.

This guide covers both domains in depth with reproducible Terraform patterns and troubleshooting commands.

---

## 1. EKS Authentication & Authorization Architecture

Amazon EKS separates **Authentication** (*"Who are you?"* — handled by AWS IAM) from **Authorization** (*"What can you do inside the cluster?"* — handled by Kubernetes RBAC or EKS Access Policies).

```
+-----------------------------------------------------------------------------+
| AWS IAM Layer (Authentication)                                              |
|                                                                             |
|  IAM User ---> Assumes IAM Role (Admin / Developer / ReadOnly)              |
|                  |  (Enforced via IAM Group & STS AssumeRole)               |
+------------------|----------------------------------------------------------+
                   |  aws eks get-token (Bearer Token)
                   v
+-----------------------------------------------------------------------------+
| Amazon EKS Control Plane (Identity Mapping)                                 |
|                                                                             |
|  Option A (Modern): EKS Access Entries (aws_eks_access_entry)               |
|  Option B (Legacy): kube-system/aws-auth ConfigMap                          |
|                  |  Maps IAM Role ARN ---> Kubernetes Username & Groups     |
+------------------|----------------------------------------------------------+
                   |
                   v
+-----------------------------------------------------------------------------+
| Kubernetes RBAC Layer (Authorization)                                       |
|                                                                             |
|  - Cluster-Wide: ClusterRole + ClusterRoleBinding (e.g., ReadOnly / Admin)  |
|  - Namespace-Scoped: Role + RoleBinding (e.g., Developer in 'app-dev')      |
+-----------------------------------------------------------------------------+
```

### IAM Users vs. IAM Roles & Groups (Enterprise Best Practice)

While you can map an individual IAM User directly to EKS (`eks-admin` basic user), enterprise AWS environments rely on **IAM Groups + Assumable IAM Roles**:

* **No long-lived access keys for cluster access:** Users authenticate to AWS and call `sts:AssumeRole` to obtain temporary credentials.
* **Centralized onboarding/offboarding:** Adding or removing a user from an IAM Group immediately grants or revokes their ability to assume the corresponding EKS role without modifying Kubernetes manifests.
* **Clean audit trails:** AWS CloudTrail records every `AssumeRole` session with the originating IAM user identity.

---

## 2. Implementing IAM Roles, Groups & EKS Access Entries in Terraform

> **Important Evolution (`aws-auth` vs. EKS Access Entries):** Historically, mapping IAM identities to Kubernetes groups required editing the `aws-auth` ConfigMap inside `kube-system`—a fragile approach where a syntax error could lock out cluster administrators. Modern EKS clusters (`authentication_mode = "API_AND_CONFIG_MAP"` or `"API"`) support **EKS Access Entries**, allowing pure AWS API and Terraform management without touching in-cluster ConfigMaps.

### Step 1: Provision IAM Roles & Groups (`iam-eks-access.tf`)

Below is a production pattern defining three distinct personas: **EKS Admins**, **Read-Only Auditors**, and **Namespace Developers**.

```hcl
data "aws_caller_identity" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id

  eks_personas = {
    admin = {
      role_name  = "${var.cluster_name}-admin-role"
      group_name = "${var.cluster_name}-admins"
      k8s_groups = ["system:masters"]
    }
    readonly = {
      role_name  = "${var.cluster_name}-readonly-role"
      group_name = "${var.cluster_name}-readonly"
      k8s_groups = ["eks-readonly-group"]
    }
    developer = {
      role_name  = "${var.cluster_name}-developer-role"
      group_name = "${var.cluster_name}-developers"
      k8s_groups = ["eks-developer-group"]
    }
  }
}

# 1. Create Assumable IAM Roles for each persona
resource "aws_iam_role" "eks_persona_roles" {
  for_each = local.eks_personas

  name = each.value.role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::${local.account_id}:root"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

# Grant minimum AWS API permissions to call eks:DescribeCluster (needed for aws eks update-kubeconfig)
resource "aws_iam_role_policy" "eks_describe_cluster" {
  for_each = aws_iam_role.eks_persona_roles

  name = "eks-describe-cluster"
  role = each.value.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["eks:DescribeCluster", "eks:ListClusters"]
      Resource = "*"
    }]
  })
}

# 2. Create IAM Groups and allow members to assume their respective role
resource "aws_iam_group" "eks_persona_groups" {
  for_each = local.eks_personas
  name     = each.value.group_name
}

resource "aws_iam_group_policy" "assume_eks_role" {
  for_each = local.eks_personas

  name  = "allow-assume-${each.key}-role"
  group = aws_iam_group.eks_persona_groups[each.key].name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "sts:AssumeRole"
      Resource = aws_iam_role.eks_persona_roles[each.key].arn
    }]
  })
}
```

### Step 2: Map IAM Roles to Kubernetes Groups via EKS Access Entries (`eks-access-entries.tf`)

```hcl
resource "aws_eks_access_entry" "personas" {
  for_each = local.eks_personas

  cluster_name      = var.cluster_name
  principal_arn     = aws_iam_role.eks_persona_roles[each.key].arn
  kubernetes_groups = each.value.k8s_groups
  type              = "STANDARD"
}
```

---

## 3. Kubernetes RBAC: Cluster-Wide Read-Only & Namespace-Scoped Developers

Once EKS maps an IAM Role to a Kubernetes group (`eks-readonly-group` or `eks-developer-group`), **Kubernetes RBAC** enforces what API verbs (`get`, `list`, `watch`, `create`, `update`, `delete`) are permitted on which resources.

| Scope | Permission Definition | Assignment Object | Typical Use Case |
| :--- | :--- | :--- | :--- |
| **Cluster-Wide** | `ClusterRole` | `ClusterRoleBinding` | Cluster administrators, read-only auditors, cluster-wide operators (e.g., ingress controllers). |
| **Namespace-Scoped** | `Role` (or `ClusterRole`) | `RoleBinding` | Application developers restricted to specific namespaces (e.g., `dev`, `staging`). |

### Cluster-Wide Read-Only Auditor (`rbac-readonly.tf`)

```hcl
resource "kubernetes_cluster_role_v1" "eks_readonly" {
  metadata {
    name = "eks-readonly-cluster-role"
  }

  rule {
    api_groups = ["", "apps", "batch", "extensions", "networking.k8s.io"]
    resources  = ["*"]
    verbs      = ["get", "list", "watch"]
  }
}

resource "kubernetes_cluster_role_binding_v1" "eks_readonly" {
  metadata {
    name = "eks-readonly-binding"
  }

  role_ref {
    api_group = "rbac.authorization.k8s.io"
    kind      = "ClusterRole"
    name      = kubernetes_cluster_role_v1.eks_readonly.metadata[0].name
  }

  subject {
    kind      = "Group"
    name      = "eks-readonly-group"
    api_group = "rbac.authorization.k8s.io"
  }
}
```

### Namespace-Scoped Developer Access (`rbac-developer.tf`)

```hcl
resource "kubernetes_namespace_v1" "app_dev" {
  metadata {
    name = "app-dev"
  }
}

resource "kubernetes_role_v1" "namespace_developer" {
  metadata {
    name      = "namespace-developer-role"
    namespace = kubernetes_namespace_v1.app_dev.metadata[0].name
  }

  rule {
    api_groups = ["", "apps", "batch", "networking.k8s.io"]
    resources  = ["pods", "pods/log", "pods/exec", "services", "deployments", "replicasets", "configmaps", "secrets", "ingresses", "jobs"]
    verbs      = ["get", "list", "watch", "create", "update", "patch", "delete"]
  }
}

resource "kubernetes_role_binding_v1" "namespace_developer" {
  metadata {
    name      = "namespace-developer-binding"
    namespace = kubernetes_namespace_v1.app_dev.metadata[0].name
  }

  role_ref {
    api_group = "rbac.authorization.k8s.io"
    kind      = "Role"
    name      = kubernetes_role_v1.namespace_developer.metadata[0].name
  }

  subject {
    kind      = "Group"
    name      = "eks-developer-group"
    api_group = "rbac.authorization.k8s.io"
  }
}
```

### Testing RBAC Permissions with `kubectl auth can-i`

```bash
# Update kubeconfig assuming the developer IAM role
aws eks update-kubeconfig \
  --region eu-central-1 \
  --name enterprise-eks \
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/enterprise-eks-developer-role

# Verify allowed actions in 'app-dev' vs denied actions in 'kube-system'
kubectl auth can-i create deployments -n app-dev       # Output: yes
kubectl auth can-i delete pods -n kube-system         # Output: no
kubectl auth can-i get nodes                          # Output: no
```

---

## 4. Installing the AWS Load Balancer Controller (LBC)

Kubernetes' built-in legacy cloud provider only provisions Classic Load Balancers (CLBs) per `LoadBalancer` Service—an expensive and feature-limited approach. The **AWS Load Balancer Controller (LBC)** watches Kubernetes `Ingress` and `Service` resources and provisions modern **Application Load Balancers (ALBs)** for Layer-7 HTTP/HTTPS traffic and **Network Load Balancers (NLBs)** for Layer-4 TCP/UDP traffic.

### Traffic Modes: `instance` vs. `ip`

* **`alb.ingress.kubernetes.io/target-type: instance`:** Traffic hits EC2 worker NodePorts first, then `kube-proxy` routes it to Pods (adds an extra network hop).
* **`alb.ingress.kubernetes.io/target-type: ip` (Recommended):** The ALB routes traffic **directly to Pod IP addresses** inside the VPC CNI network. Mandatory for **AWS Fargate** workloads and recommended for lower latency on EC2 nodes.

### Installing LBC with IRSA and Helm (`lbc.tf`)

```hcl
# 1. IAM Policy for AWS Load Balancer Controller (downloaded from official AWS SIG repo or embedded)
resource "aws_iam_policy" "aws_lbc" {
  name        = "${var.cluster_name}-AWSLoadBalancerControllerIAMPolicy"
  description = "IAM policy for AWS Load Balancer Controller"
  policy      = file("${path.module}/policies/aws-lbc-iam-policy.json")
}

# 2. IRSA Role bound to kube-system:aws-load-balancer-controller
data "aws_iam_policy_document" "lbc_assume_role" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.eks.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "${replace(aws_iam_openid_connect_provider.eks.url, "https://", "")}:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "${replace(aws_iam_openid_connect_provider.eks.url, "https://", "")}:sub"
      values   = ["system:serviceaccount:kube-system:aws-load-balancer-controller"]
    }
  }
}

resource "aws_iam_role" "aws_lbc" {
  name               = "${var.cluster_name}-aws-lbc-role"
  assume_role_policy = data.aws_iam_policy_document.lbc_assume_role.json
}

resource "aws_iam_role_policy_attachment" "aws_lbc" {
  policy_arn = aws_iam_policy.aws_lbc.arn
  role       = aws_iam_role.aws_lbc.name
}

# 3. Deploy Controller via Helm
resource "helm_release" "aws_load_balancer_controller" {
  name       = "aws-load-balancer-controller"
  repository = "https://aws.github.io/eks-charts"
  chart      = "aws-load-balancer-controller"
  namespace  = "kube-system"
  version    = "1.10.0"

  set {
    name  = "clusterName"
    value = var.cluster_name
  }

  set {
    name  = "serviceAccount.create"
    value = "true"
  }

  set {
    name  = "serviceAccount.name"
    value = "aws-load-balancer-controller"
  }

  set {
    name  = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = aws_iam_role.aws_lbc.arn
  }

  set {
    name  = "region"
    value = var.aws_region
  }

  set {
    name  = "vpcId"
    value = var.vpc_id
  }

  depends_on = [aws_iam_role_policy_attachment.aws_lbc]
}
```

---

## 5. Automating DNS with ExternalDNS & Route 53

Manually copying generated ALB hostnames (`k8s-default-ingress-xxxx.eu-central-1.elb.amazonaws.com`) into Route 53 breaks GitOps workflows. **ExternalDNS** synchronizes Kubernetes `Ingress` and `Service` hostnames with **Amazon Route 53** automatically.

```hcl
data "aws_iam_policy_document" "external_dns_permissions" {
  statement {
    effect    = "Allow"
    actions   = ["route53:ChangeResourceRecordSets"]
    resources = ["arn:aws:route53:::hostedzone/${var.route53_zone_id}"]
  }

  statement {
    effect    = "Allow"
    actions   = ["route53:ListHostedZones", "route53:ListResourceRecordSets", "route53:ListTagsForResource"]
    resources = ["*"]
  }
}

resource "aws_iam_policy" "external_dns" {
  name   = "${var.cluster_name}-external-dns-policy"
  policy = data.aws_iam_policy_document.external_dns_permissions.json
}

# (Attach to an IRSA role bound to kube-system:external-dns, then install via Helm)
resource "helm_release" "external_dns" {
  name       = "external-dns"
  repository = "https://kubernetes-sigs.github.io/external-dns/"
  chart      = "external-dns"
  namespace  = "kube-system"
  version    = "1.15.0"

  set {
    name  = "provider.name"
    value = "aws"
  }

  set {
    name  = "policy"
    value = "sync" # Ensures deleted Ingress resources also clean up DNS records
  }

  set {
    name  = "txtOwnerId"
    value = var.cluster_name
  }

  set {
    name  = "domainFilters[0]"
    value = var.domain_name # e.g., "cloud-platform.example.com"
  }

  set {
    name  = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = aws_iam_role.external_dns.arn
  }
}
```

---

## 6. Production Ingress Patterns: Routing, TLS, IngressGroups & Cross-Namespace

The AWS Load Balancer Controller unlocks advanced Layer-7 capabilities via Kubernetes `Ingress` annotations. Below is a reference summary of the most important production patterns:

### Essential ALB Ingress Annotations Reference

| Annotation | Purpose & Behavior |
| :--- | :--- |
| `alb.ingress.kubernetes.io/scheme: internet-facing` | Places the ALB in **public subnets** (`kubernetes.io/role/elb=1`). Use `internal` for private VPC-only ALBs (`kubernetes.io/role/internal-elb=1`). |
| `alb.ingress.kubernetes.io/target-type: ip` | Registers Pod IPs directly as ALB targets instead of NodePorts. |
| `alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'` | Configures HTTP and HTTPS listeners on the ALB. |
| `alb.ingress.kubernetes.io/ssl-redirect: '443'` | Automatically redirects all plaintext HTTP (`80`) requests to HTTPS (`443`) with HTTP `301`. |
| `alb.ingress.kubernetes.io/certificate-arn` | Attaches an **AWS Certificate Manager (ACM)** TLS certificate. If omitted, LBC can auto-discover matching ACM certs from the `spec.rules[].host` domain. |
| `alb.ingress.kubernetes.io/group.name: shared-platform-alb` | **IngressGroups:** Consolidates multiple `Ingress` resources (even across different namespaces!) onto a **single shared ALB**, dramatically reducing AWS load balancer costs. |
| `alb.ingress.kubernetes.io/group.order: '10'` | Controls rule evaluation priority across Ingress resources sharing the same `group.name` (lower number = higher priority). |
| `external-dns.alpha.kubernetes.io/hostname` | Explicitly instructs ExternalDNS which Route 53 A/ALIAS record to create or update. |

### Complete Production Ingress Example: Context-Path & Virtual-Host Routing with TLS

```hcl
resource "kubernetes_ingress_v1" "platform_ingress" {
  metadata {
    name      = "platform-main-ingress"
    namespace = "app-dev"

    annotations = {
      "alb.ingress.kubernetes.io/scheme"           = "internet-facing"
      "alb.ingress.kubernetes.io/target-type"      = "ip"
      "alb.ingress.kubernetes.io/healthcheck-path" = "/healthz"
      "alb.ingress.kubernetes.io/listen-ports"     = "[{\"HTTP\": 80}, {\"HTTPS\": 443}]"
      "alb.ingress.kubernetes.io/ssl-redirect"     = "443"
      "alb.ingress.kubernetes.io/certificate-arn"  = var.acm_certificate_arn
      "alb.ingress.kubernetes.io/group.name"       = "enterprise-shared-alb"
      "alb.ingress.kubernetes.io/group.order"      = "10"
      "external-dns.alpha.kubernetes.io/hostname"  = "app.cloud-platform.example.com,api.cloud-platform.example.com"
    }
  }

  spec {
    ingress_class_name = "alb"

    # Host-based + Context-Path routing for main web frontend
    rule {
      host = "app.cloud-platform.example.com"

      http {
        path {
          path      = "/app1"
          path_type = "Prefix"
          backend {
            service {
              name = "app1-svc"
              port { number = 80 }
            }
          }
        }

        path {
          path      = "/"
          path_type = "Prefix"
          backend {
            service {
              name = "default-frontend-svc"
              port { number = 80 }
            }
          }
        }
      }
    }

    # Virtual-host routing for dedicated API subdomain
    rule {
      host = "api.cloud-platform.example.com"

      http {
        path {
          path      = "/"
          path_type = "Prefix"
          backend {
            service {
              name = "backend-api-svc"
              port { number = 8080 }
            }
          }
        }
      }
    }
  }
}
```

> **Cross-Namespace Ingress Note:** By assigning the exact same `alb.ingress.kubernetes.io/group.name` annotation to `Ingress` manifests in `namespace-a` and `namespace-b`, both teams share one ALB while maintaining strict RBAC isolation within their own namespaces. Always set `alb.ingress.kubernetes.io/group.order` on catch-all (`path: /`) rules to a higher number (e.g., `'100'`) so specific prefix rules (`'10'`, `'20'`) are evaluated first.

---

## 7. Verification & Troubleshooting Checklist

```bash
# 1. Verify AWS Load Balancer Controller and ExternalDNS pods are Running
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
kubectl get pods -n kube-system -l app.kubernetes.io/name=external-dns

# 2. Inspect Ingress provisioning events and ALB DNS assignment
kubectl describe ingress platform-main-ingress -n app-dev

# 3. Check AWS Load Balancer Controller logs for IAM or subnet tag issues
kubectl logs -n kube-system deployment/aws-load-balancer-controller --tail=50

# 4. Verify ExternalDNS created the Route 53 ALIAS and TXT ownership records
kubectl logs -n kube-system deployment/external-dns --tail=50
dig +short app.cloud-platform.example.com
```

---

## Summary & Next Steps

In **Part 3**, we established enterprise-grade identity governance using **IAM Groups, Assumable Roles, EKS Access Entries, and Kubernetes RBAC**, and built a production Layer-7 ingress stack with the **AWS Load Balancer Controller**, **ACM TLS termination**, **IngressGroups**, and **ExternalDNS**.

In **Part 4 (Final Part)**, we will cover **Layer-4 Network Load Balancers (NLB), Serverless Compute with AWS Fargate, Shared Storage via AWS EFS CSI, Multi-Layer Autoscaling (Cluster Autoscaler, HPA, VPA), and Observability with CloudWatch Container Insights**.
