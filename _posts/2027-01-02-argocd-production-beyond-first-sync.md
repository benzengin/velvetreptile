---
title: "Argo CD in Production: What Comes After the First Sync"
date: 2027-01-02 09:00:00 +0100
categories: [Tech, GitOps, Kubernetes]
tags: [argocd, gitops, kubernetes, cicd, devops]
toc: true
---
{% raw %}
The first Argo CD sync is easy. The hard part is what comes after: drift, sync waves, health checks, RBAC, and multi-cluster management.

This guide covers the production concerns that the tutorials skip.

---

## 1. App-of-Apps: Managing Many Applications

A single Argo CD Application is simple. Ten applications are manageable. A hundred applications need a pattern.

**App-of-Apps** means one root Application that points to a directory of Application manifests:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
spec:
  project: default
  source:
    repoURL: https://github.com/example/gitops
    path: apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
```

The `apps/` directory contains Application manifests for each service. Argo CD syncs the root, which syncs the children.

**Takeaway:** App-of-Apps is the standard pattern for scaling Argo CD.

---

## 2. Sync Waves: Ordering Deployments

Not everything can deploy at once. CRDs must exist before custom resources. Namespaces before workloads.

Use sync waves:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
```

Lower numbers deploy first. Negative waves run before the default (0).

**Takeaway:** Sync waves give you ordering without a separate orchestration layer.

---

## 3. Health Checks: Knowing When a Sync Is Done

Argo CD has built-in health checks for standard resources. For custom resources, you can define custom health checks:

```yaml
data:
  resource.customizations: |
    mygroup.io/MyResource:
      health.lua: |
        hs = {}
        if obj.status ~= nil and obj.status.ready == true then
          hs.status = "Healthy"
        else
          hs.status = "Progressing"
        end
        return hs
```

**Takeaway:** Health checks are how Argo CD knows a deployment is complete – not just applied.

---

## 4. Drift Detection and Self-Heal

Argo CD detects drift between Git and the cluster. You can configure:

- **Manual sync** – Argo CD shows OutOfSync, you sync manually
- **Auto-sync** – Argo CD syncs automatically
- **Self-heal** – Argo CD reverts manual changes automatically

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Takeaway:** Self-heal is powerful – but make sure it does not fight with other controllers.

---

## 5. Argo CD RBAC

Argo CD has its own RBAC system, separate from Kubernetes RBAC.

```yaml
policy.csv: |
  p, role:developer, applications, get, */*, allow
  p, role:developer, applications, sync, */*, allow
  g, alice, role:developer
```

Roles define what actions are allowed on which applications.

**Takeaway:** Argo CD RBAC is separate from Kubernetes RBAC. Configure both.

---

## 6. Multi-Cluster Management

Argo CD can manage multiple clusters. Each cluster is registered as a secret:

```bash
argocd cluster add my-cluster
```

Applications can target any registered cluster:

```yaml
destination:
  server: https://my-cluster.example.com
  namespace: my-namespace
```

**Takeaway:** Multi-cluster Argo CD is powerful – but plan your cluster registration and RBAC early.

---

## Final Thoughts

Argo CD in production is not about the first sync. It is about drift, ordering, health, RBAC, and multi-cluster management.

The first sync is a demo. Everything after is engineering.

**What was the hardest part of running Argo CD in production for you?**
{% endraw %}
