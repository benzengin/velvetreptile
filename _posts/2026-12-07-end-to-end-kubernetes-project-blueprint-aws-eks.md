---
title: "End-to-End Kubernetes Project Blueprint: Von Git Push bis AWS EKS"
date: 2026-12-07 08:30:00 +0100
lang: de
categories: [DevOps, Kurs-Notizen]
tags: [kubernetes, eks, aws, terraform, github-actions, docker, blueprint, cicd, devops]
mermaid: true
---
{% raw %}

> **TL;DR:** Ein praxisnaher Ende-zu-Ende-Blueprint für ein vollständiges Kubernetes-Projekt auf **AWS EKS** – inklusive sauberer Repository-Struktur, Multi-Stage-Dockerfile, Terraform-Setup (`VPC` + `EKS`), produktionsreifen Kubernetes-Manifesten (`Deployment`, `Service`, `Ingress`, `HPA`, `ConfigMap`, `PVC`), automatisierter **GitHub-Actions-CI/CD-Pipeline** sowie typischen Best Practices für den Produktivbetrieb.
{: .prompt-info }

## 1. Architektur & Ende-zu-Ende-Workflow

In einem vollständigen Cloud-Native-Setup greifen Infrastruktur-Provisioning (**Terraform**), Container-Build (**Docker**), Automatisierung (**GitHub Actions**) und Container-Orchestrierung (**AWS EKS**) nahtlos ineinander:

```mermaid
flowchart LR
    DEV["1. Code Push<br/>(GitHub Repository)"] --> CI["2. GitHub Actions<br/>(Test, Build & Scan)"]
    CI --> ECR["3. Amazon ECR<br/>(Container Image Registry)"]
    TF["4. Terraform IaC<br/>(VPC, Subnets & AWS EKS)"] --> EKS["5. Amazon EKS Cluster<br/>(Worker Nodes & Control Plane)"]
    CI -->|"kubectl apply"| EKS
    ECR -.->|"Image Pull"| EKS
    ALB["6. AWS Application<br/>Load Balancer (Ingress)"] --> EKS
```

**Wichtige Trennung in der Praxis:**

* **Infrastruktur-Lifecycle (`terraform/`):** VPC, Subnets, IAM-Rollen und der EKS-Cluster ändern sich selten und werden vorab oder über einen eigenen Terraform-Workflow ausgerollt.
* **Anwendungs-Lifecycle (`app/` + `k8s/`):** Neuer Code wird bei jedem Push auf `main` gebaut, getestet, als Container-Image in Amazon ECR gepusht und per Rolling Update auf EKS ausgerollt.

## 2. Vollständige Projekt-Verzeichnisstruktur

Diese Struktur trennt Anwendungscode, Kubernetes-Manifeste, Terraform-Module und Hilfsskripte übersichtlich voneinander:

```text
k8s-project/
├── .github/
│   └── workflows/
│       └── ci-cd.yml             # GitHub Actions Pipeline (Build, Push & Deploy)
├── app/
│   ├── src/                      # Anwendungs-Quellcode (z. B. Java, Python, Go, Node.js)
│   ├── Dockerfile                # Multi-Stage Container-Build
│   └── requirements.txt          # Abhängigkeiten (oder pom.xml / package.json)
├── k8s/
│   ├── namespace/
│   │   └── namespace.yaml        # Isolierter Namespace für die Anwendung
│   ├── config/
│   │   └── configmap.yaml        # Nicht-sensitive Konfiguration (Umgebungsvariablen)
│   ├── secret/
│   │   └── secret.yaml           # Template/Platzhalter (in Prod via External Secrets!)
│   ├── deployment/
│   │   └── deployment.yaml       # Pods, Probes, Ressourcen-Limits & RollingUpdate
│   ├── service/
│   │   └── service.yaml          # ClusterIP-Service für interne Erreichbarkeit
│   ├── ingress/
│   │   └── ingress.yaml          # AWS ALB Ingress Controller Routing & TLS
│   ├── hpa/
│   │   └── hpa.yaml              # Horizontal Pod Autoscaler (CPU/Memory-basiert)
│   └── storage/
│       └── pvc.yaml              # PersistentVolumeClaim (falls Persistenz nötig)
├── terraform/
│   ├── modules/
│   │   ├── vpc/                  # Multi-AZ VPC, Public/Private Subnets & NAT
│   │   └── eks/                  # EKS Control Plane, Managed Node Groups & OIDC
│   ├── main.tf                   # Hauptkonfiguration & Modul-Aufrufe
│   ├── variables.tf              # Eingabevariablen
│   ├── outputs.tf                # Outputs (Cluster-Name, Endpoint, ECR-URL)
│   └── terraform.tfvars          # Umgebungsspezifische Werte
├── scripts/
│   ├── deploy.sh                 # Manuelles Deployment-/Hilfsskript
│   └── cleanup.sh                # Sauberes Aufräumen der Ressourcen
├── .gitignore
└── README.md
```

## 3. Infrastructure as Code (`terraform/`)

Der Ordner `terraform/` stellt das Netzwerkfundament (**Multi-AZ VPC**) und den **EKS-Cluster** deklarativ bereit.

### Beispiel: `terraform/main.tf`

