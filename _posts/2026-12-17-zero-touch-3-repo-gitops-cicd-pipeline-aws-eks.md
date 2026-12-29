---
title: "Zero-Touch GitOps CI/CD on AWS EKS: The 3-Repository Architecture (Terraform, SonarQube, ECR, Helm & Argo CD)"
date: 2026-12-17 11:05:00 +0100
categories: [DevOps, Kubernetes & GitOps]
tags: [gitops, aws, eks, terraform, argocd, helm, sonarqube, ecr, github-actions, cicd]
mermaid: true
---
{% raw %}

> **TL;DR:** Mixing Terraform infrastructure code, Helm manifests, and application source code inside a single repository leads to fragile pipelines, unnecessary rebuilds, and overly broad IAM permissions. This blueprint walks through a **zero-touch, 3-repository GitOps CI/CD architecture on Amazon EKS** separating **Application & CI (`vprofile-app`)**, **Desired Cluster State (`vprofile-helm`)**, and **Cloud Infrastructure (`vprofile-Infra`)**—so Git serves as your single auditable control plane.
> {: .prompt-info }

## 1. Architecture & Why Three Dedicated Repositories Beat a Monorepo

When you isolate application delivery, Kubernetes state, and cloud provisioning into separate repositories, each lifecycle moves at its own safe speed:

* **Least Privilege by Design:** The application CI pipeline pushes images to **Amazon ECR** and opens an automated Pull Request in `vprofile-helm`—it never receives `cluster-admin` credentials or runs `kubectl apply`.
* **No Accidental Infrastructure Changes:** Daily developer commits in `vprofile-app` never trigger Terraform runs or risk modifying VPCs, IAM roles, or EKS node groups.
* **Auditable Quality Gates:** Every code change must pass **Maven tests**, **Checkstyle**, and a **SonarQube Quality Gate** before a container image is built or promoted.

```mermaid
flowchart TB
    subgraph REPO1["1. vprofile-app (App & CI)"]
        DEV["Dev Commit / PR"] --> MVN["Maven Build & Tests"]
        MVN --> CS["Checkstyle"]
        CS --> SQ_SCAN["SonarQube Quality Gate"]
        SQ_SCAN --> DOCKER["Docker Build & Push"]
    end

    subgraph REPO2["2. vprofile-helm (Helm & Argo CD)"]
        HELM["Helm Chart & values.yaml<br/>(Desired Cluster State)"]
        PR["Automated Image-Tag PR"] --> HELM
    end

    subgraph REPO3["3. vprofile-Infra (Terraform EKS)"]
        TF["Validate → Plan → Apply<br/>(VPC, EKS, ECR, IAM)"]
        DRIFT["Scheduled Drift Check<br/>(Slack Alerts)"]
        TF --> DRIFT
    end

    subgraph AWS["Amazon Web Services (AWS)"]
        SQ_EC2["SonarQube on EC2"]
        ECR["Amazon ECR"]
        EKS["Amazon EKS Cluster"]
        ARGO["Argo CD"]
        EKS --- ARGO
    end

    SQ_SCAN -.-> SQ_EC2
    DOCKER -->|"Push Immutable SHA Tag"| ECR
    DOCKER -->|"Open PR with New Tag"| PR
    HELM -.->|"Continuous GitOps Sync"| ARGO
    ARGO -->|"Pull Image & Reconcile"| EKS
    ECR -.-> EKS
    TF -->|"Provisions"| EKS
```

---

## 2. Repository Layouts

```text
# 1. Application & CI Pipeline
vprofile-app/
├── src/
├── pom.xml
├── checkstyle.xml
├── Dockerfile
└── .github/workflows/app-ci.yml

# 2. Helm Charts & Desired State (GitOps)
vprofile-helm/
├── charts/vprofile/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
├── argocd/
│   └── application.yaml
└── README.md

# 3. Cloud Infrastructure (Terraform)
vprofile-Infra/
├── backend.tf
├── vpc.tf
├── eks.tf
├── ecr.tf
└── .github/workflows/
    ├── terraform-cicd.yml
    └── drift-detection.yml
```

---

## 3. Repository 1: `vprofile-app` (CI, Quality Gate & Automated Tag PR)

In `.github/workflows/app-ci.yml`, every push to `main` builds the Java artifact, enforces Checkstyle and SonarQube quality gates, pushes an immutable SHA-tagged image to Amazon ECR, and opens a Pull Request against `vprofile-helm`:

