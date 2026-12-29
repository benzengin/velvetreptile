---
{% raw %}
title: "GitOps on AWS EKS with Helm and Argo CD"
date: 2026-12-23 09:00:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, aws, eks, argocd, helm, gitops, devops, cloud-native, cicd]
description: "A practical guide to implementing GitOps-based Kubernetes deployments on AWS EKS using Helm and Argo CD, including automated synchronization, self-healing, pruning, and Git-based rollbacks."
lang: en
---
{% raw %}
# GitOps on AWS EKS with Helm and Argo CD

GitOps is more than a deployment technique. It is an operational model that makes Git the central source of truth for application configuration and infrastructure state.

By combining **Amazon Elastic Kubernetes Service (EKS)**, **Helm**, and **Argo CD**, teams can build a deployment workflow that is automated, traceable, repeatable, and easier to maintain.

In this guide, we will build a practical GitOps workflow and explore how these technologies work together.

## What You Will Learn

By the end of this guide, you will understand how to:

- Understand GitOps principles and their role in modern DevOps.
- Deploy and configure an Amazon EKS cluster.
- Package Kubernetes applications using Helm.
- Install and configure Argo CD.
- Connect Git repositories to Argo CD applications.
- Implement automated synchronization and self-healing.
- Understand pruning and resource lifecycle management.
- Perform safe rollbacks using Git revert.
- Troubleshoot synchronization and deployment problems.
- Apply enterprise-oriented GitOps practices.

---

# Table of Contents

