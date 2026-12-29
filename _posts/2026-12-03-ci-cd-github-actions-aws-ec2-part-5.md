---
title: "CI/CD & Automatisierung: CI, GitHub Actions, AWS EC2 & CD"
date: 2026-12-03 10:15:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [cicd, github-actions, aws-ec2, docker, automation, devops]
mermaid: true
---
{% raw %}

> **TL;DR:** **Continuous Integration (CI)** prüft Code-Änderungen automatisch durch Build, Linting und Tests bei jedem Push oder Pull Request. **Continuous Deployment / Delivery (CD)** rollt geprüfte Artefakte oder Container automatisiert auf Zielsysteme wie eine **AWS EC2**-Instanz aus.

---

## 1. CI vs. CD im Überblick

```mermaid
flowchart LR
    PUSH["git push / PR"] --> GHA["GitHub Actions<br/>(CI: Lint, Test, Build)"]
    GHA -->|"Image taggen & pushen"| REG["Container Registry<br/>(z. B. Docker Hub)"]
    REG -->|"SSH / Deployment"| EC2["AWS EC2 Instanz<br/>(CD: Pull & Container starten)"]
```

| Konzept | Kernaufgabe | Typische Schritte |
| :--- | :--- | :--- |
| **Continuous Integration (CI)** | Code frühzeitig und wiederholbar auf Fehler prüfen. | Dependencies installieren, Linting, Unit-/Integrationstests, Docker-Image bauen. |
| **Continuous Delivery** | Artefakte sind jederzeit releasefähig; Freigabe erfolgt ggf. manuell. | Versioniertes Image/Paket bereitstellen und Smoke-Tests ausführen. |
| **Continuous Deployment** | Jede erfolgreiche Änderung geht vollautomatisch live. | Automatisches Update des Containers/Dienstes auf dem Zielserver. |

---

## 2. GitHub Actions Grundlagen

GitHub Actions führt Workflows ereignisgesteuert (z. B. bei `push` oder `pull_request`) in virtuellen Runnern aus. Workflow-Dateien liegen im Repository unter:

`.github/workflows/<workflow-name>.yml`

### Kernbegriffe
* **Workflow:** Gesamter automatisierter Ablauf (definiert in einer YAML-Datei).
* **Event (`on:`):** Auslöser wie `push`, `pull_request` oder `workflow_dispatch` (manueller Start).
* **Job:** Gruppe von Schritten (`steps`), die auf demselben Runner (z. B. `ubuntu-latest`) laufen. Jobs laufen standardmäßig parallel, lassen sich mit `needs:` aber sequenziell verketten.
* **Step:** Einzelner Befehl (`run:`) oder wiederverwendbare Action (`uses:`).

### Beispiel: CI-Workflow für Node.js + Docker Build

```yaml
name: CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  test-and-build:
    runs-on: ubuntu-latest

    steps:
      - name: Repository auschecken
        uses: actions/checkout@v4

      - name: Node.js einrichten
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Abhängigkeiten installieren & Tests ausführen
        run: |
          npm ci
          npm test

      - name: Docker Image testweise bauen
        run: docker build -t app-ci-check .
```

---

## 3. AWS EC2 als Deployment-Ziel (CD)

Eine **AWS EC2-Instanz** ist ein virtueller Linux-Server in der AWS-Cloud. Für automatisierte Deployments aus GitHub Actions braucht es drei Grundlagen:

1. **Netzwerk & Security Group:**
   * **Port 22 (SSH):** Nur für deinen Admin-IP-Bereich (und ggf. Runner/Bastion) freischalten.
   * **App-Port (z. B. `80`, `443` oder `3000`):** Für eingehenden HTTP/HTTPS-Traffic öffnen.
2. **SSH-Schlüsselpaar (`.pem`):**
   * Wird beim Erstellen der EC2-Instanz generiert und erlaubt den Login als `ubuntu` (bei Ubuntu AMI) oder `ec2-user` (bei Amazon Linux).
3. **Runtime auf der Instanz:**
   * Auf der EC2-Instanz sind z. B. Docker und Docker Compose installiert, damit ein neues Image gepullt und der Container neu gestartet werden kann.

### Typischer CD-Ablauf auf EC2 (per SSH)

```bash
# Auf der EC2-Instanz (oder per SSH aus GitHub Actions ausgeführt)
docker login -u "$DOCKERHUB_USERNAME" -p "$DOCKERHUB_TOKEN"
docker pull "$DOCKERHUB_USERNAME/meine-app:latest"
docker compose up -d --pull always
docker image prune -f
```

---

## 4. Secrets & Sicherheit in GitHub Actions

Zugangsdaten (wie `EC2_HOST`, `EC2_SSH_KEY`, `DOCKERHUB_TOKEN`) gehören **niemals** in die `.yml`-Datei im Repository, sondern in **GitHub Secrets** (`Settings -> Secrets and variables -> Actions`).

* Zugriff im Workflow erfolgt über `${{ secrets.DEIN_SECRET }}`.
* Niemals Secrets mit `echo` oder Debug-Flags im Workflow-Log ausgeben.
* Für EC2-Deployments nach Möglichkeit einen eigenen Deploy-Key anlegen und mit minimalen Rechten nutzen.

---

## 5. Typische Stolperfallen & Debugging

* **YAML-Einrückung fehlerhaft (`Invalid workflow file`):**
  YAML reagiert empfindlich auf falsche Einrückungen oder Tabulatoren. Immer Leerzeichen verwenden und auf konsistente Einrückung achten.
* **SSH-Verbindung zur EC2-Instanz schlägt fehl (`Permission denied (publickey)` oder Timeout):**
  * *Timeout:* Port `22` ist in der EC2-Security Group blockiert oder die Public IP der Instanz hat sich nach einem Stop/Start geändert.
  * *Publickey:* Der private Key in `${{ secrets.EC2_SSH_KEY }}` passt nicht zum hinterlegten Key der Instanz oder der Benutzername (`ubuntu` vs. `ec2-user`) stimmt nicht.
* **Container auf EC2 läuft nach Deployment noch mit altem Code:**
  Ohne `--pull` oder neues Tag nutzt Docker ggf. ein bereits lokal vorhandenes Image. Immer ein frisches Image pullen (`docker pull ...` / `docker compose pull`) und den Container neu erstellen.

---

**Vorheriger Teil:** *Teil 4 – Docker vertieft: Volumes, Networking, Registry & Zusammenspiel*

**Weiter zu Teil 6:** *Kubernetes Grundlagen & Cluster-Architektur*
{% endraw %}