```yaml
name: App CI & GitOps PR

on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

env:
  AWS_REGION: eu-central-1
  ECR_REPO: vprofile-app
  HELM_REPO: your-org/vprofile-helm

jobs:
  build-scan-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
          cache: maven

      - name: Maven Build, Tests & Checkstyle
        run: mvn -B verify checkstyle:check

      - name: SonarQube Quality Gate
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
        run: |
          mvn -B sonar:sonar \
            -Dsonar.qualitygate.wait=true \
            -Dsonar.qualitygate.timeout=300

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_OIDC_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build & Push Immutable Image to ECR
        env:
          IMAGE_TAG: ${{ github.sha }}
          REGISTRY: ${{ steps.ecr.outputs.registry }}
        run: |
          docker build -t "$REGISTRY/$ECR_REPO:$IMAGE_TAG" .
          docker push "$REGISTRY/$ECR_REPO:$IMAGE_TAG"

      - name: Open Automated Image-Tag PR in vprofile-helm
        env:
          GH_TOKEN: ${{ secrets.HELM_REPO_PR_TOKEN }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          git clone "https://x-access-token:${GH_TOKEN}@github.com/${HELM_REPO}.git" helm-repo
          cd helm-repo
          git checkout -b "bump-image-${IMAGE_TAG::7}"
          sed -i "s|tag: .*|tag: \"${IMAGE_TAG}\"|g" charts/vprofile/values.yaml
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git commit -am "chore: bump vprofile-app image to ${IMAGE_TAG::7}"
          git push origin "bump-image-${IMAGE_TAG::7}"
          gh pr create --title "Deploy vprofile-app ${IMAGE_TAG::7}" \
            --body "Automated image-tag bump after passing Maven, Checkstyle & SonarQube gates."
```

> **Why Automated PRs Beat Direct Commits to `main`:** Opening a PR in `vprofile-helm` gives platform engineers a clean audit trail, allows optional manual approval for production, and keeps rollback as simple as `git revert` on the merged PR.
> {: .prompt-tip }

---

## 4. Repository 2: `vprofile-helm` (Desired State & Argo CD)

Deploy this `argocd/application.yaml` once inside your EKS cluster. Argo CD will continuously watch `charts/vprofile` and reconcile any drift:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: vprofile-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/vprofile-helm.git
    targetRevision: main
    path: charts/vprofile
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: vprofile
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

---

## 5. Repository 3: `vprofile-Infra` (Terraform EKS + Drift Detection)

Schedule `.github/workflows/drift-detection.yml` to run daily so manual console edits inside AWS trigger immediate Slack notifications:

```yaml
name: Terraform Drift Check

on:
  schedule:
    - cron: "0 6 * * *" # Daily at 06:00 UTC
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  drift-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_TF_OIDC_ROLE_ARN }}
          aws-region: eu-central-1

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.10.3

      - name: Run Detailed Plan & Alert on Drift
        id: plan
        run: |
          terraform init
          set +e
          terraform plan -detailed-exitcode -no-color
          EXIT_CODE=$?
          echo "exit_code=$EXIT_CODE" >> "$GITHUB_OUTPUT"
          if [ "$EXIT_CODE" -eq 1 ]; then exit 1; fi

      - name: Notify Slack on Drift (Exit Code 2)
        if: steps.plan.outputs.exit_code == '2'
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          curl -X POST -H 'Content-type: application/json' \
            --data '{"text":"⚠️ Terraform drift detected in vprofile-Infra! Check GitHub Actions logs."}' \
            "$SLACK_WEBHOOK_URL"
```

> **Security Reminder:** Ensure the EC2 instance running **SonarQube** only accepts inbound traffic on port `9000` from your CI runners or VPN/admin CIDR—never expose it to `0.0.0.0/0`.
> {: .prompt-warning }

---

## 6. Verification Checklist

1. **Quality Gate Test:** Introduce a failing Checkstyle rule or bug in a test branch of `vprofile-app` and confirm no Docker image is pushed to ECR and no PR is opened in `vprofile-helm`.
2. **GitOps Sync Test:** Merge an automated image-tag PR in `vprofile-helm` and verify Argo CD rolls out the new pods in the `vprofile` namespace on EKS.
3. **Drift Alert Test:** Run `workflow_dispatch` on `drift-detection.yml` after modifying a non-critical tag in the AWS Console to verify your Slack webhook fires on exit code `2`.

> **Related Posts:** *Project 2 Step-by-Step Guide: GitOps Control Plane on Kubernetes with Argo CD (App-of-Apps)*, *Project 4 Step-by-Step Guide: Terraform + Ansible via GitHub Actions*, and *Top 10 Standout DevOps Portfolio Projects for 2027*.
> {: .prompt-tip }
{% endraw %}
