---
title: "Building a Secure GitOps-Based CI/CD Pipeline: From Local kind to Production AWS EKS"
date: 2027-01-02 07:09:00 +0100
categories: [DevSecOps, Kubernetes, GitOps]
tags: [cicd, gitops, argocd, cosign, kyverno, vault, trivy, terraform, eks, github-actions]
toc: true
---
{% raw %}
## Table of Contents

* [Section 1: Architecture Foundations & Local Application Setup](#section-1-architecture-foundations--local-application-setup)
  * [1.1 The Secure Software Delivery Mental Model](#11-the-secure-software-delivery-mental-model)
    * [Example](#example)
  * [1.2 Building & Containerizing the Application Stack](#12-building--containerizing-the-application-stack)
    * [Example](#example-1)
  * [1.3 Establishing the Local Kubernetes Lab (kind)](#13-establishing-the-local-kubernetes-lab-kind)
    * [Example](#example-2)
* [Section 2: CI Pipelines & Code Security Guardrails](#section-2-ci-pipelines--code-security-guardrails)
  * [2.1 Automated Testing & Pull Request Gating](#21-automated-testing--pull-request-gating)
    * [Example](#example-3)
  * [2.2 Secret Scanning, SAST & Dependency Hygiene](#22-secret-scanning-sast--dependency-hygiene)
    * [Example](#example-4)
* [Section 3: Container Hardening, Vulnerability Scanning & Image Signing](#section-3-container-hardening-vulnerability-scanning--image-signing)
  * [3.1 Dockerfile Linting & Container Image Scanning](#31-dockerfile-linting--container-image-scanning)
    * [Example](#example-5)
  * [3.2 Keyless Image Signing with Cosign & GitHub OIDC](#32-keyless-image-signing-with-cosign--github-oidc)
    * [Example](#example-6)
* [Section 4: GitOps Delivery with Helm & ArgoCD](#section-4-gitops-delivery-with-helm--argocd)
  * [4.1 Packaging Workloads & Updating the GitOps Repository](#41-packaging-workloads--updating-the-gitops-repository)
    * [Example](#example-7)
  * [4.2 Continuous Reconciliation with ArgoCD](#42-continuous-reconciliation-with-argocd)
    * [Example](#example-8)
* [Section 5: Admission Control, Runtime Security & DAST](#section-5-admission-control-runtime-security--dast)
  * [5.1 Policy Enforcement with Kyverno & Pod Security](#51-policy-enforcement-with-kyverno--pod-security)
    * [Example](#example-9)
  * [5.2 Dynamic Secrets with HashiCorp Vault & DAST Testing](#52-dynamic-secrets-with-hashicorp-vault--dast-testing)
    * [Example](#example-10)
* [Section 6: Migrating to AWS EKS with Terraform & Interview Defense](#section-6-migrating-to-aws-eks-with-terraform--interview-defense)
  * [6.1 Provisioning AWS EKS with Terraform](#61-provisioning-aws-eks-with-terraform)
    * [Example](#example-11)
  * [6.2 Answering Senior DevOps & Security Interview Questions](#62-answering-senior-devops--security-interview-questions)
    * [Example](#example-12)

## Section 1: Architecture Foundations & Local Application Setup

*Understanding the "why" behind end-to-end delivery security and standing up the baseline application locally before adding guardrails.*

### 1.1 The Secure Software Delivery Mental Model

A basic CI/CD pipeline gets code into production quickly, but often ignores supply-chain risks. Without verification gates, a leaked secret, vulnerable dependency, or tampered container image can slip straight into your cluster.

**Secure GitOps delivery** treats security as a continuous chain across every stage: **build, test, scan, sign, deploy, and runtime**. Each stage proves the integrity of the artifact before handing it off to the next.

* **End-to-end trust:** Ensures only tested, scanned, and cryptographically signed images reach production.
* **Clear separation of duties:** CI builds and signs artifacts; GitOps reconciles clusters without exposing admin kubeconfigs to CI runners.
* **Zero blind spots:** Pairs shift-left code checks with admission control and runtime secret injection.

#### Example

Map the complete secure delivery lifecycle from commit to runtime:

1. **Pull Request Gate:** Developer pushes code; GitHub Actions runs `pytest`, secret scans, and SAST without publishing production images.
2. **Merge & Build:** After review and merge, CI builds the Docker image, scans it with Trivy, pushes to the registry, and signs the exact digest with Cosign.
3. **GitOps Handoff:** GitHub Actions opens a Pull Request updating the pinned image digest inside the GitOps repository.
4. **Secure Runtime:** ArgoCD syncs the merged change, Kyverno verifies the Cosign signature at admission, and Vault injects runtime secrets into the Pod.

### 1.2 Building & Containerizing the Application Stack

Before automating security controls, you need a clean, predictable application baseline. A three-tier stack—**HTML/CSS/JavaScript frontend**, **Python Flask backend**, and **MongoDB database**—mirrors real production dependencies.

Running the stack locally with **Docker Compose** lets you verify health checks, environment variables, and non-root container behavior long before touching Kubernetes.

* **Minimal attack surface:** Small, slim base images reduce both pull times and CVE counts.
* **Non-root execution:** Drops unnecessary container privileges early so Pod Security policies pass smoothly later.
* **Local parity:** Validates frontend-to-API-to-database wiring rapidly on a laptop.

#### Example

Containerize the three-tier Flask application cleanly:

1. **Write Slim Dockerfile:** Base the Flask backend on `python:3.12-slim`, install dependencies cleanly, and add a dedicated non-root user (`appuser`).
2. **Pin Dependencies:** Lock Python packages inside `requirements.txt` with exact versions.
3. **Define `docker-compose.yml`:** Wire `frontend`, `backend` (Flask), and `mongo` services over an isolated Docker network.
4. **Smoke-Test Locally:** Run `docker compose up --build` and verify the frontend reads and writes records through Flask to MongoDB.

### 1.3 Establishing the Local Kubernetes Lab (kind)

Testing GitOps, admission policies, and network segmentation directly on AWS slows down iteration and wastes cloud spend. Starting locally with **`kind` (Kubernetes IN Docker)** gives you fast feedback cycles.

Pairing `kind` with **Calico CNI** is a key detail: the default `kindnet` CNI does not enforce `NetworkPolicy`, whereas Calico lets you validate zero-trust Pod networking locally.

* **Fast iteration:** Rebuilds clusters in seconds instead of waiting 15 minutes for cloud control planes.
* **Real policy testing:** Calico enables authentic `NetworkPolicy` enforcement on your laptop.
* **Edge routing parity:** Installing Traefik and Gateway API locally lets you test ingress rules before EKS.

#### Example

Spin up a local `kind` cluster ready for security and networking labs:

1. **Disable Default CNI:** In `kind-config.yaml`, set `networking.disableDefaultCNI: true` and define a control-plane plus two worker nodes.
2. **Create Cluster:** Run `kind create cluster --config kind-config.yaml --name sec-gitops`.
3. **Install Calico:** Apply the Calico manifest and wait until all `kube-system` and `calico-system` Pods report `Running`.
4. **Add Ingress Layer:** Install **Traefik** with Gateway API CRDs enabled via Helm so local HTTP routing is ready.

## Section 2: CI Pipelines & Code Security Guardrails

*Catching vulnerabilities, leaked secrets, and broken dependencies on every Pull Request before any production image is ever built.*

### 2.1 Automated Testing & Pull Request Gating

A Pull Request workflow is your first quality gate. It should run fast unit and integration tests with **`pytest`** and give developers immediate feedback.

Crucially, **PR workflows must never publish production images or hold cloud release credentials**. Untrusted code in a feature branch should only ever be tested in isolation.

* **Safe branch boundaries:** Prevents unreviewed code from reaching production registries.
* **Fast feedback:** Catches broken Flask routes and logic regressions before merge.
* **Protected main branch:** Branch-protection rules require green checks before merging.

#### Example

Configure a Pull Request CI workflow in `.github/workflows/pr-check.yml`:

1. **Trigger on PR:** Set `on: pull_request` targeting `main` with minimal `permissions: contents: read`.
2. **Install & Test:** Check out the code, install Python dependencies, and run `pytest -v`.
3. **Block Publishing:** Confirm no Docker push, Cosign sign, or AWS OIDC role steps exist in this workflow.
4. **Enforce Branch Rule:** Mark the `pr-check` job as a **required status check** in GitHub repository settings.

### 2.2 Secret Scanning, SAST & Dependency Hygiene

Functional tests do not catch hardcoded API keys, SQL/NoSQL injection flaws, or vulnerable third-party libraries. Layering automated security scanners closes those gaps effortlessly.

Combine **Gitleaks** (secret detection), **CodeQL** (static application security testing), **Dependabot** (automated updates), and **Dependency Review** (blocking newly introduced CVEs on PRs).

* **Stops leaked credentials:** Blocks accidental commits of MongoDB URIs or tokens before they hit history.
* **Finds code flaws early:** CodeQL flags unsafe input handling inside Python Flask routes.
* **Clean supply chain:** Dependency Review catches vulnerable packages right inside the PR diff.

#### Example

Layer four code-security checks into your GitHub repository:

1. **Add Gitleaks:** Include the Gitleaks GitHub Action in your PR workflow to scan every commit diff for secrets.
2. **Enable CodeQL:** Add a CodeQL workflow configured for `python` and `javascript` analysis on PRs and weekly schedules.
3. **Activate Dependabot:** Create `.github/dependabot.yml` covering `pip`, `docker`, and `github-actions` ecosystems.
4. **Add Dependency Review:** Add `actions/dependency-review-action` on PRs to fail if a newly added dependency carries a `high` or `critical` CVE.

## Section 3: Container Hardening, Vulnerability Scanning & Image Signing

*Ensuring that only verified, immutable, and cryptographically signed artifacts reach your registries.*

### 3.1 Dockerfile Linting & Container Image Scanning

A clean Python codebase can still ship inside a vulnerable container image. **Hadolint** catches Dockerfile antipatterns (like running as `root` or unpinned packages), while **Trivy** scans the built image for OS and library CVEs.

Enforcing severity thresholds ensures known exploitable vulnerabilities never make it into your container registry.

* **Hardened builds:** Hadolint enforces repeatable, least-privilege Dockerfile practices.
* **Shift-left CVE blocking:** Trivy stops critical vulnerabilities before images are pushed or deployed.
* **Clear audit trails:** Outputs scan reports directly inside GitHub Actions logs or Security tab.

#### Example

Lint and scan the Flask container image before pushing:

1. **Run Hadolint:** Add a CI step running `hadolint backend/Dockerfile` and fix any warnings about missing version pins or root users.
2. **Build Locally in CI:** Run `docker build -t flask-api:${{ github.sha }} backend/`.
3. **Scan with Trivy:** Run `trivy image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed flask-api:${{ github.sha }}`.
4. **Verify Gate:** Confirm the pipeline fails and blocks registry push if a fixable `CRITICAL` CVE is detected.

### 3.2 Keyless Image Signing with Cosign & GitHub OIDC

Mutable tags like `:latest` can be overwritten silently. Always reference production images by their immutable **SHA-256 digest** (`@sha256:...`).

Signing that exact digest with **Cosign** using **GitHub OIDC** (keyless signing) cryptographically proves the image was built by your authorized GitHub workflow—with zero long-lived private keys stored in GitHub Secrets.

* **Immutable identity:** Guarantees the exact bytes scanned by Trivy are the exact bytes deployed.
* **Zero key sprawl:** GitHub OIDC eliminates rotating or leaking static Cosign private keys.
* **Verifiable provenance:** Binds every signature to your exact repository and workflow identity.

#### Example

Push, sign, and verify your Flask image digest using Cosign and GitHub OIDC:

1. **Push to Registry:** Push the scanned image to **GHCR** or **AWS ECR** and capture the returned digest (`IMAGE_DIGEST`).
2. **Grant OIDC Permission:** Add `id-token: write` to the release workflow job permissions.
3. **Sign Keylessly:** Run `cosign sign --yes ${IMAGE_URI}@${IMAGE_DIGEST}` using GitHub's OIDC identity.
4. **Verify Immediately:** Run `cosign verify` checking `--certificate-identity-regexp` and `--certificate-oidc-issuer https://token.actions.githubusercontent.com`.

## Section 4: GitOps Delivery with Helm & ArgoCD

*Decoupling CI from cluster access so every deployment is declarative, auditable, and reversible through Git.*

### 4.1 Packaging Workloads & Updating the GitOps Repository

If your CI pipeline runs `kubectl apply` directly against production, CI holds admin keys to your cluster. **GitOps** breaks that dangerous link.

Instead, package the frontend, Flask backend, and MongoDB as **Helm charts**, and have GitHub Actions open a **Pull Request** updating the pinned image digest inside a separate GitOps repository.

* **No cluster keys in CI:** GitHub Actions only needs PR permission on the GitOps repo.
* **Reviewable releases:** Every production deployment passes through a traceable Git commit.
* **Environment parity:** Uses Helm `values-local.yaml` and `values-eks.yaml` overlays cleanly.

#### Example

Automate a digest-update Pull Request to the GitOps repository:

1. **Structure Helm Chart:** Create templates for `frontend`, `flask-api`, and `mongodb` with `image.digest` exposed in `values.yaml`.
2. **Update Digest in CI:** After Cosign verification succeeds, update `image.digest` in the GitOps repo via `yq` or `sed`.
3. **Open Automated PR:** Use a GitHub Action to commit the change to a branch and open a Pull Request against `main`.
4. **Review & Merge:** Confirm the PR diff shows only the newly signed `@sha256:...` digest before merging.

### 4.2 Continuous Reconciliation with ArgoCD

Once the GitOps PR merges, **ArgoCD** detects the new commit and automatically synchronizes your Kubernetes cluster to match Git.

If someone manually alters a deployment with `kubectl edit`, ArgoCD flags it immediately and heals it back to the declared state.

* **Zero drift:** Continuously reconciles live cluster resources against Git.
* **Instant rollbacks:** Reverting a bad deployment is a single `git revert`.
* **Visual clarity:** Shows sync health, Pod status, and diff history in one dashboard.

#### Example

Configure ArgoCD to sync your Helm-packaged application stack:

1. **Install ArgoCD:** Deploy ArgoCD into the `argocd` namespace via Helm.
2. **Create `Application`:** Point `spec.source.repoURL` to your GitOps repository and `path` to your Helm chart overlay.
3. **Enable Automation:** Set `syncPolicy.automated` with `prune: true` and `selfHeal: true`.
4. **Verify Reconciliation:** Merge the digest PR and watch ArgoCD pull the new image and transition to `Synced` / `Healthy`.

## Section 5: Admission Control, Runtime Security & DAST

*Defending the cluster against unsigned images, lateral movement, leaked runtime secrets, and live web vulnerabilities.*

### 5.1 Policy Enforcement with Kyverno & Pod Security

Signing images in CI accomplishes nothing if the cluster blindly runs unsigned containers. **Kyverno** acts as your cluster admission gatekeeper, verifying Cosign signatures before any Pod is allowed to start.

Pair Kyverno with **Pod Security** standards (`restricted`), least-privilege **RBAC**, and **Calico NetworkPolicies** to lock down runtime behavior.

* **Hard admission gate:** Blocks unsigned, tampered, or ad-hoc images even if pushed by an admin.
* **Least-privilege Pods:** Drops capabilities, forbids privilege escalation, and enforces non-root UIDs.
* **Zero-trust networking:** NetworkPolicies ensure only the Flask backend can reach MongoDB on port `27017`.

#### Example

Enforce Cosign signature verification and MongoDB isolation:

1. **Install Kyverno:** Deploy Kyverno into the `kyverno` namespace via Helm.
2. **Apply `ClusterPolicy`:** Define a `verifyImages` rule matching your GHCR/ECR image prefix and requiring your exact GitHub OIDC issuer and repository identity.
3. **Test Rejection:** Attempt to run an unsigned image and verify the API server blocks it immediately.
4. **Lock MongoDB Network:** Apply a Calico `NetworkPolicy` allowing ingress on TCP `27017` *only* from Pods labeled `app: flask-api`.

### 5.2 Dynamic Secrets with HashiCorp Vault & DAST Testing

Storing database passwords in Git or raw base64 Kubernetes Secrets exposes credentials to anyone with repo or etcd access. **HashiCorp Vault** injects short-lived or centrally managed secrets directly into Pods at runtime.

After deployment, run **OWASP ZAP** dynamic application security testing (DAST) against the live ingress URL to catch runtime web vulnerabilities that static scanners miss.

* **Zero secrets in Git:** Keeps MongoDB credentials and Flask secret keys out of manifests and images.
* **Centralized rotation:** Updates credentials cleanly through Vault without rebuilding containers.
* **Live exploit testing:** OWASP ZAP probes running HTTP headers, cookies, and endpoints dynamically.

#### Example

Inject Flask secrets from Vault and run an OWASP ZAP baseline scan:

1. **Store Secrets in Vault:** Write `MONGO_URI` and `FLASK_SECRET_KEY` to Vault's KV engine under `secret/data/flask-app`.
2. **Configure Kubernetes Auth:** Bind the `flask-api` ServiceAccount to a read-only Vault policy and inject secrets via the Vault Agent Injector (or External Secrets Operator).
3. **Verify Runtime Injection:** Confirm the Flask Pod connects to MongoDB cleanly with zero hardcoded credentials in Helm values.
4. **Run OWASP ZAP:** Execute a baseline scan against the Traefik/Gateway API URL (`zap-baseline.py -t http://<app-url>`) and remediate missing security headers (like CSP or `X-Content-Type-Options`).

## Section 6: Migrating to AWS EKS with Terraform & Interview Defense

*Promoting the verified local lab to production cloud infrastructure—and articulating every architectural decision clearly.*

### 6.1 Provisioning AWS EKS with Terraform

Once your local `kind` lab passes every security, GitOps, and DAST check, moving to the cloud becomes a predictable infrastructure step rather than a debugging marathon.

Use modular **Terraform** to provision **AWS EKS**, **Amazon ECR**, the **EBS CSI Driver** (for persistent MongoDB volumes), and the **AWS Load Balancer Controller** for external traffic.

* **Reproducible cloud infra:** Versions VPCs, IAM roles, EKS, and add-ons cleanly in Terraform.
* **Persistent data storage:** EBS CSI backs MongoDB `PersistentVolumeClaims` across Pod restarts.
* **Minimal drift:** Reuses the exact same Helm charts and Kyverno policies verified locally.

#### Example

Promote the verified local stack to AWS EKS using Terraform:

1. **Provision Core Infra:** Apply Terraform modules for VPC, EKS control plane, managed node group, and ECR repository.
2. **Install Cloud Add-Ons:** Enable the **EBS CSI Driver** and **AWS Load Balancer Controller** using IAM Roles for Service Accounts (IRSA).
3. **Point GitOps Overlay:** Create an `eks` branch or `values-eks.yaml` overlay referencing the ECR registry and EBS `StorageClass`.
4. **Verify End-to-End:** Confirm ArgoCD syncs the stack, Kyverno verifies ECR Cosign signatures, Vault injects secrets, and the ALB serves traffic cleanly.

### 6.2 Answering Senior DevOps & Security Interview Questions

In DevSecOps and platform engineering interviews, reciting a list of tool names never beats explaining **why each gate exists** and **how they connect**.

Frame your project as a single defensible chain from developer commit to running Pod—backed by real trade-offs.

* **Clear end-to-end narrative:** Connects code checks, supply-chain signing, GitOps, admission control, and runtime security seamlessly.
* **Strong trade-off judgment:** Explains digest pinning vs. tags, keyless OIDC vs. static keys, and GitOps pull vs. CI push.
* **Practical engineering maturity:** Shows why validating locally on `kind` before provisioning EKS saves time and cost.

#### Example

Deliver a crisp 60-second interview answer summarizing this pipeline:

1. **CI & Supply Chain:** Explain that PRs run `pytest`, Gitleaks, CodeQL, and Dependency Review without pushing images; merges build, lint with Hadolint, scan with Trivy, push to GHCR/ECR, and sign the exact `@sha256` digest with **Cosign + GitHub OIDC**.
2. **GitOps Handoff:** Note that CI never touches the cluster directly—it opens a PR updating the digest in the GitOps repo, and **ArgoCD** reconciles Kubernetes automatically.
3. **Admission & Runtime:** Highlight that **Kyverno** blocks any unsigned image at admission, **Calico NetworkPolicies** isolate MongoDB, **Vault** injects runtime secrets, and **OWASP ZAP** validates the live endpoint.
4. **Local-to-Cloud Progression:** Close by mentioning you verified everything locally on `kind` + Docker Compose first, then migrated cleanly to **AWS EKS** using **Terraform** with EBS CSI and the AWS Load Balancer Controller.
{% endraw %}
