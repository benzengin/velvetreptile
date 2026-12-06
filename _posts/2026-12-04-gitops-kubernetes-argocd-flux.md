---
title: "GitOps: Deklaratives Continuous Delivery mit Kubernetes, ArgoCD & Flux"
date: 2026-12-04 11:50:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [gitops, kubernetes, k8s, argocd, flux, cicd, continuous-delivery, devops]
mermaid: true
---

> **TL;DR:** **GitOps** nutzt ein Git-Repository als einzige Quelle der Wahrheit (*Single Source of Truth*) für den gewünschten Zustand von Anwendungen und Infrastruktur. Statt dass eine CI-Pipeline direkt mit `kubectl` oder Cloud-Credentials in den Cluster schreibt, zieht ein **GitOps-Operator** im Cluster (wie **ArgoCD** oder **Flux**) Änderungen selbstständig aus Git und gleicht Ist- und Soll-Zustand kontinuierlich ab.

## 1. Was ist GitOps und warum löst es klassische CD-Probleme?

Bei einem klassischen **Push-basierten CD-Ansatz** baut die CI-Pipeline ein Artefakt und schiebt Änderungen direkt über `kubectl apply` oder SSH/API-Zugangsdaten in den Zielcluster. Das bringt in der Praxis oft Reibungspunkte mit sich:

* **Verteilte Zugangsdaten:** CI-Runner benötigen Cluster- oder Cloud-Admin-Rechte (erhöhte Angriffsfläche).
* **Configuration Drift:** Manuelle Hotfixes mit `kubectl edit` oder `kubectl scale` laufen unbemerkt aus dem Ruder und weichen vom Git-Stand ab.
* **Schwierige Nachvollziehbarkeit:** Wenn etwas schiefgeht, ist nicht immer sofort klar, welcher Commit welchen exakten Cluster-Zustand erzeugt hat.

**GitOps** kehrt die Richtung beim Deployment um (**Pull-basiertes Reconciliation-Modell**): Ein Agent läuft *innerhalb* des Clusters, beobachtet das Git-Repository und sorgt dafür, dass der Cluster-Zustand mit dem deklarierten Zustand in Git übereinstimmt.

```mermaid
flowchart LR
    DEV["Entwickler / PR"] -->|"1. Code & Manifeste pushen"| GIT["Git-Repository<br/>(Single Source of Truth)"]
    GIT -->|"2. Push triggert CI"| CI["CI Pipeline<br/>(Test, Build, Scan, Image Tag)"]
    CI -->|"3. Image pushen"| REG["Container Registry"]
    CI -->|"4. Image-Tag in Manifest-Repo aktualisieren"| GIT
    OP["GitOps Controller im Cluster<br/>(ArgoCD / Flux)"] -->|"5. Pull & Diff (Sync)"| GIT
    OP <-->|"6. Ist-/Soll-Abgleich (Reconcile)"| K8S["Kubernetes Cluster"]
```

## 2. Die vier Grundprinzipien von GitOps

1. **Deklarativ beschrieben (*Declaratively Described*):** Der gesamte gewünschte Zustand (Deployments, Services, Ingress, ConfigMaps, Netzwerk- oder Policy-Regeln) liegt als deklarative Definition (z. B. Kubernetes-YAML, Kustomize, Helm) in Git.
2. **Versioniert & unveränderlich in Git (*Versioned and Immutable*):** Jede Änderung ist ein Git-Commit mit Autor, Zeitstempel, Review-Historie und sofortiger Rollback-Möglichkeit (`git revert`).
3. **Automatisch gezogen (*Pulled Automatically*):** Software-Agenten im Zielsystem holen Approved-Änderungen eigenständig aus Git – der Cluster braucht keine eingehenden Ports von außen und die CI-Pipeline keine direkten Cluster-Schreibrechte.
4. **Kontinuierlich abgeglichen (*Continuously Reconciled*):** Controller prüfen laufend, ob der reale Zustand im Cluster vom Soll-Zustand in Git abweicht (*OutOfSync* / *Drift*), melden Abweichungen und stellen je nach Konfiguration den gewünschten Zustand wieder her (*Self-Healing*).

## 3. Repository-Struktur: App-Code vs. Config/Manifeste

In der Praxis trennt man häufig **Application-Repositories** (Quellcode, `Dockerfile`, Tests) von **GitOps-Config-/Manifest-Repositories** (Kubernetes-Manifeste, Helm-Values, Kustomize-Overlays) oder nutzt zumindest klare Verzeichnisse für Umgebungen:

```text
gitops-repo/
├── apps/
│   └── orders-api/
│       ├── base/
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   └── kustomization.yaml
│       └── overlays/
│           ├── staging/
│           │   ├── kustomization.yaml
│           │   └── patch-replicas.yaml
│           └── prod/
│               ├── kustomization.yaml
│               └── patch-replicas.yaml
└── infrastructure/
    └── controllers/
        ├── ingress-nginx/
        └── cert-manager/
```

