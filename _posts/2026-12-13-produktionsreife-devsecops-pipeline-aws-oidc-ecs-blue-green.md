---
title: "Projekt-Blueprint: Produktionsreife DevSecOps-Pipeline auf AWS (Zero-Secret OIDC, ECR Promotion & Blue/Green ECS)"
date: 2026-12-13 18:00:00 +0100
lang: de
categories: [DevOps, DevSecOps]
tags: [aws, devsecops, github-actions, oidc, ecs, fargate, codedeploy, ecr, terraform, golang]
mermaid: true
---
{% raw %}

> **TL;DR:** Ein kompletter Enterprise-Blueprint für eine **produktionsreife DevSecOps-Pipeline auf AWS** ohne statische Access Keys und ohne manuelle Deployments: mit **Shift-Left-Security-Gates** in jedem Pull Request (*Gitleaks, CodeQL, golangci-lint, govulncheck, Trivy, ≥ 80 % Coverage, Terraform Test & Plan*), **GitHub Actions OIDC**, **No-Pull ECR Image Promotion**, **ECS Fargate Blue/Green Deployments via AWS CodeDeploy** sowie täglicher **Terraform Drift Detection**.
> {: .prompt-info }

## 1. Architektur & Pipeline-Design (*Paved Road*)

Das Leitprinzip dieser Architektur lautet: **Den sicheren Pfad zum einfachsten Standardpfad machen.** Niemand muss manuell an Security-Checks, Image-Tags oder Rollbacks denken – die Pipeline erzwingt alle Qualitäts-, Sicherheits- und Infrastruktur-Gates vollautomatisch:

```mermaid
flowchart TB
    PR["1. Pull Request & CODEOWNERS"] --> GATES["2. PR Security & Quality Gates<br/>Gitleaks | CodeQL | golangci-lint | govulncheck | Trivy | Go Test ≥80%"]
    PR --> TF_PR["3. Terraform PR Checks<br/>fmt | validate | terraform test | tflint | Trivy IaC | Live Plan"]
    GATES & TF_PR --> MERGE["4. Merge auf main (OIDC Auth)"]
    MERGE --> ECR_DEV["5. Build Once: Amazon ECR<br/>Tag: dev-&lt;sha&gt;"]
    ECR_DEV --> ECS_DEV["6. Dev: ECS Fargate Rolling Update<br/>(Circuit Breaker Auto-Rollback)"]
    ECS_DEV --> APPROVE["7. GitHub Environment Approval"]
    APPROVE --> PROMOTE["8. Zero-Pull ECR Promotion<br/>batch-get-image + put-image → prod-&lt;sha&gt;"]
    PROMOTE --> BLUEGREEN["9. Prod: AWS CodeDeploy Blue/Green<br/>Test-Listener :8080 → 100% HTTPS + 5XX Rollback"]
```

## 2. Vier Kernpfeiler der Produktions-Pipeline

### 1. Security- & Qualitäts-Gates bei jedem Pull Request

Bevor eine einzige Zeile Go-Code oder Terraform-Infrastruktur in den `main`-Branch gelangt, greifen automatische Prüfungen:

| Prüfebene | Werkzeuge & Regeln | Zweck |
| :--- | :--- | :--- |
| **Governance & Review** | Branch Protection + `CODEOWNERS` | Verhindert ungeprüfte Direkt-Pushes und erzwingt fachliches Peer Review. |
| **Secret Scanning** | **Gitleaks** | Blockiert Pull Requests sofort, falls API-Keys, Tokens oder Passwörter im Diff auftauchen. |
| **SAST & Linting** | **CodeQL** + **golangci-lint** | Findet Sicherheitslücken, Race Conditions und Code-Smells im Go-Quellcode. |
| **SCA & CVEs** | **govulncheck** + **Trivy** | Prüft Go-Module (`go.mod`) und Container-Abhängigkeiten auf bekannte Schwachstellen. |
| **Test-Coverage Gate** | `go test -cover` ($\ge 80\%$) | Bricht den PR ab, wenn die Testabdeckung unter 80 % fällt. |
| **Terraform IaC Checks** | `fmt`, `validate`, `terraform test`, `tflint`, **Trivy IaC** + Live-`plan` | Validiert Infrastruktur-Änderungen inklusive gemockter Unit-Tests und postet den exakten `terraform plan` direkt als Kommentar in den PR. |

