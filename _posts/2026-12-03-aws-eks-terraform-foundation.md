---
title: "Part 1: Production-Grade AWS EKS Foundation with Terraform — Core HCL, 3-Tier VPC & Cluster Provisioning"
date: 2026-12-03
categories: [AWS, Terraform, Kubernetes, DevOps]
tags: [aws, eks, terraform, vpc, iac, kubernetes, cloud-architecture]
description: "A comprehensive architectural guide and technical reference for building a production-ready AWS EKS foundation using Terraform, covering HCL core constructs, remote state locking, 3-tier VPC networking, bastion access, and managed node groups."
---

# Part 1: Production-Grade AWS EKS Foundation with Terraform

Provisioning an enterprise-ready **Amazon Elastic Kubernetes Service (EKS)** environment requires far more than spinning up a control plane. In production environments, network isolation, deterministic Infrastructure as Code (IaC), state integrity, and strict blast-radius containment must be established before deploying a single container workload.

This guide serves both as an architectural blueprint and a hands-on technical reference covering **Terraform fundamentals**, **remote state management**, **3-tier AWS VPC design**, **bastion host connectivity**, and **EKS cluster provisioning with public and private node groups**.

---

## 1. Architecture Overview

Before writing Terraform configurations, it is critical to understand how the network and compute layers interact.

```text
+-----------------------------------------------------------------------------------+
| AWS Region (e.g., eu-central-1)                                                   |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | VPC (10.0.0.0/16)                                                           |  |
|  |                                                                             |  |
|  |  Availability Zone A                          Availability Zone B           |  |
|  |  +---------------------------------------+    +--------------------------+  |  |
|  |  | Public Subnet (10.0.101.0/24)         |    | Public Subnet (10.0.102) |  |  |
|  |  | - Bastion Host (EC2)                  |    | - NAT Gateway (HA Opt.)  |  |  |
|  |  | - NAT Gateway                         |    | - Public Load Balancers  |  |  |
|  |  +---------------------------------------+    +--------------------------+  |  |
|  |                     |                                      |                |  |
|  |  +---------------------------------------+    +--------------------------+  |  |
|  |  | Private App Subnet (10.0.1.0/24)      |    | Private App (10.0.2.0/24)|  |  |
|  |  | - EKS Private Worker Node Group       |    | - EKS Private Node Group |  |  |
|  |  | - EKS Control Plane ENIs              |    | - EKS Control Plane ENIs |  |  |
|  |  +---------------------------------------+    +--------------------------+  |  |
|  |                     |                                      |                |  |
|  |  +---------------------------------------+    +--------------------------+  |  |
|  |  | Private DB Subnet (10.0.51.0/24)      |    | Private DB (10.0.52.0/24)|  |  |
|  |  | - RDS / ElastiCache (Isolated)        |    | - RDS / ElastiCache      |  |  |
|  |  +---------------------------------------+    +--------------------------+  |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

### Key Architectural Decisions
* **3-Tier Network Segmentation:** Separates public ingress/egress components (NAT Gateways, Bastion, ALBs), compute nodes (EKS Worker Nodes), and persistence layers (RDS/ElastiCache) into dedicated subnets across multiple Availability Zones (AZs).
* **Private-First Compute:** Production worker nodes reside in private subnets with no direct inbound internet exposure. Outbound traffic (e.g., pulling container images from ECR or Docker Hub) is routed through a NAT Gateway.
* **Control Plane Endpoint Strategy:** Enabling both public (restricted by CIDR blocks) and private endpoint access ensures seamless cluster administration while keeping internal kubelet-to-API communication inside the VPC.

---

## 2. Terraform Core Workflow & Configuration Blocks

### Essential CLI Lifecycle Reference

| Command | Purpose & Operational Behavior |
| :--- | :--- |
| `terraform init` | Initializes the working directory, downloads provider plugins, and configures the backend. |
| `terraform fmt -recursive` | Formats `.tf` files according to canonical HashiCorp style conventions. |
| `terraform validate` | Validates syntax and internal consistency without accessing remote APIs. |
| `terraform plan -out=tfplan` | Generates an execution plan and saves it to a binary file for deterministic applies. |
| `terraform apply tfplan` | Applies the exact changes recorded in the saved plan file. |
| `terraform state list` | Lists all resources tracked in the current state file. |
| `terraform destroy` | Destroys all infrastructure managed by the current workspace/state. |

### Provider & Version Constraints (`versions.tf`)
Pinning Terraform and provider versions prevents unexpected breaking changes across team members and CI/CD pipelines.

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
      Project     = "EKS-Reference-Architecture"
    }
  }
}
```