**Warum diese Trennung hilft:**
* Ein neuer Application-Commit löst CI aus (Tests, Build, Image-Push) und aktualisiert am Ende nur den Image-Tag im Manifest-Repo – ohne dass jeder Code-Commit direkt die Cluster-Konfiguration vermischt.
* Für **Rollbacks** reicht ein `git revert` im GitOps-Repo: Der Controller erkennt den vorherigen Commit und rollt den Zustand sauber zurück.

## 4. ArgoCD vs. Flux im Überblick

Beide Werkzeuge setzen das GitOps-Prinzip auf Kubernetes um, unterscheiden sich aber in Bedienung, Architektur und Fokus:

| Merkmal | ArgoCD | Flux |
| :--- | :--- | :--- |
| **Bedienung & Oberfläche** | Sehr starke Web-UI mit visuellem Ressourcenbaum, Diff-Ansicht und manuellem/automatischem Sync. | Primär CLI- und Git-getrieben (*CRD-zentriert*), fügt sich nahtlos in klassische Git-Workflows ein. |
| **Architektur** | Zentrale Komponenten (API Server, Repo Server, Application Controller) plus optional ApplicationSets. | Modular aus spezialisierten Controllern aufgebaut (`source-controller`, `kustomize-controller`, `helm-controller`). |
| **Typische Stärke** | Übersichtliche Visualisierung komplexer Apps, Multi-Cluster-Übersicht und schnelle Team-Adoption. | Enge native Integration mit Kubernetes-CRDs und automatisierte Image-Update-Automation über Git-Commits. |

### Beispiel: ArgoCD `Application`-Manifest

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-api-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example-org/gitops-repo.git
    targetRevision: main
    path: apps/orders-api/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: orders-prod
  syncPolicy:
    automated:
      prune: true      # Löscht Ressourcen im Cluster, die aus Git entfernt wurden
      selfHeal: true   # Korrigiert manuelle Änderungen im Cluster automatisch zurück auf Git-Stand
    syncOptions:
      - CreateNamespace=true
```

## 5. Typische Stolperfallen & Best Practices

* **Vorsicht mit `selfHeal: true` und `prune: true` am Anfang:**
  `selfHeal` überschreibt manuelle Änderungen im Cluster sofort mit dem Git-Stand – das ist super gegen Drift, kann aber bei Debug-Sessions überraschen, wenn man temporär etwas direkt am Live-Objekt testet. `prune: true` löscht Ressourcen, sobald ein YAML aus Git verschwindet; bei Datenbanken oder kritischen Stateful-Ressourcen sollte man genau prüfen, wo man automatisches Pruning aktiviert.
* **Secrets gehören nicht unverschlüsselt ins Git-Repository:**
  Auch wenn Manifeste in Git liegen, dürfen Passwörter, API-Tokens oder TLS-Keys dort nicht im Klartext stehen. Bewährte Muster sind **SealedSecrets** (Bitnami), **SOPS** (z. B. mit AWS KMS / PGP) oder **External Secrets Operator** (synchronisiert Secrets zur Laufzeit aus AWS Secrets Manager / Vault in Kubernetes-Secrets).
* **Kein `:latest`-Tag in produktiven GitOps-Manifesten:**
  Wenn im Manifest `image: app:latest` steht, merkt der GitOps-Controller nicht zwingend, dass ein neues Image gepusht wurde, und Rollbacks sind nicht reproduzierbar. Stattdessen immutable Tags (wie Git-SHA oder SemVer `v1.4.2`) verwenden.
* **CI-Schleifen vermeiden:**
  Wenn ein Bot-Commit im GitOps-Repo wieder eine Pipeline triggert, die erneut committet, entstehen Endlosschleifen. Commit-Nachrichten klar kennzeichnen (z. B. `chore(prod): update orders-api image to sha-9f8e7d6`) und Workflow-Filter sauber setzen.

## 6. Typische Interview-Fragen zu GitOps

* **Wie unterscheidet sich GitOps von klassischem CI/CD?**
  CI baut, testet und verpackt Artefakte und aktualisiert ggf. den gewünschten Zustand in Git; GitOps übernimmt das *kontinuierliche Ausrollen und Abgleichen* des Cluster-Zustands pull-basiert aus Git heraus.
* **Was bedeutet Configuration Drift und wie erkennt bzw. behebt GitOps ihn?**
  Drift entsteht, wenn der reale Zustand im Cluster vom deklarierten Zustand in Git abweicht (z. B. durch manuelle `kubectl`-Eingriffe). Der GitOps-Controller erkennt die Abweichung beim Reconcile-Loop (`OutOfSync`) und stellt bei aktiviertem `selfHeal` den Git-Zustand wieder her.
* **Warum sind Git-Reverts bei GitOps so wertvoll?**
  Weil der gesamte Cluster-Zustand in Git versioniert ist, lässt sich ein fehlerhaftes Deployment durch das Zurücknehmen des entsprechenden Commits nachvollziehbar, auditierbar und reproduzierbar rückgängig machen.

**Verwandte Artikel:** *Teil 5 – CI/CD & Automatisierung*, *Teil 6 & 7 – Kubernetes*, sowie *Bonus – DevOps Interview Questions & Antworten*.