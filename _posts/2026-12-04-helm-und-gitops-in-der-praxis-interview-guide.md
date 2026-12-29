---
title: "Helm & GitOps in der Praxis: Charts, Values, Rollbacks & Interview-Spickzettel"
date: 2026-12-04 10:00:00 +0100
categories: [DevOps, Kubernetes & OpenShift]
tags: [helm, gitops, argocd, kubernetes, openshift, devops, interview-prep]
---
{% raw %}

In nahezu jedem Kubernetes- und OpenShift-Projekt sind **Helm** und **GitOps** die zentralen Werkzeuge, um Anwendungen reproduzierbar, versioniert und umgebungsabhängig (`dev`, `stage`, `prod`) bereitzustellen. Dieser Artikel fasst Struktur, wichtige Befehle, typische Fehlerbilder und Interview-Antworten kompakt zusammen.

---

## 1. Anatomie eines Helm Charts

Ein Helm Chart bündelt Kubernetes- oder OpenShift-Manifeste als parametrisierbares Paket.

```text
my-app-chart/
├── Chart.yaml          # Metadaten: Name, Version (Chart), appVersion (Container-Image)
├── values.yaml         # Standard-Konfigurationswerte
├── values-dev.yaml     # Umgebungsspezifische Overrides (Dev)
├── values-prod.yaml    # Umgebungsspezifische Overrides (Prod)
├── charts/             # Abhängigkeiten (Subcharts)
└── templates/          # Go-Templates für Kubernetes/OpenShift-Ressourcen
    ├── _helpers.tpl    # Wiederverwendbare Template-Snippets (Labels, Namen)
    ├── deployment.yaml
    ├── service.yaml
    ├── route.yaml      # Optional für OpenShift
    └── hpa.yaml
```

> **Wichtiger Unterschied:** `version` in der `Chart.yaml` beschreibt die Version des **Helm Charts** (SemVer), während `appVersion` die Version der **ausgelieferten Anwendung** angibt.
{: .prompt-info }

---

## 2. Die wichtigsten Helm-Befehle für Alltag & Debugging

Bevor Änderungen produktiv ausgerollt werden, wird ein Chart lokal gerendert und gegen den Cluster geprüft:

```bash
# 1. Syntax und Best Practices des Charts prüfen
helm lint ./my-app-chart -f values-prod.yaml

# 2. Manifeste lokal rendern (ohne Cluster-Zugriff) zur Prüfung
helm template my-app ./my-app-chart -f values-prod.yaml

# 3. Dry-Run gegen die Cluster-API (prüft Schema & Validierung)
helm upgrade --install my-app ./my-app-chart \
  -n my-namespace \
  -f values-prod.yaml \
  --dry-run --debug

# 4. Sauberes Rollout mit automatischem Rollback bei Fehlern
helm upgrade --install my-app ./my-app-chart \
  -n my-namespace \
  -f values-prod.yaml \
  --atomic --timeout 5m

# 5. Release-Historie prüfen und auf vorherige Revision zurückrollen
helm history my-app -n my-namespace
helm rollback my-app 2 -n my-namespace
```

> **Praxis-Tipp (`--atomic`):** Mit `--atomic` rollt Helm ein fehlgeschlagenes Upgrade automatisch auf die letzte funktionierende Revision zurück, falls Pods innerhalb von `--timeout` nicht `Ready` werden.
{: .prompt-tip }

---

## 3. GitOps: Prinzipien & Workflow (CI vs. CD)

Beim GitOps-Ansatz (z. B. mit **Argo CD** oder **Flux**) ist **Git die einzige Single Source of Truth** für den gewünschten Zielzustand (`Desired State`) von Infrastruktur und Anwendungen.

### Die 4 Kernprinzipien von GitOps
1. **Deklarativ:** Der gesamte Systemzustand wird deklarativ beschrieben (Helm Charts, Kustomize, YAML).
2. **Versioniert & unveränderlich:** Jede Änderung läuft über Git-Commits/Pull Requests (Audit-Trail & einfaches `git revert`).
3. **Automatisch angewendet (Pull-Modell):** Ein Operator im Cluster (z. B. Argo CD) zieht Änderungen aus Git, statt dass die CI-Pipeline Cluster-Admin-Rechte benötigt.
4. **Kontinuierlicher Abgleich (Reconciliation):** Der Operator erkennt *Configuration Drift* (manuelle Änderungen am Cluster) und stellt den Git-Zustand wieder her (Self-Healing).

### Trennung von CI-Repository und GitOps-Config-Repository

