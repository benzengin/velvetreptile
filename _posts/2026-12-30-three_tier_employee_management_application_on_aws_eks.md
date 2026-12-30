---
title: "Building and Deploying a Three-Tier Employee Management Application on AWS EKS"
date: 2026-12-30 10:40:00 +0100
categories: [DevOps, Cloud Engineering, Kubernetes]
tags: [aws, eks, terraform, docker, ecr, rds, postgresql, argocd, gitops, nginx, cert-manager, prometheus, grafana, github-actions]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: Infrastructure as Code & Data Foundations](#section-1-infrastructure-as-code--data-foundations)
  - [1.1 Provisioning Multi-AZ VPC & EKS with Terraform](#11-provisioning-multi-az-vpc--eks-with-terraform)
    - [Example](#example)
  - [1.2 Provisioning PostgreSQL on Amazon RDS](#12-provisioning-postgresql-on-amazon-rds)
    - [Example](#example-1)
- [Section 2: Containerization & Registry Automation](#section-2-containerization--registry-automation)
  - [2.1 Dockerizing the Frontend & Backend Tiers](#21-dockerizing-the-frontend--backend-tiers)
    - [Example](#example-2)
  - [2.2 Storing Container Images in Amazon ECR](#22-storing-container-images-in-amazon-ecr)
    - [Example](#example-3)
- [Section 3: Kubernetes Orchestration & GitOps Delivery](#section-3-kubernetes-orchestration--gitops-delivery)
  - [3.1 Deploying Workloads on Amazon EKS](#31-deploying-workloads-on-amazon-eks)
    - [Example](#example-4)
  - [3.2 Continuous Delivery with ArgoCD & GitOps](#32-continuous-delivery-with-argocd--gitops)
    - [Example](#example-5)
- [Section 4: Traffic Routing, HTTPS & Observability](#section-4-traffic-routing-https--observability)
  - [4.1 NGINX Ingress & Automated TLS with cert-manager](#41-nginx-ingress--automated-tls-with-cert-manager)
    - [Example](#example-6)
  - [4.2 Monitoring with Prometheus & Grafana](#42-monitoring-with-prometheus--grafana)
    - [Example](#example-7)
- [Section 5: End-to-End CI/CD & System Validation](#section-5-end-to-end-cicd--system-validation)
  - [5.1 Automating Terraform & Deployments with GitHub Actions](#51-automating-terraform--deployments-with-github-actions)
    - [Example](#example-8)
  - [5.2 Validating the Complete Three-Tier System](#52-validating-the-complete-three-tier-system)
    - [Example](#example-9)

## Section 1: Infrastructure as Code & Data Foundations

*Automating the underlying AWS network, compute cluster, and relational database before deploying a single container.*

### 1.1 Provisioning Multi-AZ VPC & EKS with Terraform

Building a production Kubernetes environment manually in the AWS Console is slow and impossible to reproduce reliably. Using **Terraform** to declare your Multi-AZ VPC, public/private subnets, NAT Gateways, IAM roles, and EKS cluster guarantees consistent infrastructure across environments.

* **Reproducible architecture:** Spins up the entire VPC and EKS cluster from version-controlled HCL files.
* **High availability:** Spreads worker nodes across multiple Availability Zones to tolerate zone failures.
* **Network security:** Isolates EKS worker nodes inside private subnets while reserving public subnets for load balancers.

#### Example

Provision the VPC and EKS foundation using modular Terraform:

1. **Organize Modules:** Split your code into `modules/vpc`, `modules/eks`, and `modules/rds` with a shared encrypted S3 remote backend.
2. **Define Multi-AZ Networking:** Configure `10.0.0.0/16` with two public subnets, two private subnets, an Internet Gateway, and NAT Gateways.
3. **Provision EKS:** Declare the EKS control plane and managed node groups targeting your private subnet IDs.
4. **Apply & Connect:** Run `terraform init && terraform apply`, then execute `aws eks update-kubeconfig --name employee-eks --region eu-central-1`.

### 1.2 Provisioning PostgreSQL on Amazon RDS

In a three-tier architecture, the **data tier** needs durability, backups, and strict access controls. **Amazon RDS for PostgreSQL** removes the operational burden of running databases inside ephemeral Kubernetes pods while staying locked inside your private VPC subnets.

* **Managed reliability:** Automated daily snapshots, minor-version patching, and Multi-AZ failover support.
* **Strict network isolation:** Blocks public internet access and permits TCP port `5432` strictly from EKS worker nodes.
* **Decoupled scaling:** Restarts or scales backend API pods freely without risking employee records.

#### Example

Deploy a private PostgreSQL instance for the Employee Management app:

1. **Create DB Subnet Group:** Attach your two private subnets inside the Terraform RDS module.
2. **Restrict Security Group:** Allow inbound TCP `5432` *only* from the EKS node security group ID.
3. **Launch PostgreSQL:** Provision an RDS PostgreSQL instance with `publicly_accessible = false` and encryption at rest enabled.
4. **Export Endpoint:** Output the RDS hostname and store database credentials securely in Kubernetes Secrets or AWS Secrets Manager.

## Section 2: Containerization & Registry Automation

*Packaging the presentation and application tiers into lean, immutable images stored inside AWS.*

### 2.1 Dockerizing the Frontend & Backend Tiers

A three-tier application keeps the **frontend UI** (e.g., React/Nginx) and **backend API** (e.g., Node.js/Spring Boot) independently deployable. Multi-stage `Dockerfile` builds ensure production images contain only compiled artifacts and runtime essentials.

* **Independent scaling:** Scale the API tier during traffic spikes without duplicating frontend containers.
* **Minimal image size:** Strips build toolchains and dev dependencies from production layers.
* **Environment parity:** Guarantees the exact same containers run locally and on EKS.

#### Example

Containerize both the frontend and backend services cleanly:

1. **Frontend Dockerfile:** Use a Node.js builder stage to run `npm run build`, then copy `/app/dist` into `nginx:alpine` to serve static assets on port `80`.
2. **Backend Dockerfile:** Use a multi-stage build to install production dependencies only, switch to a non-root user, and expose the API port (e.g., `8080`).
3. **Exclude Local Noise:** Add `.dockerignore` files in both folders to skip `node_modules`, `.git`, and `.env` files.
4. **Smoke Test Locally:** Run `docker compose up --build` to verify frontend API calls reach the backend and PostgreSQL cleanly.

### 2.2 Storing Container Images in Amazon ECR

**Amazon Elastic Container Registry (ECR)** provides private, IAM-authenticated image hosting inside the same AWS region as your EKS cluster. Every release gets an immutable tag so rollbacks are instant and predictable.

* **Fast internal pulls:** EKS nodes download layers over the regional AWS network with minimal latency.
* **Zero static passwords:** IAM roles attached to EKS worker nodes handle ECR authentication automatically.
* **Built-in security:** Scans pushed images for known CVEs before they reach production.

#### Example

Publish both tier images to dedicated ECR repositories:

1. **Create Repositories:** Provision `employee-frontend` and `employee-backend` repositories in ECR via Terraform or AWS CLI.
2. **Authenticate Docker:** Pipe `aws ecr get-login-password` into `docker login` for your AWS account registry URI.
3. **Tag with Commit SHA:** Tag builds explicitly (e.g., `employee-backend:a1b2c3d`) instead of relying solely on `:latest`.
4. **Push Images:** Execute `docker push` for both frontend and backend images and verify tags in the ECR console.

## Section 3: Kubernetes Orchestration & GitOps Delivery

*Running resilient application workloads on EKS and keeping cluster state continuously synchronized with Git.*

### 3.1 Deploying Workloads on Amazon EKS

Inside EKS, Kubernetes `Deployments`, `Services`, `ConfigMaps`, and `Secrets` orchestrate how your frontend and backend run, communicate, and self-heal. Readiness probes ensure pods receive traffic only after they are fully initialized and connected to PostgreSQL.

* **Zero-downtime rollouts:** Replaces old replicas incrementally during new releases.
* **Clean internal DNS:** Frontend or Ingress routes traffic via stable Kubernetes `Service` names.
* **Self-healing:** Restarts crashed or hung containers automatically.

#### Example

Structure the Kubernetes manifests inside a dedicated `k8s/` directory:

1. **Create Namespace:** Define `employee-app` to isolate application resources from cluster add-ons.
2. **Backend Manifests:** Create `backend-deployment.yaml` (2 replicas, RDS env vars via `Secret`/`ConfigMap`, readiness probe on `/health`) and a `ClusterIP` Service.
3. **Frontend Manifests:** Create `frontend-deployment.yaml` (2 replicas) and a `ClusterIP` Service exposing port `80`.
4. **Commit to Git:** Keep all manifests declarative inside your GitOps repository so ArgoCD can manage them automatically.

### 3.2 Continuous Delivery with ArgoCD & GitOps

Instead of running manual `kubectl apply` commands from a laptop, **ArgoCD** watches your Git repository and continuously reconciles what is running inside EKS with what is declared in Git.

* **Single source of truth:** Git history serves as a complete audit log of every deployment change.
* **Automatic drift healing:** Reverts accidental manual cluster edits automatically.
* **Instant rollbacks:** Reverting a Git commit rolls production back within seconds.

#### Example

Connect ArgoCD to your Employee Management EKS cluster:

1. **Install ArgoCD:** Deploy ArgoCD into its own `argocd` namespace via Helm or official manifests.
2. **Create Application Spec:** Point an ArgoCD `Application` manifest at your Git repo's `k8s/` path and target namespace `employee-app`.
3. **Enable Auto-Sync:** Turn on `automated.prune` and `automated.selfHeal` so EKS always mirrors the `main` branch.
4. **Verify Sync Status:** Confirm the ArgoCD UI reports `Synced` and `Healthy` across all frontend and backend resources.

## Section 4: Traffic Routing, HTTPS & Observability

*Securing external user access with automated TLS and gaining full visibility into cluster and application health.*

### 4.1 NGINX Ingress & Automated TLS with cert-manager

Exposing every microservice with its own cloud Load Balancer is expensive and hard to manage. Combining the **NGINX Ingress Controller** with **cert-manager** routes both frontend (`/`) and backend (`/api`) traffic through a single load balancer with automatically renewed HTTPS certificates.

* **Cost-efficient routing:** Consolidates multiple services behind one AWS Load Balancer.
* **Automated HTTPS:** Provisions and renews Let's Encrypt TLS certificates with zero manual intervention.
* **Path-based separation:** Cleanly routes UI requests to the frontend and REST requests to the backend.

#### Example

Expose the Employee Management app securely over HTTPS:

1. **Install Controllers:** Deploy `ingress-nginx` and `cert-manager` into EKS using Helm charts.
2. **Configure ClusterIssuer:** Create a Let's Encrypt `ClusterIssuer` using ACME HTTP-01 or DNS-01 validation.
3. **Define Ingress Resource:** Map `/` to `frontend-svc:80` and `/api` to `backend-svc:8080`, adding the `cert-manager.io/cluster-issuer` annotation and a `tls:` block for your domain.
4. **Verify Certificate:** Run `kubectl get certificate -n employee-app` until `READY` shows `True` and confirm HTTPS loads cleanly in your browser.

### 4.2 Monitoring with Prometheus & Grafana

Deploying an app is only half the story—you need real-time visibility into CPU usage, memory limits, pod restarts, and HTTP error rates before users notice problems. **Prometheus** scrapes cluster metrics continuously, and **Grafana** visualizes them in actionable dashboards.

* **Proactive alerting:** Catches `OOMKilled` events, `CrashLoopBackOff` loops, and 5xx spikes early.
* **Capacity planning:** Tracks node and pod resource consumption to right-size EKS node groups.
* **Operational clarity:** Gives engineers a single pane of glass for cluster and application health.

#### Example

Deploy the Prometheus & Grafana monitoring stack via Helm:

1. **Install Stack:** Install `kube-prometheus-stack` into a `monitoring` namespace using Helm.
2. **Access Grafana:** Port-forward or expose the Grafana service securely behind authentication.
3. **Review Dashboards:** Open built-in Kubernetes Cluster, Node, and Pod dashboards to inspect live CPU, memory, and network traffic.
4. **Add Alert Rules:** Configure alerts for high pod restart counts and elevated backend 5xx latency.

## Section 5: End-to-End CI/CD & System Validation

*Connecting GitHub Actions to your infrastructure and proving every layer works together seamlessly.*

### 5.1 Automating Terraform & Deployments with GitHub Actions

**GitHub Actions** ties your entire workflow together: validating Terraform changes on pull requests, building and pushing Docker images to ECR on merge, and updating image tags in your GitOps repo so ArgoCD triggers the rollout.

* **Consistent automation:** Eliminates manual `terraform apply` and `docker push` steps from local laptops.
* **Safer reviews:** Posts `terraform plan` diffs directly in pull requests before merging.
* **Closed GitOps loop:** Bridges CI (build & push) cleanly into CD (ArgoCD sync).

#### Example

Design a two-workflow GitHub Actions pipeline:

1. **Infrastructure Workflow (`terraform.yml`):** Run `terraform fmt -check`, `validate`, and `plan` on pull requests; run `terraform apply` on merges to `main` using AWS OIDC credentials.
2. **Application Workflow (`ci.yml`):** Build frontend and backend Docker images, tag them with the Git commit SHA, and push to Amazon ECR.
3. **Update Manifests:** Have the CI workflow commit the new image tags into `k8s/` so ArgoCD detects the diff automatically.
4. **Confirm Rollout:** Watch ArgoCD sync the new pods into EKS with zero downtime.

### 5.2 Validating the Complete Three-Tier System

A production-ready cloud project is verified end to end—confirming not just that pods are `Running`, but that HTTPS, API CRUD endpoints, RDS persistence, GitOps sync, and Grafana dashboards all behave correctly together.

* **Proves real integration:** Catches subtle issues like wrong Ingress paths, CORS blocks, or missing DB secrets.
* **Confidence in recovery:** Verifies pods survive restarts without losing employee data.
* **Portfolio-ready quality:** Demonstrates full-stack cloud engineering rigor from VPC to observability.

#### Example

Run a final end-to-end validation checklist across every layer:

1. **Verify HTTPS & UI:** Open your custom domain in a browser and confirm the frontend loads with a valid TLS certificate.
2. **Test API & RDS Persistence:** Create, update, and delete an employee record via the UI/API, restart the backend pod, and verify the record persists in RDS PostgreSQL.
3. **Test GitOps Healing:** Manually edit a replica count in EKS and confirm ArgoCD automatically restores the Git-declared state.
4. **Inspect Monitoring:** Confirm live pod metrics, request traffic, and node health appear accurately inside Grafana dashboards.
{% endraw %}
