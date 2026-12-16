---
title: "Project 2 Step-by-Step Guide: GitOps Control Plane on Kubernetes with Argo CD (App-of-Apps)"
date: 2026-12-16 8:00:00 +0100
categories: [DevOps, Kubernetes & GitOps]
tags: [argocd, gitops, kubernetes, eks, helm, kustomize, devops, cicd, portfolio-blueprint]
mermaid: true
---

> **TL;DR:** This hands-on guide walks you through **Project 2** of the 2027 DevOps Portfolio Series: building a declarative **GitOps Control Plane** using **Argo CD** and the **App-of-Apps pattern**. Instead of granting CI runners direct `cluster-admin` kubeconfig credentials, Argo CD continuously reconciles cluster add-ons, database migrations (**Sync Waves**), and production microservices from a dedicated GitOps repository—automatically healing configuration drift in seconds.
> {: .prompt-info }

## 1. Architecture & Pull-Based GitOps Flow

In push-based deployments, external CI pipelines store long-lived Kubernetes credentials and execute `kubectl apply` blindly. In a **pull-based GitOps architecture**, CI only updates an immutable image tag in a dedicated **GitOps Manifest Repository**, while **Argo CD** runs inside the cluster, detects the Git commit, and reconciles desired state safely.

```mermaid
flowchart LR
    CI["CI Pipeline<br/>(Project 1 Verified Image)"] -->|"1. Update Image Tag in Git"| GIT["GitOps Config Repo<br/>(gitops-control-plane)"]
    GIT -->|"2. Poll / Webhook Sync"| ROOT["Argo CD Root App<br/>(App-of-Apps)"]
    ROOT --> ADDONS["Child App 1: Cluster Add-ons<br/>(Ingress-NGINX & Metrics)"]
    ROOT --> DB["Child App 2: PreSync Wave -1<br/>(DB Migration Job)"]
    ROOT --> API["Child App 3: Sync Wave 0<br/>(Backend API & Frontend)"]
    API -.->|"3. Continuous Drift Check<br/>(selfHeal + prune)"| K8S["Kubernetes Cluster<br/>(EKS / Kind)"]
```

### Repository Structure (Strict Separation of App Code vs. GitOps State)

Always keep your GitOps manifests in a **separate repository** from application source code so manifest commits never trigger infinite CI rebuild loops:

```text
gitops-control-plane/
├── bootstrap/
│   └── root-app-of-apps.yaml
├── apps/
│   ├── ingress-nginx.yaml
│   ├── backend-api.yaml
│   └── frontend-web.yaml
└── environments/
    └── prod/
        ├── backend-api/
        │   ├── kustomization.yaml
        │   ├── deployment.yaml
        │   ├── service.yaml
        │   └── migration-job.yaml
        └── frontend-web/
            ├── kustomization.yaml
            ├── deployment.yaml
            └── ingress.yaml
```

## 2. Step-by-Step Implementation

### Step 1: Spin Up a Local Kubernetes Cluster (or Connect to Amazon EKS)

You can execute this entire blueprint on **Amazon EKS** or locally using **Kind** (`Kubernetes in Docker`):

```bash
# Create a local 2-node cluster with Ingress port mappings
cat <<EOF | kind create cluster --name gitops-lab --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 80
        hostPort: 8080
        protocol: TCP
      - containerPort: 443
        hostPort: 8443
        protocol: TCP
  - role: worker
EOF

kubectl get nodes
```

### Step 2: Install Argo CD & Retrieve the Admin Password

Install the stable Argo CD core components into a dedicated `argocd` namespace:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait until all Argo CD control-plane pods are ready
kubectl rollout status deployment/argocd-server -n argocd --timeout=180s

# Retrieve initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Forward the Argo CD UI locally on `https://localhost:8444`:

```bash
kubectl port-forward svc/argocd-server -n argocd 8444:443
```

### Step 3: Create the Root `App-of-Apps` Manifest

The **App-of-Apps** pattern uses one parent Argo CD `Application` (`bootstrap/root-app-of-apps.yaml`) that watches the `apps/` directory and automatically creates and manages every child `Application` inside it:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app-of-apps
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/gitops-control-plane.git
    targetRevision: main
    path: apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Step 4: Define Child Applications (Infrastructure Add-On + Workloads)

