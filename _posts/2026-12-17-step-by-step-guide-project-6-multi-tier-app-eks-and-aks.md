---
title: "Project 6 Step-by-Step Guide: Multi-Tier Application Deployment on AWS EKS & Azure AKS"
date: 2026-12-17 09:10:00 +0100
categories: [DevOps, Multi-Cloud & Kubernetes]
tags: [eks, aks, kubernetes, multi-cloud, helm, aws, azure, postgresql, hpa, portfolio-blueprint]
mermaid: true
---
{% raw %}

> **TL;DR:** This hands-on guide walks you through **Project 6** of the 2027 DevOps Portfolio Series: deploying a **portable three-tier application** (Frontend → Stateless API → Managed PostgreSQL + Redis Cache) across both **Amazon EKS (AWS)** and **Azure Kubernetes Service (AKS)** using a **single cloud-agnostic Helm chart** with thin cloud-specific overlays (`values-eks.yaml` and `values-aks.yaml`).
> {: .prompt-info }

## 1. Architecture & Multi-Cloud Portability Pattern

Real-world multi-cloud architectures avoid duplicating Kubernetes YAML per cloud provider. Instead, you maintain **one shared Helm chart** for workloads (Deployments, Services, Ingress, HPA, PDB) and isolate cloud-specific differences—LoadBalancer annotations, StorageClasses, and managed database endpoints—inside environment values files.

```mermaid
flowchart TB
    DNS["Global DNS / Traffic Manager<br/>(Route 53 / Azure Front Door)"]
    
    subgraph AWS["AWS Cloud (Amazon EKS)"]
        EKS_ING["Ingress / AWS Load Balancer"] --> EKS_FE["Frontend Tier (Nginx/React)"]
        EKS_FE --> EKS_API["API Tier (HPA 2–8 Pods)"]
        EKS_API --> RDS["Amazon RDS (PostgreSQL)"]
        EKS_API --> ECACHE["ElastiCache (Redis)"]
    end

    subgraph AZURE["Azure Cloud (Azure AKS)"]
        AKS_ING["Ingress / Azure Load Balancer"] --> AKS_FE["Frontend Tier (Nginx/React)"]
        AKS_FE --> AKS_API["API Tier (HPA 2–8 Pods)"]
        AKS_API --> AZPG["Azure DB for PostgreSQL"]
        AKS_API --> AZRED["Azure Cache for Redis"]
    end

    DNS --> EKS_ING & AKS_ING
```

### Cloud-Specific Mapping Matrix

| Component | Amazon EKS (AWS) | Azure AKS (Azure) |
| :--- | :--- | :--- |
| **Ingress / LoadBalancer** | AWS Load Balancer Controller / Ingress-NGINX | Ingress-NGINX / App Gateway Ingress |
| **Default StorageClass** | `gp3` (EBS CSI Driver) | `managed-csi` (Azure Disk) |
| **Managed Database** | Amazon RDS for PostgreSQL | Azure Database for PostgreSQL Flexible Server |
| **Pod Cloud Identity** | IAM Roles for Service Accounts (IRSA) / Pod Identity | Microsoft Entra Workload Identity |
| **Container Registry** | Amazon ECR | Azure Container Registry (ACR) |

### Repository Structure

```text
multicloud-eks-aks-blueprint/
├── charts/
│   └── three-tier-app/
│       ├── Chart.yaml
│       ├── values.yaml              # Shared cloud-agnostic defaults
│       ├── values-eks.yaml          # AWS EKS overrides
│       ├── values-aks.yaml          # Azure AKS overrides
│       └── templates/
│           ├── frontend-deployment.yaml
│           ├── api-deployment.yaml
│           ├── api-hpa.yaml
│           ├── api-pdb.yaml
│           ├── services.yaml
│           └── ingress.yaml
├── scripts/
│   ├── deploy-eks.sh
│   └── deploy-aks.sh
└── README.md
```

---

## 2. Step-by-Step Implementation

### Step 1: Create the Shared Cloud-Agnostic `values.yaml`

Define common defaults for both clouds in `charts/three-tier-app/values.yaml`:

```yaml
global:
  environment: prod
  namespace: three-tier

frontend:
  image: ghcr.io/your-org/three-tier-frontend:1.0.0
  replicas: 2
  port: 80

api:
  image: ghcr.io/your-org/three-tier-api:1.0.0
  minReplicas: 2
  maxReplicas: 8
  targetCPUUtilizationPercentage: 65
  port: 8080
  resources:
    requests:
      cpu: 200m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

ingress:
  className: nginx
  host: app.example.com
  annotations: {}

database:
  host: ""
  port: 5432
  name: appdb
  existingSecret: db-credentials

redis:
  host: ""
  port: 6379
```

