---
title: "Production-Grade AWS ECS Fargate: End-to-End Infrastructure Automation with Terraform and Ansible"
date: 2026-12-27 07:00:00 +0100
categories: [AWS, DevOps]
tags: [aws, ecs, fargate, terraform, ansible, docker, ecr, infrastructure-as-code, devops, cloud-native, monitoring]
description: "A practical guide to designing, provisioning, deploying, securing, monitoring, and operating a production-style application platform on AWS ECS Fargate using Terraform and Ansible."
---

# Production-Grade AWS ECS Fargate: End-to-End Infrastructure Automation with Terraform and Ansible

## Introduction

Modern cloud infrastructure requires more than provisioning a few virtual machines and deploying containers. Production environments must provide secure networking, reliable application delivery, persistent storage, managed databases, observability, automated recovery, and controlled operational costs.

This ebook explores how to build a production-style application platform on **Amazon Web Services (AWS)** using Terraform, Ansible, Docker, and Amazon ECS Fargate.

The practical project is based on deploying the VProfile application in the AWS Mumbai Region (`ap-south-1`).

Instead of manually creating resources through the AWS Management Console, we use Infrastructure as Code (IaC) and configuration automation to create a repeatable deployment workflow.

By the end, you will understand how the individual services work together and how to investigate problems when something goes wrong.

### What You Will Build

The project covers:

- Terraform-managed AWS infrastructure, including VPC, networking, IAM, security groups, and remote state.
- Docker image creation, scanning, tagging, and publishing to Amazon ECR.
- ECS Fargate application deployment in private subnets.
- Application Load Balancer with HTTPS and AWS Certificate Manager.
- Managed data services, including RDS MySQL, ElastiCache, Amazon MQ, OpenSearch, and EFS.
- Ansible-based infrastructure configuration and monitoring automation.
- Prometheus, Grafana, Loki, Alertmanager, CloudWatch, and FireLens.
- GoDaddy DNS configuration using CNAME records.
- Health validation, scaling, rollback, backup, restoration, and cost optimization.

---

# Table of Contents