Create `apps/ingress-nginx.yaml` to deploy the Ingress controller directly from its official Helm chart:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ingress-nginx
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "-2"
spec:
  project: default
  source:
    repoURL: https://kubernetes.github.io/ingress-nginx
    chart: ingress-nginx
    targetRevision: 4.11.3
    helm:
      valuesObject:
        controller:
          service:
            type: NodePort
  destination:
    server: https://kubernetes.default.svc
    namespace: ingress-nginx
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Now create `apps/backend-api.yaml` pointing to your Kustomize overlay in `environments/prod/backend-api`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: prod-backend-api
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "0"
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/gitops-control-plane.git
    targetRevision: main
    path: environments/prod/backend-api
  destination:
    server: https://kubernetes.default.svc
    namespace: prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Step 5: Enforce Ordered Rollouts with Argo CD Sync Waves (`PreSync` Migration)

Real-world applications must run schema migrations **before** new API pods start serving traffic. Add `environments/prod/backend-api/migration-job.yaml` using `PreSync` hooks and `sync-wave: "-1"`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-schema-migration
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/sync-wave: "-1"
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: ghcr.io/your-org/devsecops-demo-api:1.0.0
          command: ["node", "src/migrate.js"]
```

Pair it with `environments/prod/backend-api/deployment.yaml` (`sync-wave: "0"`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-api
  annotations:
    argocd.argoproj.io/sync-wave: "0"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend-api
  template:
    metadata:
      labels:
        app: backend-api
    spec:
      containers:
        - name: api
          image: ghcr.io/your-org/devsecops-demo-api:1.0.0
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
```

### Step 6: Bootstrap the Control Plane

Push your repository to GitHub and apply **only the single root manifest**:

```bash
kubectl apply -f bootstrap/root-app-of-apps.yaml

# Watch Argo CD cascade and reconcile all child applications automatically
kubectl get applications -n argocd -w
```

> **Never Commit Plaintext Kubernetes Secrets to Git:** Store encrypted secrets using **Sealed Secrets** (`kubeseal`) or sync them dynamically at runtime from AWS Secrets Manager / Azure Key Vault using the **External Secrets Operator (ESO)**.
> {: .prompt-warning }

## 3. Verifying GitOps Drift Self-Healing & Pruning (Portfolio Demo Proof)

Capture these three live demonstrations for your GitHub `README.md` to prove your GitOps control plane works under real operational conditions:

1. **Drift Self-Healing Test:** Manually scale `backend-api` down to `0` replicas via `kubectl scale deployment backend-api -n prod --replicas=0`. Watch Argo CD detect the `OutOfSync` state and automatically restore `replicas: 2` within seconds.
2. **Declarative Pruning Test:** Delete `apps/frontend-web.yaml` from Git and push to `main`. Verify that Argo CD automatically prunes the child `Application` and cleans up its orphaned Kubernetes resources.
3. **CI-to-GitOps Image Promotion:** Update the image tag in `environments/prod/backend-api/kustomization.yaml` via `kustomize edit set image` and observe zero-downtime rolling replacement in the Argo CD resource tree.

## 4. Common Troubleshooting Issues

* **Root Application stuck in `ComparisonError`:** Verify that `repoURL`, `targetRevision` (`main` vs. `master`), and `path` match your Git repository layout, and configure repository credentials under **Argo CD → Settings → Repositories** if the repo is private.
* **Child Application stuck in `Progressing` forever:** Check `kubectl describe deployment backend-api -n prod`—Argo CD waits for pods to pass their `readinessProbe` before marking a Sync Wave healthy.
* **Clean Teardown:** Remove the local cluster cleanly when finished:
  ```bash
  kind delete cluster --name gitops-lab
  ```

> **Next in the Series:** **Project 3 Step-by-Step Guide: Azure DevOps End-to-End CI/CD Pipeline to Azure Kubernetes Service (AKS) with Workload Identity** — where we build a secretless multi-stage Azure pipeline with environment approvals and Key Vault integration.
> {: .prompt-tip }