### 2. Zero-Secret AWS-Authentifizierung & No-Pull Image Promotion

Statische `AWS_ACCESS_KEY_ID`- und `AWS_SECRET_ACCESS_KEY`-Secrets in GitHub sind ein unnötiges Sicherheitsrisiko. Stattdessen nutzt der Workflow **OpenID Connect (OIDC)** (`sts:AssumeRoleWithWebIdentity`):

* GitHub stellt pro Workflow-Run ein kurzlebiges, signiertes JWT aus.
* AWS IAM prüft Repository, Branch und Environment (`repo:org/service:environment:prod`) und vergibt temporäre Credentials für wenige Minuten.

Anschließend gilt das Prinzip **„Build Once, Promote Artifact“**: Das Image wird exakt einmal gebaut (`dev-<sha>`). Für Produktion wird das Image **nicht** neu gebaut und nicht einmal lokal gezogen – stattdessen wird das Image-Manifest direkt innerhalb von Amazon ECR umgetaggt:

```bash
# Zero-Pull / Zero-Push Image Promotion direkt in Amazon ECR
MANIFEST=$(aws ecr batch-get-image \
  --repository-name go-microservice \
  --image-ids imageTag=dev-${GITHUB_SHA} \
  --query 'images[0].imageManifest' \
  --output text)

aws ecr put-image \
  --repository-name go-microservice \
  --image-tag prod-${GITHUB_SHA} \
  --image-manifest "$MANIFEST"
```

> **Warum das entscheidend ist:** Durch `batch-get-image` + `put-image` bleibt der SHA256-Digest des Container-Images bitgenau identisch. Exakt dieselben Bytes, die in `dev` geprüft und getestet wurden, laufen später in `prod`.
> {: .prompt-tip }

### 3. Deployment-Strategien: Rolling in Dev, echtes Blue/Green in Prod

Unterschiedliche Umgebungen erfordern unterschiedliche Risiko-Profile:

* **Dev-Umgebung (`ECS Fargate Rolling Update`):** Schnelle Bereitstellung neuer Commits mit aktiviertem **ECS Deployment Circuit Breaker** (`enable = true`, `rollback = true`), der fehlerhafte Container automatisch auf die letzte stabile Task-Definition zurücksetzt.
* **Prod-Umgebung (`AWS CodeDeploy Blue/Green`):**
  1. Manuelle Freigabe über **GitHub Environments** (`production`).
  2. CodeDeploy startet die neue **Green-Task-Set-Flotte** parallel zur bestehenden **Blue-Flotte**.
  3. Eingehender Test-Traffic wird zunächst auf den **Test-Listener (`Port 8080`)** des Application Load Balancers geleitet, um Smoke-Tests gegen die Live-Umgebung durchzuführen.
  4. Erst nach erfolgreicher Verifizierung schaltet der ALB 100 % des produktiven **HTTPS-Traffics (`Port 443`)** auf Green um.
  5. Überwacht ein **CloudWatch Alarm** erhöhte `HTTP 5XX`-Fehlerraten, löst CodeDeploy ein sofortiges automatisches Rollback zurück auf die noch laufenden Blue-Tasks aus.

### 4. Modulares Terraform mit automatischer täglicher Drift Detection

Die gesamte AWS-Infrastruktur (VPC, ALB, ECS Cluster, ECR, IAM OIDC Roles, CloudWatch Alarms) ist modular in Terraform aufgebaut – mit getrennten State-Dateien für `dev` und `prod` in einem verschlüsselten, versionierten **S3-Backend** inklusive nativem State-Locking (`use_lockfile = true`):

