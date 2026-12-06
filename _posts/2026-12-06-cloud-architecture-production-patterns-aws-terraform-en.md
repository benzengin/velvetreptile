---
title: "Cloud Architecture & Production Patterns: AWS & Terraform Blueprint"
date: 2026-12-06 10:00:00 +0100
categories: [DevOps, Study Notes]
tags: [aws, cloud-architecture, terraform, vpc, eks, rds, high-availability, devops]
mermaid: true
---

> **TL;DR:** Production cloud infrastructure requires **network isolation**, **high availability across multiple Availability Zones (Multi-AZ)**, **least-privilege IAM**, and **modular Infrastructure as Code**. This guide walks through a battle-tested AWS reference architecture implemented with Terraform.

## 1. Multi-AZ Reference Architecture on AWS

A resilient AWS production environment never places application servers or databases directly in public subnets. Instead, traffic enters through edge and load-balancing layers while workloads and data live inside isolated private tiers.

```mermaid
flowchart TB
    INET["Internet / Clients"] --> ALB["Application Load Balancer<br/>(Public Subnets - Multi-AZ)"]

    subgraph VPC["AWS VPC (10.0.0.0/16)"]
        subgraph PUB["Public Subnets (AZ-a & AZ-b)"]
            ALB
            NAT["NAT Gateways<br/>(Outbound Internet for Private Subnets)"]
        end

        subgraph PRIV_APP["Private App Subnets (AZ-a & AZ-b)"]
            EKS["EKS Worker Nodes / ECS Tasks<br/>(Stateless Microservices)"]
        end

        subgraph PRIV_DB["Isolated Data Subnets (AZ-a & AZ-b)"]
            RDS_P["RDS Primary<br/>(AZ-a)"] <-->|"Synchronous Replication"| RDS_S["RDS Standby<br/>(AZ-b)"]
        end
    end

    ALB -->|"HTTPS / HTTP"| EKS
    EKS -->|"SQL (Port 5432)"| RDS_P
    EKS -.->|"Image Pull / OS Updates"| NAT
```

### Network Segmentation Best Practices

* **Public Subnets (`/24` per AZ):** Host only internet-facing entry points—Application Load Balancers (ALB), Bastion/SSM endpoints, and NAT Gateways.
* **Private Application Subnets (`/22` per AZ):** Host compute workloads (EKS worker nodes, ECS Fargate tasks, EC2 Auto Scaling Groups). Sized larger (`/22` = 1,024 IPs) to accommodate Kubernetes Pod IP allocation (AWS VPC CNI).
* **Isolated Data Subnets (`/24` per AZ):** Host stateful data stores (RDS PostgreSQL/MySQL, ElastiCache Redis) with **no route to an Internet Gateway or NAT Gateway**.

## 2. Production Terraform Project Layout

As infrastructure grows, keeping everything in a single `main.tf` becomes unmanageable. Separate reusable **modules** from environment-specific **live configurations**:

```text
infrastructure/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── eks/
│   └── rds/
└── environments/
    ├── staging/
    │   ├── backend.tf      # Dedicated S3 state key: staging/terraform.tfstate
    │   ├── main.tf
    │   └── terraform.tfvars
    └── prod/
        ├── backend.tf      # Dedicated S3 state key: prod/terraform.tfstate
        ├── main.tf
        └── terraform.tfvars
```

### Remote State Configuration (`backend.tf`)

```hcl
terraform {
  required_version = ">= 1.10.0"

  backend "s3" {
    bucket       = "my-org-terraform-state-prod"
    key          = "prod/core-infra/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true # Native S3 state locking without extra DynamoDB table
  }
}
```

## 3. Identity, Secrets & Zero-Trust Networking

| Layer | Production Pattern | Why It Matters |
| :--- | :--- | :--- |
| **CI/CD Auth** | **GitHub Actions OIDC → AWS IAM Role** | Eliminates long-lived static `AWS_ACCESS_KEY_ID` secrets; issues short-lived session tokens scoped to a specific repo/branch. |
| **Pod-to-AWS Auth** | **IRSA / EKS Pod Identity** | Grants individual Kubernetes Pods fine-grained IAM permissions (e.g., S3 bucket read) instead of giving broad permissions to the entire EC2 node. |
| **Security Groups** | **Chained Security Group References** | Allow traffic on the RDS Security Group *only* from the EKS Node Security Group ID (`source_security_group_id`), never from broad CIDR ranges. |
| **Private AWS API Access** | **VPC Endpoints (Gateway & Interface)** | Route S3, ECR, and Secrets Manager traffic privately over the AWS backbone—reducing NAT Gateway data transfer costs and latency. |

## 4. High Availability, Backup & Cost Optimization

* **Multi-AZ Databases & Automated Failover:** Enable `multi_az = true` on production RDS instances. AWS synchronously replicates writes to a standby instance in a second Availability Zone and automatically fails over DNS within ~60 seconds during an AZ outage.
* **Automated Backups & Point-in-Time Recovery (PITR):** Configure automated daily snapshots with a retention window (e.g., 14–30 days) and enable `deletion_protection = true` plus Terraform `lifecycle { prevent_destroy = true }`.
* **Compute Scaling & Spot Mix:** Combine **Kubernetes Horizontal Pod Autoscaler (HPA)** (scales Pods on CPU/custom metrics) with **Karpenter** or **Cluster Autoscaler** (provisions/terminates EC2 nodes dynamically). Use On-Demand instances for critical system components and Spot Instances for stateless workers to cut compute costs by 50–70%.

## 5. Common Pitfalls & Best Practices

* **Single NAT Gateway in Production:**
  Using a single NAT Gateway saves ~$32/month in dev/staging, but creates a Single Point of Failure in production: if that AZ goes down, workloads in *all* other AZs lose outbound internet access. Always deploy one NAT Gateway per AZ in `prod`.
* **Hardcoding Availability Zone Names:**
  Avoid hardcoding `["eu-central-1a", "eu-central-1b"]` inside reusable modules. Use the `data "aws_availability_zones" "available" { state = "available" }` data source so modules work across any AWS region.
* **Uncontrolled Blast Radius in Terraform:**
  Split fast-changing application infrastructure (ECS services, DNS records) from foundational stateful infrastructure (VPC, RDS, EKS cluster) into separate Terraform state files so a routine deployment never risks touching core networking or databases.

## 6. Typical Cloud Architecture Interview Questions

* **How do workloads in a private subnet download container images or OS security updates without being reachable from the internet?**
  Outbound traffic routes through a **NAT Gateway** located in a public subnet (which translates private source IPs to the NAT Gateway's Elastic IP), while unsolicited inbound connections from the internet are blocked by stateful routing and Security Groups.
* **How do you minimize NAT Gateway data transfer costs in AWS?**
  Create a free **Gateway VPC Endpoint** for Amazon S3 and DynamoDB, and **Interface VPC Endpoints** (PrivateLink) for high-volume services like Amazon ECR and CloudWatch Logs so container image pulls stay inside the AWS private network.
* **How do you isolate blast radius across environments in Terraform?**
  Use separate AWS accounts (or isolated state files with distinct IAM roles) per environment (`dev`, `staging`, `prod`), enforce `terraform plan` reviews on Pull Requests, and lock critical stateful resources with `prevent_destroy = true`.