> **Best Practice:** Use `default_tags` at the provider level to enforce consistent FinOps cost-allocation tags across every AWS resource automatically.

---

## 3. Remote State Management (S3 + DynamoDB)

Storing `terraform.tfstate` locally is unsuitable for team collaboration or production workloads. State files contain sensitive metadata and require concurrency locking.

* **Amazon S3:** Stores the state file with server-side encryption (SSE-S3 or KMS) and versioning enabled for point-in-time recovery.
* **Amazon DynamoDB:** Provides distributed state locking using a primary key named `LockID` (`String`), preventing concurrent `terraform apply` runs from corrupting state.

```hcl
terraform {
  backend "s3" {
    bucket         = "my-org-terraform-state-eu-central-1"
    key            = "eks/foundation/terraform.tfstate"
    region         = "eu-central-1"
    dynamodb_table = "terraform-state-locks"
    encrypt        = true
  }
}
```

> **Note on Modern Terraform Versions:** Starting with Terraform `1.10+`, S3 native state locking (`use_lockfile = true`) was introduced as an alternative to DynamoDB. However, the S3 + DynamoDB pattern remains widely deployed across enterprise AWS estates and is essential knowledge for existing environments.

---

## 4. Variables, Outputs, Data Sources & HCL Constructs

### Input Variables & Validation (`variables.tf`)
```hcl
variable "aws_region" {
  description = "AWS region where resources will be provisioned"
  type        = string
  default     = "eu-central-1"
}

variable "environment" {
  description = "Deployment environment identifier"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be one of: dev, staging, or prod."
  }
}

variable "cluster_name" {
  description = "Name of the Amazon EKS cluster"
  type        = string
  default     = "enterprise-eks"
}
```

### Data Sources (`datasources.tf`)
Data sources query existing AWS metadata dynamically rather than hardcoding values such as Availability Zones or AMI IDs.

```hcl
data "aws_availability_zones" "available" {
  state = "available"
  filter {
    name   = "opt-in-status"
    values = ["opt-in-not-required"]
  }
}

data "aws_ssm_parameter" "amazon_linux_2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}
```