- [1. Introduction to GitOps](#1-introduction-to-gitops)
  - [1.1 What Is GitOps?](#11-what-is-gitops)
  - [1.2 Why GitOps Matters](#12-why-gitops-matters)
  - [1.3 GitOps vs Traditional CI/CD](#13-gitops-vs-traditional-cicd)
- [2. Understanding the Architecture](#2-understanding-the-architecture)
  - [2.1 AWS EKS Architecture](#21-aws-eks-architecture)
  - [2.2 Helm Architecture](#22-helm-architecture)
  - [2.3 Argo CD Architecture](#23-argo-cd-architecture)
- [3. Preparing the AWS Environment](#3-preparing-the-aws-environment)
  - [3.1 Installing the Required Tools](#31-installing-the-required-tools)
  - [3.2 Configuring AWS Access](#32-configuring-aws-access)
  - [3.3 Creating an EKS Cluster](#33-creating-an-eks-cluster)
- [4. Understanding Helm](#4-understanding-helm)
  - [4.1 Helm Charts and Their Structure](#41-helm-charts-and-their-structure)
  - [4.2 Templates and Values](#42-templates-and-values)
  - [4.3 Managing Helm Releases](#43-managing-helm-releases)
- [5. Understanding Argo CD](#5-understanding-argo-cd)
  - [5.1 Argo CD Components](#51-argo-cd-components)
  - [5.2 Installing Argo CD on EKS](#52-installing-argo-cd-on-eks)
  - [5.3 Accessing the Argo CD Interface](#53-accessing-the-argo-cd-interface)
- [6. Designing the GitOps Repository](#6-designing-the-gitops-repository)
  - [6.1 Separating Application Code and Deployment Configuration](#61-separating-application-code-and-deployment-configuration)
  - [6.2 Structuring Helm-Based Repositories](#62-structuring-helm-based-repositories)
  - [6.3 Managing Environment-Specific Configuration](#63-managing-environment-specific-configuration)
- [7. Deploying Applications with Argo CD](#7-deploying-applications-with-argo-cd)
  - [7.1 Connecting a Git Repository](#71-connecting-a-git-repository)
  - [7.2 Creating an Argo CD Application](#72-creating-an-argo-cd-application)
  - [7.3 Synchronizing the Application](#73-synchronizing-the-application)
- [8. Automated Synchronization](#8-automated-synchronization)
  - [8.1 Understanding Auto-Sync](#81-understanding-auto-sync)
  - [8.2 Configuring Automated Deployment](#82-configuring-automated-deployment)
  - [8.3 Git as the Deployment Trigger](#83-git-as-the-deployment-trigger)
- [9. Self-Healing and Drift Detection](#9-self-healing-and-drift-detection)
  - [9.1 Understanding Configuration Drift](#91-understanding-configuration-drift)
  - [9.2 Enabling Self-Healing](#92-enabling-self-healing)
  - [9.3 Investigating and Correcting Drift](#93-investigating-and-correcting-drift)
- [10. Resource Pruning and Lifecycle Management](#10-resource-pruning-and-lifecycle-management)
  - [10.1 Understanding Pruning](#101-understanding-pruning)
  - [10.2 Enabling Automated Pruning](#102-enabling-automated-pruning)
  - [10.3 Protecting Critical Resources](#103-protecting-critical-resources)
- [11. Rollbacks with Git](#11-rollbacks-with-git)
  - [11.1 Why Git Revert Is Preferred](#111-why-git-revert-is-preferred)
  - [11.2 Performing a Git-Based Rollback](#112-performing-a-git-based-rollback)
  - [11.3 Handling Failed Deployments](#113-handling-failed-deployments)
- [12. Monitoring and Troubleshooting](#12-monitoring-and-troubleshooting)
  - [12.1 Monitoring Application Health](#121-monitoring-application-health)
  - [12.2 Troubleshooting Argo CD Synchronization](#122-troubleshooting-argo-cd-synchronization)
  - [12.3 Debugging Kubernetes Workloads](#123-debugging-kubernetes-workloads)
- [13. Security and Enterprise Best Practices](#13-security-and-enterprise-best-practices)
  - [13.1 Managing Repository Access](#131-managing-repository-access)
  - [13.2 Managing Secrets](#132-managing-secrets)
  - [13.3 Applying Least Privilege](#133-applying-least-privilege)
- [14. Advanced GitOps Workflows](#14-advanced-gitops-workflows)
  - [14.1 Managing Multiple Environments](#141-managing-multiple-environments)
  - [14.2 ApplicationSets and Multi-Cluster Management](#142-applicationsets-and-multi-cluster-management)
  - [14.3 Integrating GitLab CI or GitHub Actions](#143-integrating-gitlab-ci-or-github-actions)
- [15. Practical End-to-End Project](#15-practical-end-to-end-project)
  - [15.1 Building the Deployment Repository](#151-building-the-deployment-repository)
  - [15.2 Deploying an Application](#152-deploying-an-application)
  - [15.3 Testing Auto-Sync, Self-Healing, Pruning, and Rollback](#153-testing-auto-sync-self-healing-pruning-and-rollback)
- [16. Final Considerations](#16-final-considerations)
  - [16.1 What We Have Built](#161-what-we-have-built)
  - [16.2 Lessons Learned](#162-lessons-learned)
  - [16.3 Recommended Next Steps](#163-recommended-next-steps)

---

## 1. Introduction to GitOps

### 1.1 What Is GitOps?

GitOps is an operational approach in which Git repositories define the desired state of applications and infrastructure.

Instead of manually deploying applications to Kubernetes, engineers describe the desired configuration in Git. A GitOps controller continuously compares that configuration with the actual state of the cluster and reconciles differences.

This creates a predictable deployment process where changes are reviewed, versioned, and traceable.

**Why it matters:**

- Git becomes the central source of truth.
- Deployment changes can be reviewed through pull requests.
- Previous configurations remain available in Git history.
- Teams reduce manual deployment operations.
- Application environments become easier to reproduce.

#### Example: Understanding a GitOps Deployment

Imagine a development team wants to deploy a new version of an application.

1. An engineer updates the application's image version in a Helm values file.
2. The engineer commits and pushes the change to Git.
3. A pull request is reviewed and approved.
4. The updated configuration is merged into the deployment branch.
5. Argo CD detects the repository change.
6. Argo CD compares the desired configuration with the Kubernetes cluster.
7. Argo CD applies the required changes.
8. The application runs with the new version.

The important principle is that engineers change Git, while Argo CD handles the reconciliation process.

### 1.2 Why GitOps Matters

Traditional deployment processes often depend on scripts, manual commands, or direct access to production clusters.

These approaches can become difficult to maintain when several teams manage multiple Kubernetes environments.

GitOps introduces a consistent operational model.

**Key benefits:**

- **Consistency:** Environments follow version-controlled configuration.
- **Traceability:** Every deployment change has a corresponding Git commit.
- **Recovery:** Previous configurations can be restored.
- **Automation:** Deployment reconciliation happens continuously.
- **Security:** Engineers do not necessarily need direct deployment access to every cluster.

#### Example: Preventing Configuration Differences

Consider an organization with development, staging, and production environments.

1. The development team deploys an application manually.
2. Another engineer repeats the deployment in staging.
3. Production is configured using a different set of commands.
4. Configuration differences eventually appear between environments.
5. The team introduces GitOps and stores the desired configuration in Git.
6. Each environment uses its own values file.
7. Argo CD reconciles each cluster against its corresponding configuration.

The result is a more controlled and repeatable deployment process.

### 1.3 GitOps vs Traditional CI/CD

Traditional CI/CD pipelines often execute deployment commands directly against Kubernetes.

GitOps separates application delivery from application deployment.

A CI pipeline builds and tests the application, while a GitOps controller deploys the desired configuration.

**A typical workflow looks like this:**

- CI builds a container image.
- CI executes automated tests.
- The image is pushed to a container registry.
- The deployment repository is updated with the new image version.
- Argo CD detects the Git change.
- Argo CD deploys the application to Kubernetes.

#### Example: Combining CI and GitOps

Assume a developer pushes new application code.

1. GitLab CI starts a pipeline.
2. The pipeline builds a Docker image.
3. Automated tests validate the application.
4. The image is pushed to Amazon Elastic Container Registry (ECR).
5. A deployment repository is updated with the new image tag.
6. Argo CD detects the updated Helm configuration.
7. Kubernetes receives the new deployment specification.
8. The application gradually replaces its old version through a rolling update.

**Important:** The CI pipeline should not need unrestricted access to the production cluster. It can update the deployment repository, leaving the actual reconciliation to Argo CD.

---

## 2. Understanding the Architecture

### 2.1 AWS EKS Architecture

Amazon Elastic Kubernetes Service is a managed Kubernetes service.

AWS operates the Kubernetes control plane, while customers manage worker capacity and the workloads running on the cluster.

An EKS environment commonly includes:

- Kubernetes control plane managed by AWS.
- Worker nodes using EC2 instances or AWS Fargate.
- Amazon VPC networking.
- IAM-based authentication and authorization.
- Container images stored in Amazon ECR.
- Persistent storage through AWS storage services.

#### Example: Understanding an EKS Deployment Environment

Consider an application deployed to an EKS cluster.

1. A developer pushes code to Git.
2. CI builds the application container image.
3. The image is stored in Amazon ECR.
4. Argo CD runs inside the EKS cluster.
5. Argo CD retrieves the deployment configuration from Git.
6. Kubernetes schedules the application pods onto available worker nodes.
7. The application becomes accessible through a Kubernetes Service and, if required, an Ingress or AWS Load Balancer Controller.

This architecture separates image creation, configuration management, and workload execution.

### 2.2 Helm Architecture

Helm is a package manager for Kubernetes.

It allows engineers to define reusable Kubernetes applications through Helm charts rather than maintaining large collections of static YAML files.

A Helm chart typically contains:

- `Chart.yaml`: Chart metadata.
- `values.yaml`: Default configuration.
- `templates/`: Kubernetes resource templates.
- `charts/`: Optional chart dependencies.

Helm renders templates using the supplied values and produces Kubernetes manifests.

#### Example: Deploying an Application with Helm

Create a chart:

```bash
helm create my-app
```

Inspect its structure:

```bash
tree my-app
```

Modify `values.yaml`:

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
```

Render the chart:

```bash
helm template my-app ./my-app
```

The command generates Kubernetes manifests locally without deploying them.

This makes it possible to validate chart output before introducing it into a GitOps workflow.

### 2.3 Argo CD Architecture

Argo CD is a declarative GitOps continuous delivery tool for Kubernetes.

It continuously monitors configured Git repositories and compares their desired configuration with the live Kubernetes state.

Its architecture includes several important components:

- **API Server:** Provides the interface for users, CLI operations, and API requests.
- **Repository Server:** Retrieves Git repositories and generates Kubernetes manifests.
- **Application Controller:** Compares desired and live states and manages synchronization.
- **Redis:** Provides caching and supporting internal data storage.
- **ApplicationSet Controller:** Generates applications from templates and cluster or repository information.

#### Example: Understanding Argo CD Reconciliation

Imagine an application configured with three replicas in Git.

1. Argo CD reads the Git repository.
2. The repository server generates the desired manifests.
3. The application controller compares the desired state with Kubernetes.
4. The controller identifies whether the application is synchronized.
5. If synchronization is required, Argo CD applies the manifests.
6. Kubernetes schedules and manages the requested replicas.
7. Argo CD continues monitoring the application.

The controller continuously evaluates the application rather than relying on a single deployment command.

---

## 3. Preparing the AWS Environment

### 3.1 Installing the Required Tools

Before creating an EKS cluster, prepare the local administration environment.

The main tools used in this project are:

| Tool | Purpose |
|---|---|
| AWS CLI | Interacting with AWS services |
| kubectl | Managing Kubernetes resources |
| eksctl | Creating and managing EKS clusters |
| Helm | Packaging Kubernetes applications |
| Argo CD CLI | Managing Argo CD from the terminal |
| Git | Version control and repository management |

#### Example: Checking the Installed Tools

Verify the AWS CLI:

```bash
aws --version
```

Verify kubectl:

```bash
kubectl version --client
```

Verify Helm:

```bash
helm version
```

Verify eksctl:

```bash
eksctl version
```

Verify Git:

```bash
git --version
```

Use compatible versions of these tools and follow the current AWS EKS version-support policy when selecting a Kubernetes version.

### 3.2 Configuring AWS Access

The AWS CLI requires valid credentials and an appropriate AWS identity.

For local development, engineers can configure a named AWS CLI profile.

```bash
aws configure --profile devops-lab
```

Provide the required credentials, default region, and output format.

Test the configuration:

```bash
aws sts get-caller-identity \
  --profile devops-lab
```

This command displays the identity associated with the configured credentials.

**Security considerations:**

- Avoid committing AWS credentials to Git.
- Prefer IAM roles and temporary credentials.
- Use IAM Identity Center where appropriate.
- Apply least-privilege permissions.
- Separate development and production access.

#### Example: Preparing an AWS Profile

1. Configure the AWS CLI profile.
2. Select the intended AWS region.
3. Verify the caller identity.
4. Confirm that the identity has permission to create or manage the required EKS resources.
5. Use the same profile when executing cluster-management commands.

For example:

```bash
export AWS_PROFILE=devops-lab
export AWS_REGION=eu-central-1
```

### 3.3 Creating an EKS Cluster

An EKS cluster provides the Kubernetes environment where Argo CD and application workloads will run.

For a practical lab, `eksctl` offers a straightforward way to create a cluster.

Example configuration:

```bash
eksctl create cluster \
  --name gitops-lab \
  --region eu-central-1 \
  --nodes 2 \
  --node-type t3.medium
```

This creates an EKS cluster with two managed worker nodes using the selected instance type.

For production, use a reviewed cluster configuration that explicitly defines networking, access, encryption, logging, node groups, and availability requirements.

#### Example: Verifying the EKS Cluster

After cluster creation, configure kubectl:

```bash
aws eks update-kubeconfig \
  --region eu-central-1 \
  --name gitops-lab
```

Check the cluster connection:

```bash
kubectl cluster-info
```

List the worker nodes:

```bash
kubectl get nodes -o wide
```

Inspect the system workloads:

```bash
kubectl get pods -A
```

Before continuing, verify that:

1. The EKS control plane is active.
2. Worker nodes are in the `Ready` state.
3. System pods are healthy.
4. kubectl communicates successfully with the cluster.

---

## 4. Understanding Helm

### 4.1 Helm Charts and Their Structure

Helm charts package Kubernetes resources into reusable deployment units.

Instead of manually maintaining a Deployment, Service, ConfigMap, and other resources, engineers define templates and values.

A typical chart structure looks like this:

```text
my-app/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── _helpers.tpl
```

**Why this structure matters:**

- Templates reduce duplicated YAML.
- Values separate configuration from resource definitions.
- Charts support reusable application deployments.
- Different environments can use different values files.

#### Example: Creating a Helm Chart

Create a chart:

```bash
helm create web-app
```

Inspect the chart:

```bash
cd web-app
```

Review its default values:

```bash
cat values.yaml
```

Validate the chart:

```bash
helm lint .
```

Render its manifests:

```bash
helm template web-app .
```

This workflow helps identify template errors before deployment.

### 4.2 Templates and Values

Helm templates use Go templating syntax to generate Kubernetes manifests.

The `values.yaml` file provides the configuration consumed by those templates.

For example:

```yaml
replicaCount: 3

image:
  repository: nginx
  tag: "1.27"

service:
  type: ClusterIP
  port: 80
```

A Deployment template can reference these values:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
```

#### Example: Using Different Values for Different Environments

Create separate configuration files:

```text
values-dev.yaml
values-staging.yaml
values-prod.yaml
```

Development configuration:

```yaml
replicaCount: 1

image:
  tag: "1.27"
```

Production configuration:

```yaml
replicaCount: 4

image:
  tag: "1.27"
```

Render the production configuration:

```bash
helm template web-app ./web-app \
  -f values-prod.yaml
```

The same chart now supports multiple deployment environments without duplicating the application templates.

### 4.3 Managing Helm Releases

A Helm release represents an installed instance of a chart.

Helm provides commands to install, upgrade, inspect, and uninstall releases.

Common commands include:

```bash
helm list -A
helm status web-app
helm history web-app
helm get values web-app
helm uninstall web-app
```

In a GitOps environment, however, Argo CD normally manages the Helm-based application lifecycle.

Argo CD uses Helm to render chart templates, but it does not generally manage the application through ordinary Helm release operations in the same way as a direct `helm install` workflow.

#### Example: Comparing Helm and Argo CD Responsibilities

1. Helm defines the reusable application package.
2. Git stores the chart configuration and environment-specific values.
3. Argo CD retrieves the configuration.
4. Argo CD renders the Helm chart.
5. Argo CD applies the generated manifests.
6. Kubernetes manages the running workloads.

The distinction is important: Helm packages and renders the application, while Argo CD manages its desired state through GitOps reconciliation.

---

## 5. Understanding Argo CD

### 5.1 Argo CD Components

Argo CD uses several components to retrieve configuration, compare application state, and synchronize Kubernetes resources.

The application controller is particularly important because it performs the reconciliation process.

The repository server retrieves source configuration and generates manifests. The API server provides access through the UI, CLI, and API.

#### Example: Following an Application Through Argo CD

1. An engineer creates an Argo CD Application resource.
2. The Application references a Git repository.
3. The repository server retrieves the required files.
4. The repository server renders the Helm chart.
5. The application controller compares the rendered output with the live cluster.
6. Argo CD reports the application as `Synced` or `OutOfSync`.
7. If synchronization is enabled, the controller applies the required changes.

Understanding this flow makes troubleshooting much easier because each component has a specific responsibility.

### 5.2 Installing Argo CD on EKS

Argo CD can be installed into a dedicated Kubernetes namespace.

Create the namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD using its official installation manifests:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

For production, pin a reviewed release or chart version instead of depending on a moving `stable` reference.

Wait for the pods:

```bash
kubectl get pods -n argocd -w
```

Check the installed resources:

```bash
kubectl get deployments -n argocd
kubectl get services -n argocd
```

#### Example: Verifying the Argo CD Installation

1. Create the `argocd` namespace.
2. Apply the installation manifests.
3. Wait until the Argo CD pods become ready.
4. Inspect the deployments.
5. Check the service endpoints.
6. Confirm that all required components are running.

If a pod remains in `Pending`, `ImagePullBackOff`, or `CrashLoopBackOff`, investigate the Kubernetes events and container logs before proceeding.

### 5.3 Accessing the Argo CD Interface

For a lab environment, port forwarding is a simple way to access the Argo CD web interface.

Execute:

```bash
kubectl port-forward \
  svc/argocd-server \
  -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

Retrieve the initial administrator password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

The default username is:

```text
admin
```

After the first login, change the initial password and configure appropriate authentication and access controls.

#### Example: Logging In Through the CLI

Install the Argo CD CLI and log in:

```bash
argocd login localhost:8080 \
  --username admin \
  --password '<PASSWORD>' \
  --insecure
```

The `--insecure` option is acceptable only for a controlled lab using the default self-signed certificate. Production access should use properly configured TLS.

Verify the connection:

```bash
argocd account get-user-info
```

---

## 6. Designing the GitOps Repository

### 6.1 Separating Application Code and Deployment Configuration

A GitOps repository should clearly distinguish application source code from deployment configuration.

A common approach is to maintain two repositories:

**Application repository**

Contains:

- Application source code.
- Dockerfile.
- Unit and integration tests.
- CI pipeline definitions.

**Deployment repository**

Contains:

- Helm charts or references to charts.
- Environment-specific values.
- Argo CD Application definitions.
- Kubernetes configuration.

This separation allows application developers and platform engineers to work independently while maintaining a controlled deployment process.

#### Example: Creating Two Repositories

Create an application repository:

```text
web-app/
├── src/
├── tests/
├── Dockerfile
└── .gitlab-ci.yml
```

Create a deployment repository:

```text
gitops-config/
├── applications/
│   └── web-app.yaml
└── environments/
    ├── dev/
    │   └── values.yaml
    ├── staging/
    │   └── values.yaml
    └── prod/
        └── values.yaml
```

The CI pipeline builds the application image, while the deployment repository defines which image version should run.

### 6.2 Structuring Helm-Based Repositories

A well-organized repository reduces duplication and makes application ownership clearer.

One possible structure is:

```text
gitops-config/
├── apps/
│   ├── web-app/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   └── api-service/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
└── argocd/
    ├── applications/
    └── projects/
```

The exact structure depends on team size, deployment strategy, and application ownership.

#### Example: Organizing a Web Application

1. Store the Helm chart under `apps/web-app`.
2. Store development overrides under `environments/dev`.
3. Store production overrides under `environments/prod`.
4. Reference the correct chart and values file from the Argo CD Application.
5. Review configuration changes through Git pull requests.

This structure provides a clear separation between reusable application templates and environment-specific settings.

### 6.3 Managing Environment-Specific Configuration

Development, staging, and production environments often require different resource allocations and deployment settings.

Helm values files allow these differences to be managed without creating separate charts.

For example:

```yaml
# environments/dev/values.yaml

replicaCount: 1

resources:
  requests:
    cpu: 100m
    memory: 128Mi
```

Production:

```yaml
# environments/prod/values.yaml

replicaCount: 4

resources:
  requests:
    cpu: 500m
    memory: 512Mi
```

#### Example: Promoting an Application Between Environments

1. Deploy version `1.0.0` to development.
2. Run automated tests.
3. Promote the same image version to staging.
4. Perform integration and acceptance tests.
5. Submit a production configuration change through a pull request.
6. Approve and merge the change.
7. Allow Argo CD to synchronize production.

Promoting the same immutable image across environments improves consistency and reduces unexpected differences.

---

## 7. Deploying Applications with Argo CD

### 7.1 Connecting a Git Repository

Argo CD needs access to the repository containing the desired Kubernetes configuration.

Repositories can be public or private.

For private repositories, configure authentication using supported credentials, deploy keys, or other approved access methods.

Example CLI command:

```bash
argocd repo add \
  https://github.com/example/gitops-config.git
```

For a private repository, supply the appropriate authentication configuration rather than embedding credentials in scripts or Git URLs.

#### Example: Verifying Repository Access

1. Open the Argo CD interface.
2. Navigate to repository settings.
3. Add the Git repository.
4. Configure authentication if required.
5. Verify the repository connection.
6. Confirm that Argo CD can access the expected branch and files.

A successful repository connection is a prerequisite for application manifest generation.

### 7.2 Creating an Argo CD Application

An Argo CD Application connects a Git source to a Kubernetes destination.

The following example deploys a Helm chart stored in a Git repository.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-app
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/example/gitops-config.git
    targetRevision: main
    path: apps/web-app
    helm:
      valueFiles:
        - values.yaml

  destination:
    server: https://kubernetes.default.svc
    namespace: web-app

  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

Apply the Application:

```bash
kubectl apply -f web-app.yaml
```

Argo CD now knows where to retrieve the configuration and where to deploy the resulting resources.

#### Example: Deploying the Application

1. Create the Helm chart.
2. Add the chart to the Git repository.
3. Create the Argo CD Application manifest.
4. Define the repository URL.
5. Define the target branch.
6. Define the chart path.
7. Define the destination namespace.
8. Apply the Application manifest.
9. Inspect the application in the Argo CD interface.

### 7.3 Synchronizing the Application

Argo CD distinguishes between two important application conditions:

- **Synced:** The live resources match the desired configuration.
- **OutOfSync:** Differences exist between the desired and live states.

Application health is a separate concept. An application can be synchronized while some workloads are unhealthy.

Manual synchronization can be triggered through the UI or CLI.

```bash
argocd app sync web-app
```

Check application status:

```bash
argocd app get web-app
```

#### Example: Performing the First Deployment

1. Create the Application resource.
2. Wait for Argo CD to retrieve the repository.
3. Review the generated manifests.
4. Trigger synchronization.
5. Check the Kubernetes namespace.
6. Verify that the Deployment and Service exist.
7. Confirm that the pods become ready.

```bash
kubectl get all -n web-app
```

This confirms that the desired configuration has been applied to the cluster.

---

## 8. Automated Synchronization

### 8.1 Understanding Auto-Sync

Automated synchronization allows Argo CD to apply changes without requiring an engineer to manually trigger each deployment.

When Argo CD detects a difference between the desired state and the live cluster, it can automatically synchronize the application.

This is particularly useful for environments where approved Git changes should be deployed consistently.

**Benefits include:**

- Faster deployments.
- Fewer manual operations.
- Consistent reconciliation.
- Reduced deployment errors.
- A predictable Git-based release process.

#### Example: Understanding Auto-Sync

1. An engineer changes the image tag in `values.yaml`.
2. The change is committed and pushed.
3. Argo CD detects the updated repository revision.
4. The application becomes `OutOfSync`.
5. Auto-Sync initiates deployment.
6. Kubernetes performs the required rolling update.
7. Argo CD reports the new application state.

### 8.2 Configuring Automated Deployment

Enable automated synchronization in the Application manifest:

```yaml
spec:
  syncPolicy:
    automated:
      enabled: true
      prune: false
      selfHeal: false
    syncOptions:
      - CreateNamespace=true
```

This configuration enables automatic synchronization while leaving pruning and self-healing disabled.

The explicit `enabled` field is supported by current Argo CD versions; check the documentation for the version deployed in your cluster.

#### Example: Testing Auto-Sync

1. Deploy an application with automated synchronization enabled.
2. Change the replica count in the Helm values file.
3. Commit and push the update.
4. Wait for Argo CD to detect the new revision.
5. Inspect the application synchronization status.
6. Verify the replica count in Kubernetes.

```bash
kubectl get deployment -n web-app
```

The cluster should converge toward the new replica count without a manual synchronization command.

### 8.3 Git as the Deployment Trigger

In a GitOps workflow, a Git change is the primary trigger for deployment reconciliation.

Argo CD can periodically poll the repository or receive webhook notifications to discover changes more quickly.

A webhook can reduce detection latency, but it does not replace Argo CD's reconciliation process.

#### Example: Updating an Application Image

Assume the application currently runs version `1.0.0`.

Update the Helm values:

```yaml
image:
  repository: nginx
  tag: "1.27"
```

Then:

1. Commit the updated configuration.
2. Push it to the deployment repository.
3. Argo CD detects the repository change.
4. Argo CD renders the updated Helm chart.
5. The application controller identifies the required changes.
6. The new image is deployed.
7. Kubernetes performs the rolling update.

The deployment is now traceable to a specific Git commit.

---

## 9. Self-Healing and Drift Detection

### 9.1 Understanding Configuration Drift

Configuration drift occurs when the actual Kubernetes state differs from the configuration stored in Git.

This can happen when an engineer manually modifies a resource using kubectl or when another automation system changes it.

For example, Git defines three replicas, but someone manually changes the Deployment to five replicas.

Without reconciliation, the cluster may continue running an unexpected configuration.

#### Example: Creating Configuration Drift

First, inspect the Deployment:

```bash
kubectl get deployment web-app \
  -n web-app
```

Manually change the replica count:

```bash
kubectl scale deployment web-app \
  --replicas=5 \
  -n web-app
```

If Git still defines three replicas, the live cluster no longer matches the desired configuration.

Argo CD can detect this difference and report the application as `OutOfSync`.

### 9.2 Enabling Self-Healing

Self-healing allows Argo CD to automatically correct certain live-state changes that conflict with the desired configuration.

Enable it in the Application manifest:

```yaml
spec:
  syncPolicy:
    automated:
      enabled: true
      prune: false
      selfHeal: true
```

With self-healing enabled, Argo CD can reconcile manual changes even when the Git repository itself has not changed.

#### Example: Automatically Correcting Replica Drift

1. Define three replicas in the Helm values file.
2. Enable automated synchronization and self-healing.
3. Deploy the application.
4. Manually scale the Deployment to five replicas.
5. Argo CD detects the live-state difference.
6. Argo CD reconciles the resource.
7. Kubernetes returns the Deployment to three replicas.

Verify the result:

```bash
kubectl get deployment web-app \
  -n web-app
```

**Operational consideration:** Self-healing is useful when Git must remain authoritative, but it can also overwrite intentional emergency changes. Establish an operational procedure for temporary production interventions.

### 9.3 Investigating and Correcting Drift

Not every difference should be treated as an application error.

Some Kubernetes controllers modify resource fields dynamically. Examples include injected defaults, assigned IP addresses, or generated metadata.

Engineers must understand whether a difference is:

- An unauthorized manual modification.
- An expected Kubernetes controller update.
- A configuration mismatch.
- A resource ownership conflict.

#### Example: Investigating an OutOfSync Application

1. Open the application in Argo CD.
2. Inspect the resource tree.
3. Identify the resource marked as `OutOfSync`.
4. Compare the desired and live manifests.
5. Determine whether the difference is expected.
6. Correct the Git configuration if necessary.
7. Allow Argo CD to reconcile the application.

Useful commands:

```bash
argocd app diff web-app
argocd app get web-app
kubectl describe deployment web-app -n web-app
```

The goal is not simply to eliminate differences. It is to understand why they exist.

---

## 10. Resource Pruning and Lifecycle Management

### 10.1 Understanding Pruning

Pruning is the process of removing Kubernetes resources that are no longer defined in the desired configuration.

For example, if a Service is removed from Git, Argo CD can remove the corresponding live resource when pruning is enabled.

This keeps the cluster aligned with the repository.

However, pruning can be dangerous if critical resources are removed accidentally.

#### Example: Understanding Resource Removal

1. A Git repository contains a Deployment and a Service.
2. Argo CD synchronizes both resources.
3. An engineer removes the Service manifest from the chart or configuration.
4. The repository is updated.
5. Argo CD identifies the Service as no longer part of the desired state.
6. If pruning is enabled, Argo CD deletes the managed Service.

The cluster now reflects the updated Git configuration.

### 10.2 Enabling Automated Pruning

Pruning can be enabled in the automated synchronization policy.

```yaml
spec:
  syncPolicy:
    automated:
      enabled: true
      prune: true
      selfHeal: true
```

With this configuration:

- New resources can be created automatically.
- Existing resources can be updated.
- Manual drift can be corrected.
- Resources removed from the desired state can be deleted.

#### Example: Testing Automated Pruning

1. Deploy an application containing a Service.
2. Confirm that the Service exists.
3. Enable automated pruning.
4. Remove the Service definition from the Git configuration.
5. Commit and push the change.
6. Wait for Argo CD to detect the updated configuration.
7. Verify that the Service is removed.

```bash
kubectl get services -n web-app
```

Perform this exercise in a lab namespace. Never test destructive pruning against critical production resources without an approved change procedure.

### 10.3 Protecting Critical Resources

Not every Kubernetes resource should be deleted automatically.

Persistent storage, databases, and shared infrastructure require additional protection.

Important controls include:

- Restricting repository write permissions.
- Reviewing destructive changes through pull requests.
- Using Kubernetes resource retention policies where appropriate.
- Applying Argo CD resource deletion protection where supported.
- Separating infrastructure resources from application resources.
- Maintaining tested backup and recovery procedures.

For persistent volumes, Kubernetes reclaim policies and storage-provider behavior must be understood before deleting associated claims or storage resources.

#### Example: Protecting Persistent Data

Imagine an application uses a PersistentVolumeClaim.

1. The application chart defines the PVC.
2. The PVC is deployed through Argo CD.
3. An engineer removes the PVC definition from Git.
4. Argo CD identifies the resource for deletion.
5. The team reviews whether the data must be retained.
6. The team applies the appropriate protection and retention strategy.
7. Only an approved change proceeds.

A GitOps controller should automate desired-state management, not remove the need for data-protection decisions.

---

## 11. Rollbacks with Git

### 11.1 Why Git Revert Is Preferred

GitOps uses Git as the source of truth.

When a deployment introduces an issue, the preferred recovery approach is often to revert the configuration change rather than manually modifying the cluster.

`git revert` creates a new commit that reverses the changes introduced by an earlier commit.

This preserves the history of the repository.

**Why this is valuable:**

- The rollback is visible and auditable.
- The repository remains consistent with the cluster.
- Teams can review the recovery change.
- Argo CD can automatically reconcile the previous configuration.
- The deployment history remains understandable.

#### Example: Understanding a Git Revert

Imagine a developer changes the application image from version `1.0.0` to `2.0.0`.

The new release introduces a production issue.

Instead of manually changing the Deployment, the team reverts the configuration commit.

Argo CD then detects the restored configuration and reconciles the cluster.

### 11.2 Performing a Git-Based Rollback

First, inspect the Git history:

```bash
git log --oneline
```

Example output:

```text
a123456 Update application image to 2.0.0
b123456 Configure application resources
c123456 Initial application deployment
```

Revert the problematic commit:

```bash
git revert a123456
```

Push the new commit:

```bash
git push origin main
```

Argo CD detects the new repository state and reconciles the application.

#### Example: Rolling Back a Failed Application Release

1. A new application version is deployed.
2. Monitoring detects increased error rates.
3. The team identifies the deployment configuration commit.
4. An engineer executes `git revert`.
5. A pull request is reviewed if required by the repository workflow.
6. The rollback commit is merged.
7. Argo CD detects the updated configuration.
8. The previous application image version is restored.
9. The team verifies application health.

**Important:** A Git revert restores configuration, not necessarily application data. Database migrations, external side effects, and incompatible persistent data may require separate recovery procedures.

### 11.3 Handling Failed Deployments

Not all deployment failures require a rollback.

The team should first identify the failure category.

Typical causes include:

- Incorrect container image references.
- Failed health checks.
- Insufficient CPU or memory.
- Missing configuration.
- Invalid Kubernetes manifests.
- Failed dependencies.
- Database compatibility issues.

#### Example: Troubleshooting a Failed Release

1. Inspect the Argo CD application status.
2. Identify the resource that failed.
3. Inspect the Deployment and pod status.
4. Review container logs.
5. Inspect Kubernetes events.
6. Determine whether the issue is configuration-related or application-related.
7. Fix the issue or revert the Git change.
8. Confirm that the application returns to a healthy state.

Useful commands:

```bash
argocd app get web-app

kubectl get pods -n web-app

kubectl describe deployment web-app \
  -n web-app

kubectl logs deployment/web-app \
  -n web-app

kubectl get events -n web-app \
  --sort-by=.metadata.creationTimestamp
```

The objective is to restore service while preserving a reliable and auditable deployment history.

---

## 12. Monitoring and Troubleshooting

### 12.1 Monitoring Application Health

Synchronization status and application health describe different things.

An application can be `Synced` while a pod is failing.

For example, Git may correctly define three replicas, but the pods may not become ready because the container cannot start.

Argo CD evaluates health using resource-specific health assessments and application conditions.

#### Example: Investigating an Unhealthy Application

1. Open the application in Argo CD.
2. Check its synchronization status.
3. Check its health status.
4. Inspect the resource tree.
5. Identify unhealthy resources.
6. Use kubectl to inspect the affected pods.
7. Review logs and Kubernetes events.
8. Correct the underlying issue.

Useful commands:

```bash
kubectl get pods -n web-app -o wide

kubectl get deployments -n web-app

kubectl describe pod <pod-name> \
  -n web-app
```

### 12.2 Troubleshooting Argo CD Synchronization

Synchronization problems can occur at different stages.

For example:

- Argo CD cannot access the Git repository.
- The requested branch or path does not exist.
- Helm template rendering fails.
- Kubernetes rejects a manifest.
- The destination namespace is unavailable.
- The Argo CD service account lacks permission.

#### Example: Troubleshooting an OutOfSync Application

1. Run:

```bash
argocd app get web-app
```

2. Review the synchronization status and error message.
3. Compare the desired and live resources:

```bash
argocd app diff web-app
```

4. Validate the Helm chart locally:

```bash
helm lint ./apps/web-app
```

5. Render the chart:

```bash
helm template web-app ./apps/web-app
```

6. Inspect repository connectivity.
7. Review Argo CD controller and repository-server logs if necessary.
8. Correct the configuration and commit the fix.

Troubleshooting should follow the deployment pipeline from source retrieval to manifest generation and finally Kubernetes application.

### 12.3 Debugging Kubernetes Workloads

Argo CD manages deployment reconciliation, but Kubernetes remains responsible for scheduling and running workloads.

Understanding Kubernetes troubleshooting is therefore essential.

Common workload problems include:

- `Pending`
- `ImagePullBackOff`
- `ErrImagePull`
- `CrashLoopBackOff`
- `CreateContainerConfigError`
- Failed readiness or liveness probes

#### Example: Investigating ImagePullBackOff

Assume a pod cannot download its container image.

1. Inspect the pod:

```bash
kubectl get pods -n web-app
```

2. Describe the affected pod:

```bash
kubectl describe pod <pod-name> \
  -n web-app
```

3. Inspect the events.
4. Verify the image repository and tag.
5. Confirm that the image exists in ECR.
6. Check the node's image-pull permissions or configured image pull secret.
7. Correct the Helm values file.
8. Commit the fix.
9. Allow Argo CD to reconcile the application.

This demonstrates an important principle: GitOps can automate deployment, but it cannot eliminate the need for Kubernetes operational knowledge.

---

## 13. Security and Enterprise Best Practices

### 13.1 Managing Repository Access

Git is the central source of truth, so repository security directly affects the Kubernetes environment.

An unauthorized change to a production deployment repository can result in an unauthorized deployment.

Recommended controls include:

- Branch protection.
- Mandatory pull-request reviews.
- Restricted write access.
- Signed commits where appropriate.
- Protected production branches.
- Auditable approval processes.

#### Example: Protecting Production Configuration

1. Create a protected production branch.
2. Restrict direct pushes.
3. Require pull requests for deployment changes.
4. Require approval from designated reviewers.
5. Run automated validation checks.
6. Merge only approved changes.
7. Allow Argo CD to deploy the updated configuration.

This makes Git repository governance part of the production security model.

### 13.2 Managing Secrets

Application credentials should never be stored as plain text in Git.

GitOps repositories should contain references to secret-management systems rather than exposing sensitive values.

Common approaches include:

- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- External Secrets Operator.
- Sealed Secrets.
- SOPS with an appropriate encryption mechanism.

#### Example: Using External Secrets Operator

An application requires a database password.

1. Store the password in AWS Secrets Manager.
2. Install and configure External Secrets Operator.
3. Configure the required AWS IAM permissions.
4. Define an `ExternalSecret` resource in Git.
5. Deploy the resource through Argo CD.
6. External Secrets Operator retrieves the secret.
7. Kubernetes receives the corresponding Secret.
8. The application consumes the secret through an environment variable or mounted volume.

This approach separates secret storage from ordinary application configuration.

### 13.3 Applying Least Privilege

Argo CD requires permissions to manage resources in its destination clusters.

Giving it unrestricted administrative permissions may simplify initial setup, but it increases the potential impact of compromised credentials or configuration mistakes.

Enterprise deployments should consider:

- Argo CD Projects.
- Destination namespace restrictions.
- Repository allowlists.
- Kubernetes RBAC.
- Separate production and non-production access.
- Dedicated service accounts.
- Restricted administrative access.

#### Example: Restricting an Application Project

An Argo CD AppProject can restrict which repositories and destinations an application may use.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/example/gitops-config.git

  destinations:
    - namespace: web-app
      server: https://kubernetes.default.svc

  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: ""
      kind: Service
    - group: ""
      kind: ConfigMap
```

This example permits selected namespaced resources in a specific destination namespace. Additional resource types should be added only when required.

---

## 14. Advanced GitOps Workflows

### 14.1 Managing Multiple Environments

As an organization grows, managing multiple application environments becomes increasingly important.

A common model separates environment configuration while reusing the same Helm chart.

For example:

```text
gitops-config/
├── apps/
│   └── web-app/
│       ├── Chart.yaml
│       └── templates/
└── environments/
    ├── dev/
    │   └── values.yaml
    ├── staging/
    │   └── values.yaml
    └── prod/
        └── values.yaml
```

#### Example: Promoting Releases Across Environments

1. Deploy a new image version to development.
2. Execute automated tests.
3. Promote the same image version to staging.
4. Run integration tests.
5. Obtain production approval.
6. Update production values.
7. Merge the approved configuration.
8. Let Argo CD synchronize production.

The same application artifact moves through the environments, while configuration differences remain explicit.

### 14.2 ApplicationSets and Multi-Cluster Management

Argo CD ApplicationSets help generate and manage multiple Application resources from templates.

This becomes useful when an organization operates several clusters or manages many applications.

For example, an ApplicationSet can generate applications based on a list of environments or clusters.

#### Example: Generating Applications for Multiple Clusters

A simplified ApplicationSet:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: web-app-environments
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - environment: dev
            namespace: web-app-dev
          - environment: staging
            namespace: web-app-staging

  template:
    metadata:
      name: 'web-app-{{environment}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/example/gitops-config.git
        targetRevision: main
        path: apps/web-app
        helm:
          valueFiles:
            - '../../environments/{{environment}}/values.yaml'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{namespace}}'
```

1. Define the environments.
2. Create the ApplicationSet.
3. Apply it to the Argo CD namespace.
4. Argo CD generates the corresponding Application resources.
5. Each Application reconciles its own environment.

For a multi-cluster implementation, configure the destination server for each registered cluster and ensure the referenced repository paths are valid.

### 14.3 Integrating GitLab CI or GitHub Actions

GitOps does not replace CI pipelines. It changes how deployments are initiated and reconciled.

A CI pipeline remains responsible for building, testing, scanning, and publishing application images.

The deployment repository then receives the new image reference.

#### Example: GitLab CI and Argo CD Workflow

A simplified GitLab pipeline:

```yaml
stages:
  - build
  - test
  - publish

build:
  stage: build
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA" .

test:
  stage: test
  script:
    - echo "Run application tests here"

publish:
  stage: publish
  script:
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"
```

A complete pipeline must also authenticate to the registry and build or push the image using the appropriate runner configuration.

The deployment workflow can then update the Helm values in a separate repository.

1. Developer pushes application code.
2. GitLab CI builds the container image.
3. Tests and security scans run.
4. The image is pushed to a registry.
5. The pipeline creates a deployment configuration update.
6. The update is reviewed and merged.
7. Argo CD detects the new image reference.
8. Argo CD deploys the new application version.

**Important:** Use immutable image tags, such as a Git commit SHA, rather than relying exclusively on mutable tags like `latest`.

---

## 15. Practical End-to-End Project

This section combines the concepts into a hands-on project.

The objective is to deploy a simple application to AWS EKS using Helm and Argo CD, then test automated synchronization, self-healing, pruning, and Git-based rollback.

### 15.1 Building the Deployment Repository

Create a repository:

```text
gitops-lab/
├── apps/
│   └── web-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
└── argocd/
    └── web-app.yaml
```

Create `Chart.yaml`:

```yaml
apiVersion: v2
name: web-app
description: A simple GitOps demonstration application
type: application
version: 0.1.0
appVersion: "1.27"
```

Create `values.yaml`:

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
```

Create `templates/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
```

Create `templates/service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
```
Validate the chart:

```bash
helm lint apps/web-app
```

Render the manifests:

```bash
helm template web-app apps/web-app
```

Commit and push the repository.

#### Example: Validating the Repository

1. Check that the directory structure is correct.
2. Validate `Chart.yaml`.
3. Review the values file.
4. Run `helm lint`.
5. Render the templates.
6. Inspect the resulting Kubernetes resources.
7. Push the validated configuration to Git.

### 15.2 Deploying an Application

Create `argocd/web-app.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-app
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/example/gitops-lab.git
    targetRevision: main
    path: apps/web-app

  destination:
    server: https://kubernetes.default.svc
    namespace: web-app

  syncPolicy:
    automated:
      enabled: true
      prune: false
      selfHeal: false
    syncOptions:
      - CreateNamespace=true
```

Replace the example repository URL with your actual repository URL.

Apply the manifest:

```bash
kubectl apply -f argocd/web-app.yaml
```

Inspect the application:

```bash
argocd app get web-app
```

Verify the Kubernetes resources:

```bash
kubectl get all -n web-app
```

#### Example: Verifying the Deployment

1. Confirm that the Argo CD Application exists.
2. Verify that the repository is accessible.
3. Check that the application is synchronized.
4. Verify the Deployment and Service.
5. Confirm that both pods are running.
6. Check that the application responds to requests.

Port-forward the Service:

```bash
kubectl port-forward \
  svc/web-app \
  -n web-app 8081:80
```

Test it:

```bash
curl http://localhost:8081
```

You should receive the default NGINX response.

### 15.3 Testing Auto-Sync, Self-Healing, Pruning, and Rollback

Now test the most important GitOps capabilities.

First, update the Application synchronization policy:

```yaml
syncPolicy:
  automated:
    enabled: true
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=true
```

Commit and push the change.

**Test 1: Auto-Sync**

1. Change `replicaCount` from `2` to `3`.
2. Commit and push the update.
3. Wait for Argo CD to detect the change.
4. Verify that the Deployment scales to three replicas.

```bash
kubectl get deployment web-app -n web-app
```

**Test 2: Self-Healing**

1. Confirm that Git defines three replicas.
2. Manually scale the Deployment to five replicas.

```bash
kubectl scale deployment web-app \
  --replicas=5 \
  -n web-app
```

3. Wait for Argo CD to detect the drift.
4. Verify that the Deployment returns to three replicas.

**Test 3: Pruning**

1. Remove the Service definition from the Helm chart.
2. Commit and push the change.
3. Wait for Argo CD to synchronize.
4. Verify that the Service is removed.

```bash
kubectl get services -n web-app
```

Use a disposable lab environment for this test.

**Test 4: Git-Based Rollback**

1. Change the image tag or replica configuration.
2. Commit and push the change.
3. Verify that Argo CD deploys it.
4. Identify the commit that introduced the change.
5. Revert that commit.

```bash
git log --oneline

git revert <commit-id>

git push origin main
```

6. Wait for Argo CD to reconcile the reverted configuration.
7. Verify the restored application state.

**Final validation checklist:**

- [ ] EKS cluster is operational.
- [ ] Argo CD is installed and accessible.
- [ ] Git repository connection is healthy.
- [ ] Helm chart passes validation.
- [ ] Application deploys successfully.
- [ ] Auto-Sync deploys Git changes.
- [ ] Self-Healing corrects manual drift.
- [ ] Pruning removes resources no longer desired.
- [ ] Git revert restores the previous configuration.
- [ ] Application health is verified after each operation.

---

## 16. Final Considerations

### 16.1 What We Have Built

Throughout this guide, we created a GitOps-based deployment workflow using AWS EKS, Helm, and Argo CD.

The resulting architecture separates application development, image creation, configuration management, and Kubernetes deployment.

The main workflow is:

1. Developers write and commit application code.
2. CI builds and tests container images.
3. Images are published to a container registry.
4. Deployment configuration is updated in Git.
5. Argo CD retrieves the desired configuration.
6. Helm renders the Kubernetes manifests.
7. Argo CD synchronizes the resources.
8. Kubernetes runs the application.
9. Argo CD continuously monitors and reconciles the state.

This approach provides a foundation for scalable and auditable Kubernetes delivery.

### 16.2 Lessons Learned

The most important lesson is that GitOps is not simply about installing Argo CD.

It requires a clear understanding of how Git, Kubernetes, Helm, CI pipelines, and access controls work together.

Key takeaways:

- Git should represent the desired state of managed resources.
- Helm makes Kubernetes configuration reusable.
- Argo CD continuously reconciles desired and live states.
- Auto-Sync reduces manual deployment operations.
- Self-Healing corrects unwanted configuration drift.
- Pruning removes resources that are no longer desired.
- Git revert provides an auditable configuration rollback.
- Security and repository governance are essential in production.

A successful GitOps implementation depends on both technical automation and well-defined operational practices.

### 16.3 Recommended Next Steps

Once the basic workflow is operational, extend the project with more advanced capabilities.

Recommended exercises:

1. Integrate GitLab CI or GitHub Actions for image building and publishing.
2. Store application images in Amazon ECR.
3. Introduce External Secrets Operator with AWS Secrets Manager.
4. Implement separate development, staging, and production environments.
5. Configure Argo CD Projects and Kubernetes RBAC.
6. Explore ApplicationSets for multi-cluster deployments.
7. Integrate Prometheus and Grafana for monitoring.
8. Introduce policy enforcement and automated manifest validation.
9. Test disaster recovery and cluster recreation.
10. Implement pull-request-based promotion workflows.

The goal is to move beyond a working demonstration and develop a deployment platform that is secure, maintainable, and suitable for real enterprise workloads.

---

## Conclusion

Combining Helm, Argo CD, and Amazon EKS provides a powerful foundation for modern Kubernetes delivery.

Helm helps package and configure applications. Git provides version-controlled desired state. Argo CD continuously reconciles that state with the Kubernetes cluster.

Together, they make deployments more predictable and provide a clear operational model for managing applications across environments.

**The central principle is simple: change Git, review the change, and let the GitOps controller reconcile the cluster.**

That is the foundation of a reliable GitOps workflow.

---

*Happy learning, and keep building!* 🚀

#Kubernetes #AWS #EKS #DevOps #GitOps #ArgoCD #Helm #CloudNative #PlatformEngineering #CI_CD
{% endraw %}
{% endraw %}