```hcl
terraform {
  backend "s3" {
    bucket       = "myorg-terraform-state-prod"
    key          = "go-microservice/prod/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Ein geplanter GitHub-Actions-Workflow prüft einmal täglich mit `terraform plan -detailed-exitcode` auf manuelle Änderungen in der AWS-Konsole:

* **Exit Code `0`:** Keine Änderungen – Infrastruktur entspricht exakt dem Git-Code.
* **Exit Code `1`:** Fehler beim Plan-Lauf.
* **Exit Code `2`:** **Drift erkannt!** Der Workflow eröffnet automatisch ein **GitHub Issue** für das Platform-Team, damit manuelle Eingriffe sofort bereinigt oder in Code überführt werden.

## 3. Praxis-Beispiel: GitHub Actions Workflow (OIDC, Coverage Gate & ECR Promotion)

```yaml
name: DevSecOps CI/CD Pipeline

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  id-token: write   # Erforderlich für AWS OIDC
  contents: read

env:
  AWS_REGION: eu-central-1
  ECR_REPO: go-microservice

jobs:
  security-and-test:
    name: Security Gates & Go Unit Tests (≥80% Coverage)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Secret Scan (Gitleaks)
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: "1.23"

      - name: Vulnerability Check (govulncheck)
        run: |
          go install golang.org/x/vuln/cmd/govulncheck@latest
          govulncheck ./...

      - name: Run Unit Tests & Enforce 80% Coverage Gate
        run: |
          go test -race -coverprofile=coverage.out ./...
          COVERAGE=$(go tool cover -func=coverage.out | grep total | awk '{print substr($3, 1, length($3)-1)}')
          echo "Total Go Test Coverage: ${COVERAGE}%"
          awk -v cov="$COVERAGE" 'BEGIN { if (cov < 80.0) { print "Coverage below 80%!"; exit 1 } }'

  build-and-deploy-dev:
    name: Build Once & Deploy Dev (ECS Rolling)
    needs: security-and-test
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: development
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-dev-role
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Scan with Trivy & Push dev-<sha>
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        run: |
          docker build -t $REGISTRY/$ECR_REPO:dev-${GITHUB_SHA} .
          trivy image --exit-code 1 --severity CRITICAL,HIGH $REGISTRY/$ECR_REPO:dev-${GITHUB_SHA}
          docker push $REGISTRY/$ECR_REPO:dev-${GITHUB_SHA}

  promote-and-deploy-prod:
    name: Zero-Pull ECR Promotion & CodeDeploy Blue/Green
    needs: build-and-deploy-dev
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Configure AWS Prod Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-prod-role
          aws-region: ${{ env.AWS_REGION }}

      - name: Promote Image in ECR without Pull/Push
        run: |
          MANIFEST=$(aws ecr batch-get-image \
            --repository-name $ECR_REPO \
            --image-ids imageTag=dev-${GITHUB_SHA} \
            --query 'images[0].imageManifest' \
            --output text)

          aws ecr put-image \
            --repository-name $ECR_REPO \
            --image-tag prod-${GITHUB_SHA} \
            --image-manifest "$MANIFEST"
```

## 4. Daily Terraform Drift Detection Workflow

```yaml
name: Terraform Daily Drift Detection

on:
  schedule:
    - cron: "0 6 * * *" # Täglich um 06:00 UTC
  workflow_dispatch:

permissions:
  id-token: write
  contents: read
  issues: write

jobs:
  drift-check:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-terraform-readonly
          aws-region: eu-central-1

      - uses: hashicorp/setup-terraform@v3

      - name: Check for Infrastructure Drift
        id: plan
        working-directory: infra/environments/prod
        continue-on-error: true
        run: |
          terraform init -input=false
          terraform plan -detailed-exitcode -no-color

      - name: Open GitHub Issue on Drift (Exit Code 2)
        if: steps.plan.outputs.exitcode == '2'
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: "🚨 Infrastructure Drift Detected in Prod (Terraform)",
              body: "Der tägliche `terraform plan -detailed-exitcode` hat Abweichungen zwischen dem Git-State und der realen AWS-Infrastruktur erkannt. Bitte Workflow-Logs prüfen!"
            });
```

> **Wichtiges Sicherheitsprinzip für Drift Detection:** Gib dem täglichen Drift-Check-Job eine dedizierte **Read-Only IAM-Rolle**, die ausschließlich `terraform plan` ausführen darf, aber keinerlei Schreibrechte (`apply`/`destroy`) besitzt.
> {: .prompt-warning }
{% endraw %}
