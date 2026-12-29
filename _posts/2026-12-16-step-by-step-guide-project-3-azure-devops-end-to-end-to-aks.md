---
{% raw %}
title: "Project 3 Step-by-Step Guide: Azure DevOps End-to-End CI/CD Pipeline to AKS (Workload Identity & Key Vault)"
date: 2026-12-16 11:10:00 +0100
categories: [DevOps, Azure & Kubernetes]
tags: [azure-devops, aks, acr, azure-key-vault, workload-identity, kubernetes, helm, cicd, portfolio-blueprint]
mermaid: true
---
{% raw %}

> **TL;DR:** This hands-on guide walks you through **Project 3** of the 2027 DevOps Portfolio Series: an enterprise-grade, **secretless Azure DevOps Multi-Stage CI/CD pipeline** deploying containerized microservices to **Azure Kubernetes Service (AKS)**. Instead of storing expiring Service Principal secrets or kubeconfig files, you will configure **Microsoft Entra Workload Identity (OIDC Federation)**, push immutable images to **Azure Container Registry (ACR)**, mount secrets dynamically from **Azure Key Vault**, and enforce manual **Production Environment Approval Gates** before rolling out via **Helm**.
> {: .prompt-info }

## 1. Architecture & Secretless OIDC Flow

Legacy Azure pipelines rely on Service Principals with client secrets that expire every 6–12 months and cause sudden production deployment outages. In this modern **Zero-Secret Azure Architecture**, Azure DevOps exchanges a short-lived OIDC token with Microsoft Entra ID to push images to ACR and deploy to AKS, while AKS pods fetch runtime secrets directly from **Azure Key Vault** via the Secrets Store CSI Driver.

```mermaid
flowchart LR
    DEV["1. Git Push / PR<br/>(Azure Repos / GitHub)"] --> CI["2. Azure Pipelines CI<br/>(Test + Trivy Scan + Docker Build)"]
    CI -->|"3. OIDC Workload Identity"| ACR["4. Azure Container Registry<br/>(Immutable SHA Tag)"]
    ACR --> GATE["5. Production Approval Gate<br/>(Azure DevOps Environment)"]
    GATE --> HELM["6. Helm Upgrade --atomic<br/>(AKS Cluster)"]
    KV["Azure Key Vault<br/>(Secrets Store CSI Driver)"] -.->|"7. Mount Runtime Secrets"| AKS["AKS Pod<br/>(Workload Identity)"]
```

### Repository Structure

Organize your repository so infrastructure, Helm charts, and pipeline stages are cleanly separated:

```text
azure-devops-aks-blueprint/
├── app/
│   ├── package.json
│   └── src/
│       └── server.js
├── infra/
│   └── setup-azure.sh
├── charts/
│   └── nextops-api/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           └── secret-provider-class.yaml
├── Dockerfile
├── azure-pipelines.yml
└── README.md
```

## 2. Step-by-Step Implementation

### Step 1: Provision AKS, ACR & Key Vault via Azure CLI

Run `infra/setup-azure.sh` to create a Resource Group, **Azure Container Registry (ACR)**, **Azure Key Vault**, and an **AKS cluster** with OIDC Issuer and Workload Identity enabled:

```bash
#!/usr/bin/env bash
set -euo pipefail

RG="rg-nextops-aks-prod"
LOCATION="westeurope"
ACR_NAME="acrnextopsprod$RANDOM"
AKS_NAME="aks-nextops-prod"
KV_NAME="kv-nextops-$RANDOM"

# 1. Create Resource Group
az group create --name "$RG" --location "$LOCATION"

# 2. Create ACR & Key Vault
az acr create --resource-group "$RG" --name "$ACR_NAME" --sku Basic
az keyvault create --resource-group "$RG" --name "$KV_NAME" --location "$LOCATION" --enable-rbac-authorization true

# 3. Create AKS with OIDC Issuer, Workload Identity, Key Vault CSI Driver & ACR integration
az aks create \
  --resource-group "$RG" \
  --name "$AKS_NAME" \
  --node-count 2 \
  --node-vm-size Standard_B2s \
  --enable-oidc-issuer \
  --enable-workload-identity \
  --enable-addons azure-keyvault-secrets-provider \
  --attach-acr "$ACR_NAME" \
  --generate-ssh-keys

echo "Setup complete! ACR=$ACR_NAME | AKS=$AKS_NAME | KV=$KV_NAME"
```

