---
title: "MiniStack: Leichtgewichtiger Open-Source-AWS-Emulator für lokale Entwicklung & Terraform-CI/CD"
date: 2026-12-14 11:10:00 +0100
lang: de
categories: [DevOps, Cloud-Architektur]
tags: [aws, ministack, localstack, terraform, cicd, docker, testing, bedrock, iac, devops]
mermaid: true
---

> **TL;DR:** Mit **MiniStack** testest du über **60 AWS-Services** lokal und in deinen CI/CD-Pipelines auf einem einzigen Port (`localhost:4566`) – MIT-lizenziert, mit nur rund **30 MB RAM** im Leerlauf und einer Startzeit von unter **2 Sekunden**. Dieser Guide zeigt dir, wie MiniStack unter der Haube arbeitet, wie du **Terraform-Module per `terraform apply` in GitHub Actions** verifizierst, Testumgebungen per `POST /_ministack/reset` in Millisekunden zurücksetzt und welche Grenzen du kennen solltest.
> {: .prompt-info }

## 1. Warum lokale AWS-Emulation in DevOps & CI/CD so wertvoll ist

Viele Teams prüfen ihre **Terraform-**, **CDK-** oder **Pulumi-Module** in Pull Requests lediglich mit `terraform plan` gegen einen echten AWS-Account – und merken erst beim produktiven Rollout, dass Ressourcen-Abhängigkeiten, Bucket-Policies oder Service-Konfigurationen fehlschlagen. Gleichzeitig kostet eine dedizierte Sandbox-Cloud pro Feature-Branch Geld, Zeit und komplexe IAM-Berechtigungen.

**MiniStack** schließt genau diese Lücke als schlanke, kostenlose Open-Source-Alternative (MIT-Lizenz): Es stellt über 60 AWS-APIs auf `localhost:4566` bereit und kombiniert schnelle API-Emulation mit **echten Containern** für datenintensive Dienste:

```mermaid
flowchart LR
    TOOLS["AWS CLI / boto3 / Terraform / CDK / Pulumi"] -->|"Endpoint: http://localhost:4566<br/>12-stellige Access Key = Account ID"| MS["MiniStack Engine<br/>(~30 MB RAM | Start < 2s)"]
    MS -->|"Echte Container"| RDS["RDS → Postgres / MySQL<br/>ElastiCache → Redis / Valkey"]
    MS -->|"Echte Container"| ECS["ECS → Docker Container"]
    MS -->|"LLM Proxy"| AI["Bedrock → Ollama / llama.cpp / vLLM"]
    CI["CI/CD Test Runner"] -.->|"POST /_ministack/reset<br/>(Instant State Wipe)"| MS
```

## 2. Highlights & Besonderheiten von MiniStack

| Feature | Technische Umsetzung | Praxisnutzen im Alltag |
| :--- | :--- | :--- |
| **Ein Port & Multi-Account** | Alle Services laufen über `localhost:4566`; eine **12-stellige Access Key ID** definiert automatisch die AWS Account ID. | Mehrere Accounts und Regionen parallel testen, ohne mehrere Daemons zu starten. |
| **Echte Backends statt reiner Mocks** | **RDS** startet echte Postgres-/MySQL-Container, **ElastiCache** startet Redis/Valkey, **ECS** startet echte Docker-Container. | Realitätsnahe Integrationstests für Datenbank-Migrationen, Caching und Container-Tasks. |
| **Lokaler Bedrock-Proxy** | Anfragen an **Amazon Bedrock** lassen sich direkt an **Ollama**, `llama.cpp` oder **vLLM** weiterleiten. | KI- und Agenten-Workflows lokal ohne AWS-Bedrock-Tokenkosten entwickeln. |
| **Instant Reset Endpoint** | `POST http://localhost:4566/_ministack/reset` löscht den kompletten Zustand aller Services sofort. | Jeder Integrationstest startet mit einem frischen AWS-Account ohne Container-Neustart. |

## 3. Schnellstart: MiniStack mit Docker & AWS CLI testen

Da MiniStack für RDS, ElastiCache und ECS bei Bedarf eigene Docker-Container startet, bindest du den Docker-Socket (`/var/run/docker.sock`) ein:

