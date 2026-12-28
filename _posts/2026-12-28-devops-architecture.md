---
title: "End-to-End DevOps Architecture: From Code Commit to Production"
date: 2026-12-28 08:00:00 +0100
categories: [DevOps, Cloud Computing]
tags: [devops, cicd, kubernetes, docker, terraform, ansible, gitops, argocd, aws, prometheus, grafana, automation]
description: "A practical, enterprise-oriented guide to understanding and implementing a complete DevOps delivery architecture, from source code to production monitoring."
---

# End-to-End DevOps Architecture: From Code Commit to Production

Most people learn DevOps tools individually. They learn Docker, Jenkins, Kubernetes, Terraform, Ansible, and monitoring. However, knowing individual tools is not the same as understanding how they work together.

The real skill is understanding the complete delivery process.

What happens after a developer pushes code? How does that code become a container image? How does the image reach a Kubernetes cluster? Who creates the infrastructure? How are deployments monitored? And what happens when something goes wrong?

This course answers these questions by building a complete DevOps architecture step by step.

By the end, you will understand how to connect infrastructure automation, CI/CD pipelines, containerization, GitOps, Kubernetes, and observability into one consistent delivery workflow.

## Table of Contents

- [1. Understanding the End-to-End DevOps Architecture](#1-understanding-the-end-to-end-devops-architecture)
  - [1.1 The DevOps Lifecycle: From Code to Production](#11-the-devops-lifecycle-from-code-to-production)
  - [1.2 Understanding the Responsibilities of Each Tool](#12-understanding-the-responsibilities-of-each-tool)
  - [1.3 Designing the Architecture and Delivery Workflow](#13-designing-the-architecture-and-delivery-workflow)
- [2. Source Code Management with Git](#2-source-code-management-with-git)
  - [2.1 Git Fundamentals and Repository Management](#21-git-fundamentals-and-repository-management)
  - [2.2 Branching Strategies and Collaboration](#22-branching-strategies-and-collaboration)
  - [2.3 Managing Application and Infrastructure Repositories](#23-managing-application-and-infrastructure-repositories)
- [3. Infrastructure as Code with Terraform](#3-infrastructure-as-code-with-terraform)
  - [3.1 Understanding Terraform Architecture and Workflow](#31-understanding-terraform-architecture-and-workflow)
  - [3.2 Provisioning Cloud Infrastructure on AWS](#32-provisioning-cloud-infrastructure-on-aws)
  - [3.3 Terraform Modules, State, and Environment Management](#33-terraform-modules-state-and-environment-management)
- [4. Configuration Management with Ansible](#4-configuration-management-with-ansible)
  - [4.1 Understanding Ansible Architecture](#41-understanding-ansible-architecture)
  - [4.2 Automating Linux Configuration and Operations](#42-automating-linux-configuration-and-operations)
  - [4.3 Integrating Ansible into Infrastructure Automation](#43-integrating-ansible-into-infrastructure-automation)
- [5. Containerization with Docker](#5-containerization-with-docker)
  - [5.1 Understanding Containers and Docker Architecture](#51-understanding-containers-and-docker-architecture)
  - [5.2 Building Secure and Efficient Container Images](#52-building-secure-and-efficient-container-images)
  - [5.3 Container Testing and Local Development](#53-container-testing-and-local-development)
- [6. CI/CD Pipelines with Jenkins and GitHub Actions](#6-cicd-pipelines-with-jenkins-and-github-actions)
  - [6.1 Understanding Continuous Integration](#61-understanding-continuous-integration)
  - [6.2 Building a Complete CI Pipeline](#62-building-a-complete-ci-pipeline)
  - [6.3 Continuous Delivery and Deployment Strategies](#63-continuous-delivery-and-deployment-strategies)
- [7. Container Registries and Artifact Management](#7-container-registries-and-artifact-management)
  - [7.1 Understanding Container Registries](#71-understanding-container-registries)
  - [7.2 Publishing Images to Amazon ECR](#72-publishing-images-to-amazon-ecr)
  - [7.3 Image Versioning, Scanning, and Retention](#73-image-versioning-scanning-and-retention)
- [8. Kubernetes and Amazon EKS](#8-kubernetes-and-amazon-eks)
  - [8.1 Understanding Kubernetes Architecture](#81-understanding-kubernetes-architecture)
  - [8.2 Deploying Applications on Kubernetes](#82-deploying-applications-on-kubernetes)
  - [8.3 Networking, Storage, and Application Configuration](#83-networking-storage-and-application-configuration)
- [9. GitOps and Continuous Delivery with Argo CD](#9-gitops-and-continuous-delivery-with-argo-cd)
  - [9.1 Understanding GitOps Principles](#91-understanding-gitops-principles)
  - [9.2 Installing and Configuring Argo CD](#92-installing-and-configuring-argo-cd)
  - [9.3 Implementing Automated Synchronization and Rollbacks](#93-implementing-automated-synchronization-and-rollbacks)
- [10. Monitoring and Observability](#10-monitoring-and-observability)
  - [10.1 Understanding Monitoring, Metrics, Logs, and Traces](#101-understanding-monitoring-metrics-logs-and-traces)
  - [10.2 Monitoring Kubernetes with Prometheus](#102-monitoring-kubernetes-with-prometheus)
  - [10.3 Visualizing Metrics and Creating Alerts with Grafana](#103-visualizing-metrics-and-creating-alerts-with-grafana)
- [11. DevSecOps: Security Across the Delivery Pipeline](#11-devsecops-security-across-the-delivery-pipeline)
  - [11.1 Securing Source Code and CI/CD Pipelines](#111-securing-source-code-and-cicd-pipelines)
  - [11.2 Container and Kubernetes Security](#112-container-and-kubernetes-security)
  - [11.3 Secrets Management and Supply Chain Security](#113-secrets-management-and-supply-chain-security)
- [12. Reliability, Scaling, and Production Operations](#12-reliability-scaling-and-production-operations)
  - [12.1 Health Checks and Application Resilience](#121-health-checks-and-application-resilience)
  - [12.2 Scaling and High Availability](#122-scaling-and-high-availability)
  - [12.3 Backup, Recovery, and Disaster Recovery](#123-backup-recovery-and-disaster-recovery)
- [13. Troubleshooting the Complete DevOps Workflow](#13-troubleshooting-the-complete-devops-workflow)
  - [13.1 Troubleshooting Source Code and CI/CD Failures](#131-troubleshooting-source-code-and-cicd-failures)
  - [13.2 Troubleshooting Containers and Kubernetes](#132-troubleshooting-containers-and-kubernetes)
  - [13.3 Troubleshooting GitOps, Infrastructure, and Monitoring](#133-troubleshooting-gitops-infrastructure-and-monitoring)
- [14. Building the Complete Enterprise DevOps Project](#14-building-the-complete-enterprise-devops-project)
  - [14.1 Defining the Application and Infrastructure Architecture](#141-defining-the-application-and-infrastructure-architecture)
  - [14.2 Implementing the End-to-End Automation Workflow](#142-implementing-the-end-to-end-automation-workflow)
  - [14.3 Validating the Production Deployment](#143-validating-the-production-deployment)
- [15. Advanced DevOps Practices and Continuous Improvement](#15-advanced-devops-practices-and-continuous-improvement)
  - [15.1 Platform Engineering and Developer Self-Service](#151-platform-engineering-and-developer-self-service)
  - [15.2 Improving Delivery Performance and Reliability](#152-improving-delivery-performance-and-reliability)
  - [15.3 Designing a Maintainable Enterprise DevOps Platform](#153-designing-a-maintainable-enterprise-devops-platform)
- [16. Final Project: From Developer Commit to Production](#16-final-project-from-developer-commit-to-production)
  - [16.1 Project Implementation Checklist](#161-project-implementation-checklist)
  - [16.2 Expected Results and Acceptance Criteria](#162-expected-results-and-acceptance-criteria)
  - [16.3 Further Learning and Practical Challenges](#163-further-learning-and-practical-challenges)

---

## 1. Understanding the End-to-End DevOps Architecture

Before installing tools or writing automation scripts, we need to understand the bigger picture.

A modern DevOps environment is a collection of connected processes. Each component has a responsibility, but the real value comes from how those responsibilities are coordinated.

A developer writes code, Git stores it, a CI pipeline tests and builds it, Docker packages it, a container registry stores it, and Kubernetes runs it. Argo CD continuously checks whether the running environment matches the desired configuration stored in Git.

Meanwhile, Terraform provisions infrastructure, Ansible handles configuration tasks, and monitoring tools provide operational feedback.

### 1.1 The DevOps Lifecycle: From Code to Production

The DevOps lifecycle describes how software moves from development into a production environment.

A typical workflow looks like this:

1. A developer changes application code.
2. The developer pushes the changes to Git.
3. A CI pipeline starts automatically.
4. The pipeline runs tests and quality checks.
5. Docker builds a container image.
6. The image is pushed to a container registry.
7. The deployment repository is updated with the new image version.
8. Argo CD detects the Git change.
9. Kubernetes deploys the updated application.
10. Prometheus and Grafana monitor the application and cluster.

The important principle is that every stage has a defined responsibility.

**Example: Deploying a new application version**

Imagine a development team maintains an online shopping application.

1. A developer changes the product search functionality.
2. The developer commits and pushes the change to GitHub.
3. Jenkins detects the new commit and starts the pipeline.
4. Jenkins executes unit tests and builds the application.
5. Docker creates an image tagged with the Git commit SHA.
6. The image is uploaded to Amazon ECR.
7. The pipeline updates the deployment repository with the new image tag.
8. Argo CD detects the change and synchronizes the Kubernetes Deployment.
9. Kubernetes gradually replaces the old application Pods.
10. Prometheus collects application and infrastructure metrics.

**Result:** A code change becomes a controlled production deployment without manually logging into Kubernetes nodes.

### 1.2 Understanding the Responsibilities of Each Tool

One of the biggest challenges for beginners is understanding why so many tools are needed.

The answer is that each tool solves a different problem.

| Technology | Main responsibility |
|---|---|
| Git | Source code and configuration version control |
| Jenkins / GitHub Actions | Continuous integration and automation |
| Docker | Application containerization |
| Amazon ECR | Container image storage |
| Terraform | Infrastructure provisioning |
| Ansible | Configuration management and operational automation |
| Kubernetes / EKS | Container orchestration |
| Argo CD | GitOps-based application delivery |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Dashboards and visualization |

Avoid treating these technologies as interchangeable.

For example, Terraform creates infrastructure resources, while Ansible configures systems. Docker packages applications, while Kubernetes schedules and manages their execution.

**Example: Understanding the separation of responsibilities**

Suppose you need to deploy a Node.js application to AWS.

1. Use Terraform to create a VPC, subnets, IAM roles, and an EKS cluster.
2. Use Ansible to configure supporting Linux systems or automation hosts when required.
3. Use Docker to package the Node.js application.
4. Use Jenkins to test and build the application.
5. Push the resulting image to Amazon ECR.
6. Use Argo CD to deploy the application to EKS.
7. Use Prometheus and Grafana to monitor the deployment.

**Result:** Each technology has a clear responsibility, making the architecture easier to maintain and troubleshoot.

### 1.3 Designing the Architecture and Delivery Workflow

Before implementing a DevOps platform, create an architecture diagram.

The diagram should show how developers, source repositories, CI pipelines, infrastructure automation, container registries, Kubernetes clusters, and monitoring systems communicate.

It should also distinguish between the application delivery path and the infrastructure provisioning path.

**Example: Designing a basic enterprise DevOps architecture**

1. Create an application repository containing the source code and Dockerfile.
2. Create a CI pipeline that tests the application and builds its image.
3. Create an Amazon ECR repository for storing container images.
4. Create an infrastructure repository containing Terraform configuration.
5. Create a GitOps repository containing Kubernetes manifests or Helm configuration.
6. Install Argo CD in the target Kubernetes cluster.
7. Configure Argo CD to monitor the GitOps repository.
8. Install Prometheus and Grafana for operational visibility.

A simplified architecture looks like this:

```text
                 DEVELOPMENT
                      |
                      v
                 Git Repository
                      |
                      v
                CI/CD Pipeline
              (Jenkins / Actions)
                      |
             +--------+--------+
             |                 |
             v                 v
        Automated Tests    Docker Build
                                |
                                v
                          Amazon ECR
                                |
                                v
                       Update GitOps Repo
                                |
                                v
                            Argo CD
                                |
                                v
                         Kubernetes EKS
                                |
                                v
                       Application Running
                                |
                                v
                      Prometheus + Grafana


        Terraform ---------> AWS Infrastructure
        Ansible -----------> System Configuration
```

**Result:** You have a technical blueprint that can guide the implementation of the complete platform.

---

## 2. Source Code Management with Git

Git is the foundation of modern software delivery.

It provides a version-controlled history of application code, infrastructure definitions, deployment manifests, and automation scripts.

Without version control, it becomes difficult to understand who changed something, why it changed, and how to recover from an unsuccessful modification.

### 2.1 Git Fundamentals and Repository Management

A Git repository stores files and their change history.

Developers use commits to create identifiable snapshots of their work. Branches allow teams to develop features independently, while pull requests provide a controlled process for reviewing changes.

Essential commands include:

```bash
git init
git status
git add .
git commit -m "Add product API"
git push
git pull
git log --oneline
```

Understanding these commands is important because most CI/CD workflows are triggered by Git events.

**Example: Creating an application repository**

1. Create a new GitHub repository named `product-api`.
2. Clone it locally:

```bash
git clone https://github.com/example/product-api.git
cd product-api
```

3. Add a simple application file.
4. Stage the changes:

```bash
git add .
```

5. Create a commit:

```bash
git commit -m "Initial application implementation"
```

6. Push the changes:

```bash
git push origin main
```

7. Verify that the files appear in the remote repository.

**Result:** Your application now has a version-controlled source repository that can trigger automated workflows.

### 2.2 Branching Strategies and Collaboration

Branching allows multiple developers to work on different features without directly modifying the production branch.

Common strategies include:

- Feature branches: Separate branches for individual features.
- GitHub Flow: A relatively simple branch-and-pull-request workflow.
- GitFlow: A more structured model with development, release, and feature branches.
- Trunk-based development: Frequent integration into a shared main branch using short-lived branches.

The appropriate strategy depends on team size, release frequency, and organizational requirements.

**Example: Implementing a feature branch workflow**

1. Start from the latest main branch:

```bash
git checkout main
git pull origin main
```

2. Create a feature branch:

```bash
git checkout -b feature/product-search
```

3. Implement the feature and test it locally.
4. Commit the changes:

```bash
git add .
git commit -m "Implement product search"
```

5. Push the branch:

```bash
git push -u origin feature/product-search
```

6. Open a pull request.
7. Let the CI pipeline execute automated tests.
8. Request code review and merge the approved changes.

**Result:** Changes are reviewed and validated before reaching the main branch.

### 2.3 Managing Application and Infrastructure Repositories

A DevOps platform often contains several repositories because application code, infrastructure, and deployment configuration have different lifecycles.

A practical repository structure could be:

```text
devops-platform/
|
+-- application/
|   +-- product-api/
|   +-- frontend/
|
+-- infrastructure/
|   +-- terraform/
|   +-- ansible/
|
+-- gitops/
|   +-- applications/
|   +-- environments/
|
+-- ci-pipelines/
    +-- Jenkinsfile
    +-- shared-library/
```

This separation improves access control, ownership, and change management.

**Example: Creating a GitOps repository**

1. Create a repository called `platform-gitops`.
2. Create an application directory:

```text
platform-gitops/
└── applications/
    └── product-api/
        ├── deployment.yaml
        ├── service.yaml
        └── ingress.yaml
```

3. Store the Kubernetes deployment configuration in this repository.
4. Define the image version used by the deployment.
5. Configure Argo CD to monitor this repository.
6. Require pull requests for production configuration changes.

**Result:** Application source code and deployment configuration are versioned independently, while Git remains the source of truth for the desired deployment state.

---

## 3. Infrastructure as Code with Terraform

A production Kubernetes environment requires more than a cluster.

It needs networking, security groups, IAM permissions, subnets, load balancing, storage, and other cloud resources.

Creating these components manually through a cloud console is difficult to reproduce and maintain.

Terraform solves this problem through Infrastructure as Code (IaC).

### 3.1 Understanding Terraform Architecture and Workflow

Terraform allows engineers to define infrastructure using declarative configuration files written in HashiCorp Configuration Language (HCL).

Instead of manually creating resources, you describe the desired infrastructure and let Terraform calculate the required changes.

The fundamental workflow is:

1. Write configuration files.
2. Initialize the working directory.
3. Validate the configuration.
4. Generate an execution plan.
5. Review the proposed changes.
6. Apply the configuration.

Important commands:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

Terraform maintains a state file that maps configuration to real infrastructure resources.

**Example: Creating an AWS S3 bucket**

1. Install Terraform and configure AWS credentials securely.
2. Create a directory:

```bash
mkdir terraform-s3
cd terraform-s3
```

3. Create `main.tf`:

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
  region = "eu-central-1"
}

resource "aws_s3_bucket" "application_logs" {
  bucket = "example-company-application-logs-12345"
}
```

4. Initialize Terraform:

```bash
terraform init
```

5. Validate the configuration:

```bash
terraform validate
```

6. Review the execution plan:

```bash
terraform plan
```

7. Apply the configuration:

```bash
terraform apply
```

**Result:** Terraform creates the bucket through a repeatable, version-controlled workflow. Replace the example bucket name with a globally unique name before applying.

### 3.2 Provisioning Cloud Infrastructure on AWS

For an EKS-based architecture, Terraform can provision the infrastructure required by Kubernetes.

Typical components include:

- VPC and subnets.
- Internet and NAT gateways.
- Route tables.
- Security groups.
- IAM roles and policies.
- EKS control plane and managed node groups.
- ECR repositories.
- Load-balancing integrations.

A well-designed architecture separates public and private resources.

For example, application workloads normally run on private worker nodes, while an internet-facing load balancer handles external requests.

**Example: Planning an EKS infrastructure deployment**

1. Create a Terraform project for the AWS environment.
2. Define a VPC with public and private subnets.
3. Configure routing and security boundaries.
4. Define IAM roles for the EKS cluster and worker nodes.
5. Configure an EKS cluster and managed node group.
6. Define an ECR repository for application images.
7. Run:

```bash
terraform init
terraform validate
terraform plan
```

8. Review the planned resources, costs, and permissions.
9. Apply the infrastructure configuration.
10. Verify the cluster using AWS CLI and `kubectl`.

**Result:** The Kubernetes platform is provisioned through code rather than manual cloud-console operations.

### 3.3 Terraform Modules, State, and Environment Management

As infrastructure grows, a single Terraform file becomes difficult to maintain.

Modules solve this problem by grouping reusable infrastructure components.

For example, you might create separate modules for:

- Networking.
- EKS.
- IAM.
- Container registries.
- Monitoring infrastructure.

Terraform state also needs careful management. In a team environment, local state files are not sufficient because different engineers and automation pipelines must coordinate access to the same infrastructure state.

Remote state storage and locking should be configured using an appropriate backend, such as an S3 backend with locking support.

**Example: Structuring development and production environments**

1. Create reusable Terraform modules:

```text
terraform/
├── modules/
│   ├── networking/
│   ├── eks/
│   └── iam/
│
└── environments/
    ├── dev/
    │   └── main.tf
    └── prod/
        └── main.tf
```

2. Define shared infrastructure logic inside the modules.
3. Configure development and production environments separately.
4. Use different state keys or isolated backend configurations.
5. Apply stricter approval and access policies to production.
6. Use remote state storage and locking.
7. Review plans before applying changes.

**Result:** Infrastructure becomes reusable, consistent, and easier to manage across multiple environments.

---

## 4. Configuration Management with Ansible

Terraform and Ansible are frequently used together, but they solve different problems.

Terraform primarily provisions infrastructure. Ansible automates configuration and operational tasks on systems.

Ansible is agentless for its common SSH-based Linux workflows. It uses inventory files, modules, and YAML-based playbooks to describe the desired configuration.

### 4.1 Understanding Ansible Architecture

Ansible consists of several important components:

- Control node: The machine from which Ansible commands are executed.
- Managed nodes: The systems Ansible configures.
- Inventory: A list of managed systems and groups.
- Modules: Reusable units of automation.
- Playbooks: YAML files describing automation workflows.
- Roles: Reusable structures for organizing automation.

**Example: Connecting to Linux servers**

1. Install Ansible on your control node:

```bash
sudo apt update
sudo apt install ansible -y
```

2. Create an inventory file:

```ini
[webservers]
192.168.10.11
192.168.10.12
```

3. Test connectivity:

```bash
ansible webservers -i inventory.ini -m ping
```

4. Check the managed systems:

```bash
ansible webservers -i inventory.ini -m setup
```

5. Verify that Ansible can communicate with both hosts.

**Result:** You have a working automation control node that can manage multiple Linux systems.

### 4.2 Automating Linux Configuration and Operations

Ansible can automate repetitive system administration tasks.

Examples include:

- Installing packages.
- Creating users and groups.
- Managing files and permissions.
- Configuring services.
- Managing firewall rules.
- Deploying configuration files.
- Performing operational maintenance.

A key principle is idempotency.

An idempotent playbook can be executed repeatedly without creating unnecessary changes when the system is already in the desired state.

**Example: Installing and configuring NGINX**

1. Create a playbook named `nginx.yml`:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true

  tasks:
    - name: Install NGINX
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure NGINX is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

2. Execute the playbook:

```bash
ansible-playbook -i inventory.ini nginx.yml
```

3. Verify the service:

```bash
ansible webservers -i inventory.ini \
  -m command -a "systemctl status nginx"
```

4. Execute the playbook again.
5. Observe that Ansible does not reinstall an already installed package or unnecessarily restart a healthy service.

**Result:** System configuration becomes repeatable and predictable.

### 4.3 Integrating Ansible into Infrastructure Automation

Terraform and Ansible can form a complementary automation workflow.

Terraform creates the required infrastructure, while Ansible configures supported systems after they become available.

However, not every configuration belongs in Ansible. Kubernetes application configuration is often better managed through Kubernetes manifests, Helm, or GitOps.

**Example: Automating a Linux application host**

1. Use Terraform to create an EC2 instance.
2. Configure SSH access through a controlled management path.
3. Add the instance to an Ansible inventory.
4. Run an Ansible playbook to install required packages.
5. Configure the system service and application dependencies.
6. Validate the service.
7. Store the playbook and inventory definitions in Git.

**Result:** Infrastructure provisioning and system configuration are separated but coordinated through automation.

---

## 5. Containerization with Docker

Containers provide a consistent way to package and execute applications.

They reduce the differences between development, testing, and production environments.

Instead of manually installing application dependencies on every server, developers package the application and its runtime requirements into a container image.

### 5.1 Understanding Containers and Docker Architecture

Docker uses several components to build and run containers.

Important concepts include:

- Dockerfile: Defines how an image is built.
- Image: An immutable template containing application files and dependencies.
- Container: A running instance of an image.
- Registry: A service for storing and distributing images.
- Volume: Persistent or shared data storage.
- Network: Communication between containers.

Containers share the host operating system kernel, unlike traditional virtual machines, which generally run separate guest operating systems.

**Example: Running your first container**

1. Install Docker.
2. Verify the installation:

```bash
docker version
```

3. Download and run NGINX:

```bash
docker run -d \
  --name webserver \
  -p 8080:80 \
  nginx:stable
```

4. Verify the container:

```bash
docker ps
```

5. Open `http://localhost:8080` in a browser.
6. Inspect the logs:

```bash
docker logs webserver
```

7. Stop the container:

```bash
docker stop webserver
```

**Result:** You have started and inspected a container without manually installing NGINX on your host.

### 5.2 Building Secure and Efficient Container Images

A Dockerfile describes how an application image is built.

A good Dockerfile should be predictable, efficient, and secure.

Important practices include:

- Use trusted and maintained base images.
- Pin important dependencies and image versions.
- Use multi-stage builds where appropriate.
- Avoid embedding secrets in image layers.
- Run applications as non-root users where possible.
- Minimize unnecessary packages.
- Add a `.dockerignore` file.
- Scan images for known vulnerabilities.

**Example: Containerizing a Node.js application**

1. Create a project containing `package.json` and `server.js`.
2. Create a Dockerfile:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

FROM node:22-alpine

WORKDIR /app

ENV NODE_ENV=production

COPY --from=build /app/package*.json ./
RUN npm ci --omit=dev

COPY --from=build /app/server.js ./server.js

USER node

EXPOSE 3000

CMD ["node", "server.js"]
```

3. Create a `.dockerignore` file:

```text
node_modules
.git
.env
npm-debug.log
```

4. Build the image:

```bash
docker build -t product-api:1.0.0 .
```

5. Run the application:

```bash
docker run -d \
  --name product-api \
  -p 3000:3000 \
  product-api:1.0.0
```

6. Test the application endpoint.

**Result:** Your application is packaged into a reproducible container image. For production, also pin base-image digests and validate the resulting image through vulnerability scanning.

### 5.3 Container Testing and Local Development

Before deploying an application to Kubernetes, validate it locally.

Local container testing helps identify missing dependencies, incorrect ports, configuration problems, and startup failures.

Docker Compose can also simplify local development when an application depends on multiple services.

**Example: Running an application with MySQL**

1. Create a `compose.yaml` file:

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      DB_HOST: database
      DB_NAME: products
    depends_on:
      database:
        condition: service_healthy

  database:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: products
      MYSQL_ROOT_PASSWORD: local-dev-password
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  mysql-data:
```

2. Start the environment:

```bash
docker compose up -d --build
```

3. Inspect the running services:

```bash
docker compose ps
```

4. Inspect application logs:

```bash
docker compose logs app
```

5. Test the application.
6. Stop the environment:

```bash
docker compose down
```

**Result:** You can validate a multi-service application environment before introducing Kubernetes.

---

## 6. CI/CD Pipelines with Jenkins and GitHub Actions

Continuous Integration and Continuous Delivery are fundamental parts of modern DevOps.

They automate repetitive development and release activities, reduce manual errors, and provide faster feedback to developers.

### 6.1 Understanding Continuous Integration

Continuous Integration (CI) means frequently integrating code changes into a shared repository and validating those changes through automated processes.

A CI pipeline typically includes:

1. Source code checkout.
2. Dependency installation.
3. Code compilation or application build.
4. Unit testing.
5. Static code analysis.
6. Security checks.
7. Artifact creation.

The objective is to detect problems early rather than discovering them after deployment.

**Example: Creating a basic GitHub Actions workflow**

1. Open your application repository.
2. Create:

```text
.github/workflows/ci.yml
```

3. Add:

```yaml
name: Application CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

4. Commit and push the workflow.
5. Open the Actions tab in GitHub.
6. Verify that the pipeline starts.
7. Introduce a controlled test failure and observe how the pipeline reports it.

**Result:** Every relevant code change is automatically validated.

### 6.2 Building a Complete CI Pipeline

A more complete pipeline does more than run unit tests.

It can build a Docker image, scan it, tag it, and publish it to a container registry.

Each stage should depend on the success of the previous stage.

**Example: Building an image with Jenkins**

1. Configure a Jenkins agent with Docker build capabilities.
2. Store the application repository in Git.
3. Add a `Jenkinsfile`:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "product-api"
        IMAGE_TAG = "${GIT_COMMIT}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'npm ci'
                sh 'npm test'
            }
        }

        stage('Build Image') {
            steps {
                sh """
                    docker build \
                      -t ${IMAGE_NAME}:${IMAGE_TAG} .
                """
            }
        }

        stage('Image Validation') {
            steps {
                sh 'docker image inspect ${IMAGE_NAME}:${IMAGE_TAG}'
            }
        }
    }
}
```

4. Configure Jenkins to discover the pipeline.
5. Push a code change.
6. Review the execution stages and their logs.

**Result:** The pipeline automatically checks application code and builds a container image.

For a production implementation, use a managed agent, secure credentials, image scanning, and a controlled registry publishing stage. Avoid allowing untrusted pull requests to execute privileged Docker operations.

### 6.3 Continuous Delivery and Deployment Strategies

Continuous Delivery means that software changes are automatically prepared for release, while a production deployment may still require approval.

Continuous Deployment goes further by automatically releasing changes that pass the required controls.

Common deployment strategies include:

- Rolling deployment.
- Blue-green deployment.
- Canary deployment.
- Recreate deployment.

The correct strategy depends on application architecture, availability requirements, and rollback capabilities.

**Example: Implementing a controlled release process**

1. Build and test the application.
2. Publish the image using an immutable identifier.
3. Update the development deployment configuration.
4. Allow Argo CD to synchronize the development environment.
5. Run smoke tests.
6. Promote the same image digest to staging.
7. Execute integration and acceptance tests.
8. Require approval for production.
9. Update the production GitOps configuration.
10. Monitor the release and initiate rollback if required.

**Result:** Software moves through controlled environments with validation and approval gates.

---

## 7. Container Registries and Artifact Management

A container registry stores application images and makes them available to deployment platforms.

It separates the image-building process from the image-running process.

This is important because CI systems and Kubernetes clusters may operate on different machines, networks, or security boundaries.

### 7.1 Understanding Container Registries

A registry stores container images under repositories and tags.

Examples include:

- Amazon Elastic Container Registry (ECR).
- Azure Container Registry (ACR).
- Google Artifact Registry.
- Harbor.
- Docker Hub.

A useful distinction is that an image tag is a reference, not necessarily an immutable identifier.

For production deployments, use immutable image digests or enforce immutable tags through registry policies.

**Example: Inspecting a container image**

1. Pull an image:

```bash
docker pull nginx:stable
```

2. Inspect its metadata:

```bash
docker image inspect nginx:stable
```

3. List local images:

```bash
docker images
```

4. Tag the image for another repository:

```bash
docker tag nginx:stable \
  registry.example.com/platform/nginx:1.0
```

5. Push it after authenticating to the registry.

**Result:** You understand how images are identified, stored, and distributed.

### 7.2 Publishing Images to Amazon ECR

Amazon ECR provides managed container image storage integrated with AWS identity and access management.

A CI pipeline can authenticate to ECR, build an image, and publish it.

**Example: Pushing an application image to ECR**

1. Create an ECR repository:

```bash
aws ecr create-repository \
  --repository-name product-api \
  --region eu-central-1
```

2. Retrieve the AWS account ID:

```bash
aws sts get-caller-identity \
  --query Account \
  --output text
```

3. Define the repository address:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account --output text)

REGION=eu-central-1

ECR_URI="${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/product-api"
```

4. Authenticate Docker:

```bash
aws ecr get-login-password \
  --region "$REGION" \
  | docker login \
      --username AWS \
      --password-stdin \
      "${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com"
```

5. Build and tag the image:

```bash
docker build -t product-api:1.0.0 .

docker tag product-api:1.0.0 \
  "${ECR_URI}:1.0.0"
```

6. Push the image:

```bash
docker push "${ECR_URI}:1.0.0"
```

7. Verify that the image appears in ECR.

**Result:** Your application image is stored in a managed AWS registry and can be retrieved by authorized deployment systems.

### 7.3 Image Versioning, Scanning, and Retention

Image management is an important part of production operations.

Without consistent tagging and retention policies, it becomes difficult to identify deployed versions, recover previous releases, or manage storage costs.

Useful practices include:

- Tag images with Git commit SHAs.
- Avoid relying on the `latest` tag for production deployments.
- Enable image scanning.
- Review critical vulnerabilities.
- Retain images required for rollback.
- Remove obsolete images through lifecycle policies.
- Record image digests in deployment metadata.

**Example: Implementing immutable image identification**

1. Retrieve the Git commit SHA in the CI pipeline.
2. Build an image using the commit identifier:

```bash
IMAGE_TAG="${GIT_COMMIT:0:12}"

docker build \
  -t "${ECR_URI}:${IMAGE_TAG}" .
```

3. Push the image:

```bash
docker push "${ECR_URI}:${IMAGE_TAG}"
```

4. Retrieve the image digest from ECR.
5. Record the digest in the release metadata.
6. Update the GitOps repository with the approved image reference.
7. Retain the previous production image for rollback.

**Result:** Every deployment can be traced to a specific application build.

---

## 8. Kubernetes and Amazon EKS

Kubernetes is responsible for orchestrating containerized applications.

It manages workloads, scheduling, networking, service discovery, storage integration, and application recovery.

Amazon EKS provides a managed Kubernetes control plane on AWS.

### 8.1 Understanding Kubernetes Architecture

A Kubernetes cluster consists of a control plane and worker nodes.

The control plane manages the cluster, while worker nodes execute application workloads.

Important control-plane components include:

- API Server.
- Scheduler.
- Controller Manager.
- etcd.

Worker-node components include:

- Kubelet.
- Container runtime.
- Networking components.

Kubernetes uses a declarative model. Engineers describe the desired state, and controllers continuously work to reconcile the actual state with that desired state.

**Example: Understanding the Kubernetes control loop**

1. Create a Deployment manifest requesting three application replicas.
2. Submit it to the API Server.
3. Kubernetes stores the desired configuration.
4. The Deployment controller creates a ReplicaSet.
5. The ReplicaSet controller ensures the required Pods exist.
6. The Scheduler selects suitable worker nodes.
7. Kubelet starts the assigned Pods through the container runtime.
8. Kubernetes continuously monitors and reconciles the workload.

Run:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

**Result:** You understand how a declarative Deployment becomes running application Pods.

### 8.2 Deploying Applications on Kubernetes

Kubernetes uses resources such as Deployments, Services, ConfigMaps, Secrets, and StatefulSets to manage application workloads.

A Deployment is commonly used for stateless applications.

**Example: Deploying a product API**

1. Create a file named `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-api
  template:
    metadata:
      labels:
        app: product-api
    spec:
      containers:
        - name: product-api
          image: ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/product-api:1.0.0
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

2. Apply the manifest:

```bash
kubectl apply -f deployment.yaml
```

3. Check the Deployment:

```bash
kubectl get deployments
```

4. Inspect the Pods:

```bash
kubectl get pods -l app=product-api
```

5. Inspect a Pod:

```bash
kubectl describe pod <pod-name>
```

6. Review application logs:

```bash
kubectl logs <pod-name>
```

**Result:** Kubernetes manages three application replicas and attempts to maintain the requested state.

### 8.3 Networking, Storage, and Application Configuration

Applications need communication, configuration, and sometimes persistent data.

Kubernetes provides several resources to support these requirements:

- Services provide stable network access to Pods.
- Ingress or Gateway API manages external HTTP traffic.
- ConfigMaps store non-sensitive configuration.
- Secrets provide a Kubernetes mechanism for sensitive configuration.
- PersistentVolumeClaims request persistent storage.
- StorageClasses define how storage is dynamically provisioned.

Kubernetes Secrets require additional security controls. Configure encryption at rest, restrictive RBAC, and preferably integrate with an external secrets management solution.

**Example: Exposing an application using a Service**

1. Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-api
spec:
  selector:
    app: product-api
  ports:
    - name: http
      port: 80
      targetPort: 3000
  type: ClusterIP
```

2. Apply the manifest:

```bash
kubectl apply -f service.yaml
```

3. Verify the Service:

```bash
kubectl get svc product-api
```

4. Inspect its endpoints:

```bash
kubectl get endpoints product-api
```

5. Test connectivity from inside the cluster using a temporary debugging Pod.

**Result:** Other applications in the cluster can access the product API through a stable Service name.

---

## 9. GitOps and Continuous Delivery with Argo CD

GitOps changes how teams manage application deployments.

Instead of manually executing deployment commands against production clusters, engineers define the desired application state in Git.

A GitOps controller continuously compares that desired state with the actual Kubernetes environment.

Argo CD is one of the most widely used tools for implementing this model.

### 9.1 Understanding GitOps Principles

GitOps is based on several important principles:

- Declarative configuration.
- Version-controlled desired state.
- Automated reconciliation.
- Continuous monitoring of actual state.
- Auditable changes and recovery.

The key difference between traditional deployment automation and GitOps is how deployment state is managed.

A traditional pipeline might directly execute:

```bash
kubectl apply -f deployment.yaml
```

In a GitOps model, the pipeline updates the Git repository, and Argo CD performs the synchronization.

**Example: Understanding the GitOps workflow**

1. A developer commits a code change.
2. CI builds and tests the application.
3. The image is pushed to ECR.
4. CI updates the image reference in the GitOps repository.
5. Argo CD detects the change.
6. Argo CD compares the Git configuration with the cluster.
7. Argo CD synchronizes the required changes.
8. Kubernetes creates or updates the application resources.

**Result:** Git becomes the central record of the intended application configuration.

### 9.2 Installing and Configuring Argo CD

Argo CD can be installed into a Kubernetes cluster using its official installation manifests or Helm chart.

For a learning environment, a basic installation is sufficient.

**Example: Installing Argo CD on EKS**

1. Create a namespace:

```bash
kubectl create namespace argocd
```

2. Install Argo CD using its official stable installation manifest:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

3. Wait for the components:

```bash
kubectl get pods -n argocd
```

4. Forward the API server service locally:

```bash
kubectl port-forward \
  svc/argocd-server \
  -n argocd 8080:443
```

5. Retrieve the initial administrator password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" \
  | base64 -d
```

6. Open `https://localhost:8080`.
7. Log in with the initial administrator credentials.
8. Change the initial password and configure appropriate access controls.

**Result:** Argo CD is installed and ready to manage Kubernetes applications.

For production, use a pinned release, managed installation process, TLS, restricted network access, and an appropriate authentication integration.

### 9.3 Implementing Automated Synchronization and Rollbacks

An Argo CD Application connects a Git repository to a Kubernetes destination.

The Application resource defines the repository, configuration path, target cluster, namespace, and synchronization behavior.

**Example: Deploying an application through Argo CD**

1. Create an `application.yaml` file:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: product-api
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example/platform-gitops.git
    targetRevision: main
    path: applications/product-api
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

2. Apply the Application resource:

```bash
kubectl apply -f application.yaml
```

3. Inspect its status:

```bash
kubectl get applications -n argocd
```

4. Open the Argo CD interface.
5. Review the application resources and synchronization status.
6. Change the image version in Git.
7. Commit and push the change.
8. Observe Argo CD detecting and synchronizing the update.

**Result:** The application is deployed through a GitOps reconciliation process.

**Important rollback distinction:** In GitOps, the preferred rollback is usually a Git revert or a new commit restoring a previously approved image version. Argo CD's application history can also help with investigation, but the Git repository should remain the authoritative source of desired state.

---

## 10. Monitoring and Observability

Deploying an application is only one part of operating it.

Production systems need continuous monitoring to identify failures, performance problems, capacity constraints, and unexpected behavior.

Observability helps engineers understand not only whether a system is working, but also why it behaves in a particular way.

### 10.1 Understanding Monitoring, Metrics, Logs, and Traces

The three major observability signals are:

**Metrics:** Numeric measurements collected over time, such as CPU usage, memory consumption, request rate, and error rate.

**Logs:** Timestamped records of events generated by applications and infrastructure.

**Traces:** Records showing how a request travels through multiple services.

Together, these signals provide a broader picture of system health.

For example, a high response time in a dashboard may indicate a problem. Metrics reveal when it started, logs provide error details, and distributed traces help identify which service introduced the delay.

**Example: Investigating a slow application**

1. Open the Grafana application dashboard.
2. Observe that request latency has increased.
3. Check CPU and memory metrics for the application Pods.
4. Inspect application logs for database timeouts.
5. Review distributed traces if tracing is available.
6. Identify the service or dependency responsible.
7. Apply a corrective change and monitor the result.

**Result:** Troubleshooting is based on evidence from multiple observability signals rather than guesswork.

### 10.2 Monitoring Kubernetes with Prometheus

Prometheus collects and stores time-series metrics.

It can monitor Kubernetes nodes, Pods, applications, and infrastructure components through exporters and scrape targets.

Prometheus uses a query language called PromQL to analyze metrics.

Useful Kubernetes metrics include:

- CPU usage.
- Memory usage.
- Pod restart counts.
- Node availability.
- Request rate.
- HTTP error rate.
- Application response time.

A common Kubernetes installation approach is the Prometheus Community `kube-prometheus-stack` Helm chart, which can install Prometheus, Grafana, and related monitoring components.

**Example: Installing a monitoring stack**

1. Add the Helm repository:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update
```

2. Create a monitoring namespace:

```bash
kubectl create namespace monitoring
```

3. Install the stack:

```bash
helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

4. Verify the Pods:

```bash
kubectl get pods -n monitoring
```

5. Inspect the Prometheus service:

```bash
kubectl get svc -n monitoring
```

6. Forward the Prometheus service port if needed.
7. Open the Prometheus interface and inspect available targets.

**Result:** You have a basic Prometheus monitoring environment running inside Kubernetes.

For production, configure persistent storage, resource limits, retention, access control, and high availability according to operational requirements.

### 10.3 Visualizing Metrics and Creating Alerts with Grafana

Grafana provides dashboards for visualizing metrics from Prometheus and other data sources.

Dashboards can display application health, infrastructure performance, capacity trends, and service-level indicators.

Alerts can notify engineers when defined conditions are violated.

**Example: Creating an application monitoring dashboard**

1. Open Grafana.
2. Configure Prometheus as a data source if it is not already configured.
3. Create a new dashboard.
4. Add a panel using a PromQL query.

For example:

```promql
sum(rate(container_cpu_usage_seconds_total[5m]))
```

This query calculates the rate of CPU consumption across matching containers.

5. Add a memory usage panel:

```promql
sum(container_memory_working_set_bytes)
```

6. Add an application availability or request error panel using metrics exposed by your application.
7. Configure an alert when a meaningful threshold is exceeded.
8. Configure a notification contact point.
9. Trigger a controlled test condition and verify the notification.

**Result:** Engineers can observe system behavior and receive alerts when important conditions occur.

---

## 11. DevSecOps: Security Across the Delivery Pipeline

Security should not be treated as a final step before production.

It must be integrated into source code management, CI pipelines, container images, infrastructure provisioning, Kubernetes configuration, and runtime operations.

This approach is commonly called DevSecOps.

### 11.1 Securing Source Code and CI/CD Pipelines

CI/CD pipelines often have access to source code, container registries, cloud infrastructure, and deployment environments.

This makes pipeline security especially important.

Important practices include:

- Use protected branches.
- Require code reviews.
- Scan dependencies.
- Run static application security testing.
- Restrict pipeline permissions.
- Protect CI/CD secrets.
- Use short-lived cloud credentials where possible.
- Audit pipeline changes.

**Example: Adding dependency checks to CI**

1. Add a dependency scanning tool to your application workflow.
2. Run the scan during pull requests.
3. Review known vulnerable dependencies.
4. Update affected packages.
5. Configure failure policies for critical findings.
6. Record exceptions with an owner and expiration date.

**Result:** Security problems are detected earlier in the development lifecycle.

### 11.2 Container and Kubernetes Security

Container security requires controls at both image-build time and runtime.

For images, use trusted base images, vulnerability scanning, and non-root execution.

For Kubernetes, use RBAC, network policies, resource limits, Pod Security Standards, and restricted workload permissions.

**Example: Applying a basic Kubernetes security context**

1. Open the application Deployment manifest.
2. Add a Pod security context:

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
```

3. Add a container security context:

```yaml
containers:
  - name: product-api
    image: example/product-api:1.0.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
          - ALL
```

4. Verify that the application supports a read-only filesystem.
5. Apply the manifest.
6. Inspect the Pod and application logs.
7. Test the application's normal behavior.

**Result:** The application runs with fewer privileges and a reduced attack surface.

### 11.3 Secrets Management and Supply Chain Security

Passwords, API keys, certificates, and database credentials must not be stored directly in Git repositories or container images.

A production architecture should use an appropriate secrets management solution.

Examples include:

- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- HashiCorp Vault.
- External Secrets Operator.
- Cloud-native workload identity integrations.

Supply chain security also involves verifying where images come from and whether they have been modified.

**Example: Using AWS Secrets Manager for an application**

1. Create a secret in AWS Secrets Manager.
2. Define a workload identity mechanism for the EKS application.
3. Grant access only to the specific secret required by that application.
4. Integrate the application with the approved secrets retrieval mechanism.
5. Configure secret rotation where appropriate.
6. Monitor access through AWS audit logs.
7. Test that unauthorized workloads cannot retrieve the secret.

**Result:** Sensitive values are managed outside application source code and are accessible only to authorized workloads.

---

## 12. Reliability, Scaling, and Production Operations

A successful deployment does not automatically mean a reliable application.

Production systems must handle failures, traffic spikes, infrastructure interruptions, and unexpected dependencies.

Reliability engineering focuses on ensuring that applications remain available and recover predictably.

### 12.1 Health Checks and Application Resilience

Kubernetes provides three important probe types:

- Startup probe: Determines whether an application has finished starting.
- Readiness probe: Determines whether an application can receive traffic.
- Liveness probe: Determines whether an application needs to be restarted.

These probes solve different problems and should not be treated as interchangeable.

**Example: Configuring application health checks**

1. Ensure that the application exposes `/health/live` and `/health/ready`.
2. Add probes to the Deployment:

```yaml
containers:
  - name: product-api
    image: example/product-api:1.0.0

    startupProbe:
      httpGet:
        path: /health/live
        port: 3000
      periodSeconds: 10
      failureThreshold: 30

    readinessProbe:
      httpGet:
        path: /health/ready
        port: 3000
      periodSeconds: 5

    livenessProbe:
      httpGet:
        path: /health/live
        port: 3000
      periodSeconds: 10
```

3. Apply the Deployment.
4. Verify that the Pods become Ready.
5. Simulate an application failure in a controlled environment.
6. Observe how Kubernetes reacts.

**Result:** Kubernetes has better information about when the application is ready to receive traffic and when it needs recovery.

### 12.2 Scaling and High Availability

Applications must handle changes in demand.

Kubernetes supports horizontal scaling through replicas and the Horizontal Pod Autoscaler (HPA).

For reliable production operation, teams should also consider node availability, multiple availability zones, Pod disruption budgets, and resource requests.

**Example: Configuring horizontal Pod autoscaling**

1. Ensure that the application Deployment defines CPU resource requests.
2. Verify that the cluster has a functioning metrics API, commonly provided by Metrics Server.
3. Create an HPA:

```bash
kubectl autoscale deployment product-api \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

4. Inspect the autoscaler:

```bash
kubectl get hpa
```

5. Generate controlled test traffic.
6. Observe replica changes:

```bash
kubectl get pods -w
```

7. Review scaling events and resource consumption.

**Result:** Kubernetes can adjust the number of application replicas based on observed resource utilization.

### 12.3 Backup, Recovery, and Disaster Recovery

Production infrastructure needs a recovery strategy.

Different resources require different backup approaches.

For example:

- Terraform repositories preserve infrastructure definitions.
- Git repositories preserve application and deployment configuration.
- Container registries preserve deployable images.
- Databases require application-consistent backup strategies.
- Kubernetes persistent volumes require storage-aware backup procedures.
- etcd backup requirements depend on the Kubernetes distribution and control-plane management model.

Managed EKS control-plane backups are not a replacement for application data backups.

**Example: Designing a recovery workflow**

1. Identify critical application components and dependencies.
2. Define recovery time objectives (RTO) and recovery point objectives (RPO).
3. Configure database backups and test restoration.
4. Back up persistent application data using a suitable storage-aware solution.
5. Keep Terraform and GitOps repositories protected and version-controlled.
6. Retain required container images.
7. Document the order in which services must be restored.
8. Execute a recovery exercise in a non-production environment.
9. Measure the actual recovery time.
10. Update the recovery documentation based on the results.

**Result:** Recovery becomes a tested operational process rather than an assumption.

---

## 13. Troubleshooting the Complete DevOps Workflow

A modern DevOps environment contains many connected systems.

When a deployment fails, the problem may originate in the application, pipeline, registry, infrastructure, Kubernetes cluster, or GitOps controller.

Effective troubleshooting means identifying which stage failed and collecting evidence before changing anything.

### 13.1 Troubleshooting Source Code and CI/CD Failures

A failed pipeline should be investigated stage by stage.

Typical problems include:

- Git authentication failures.
- Incorrect branch configuration.
- Dependency installation errors.
- Failed unit tests.
- Docker build failures.
- Missing CI variables.
- Registry authentication problems.

**Example: Troubleshooting a failed CI pipeline**

1. Open the failed pipeline execution.
2. Identify the first failed stage.
3. Inspect the complete log output.
4. Determine whether the failure is related to source code, dependencies, permissions, or infrastructure.
5. Reproduce the error locally when possible.
6. Correct the underlying issue.
7. Push a new commit.
8. Verify that the pipeline completes successfully.

Useful commands:

```bash
git status
git log --oneline
docker build -t product-api:test .
docker image ls
```

**Result:** You isolate the failure rather than making unrelated changes across the pipeline.

### 13.2 Troubleshooting Containers and Kubernetes

Kubernetes provides commands for inspecting application state and understanding why workloads fail.

Common problems include:

- `ImagePullBackOff`.
- `CrashLoopBackOff`.
- `Pending` Pods.
- Failed readiness probes.
- Insufficient CPU or memory.
- Incorrect Service selectors.
- PersistentVolumeClaim binding failures.

**Example: Investigating a Pod stuck in ImagePullBackOff**

1. List the Pods:

```bash
kubectl get pods -n production
```

2. Inspect the affected Pod:

```bash
kubectl describe pod <pod-name> -n production
```

3. Check the Events section.
4. Verify the image reference:

```bash
kubectl get deployment product-api \
  -n production \
  -o yaml
```

5. Confirm that the image exists in ECR.
6. Verify that the worker-node identity has permission to pull the image.
7. Check the image tag or digest.
8. Correct the issue and observe the Pod status.

Useful commands:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
kubectl logs <pod-name> -n production
kubectl describe deployment product-api -n production
```

**Result:** You can identify whether the problem comes from image availability, authentication, scheduling, application startup, or Kubernetes configuration.

### 13.3 Troubleshooting GitOps, Infrastructure, and Monitoring

Not all production problems originate inside application Pods.

Terraform may fail to provision resources. Argo CD may report an OutOfSync application. Prometheus may stop scraping metrics.

Each system has its own diagnostic process.

**Example: Investigating an Argo CD OutOfSync application**

1. Open the Argo CD interface.
2. Select the affected application.
3. Inspect its synchronization status.
4. Compare the desired Git configuration with the live Kubernetes resources.
5. Review the repository revision and manifest path.
6. Check whether a manual cluster change caused configuration drift.
7. Correct the desired configuration in Git.
8. Commit and push the correction.
9. Allow Argo CD to reconcile the cluster.
10. Verify that the application becomes Synced and Healthy.

For Terraform, useful diagnostic commands include:

```bash
terraform fmt -check
terraform validate
terraform plan
terraform state list
```

For Prometheus, inspect scrape targets and query results.

**Result:** You understand how to troubleshoot the systems responsible for infrastructure, deployment reconciliation, and operational visibility.

---

## 14. Building the Complete Enterprise DevOps Project

The best way to understand DevOps architecture is to implement it.

In this section, we combine the technologies from previous chapters into a practical project.

The objective is to deploy a containerized microservice application to AWS EKS using Terraform, Docker, a CI pipeline, Amazon ECR, and Argo CD.

### 14.1 Defining the Application and Infrastructure Architecture

Start by defining what the project should contain.

A practical example is an e-commerce platform with a frontend and a product API.

The architecture includes:

- AWS VPC and networking.
- EKS cluster and worker nodes.
- Amazon ECR.
- Application source repositories.
- CI pipeline.
- GitOps repository.
- Argo CD.
- Prometheus and Grafana.
- Managed database services where required.

**Example: Preparing the project structure**

1. Create the application repository:

```text
product-api/
├── src/
├── tests/
├── Dockerfile
├── package.json
└── .github/
    └── workflows/
```

2. Create the infrastructure repository:

```text
infrastructure/
├── modules/
│   ├── networking/
│   ├── eks/
│   └── iam/
└── environments/
    ├── dev/
    └── prod/
```

3. Create the GitOps repository:

```text
platform-gitops/
└── applications/
    └── product-api/
        ├── deployment.yaml
        ├── service.yaml
        └── ingress.yaml
```

4. Define the responsibilities and permissions for each repository.
5. Draw the architecture and document its dependencies.

**Result:** The project has a clear structure before implementation begins.

### 14.2 Implementing the End-to-End Automation Workflow

Now connect the components.

The infrastructure should be provisioned first, followed by application delivery and GitOps synchronization.

**Example: Implementing the complete release workflow**

1. Use Terraform to provision AWS networking and EKS.
2. Create an ECR repository for the application.
3. Configure the necessary IAM permissions.
4. Install Argo CD in the cluster.
5. Configure Argo CD to monitor the GitOps repository.
6. Configure CI to check out the application source.
7. Execute application tests.
8. Build the Docker image.
9. Scan the image for vulnerabilities.
10. Push the image to ECR.
11. Retrieve its immutable digest.
12. Update the GitOps repository with the new image reference.
13. Allow Argo CD to detect and synchronize the change.
14. Verify that Kubernetes deploys the application.
15. Confirm that monitoring systems collect the expected metrics.

**Result:** A developer commit can trigger an automated and traceable production delivery process.

### 14.3 Validating the Production Deployment

A successful pipeline does not necessarily mean a successful production deployment.

The application must be tested after deployment.

Validation should include functionality, availability, security, performance, and observability.

**Example: Performing a production deployment validation**

1. Check the application Deployment:

```bash
kubectl get deployment product-api -n production
```

2. Verify that all replicas are available:

```bash
kubectl get pods -n production
```

3. Inspect the Service:

```bash
kubectl get svc -n production
```

4. Verify the ingress or Gateway configuration.
5. Test the application endpoint.
6. Review application logs.
7. Inspect Prometheus metrics.
8. Review the Grafana dashboard.
9. Check for unexpected alerts.
10. Confirm that the deployed image digest matches the approved release.

**Result:** The deployment is validated from both application and infrastructure perspectives.

---

## 15. Advanced DevOps Practices and Continuous Improvement

Once the basic architecture is working, the next challenge is making it scalable, maintainable, and suitable for multiple development teams.

This is where platform engineering, standardized automation, and delivery performance become important.

### 15.1 Platform Engineering and Developer Self-Service

Platform engineering focuses on providing reusable capabilities that make it easier for developers to build and deploy applications.

Instead of asking every developer to understand all infrastructure components, platform teams provide standardized workflows and approved templates.

Examples include:

- Reusable CI pipeline templates.
- Standard Docker base images.
- Kubernetes application templates.
- Terraform modules.
- GitOps application templates.
- Centralized monitoring dashboards.
- Self-service deployment workflows.

**Example: Creating a reusable application deployment template**

1. Create a standard Kubernetes Deployment template.
2. Define required labels, resource requests, and health probes.
3. Define a standard Service template.
4. Add security defaults.
5. Store the templates in a shared repository.
6. Allow application teams to customize approved parameters.
7. Document how teams can onboard new applications.

**Result:** Teams can deploy applications consistently without rebuilding the same infrastructure and configuration patterns.

### 15.2 Improving Delivery Performance and Reliability

DevOps improvement should be measurable.

The DORA metrics provide a useful framework for evaluating software delivery performance.

Common measures include:

- Deployment frequency.
- Lead time for changes.
- Change failure rate.
- Failed deployment recovery time.

These metrics help teams identify bottlenecks and understand the impact of automation improvements.

**Example: Measuring delivery performance**

1. Record the time between a code commit and production deployment.
2. Track how frequently production deployments occur.
3. Record deployments that cause failures or require rollback.
4. Measure how long recovery takes.
5. Identify which pipeline stages create the most delay.
6. Improve one bottleneck at a time.
7. Compare the results over multiple delivery cycles.

**Result:** DevOps improvements are guided by measurable delivery outcomes rather than assumptions.

### 15.3 Designing a Maintainable Enterprise DevOps Platform

Enterprise environments require more than working automation scripts.

They need governance, access management, documentation, standardization, and operational ownership.

Important design considerations include:

- Separation of development, staging, and production.
- Centralized identity and access management.
- Network segmentation.
- Audit logging.
- Reusable infrastructure modules.
- Controlled deployment permissions.
- Centralized monitoring.
- Backup and recovery procedures.
- Cost management.

**Example: Establishing production deployment governance**

1. Separate production and non-production environments.
2. Define which teams can modify each environment.
3. Protect production Git branches.
4. Require reviews for production configuration changes.
5. Restrict CI/CD deployment permissions.
6. Use dedicated workload identities.
7. Configure audit logging.
8. Define incident response procedures.
9. Review access permissions regularly.
10. Document the platform operating model.

**Result:** The DevOps platform becomes easier to govern and operate as the organization grows.

---

## 16. Final Project: From Developer Commit to Production

The final project brings together everything learned throughout the course.

Your objective is to build a complete delivery platform where a developer can change application code and follow that change through testing, image creation, deployment, and monitoring.

### 16.1 Project Implementation Checklist

Use this checklist to validate your implementation.

**Source code and version control**

- [ ] Create an application repository.
- [ ] Configure branches and pull requests.
- [ ] Add automated tests.
- [ ] Create a separate GitOps repository.

**Infrastructure automation**

- [ ] Install and configure Terraform.
- [ ] Create reusable infrastructure modules.
- [ ] Provision AWS networking.
- [ ] Provision an EKS cluster.
- [ ] Configure IAM permissions.
- [ ] Create an ECR repository.

**Configuration management**

- [ ] Install Ansible.
- [ ] Create an inventory.
- [ ] Write reusable playbooks.
- [ ] Automate at least one system configuration task.

**Containerization and CI**

- [ ] Create a Dockerfile.
- [ ] Build the application image.
- [ ] Execute automated tests.
- [ ] Scan the image.
- [ ] Push the image to ECR.

**Kubernetes and GitOps**

- [ ] Deploy the application to EKS.
- [ ] Configure Services and external routing.
- [ ] Install Argo CD.
- [ ] Connect Argo CD to the GitOps repository.
- [ ] Enable the required synchronization policy.
- [ ] Test a Git-based application update.

**Observability and security**

- [ ] Install Prometheus.
- [ ] Configure Grafana.
- [ ] Create application dashboards.
- [ ] Configure alerts.
- [ ] Implement Kubernetes security controls.
- [ ] Validate secrets management.

### 16.2 Expected Results and Acceptance Criteria

The final implementation should demonstrate that the individual technologies work together as one delivery architecture.

You should be able to:

1. Commit a change to the application repository.
2. Trigger the CI pipeline automatically.
3. Run automated application tests.
4. Build a container image.
5. Publish the image to Amazon ECR.
6. Update the GitOps repository.
7. Trigger Argo CD reconciliation.
8. Deploy the application to EKS.
9. Verify the running application.
10. Monitor application and cluster health.
11. Identify a deployment failure through logs and metrics.
12. Roll back by reverting the GitOps change.

A successful project should also document its infrastructure, deployment process, security controls, and recovery procedures.

### 16.3 Further Learning and Practical Challenges

Once the basic project is complete, extend it with more advanced scenarios.

Consider implementing:

- Blue-green deployments.
- Canary releases.
- Helm-based application packaging.
- Terraform remote state and reusable modules.
- Ansible Automation Platform integration.
- External Secrets Operator with AWS Secrets Manager.
- Network policies and Pod Security Standards.
- Distributed tracing with OpenTelemetry.
- Centralized logging with Loki or another log platform.
- Automated policy enforcement.
- Multi-environment GitOps.
- Multi-cluster deployment management.

These challenges help move beyond tool familiarity and develop a deeper understanding of production engineering.

---

## Conclusion

DevOps is not about collecting as many tools as possible. It is about understanding how software, infrastructure, automation, security, and operations connect.

A developer's code commit is only the beginning of a much larger process.

Git provides version control. CI pipelines validate changes. Docker packages applications. Container registries distribute images. Terraform provisions infrastructure. Ansible automates system configuration. Kubernetes orchestrates workloads. Argo CD reconciles deployments. Prometheus and Grafana provide operational visibility.

The real engineering skill is understanding how these components interact, how failures propagate through the architecture, and how to design systems that remain reliable as they grow.

**Remember: Do not learn DevOps tool by tool. Learn the complete journey from code to production.**

Build it, break it, troubleshoot it, automate it, and improve it. That is how practical DevOps knowledge develops.