- [1. Understanding the Project and Its Architecture](#1-understanding-the-project-and-its-architecture)
  - [1.1 Understanding the Business and Technical Requirements](#11-understanding-the-business-and-technical-requirements)
  - [1.2 Understanding the AWS Architecture](#12-understanding-the-aws-architecture)
  - [1.3 Understanding the End-to-End Deployment Workflow](#13-understanding-the-end-to-end-deployment-workflow)
- [2. Preparing the AWS Environment](#2-preparing-the-aws-environment)
  - [2.1 AWS Account, IAM, CLI, and Regional Configuration](#21-aws-account-iam-cli-and-regional-configuration)
  - [2.2 Preparing Terraform, Ansible, and Docker](#22-preparing-terraform-ansible-and-docker)
  - [2.3 Establishing Security and Cost Controls](#23-establishing-security-and-cost-controls)
- [3. Terraform Fundamentals and Project Structure](#3-terraform-fundamentals-and-project-structure)
  - [3.1 Understanding Terraform Configuration and State](#31-understanding-terraform-configuration-and-state)
  - [3.2 Designing a Reusable Terraform Repository](#32-designing-a-reusable-terraform-repository)
  - [3.3 Managing Providers, Variables, Outputs, and Modules](#33-managing-providers-variables-outputs-and-modules)
- [4. Remote State and Infrastructure Foundations](#4-remote-state-and-infrastructure-foundations)
  - [4.1 Configuring S3 Remote State and Locking](#41-configuring-s3-remote-state-and-locking)
  - [4.2 Building a Secure AWS VPC](#42-building-a-secure-aws-vpc)
  - [4.3 Designing Public and Private Subnets](#43-designing-public-and-private-subnets)
- [5. AWS Networking and Security](#5-aws-networking-and-security)
  - [5.1 Internet Gateway, NAT Gateway, and Routing](#51-internet-gateway-nat-gateway-and-routing)
  - [5.2 Security Groups and Network Access Control](#52-security-groups-and-network-access-control)
  - [5.3 IAM Roles, Policies, and Least Privilege](#53-iam-roles-policies-and-least-privilege)
- [6. Containerization with Docker](#6-containerization-with-docker)
  - [6.1 Understanding the Application Container](#61-understanding-the-application-container)
  - [6.2 Building and Optimizing Docker Images](#62-building-and-optimizing-docker-images)
  - [6.3 Testing and Scanning Container Images](#63-testing-and-scanning-container-images)
- [7. Amazon ECR and Container Image Delivery](#7-amazon-ecr-and-container-image-delivery)
  - [7.1 Creating and Securing an ECR Repository](#71-creating-and-securing-an-ecr-repository)
  - [7.2 Tagging and Pushing Images](#72-tagging-and-pushing-images)
  - [7.3 Image Versioning and Lifecycle Management](#73-image-versioning-and-lifecycle-management)
- [8. Deploying Applications with Amazon ECS Fargate](#8-deploying-applications-with-amazon-ecs-fargate)
  - [8.1 Understanding ECS Clusters and Fargate](#81-understanding-ecs-clusters-and-fargate)
  - [8.2 Configuring Task Definitions and Services](#82-configuring-task-definitions-and-services)
  - [8.3 Deploying Applications in Private Subnets](#83-deploying-applications-in-private-subnets)
- [9. Application Load Balancing and HTTPS](#9-application-load-balancing-and-https)
  - [9.1 Configuring an Application Load Balancer](#91-configuring-an-application-load-balancer)
  - [9.2 Configuring TLS with AWS Certificate Manager](#92-configuring-tls-with-aws-certificate-manager)
  - [9.3 Health Checks, Routing, and Traffic Management](#93-health-checks-routing-and-traffic-management)
- [10. Managing Application Data with Amazon RDS](#10-managing-application-data-with-amazon-rds)
  - [10.1 Deploying RDS MySQL](#101-deploying-rds-mysql)
  - [10.2 Database Connectivity and Secret Management](#102-database-connectivity-and-secret-management)
  - [10.3 Backups, Restoration, and Database Reliability](#103-backups-restoration-and-database-reliability)
- [11. Caching with Amazon ElastiCache](#11-caching-with-amazon-elasticache)
  - [11.1 Understanding Distributed Caching](#111-understanding-distributed-caching)
  - [11.2 Deploying and Connecting to Memcached](#112-deploying-and-connecting-to-memcached)
  - [11.3 Cache Monitoring and Failure Handling](#113-cache-monitoring-and-failure-handling)
- [12. Asynchronous Communication with Amazon MQ](#12-asynchronous-communication-with-amazon-mq)
  - [12.1 Understanding Message Queues](#121-understanding-message-queues)
  - [12.2 Deploying RabbitMQ with Amazon MQ](#122-deploying-rabbitmq-with-amazon-mq)
  - [12.3 Message Reliability and Troubleshooting](#123-message-reliability-and-troubleshooting)
- [13. Search Infrastructure with Amazon OpenSearch](#13-search-infrastructure-with-amazon-opensearch)
  - [13.1 Understanding Search and Indexing](#131-understanding-search-and-indexing)
  - [13.2 Deploying and Securing OpenSearch](#132-deploying-and-securing-opensearch)
  - [13.3 Index Management and Operational Monitoring](#133-index-management-and-operational-monitoring)
- [14. Persistent File Storage with Amazon EFS](#14-persistent-file-storage-with-amazon-efs)
  - [14.1 Understanding Shared File Storage](#141-understanding-shared-file-storage)
  - [14.2 Configuring EFS and Network Access](#142-configuring-efs-and-network-access)
  - [14.3 Mounting EFS in ECS Fargate](#143-mounting-efs-in-ecs-fargate)
- [15. Ansible for Infrastructure Configuration](#15-ansible-for-infrastructure-configuration)
  - [15.1 Understanding Ansible Architecture](#151-understanding-ansible-architecture)
  - [15.2 Creating Roles, Inventories, and Playbooks](#152-creating-roles-inventories-and-playbooks)
  - [15.3 Integrating Ansible with AWS and SSM](#153-integrating-ansible-with-aws-and-ssm)
- [16. Monitoring and Observability](#16-monitoring-and-observability)
  - [16.1 Prometheus and Grafana](#161-prometheus-and-grafana)
  - [16.2 Centralized Logging with Loki and FireLens](#162-centralized-logging-with-loki-and-firelens)
  - [16.3 Alertmanager, CloudWatch, and Operational Alerts](#163-alertmanager-cloudwatch-and-operational-alerts)
- [17. DNS and External Application Access](#17-dns-and-external-application-access)
  - [17.1 Understanding DNS Resolution](#171-understanding-dns-resolution)
  - [17.2 Configuring GoDaddy CNAME Records](#172-configuring-godaddy-cname-records)
  - [17.3 Validating HTTPS and Application Availability](#173-validating-https-and-application-availability)
- [18. Production Operations and Reliability](#18-production-operations-and-reliability)
  - [18.1 Scaling ECS Services](#181-scaling-ecs-services)
  - [18.2 Deployment Rollback and Incident Response](#182-deployment-rollback-and-incident-response)
  - [18.3 Backup, Recovery, and Disaster Preparedness](#183-backup-recovery-and-disaster-preparedness)
- [19. Security, Cost Optimization, and Governance](#19-security-cost-optimization-and-governance)
  - [19.1 Protecting Credentials and Application Secrets](#191-protecting-credentials-and-application-secrets)
  - [19.2 Security Auditing and Infrastructure Governance](#192-security-auditing-and-infrastructure-governance)
  - [19.3 AWS Cost Analysis and Resource Optimization](#193-aws-cost-analysis-and-resource-optimization)
- [20. Final Project: Deploying and Operating VProfile](#20-final-project-deploying-and-operating-vprofile)
  - [20.1 Implementing the Complete Deployment](#201-implementing-the-complete-deployment)
  - [20.2 Testing Failure Scenarios](#202-testing-failure-scenarios)
  - [20.3 Documentation and Project Handover](#203-documentation-and-project-handover)
- [Appendix A: Essential Terraform Commands](#appendix-a-essential-terraform-commands)
- [Appendix B: Essential Ansible Commands](#appendix-b-essential-ansible-commands)
- [Appendix C: Essential AWS CLI Commands](#appendix-c-essential-aws-cli-commands)
- [Appendix D: Troubleshooting Checklist](#appendix-d-troubleshooting-checklist)
- [Conclusion](#conclusion)

---

## 1. Understanding the Project and Its Architecture

Before creating infrastructure, understand the problem the architecture is designed to solve.

A successful deployment starts with understanding application dependencies, traffic flow, security boundaries, and operational requirements.

### 1.1 Understanding the Business and Technical Requirements

A production application requires several infrastructure components working together.

The VProfile project provides a practical environment for understanding how application services depend on databases, caching, messaging, search, and persistent storage.

The first task is translating application requirements into infrastructure requirements.

**Key concepts:**

- Identify application components and their dependencies.
- Understand which services require persistent storage.
- Determine which components need internal or external network access.
- Define availability, performance, and security expectations.
- Separate application deployment from infrastructure provisioning.

#### Example: Mapping Application Dependencies

Imagine a web application that uses MySQL for transactional data, Memcached for caching, RabbitMQ for messaging, and OpenSearch for search functionality.

**Step-by-step workflow:**

1. Identify the frontend and backend application components.
2. Document every external dependency.
3. Determine whether each dependency requires persistent storage.
4. Identify the network ports and protocols required for communication.
5. Define which components should be publicly accessible.
6. Translate the requirements into AWS services.

**Expected result:** A dependency map that explains what must be provisioned before the application can run.

### 1.2 Understanding the AWS Architecture

The architecture separates public entry points from private application and data services.

The Application Load Balancer receives external HTTPS requests and forwards traffic to healthy ECS Fargate tasks.

The application tasks communicate with managed data services through private networking.

**Key concepts:**

- VPC provides network isolation.
- Public subnets host internet-facing infrastructure.
- Private application subnets host ECS tasks.
- Private data subnets host databases and supporting services.
- Security groups control service-to-service communication.
- IAM roles define which AWS resources applications can access.

#### Example: Designing the Network Architecture

**Step-by-step workflow:**

1. Create a VPC with a dedicated CIDR range.
2. Divide the network into public, private application, and private data subnets.
3. Deploy the Application Load Balancer into public subnets across Availability Zones.
4. Place ECS tasks in private application subnets.
5. Place RDS and other data services in appropriate private subnets.
6. Configure security groups to permit only required communication.

**Expected result:** An architecture where users access the application through the load balancer without exposing internal services directly.

### 1.3 Understanding the End-to-End Deployment Workflow

The infrastructure lifecycle should be predictable and repeatable.

Terraform provisions AWS infrastructure, Docker builds the application image, ECR stores the image, and ECS runs the application.

Ansible supports configuration and operational automation for supporting infrastructure.

**Key concepts:**

- Infrastructure provisioning and application deployment are separate processes.
- Terraform manages infrastructure resources.
- Docker packages application dependencies.
- ECR provides a private container registry.
- ECS Fargate runs containers without managing EC2 worker nodes.
- Ansible automates configuration tasks on supporting hosts.

#### Example: Following a Complete Deployment

**Step-by-step workflow:**

1. Initialize the Terraform project.
2. Provision networking, IAM, security groups, and managed services.
3. Build the application Docker image.
4. Scan and push the image to ECR.
5. Create or update the ECS task definition.
6. Deploy the ECS service.
7. Configure the ALB listener and target group.
8. Validate application health through HTTPS.
9. Configure monitoring and alerting.

**Expected result:** A repeatable deployment process from infrastructure creation to application availability.

---

## 2. Preparing the AWS Environment

A reliable automation workflow begins with a correctly configured development environment.

The objective is to prepare the tools, permissions, and security controls before provisioning resources.

### 2.1 AWS Account, IAM, CLI, and Regional Configuration

The AWS CLI allows engineers to interact with AWS services from scripts and automation tools.

IAM controls access to resources. Avoid using the root account for everyday engineering operations.

**Key concepts:**

- AWS accounts and regions.
- IAM users, roles, and policies.
- AWS CLI profiles.
- Temporary credentials and role assumption.
- Region-specific resource availability.

#### Example: Configuring AWS CLI

**Step-by-step workflow:**

1. Install the AWS CLI.
2. Configure an appropriate IAM identity.
3. Create a named AWS CLI profile.
4. Select the Mumbai region.
5. Validate authentication.

```bash
aws configure --profile vprofile

aws sts get-caller-identity \
  --profile vprofile

aws configure set region ap-south-1 \
  --profile vprofile
```

6. Verify the active configuration.

```bash
aws configure list --profile vprofile
```

**Expected result:** A working AWS CLI environment using the intended account and region.

For production automation, prefer IAM roles and temporary credentials over long-lived access keys.

### 2.2 Preparing Terraform, Ansible, and Docker

Each tool has a specific responsibility.

Terraform provisions infrastructure, Ansible configures systems, and Docker packages applications into portable container images.

**Key concepts:**

- Terraform CLI and provider plugins.
- Ansible control node and managed hosts.
- Docker Engine and image registries.
- Git for version control.
- Version compatibility and reproducible tooling.

#### Example: Verifying the Toolchain

**Step-by-step workflow:**

1. Install Terraform.
2. Install Ansible.
3. Install Docker.
4. Install Git.
5. Verify the versions.

```bash
terraform version
ansible --version
docker --version
git --version
```

6. Verify Docker functionality.

```bash
docker run --rm hello-world
```

**Expected result:** A development machine ready for infrastructure automation and container builds.

### 2.3 Establishing Security and Cost Controls

Cloud environments can generate costs even when no application traffic exists.

Security and cost controls should therefore be established before deploying infrastructure.

**Key concepts:**

- Enable multi-factor authentication.
- Use least-privilege IAM permissions.
- Define AWS budgets and billing alerts.
- Apply consistent resource tags.
- Avoid exposing database and management ports.
- Plan resource cleanup.

#### Example: Defining Project Tags

**Step-by-step workflow:**

1. Define standard tags for the project.
2. Apply them consistently through Terraform.
3. Include environment, owner, and project information.
4. Use tags for cost allocation and resource discovery.

```hcl
locals {
  common_tags = {
    Project     = "VProfile"
    Environment = "Production"
    ManagedBy   = "Terraform"
    Owner       = "DevOps"
  }
}
```

5. Apply the tags to supported AWS resources.

**Expected result:** Better infrastructure governance, easier troubleshooting, and improved cost visibility.

---

## 3. Terraform Fundamentals and Project Structure

Terraform is the foundation of infrastructure provisioning in this project.

It allows engineers to describe the desired infrastructure state and manage changes through version-controlled configuration files.

### 3.1 Understanding Terraform Configuration and State

Terraform uses declarative configuration to describe infrastructure.

Instead of manually creating resources, engineers define what should exist. Terraform compares that configuration with its state and the actual infrastructure.

**Key concepts:**

- Providers connect Terraform to infrastructure platforms.
- Resources represent managed infrastructure objects.
- Data sources retrieve existing information.
- State tracks Terraform-managed resources.
- Plans show proposed infrastructure changes.
- Apply executes approved changes.

#### Example: Creating an AWS S3 Bucket

**Step-by-step workflow:**

1. Create a Terraform project directory.
2. Define the AWS provider.
3. Declare an S3 bucket resource.
4. Initialize Terraform.
5. Review the execution plan.
6. Apply the configuration.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "example" {
  bucket = "vprofile-example-bucket-unique-name"
}
```

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

**Expected result:** Terraform creates an AWS resource based on the declared configuration.

### 3.2 Designing a Reusable Terraform Repository

A well-structured repository makes infrastructure easier to maintain, test, and extend.

Avoid placing every resource in a single large file.

Separate infrastructure components into logical modules.

**Key concepts:**

- Root modules coordinate infrastructure.
- Child modules encapsulate reusable components.
- Environment directories isolate configuration.
- Variables define configurable values.
- Outputs expose useful resource information.
- Remote state supports team collaboration.

#### Example: Organizing the Project

**Step-by-step workflow:**

1. Create a repository named `vprofile-aws-infrastructure`.
2. Separate reusable modules from environment configuration.
3. Create dedicated modules for networking, security, ECS, and data services.
4. Define environment-specific variable files.
5. Keep application deployment configuration separate from foundational networking.

```text
vprofile-infrastructure/
├── backend.tf
├── provider.tf
├── versions.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── environments/
│   ├── dev/
│   │   └── terraform.tfvars
│   └── prod/
│       └── terraform.tfvars
└── modules/
    ├── vpc/
    ├── security/
    ├── iam/
    ├── ecr/
    ├── ecs/
    ├── alb/
    ├── rds/
    ├── elasticache/
    ├── mq/
    ├── opensearch/
    └── efs/
```

**Expected result:** A modular infrastructure repository that supports multiple environments and controlled changes.

### 3.3 Managing Providers, Variables, Outputs, and Modules

Terraform modules improve consistency by allowing infrastructure components to be reused.

Variables make configurations flexible, while outputs expose important information such as VPC IDs, subnet IDs, and load balancer DNS names.

**Key concepts:**

- Provider version constraints.
- Input and output variables.
- Module inputs and outputs.
- Dependency relationships.
- Environment-specific configuration.

#### Example: Reusing a VPC Module

**Step-by-step workflow:**

1. Create a VPC module.
2. Define its CIDR and subnet inputs.
3. Expose the resulting VPC and subnet IDs.
4. Call the module from the root configuration.
5. Pass environment-specific values.

```hcl
module "network" {
  source = "./modules/vpc"

  project_name = "vprofile"
  vpc_cidr     = "10.20.0.0/16"

  public_subnets = [
    "10.20.1.0/24",
    "10.20.2.0/24"
  ]

  private_subnets = [
    "10.20.11.0/24",
    "10.20.12.0/24"
  ]
}
```

**Expected result:** A reusable networking component that can be deployed consistently across environments.

---

## 4. Remote State and Infrastructure Foundations

Terraform state is critical infrastructure data.

For collaborative environments, state must be stored centrally, protected, and accessed through a controlled mechanism.

### 4.1 Configuring S3 Remote State and Locking

Local state files are unsuitable for most collaborative production workflows.

A remote backend allows authorized engineers and automation systems to work with shared infrastructure state.

**Key concepts:**

- S3 remote state storage.
- State encryption.
- State versioning.
- Access control.
- State locking to prevent concurrent operations.
- Recovery from accidental state changes.

#### Example: Creating an S3 Backend

**Step-by-step workflow:**

1. Create a dedicated S3 bucket for Terraform state.
2. Enable versioning.
3. Enable server-side encryption.
4. Block public access.
5. Restrict access through IAM.
6. Configure the Terraform backend.

```hcl
terraform {
  backend "s3" {
    bucket       = "company-vprofile-terraform-state"
    key          = "vprofile/prod/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

7. Initialize the backend.

```bash
terraform init
```

**Expected result:** Terraform stores state centrally in S3 and uses S3 lock files to coordinate state operations.

The backend bucket must exist before Terraform initializes this configuration. State files can contain sensitive values and must be protected accordingly.

### 4.2 Building a Secure AWS VPC

A VPC provides an isolated network boundary for the application.

The network design should support application traffic, service-to-service communication, and controlled outbound connectivity.

**Key concepts:**

- VPC CIDR planning.
- Availability Zones.
- Subnet segmentation.
- Route tables.
- DNS support and hostnames.
- Network isolation.

#### Example: Provisioning the VPC

**Step-by-step workflow:**

1. Define a VPC CIDR range.
2. Enable DNS support.
3. Enable DNS hostnames.
4. Create subnets across multiple Availability Zones.
5. Associate subnets with the correct route tables.
6. Export the VPC and subnet IDs.

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.20.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "vprofile-vpc"
  }
}
```

**Expected result:** A dedicated network environment for the VProfile platform.

### 4.3 Designing Public and Private Subnets

Subnet placement is a major security decision.

Public-facing infrastructure should be separated from application workloads and data services.

**Key concepts:**

- Public subnets host internet-facing load balancers.
- Private application subnets host ECS tasks.
- Private data subnets host databases and internal services.
- Subnet routing determines network reachability.
- Multi-AZ placement improves availability.

#### Example: Designing Three Network Tiers

**Step-by-step workflow:**

1. Create public subnets in two Availability Zones.
2. Create private application subnets in the same zones.
3. Create private data subnets.
4. Attach the internet gateway to the VPC.
5. Associate public subnets with the internet-facing route table.
6. Associate private subnets with private route tables.
7. Place resources according to their exposure requirements.

**Expected result:** A network with clearly separated entry, application, and data layers.

---

## 5. AWS Networking and Security

A working application is not necessarily a secure application.

Network routing and access permissions must be designed so that each component can communicate only with the services it requires.

### 5.1 Internet Gateway, NAT Gateway, and Routing

Internet Gateways and NAT Gateways serve different networking purposes.

An Internet Gateway enables resources with suitable public routing and addressing to communicate with the internet.

A NAT Gateway allows resources in private subnets to initiate outbound internet connections without accepting unsolicited inbound connections.

**Key concepts:**

- Internet Gateway attachment.
- Public route tables.
- NAT Gateway placement.
- Private route tables.
- NAT availability and cost.
- VPC endpoints as alternatives for supported AWS services.

#### Example: Providing Outbound Access to ECS Tasks

**Step-by-step workflow:**

1. Create an Internet Gateway.
2. Create a public route table.
3. Add a default route to the Internet Gateway.
4. Deploy NAT Gateway infrastructure in public subnets.
5. Configure private route tables to use the NAT Gateway.
6. Associate private application subnets with those route tables.
7. Test outbound access from an ECS task.

**Expected result:** Private application workloads can retrieve external dependencies without being directly internet-accessible.

For production, evaluate NAT Gateway redundancy, data-processing charges, and VPC endpoints.

### 5.2 Security Groups and Network Access Control

Security groups act as stateful virtual firewalls for AWS resources.

They should reflect application dependencies rather than allowing unrestricted access.

**Key concepts:**

- Inbound and outbound rules.
- Security group references.
- Application port restrictions.
- Database access restrictions.
- Stateful traffic handling.

#### Example: Allowing ALB-to-ECS Communication

**Step-by-step workflow:**

1. Create a security group for the ALB.
2. Permit inbound HTTPS traffic from approved clients.
3. Create a security group for ECS tasks.
4. Permit the application port only from the ALB security group.
5. Create a database security group.
6. Permit MySQL traffic only from the ECS task security group.
7. Remove unnecessary access rules.

**Expected result:** Application traffic follows an explicitly defined network path.

### 5.3 IAM Roles, Policies, and Least Privilege

IAM determines what AWS resources an identity can access.

ECS uses different roles for task execution and application runtime permissions.

Confusing these roles can create security problems and deployment failures.

**Key concepts:**

- Task execution role.
- Task role.
- IAM trust policies.
- Managed and inline policies.
- Least-privilege access.
- Resource-level permissions.

#### Example: Separating ECS Roles

**Step-by-step workflow:**

1. Create an ECS task execution role.
2. Allow the ECS task execution service to assume it.
3. Grant permissions required for image retrieval, log delivery, and supported secret retrieval.
4. Create a separate task role.
5. Grant the application only the AWS API permissions it needs.
6. Attach the roles to the task definition.
7. Validate access from a running task.

**Expected result:** ECS infrastructure operations and application permissions are separated.

---

## 6. Containerization with Docker

Docker packages the application and its runtime dependencies into a portable image.

This makes the application easier to test, distribute, and deploy consistently.

### 6.1 Understanding the Application Container

A container image contains the application runtime, libraries, configuration defaults, and application files.

The container should be designed to run predictably in different environments.

**Key concepts:**

- Images versus containers.
- Container processes.
- Environment variables.
- Container ports.
- Persistent data outside the container.
- Container health and shutdown behavior.

#### Example: Preparing the VProfile Application

**Step-by-step workflow:**

1. Clone the application repository.
2. Inspect the application build process.
3. Identify runtime dependencies.
4. Identify configuration values that must be supplied at runtime.
5. Identify the application listening port.
6. Identify the health-check endpoint.
7. Separate application files from persistent data.

**Expected result:** A clear understanding of what the application container requires to run.

### 6.2 Building and Optimizing Docker Images

A production image should be small, reproducible, and secure.

Multi-stage builds can separate build dependencies from runtime dependencies.

**Key concepts:**

- Dockerfile instructions.
- Base image selection.
- Multi-stage builds.
- Layer caching.
- `.dockerignore`.
- Non-root execution.
- Image reproducibility.

#### Example: Building the Application Image

**Step-by-step workflow:**

1. Create or review the Dockerfile.
2. Select a supported base image.
3. Copy the application source into the build stage.
4. Install dependencies.
5. Build the application.
6. Copy only required runtime artifacts into the final image.
7. Run the application as a non-root user where supported.

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/vprofile-app.jar app.jar

EXPOSE 8080

USER 10001

ENTRYPOINT ["java", "-jar", "app.jar"]
```

The example assumes the application has already been built into the specified JAR file. Adapt the Java version, artifact name, and runtime configuration to the actual project.

Build the image:

```bash
docker build -t vprofile-app:local .
```

**Expected result:** A container image ready for local testing and registry publishing.

### 6.3 Testing and Scanning Container Images

A successful image build does not prove that the application works correctly.

Test the container before publishing it to the registry.

**Key concepts:**

- Container startup validation.
- Port mapping.
- Application health checks.
- Vulnerability scanning.
- Image provenance.
- Immutable image tags.

#### Example: Validating the Container Locally

**Step-by-step workflow:**

1. Start the container.
2. Map the application port.
3. Inspect the container status.
4. Review application logs.
5. Test the application endpoint.
6. Run an image vulnerability scan.
7. Fix critical findings before release.

```bash
docker run -d \
  --name vprofile-test \
  -p 8080:8080 \
  vprofile-app:local

docker ps

docker logs vprofile-test

curl -i http://localhost:8080/
```

**Expected result:** A tested image with known runtime behavior and a documented security status.

---

## 7. Amazon ECR and Container Image Delivery

Amazon Elastic Container Registry (ECR) provides private storage for Docker and OCI-compatible container images.

ECR connects the image build process to ECS deployment.

### 7.1 Creating and Securing an ECR Repository

An ECR repository stores versioned application images.

Repository configuration should support controlled access, image scanning, and lifecycle management.

**Key concepts:**

- Private ECR repositories.
- Repository policies.
- Image scanning.
- Encryption.
- Lifecycle policies.
- Immutable tags.

#### Example: Creating an ECR Repository

**Step-by-step workflow:**

1. Define an ECR repository in Terraform.
2. Enable image scanning according to the selected scanning configuration.
3. Configure encryption.
4. Apply an appropriate repository policy.
5. Export the repository URL.
6. Validate repository access.

```hcl
resource "aws_ecr_repository" "vprofile" {
  name                 = "vprofile-app"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}
```

**Expected result:** A private image repository ready to receive application releases.

### 7.2 Tagging and Pushing Images

Image tags identify specific application releases.

Using only the `latest` tag makes it difficult to identify exactly which image is running in production.

**Key concepts:**

- AWS account and region.
- ECR registry authentication.
- Image tagging.
- Image digest.
- Release traceability.

#### Example: Publishing an Image to ECR

**Step-by-step workflow:**

1. Retrieve the AWS account ID.
2. Construct the ECR registry URL.
3. Authenticate Docker.
4. Tag the local image.
5. Push the image.
6. Verify the uploaded image.

```bash
AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account --output text)

REGION=ap-south-1
REPOSITORY=vprofile-app

ECR_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/${REPOSITORY}"

aws ecr get-login-password --region "$REGION" |
  docker login \
    --username AWS \
    --password-stdin "$AWS_ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com"

docker tag vprofile-app:local "$ECR_URI:v1.0.0"

docker push "$ECR_URI:v1.0.0"
```

**Expected result:** The application image is available in ECR for ECS deployment.

### 7.3 Image Versioning and Lifecycle Management

Image versioning connects deployments to application source code.

A release should be traceable to a Git commit, build process, and image digest.

**Key concepts:**

- Semantic versioning.
- Commit-based tags.
- Immutable releases.
- Image digests.
- Lifecycle policies.
- Retention of rollback versions.

#### Example: Managing Application Releases

**Step-by-step workflow:**

1. Generate a release identifier from the Git commit.
2. Build the Docker image.
3. Tag the image with the release identifier.
4. Push it to ECR.
5. Record the image digest.
6. Update the ECS task definition to reference the exact release.
7. Retain previous images according to the rollback policy.

**Expected result:** Every deployment can be traced to a specific application version.

---

## 8. Deploying Applications with Amazon ECS Fargate

Amazon ECS is a container orchestration service.

Fargate provides serverless compute for containers, eliminating the need to provision and maintain ECS worker instances.

### 8.1 Understanding ECS Clusters and Fargate

ECS organizes application workloads through clusters, task definitions, and services.

A task definition describes how containers should run. An ECS service maintains the desired number of running tasks.

**Key concepts:**

- ECS clusters.
- Task definitions.
- Tasks and services.
- Fargate launch type.
- CPU and memory allocation.
- Desired task count.

#### Example: Designing the ECS Deployment

**Step-by-step workflow:**

1. Create an ECS cluster.
2. Define the application container.
3. Configure CPU and memory.
4. Specify the ECR image.
5. Define application ports.
6. Configure logging.
7. Associate the execution and task roles.
8. Create an ECS service.

**Expected result:** An ECS cluster capable of running the VProfile application without managing container hosts.

### 8.2 Configuring Task Definitions and Services

Task definitions are versioned deployment specifications.

They contain container configuration, resource allocation, environment variables, secrets references, logging, and networking settings.

**Key concepts:**

- Container definitions.
- CPU and memory.
- Environment variables.
- Secrets injection.
- Health checks.
- Logging configuration.
- Task execution and runtime roles.

#### Example: Defining an ECS Task

**Step-by-step workflow:**

1. Create an ECS task definition in Terraform.
2. Specify Fargate compatibility.
3. Reference the ECR image.
4. Define container CPU and memory requirements.
5. Configure the application port.
6. Configure CloudWatch logging.
7. Reference secrets securely.
8. Register the task definition.

**Expected result:** A versioned ECS task definition that describes how the application should run.

### 8.3 Deploying Applications in Private Subnets

Fargate tasks should generally remain in private subnets when an internet-facing ALB provides the application entry point.

The task requires appropriate network access to retrieve its image, publish logs, retrieve secrets, and communicate with dependencies.

**Key concepts:**

- `awsvpc` network mode.
- Private subnet placement.
- Security group association.
- NAT Gateway or VPC endpoints.
- ALB target registration.
- ECS service health.

#### Example: Deploying the ECS Service

**Step-by-step workflow:**

1. Select the private application subnets.
2. Associate the ECS task security group.
3. Set public IP assignment to disabled.
4. Configure the desired task count.
5. Associate the ALB target group.
6. Configure the container port mapping.
7. Deploy the ECS service.
8. Inspect task status and service events.

**Expected result:** The application runs privately and receives external traffic only through the load balancer.

---

## 9. Application Load Balancing and HTTPS

The Application Load Balancer is the public entry point for the application.

It distributes incoming requests across healthy ECS tasks.

### 9.1 Configuring an Application Load Balancer

An ALB operates at the application layer and supports HTTP-aware routing.

It integrates with ECS through target groups.

**Key concepts:**

- Internet-facing ALB.
- Listeners.
- Target groups.
- Target registration.
- Availability Zones.
- Security group integration.

#### Example: Creating an ALB

**Step-by-step workflow:**

1. Create an ALB security group.
2. Permit inbound HTTPS traffic.
3. Create the ALB in public subnets.
4. Create an IP-type target group for Fargate tasks.
5. Configure the application port.
6. Associate the target group with the ECS service.
7. Validate target registration.

**Expected result:** A public entry point that routes requests to application tasks.

### 9.2 Configuring TLS with AWS Certificate Manager

HTTPS protects data while it travels between clients and the application endpoint.

AWS Certificate Manager provides managed TLS certificates for supported AWS services.

**Key concepts:**

- Domain ownership validation.
- DNS validation.
- ACM certificate lifecycle.
- TLS listeners.
- HTTP-to-HTTPS redirection.
- Certificate renewal.

#### Example: Enabling HTTPS

**Step-by-step workflow:**

1. Request an ACM certificate for the application domain.
2. Add the DNS validation record.
3. Wait until ACM validates the domain.
4. Create an HTTPS listener on port 443.
5. Attach the certificate.
6. Forward requests to the application target group.
7. Configure an HTTP listener to redirect to HTTPS.

**Expected result:** Users access the application through an encrypted HTTPS connection.

For an ALB, the ACM certificate must be available in the same AWS region as the load balancer.

### 9.3 Health Checks, Routing, and Traffic Management

The load balancer uses health checks to identify available targets.

A healthy ECS task should be able to serve the expected application requests.

**Key concepts:**

- Health-check path.
- Expected response codes.
- Health-check interval.
- Healthy and unhealthy thresholds.
- Deregistration delay.
- ECS service health integration.

#### Example: Troubleshooting Unhealthy Targets

**Step-by-step workflow:**

1. Open the target group health status.
2. Identify unhealthy ECS task targets.
3. Review the reported health-check reason.
4. Verify the application port.
5. Test the health endpoint inside the application environment.
6. Check security group rules.
7. Review container logs.
8. Correct the application or network configuration.

**Expected result:** A functioning target group that routes requests only to healthy tasks.

---

## 10. Managing Application Data with Amazon RDS

Relational databases store structured application data.

Amazon RDS reduces operational overhead by managing database infrastructure, backups, maintenance, and supported recovery operations.

### 10.1 Deploying RDS MySQL

The VProfile application uses MySQL for transactional data.

The database should run in private subnets and accept connections only from authorized application workloads.

**Key concepts:**

- RDS DB instances.
- DB subnet groups.
- Database security groups.
- Storage configuration.
- Multi-AZ deployment.
- Automated backups.

#### Example: Provisioning RDS MySQL

**Step-by-step workflow:**

1. Create a database subnet group.
2. Select private data subnets across Availability Zones.
3. Create a dedicated database security group.
4. Permit MySQL traffic only from the application security group.
5. Provision the RDS instance.
6. Enable encryption and backups.
7. Store credentials securely.
8. Export the database endpoint.

**Expected result:** A private MySQL database ready for application connectivity.

### 10.2 Database Connectivity and Secret Management

Applications should not contain database credentials in source code or container images.

Credentials should be supplied securely at runtime.

**Key concepts:**

- AWS Secrets Manager.
- ECS secret references.
- IAM permissions.
- Database endpoints.
- DNS resolution.
- Connection pooling.

#### Example: Connecting ECS to RDS

**Step-by-step workflow:**

1. Store the database credentials in Secrets Manager.
2. Grant the ECS execution role the required secret retrieval permissions.
3. Reference the secret in the task definition.
4. Configure the database endpoint and port.
5. Deploy the task.
6. Review application startup logs.
7. Verify that the application establishes a database connection.

**Expected result:** The application connects to MySQL without embedding credentials in its image.

### 10.3 Backups, Restoration, and Database Reliability

Backups are useful only when restoration has been tested.

Database recovery should be treated as an operational procedure rather than an assumption.

**Key concepts:**

- Automated backups.
- Retention periods.
- Manual snapshots.
- Point-in-time recovery.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).

#### Example: Restoring a Database Snapshot

**Step-by-step workflow:**

1. Create or identify a valid database snapshot.
2. Restore the snapshot into a separate test database.
3. Verify database availability.
4. Validate schema and application data.
5. Test application connectivity.
6. Document the restoration duration.
7. Define the production recovery procedure.

**Expected result:** A tested database recovery process with known recovery characteristics.

---

## 11. Caching with Amazon ElastiCache

Caching reduces repeated database queries and improves application response times.

Memcached is a distributed in-memory caching system suitable for transient data.

### 11.1 Understanding Distributed Caching

A cache stores frequently accessed data temporarily.

Applications can retrieve data from memory rather than repeatedly querying a database.

**Key concepts:**

- Cache hit and miss.
- Cache expiration.
- Eviction.
- Cache invalidation.
- Distributed cache behavior.
- Cache consistency.

#### Example: Caching Product Information

**Step-by-step workflow:**

1. A user requests product information.
2. The application checks Memcached.
3. If the cache contains the product, return the cached result.
4. If not, retrieve the product from MySQL.
5. Store the result in Memcached.
6. Return the response.
7. Apply a suitable expiration policy.

**Expected result:** Frequently accessed data can be served without repeated database queries.

### 11.2 Deploying and Connecting to Memcached

ElastiCache provides managed caching infrastructure.

The cache should remain private and accept connections only from authorized application components.

**Key concepts:**

- Cache subnet groups.
- Memcached nodes.
- Cluster endpoints.
- Port 11211.
- Security groups.
- Multi-node cache behavior.

#### Example: Connecting ECS to Memcached

**Step-by-step workflow:**

1. Create an ElastiCache subnet group.
2. Select private data subnets.
3. Create a Memcached cluster or supported replication configuration appropriate to the workload.
4. Restrict inbound port 11211 to the ECS security group.
5. Retrieve the cache endpoint.
6. Supply the endpoint to the application configuration.
7. Test cache connectivity.

**Expected result:** The application can communicate with the private Memcached service.

### 11.3 Cache Monitoring and Failure Handling

A cache is generally not the authoritative source of application data.

Applications should handle cache failures without losing their underlying business data.

**Key concepts:**

- Cache hit ratio.
- Evictions.
- Memory usage.
- Connection counts.
- Latency.
- Cache fallback behavior.

#### Example: Handling a Cache Outage

**Step-by-step workflow:**

1. Detect an increase in cache connection failures.
2. Review ElastiCache metrics.
3. Verify network connectivity.
4. Confirm the application can still retrieve authoritative data from MySQL.
5. Apply rate limits or other protective measures if database load increases.
6. Restore cache connectivity.
7. Monitor recovery.

**Expected result:** A resilient application that can tolerate temporary cache unavailability.

---

## 12. Asynchronous Communication with Amazon MQ

Message queues allow application components to communicate without requiring immediate responses.

Amazon MQ provides managed message broker infrastructure, including RabbitMQ.

### 12.1 Understanding Message Queues

A producer publishes a message, and a consumer processes it later.

This reduces direct dependencies between application components.

**Key concepts:**

- Producers and consumers.
- Exchanges and queues.
- Routing keys.
- Message acknowledgements.
- Durable queues.
- Dead-letter queues.
- Retry handling.

#### Example: Processing an Order Asynchronously

**Step-by-step workflow:**

1. A customer submits an order.
2. The application validates the request.
3. The application publishes an order event to RabbitMQ.
4. A background consumer receives the message.
5. The consumer processes the order.
6. The consumer acknowledges successful processing.
7. Failed messages follow the defined retry or dead-letter policy.

**Expected result:** Order processing can continue independently of the original user request.

### 12.2 Deploying RabbitMQ with Amazon MQ

Amazon MQ reduces the operational work required to manage a RabbitMQ broker.

The broker should be placed in private networking and protected through authentication and security groups.

**Key concepts:**

- Broker deployment.
- Private connectivity.
- Broker credentials.
- AMQP protocol.
- TLS encryption.
- High availability.
- Broker monitoring.

#### Example: Connecting ECS to RabbitMQ

**Step-by-step workflow:**

1. Provision an Amazon MQ RabbitMQ broker.
2. Select an appropriate deployment mode.
3. Configure private network access.
4. Store broker credentials in Secrets Manager.
5. Allow the ECS security group to access the required broker port.
6. Configure the application connection endpoint.
7. Deploy the application.
8. Verify message publishing and consumption.

**Expected result:** Application components communicate through a managed message broker.

### 12.3 Message Reliability and Troubleshooting

Message delivery requires careful handling.

A consumer may process a message and fail before acknowledging it, causing the message to be delivered again.

Applications should therefore be designed for safe retries.

**Key concepts:**

- At-least-once delivery.
- Idempotent consumers.
- Acknowledgement behavior.
- Retry policies.
- Dead-letter queues.
- Queue depth monitoring.

#### Example: Troubleshooting a Growing Queue

**Step-by-step workflow:**

1. Detect an increasing queue depth.
2. Inspect the consumer status.
3. Review application logs.
4. Verify broker connectivity.
5. Check message processing errors.
6. Inspect retry and dead-letter behavior.
7. Restore consumer capacity.
8. Confirm the queue returns to normal levels.

**Expected result:** A message-processing system that can recover from temporary consumer failures.

---

## 13. Search Infrastructure with Amazon OpenSearch

Search engines support full-text search, filtering, and analytics over application data.

OpenSearch provides managed search infrastructure on AWS.

### 13.1 Understanding Search and Indexing

Search infrastructure is different from a transactional relational database.

Instead of retrieving records through relational queries, applications search indexed documents.

**Key concepts:**

- Documents and indexes.
- Mapping and field types.
- Indexing pipelines.
- Search queries.
- Refresh intervals.
- Index lifecycle management.

#### Example: Searching a Product Catalog

**Step-by-step workflow:**

1. Retrieve product data from the application's authoritative database.
2. Transform the data into searchable documents.
3. Index the documents in OpenSearch.
4. Submit a search query.
5. Return matching documents to the application.
6. Update the index when product information changes.

**Expected result:** The application can perform efficient text-based product searches.

### 13.2 Deploying and Securing OpenSearch

OpenSearch domains should be designed according to expected data volume, query workload, and availability requirements.

Private network access and authentication are essential.

**Key concepts:**

- Domain configuration.
- Instance sizing.
- Storage capacity.
- VPC deployment.
- Encryption.
- Fine-grained access control.
- Network and IAM policies.

#### Example: Provisioning a Private OpenSearch Domain

**Step-by-step workflow:**

1. Define the OpenSearch domain.
2. Select supported instance types and storage.
3. Place the domain in private subnets.
4. Configure encryption at rest and in transit.
5. Define domain access policies.
6. Restrict network access to authorized application components.
7. Store any required credentials securely.
8. Validate application connectivity.

**Expected result:** A private search service accessible only through approved application paths.

### 13.3 Index Management and Operational Monitoring

Search performance depends on index design and resource availability.

Large indexing operations and inefficient queries can increase resource consumption.

**Key concepts:**

- Cluster health.
- Index size.
- Shard allocation.
- Query latency.
- JVM memory pressure.
- Storage utilization.
- Snapshot and recovery procedures.

#### Example: Investigating Slow Search Queries

**Step-by-step workflow:**

1. Detect increased application search latency.
2. Inspect OpenSearch cluster health.
3. Review CPU, memory, and storage metrics.
4. Identify expensive search queries.
5. Inspect index mappings and shard distribution.
6. Optimize queries or index configuration.
7. Validate response times again.

**Expected result:** Better search performance and improved visibility into the search platform.

---

## 14. Persistent File Storage with Amazon EFS

Containers are designed to be replaceable.

Data that must survive task replacement should not exist only inside the container filesystem.

Amazon EFS provides shared network file storage that can be mounted by supported ECS Fargate tasks.

### 14.1 Understanding Shared File Storage

EFS provides a shared filesystem accessible across multiple compute resources.

It is useful when application components need access to common files.

**Key concepts:**

- Shared storage.
- NFS protocol.
- File systems and mount targets.
- Access points.
- POSIX permissions.
- Encryption.

#### Example: Identifying Persistent Application Data

**Step-by-step workflow:**

1. Review the application filesystem.
2. Identify files that must survive container replacement.
3. Separate temporary files from persistent files.
4. Determine whether shared access is required.
5. Select an appropriate EFS storage design.
6. Define permissions and ownership.

**Expected result:** A clear storage strategy that avoids losing important data when ECS tasks are replaced.

### 14.2 Configuring EFS and Network Access

EFS uses mount targets to provide network access from VPC subnets.

Security groups should restrict NFS access to authorized clients.

**Key concepts:**

- EFS file systems.
- Mount targets.
- NFS port 2049.
- Security group relationships.
- Encryption.
- Access points.

#### Example: Creating an EFS File System

**Step-by-step workflow:**

1. Create an EFS file system.
2. Enable encryption.
3. Create mount targets in the required Availability Zones.
4. Configure an EFS security group.
5. Permit NFS traffic from the ECS task security group.
6. Create an access point if application-specific permissions are required.
7. Validate mount connectivity.

**Expected result:** A shared filesystem available through private VPC networking.

### 14.3 Mounting EFS in ECS Fargate

ECS task definitions support EFS volumes.

The task must have the appropriate network connectivity and permissions.

**Key concepts:**

- ECS volume configuration.
- EFS access points.
- Transit encryption.
- IAM authorization.
- Container mount paths.
- POSIX identity.

#### Example: Mounting EFS in a Fargate Task

**Step-by-step workflow:**

1. Define an EFS volume in the task definition.
2. Reference the EFS file system.
3. Configure the access point if required.
4. Enable transit encryption.
5. Define the container mount point.
6. Configure the required task permissions.
7. Deploy the task.
8. Verify that files remain available after task replacement.

**Expected result:** Application data persists outside the container lifecycle.

---

## 15. Ansible for Infrastructure Configuration

Terraform and Ansible solve different problems.

Terraform manages infrastructure resources, while Ansible automates configuration and operational tasks on supported systems.

### 15.1 Understanding Ansible Architecture

Ansible uses an agentless automation model for many common infrastructure tasks.

It connects to managed systems using supported connection methods, such as SSH or AWS Systems Manager integrations.

**Key concepts:**

- Control node.
- Managed hosts.
- Inventory.
- Playbooks.
- Modules.
- Roles.
- Idempotency.

#### Example: Running a Basic Ansible Playbook

**Step-by-step workflow:**

1. Install Ansible on the control node.
2. Define the managed hosts.
3. Create a playbook.
4. Add the required configuration tasks.
5. Execute the playbook.
6. Review the result.

```yaml
---
- name: Verify monitoring hosts
  hosts: monitoring
  become: true

  tasks:
    - name: Check operating system
      ansible.builtin.command: uname -a
      changed_when: false
```

**Expected result:** A repeatable automation workflow that can execute configuration tasks on managed systems.

### 15.2 Creating Roles, Inventories, and Playbooks

As automation grows, organizing tasks into reusable roles becomes important.

Roles separate configuration responsibilities and simplify maintenance.

**Key concepts:**

- Static and dynamic inventories.
- Role directory structure.
- Variables and defaults.
- Templates.
- Handlers.
- Tags.
- Reusable playbooks.

#### Example: Creating a Monitoring Role

**Step-by-step workflow:**

1. Create a role named `monitoring`.
2. Define default variables.
3. Create installation tasks.
4. Add configuration templates.
5. Add handlers for service restarts.
6. Include the role in a playbook.
7. Execute it against the monitoring hosts.

```text
ansible/
├── inventory/
│   └── hosts.yml
├── playbooks/
│   └── monitoring.yml
└── roles/
    └── monitoring/
        ├── defaults/
        ├── tasks/
        ├── templates/
        └── handlers/
```

**Expected result:** Reusable configuration automation that can be applied consistently to multiple systems.

### 15.3 Integrating Ansible with AWS and SSM

AWS Systems Manager provides management capabilities for supported EC2 instances without requiring traditional inbound SSH access.

Ansible can use supported connection integrations to automate systems managed through AWS.

**Key concepts:**

- SSM managed instances.
- Instance profiles.
- Systems Manager Agent.
- Ansible AWS collections.
- Dynamic AWS inventory.
- Session Manager.
- Controlled remote execution.

#### Example: Managing an EC2 Monitoring Host

**Step-by-step workflow:**

1. Provision an EC2 monitoring host through Terraform.
2. Attach an IAM instance profile with the required SSM permissions.
3. Ensure the SSM Agent is installed and operational.
4. Confirm the instance appears as a managed node.
5. Configure the appropriate Ansible inventory or SSM connection plugin.
6. Run an Ansible playbook.
7. Validate the installed monitoring services.

**Expected result:** Monitoring infrastructure can be configured through automation without relying on publicly exposed SSH access.

---

## 16. Monitoring and Observability

Monitoring helps engineers understand whether infrastructure and applications are operating correctly.

Observability combines metrics, logs, and traces to support investigation of complex failures.

### 16.1 Prometheus and Grafana

Prometheus collects time-series metrics from configured targets.

Grafana provides dashboards and visualization.

**Key concepts:**

- Metrics and labels.
- Prometheus scraping.
- Exporters.
- PromQL.
- Grafana dashboards.
- Metric retention.

#### Example: Monitoring an EC2 Host

**Step-by-step workflow:**

1. Install Node Exporter on a supported EC2 monitoring target.
2. Configure Prometheus to scrape the exporter.
3. Validate that the target is healthy.
4. Query CPU and memory metrics.
5. Import or create a Grafana dashboard.
6. Verify that the metrics appear correctly.

**Expected result:** A dashboard showing infrastructure resource utilization.

For ECS Fargate, use supported CloudWatch and container telemetry integrations rather than assuming Node Exporter can run directly on the underlying Fargate host.

### 16.2 Centralized Logging with Loki and FireLens

Logs provide detailed information about application behavior.

FireLens integrates ECS container logging with supported log destinations, including Fluent Bit-based pipelines.

Loki can provide centralized log storage and querying when deployed with an appropriate ingestion and storage architecture.

**Key concepts:**

- Container stdout and stderr.
- FireLens log routing.
- Fluent Bit.
- Loki labels.
- Log retention.
- Structured logging.
- Correlation between logs and metrics.

#### Example: Collecting ECS Application Logs

**Step-by-step workflow:**

1. Configure the application to write logs to stdout and stderr.
2. Add a FireLens log router container to the ECS task definition.
3. Configure the Fluent Bit pipeline.
4. Define an approved log destination.
5. Configure the destination credentials and network access.
6. Deploy the ECS service.
7. Generate application traffic.
8. Verify that logs arrive at the configured destination.

**Expected result:** Application logs can be searched centrally rather than manually retrieved from individual containers.

### 16.3 Alertmanager, CloudWatch, and Operational Alerts

Dashboards help engineers understand system behavior, but alerts are needed to identify conditions requiring action.

Alerting should focus on meaningful symptoms rather than generating notifications for every metric fluctuation.

**Key concepts:**

- CloudWatch metrics.
- Prometheus alert rules.
- Alertmanager routing.
- Notification channels.
- Alert severity.
- Deduplication and grouping.
- Runbook references.

#### Example: Alerting on ECS Service Health

**Step-by-step workflow:**

1. Identify critical application availability metrics.
2. Create CloudWatch alarms for relevant service conditions.
3. Define Prometheus alerts for supported monitoring targets.
4. Configure Alertmanager routing where Prometheus alerting is used.
5. Connect notifications to an approved destination such as Slack.
6. Test the alert by generating a controlled failure.
7. Verify that the notification includes useful diagnostic information.

**Expected result:** Engineers receive actionable notifications when application or infrastructure health deteriorates.

---

## 17. DNS and External Application Access

DNS connects a human-readable domain name to the application's public endpoint.

The ALB provides the endpoint, while the DNS provider manages the domain record.

### 17.1 Understanding DNS Resolution

DNS translates domain names into records that clients can use to locate services.

A CNAME record maps one hostname to another hostname.

**Key concepts:**

- DNS zones.
- A and AAAA records.
- CNAME records.
- TTL.
- DNS propagation.
- Load balancer DNS names.

#### Example: Understanding the Request Path

**Step-by-step workflow:**

1. A user enters the application domain.
2. The DNS resolver queries the configured DNS provider.
3. The provider returns the CNAME target.
4. The client resolves the ALB hostname.
5. The client establishes an HTTPS connection.
6. The ALB forwards the request to a healthy ECS task.

**Expected result:** A clear understanding of how external users reach a privately deployed application.

### 17.2 Configuring GoDaddy CNAME Records

GoDaddy can host the DNS zone for a custom domain.

The application hostname can point to the AWS load balancer DNS name using a CNAME record.

**Key concepts:**

- DNS record configuration.
- Hostname selection.
- CNAME target.
- TTL.
- DNS validation records.
- ACM certificate validation.

#### Example: Publishing the Application Domain

**Step-by-step workflow:**

1. Retrieve the ALB DNS name.
2. Open the domain's DNS management interface.
3. Create a CNAME record for the application hostname.
4. Set the target to the ALB DNS name.
5. Save the record.
6. Wait for DNS propagation.
7. Query the hostname to verify resolution.

```bash
dig app.example.com CNAME

nslookup app.example.com
```

**Expected result:** The application hostname resolves to the intended ALB endpoint.

The ALB DNS name is a suitable CNAME target for a subdomain. For a zone apex, use a DNS provider feature that supports alias or equivalent records rather than assuming a standard CNAME is valid there.

### 17.3 Validating HTTPS and Application Availability

A correct DNS record does not guarantee that the application is available.

The certificate, listener, target group, security groups, and ECS service must all be functioning.

**Key concepts:**

- DNS resolution.
- TLS certificate validity.
- ALB listener configuration.
- Target group health.
- Application response codes.
- End-to-end testing.

#### Example: Validating the Complete Application Path

**Step-by-step workflow:**

1. Resolve the application hostname.
2. Inspect the certificate.
3. Send an HTTPS request.
4. Verify the expected HTTP response.
5. Check the ALB target group.
6. Check ECS service events.
7. Review application logs if the request fails.

```bash
curl -Iv https://app.example.com

curl -sS -o /dev/null \
  -w "%{http_code}\n" \
  https://app.example.com
```

**Expected result:** The complete external application path works through DNS, TLS, ALB, and ECS.

---

## 18. Production Operations and Reliability

Deploying the application is only the beginning.

A production environment must be monitored, scaled, recovered, and maintained throughout its lifecycle.

### 18.1 Scaling ECS Services

Application traffic changes over time.

ECS services can scale the desired number of tasks based on configured policies and metrics.

**Key concepts:**

- Desired task count.
- Minimum and maximum capacity.
- CPU utilization.
- Memory utilization.
- Request-based scaling.
- Scaling cooldowns.
- Availability across Availability Zones.

#### Example: Configuring ECS Service Auto Scaling

**Step-by-step workflow:**

1. Define the minimum task count.
2. Define the maximum task count.
3. Register the ECS service as a scalable target.
4. Select an appropriate scaling metric.
5. Configure a target tracking policy.
6. Generate test traffic.
7. Observe scaling activity.
8. Verify that tasks register as healthy ALB targets.

**Expected result:** ECS adjusts application capacity according to workload demand.

### 18.2 Deployment Rollback and Incident Response

A deployment can introduce bugs, increase latency, or make an application unavailable.

A rollback strategy should be prepared before production deployment.

**Key concepts:**

- ECS task definition revisions.
- Deployment circuit breaker.
- Automatic rollback.
- Previous image versions.
- Incident severity.
- Root-cause analysis.
- Deployment validation.

#### Example: Rolling Back a Failed Application Release

**Step-by-step workflow:**

1. Detect that the new release is failing health checks.
2. Inspect ECS service deployment events.
3. Identify the previous known-good task definition revision.
4. Confirm that the previous container image is still available.
5. Update the ECS service to use the previous revision.
6. Monitor target group health.
7. Verify application functionality.
8. Document the failure and corrective actions.

**Expected result:** The service returns to a known-good application version.

### 18.3 Backup, Recovery, and Disaster Preparedness

Disaster recovery requires more than creating backups.

The team must understand how to restore infrastructure and application data within acceptable time limits.

**Key concepts:**

- Backup frequency.
- Recovery Time Objective.
- Recovery Point Objective.
- RDS snapshots.
- EFS backup strategy.
- OpenSearch snapshots.
- Terraform reproducibility.
- Recovery testing.

#### Example: Testing a Recovery Procedure

**Step-by-step workflow:**

1. Identify critical application data.
2. Review backup policies.
3. Create or identify valid recovery points.
4. Restore the database into a separate environment.
5. Restore file data where required.
6. Recreate supporting infrastructure from Terraform.
7. Deploy the application.
8. Validate application behavior.
9. Record recovery time and data loss characteristics.

**Expected result:** A documented and tested recovery procedure rather than an unverified backup assumption.

---

## 19. Security, Cost Optimization, and Governance

Production infrastructure must balance security, reliability, and cost.

A technically functional environment can still be unsuitable if it exposes sensitive resources or generates unnecessary expenses.

### 19.1 Protecting Credentials and Application Secrets

Credentials should never be committed to Git or embedded in container images.

Secrets management should be integrated into the application deployment workflow.

**Key concepts:**

- AWS Secrets Manager.
- Systems Manager Parameter Store.
- IAM-based access.
- Secret rotation.
- Environment variable exposure.
- Encryption.
- Audit logging.

#### Example: Rotating a Database Credential

**Step-by-step workflow:**

1. Store the database credential in Secrets Manager.
2. Define an appropriate rotation strategy.
3. Ensure the application can retrieve the current credential.
4. Rotate the database credential through the approved procedure.
5. Update the secret.
6. Redeploy or refresh application tasks as required.
7. Verify database connectivity.
8. Review audit records.

**Expected result:** Credentials can be updated without modifying application source code or rebuilding the container image.

### 19.2 Security Auditing and Infrastructure Governance

Security must be continuously evaluated.

Infrastructure changes should be reviewed before they reach production.

**Key concepts:**

- IAM policy reviews.
- Security group audits.
- Encryption requirements.
- CloudTrail auditing.
- AWS Config.
- Image vulnerability scanning.
- Terraform validation and policy checks.
- Change approval.

#### Example: Performing an Infrastructure Security Review

**Step-by-step workflow:**

1. Review public and private subnet placement.
2. Identify resources with public network exposure.
3. Review security group rules.
4. Inspect IAM permissions.
5. Verify encryption settings.
6. Review container image scan findings.
7. Check secrets management practices.
8. Document and remediate identified risks.

**Expected result:** A repeatable security review process for the application platform.

### 19.3 AWS Cost Analysis and Resource Optimization

AWS costs are influenced by compute, storage, network traffic, managed services, and operational choices.

Cost optimization should consider actual workload requirements rather than simply selecting the smallest resources.

**Key concepts:**

- ECS Fargate CPU and memory allocation.
- NAT Gateway charges.
- ALB costs.
- RDS instance sizing.
- ElastiCache capacity.
- OpenSearch storage and compute.
- EFS storage classes.
- CloudWatch log retention.
- Data transfer charges.

#### Example: Reviewing Monthly Infrastructure Costs

**Step-by-step workflow:**

1. Open AWS Cost Explorer.
2. Filter costs by project tags.
3. Group costs by AWS service.
4. Identify expensive or unused resources.
5. Review ECS task CPU and memory utilization.
6. Review database and cache capacity.
7. Review NAT Gateway traffic and VPC endpoint opportunities.
8. Adjust resource sizing where appropriate.
9. Repeat the analysis after the changes.

**Expected result:** Better cost visibility and infrastructure aligned with actual workload demand.

---

## 20. Final Project: Deploying and Operating VProfile

The final project combines all previous chapters into a practical implementation.

The goal is not merely to create AWS resources. It is to build a platform that can be deployed, validated, monitored, and maintained.

### 20.1 Implementing the Complete Deployment

This exercise brings together Terraform, Docker, ECR, ECS, Ansible, and AWS managed services.

**Key concepts:**

- Infrastructure dependencies.
- Deployment sequencing.
- Reusable automation.
- Secure configuration.
- Application validation.
- Operational readiness.

#### Example: Full VProfile Deployment

**Step-by-step workflow:**

1. Prepare the AWS account and toolchain.
2. Create the Terraform remote backend.
3. Provision the VPC and subnet architecture.
4. Create security groups and IAM roles.
5. Provision RDS, ElastiCache, Amazon MQ, OpenSearch, and EFS as required by the application.
6. Build and test the Docker image.
7. Publish the image to ECR.
8. Create the ECS cluster and task definition.
9. Deploy the ECS service in private subnets.
10. Configure the ALB and target group.
11. Request and validate the ACM certificate.
12. Configure DNS records.
13. Deploy and configure monitoring components.
14. Run end-to-end application tests.

**Expected result:** A complete VProfile application environment deployed through an automated and documented workflow.

### 20.2 Testing Failure Scenarios

A production-ready platform must be tested under failure conditions.

Controlled failure testing helps engineers understand dependencies and recovery behavior.

**Key concepts:**

- Application task failure.
- Database connectivity failure.
- Cache unavailability.
- Message broker problems.
- Unhealthy ALB targets.
- Monitoring failures.
- Recovery validation.

#### Example: Simulating an ECS Task Failure

**Step-by-step workflow:**

1. Deploy the application with multiple tasks.
2. Confirm that all targets are healthy.
3. Stop one ECS task through a controlled test procedure.
4. Observe ECS service events.
5. Verify that ECS starts a replacement task.
6. Confirm that the ALB continues routing traffic to healthy targets.
7. Review monitoring alerts and application logs.
8. Document the recovery behavior.

**Expected result:** A demonstrated understanding of ECS service self-healing and application availability.

### 20.3 Documentation and Project Handover

Infrastructure automation is valuable only when other engineers can understand and operate it.

Documentation should explain architecture, dependencies, deployment, troubleshooting, and recovery.

**Key concepts:**

- Architecture diagrams.
- Repository documentation.
- Deployment instructions.
- Configuration references.
- Operational runbooks.
- Troubleshooting procedures.
- Known limitations.

#### Example: Preparing a Production Handover

**Step-by-step workflow:**

1. Document the AWS architecture.
2. Describe the Terraform module structure.
3. Document required variables and configuration.
4. Explain the Docker build and ECR publishing process.
5. Document ECS deployment and rollback.
6. Describe monitoring dashboards and alerts.
7. Create troubleshooting runbooks.
8. Document backup and recovery procedures.
9. Record known limitations and operational costs.

**Expected result:** A maintainable project that another engineer can deploy, troubleshoot, and operate.

---

# Appendix A: Essential Terraform Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the working directory and providers. |
| `terraform fmt` | Formats Terraform configuration files. |
| `terraform validate` | Validates configuration syntax and consistency. |
| `terraform plan` | Previews infrastructure changes. |
| `terraform apply` | Applies the planned changes. |
| `terraform destroy` | Destroys managed resources. |
| `terraform output` | Displays configured outputs. |
| `terraform state list` | Lists resources tracked in state. |
| `terraform providers` | Displays provider requirements. |

**Recommended workflow:**

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

Always review the plan before applying infrastructure changes.

# Appendix B: Essential Ansible Commands

| Command | Purpose |
|---|---|
| `ansible --version` | Displays the Ansible version. |
| `ansible-inventory --list` | Displays inventory information. |
| `ansible all -m ping` | Tests connectivity to managed hosts. |
| `ansible-playbook site.yml` | Executes a playbook. |
| `ansible-playbook site.yml --check` | Performs a check-mode execution. |
| `ansible-playbook site.yml --syntax-check` | Checks playbook syntax. |
| `ansible-playbook site.yml --list-tasks` | Lists playbook tasks. |

# Appendix C: Essential AWS CLI Commands

```bash
# Verify AWS identity
aws sts get-caller-identity

# List ECS clusters
aws ecs list-clusters

# List ECS services
aws ecs list-services \
  --cluster vprofile-cluster

# Describe ECS service
aws ecs describe-services \
  --cluster vprofile-cluster \
  --services vprofile-service

# List running tasks
aws ecs list-tasks \
  --cluster vprofile-cluster

# Describe an RDS instance
aws rds describe-db-instances

# List ECR repositories
aws ecr describe-repositories

# List ECR images
aws ecr list-images \
  --repository-name vprofile-app

# List load balancers
aws elbv2 describe-load-balancers

# List target groups
aws elbv2 describe-target-groups
```

# Appendix D: Troubleshooting Checklist

Use this checklist when the application is unavailable or behaves unexpectedly.

| Area | Investigation |
|---|---|
| DNS | Does the application hostname resolve correctly? |
| TLS | Is the certificate valid and attached to the listener? |
| ALB | Is the listener forwarding to the correct target group? |
| Target group | Are ECS targets healthy? |
| ECS service | Are desired tasks running? |
| ECS task | Did the container start successfully? |
| ECR | Can ECS retrieve the intended image? |
| IAM | Do task roles have the required permissions? |
| Networking | Are routes and security groups correct? |
| RDS | Can the application connect to MySQL? |
| ElastiCache | Is the cache endpoint reachable? |
| Amazon MQ | Can the application publish and consume messages? |
| OpenSearch | Is the domain healthy and accessible? |
| EFS | Can the task mount the filesystem? |
| Logging | Are application logs reaching the configured destination? |
| Monitoring | Are metrics and alerts working? |

## A Practical Troubleshooting Workflow

When an application request fails, investigate from the outside inward:

1. Verify DNS resolution.
2. Verify HTTPS and certificate validity.
3. Inspect ALB listener configuration.
4. Check target group health.
5. Review ECS service events.
6. Inspect stopped-task reasons.
7. Review container logs.
8. Test application dependencies.
9. Verify IAM permissions and network access.
10. Confirm recovery after applying the fix.

This method helps isolate failures systematically instead of changing several infrastructure components at once.

---

# Conclusion

Building a production-style application platform on AWS is an exercise in understanding how infrastructure, networking, security, application deployment, and operations fit together.

Terraform provides repeatable infrastructure provisioning. Docker packages the application. ECR distributes container images. ECS Fargate runs the workloads. AWS managed services provide databases, caching, messaging, search, and storage. Ansible automates configuration, while Prometheus, Grafana, Loki, CloudWatch, and alerting integrations improve operational visibility.

The most important lesson is that deploying an application is only one part of the engineering responsibility.

A mature DevOps engineer must also understand:

- Why the architecture is designed in a particular way.
- How services communicate.
- Where security boundaries exist.
- How to identify the root cause of failures.
- How to recover from unsuccessful deployments.
- How to validate backups and restoration.
- How to monitor performance and control costs.

**The ultimate objective is not simply to deploy infrastructure. It is to build a platform that is repeatable, secure, observable, resilient, and maintainable.**

Keep learning, keep automating, and keep building practical solutions.