| Schritt | Zuständigkeit | Ablauf |
| :--- | :--- | :--- |
| **1. Continuous Integration (CI)** | App-Repo (GitLab CI / GitHub Actions) | Code bauen, Tests ausführen, Container-Image bauen & signieren, Push in Registry (z. B. **Harbor**). |
| **2. Config-Update** | GitOps-Repo (`env/prod/values.yaml`) | CI aktualisiert nur den neuen Image-Tag per Commit/PR im GitOps-Repository. |
| **3. Continuous Delivery (CD)** | Argo CD / Flux im Cluster | Erkennt neuen Commit im GitOps-Repo (`OutOfSync`), rendert Helm Chart und synchronisiert den Cluster (`Synced`). |

> **Security-Vorteil (besonders im Public Sector):** Die CI-Pipeline benötigt **keine** direkten Schreibrechte (`kubeconfig` / Token) auf dem Produktiv-Cluster. Alle Änderungen am Cluster sind über Git-Historie und Merge-Request-Approvals revisionssicher nachvollziehbar.
{: .prompt-info }

---

## 4. Typische Fehlerbilder & Troubleshooting

| Symptom | Typische Ursache | Diagnose | Lösung |
| :--- | :--- | :--- | :--- |
| **`Error: UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress`** | Vorheriges `helm upgrade` wurde abgebrochen (z. B. Timeout/CI-Abbruch); Release-Secret steckt auf `pending-upgrade` | `helm history <release> -n <ns>` | Letzte stabile Revision gezielt zurückrollen: `helm rollback <release> <rev> -n <ns>`. |
| **Helm-Upgrade zeigt „erfolgreich“, aber Pods starten nicht neu** | Nur eine `ConfigMap` oder ein `Secret` wurde geändert, das Deployment-Template selbst blieb unverändert | `kubectl describe deploy <name>` | Checksum-Annotation im Pod-Template hinterlegen: `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . \| sha256sum }}`. |
| **Argo CD bleibt dauerhaft auf `OutOfSync`** | Cluster-Controller verändert Felder automatisch (z. B. HPA `replicas`, Mutating Webhooks, OpenShift Route-Felder) | Diff in Argo CD UI/CLI (`argocd app diff <app>`) prüfen | Dynamische Felder in `values.yaml` weglassen oder `ignoreDifferences` im Argo CD `Application`-Manifest definieren. |
| **Chart schlägt auf OpenShift fehl, läuft aber auf K8s** | Hardcodierte `runAsUser` / `fsGroup` kollidieren mit OpenShift SCCs | `oc describe rs <replicaset>` | `securityContext`-UIDs in `values.yaml` auf `null` setzen, damit OpenShift dynamische Projekt-UIDs zuweisen kann. |

---

## 5. Secrets-Management in GitOps

Klartext-Passwörter gehören **niemals** in ein Git-Repository. Gängige Muster in der Praxis:

* **External Secrets Operator (ESO):** Synchronisiert Secrets aus einem zentralen Vault (z. B. HashiCorp Vault, CyberArk, AWS Secrets Manager) in reguläre Kubernetes-`Secrets`.
* **Sealed Secrets (Bitnami):** Verschlüsselt Secrets lokal mit einem Public Key zu `SealedSecret`-Ressourcen, die sicher in Git gespeichert und nur vom Controller im Cluster entschlüsselt werden können.
* **SOPS (Mozilla) + Age/GPG:** Verschlüsselt gezielt nur die Werte in `secrets.enc.yaml`, während die YAML-Struktur für Git-Diffs lesbar bleibt.

---

## 6. 60-Sekunden-Interview-Antwort

> **Frage:** *„Wie gestalten Sie den Deployment-Prozess mit Helm und GitOps über mehrere Umgebungen hinweg?“*
>
> **Antwort-Leitfaden:**
> 1. **Ein Chart, mehrere Values:** Wir nutzen ein gemeinsames, versioniertes Helm Chart und steuern Umgebungsspezifisches (`replicas`, `resources`, `routes`, `secrets`) sauber über getrennte `values-<env>.yaml`-Dateien.
> 2. **Saubere Trennung von CI und CD:** Die CI-Pipeline baut, scannt (z. B. in Harbor) und pusht das Image und aktualisiert lediglich den Image-Tag im GitOps-Repository – ohne direkten Cluster-Zugriff.
> 3. **Auditierbarkeit & Rollbacks:** Ein GitOps-Controller wie Argo CD hält den Cluster synchron, erkennt Drift automatisch und ermöglicht bei Problemen ein sofortiges, nachvollziehbares Rollback über `git revert` oder `helm rollback`.
{: .prompt-tip }
{% endraw %}