```hcl
terraform {
  required_version = ">= 1.10.0"

  backend "s3" {
    bucket       = "my-org-eks-terraform-state"
    key          = "prod/eks-blueprint/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = var.aws_region
}

module "vpc" {
  source = "./modules/vpc"

  project_name       = var.project_name
  vpc_cidr           = "10.0.0.0/16"
  availability_zones = ["eu-central-1a", "eu-central-1b"]
}

module "eks" {
  source = "./modules/eks"

  project_name       = var.project_name
  cluster_version    = "1.31"
  vpc_id             = module.vpc.vpc_id
  private_subnet_ids = module.vpc.private_subnet_ids
  node_instance_type = "t3.medium"
  desired_nodes      = 2
}
```

## 4. Container-Build (`app/Dockerfile`)

Ein produktionsreifes Multi-Stage-Dockerfile hält das fertige Image klein, nutzt Layer-Caching und startet die Anwendung als Non-Root-Benutzer:

```dockerfile
# Stage 1: Dependencies & Build
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# Stage 2: Schlanke Runtime
FROM python:3.12-slim
RUN useradd --create-home --uid 1001 appuser
WORKDIR /app
COPY --from=builder /install /usr/local
COPY src/ ./src/

USER 1001
EXPOSE 8080
CMD ["python", "src/main.py"]
```

## 5. Kubernetes-Manifeste (`k8s/`) im Zusammenspiel

Statt monolithischer YAML-Dateien sind die Objekte unter `k8s/` logisch nach Verantwortung aufgeteilt:

### Namespace & ConfigMap (`k8s/namespace/namespace.yaml` & `k8s/config/configmap.yaml`)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders-app
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-config
  namespace: orders-app
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
```

### Deployment mit Health Probes & Resource Limits (`k8s/deployment/deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: orders-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orders-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      containers:
        - name: orders-api
          image: <AWS_ACCOUNT_ID>.dkr.ecr.eu-central-1.amazonaws.com/orders-api:latest
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: orders-config
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20
```

### Service, Ingress & Autoscaling (`service.yaml`, `ingress.yaml`, `hpa.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders-api-svc
  namespace: orders-app
spec:
  type: ClusterIP
  selector:
    app: orders-api
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: orders-api-ingress
  namespace: orders-app
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: orders-api-svc
                port:
                  number: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders-api-hpa
  namespace: orders-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: orders-api
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

## 6. Automatisierte CI/CD-Pipeline (`.github/workflows/ci-cd.yml`)

Bei jedem Push auf `main` authentifiziert sich GitHub Actions über **OIDC** (ohne statische AWS-Keys), baut das Image, pusht es mit dem aktuellen Git-SHA als Tag nach **Amazon ECR** und aktualisiert das Deployment auf **EKS**:

```yaml
name: Build and Deploy to AWS EKS

on:
  push:
    branches: ["main"]

permissions:
  id-token: write
  contents: read

env:
  AWS_REGION: eu-central-1
  ECR_REPOSITORY: orders-api
  EKS_CLUSTER_NAME: prod-eks-cluster
  NAMESPACE: orders-app

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Configure AWS Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<AWS_ACCOUNT_ID>:role/GitHubActionsEKSDeployRole
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Tag & Push Docker Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG ./app
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

      - name: Update kubeconfig & Deploy Manifests
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          aws eks update-kubeconfig --region $AWS_REGION --name $EKS_CLUSTER_NAME
          kubectl apply -f k8s/namespace/
          kubectl apply -f k8s/config/
          kubectl apply -f k8s/service/
          kubectl apply -f k8s/ingress/
          kubectl apply -f k8s/hpa/
          kubectl apply -f k8s/deployment/
          kubectl set image deployment/orders-api \
            orders-api=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -n $NAMESPACE
          kubectl rollout status deployment/orders-api -n $NAMESPACE --timeout=180s
```

## 7. Vom Lern-Blueprint zum Produktions-Upgrade: 4 wichtige Verbesserungen

Wenn du diesen Blueprint für echte Unternehmensumgebungen weiterentwickelst, solltest du folgende vier Upgrades einplanen:

1. **Keine echten Secrets in `k8s/secret/secret.yaml` committen:**
   Base64 ist keine Verschlüsselung (`echo "<wert>" | base64 -d`). Nutze stattdessen den **External Secrets Operator (ESO)** (synchronisiert Secrets direkt aus dem *AWS Secrets Manager* in Kubernetes) oder **Mozilla SOPS / Sealed Secrets**.
2. **Immutable Image-Tags statt `:latest`:**
   In CI/CD wird – wie im Workflow oben gezeigt – jeder Build mit `${{ github.sha }}` getaggt. Dadurch ist jederzeit nachvollziehbar, welcher Commit im Cluster läuft, und Rollbacks (`kubectl rollout undo`) funktionieren deterministisch.
3. **Kustomize oder Helm für Multi-Environment-Setups:**
   Sobald `dev`, `staging` und `prod` hinzukommen, vermeidest du doppelte YAML-Dateien, indem du `k8s/` in eine `base/`-Struktur mit **Kustomize-Overlays** oder ein **Helm-Chart** umwandelst.
4. **Schritt zur GitOps-Architektur (ArgoCD):**
   Statt dass GitHub Actions direkt per `kubectl` in den EKS-Cluster schreibt, aktualisiert CI nur noch den Image-Tag im Git-Repository – und **ArgoCD** im EKS-Cluster zieht die Änderung pull-basiert und selbstheilend ein.

> **Verwandte Artikel:** *Teil 5 – CI/CD & Automatisierung*, *Teil 6 & 7 – Kubernetes*, *Teil 8 – Terraform*, *GitOps mit ArgoCD & Flux* sowie *Cloud Architecture & Production Patterns (AWS & Terraform)*.
{: .prompt-tip }
{% endraw %}
