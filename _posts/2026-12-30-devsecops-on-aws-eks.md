---
{% raw %}
title: "DevSecOps: Build and Operate an End-to-End CI/CD Platform on AWS EKS"
date: 2026-12-30 07:00:00 +0100
categories: [DevOps, DevSecOps, Kubernetes]
tags: [devsecops, aws, eks, kubernetes, terraform, github-actions, docker, argocd, gitops, cicd, security]
description: "A practical, enterprise-oriented guide to building, securing, deploying, and operating an end-to-end CI/CD platform on Amazon EKS."
---

# DevSecOps: Build and Operate an End-to-End CI/CD Platform on AWS EKS

Modern software delivery is no longer just about writing code and deploying applications. Engineering teams must build reliable delivery pipelines, provision infrastructure automatically, protect application workloads, and continuously monitor production environments.

This course explores how these capabilities work together through a practical project: deploying a pharmaceutical application on Amazon Elastic Kubernetes Service (EKS).

The goal is not simply to learn individual tools. It is to understand the complete delivery lifecycle, how each component communicates with the others, and how to troubleshoot problems when something goes wrong.

By the end of this course, you will understand how to:

- Build automated CI/CD pipelines using GitHub Actions.
- Provision AWS infrastructure using Terraform.
- Build, test, scan, and publish Docker images.
- Deploy containerized applications to Amazon EKS.
- Implement GitOps-based deployments using Argo CD.
- Manage Dev, QA, and production environments.
- Integrate security into the software delivery lifecycle.
- Troubleshoot Kubernetes and deployment failures.
- Monitor applications and infrastructure.
- Operate and improve an enterprise-grade delivery platform.

---

## Table of Contents