```bash
# 1. MiniStack Container starten (Port 4566)
docker run -d \
  --name ministack \
  -p 4566:4566 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/ministack/ministack:latest

# 2. AWS CLI auf MiniStack richten (beliebige 12-stellige Zahl als Account-ID)
export AWS_ACCESS_KEY_ID="123456789012"
export AWS_SECRET_ACCESS_KEY="test"
export AWS_DEFAULT_REGION="eu-central-1"

# 3. S3 Bucket & SQS Queue lokal anlegen
aws --endpoint-url=http://localhost:4566 s3 mb s3://devops-artifacts-local
aws --endpoint-url=http://localhost:4566 sqs create-queue --queue-name order-events

# 4. Komplette Umgebung für den nächsten Testlauf zurücksetzen
curl -s -X POST http://localhost:4566/_ministack/reset
```

## 4. Terraform-Module mit `terraform apply` in GitHub Actions testen

Mit einer eigenen Provider-Konfiguration (`endpoints { ... }`) kannst du deine bestehenden Terraform-Module ohne Code-Änderung gegen MiniStack ausführen und verifizieren:

```hcl
# provider_local.tf (nur für lokale & CI-Tests)
provider "aws" {
  region                      = "eu-central-1"
  access_key                  = "123456789012"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true
  s3_use_path_style           = true

  endpoints {
    s3         = "http://localhost:4566"
    sqs        = "http://localhost:4566"
    sns        = "http://localhost:4566"
    dynamodb   = "http://localhost:4566"
    rds        = "http://localhost:4566"
    ecs        = "http://localhost:4566"
    iam        = "http://localhost:4566"
    sts        = "http://localhost:4566"
  }
}
```

In einer **GitHub Actions CI-Pipeline** läuft der komplette `init → validate → apply → reset`-Zyklus in wenigen Sekunden:

```yaml
name: Terraform Integration Test (MiniStack)

on:
  pull_request:
    paths:
      - "infra/**"

jobs:
  terraform-apply-test:
    runs-on: ubuntu-latest
    services:
      ministack:
        image: ghcr.io/ministack/ministack:latest
        ports:
          - 4566:4566
        volumes:
          - /var/run/docker.sock:/var/run/docker.sock

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.0

      - name: Run Terraform Apply against MiniStack
        working-directory: infra
        run: |
          terraform init -backend=false
          terraform validate
          terraform apply -auto-approve

      - name: Reset MiniStack State
        if: always()
        run: curl -fsS -X POST http://localhost:4566/_ministack/reset
```

## 5. Grenzen kennen: Wann du trotzdem ein echtes AWS-Staging brauchst

So hilfreich MiniStack für schnelle Pull-Request-Checks und lokale Entwicklung ist – ein Emulator ersetzt keine echte AWS-Umgebung:

1. **IAM-Policy-Feinheiten & SCPs:** Lokale Emulatoren prüfen komplexe IAM-Conditions, Service Control Policies (SCPs) oder VPC-Routing-Tabellen nicht mit derselben Strenge wie die echte AWS Control Plane.
2. **Managed-Service-Spezifika & Quotas:** Replikationsverhalten, Multi-AZ-Failover, CloudWatch-Metriken oder API-Rate-Limits verhalten sich erst auf echter AWS-Infrastruktur vollständig realitätsnah.
3. **Empfohlene Test-Pyramide:** Nutze **MiniStack** für schnelle Unit-/Modul-Applies in jedem Pull Request und ergänze vor dem Produktions-Release einen **Staging-Smoke-Test gegen einen isolierten AWS-Test-Account** (per OIDC).

> **Sicherheitshinweis für Docker-Socket-Mounts:** Da MiniStack für echte RDS-, ElastiCache- und ECS-Container Zugriff auf `/var/run/docker.sock` benötigt, solltest du den Emulator ausschließlich in isolierten Entwickler- oder CI-Runner-Umgebungen betreiben – niemals auf geteilten Produktions-Hosts.
> {: .prompt-warning }

> **Verwandte Artikel:** *Produktionsreife DevSecOps-Pipeline auf AWS (Zero-Secret OIDC & Terraform Drift Detection)*, *How to Debug CI/CD Pipelines: A Practical Handbook* sowie *Amazon ECS (Fargate) & Amazon ECR Blueprint*.
> {: .prompt-tip }