### Step 2: Configure Secretless Workload Identity Federation for Azure DevOps

1. In your **Azure DevOps Project**, navigate to **Project Settings → Service connections → New service connection → Azure Resource Manager**.
2. Select **Workload Identity federation (automatic)**, choose your Subscription and Resource Group (`rg-nextops-aks-prod`), and name the connection `azure-aks-oidc-conn`.
3. Grant the newly created Federated Identity's Service Principal the **AcrPush** role on your ACR and **Azure Kubernetes Service Cluster User Role** on your AKS cluster so `kubelogin` can authenticate non-interactively during deployments.

### Step 3: Configure Pod-Level Workload Identity & Key Vault Secret Mounting

Bind a User-Assigned Managed Identity (`id-nextops-pod`) to your AKS ServiceAccount (`nextops-sa`) so application pods read secrets from Azure Key Vault without storing credentials in Kubernetes Secrets:

```bash
# Create Managed Identity & grant Key Vault Secrets User role
az identity create --name id-nextops-pod --resource-group "$RG"
CLIENT_ID=$(az identity show --name id-nextops-pod --resource-group "$RG" --query clientId -o tsv)
PRINCIPAL_ID=$(az identity show --name id-nextops-pod --resource-group "$RG" --query principalId -o tsv)
KV_ID=$(az keyvault show --name "$KV_NAME" --resource-group "$RG" --query id -o tsv)
AKS_OIDC_ISSUER=$(az aks show --name "$AKS_NAME" --resource-group "$RG" --query "oidcIssuerProfile.issuerUrl" -o tsv)

az role assignment create --assignee "$PRINCIPAL_ID" --role "Key Vault Secrets User" --scope "$KV_ID"
az keyvault secret set --vault-name "$KV_NAME" --name "DbConnectionString" --value "postgres://prod-db:5432/nextops"

# Federate AKS ServiceAccount with Managed Identity
az identity federated-credential create \
  --name nextops-pod-fed \
  --identity-name id-nextops-pod \
  --resource-group "$RG" \
  --issuer "$AKS_OIDC_ISSUER" \
  --subject "system:serviceaccount:prod:nextops-sa" \
  --audience "api://AzureADTokenExchange"
```

Create `charts/nextops-api/templates/secret-provider-class.yaml` to project Key Vault secrets directly into the container filesystem and environment variables:

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-kv-nextops
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    clientID: "{{ .Values.workloadIdentity.clientId }}"
    keyvaultName: "{{ .Values.keyVault.name }}"
    tenantId: "{{ .Values.keyVault.tenantId }}"
    objects: |
      array:
        - |
          objectName: DbConnectionString
          objectType: secret
  secretObjects:
    - secretName: nextops-runtime-secrets
      type: Opaque
      data:
        - objectName: DbConnectionString
          key: DB_CONNECTION_STRING
