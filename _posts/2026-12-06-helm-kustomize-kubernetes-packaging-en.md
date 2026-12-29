---
{% raw %}
title: "Helm & Kustomize: Kubernetes Packaging & Configuration Management"
date: 2026-12-06 10:00:00 +0100
categories: [DevOps, Study Notes]
tags: [kubernetes, k8s, helm, kustomize, packaging, gitops, yaml, devops]
mermaid: true
---
{% raw %}

> **TL;DR:** Managing raw Kubernetes YAML files across multiple environments (`dev`, `staging`, `prod`) quickly leads to copy-paste drift. **Helm** acts as a package manager using parameterized Go templates and `values.yaml` files, while **Kustomize** (built directly into `kubectl`) uses a template-free overlay approach to patch clean base manifests per environment.

## 1. Why Plain YAML Doesn't Scale

In a real-world setup, the same microservice needs different replica counts, resource limits, hostnames, and secret references across environments. Maintaining separate copies of `deployment.yaml`, `service.yaml`, and `ingress.yaml` for each stage inevitably results in configuration drift and human error.

```mermaid
flowchart LR
    subgraph HELM["Helm (Templating & Packaging)"]
        TMPL["Chart Templates<br/>(deployment.yaml)"] --> RENDER_H["Helm Engine"]
        VALS["values.yaml /<br/>values-prod.yaml"] --> RENDER_H
        RENDER_H --> MAN_H["Rendered K8s Manifests"]
    end

    subgraph KUST["Kustomize (Base & Overlays)"]
        BASE["Base Manifests<br/>(Valid YAML)"] --> RENDER_K["Kustomize Engine"]
        OVER["Environment Overlay<br/>(patches + kustomization.yaml)"] --> RENDER_K
        RENDER_K --> MAN_K["Patched K8s Manifests"]
    end
```

## 2. Helm: The Kubernetes Package Manager

**Helm** bundles Kubernetes resources into versioned packages called **Charts**. It excels at distributing third-party software (such as `ingress-nginx`, `prometheus-stack`, or `cert-manager`) as well as standardizing internal application blueprints.

### Standard Helm Chart Structure

```text
my-app-chart/
├── Chart.yaml          # Chart metadata (name, version, appVersion, dependencies)
├── values.yaml         # Default configuration values
├── charts/             # Optional subcharts / dependencies
└── templates/          # Parameterized Kubernetes YAML templates
    ├── _helpers.tpl    # Reusable template snippets (labels, naming helpers)
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

### Example: Parameterized Deployment (`templates/deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    app: {{ include "my-app.name" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ include "my-app.name" . }}
  template:
    metadata:
      labels:
        app: {{ include "my-app.name" . }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          ports:
            - containerPort: {{ .Values.service.targetPort }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

### Essential `helm` CLI Commands

```bash
# Repositories & Search
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx

# Render & Validate Locally (Dry-Run before touching the cluster)
helm template my-release ./my-app-chart -f values-prod.yaml
helm lint ./my-app-chart

# Install, Upgrade & Rollback
helm upgrade --install my-release ./my-app-chart \
  --namespace prod --create-namespace \
  -f values-prod.yaml \
  --set image.tag=1.4.2 \
  --atomic --timeout 5m

# History & Rollback
helm list -n prod
helm history my-release -n prod
helm rollback my-release 1 -n prod
```

## 3. Kustomize: Template-Free Overlays

**Kustomize** is natively integrated into `kubectl` (`kubectl apply -k`). Instead of introducing template syntax (`{{ ... }}`), every file remains valid, readable Kubernetes YAML. You define a shared **`base/`** and apply environment-specific **`overlays/`** on top.

### Typical Kustomize Directory Layout

```text
orders-service/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── staging/
    │   ├── kustomization.yaml
    │   └── patch-replicas.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch-resources.yaml
```

### Example: `base/kustomization.yaml` & `overlays/prod/kustomization.yaml`

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

commonLabels:
  app.kubernetes.io/name: orders-service
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: orders-prod

resources:
  - ../../base

images:
  - name: ghcr.io/my-org/orders-service
    newTag: v2.3.1

patches:
  - path: patch-resources.yaml

configMapGenerator:
  - name: orders-config
    literals:
      - LOG_LEVEL=warn
      - ENVIRONMENT=production
```

### Essential `kubectl -k` / `kustomize` Commands

```bash
kubectl kustomize overlays/prod          # Preview the final rendered manifests
kubectl apply -k overlays/prod           # Apply the production overlay directly
kubectl diff -k overlays/prod            # Compare local overlay against live cluster state
```

## 4. Helm vs. Kustomize: Which Should You Choose?

| Criterion | Helm | Kustomize |
| :--- | :--- | :--- |
| **Core Approach** | Package manager with Go templates + `values.yaml`. | Template-free patching via `base` and `overlays`. |
| **Learning Curve & Readability** | Complex charts with heavy conditionals (`if`/`range`) can become hard to debug. | Plain YAML—easy to read, diff, and validate with standard tools. |
| **Release Lifecycle** | Built-in release history, hooks, and `helm rollback`. | Stateless manifest generator (relies on `kubectl` or GitOps for state/rollbacks). |
| **Best Use Case** | Distributing reusable off-the-shelf software (databases, ingress controllers, monitoring stacks). | Customizing your own internal microservices across `dev`, `staging`, and `prod`. |

> **Pro Tip (Best of Both Worlds):** In GitOps workflows (ArgoCD / Flux), teams frequently render an upstream **Helm chart** and post-process it with a **Kustomize overlay** to inject custom annotations or patches not exposed in `values.yaml`.

## 5. Common Pitfalls & Best Practices

* **Hash-based ConfigMap/Secret Rollouts:**
  When using Kustomize's `configMapGenerator` or `secretGenerator`, Kustomize automatically appends a content hash to the resource name (e.g., `orders-config-7h9k2m`). Whenever a value changes, the Deployment reference updates too—triggering an automatic rolling restart of Pods!
* **Always use `--atomic` (or `--wait`) in CI Helm Upgrades:**
  Without `--atomic`, a broken `helm upgrade` leaves the release in a `FAILED` state. With `--atomic`, Helm automatically rolls back to the previous working release if Pods fail to become ready within `--timeout`.
* **Pin Chart Versions:**
  Never install third-party charts without specifying `--version x.y.z` (or pinning in `Chart.yaml`), otherwise an upstream breaking change can break your pipeline overnight.

## 6. Typical Interview Questions

* **When would you pick Kustomize over Helm, and vice versa?**
  Use **Helm** when packaging reusable, versioned applications for multiple teams or installing third-party infrastructure components. Use **Kustomize** when managing environment-specific variations of your own manifests without template complexity.
* **How does Helm track release state inside Kubernetes?**
  By default, Helm stores release metadata and revision history as compressed `Secret` objects (`sh.helm.release.v1.<release>.v<revision>`) inside the target namespace.
{% endraw %}
{% endraw %}