- [1. Understanding DevSecOps and the End-to-End Delivery Lifecycle](#1-understanding-devsecops-and-the-end-to-end-delivery-lifecycle)
  - [1.1 What Is DevSecOps?](#11-what-is-devsecops)
  - [1.2 Understanding the Software Delivery Lifecycle](#12-understanding-the-software-delivery-lifecycle)
  - [1.3 DevSecOps Architecture and Toolchain Integration](#13-devsecops-architecture-and-toolchain-integration)
- [2. Preparing the AWS and Development Environment](#2-preparing-the-aws-and-development-environment)
  - [2.1 AWS Fundamentals for DevSecOps Engineers](#21-aws-fundamentals-for-devsecops-engineers)
  - [2.2 Installing and Configuring Development Tools](#22-installing-and-configuring-development-tools)
  - [2.3 Repository Structure and Branching Strategy](#23-repository-structure-and-branching-strategy)
- [3. Infrastructure as Code with Terraform](#3-infrastructure-as-code-with-terraform)
  - [3.1 Terraform Fundamentals and Project Structure](#31-terraform-fundamentals-and-project-structure)
  - [3.2 Provisioning AWS Infrastructure](#32-provisioning-aws-infrastructure)
  - [3.3 Terraform State and Environment Management](#33-terraform-state-and-environment-management)
- [4. Containerization with Docker](#4-containerization-with-docker)
  - [4.1 Understanding Application Containerization](#41-understanding-application-containerization)
  - [4.2 Building Optimized and Secure Docker Images](#42-building-optimized-and-secure-docker-images)
  - [4.3 Managing Images with Amazon ECR](#43-managing-images-with-amazon-ecr)
- [5. Building CI Pipelines with GitHub Actions](#5-building-ci-pipelines-with-github-actions)
  - [5.1 Understanding GitHub Actions Architecture](#51-understanding-github-actions-architecture)
  - [5.2 Building Automated Build and Test Pipelines](#52-building-automated-build-and-test-pipelines)
  - [5.3 Branching, Environments, and Release Management](#53-branching-environments-and-release-management)
- [6. Integrating Security into CI/CD](#6-integrating-security-into-cicd)
  - [6.1 Source Code and Dependency Security](#61-source-code-and-dependency-security)
  - [6.2 Container and Infrastructure Security](#62-container-and-infrastructure-security)
  - [6.3 Secrets, Identity, and Supply Chain Security](#63-secrets-identity-and-supply-chain-security)
- [7. Kubernetes and Amazon EKS Architecture](#7-kubernetes-and-amazon-eks-architecture)
  - [7.1 Kubernetes Architecture Fundamentals](#71-kubernetes-architecture-fundamentals)
  - [7.2 Understanding Amazon EKS](#72-understanding-amazon-eks)
  - [7.3 Deploying and Configuring an EKS Cluster](#73-deploying-and-configuring-an-eks-cluster)
- [8. Deploying Applications to Kubernetes](#8-deploying-applications-to-kubernetes)
  - [8.1 Kubernetes Workloads and Application Resources](#81-kubernetes-workloads-and-application-resources)
  - [8.2 Configuration, Secrets, and Persistent Storage](#82-configuration-secrets-and-persistent-storage)
  - [8.3 Networking, Ingress, and Application Availability](#83-networking-ingress-and-application-availability)
- [9. GitOps and Continuous Delivery with Argo CD](#9-gitops-and-continuous-delivery-with-argo-cd)
  - [9.1 Understanding GitOps Principles](#91-understanding-gitops-principles)
  - [9.2 Argo CD Architecture and Application Synchronization](#92-argo-cd-architecture-and-application-synchronization)
  - [9.3 Environment Promotion and Rollbacks](#93-environment-promotion-and-rollbacks)
- [10. Operating, Monitoring, and Troubleshooting EKS](#10-operating-monitoring-and-troubleshooting-eks)
  - [10.1 Kubernetes Health and Observability](#101-kubernetes-health-and-observability)
  - [10.2 Troubleshooting Real-World Deployment Problems](#102-troubleshooting-real-world-deployment-problems)
  - [10.3 Scaling, Reliability, and Operational Maintenance](#103-scaling-reliability-and-operational-maintenance)
- [11. Real-World Project: Pharmaceutical Application Deployment](#11-real-world-project-pharmaceutical-application-deployment)
  - [11.1 Designing the Application and Infrastructure](#111-designing-the-application-and-infrastructure)
  - [11.2 Implementing the Complete Delivery Pipeline](#112-implementing-the-complete-delivery-pipeline)
  - [11.3 Validating the Deployment and Handling Failures](#113-validating-the-deployment-and-handling-failures)
- [12. Advanced DevSecOps Practices and Production Readiness](#12-advanced-devsecops-practices-and-production-readiness)
  - [12.1 Policy as Code and Compliance](#121-policy-as-code-and-compliance)
  - [12.2 Disaster Recovery and Business Continuity](#122-disaster-recovery-and-business-continuity)
  - [12.3 Continuous Improvement and DevSecOps Maturity](#123-continuous-improvement-and-devsecops-maturity)
- [13. Practical Projects and Challenges](#13-practical-projects-and-challenges)
- [14. Final Knowledge Check and Interview Preparation](#14-final-knowledge-check-and-interview-preparation)

---

## 1. Understanding DevSecOps and the End-to-End Delivery Lifecycle

Before implementing individual tools, it is important to understand the engineering process they support.

DevSecOps combines development, operations, and security into one continuous delivery approach. Instead of treating security as a final checkpoint, security becomes part of every stage of software development.

### 1.1 What Is DevSecOps?

DevSecOps extends traditional DevOps by integrating security into the entire software delivery lifecycle.

Developers, platform engineers, operations teams, and security specialists collaborate to deliver software that is both reliable and secure.

Security activities should happen continuously, not only before production releases.

**Key concepts:**

- **Shift Left:** Identify vulnerabilities early during development.
- **Automation:** Integrate testing, scanning, and validation into pipelines.
- **Continuous Feedback:** Provide developers with immediate information about failures and security risks.
- **Shared Responsibility:** Make security an engineering responsibility across teams.
- **Continuous Improvement:** Use operational findings to improve future releases.

#### Example: Introducing Security into an Application Pipeline

Imagine a pharmaceutical application that manages product information and customer orders.

A developer introduces a new API endpoint. Without automated security checks, vulnerable dependencies or insecure application code could reach production.

A DevSecOps workflow reduces this risk.

**Step-by-step workflow:**

1. A developer creates a feature branch.
2. The developer commits the application changes.
3. A pull request triggers the CI pipeline.
4. Automated tests validate the application.
5. Static Application Security Testing (SAST) checks the source code.
6. Software Composition Analysis (SCA) checks third-party dependencies.
7. The pipeline builds a Docker image.
8. The image is scanned for known vulnerabilities.
9. Only approved builds continue to the deployment stage.

**Real-world value:**

- Security issues are discovered earlier.
- Vulnerable software is less likely to reach production.
- Developers receive actionable feedback.
- Security becomes repeatable and measurable.

### 1.2 Understanding the Software Delivery Lifecycle

The software delivery lifecycle describes how an application moves from source code to a running production workload.

Understanding this lifecycle is essential because every tool in a DevSecOps platform has a specific responsibility.

A typical workflow looks like this:

`Code → Commit → Build → Test → Scan → Package → Publish → Deploy → Monitor`

**Important stages:**

- **Development:** Engineers write and maintain application code.
- **Source Control:** Git records changes and supports collaboration.
- **Continuous Integration:** Automated pipelines build and test changes.
- **Artifact Management:** Container images are stored in a registry.
- **Continuous Delivery:** Approved application versions are deployed.
- **Operations:** Applications are monitored and maintained.

#### Example: Following a Code Change from Development to Production

A developer fixes a problem in the pharmaceutical application's order service.

**Step-by-step workflow:**

1. The developer modifies the order service.
2. The changes are pushed to GitHub.
3. GitHub Actions starts the CI workflow.
4. Unit tests validate the updated functionality.
5. Security tools inspect the source code and dependencies.
6. Docker builds a new application image.
7. The image is published to Amazon ECR.
8. The deployment repository is updated with the new image version.
9. Argo CD detects the Git change.
10. Argo CD synchronizes the desired state with Amazon EKS.
11. Kubernetes starts the updated application pods.
12. Monitoring tools verify application health.

**Real-world value:**

The engineer can trace the complete journey of a change and identify where a failure occurred instead of treating deployment as one mysterious operation.

### 1.3 DevSecOps Architecture and Toolchain Integration

A successful DevSecOps platform depends on clearly defined responsibilities and reliable communication between tools.

The tools should not operate as isolated systems. They must form a coordinated delivery architecture.

**Core components:**

- **GitHub:** Source code and collaboration.
- **GitHub Actions:** CI automation.
- **Terraform:** Infrastructure provisioning.
- **Docker:** Application containerization.
- **Amazon ECR:** Container image storage.
- **Amazon EKS:** Kubernetes application platform.
- **Argo CD:** GitOps-based continuous delivery.
- **Security scanners:** Vulnerability and configuration analysis.
- **Monitoring tools:** Application and infrastructure observability.

#### Example: Understanding the Complete Toolchain

Consider an application running on EKS with three environments: Development, QA, and Production.

**Step-by-step workflow:**

1. Terraform provisions the AWS infrastructure.
2. Developers commit application code to GitHub.
3. GitHub Actions builds and tests the application.
4. Security scanners inspect the application and its dependencies.
5. Docker packages the application.
6. Amazon ECR stores the resulting image.
7. The deployment repository receives the approved image reference.
8. Argo CD monitors the deployment repository.
9. Argo CD synchronizes Kubernetes manifests.
10. Kubernetes deploys the application.
11. Monitoring tools collect operational information.

**Real-world value:**

Each tool has a defined responsibility, making the architecture easier to maintain, troubleshoot, and extend.

---

## 2. Preparing the AWS and Development Environment

A reliable implementation starts with a properly configured development environment and an understanding of the target cloud platform.

Before building the application pipeline, engineers must prepare the necessary tools, identities, repositories, and AWS resources.

### 2.1 AWS Fundamentals for DevSecOps Engineers

Amazon Web Services provides the infrastructure required to run the application platform.

For this project, the most important services are networking, compute, identity, storage, and container registries.

**Important AWS services:**

- **VPC:** Provides network isolation.
- **Subnets:** Separate public and private resources.
- **IAM:** Controls identities and permissions.
- **EC2:** Provides compute capacity for Kubernetes worker nodes.
- **EKS:** Provides managed Kubernetes control-plane services.
- **ECR:** Stores Docker images.
- **S3:** Stores Terraform state and other objects.
- **CloudWatch:** Provides logs, metrics, and operational information.

#### Example: Preparing an AWS Account for the Project

Assume the application will run in an AWS region with separate public and private subnets.

**Step-by-step workflow:**

1. Create or select an AWS account for the project.
2. Choose the deployment region.
3. Configure an IAM identity for engineering operations.
4. Enable multi-factor authentication.
5. Configure AWS CLI access using an approved authentication method.
6. Define a VPC address range.
7. Plan public and private subnet ranges.
8. Identify required security groups and network access rules.
9. Establish a budget and cost-monitoring alerts.

Example CLI verification:

```bash
aws sts get-caller-identity
aws configure list
aws ec2 describe-regions
```

**Real-world value:**

A clear account and network foundation reduces configuration errors and helps prevent accidental exposure of infrastructure.

### 2.2 Installing and Configuring Development Tools

A consistent local environment makes development and troubleshooting more predictable.

The project requires tools for source control, infrastructure provisioning, containerization, and Kubernetes administration.

**Required tools:**

- Git
- AWS CLI
- Terraform
- Docker
- kubectl
- Helm
- eksctl (optional)
- GitHub account
- Code editor such as Visual Studio Code

#### Example: Preparing an Ubuntu Development Machine

**Step-by-step workflow:**

1. Update the operating system.

```bash
sudo apt update
sudo apt upgrade -y
```

2. Install Git.

```bash
sudo apt install git -y
git --version
```

3. Install Docker using the official Docker installation instructions.

4. Install AWS CLI using the official AWS installation procedure.

5. Install Terraform using the official HashiCorp repository.

6. Install kubectl using the official Kubernetes installation instructions.

7. Verify the tools.

```bash
git --version
docker --version
aws --version
terraform version
kubectl version --client
```

8. Authenticate with AWS using an approved identity mechanism.

**Real-world value:**

A standardized workstation allows engineers to reproduce project operations and troubleshoot issues consistently.

### 2.3 Repository Structure and Branching Strategy

Repository organization is an important part of maintainable DevSecOps architecture.

Application code, infrastructure code, and Kubernetes deployment definitions have different responsibilities and may require different approval processes.

A practical repository structure could be:

```text
devsecops-platform/
├── application/
│   ├── src/
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
│
├── infrastructure/
│   ├── modules/
│   ├── environments/
│   │   ├── dev/
│   │   ├── qa/
│   │   └── prod/
│   └── main.tf
│
├── deployment/
│   ├── base/
│   └── overlays/
│       ├── dev/
│       ├── qa/
│       └── prod/
│
└── .github/
    └── workflows/
```

**Important concepts:**

- **Feature branches:** Isolate individual development changes.
- **Pull requests:** Provide review and approval workflows.
- **Protected branches:** Prevent unauthorized changes.
- **Environment separation:** Maintain independent deployment configurations.
- **Version control:** Track infrastructure and application changes.

#### Example: Implementing a Branching Strategy

**Step-by-step workflow:**

1. Create a main branch for approved application code.
2. Create feature branches for individual changes.
3. Require pull requests before merging.
4. Run automated tests on pull requests.
5. Require approval before merging into the main branch.
6. Deploy approved changes to Development.
7. Promote validated versions to QA.
8. Require additional approval for Production.

Example:

```bash
git checkout -b feature/order-validation

git add .
git commit -m "Add order validation"

git push -u origin feature/order-validation
```

**Real-world value:**

A controlled branching strategy improves collaboration, traceability, and release reliability.

---

## 3. Infrastructure as Code with Terraform

Manually creating cloud resources through a web console is difficult to reproduce and maintain.

Terraform solves this problem by allowing engineers to describe infrastructure using configuration files.

Infrastructure becomes version-controlled, reviewable, and repeatable.

### 3.1 Terraform Fundamentals and Project Structure

Terraform uses declarative configuration to describe the desired infrastructure state.

Instead of writing instructions for every individual AWS operation, engineers define the resources they want Terraform to manage.

**Important Terraform concepts:**

- **Provider:** Connects Terraform to a platform such as AWS.
- **Resource:** Defines infrastructure objects.
- **Variable:** Makes configuration reusable.
- **Output:** Exposes useful information after deployment.
- **Module:** Groups reusable infrastructure definitions.
- **State:** Records Terraform's understanding of managed infrastructure.

#### Example: Creating an AWS Resource Group Equivalent

AWS does not provide Azure-style Resource Groups. A practical AWS implementation uses resource tagging and logical organization.

For example, define a consistent project identity using tags.

```hcl
provider "aws" {
  region = "eu-central-1"
}

resource "aws_s3_bucket" "project_storage" {
  bucket = "devsecops-project-storage-example"

  tags = {
    Project     = "PharmaApplication"
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

**Step-by-step workflow:**

1. Create a Terraform project directory.
2. Define the AWS provider.
3. Create the required resource.
4. Add project and environment tags.
5. Initialize Terraform.
6. Validate the configuration.
7. Preview the changes.
8. Apply the configuration.

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

**Real-world value:**

Infrastructure definitions can be reviewed and reproduced instead of depending on undocumented manual changes.

### 3.2 Provisioning AWS Infrastructure

The application requires a network foundation and a Kubernetes platform.

Terraform can manage the major infrastructure components, including the VPC, subnets, routing, IAM roles, security groups, EKS cluster, and managed node groups.

**Infrastructure components:**

- VPC and subnet architecture.
- Internet and NAT gateways.
- Route tables.
- Security groups.
- IAM roles and policies.
- EKS control plane.
- Managed node groups.
- ECR repositories.

#### Example: Provisioning the EKS Infrastructure

**Step-by-step workflow:**

1. Define the AWS provider.
2. Create the VPC.
3. Create public and private subnets across multiple Availability Zones.
4. Configure routing.
5. Create the EKS cluster IAM role.
6. Define the EKS cluster.
7. Create the worker node IAM role.
8. Configure managed node groups.
9. Create an ECR repository.
10. Run Terraform validation and planning.
11. Review the infrastructure changes.
12. Apply the configuration.

A production-oriented design should normally place worker nodes in private subnets and expose applications through controlled ingress infrastructure.

**Real-world value:**

Terraform creates a consistent foundation for development, QA, and production environments.

### 3.3 Terraform State and Environment Management

Terraform state connects configuration files to real infrastructure.

Without state management, Terraform cannot reliably determine which resources it already manages.

For team environments, state should be stored remotely with appropriate access control and locking.

**Important practices:**

- Use remote state storage.
- Enable state locking.
- Encrypt state at rest.
- Restrict access to state files.
- Separate environments.
- Protect production changes.
- Avoid storing secrets directly in Terraform configuration.

#### Example: Managing Terraform State with Amazon S3

**Step-by-step workflow:**

1. Create a dedicated S3 bucket for Terraform state.
2. Enable versioning.
3. Enable encryption.
4. Configure appropriate IAM permissions.
5. Configure the Terraform backend.
6. Initialize the backend.
7. Confirm that state is stored remotely.
8. Test the workflow with another authorized engineer.

Example backend configuration:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "pharma/dev/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

**Real-world value:**

Centralized state management enables collaboration while reducing the risk of conflicting infrastructure changes.

---

## 4. Containerization with Docker

Containerization packages an application and its runtime dependencies into a portable image.

This makes application deployment more consistent across development machines, CI pipelines, and Kubernetes clusters.

### 4.1 Understanding Application Containerization

A container provides an isolated execution environment for an application.

Docker images contain the application, its dependencies, and the instructions required to start it.

**Important concepts:**

- **Dockerfile:** Defines how an image is built.
- **Image:** Immutable application package.
- **Container:** Running instance of an image.
- **Registry:** Stores and distributes images.
- **Layer:** A reusable component of an image.
- **Tag:** Identifies a particular image reference.

#### Example: Containerizing the Pharmaceutical Application

Assume the application contains a Node.js API.

**Step-by-step workflow:**

1. Create the application.
2. Define its dependencies.
3. Create a Dockerfile.
4. Build the image.
5. Start the container.
6. Test the API endpoint.
7. Inspect application logs.
8. Stop the container.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

Build and run:

```bash
docker build -t pharma-api:dev .

docker run -d \
  --name pharma-api \
  -p 3000:3000 \
  pharma-api:dev
```

**Real-world value:**

The same application image can be tested locally and deployed to EKS without rebuilding the application for every environment.

### 4.2 Building Optimized and Secure Docker Images

A container image should be small, predictable, and secure.

Large images increase storage requirements and may contain unnecessary software packages or vulnerabilities.

**Important practices:**

- Use trusted base images.
- Prefer minimal runtime images.
- Use multi-stage builds.
- Avoid running as root.
- Exclude unnecessary files.
- Pin dependencies.
- Scan images for vulnerabilities.
- Never store credentials inside images.

#### Example: Improving a Production Dockerfile

**Step-by-step workflow:**

1. Separate build dependencies from runtime dependencies.
2. Use a multi-stage Dockerfile.
3. Install only required production packages.
4. Create a non-root application user.
5. Copy only the necessary application files.
6. Build the image.
7. Scan the image.
8. Test the container using the non-root user.

Example:

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

USER appuser

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

**Real-world value:**

A smaller and more secure image reduces unnecessary attack surface and improves deployment efficiency.

### 4.3 Managing Images with Amazon ECR

Amazon Elastic Container Registry provides private image storage for AWS container workloads.

ECR integrates with Docker and EKS, making it a natural registry for the project.

**Important concepts:**

- Repository creation.
- Image tagging.
- Authentication.
- Image pushing and pulling.
- Lifecycle policies.
- Image scanning.

#### Example: Publishing an Image to Amazon ECR

**Step-by-step workflow:**

1. Create an ECR repository.
2. Authenticate Docker with ECR.
3. Build the application image.
4. Tag the image with the repository address.
5. Push the image.
6. Verify that the image exists in ECR.
7. Reference the image in Kubernetes manifests.

Example:

```bash
AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account --output text)

AWS_REGION=eu-central-1
REPOSITORY=pharma-api

aws ecr create-repository \
  --repository-name "$REPOSITORY" \
  --region "$AWS_REGION"

aws ecr get-login-password \
  --region "$AWS_REGION" |
docker login \
  --username AWS \
  --password-stdin \
  "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

docker tag pharma-api:dev \
  "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$REPOSITORY:v1.0.0"

docker push \
  "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$REPOSITORY:v1.0.0"
```

**Real-world value:**

ECR provides a centralized and access-controlled location for application images used by Kubernetes workloads.

---

## 5. Building CI Pipelines with GitHub Actions

Continuous Integration automates the process of validating application changes.

Instead of relying on developers to remember every test and build command, GitHub Actions executes predefined workflows whenever specific repository events occur.

### 5.1 Understanding GitHub Actions Architecture

GitHub Actions uses workflows to automate software delivery tasks.

A workflow contains jobs, and each job contains individual steps.

**Important components:**

- **Workflow:** Defines an automated process.
- **Event:** Triggers the workflow.
- **Runner:** Executes the jobs.
- **Job:** Groups related steps.
- **Step:** Executes a command or action.
- **Artifact:** Stores generated files.
- **Secret:** Provides protected configuration values.

#### Example: Creating Your First CI Workflow

**Step-by-step workflow:**

1. Create a GitHub repository.
2. Add the application source code.
3. Create a `.github/workflows` directory.
4. Add a workflow YAML file.
5. Configure the workflow to run on pushes and pull requests.
6. Add dependency installation.
7. Execute automated tests.
8. Review the workflow results in GitHub Actions.

Example:

```yaml
name: Application CI

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

**Real-world value:**

Every relevant code change receives automated validation before it can move further through the delivery lifecycle.

### 5.2 Building Automated Build and Test Pipelines

A production-oriented CI pipeline should validate more than whether an application compiles.

It should include automated testing, code quality checks, security scanning, and container image creation.

**Typical pipeline stages:**

1. Source checkout.
2. Dependency installation.
3. Code linting.
4. Unit testing.
5. Integration testing.
6. Security scanning.
7. Docker image build.
8. Container image scanning.
9. Artifact publishing.

#### Example: Building a CI Pipeline for the Order Service

**Step-by-step workflow:**

1. Trigger the workflow when a pull request is created.
2. Download the source code.
3. Install application dependencies.
4. Execute linting.
5. Run unit tests.
6. Scan dependencies.
7. Build the Docker image.
8. Scan the image.
9. Publish the image only after successful validation.

**Real-world value:**

The pipeline provides an automated quality gate and prevents many application defects from reaching the deployment stage.

### 5.3 Branching, Environments, and Release Management

Not every application change should automatically reach production.

Engineering teams need controlled release processes that support development, testing, approval, and production deployment.

**Important concepts:**

- Feature branches.
- Pull request approvals.
- Protected branches.
- Environment-specific configuration.
- Release tags.
- Deployment approvals.
- Immutable image versions.

#### Example: Promoting an Application from Development to Production

**Step-by-step workflow:**

1. A developer creates a feature branch.
2. The CI pipeline validates the changes.
3. The pull request is reviewed and approved.
4. The changes are merged into the main branch.
5. A new image is built and published.
6. The Development environment receives the image.
7. QA engineers validate the application.
8. An approved release is promoted to Production.
9. The deployment repository is updated.
10. Argo CD deploys the approved version.

**Real-world value:**

Environment promotion provides a controlled path from development to production without losing release traceability.

---

## 6. Integrating Security into CI/CD

Security must be integrated into the pipeline rather than added as an afterthought.

A DevSecOps implementation uses automated security checks to identify vulnerabilities in source code, dependencies, infrastructure definitions, and container images.

### 6.1 Source Code and Dependency Security

Application source code and third-party libraries can introduce security vulnerabilities.

Static Application Security Testing analyzes source code, while Software Composition Analysis identifies vulnerable or outdated dependencies.

**Important techniques:**

- SAST.
- SCA.
- Secret detection.
- Code quality analysis.
- Dependency version management.
- Security quality gates.

#### Example: Detecting Vulnerable Application Dependencies

**Step-by-step workflow:**

1. Add dependency scanning to the CI pipeline.
2. Install application dependencies.
3. Execute a dependency audit.
4. Review reported vulnerabilities.
5. Identify affected packages.
6. Update vulnerable dependencies.
7. Run application tests.
8. Re-run the security scan.

For a Node.js application:

```bash
npm audit
npm audit fix
npm test
```

**Real-world value:**

Vulnerable libraries can be detected before the application is released.

### 6.2 Container and Infrastructure Security

Container images and infrastructure configurations must also be validated.

A secure application image does not automatically guarantee a secure Kubernetes deployment.

**Important techniques:**

- Container image scanning.
- Infrastructure-as-Code scanning.
- Kubernetes manifest scanning.
- Least-privilege permissions.
- Secure container runtime settings.
- Network isolation.
- Image provenance verification.

#### Example: Scanning a Docker Image Before Publishing

**Step-by-step workflow:**

1. Build the Docker image.
2. Execute an image vulnerability scan.
3. Review the findings.
4. Identify critical and high-severity vulnerabilities.
5. Update the base image or affected packages.
6. Rebuild the image.
7. Scan the image again.
8. Publish only images that satisfy the organization's security policy.

Tools that can support this workflow include Trivy, Grype, and other enterprise container-security platforms.

**Real-world value:**

Image scanning reduces the likelihood of deploying containers containing known vulnerabilities.

### 6.3 Secrets, Identity, and Supply Chain Security

Credentials and access tokens are attractive targets for attackers.

They should never be committed to Git repositories or embedded inside Docker images.

Modern DevSecOps platforms should use short-lived credentials and workload identities wherever possible.

**Important practices:**

- GitHub Actions secrets.
- AWS IAM roles.
- OpenID Connect (OIDC).
- EKS workload identity.
- AWS Secrets Manager.
- Kubernetes RBAC.
- Image signing and provenance.
- Protected release workflows.

#### Example: Authenticating GitHub Actions with AWS Using OIDC

**Step-by-step workflow:**

1. Create an IAM OIDC identity provider for GitHub Actions.
2. Define an IAM role for the deployment workflow.
3. Restrict the role trust policy to the intended repository and branch or environment.
4. Grant only the permissions required by the workflow.
5. Configure the workflow with the appropriate OIDC permissions.
6. Request temporary AWS credentials.
7. Use those credentials to access ECR or other approved AWS services.
8. Avoid long-lived AWS access keys in GitHub.

Example workflow authentication step:

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: ${{ secrets.AWS_DEPLOYMENT_ROLE_ARN }}
      aws-region: eu-central-1
```

**Real-world value:**

OIDC reduces dependence on long-lived credentials and improves control over automated access to cloud resources.

---

## 7. Kubernetes and Amazon EKS Architecture

Kubernetes provides the orchestration platform required to run containerized applications.

Amazon EKS provides a managed Kubernetes control plane integrated with AWS infrastructure and services.

Understanding the architecture is essential for deployment and troubleshooting.

### 7.1 Kubernetes Architecture Fundamentals

A Kubernetes cluster consists of a control plane and worker nodes.

The control plane manages the desired state of the cluster, while worker nodes execute application workloads.

**Control-plane components:**

- API Server.
- Scheduler.
- Controller Manager.
- etcd.

**Worker-node components:**

- Kubelet.
- Container runtime.
- Container networking components.
- Application pods.

#### Example: Understanding What Happens When You Deploy a Pod

**Step-by-step workflow:**

1. An engineer defines a Pod or Deployment in YAML.
2. The engineer runs `kubectl apply`.
3. The API Server validates the request.
4. The desired object is stored in the cluster state.
5. The scheduler selects a suitable worker node.
6. The kubelet receives the Pod specification.
7. The container runtime pulls the image.
8. The container starts.
9. Kubernetes continuously monitors the workload.
10. The controllers reconcile the actual state with the desired state.

**Real-world value:**

Understanding this process helps engineers identify whether a deployment problem originates in the API, scheduling, node, networking, or container runtime layer.

### 7.2 Understanding Amazon EKS

Amazon EKS is a managed Kubernetes service.

AWS operates the Kubernetes control plane, while customers manage their workloads and choose how worker capacity is provided.

**Important EKS components:**

- Managed Kubernetes control plane.
- Managed node groups.
- Fargate profiles, when appropriate.
- VPC networking.
- IAM integration.
- EKS add-ons.
- Cluster authentication and authorization.

**Important operational considerations:**

- Cluster version compatibility.
- Node group lifecycle.
- Network connectivity.
- IAM permissions.
- Kubernetes access management.
- Add-on versions.
- Cluster capacity.

#### Example: Understanding an EKS Application Deployment

**Step-by-step workflow:**

1. An engineer creates an EKS cluster.
2. Worker nodes are provisioned in private subnets.
3. The cluster is connected to AWS IAM.
4. Kubernetes networking is configured.
5. The engineer configures `kubectl` access.
6. An application Deployment is created.
7. Kubernetes schedules pods onto worker nodes.
8. The application becomes available through a Service and ingress infrastructure.

**Real-world value:**

Understanding the AWS-managed and customer-managed responsibilities makes EKS operations more predictable.

### 7.3 Deploying and Configuring an EKS Cluster

An EKS cluster requires more than creating a Kubernetes control plane.

The surrounding infrastructure, node capacity, access configuration, and network integrations must also be prepared.

**Important implementation tasks:**

- Create a VPC.
- Configure private and public subnets.
- Configure IAM roles.
- Create the EKS cluster.
- Configure managed node groups.
- Install required add-ons.
- Configure access permissions.
- Validate cluster health.

#### Example: Connecting to an Existing EKS Cluster

**Step-by-step workflow:**

1. Confirm that the EKS cluster exists.
2. Identify the AWS region and cluster name.
3. Configure the kubeconfig context.

```bash
aws eks update-kubeconfig \
  --region eu-central-1 \
  --name pharma-eks
```

4. Verify cluster connectivity.

```bash
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

5. Inspect system workloads.

```bash
kubectl get pods -n kube-system
```

6. Verify that worker nodes are Ready.
7. Check that required networking and storage add-ons are healthy.

**Real-world value:**

A validated cluster provides a stable foundation for application deployment and subsequent troubleshooting.

---

## 8. Deploying Applications to Kubernetes

Once the EKS cluster is available, the next task is to deploy application workloads.

Kubernetes provides resources for application scheduling, configuration, networking, storage, and availability.

### 8.1 Kubernetes Workloads and Application Resources

Kubernetes workloads are normally managed through higher-level resources instead of creating individual pods manually.

**Important resources:**

- Deployment.
- ReplicaSet.
- Pod.
- StatefulSet.
- DaemonSet.
- Job.
- CronJob.
- Service.

For stateless APIs, Deployments are usually a suitable starting point.

#### Example: Deploying the Pharmaceutical API

**Step-by-step workflow:**

1. Create a Kubernetes namespace.
2. Define an application Deployment.
3. Reference the ECR image.
4. Configure the desired replica count.
5. Define resource requests and limits.
6. Configure readiness and liveness probes.
7. Apply the manifest.
8. Verify pod health.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pharma-api
  namespace: pharma
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pharma-api
  template:
    metadata:
      labels:
        app: pharma-api
    spec:
      containers:
        - name: api
          image: ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/pharma-api:v1.0.0
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
```

**Real-world value:**

Deployments make application rollout, scaling, and recovery easier to manage.

### 8.2 Configuration, Secrets, and Persistent Storage

Applications require configuration values, credentials, and sometimes persistent data.

Kubernetes provides ConfigMaps and Secrets for configuration management, while PersistentVolumes and PersistentVolumeClaims support persistent storage.

**Important concepts:**

- ConfigMap.
- Secret.
- PersistentVolume.
- PersistentVolumeClaim.
- StorageClass.
- CSI driver.
- Encryption at rest.

#### Example: Separating Application Configuration from the Container Image

**Step-by-step workflow:**

1. Identify environment-specific configuration.
2. Create a ConfigMap for non-sensitive values.
3. Store sensitive values in an approved secret-management system.
4. Expose configuration to the application through environment variables or mounted files.
5. Deploy the application.
6. Verify that the application receives the expected configuration.
7. Test configuration changes in a non-production environment.

Example ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: pharma-config
  namespace: pharma
data:
  LOG_LEVEL: "info"
  APP_ENV: "production"
```

**Real-world value:**

Separating configuration from images makes application promotion between environments more consistent.

### 8.3 Networking, Ingress, and Application Availability

Kubernetes networking allows application components to communicate with one another and receive external traffic.

A Service provides a stable network endpoint for a group of pods.

Ingress or an alternative Gateway API implementation can provide external HTTP and HTTPS routing.

On EKS, AWS Load Balancer Controller is commonly used to integrate Kubernetes ingress resources with AWS load balancers.

**Important concepts:**

- ClusterIP.
- NodePort.
- LoadBalancer.
- Ingress.
- Gateway API.
- DNS.
- TLS termination.
- Network policies.

#### Example: Exposing the Pharmaceutical API

**Step-by-step workflow:**

1. Create a ClusterIP Service.
2. Select the application pods using labels.
3. Configure the appropriate ingress controller.
4. Define the hostname.
5. Configure HTTPS certificates.
6. Apply the ingress configuration.
7. Verify load balancer provisioning.
8. Test the external endpoint.

Example Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pharma-api
  namespace: pharma
spec:
  selector:
    app: pharma-api
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
```

**Real-world value:**

A stable service endpoint allows application replicas to change without requiring clients to know individual pod addresses.

---

## 9. GitOps and Continuous Delivery with Argo CD

Continuous Integration validates and packages application changes.

Continuous Delivery manages the controlled deployment of approved application versions.

Argo CD implements GitOps by continuously comparing the desired application configuration in Git with the actual state in Kubernetes.

### 9.1 Understanding GitOps Principles

GitOps uses Git as the source of truth for declarative infrastructure and application configuration.

Instead of manually changing production resources, engineers update version-controlled manifests.

A GitOps controller detects the change and reconciles the cluster.

**Core principles:**

- Declarative configuration.
- Version-controlled desired state.
- Automated reconciliation.
- Continuous drift detection.
- Auditable changes.
- Controlled promotion between environments.

#### Example: Managing Kubernetes Deployments Through Git

**Step-by-step workflow:**

1. Create a dedicated deployment repository.
2. Store Kubernetes manifests or Helm configurations in Git.
3. Define the Development environment.
4. Define the QA environment.
5. Define the Production environment.
6. Commit an application image update.
7. Let Argo CD detect the change.
8. Synchronize the target cluster.
9. Verify the resulting workload.

**Real-world value:**

Git provides a traceable history of application deployment changes and makes the desired state easier to understand.

### 9.2 Argo CD Architecture and Application Synchronization

Argo CD consists of multiple components that work together to monitor Git repositories and manage Kubernetes applications.

**Important components:**

- **API Server:** Provides the Argo CD API and user interface.
- **Repository Server:** Retrieves and generates application manifests.
- **Application Controller:** Compares desired and actual application states.
- **Redis:** Provides caching support.
- **Repo Credentials:** Allow access to approved repositories.

#### Example: Deploying an Application with Argo CD

**Step-by-step workflow:**

1. Install Argo CD in the EKS cluster.
2. Configure access to the deployment repository.
3. Create an Argo CD Application.
4. Define the repository URL.
5. Specify the deployment path.
6. Select the target cluster and namespace.
7. Enable the required synchronization policy.
8. Inspect the application status.
9. Confirm that Kubernetes resources match the desired Git state.

**Real-world value:**

Argo CD removes the need for pipelines to directly execute every Kubernetes deployment command.

### 9.3 Environment Promotion and Rollbacks

A reliable GitOps workflow should support controlled promotion and safe recovery.

Git should remain the authoritative source of the desired application state.

A Git revert is often the preferred rollback approach because it preserves deployment history and auditability.

**Important concepts:**

- Image version promotion.
- Environment-specific manifests.
- Pull request approvals.
- Automated synchronization.
- Manual synchronization.
- Git revert.
- Drift detection.

#### Example: Rolling Back a Failed Application Release

**Step-by-step workflow:**

1. Deploy version `v1.2.0`.
2. Observe that the new release causes application errors.
3. Investigate application logs and Kubernetes events.
4. Identify the last known good image version.
5. Revert the deployment repository to the previous image reference.
6. Push the approved Git change.
7. Allow Argo CD to detect the updated desired state.
8. Synchronize the application.
9. Verify that the previous version is running.
10. Confirm that application health has recovered.

**Real-world value:**

A Git-based rollback provides a transparent recovery process without introducing undocumented manual changes.

---

## 10. Operating, Monitoring, and Troubleshooting EKS

Deployment is not the end of the software delivery lifecycle.

Applications must be monitored continuously, and engineers need to understand how to diagnose failures across application, container, Kubernetes, and AWS infrastructure layers.

### 10.1 Kubernetes Health and Observability

Observability helps engineers understand what is happening inside a distributed system.

The three commonly discussed observability signals are metrics, logs, and traces.

**Important areas:**

- Pod and node health.
- Application logs.
- Kubernetes events.
- Resource utilization.
- Request latency.
- Error rates.
- Distributed tracing.
- Alerting.

Common tools include Amazon CloudWatch, Prometheus, Grafana, and OpenTelemetry-based platforms.

#### Example: Monitoring the Pharmaceutical API

**Step-by-step workflow:**

1. Enable application health endpoints.
2. Collect Kubernetes and application metrics.
3. Centralize application logs.
4. Create dashboards for CPU and memory utilization.
5. Monitor request rates and error rates.
6. Configure alerts for unhealthy workloads.
7. Investigate abnormal patterns.
8. Validate application recovery.

**Real-world value:**

Monitoring provides early warnings and helps teams understand the impact of application changes.

### 10.2 Troubleshooting Real-World Deployment Problems

Kubernetes errors often indicate that a specific stage of the deployment lifecycle has failed.

Engineers should use a structured diagnostic process rather than immediately restarting pods.

**Common problems:**

- ImagePullBackOff.
- CrashLoopBackOff.
- Pending pods.
- Failed readiness probes.
- Insufficient cluster capacity.
- Service endpoint problems.
- DNS resolution failures.
- Incorrect IAM permissions.

#### Example: Troubleshooting ImagePullBackOff

Imagine a new pharmaceutical API deployment remains in ImagePullBackOff.

**Step-by-step workflow:**

1. Inspect the pod status.

```bash
kubectl get pods -n pharma
```

2. Describe the affected pod.

```bash
kubectl describe pod POD_NAME -n pharma
```

3. Inspect the Events section.
4. Verify the ECR repository address.
5. Confirm that the image tag exists.
6. Check node or workload permissions for ECR image access.
7. Verify network connectivity to the registry.
8. Correct the image reference or access configuration.
9. Recheck the pod status.

**Real-world value:**

A systematic diagnostic workflow reduces recovery time and prevents unnecessary changes to healthy infrastructure.

### 10.3 Scaling, Reliability, and Operational Maintenance

Production applications must handle changing workloads and infrastructure failures.

Kubernetes provides mechanisms for scaling workloads and maintaining application availability.

**Important concepts:**

- Horizontal Pod Autoscaler.
- Cluster Autoscaler or Karpenter.
- Pod Disruption Budgets.
- Readiness and liveness probes.
- Rolling updates.
- Multi-AZ node groups.
- Capacity planning.
- Cluster upgrades.

#### Example: Scaling an Application During Increased Traffic

**Step-by-step workflow:**

1. Establish CPU and memory resource requests.
2. Configure application metrics.
3. Define an HPA.
4. Set minimum and maximum replica counts.
5. Configure scaling thresholds.
6. Generate test traffic.
7. Observe replica changes.
8. Confirm that application performance remains acceptable.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: pharma-api
  namespace: pharma
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: pharma-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

**Real-world value:**

Autoscaling helps applications respond to demand while reducing the need for manual capacity adjustments.

---

## 11. Real-World Project: Pharmaceutical Application Deployment

This section combines the concepts from the previous chapters into one practical implementation.

The objective is to build a repeatable delivery platform for a containerized pharmaceutical application running on Amazon EKS.

The project should include application deployment, infrastructure automation, security validation, GitOps, and operational monitoring.

### 11.1 Designing the Application and Infrastructure

Before implementing the pipeline, define the application architecture and infrastructure requirements.

A practical application might contain:

- Frontend service.
- Backend API.
- Authentication service.
- Product service.
- Order service.
- Database.
- Cache.
- Monitoring components.

The infrastructure should provide isolated network resources, secure workload access, and sufficient capacity.

#### Example: Designing the Project Architecture

**Step-by-step workflow:**

1. Identify application components.
2. Define communication between services.
3. Decide which services require persistent storage.
4. Design the AWS VPC.
5. Define public and private subnets.
6. Plan the EKS cluster and node groups.
7. Define the ECR repositories.
8. Plan the GitHub repositories.
9. Define Development, QA, and Production environments.
10. Document security and operational requirements.

**Real-world value:**

Architecture decisions made early reduce expensive redesign and improve deployment consistency.

### 11.2 Implementing the Complete Delivery Pipeline

This is the central implementation exercise.

The pipeline connects source control, automated validation, container packaging, image storage, and GitOps deployment.

#### Example: Building the End-to-End CI/CD Workflow

**Step-by-step workflow:**

1. A developer pushes code to GitHub.
2. GitHub Actions starts the CI workflow.
3. Dependencies are installed.
4. Linting and unit tests execute.
5. SAST and dependency scanning run.
6. Docker builds the application image.
7. The image is scanned.
8. GitHub Actions authenticates with AWS using OIDC.
9. The approved image is pushed to ECR.
10. The deployment repository is updated.
11. Argo CD detects the Git change.
12. Argo CD synchronizes the Kubernetes application.
13. Kubernetes performs the rollout.
14. Monitoring tools verify application health.

**Real-world value:**

The complete pipeline demonstrates how multiple DevOps and security tools cooperate to deliver an application safely.

### 11.3 Validating the Deployment and Handling Failures

A successful pipeline execution does not automatically prove that an application is production-ready.

Engineers must validate the application and test its behavior under failure conditions.

#### Example: Testing the Complete Deployment

**Step-by-step workflow:**

1. Verify that all application pods are running.
2. Confirm that readiness probes succeed.
3. Inspect Kubernetes Services.
4. Test the application endpoint.
5. Validate database connectivity.
6. Review application logs.
7. Check resource consumption.
8. Test application scaling.
9. Simulate a controlled application failure.
10. Validate recovery.
11. Revert a faulty release using Git.
12. Document the results.

Useful commands:

```bash
kubectl get pods -A
kubectl get deployments -n pharma
kubectl get services -n pharma
kubectl get events -n pharma --sort-by=.metadata.creationTimestamp
kubectl logs deployment/pharma-api -n pharma
kubectl describe deployment pharma-api -n pharma
```

**Real-world value:**

Testing failures as well as successful deployments develops the operational knowledge required to support production systems.

---

## 12. Advanced DevSecOps Practices and Production Readiness

A working CI/CD pipeline is a foundation, not the final destination.

Enterprise environments require stronger security controls, compliance evidence, disaster recovery capabilities, and continuous operational improvement.

### 12.1 Policy as Code and Compliance

Policy as Code allows engineering teams to define and enforce security and operational requirements automatically.

Instead of relying entirely on manual reviews, policies can validate infrastructure and Kubernetes configurations before deployment.

**Important concepts:**

- Admission control.
- Kubernetes security policies.
- Image provenance.
- Infrastructure policy validation.
- RBAC.
- Audit logging.
- Compliance reporting.

#### Example: Preventing Privileged Containers

**Step-by-step workflow:**

1. Define a policy that prohibits privileged containers.
2. Select a policy engine such as Kyverno or OPA Gatekeeper.
3. Deploy the policy engine.
4. Configure the policy.
5. Test a compliant application manifest.
6. Test a manifest requesting privileged execution.
7. Confirm that the non-compliant workload is rejected.
8. Document the policy and its exceptions.

**Real-world value:**

Automated policies reduce configuration drift and help organizations enforce consistent security requirements.

### 12.2 Disaster Recovery and Business Continuity

Disaster recovery focuses on restoring services after infrastructure failures, data loss, or other disruptive events.

For Kubernetes applications, recovery requires more than recreating pods.

Persistent data, infrastructure configuration, application images, and deployment definitions must also be recoverable.

**Important concepts:**

- Backup and restore.
- Database recovery.
- Persistent volume snapshots.
- Infrastructure recreation.
- Multi-AZ architecture.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).

#### Example: Recovering a Failed Application Environment

**Step-by-step workflow:**

1. Identify the failure and its impact.
2. Confirm the availability of infrastructure configuration.
3. Validate database backups.
4. Restore the required data.
5. Recreate infrastructure using Terraform.
6. Restore or recreate the EKS environment.
7. Deploy application workloads through Argo CD.
8. Validate connectivity and application health.
9. Confirm that recovery objectives have been met.
10. Document lessons learned.

**Real-world value:**

A tested recovery process reduces downtime and improves organizational resilience.

### 12.3 Continuous Improvement and DevSecOps Maturity

DevSecOps is an ongoing engineering practice.

A mature platform continuously improves delivery speed, security, reliability, and operational efficiency.

**Important improvement areas:**

- Deployment frequency.
- Lead time for changes.
- Change failure rate.
- Mean time to recovery.
- Vulnerability remediation time.
- Pipeline reliability.
- Cloud cost optimization.
- Developer experience.

#### Example: Improving a Slow and Unreliable Pipeline

**Step-by-step workflow:**

1. Measure the current pipeline execution time.
2. Identify the slowest jobs.
3. Inspect repeated dependency installations.
4. Introduce caching where appropriate.
5. Run independent tests in parallel.
6. Remove unnecessary pipeline stages.
7. Improve test reliability.
8. Track failure rates.
9. Compare performance before and after the changes.

**Real-world value:**

Continuous improvement makes the delivery platform faster, more reliable, and easier to maintain.

---

## 13. Practical Projects and Challenges

The following projects turn the course into a hands-on learning experience.

Each project introduces a realistic engineering problem and requires participants to apply the concepts they have learned.

### Project 1: Build an Automated Application CI Pipeline

**Objective:** Create a GitHub Actions workflow that validates application changes.

**Tasks:**

1. Create an application repository.
2. Configure a GitHub Actions workflow.
3. Add dependency installation.
4. Implement unit testing.
5. Add code quality checks.
6. Configure pull request validation.
7. Verify that failed tests block the pipeline.

**Expected result:** An automated CI pipeline that validates application changes.

### Project 2: Provision AWS Infrastructure Using Terraform

**Objective:** Build reusable infrastructure configuration.

**Tasks:**

1. Create a Terraform project.
2. Configure the AWS provider.
3. Provision a VPC.
4. Create public and private subnets.
5. Configure routing.
6. Create an ECR repository.
7. Configure remote state.
8. Validate infrastructure changes.

**Expected result:** A version-controlled AWS infrastructure foundation.

### Project 3: Containerize an Application

**Objective:** Build a secure and reproducible application image.

**Tasks:**

1. Create a Dockerfile.
2. Build the image.
3. Introduce a multi-stage build.
4. Configure non-root execution.
5. Scan the image.
6. Push the image to ECR.
7. Validate image retrieval.

**Expected result:** A reusable and security-checked container image.

### Project 4: Deploy an Application to Amazon EKS

**Objective:** Run a containerized application on Kubernetes.

**Tasks:**

1. Create or connect to an EKS cluster.
2. Configure kubectl.
3. Create a namespace.
4. Deploy the application.
5. Configure a Service.
6. Add readiness and liveness probes.
7. Verify application availability.

**Expected result:** A running application inside EKS.

### Project 5: Implement GitOps with Argo CD

**Objective:** Manage Kubernetes application deployments through Git.

**Tasks:**

1. Install Argo CD.
2. Create a deployment repository.
3. Define Kubernetes manifests.
4. Register the repository.
5. Create an Argo CD Application.
6. Enable synchronization.
7. Modify the desired application version.
8. Observe reconciliation.

**Expected result:** An application deployed and managed through GitOps.

### Project 6: Integrate Security Scanning into CI/CD

**Objective:** Identify vulnerabilities before deployment.

**Tasks:**

1. Add SAST.
2. Add dependency scanning.
3. Add secret detection.
4. Scan Docker images.
5. Scan Terraform configurations.
6. Define severity thresholds.
7. Configure pipeline failure conditions.

**Expected result:** A pipeline with automated security validation.

### Project 7: Implement Environment Promotion

**Objective:** Build a controlled Dev-to-QA-to-Production workflow.

**Tasks:**

1. Create environment-specific deployment configurations.
2. Deploy to Development.
3. Validate application behavior.
4. Promote the same image to QA.
5. Add approval requirements.
6. Promote the approved release to Production.
7. Verify release traceability.

**Expected result:** A controlled application release process.

### Project 8: Troubleshoot Kubernetes Failures

**Objective:** Develop practical troubleshooting skills.

**Tasks:**

1. Create an ImagePullBackOff scenario.
2. Create a CrashLoopBackOff scenario.
3. Introduce a failing readiness probe.
4. Investigate Pending pods.
5. Diagnose Service connectivity problems.
6. Inspect logs and events.
7. Restore the application.

**Expected result:** A structured Kubernetes troubleshooting methodology.

### Project 9: Implement Monitoring and Alerting

**Objective:** Improve application and cluster observability.

**Tasks:**

1. Collect Kubernetes metrics.
2. Configure application metrics.
3. Create Grafana dashboards.
4. Centralize application logs.
5. Configure alert rules.
6. Simulate an application failure.
7. Investigate the alert.

**Expected result:** An observable Kubernetes environment with actionable alerts.

### Project 10: Build the Complete DevSecOps Platform

**Objective:** Combine all previous projects into one end-to-end solution.

**Tasks:**

1. Provision AWS infrastructure using Terraform.
2. Create the EKS cluster.
3. Build the application container.
4. Configure GitHub Actions.
5. Integrate security scanning.
6. Publish images to ECR.
7. Configure Argo CD.
8. Deploy to Development and QA.
9. Promote an approved release to Production.
10. Configure monitoring and alerting.
11. Test a rollback.
12. Document the complete architecture.

**Expected result:** A working end-to-end DevSecOps delivery platform.

---

## 14. Final Knowledge Check and Interview Preparation

The following questions help participants verify their understanding and prepare for technical interviews.

### Architecture and DevSecOps

1. What is DevSecOps, and how does it differ from traditional DevOps?
2. What does Shift Left mean in application security?
3. What are the major stages of an end-to-end CI/CD pipeline?
4. Why should security checks be integrated into CI/CD?
5. What is the difference between Continuous Integration and Continuous Delivery?
6. Why is source control important for infrastructure and application deployments?
7. What is the purpose of environment separation?
8. How do developers, operations engineers, and security teams collaborate in DevSecOps?

### Terraform and AWS

9. What is Infrastructure as Code?
10. What is the difference between a Terraform provider and a resource?
11. What is Terraform state?
12. Why should Terraform state be stored remotely?
13. What is the purpose of Terraform modules?
14. What happens when you execute `terraform plan`?
15. What is the difference between public and private subnets?
16. What is the purpose of an AWS IAM role?
17. Why should production infrastructure be provisioned through reviewed changes?
18. How can Terraform configuration be reused across environments?

### Docker and Container Security

19. What is the difference between a Docker image and a container?
20. What is the purpose of a Dockerfile?
21. What are Docker image layers?
22. What is a multi-stage Docker build?
23. Why should containers avoid running as root?
24. What is Amazon ECR?
25. How does Kubernetes authenticate when pulling images from ECR?
26. Why should images be scanned before deployment?
27. Why are immutable image versions important?
28. What is the difference between an image tag and an image digest?

### GitHub Actions and CI/CD

29. What is a GitHub Actions workflow?
30. What is the difference between a job and a step?
31. What is a GitHub Actions runner?
32. How can a workflow be triggered by a pull request?
33. Why should automated tests run before image publishing?
34. How do GitHub Actions secrets work?
35. What is the purpose of branch protection?
36. How can CI jobs execute in parallel?
37. What is the difference between an artifact and a container image?
38. How would you prevent a failed security scan from reaching deployment?

### Kubernetes and Amazon EKS

39. What are the main Kubernetes control-plane components?
40. What is the responsibility of the kubelet?
41. What happens when a Deployment is created?
42. What is the difference between a Pod and a Deployment?
43. What is a Kubernetes Service?
44. What is the difference between ClusterIP and LoadBalancer?
45. What are readiness and liveness probes?
46. What is the purpose of resource requests and limits?
47. What is Amazon EKS?
48. What is the difference between an EKS control plane and a worker node?
49. Why are private subnets commonly used for worker nodes?
50. How does Kubernetes schedule pods?
51. What is a PersistentVolumeClaim?
52. How does Kubernetes manage application configuration?
53. What is the purpose of Kubernetes namespaces?

### Security and GitOps

54. What is SAST?
55. What is Software Composition Analysis?
56. What is the difference between image scanning and source-code scanning?
57. What is AWS OIDC federation?
58. Why is least privilege important?
59. What is Kubernetes RBAC?
60. How can secrets be managed securely in Kubernetes?
61. What is GitOps?
62. What is the purpose of Argo CD?
63. What are the main components of Argo CD?
64. How does Argo CD detect configuration changes?
65. What is configuration drift?
66. What is the difference between automated and manual synchronization?
67. Why is Git revert often preferred for GitOps rollbacks?

### Monitoring and Troubleshooting

68. What are the three main observability signals?
69. How do you troubleshoot a pod in CrashLoopBackOff?
70. What causes ImagePullBackOff?
71. How do you investigate a Pending pod?
72. How do you troubleshoot a Kubernetes Service that cannot reach its pods?
73. What is the purpose of Kubernetes Events?
74. How does Horizontal Pod Autoscaler work?
75. What is the difference between application scaling and cluster scaling?
76. Why should application logs be centralized?
77. What is the purpose of a Kubernetes readiness probe?
78. How can monitoring help identify a problematic release?

### Production Operations and Advanced Practices

79. What is a Pod Disruption Budget?
80. Why should EKS workloads run across multiple Availability Zones?
81. What is the purpose of a disaster recovery plan?
82. What are RTO and RPO?
83. Why should backup and restore procedures be tested?
84. What is Policy as Code?
85. How can admission policies improve Kubernetes security?
86. What is the purpose of container image signing?
87. How can teams measure CI/CD performance?
88. What is Mean Time to Recovery?
89. How would you investigate an application release that increases error rates?
90. What should happen when a production deployment fails?

### Practical and Scenario-Based Questions

91. A GitHub Actions workflow succeeds, but Argo CD does not deploy the new version. How would you investigate?
92. A Docker image is available in ECR, but Kubernetes reports ImagePullBackOff. What would you check?
93. Terraform proposes destroying an important production resource. What should you do?
94. An application works locally but fails inside EKS. How would you investigate the difference?
95. A new application version passes CI but fails its readiness probe. What is your troubleshooting process?
96. A developer accidentally commits a credential to Git. What immediate actions should the team take?
97. The application works in Development but fails in QA. How would you identify environment-related differences?
98. Argo CD reports an application as OutOfSync. What does this mean, and how would you investigate?
99. Application latency increases after a deployment. How would you determine whether the application, Kubernetes resources, or infrastructure is responsible?
100. A production release introduces a critical defect. Explain how you would restore service using the GitOps workflow.

---

## Conclusion: From Individual Tools to an Integrated DevSecOps Platform

The real value of DevSecOps comes from understanding how individual technologies work together.

Terraform provisions the infrastructure. Docker packages applications. GitHub Actions automates validation and builds. Amazon ECR stores container images. Kubernetes orchestrates application workloads. Argo CD continuously reconciles the desired deployment state. Security and monitoring practices protect and maintain the complete platform.

The most important lesson is to understand the complete journey of an application change:

**Developer → GitHub → CI Pipeline → Security Validation → Docker → Amazon ECR → GitOps Repository → Argo CD → Amazon EKS → Monitoring**

When something goes wrong, the engineer must be able to follow that journey, identify the failing component, understand the underlying cause, and implement a reliable solution.

That is the difference between knowing individual DevOps tools and understanding how to engineer and operate a complete DevSecOps platform.

**Learn the tools. Understand the architecture. Automate the workflow. Secure every stage. Build practical solutions.**

---

## Suggested Official Documentation

Use the following documentation as the primary technical reference while implementing the exercises:

- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [AWS Terraform Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Trivy Documentation](https://trivy.dev/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)

> **Learning recommendation:** Build the project incrementally. First provision the infrastructure, then containerize the application, implement CI, integrate security, deploy to EKS, and finally introduce GitOps and monitoring. Validate each stage before moving to the next.
{% endraw %}