```

### Step 4: Configure the Azure DevOps Production Environment Approval Gate

1. Go to **Azure DevOps → Pipelines → Environments → New environment**.
2. Name it `aks-prod` (leave resource selection as *None*, since Helm deploys via the OIDC Service Connection).
3. Click **⋮ → Approvals and checks → Approvals**, add yourself (or a release approvers group), and set a timeout of 24 hours.

### Step 5: Write the Multi-Stage `azure-pipelines.yml`

Create `azure-pipelines.yml` in your repository root to run unit tests, Trivy CVE blocking, ACR image pushes, Staging validation, and gated Production Helm rollouts:

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: "ubuntu-latest"

variables:
  azureServiceConnection: "azure-aks-oidc-conn"
  acrLoginServer: "acrnextopsprod.azurecr.io"
  imageRepository: "nextops-api"
  aksResourceGroup: "rg-nextops-aks-prod"
  aksClusterName: "aks-nextops-prod"
  imageTag: "$(Build.BuildId)-$(Build.SourceVersion)"

stages:
  - stage: BuildAndScan
    displayName: "1. Test, Build & Trivy Scan"
    jobs:
      - job: BuildJob
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: "20.x"
            displayName: "Install Node.js 20"

          - script: |
              cd app
              npm ci
              npm test
            displayName: "Run Unit Tests"

          - script: |
              docker build -t $(acrLoginServer)/$(imageRepository):$(imageTag) .
              curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
              trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 $(acrLoginServer)/$(imageRepository):$(imageTag)
            displayName: "Build Image & Enforce Trivy CVE Gate"

          - task: AzureCLI@2
            displayName: "Push Immutable Image to ACR via OIDC"
            inputs:
              azureSubscription: $(azureServiceConnection)
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                az acr login --name $(acrLoginServer)
                docker push $(acrLoginServer)/$(imageRepository):$(imageTag)

  - stage: DeployStaging
    displayName: "2. Deploy & Verify Staging"
    dependsOn: BuildAndScan
    condition: succeeded()
    jobs:
      - deployment: StagingDeploy
        environment: "aks-staging"
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: AzureCLI@2
                  displayName: "Helm Upgrade Staging"
                  inputs:
                    azureSubscription: $(azureServiceConnection)
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      az aks get-credentials --resource-group $(aksResourceGroup) --name $(aksClusterName) --overwrite-existing
                      kubelogin convert-kubeconfig -l azurecli
                      helm upgrade --install nextops-api ./charts/nextops-api \
                        --namespace staging --create-namespace \
                        --set image.repository=$(acrLoginServer)/$(imageRepository) \
                        --set image.tag=$(imageTag) \
                        --atomic --wait --timeout 3m

  - stage: DeployProduction
    displayName: "3. Deploy Production (Approval Gated)"
    dependsOn: DeployStaging
    condition: succeeded()
    jobs:
      - deployment: ProdDeploy
        environment: "aks-prod"
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: AzureCLI@2
                  displayName: "Helm Atomic Rollout to AKS Prod"
                  inputs:
                    azureSubscription: $(azureServiceConnection)
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      az aks get-credentials --resource-group $(aksResourceGroup) --name $(aksClusterName) --overwrite-existing
                      kubelogin convert-kubeconfig -l azurecli
                      helm upgrade --install nextops-api ./charts/nextops-api \
                        --namespace prod --create-namespace \
                        --set image.repository=$(acrLoginServer)/$(imageRepository) \
                        --set image.tag=$(imageTag) \
                        --atomic --wait --timeout 5m
```

> **Why `--atomic` on `helm upgrade` Matters:** Passing `--atomic` instructs Helm to monitor pod readiness probes during deployment and automatically roll back to the previous healthy release revision if the new pods crash or fail health checks within the timeout window.
> {: .prompt-warning }

## 3. Verifying Your Pipeline & Workload Identity (Portfolio Demo Proof)

Document these three verification steps in your GitHub `README.md` with terminal outputs and screenshots:

1. **Secretless OIDC Verification:** Confirm that your Azure DevOps Service Connection shows *Workload Identity federation* with zero client secrets stored in variable groups.
2. **Manual Approval Gate Pause:** Trigger a commit to `main`, verify that `DeployStaging` succeeds automatically, and capture a screenshot of `DeployProduction` paused waiting for manual approval on environment `aks-prod`.
3. **Key Vault Runtime Injection Check:** Inspect the running AKS pod to verify the secret mounted from Azure Key Vault:

   ```bash
   kubectl exec -n prod deploy/nextops-api -- env | grep DB_CONNECTION_STRING
   ```

## 4. Common Troubleshooting Issues

* **`kubelogin` interactive device-login prompt in CI:** On Azure-enabled AKS clusters using Entra ID RBAC, `az aks get-credentials` generates a kubeconfig requiring `kubelogin`. Always run `kubelogin convert-kubeconfig -l azurecli` immediately after `az aks get-credentials` inside your `AzureCLI@2` task.
* **CSI SecretProviderClass mount timeout (`FailedMount`):** Ensure your pod spec mounts a CSI volume referencing `secretProviderClass: azure-kv-nextops`—the Secrets Store CSI Driver only syncs Kubernetes Secrets (`secretObjects`) when at least one pod actively mounts the volume.
* **Clean Teardown (Avoid Ongoing AKS Costs):** Delete the entire resource group cleanly when finished:

  ```bash
  az group delete --name rg-nextops-aks-prod --yes --no-wait
  ```

> **Next in the Series:** **Project 4 Step-by-Step Guide: Automated Cloud Provisioning & Configuration Management with Terraform + Ansible via GitHub Actions (OIDC)** — where we cleanly separate immutable AWS infrastructure provisioning from idempotent OS hardening and application deployment.
> {: .prompt-tip }
{% endraw %}
{% endraw %}