### Meta-Arguments, Loops & Splat Expressions
Understanding how Terraform iterates over resources is critical for clean, DRY (Don't Repeat Yourself) configurations:

* **`count`:** Best for simple boolean toggles (e.g., `count = var.enable_bastion ? 1 : 0`) or identical resources. Avoid `count` for lists where items might be removed from the middle, as index shifting forces resource recreation.
* **`for_each`:** Preferred for maps and sets of strings. Resources are addressed by map key rather than numeric index, making additions and removals safe.
* **`for` Expressions & Splat (`[*]`):** Used to transform lists/maps or extract attributes cleanly in `outputs.tf`.

```hcl
# Example: Extracting all private subnet IDs using a for expression
output "private_subnet_ids" {
  description = "List of private application subnet IDs"
  value       = [for subnet in aws_subnet.private_app : subnet.id]
}
```

---

## 5. Designing the 3-Tier AWS VPC

While the official `terraform-aws-modules/vpc/aws` module is widely used in production, understanding the underlying resources—or building a tailored module—ensures full control over EKS subnet tagging requirements.

### Critical EKS Subnet Tags
The **AWS Load Balancer Controller** and **EKS Control Plane** rely on specific subnet tags to discover where to place load balancers and network interfaces:

| Tag Key | Tag Value | Required On |
| :--- | :--- | :--- |
| `kubernetes.io/cluster/<cluster-name>` | `shared` or `owned` | All subnets used by EKS |
| `kubernetes.io/role/elb` | `1` | **Public subnets** (for internet-facing ALBs/NLBs) |
| `kubernetes.io/role/internal-elb` | `1` | **Private subnets** (for internal ALBs/NLBs) |

### VPC Implementation (`vpc.tf`)
```hcl
locals {
  azs = slice(data.aws_availability_zones.available.names, 0, 2)
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true # Mandatory for EKS private DNS resolution
  enable_dns_support   = true # Mandatory for EKS VPC endpoints & DNS

  tags = {
    Name = "${var.cluster_name}-vpc"
  }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.cluster_name}-igw"
  }
}

resource "aws_subnet" "public" {
  for_each = { for idx, az in local.azs : az => idx }

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(aws_vpc.main.cidr_block, 8, 101 + each.value)
  availability_zone       = each.key
  map_public_ip_on_launch = true

  tags = {
    Name                                          = "${var.cluster_name}-public-${each.key}"
    "kubernetes.io/cluster/${var.cluster_name}"   = "shared"
    "kubernetes.io/role/elb"                      = "1"
  }
}

resource "aws_subnet" "private_app" {
  for_each = { for idx, az in local.azs : az => idx }

  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 8, 1 + each.value)
  availability_zone = each.key

  tags = {
    Name                                          = "${var.cluster_name}-private-app-${each.key}"
    "kubernetes.io/cluster/${var.cluster_name}"   = "shared"
    "kubernetes.io/role/internal-elb"             = "1"
  }
}

resource "aws_subnet" "private_db" {
  for_each = { for idx, az in local.azs : az => idx }

  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 8, 51 + each.value)
  availability_zone = each.key

  tags = {
    Name = "${var.cluster_name}-private-db-${each.key}"
  }
}
```

### NAT Gateway & Routing (`routing.tf`)
For cost efficiency in non-production environments, a single NAT Gateway can serve all private subnets. In production, deploy **one NAT Gateway per Availability Zone** to eliminate cross-AZ single points of failure and reduce cross-AZ data transfer fees.

```hcl
resource "aws_eip" "nat" {
  domain = "vpc"
  tags   = { Name = "${var.cluster_name}-nat-eip" }
}

resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = values(aws_subnet.public)[0].id
  depends_on    = [aws_internet_gateway.igw]

  tags = { Name = "${var.cluster_name}-nat-gw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = { Name = "${var.cluster_name}-public-rt" }
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.nat.id
  }

  tags = { Name = "${var.cluster_name}-private-rt" }
}

resource "aws_route_table_association" "public" {
  for_each       = aws_subnet.public
  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private_app" {
  for_each       = aws_subnet.private_app
  subnet_id      = each.value.id
  route_table_id = aws_route_table.private.id
}
```

---

## 6. Bastion Host & Security Groups

When worker nodes are isolated in private subnets, administrators occasionally need a controlled jump host for emergency SSH troubleshooting or private endpoint access.

```hcl
resource "aws_security_group" "bastion" {
  name        = "${var.cluster_name}-bastion-sg"
  description = "Restrict SSH access to trusted corporate CIDR"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "SSH from trusted admin IP"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["203.0.113.10/32"] # Replace with your static IP/VPN CIDR
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "bastion" {
  ami                    = data.aws_ssm_parameter.amazon_linux_2023.value
  instance_type          = "t3.micro"
  subnet_id              = values(aws_subnet.public)[0].id
  vpc_security_group_ids = [aws_security_group.bastion.id]
  key_name               = var.ec2_key_pair_name

  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required" # Enforce IMDSv2
  }

  tags = {
    Name = "${var.cluster_name}-bastion"
  }
}
```

> **Production Security Note:** While Terraform `file` and `remote-exec` provisioners can copy SSH keys onto a bastion host during bootstrap, HashiCorp classifies provisioners as a **last resort**. In production AWS architectures, prefer **AWS Systems Manager (SSM) Session Manager** with IAM authentication—eliminating open port 22, public IPs, and SSH key management altogether.

---

## 7. Provisioning the AWS EKS Cluster & Node Groups

An EKS cluster requires two distinct IAM roles:
1. **Cluster IAM Role:** Allows the EKS control plane (`eks.amazonaws.com`) to manage ENIs, security groups, and load balancers on your behalf (`AmazonEKSClusterPolicy`).
2. **Node Group IAM Role:** Allows EC2 worker nodes (`ec2.amazonaws.com`) to register with the cluster, pull container images from ECR, and configure pod networking (`AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly`).

### EKS Control Plane (`eks-cluster.tf`)
```hcl
resource "aws_iam_role" "eks_cluster" {
  name = "${var.cluster_name}-cluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "eks.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.eks_cluster.name
}

resource "aws_eks_cluster" "main" {
  name     = var.cluster_name
  version  = "1.31"
  role_arn = aws_iam_role.eks_cluster.arn

  vpc_config {
    subnet_ids              = concat(values(aws_subnet.public)[*].id, values(aws_subnet.private_app)[*].id)
    endpoint_private_access = true
    endpoint_public_access  = true
    public_access_cidrs     = ["0.0.0.0/0"] # Restrict to corporate VPN CIDRs in production
  }

  access_config {
    authentication_mode                         = "API_AND_CONFIG_MAP"
    bootstrap_cluster_creator_admin_permissions = true
  }

  enabled_cluster_log_types = ["api", "audit", "authenticator"]

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy
  ]
}
```

### Managed Worker Node Group (`eks-node-group.tf`)
Deploying worker nodes into `private_app` subnets ensures workloads remain isolated from the public internet while retaining outbound connectivity via the NAT Gateway.

```hcl
resource "aws_iam_role" "eks_nodes" {
  name = "${var.cluster_name}-node-group-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "node_worker" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.eks_nodes.name
}

resource "aws_iam_role_policy_attachment" "node_cni" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.eks_nodes.name
}

resource "aws_iam_role_policy_attachment" "node_ecr" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.eks_nodes.name
}

resource "aws_eks_node_group" "private_nodes" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-private-ng"
  node_role_arn   = aws_iam_role.eks_nodes.arn
  subnet_ids      = values(aws_subnet.private_app)[*].id

  capacity_type  = "ON_DEMAND"
  instance_types = ["t3.medium"]
  ami_type       = "AL2023_x86_64_STANDARD"

  scaling_config {
    desired_size = 2
    max_size     = 4
    min_size     = 1
  }

  update_config {
    max_unavailable = 1
  }

  lifecycle {
    ignore_changes = [scaling_config[0].desired_size]
  }

  depends_on = [
    aws_iam_role_policy_attachment.node_worker,
    aws_iam_role_policy_attachment.node_cni,
    aws_iam_role_policy_attachment.node_ecr,
  ]
}
```

> **Crucial Lifecycle Tip:** Adding `ignore_changes = [scaling_config[0].desired_size]` prevents Terraform from reverting node counts back to `desired_size = 2` after the **Kubernetes Cluster Autoscaler** dynamically scales the node group up or down.

---

## 8. Post-Deployment Verification Checklist

Once `terraform apply` completes, update your local `kubeconfig` and verify cluster health:

```bash
# 1. Configure kubectl context
aws eks update-kubeconfig --region eu-central-1 --name enterprise-eks

# 2. Verify worker nodes have joined in Ready state
kubectl get nodes -o wide

# 3. Verify core system pods (CoreDNS, kube-proxy, aws-node VPC CNI)
kubectl get pods -n kube-system
```

---

## Summary & Next Steps

In **Part 1**, we established a deterministic, production-aligned AWS EKS foundation using Terraform—combining remote state locking, a 3-tier VPC with proper Kubernetes subnet discovery tags, controlled bastion access, and private managed node groups.

In **Part 2**, we will dive into **Kubernetes Core Workloads, the Terraform Kubernetes Provider, IRSA (IAM Roles for Service Accounts), and Persistent Storage with the AWS EBS CSI Driver**.