### Step 2: Define Thin Cloud Overlays (`values-eks.yaml` & `values-aks.yaml`)

Create `charts/three-tier-app/values-eks.yaml`:

```yaml
ingress:
  host: aws.app.example.com
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"

database:
  host: "prod-appdb.xxxxxxxxxxxx.eu-central-1.rds.amazonaws.com"

redis:
  host: "prod-cache.xxxxxx.ng.0001.euc1.cache.amazonaws.com"
```

Create `charts/three-tier-app/values-aks.yaml`:

```yaml
ingress:
  host: azure.app.example.com
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-health-probe-request-path: "/healthz"

database:
  host: "prod-appdb-azure.postgres.database.azure.com"

redis:
  host: "prod-cache-azure.redis.cache.windows.net"
```

### Step 3: Add Resilience Templates (HPA & Pod Disruption Budget)

Create `charts/three-tier-app/templates/api-hpa.yaml`:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: {{ .Values.api.minReplicas }}
  maxReplicas: {{ .Values.api.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.api.targetCPUUtilizationPercentage }}
```

Create `charts/three-tier-app/templates/api-pdb.yaml` so node drains during EKS or AKS upgrades never take the API tier offline:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: api
```

### Step 4: Deploy to Amazon EKS (AWS Context)

```bash
# Switch kubeconfig context to Amazon EKS
aws eks update-kubeconfig --region eu-central-1 --name prod-eks-cluster

# Deploy shared Helm chart with AWS EKS overlay
helm upgrade --install three-tier ./charts/three-tier-app \
  --namespace three-tier --create-namespace \
  -f ./charts/three-tier-app/values-eks.yaml \
  --atomic --wait --timeout 5m
```

### Step 5: Deploy to Azure AKS (Azure Context)

```bash
# Switch kubeconfig context to Azure AKS
az aks get-credentials --resource-group rg-nextops-aks-prod --name aks-nextops-prod --overwrite-existing
kubelogin convert-kubeconfig -l azurecli

# Deploy the exact same Helm chart with Azure AKS overlay
helm upgrade --install three-tier ./charts/three-tier-app \
  --namespace three-tier --create-namespace \
  -f ./charts/three-tier-app/values-aks.yaml \
  --atomic --wait --timeout 5m
```

> **Database Secret Hygiene:** Never pass database passwords via `--set database.password=...` on the CLI (it leaks in shell history and Helm release secrets). Pre-create `db-credentials` via **External Secrets Operator (ESO)** synced from AWS Secrets Manager on EKS and Azure Key Vault on AKS.
> {: .prompt-warning }

---

## 3. Verifying Multi-Cloud Parity (Portfolio Demo Proof)

1. **Diff Check with `helm template`:** Run `helm template` locally against both overlays to prove zero duplicated application templates:
   ```bash
   helm template three-tier ./charts/three-tier-app -f ./charts/three-tier-app/values-eks.yaml > /tmp/eks.yaml
   helm template three-tier ./charts/three-tier-app -f ./charts/three-tier-app/values-aks.yaml > /tmp/aks.yaml
   diff -u /tmp/eks.yaml /tmp/aks.yaml
   ```
2. **HPA & Health Verification:** Verify healthy pods and active autoscalers in both clusters:
   ```bash
   kubectl get pods,svc,ingress,hpa,pdb -n three-tier
   ```
3. **End-to-End Smoke Test:** Curl `https://aws.app.example.com/api/health` and `https://azure.app.example.com/api/health` and include both HTTP `200 OK` JSON responses in your `README.md`.

---

## 4. Common Troubleshooting Issues

- **Ingress stuck with empty `ADDRESS`:** Confirm the `ingress-nginx` controller is installed and running in the target cluster (`kubectl get pods -n ingress-nginx`) and that `ingressClassName: nginx` matches.
- **Database connection refused from pods:** Verify that the RDS Security Group (AWS) or PostgreSQL Firewall Rule (Azure) allows inbound TCP `5432` from the EKS/AKS worker node subnets.
- **Clean Teardown:** Uninstall releases cleanly from both clusters when finished:
  ```bash
  helm uninstall three-tier -n three-tier
  ```

> **Next in the Series:** **Project 7 Step-by-Step Guide: Secure GitLab CI/CD Pipeline (Gitleaks, Trivy, SBOM & Cosign Keyless Signing)** — hardening your software supply chain with zero static secrets.
> {: .prompt-tip }
{% endraw %}
