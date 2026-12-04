---
title: "DevOps Interview Questions & Antworten: Der Komplett-Check"
date: 2026-12-03 13:00:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [devops, interview, kubernetes, docker, terraform, ansible, cicd, monitoring]
mermaid: true
---

> **TL;DR:** Dieser Bonus-Artikel bündelt die wichtigsten **Interview- und Szenario-Fragen** aus allen 10 Teilen unserer DevOps-Serie – von Linux, Git und Docker über CI/CD, Kubernetes und Terraform bis hin zu Ansible und Prometheus/Grafana. Ideal zum aktiven Wiederholen vor technischen Interviews.

## 1. DevOps Kultur, Linux & Git (Teil 1 & 2)

### Frage 1: Was unterscheidet Continuous Delivery von Continuous Deployment?
* **Antwort:** Bei **Continuous Delivery** wird jede Code-Änderung automatisch gebaut, getestet und als releasefähiges Artefakt bereitgestellt – der finale Rollout in Produktion erfolgt jedoch nach manueller Freigabe (*Approval*). Bei **Continuous Deployment** entfällt diese manuelle Hürde: Jeder erfolgreiche Pipeline-Lauf geht vollautomatisch live.

### Frage 2: Ein Webserver auf Linux reagiert nicht, obwohl der Dienst läuft. Wie gehst du strukturiert vor?
* **Antwort:**
  1. **Prozess & Logs prüfen:** `systemctl status <dienst>` und `journalctl -u <dienst> -n 50` auf Anwendungsfehler untersuchen.
  2. **Ports & Netzwerk prüfen:** Mit `ss -tulnp` kontrollieren, ob der Prozess auf dem erwarteten Port und Interface (`0.0.0.0` statt nur `127.0.0.1`) lauscht.
  3. **Ressourcen prüfen:** Mit `df -h` (volle Festplatte), `free -m` (RAM/OOM-Killer) und `top`/`htop` (CPU/Load) Engpässe ausschließen.
  4. **Firewall / Security Group:** `ufw status` / `iptables` bzw. Cloud-Firewall prüfen.

### Frage 3: Wann nutzt du `git merge` und wann `git rebase`?
* **Antwort:** `git merge` erhält die vollständige Historie exakt so, wie sie stattgefunden hat, und erzeugt einen Merge-Commit – ideal beim Zusammenführen von Feature-Branches in `main`. `git rebase` schreibt die eigenen Commits sauber auf die aktuelle Spitze eines Ziel-Branches um und sorgt für eine lineare Historie auf lokalen Feature-Branches. **Goldene Regel:** Niemals bereits geteilte Branches wie `main` rebasen.

---

## 2. Container & Docker (Teil 3 & 4)

### Frage 4: Wie reduzierst du die Größe und Angriffsfläche eines Docker-Images in der Praxis?
* **Antwort:**
  * **Multi-Stage Builds** nutzen, damit Compiler, SDKs und Build-Tools nicht im finalen Runtime-Image landen.
  * Schlanke Basis-Images wie `alpine` oder `distroless` verwenden.
  * Eine `.dockerignore`-Datei pflegen (`.git`, `node_modules`, Logs ausschließen).
  * Den Container als **Non-Root-User** (`USER appuser`) ausführen und Layer durch sinnvolles Zusammenfassen von `RUN`-Befehlen minimieren.

### Frage 5: Was passiert mit Daten in einem Docker-Container, wenn dieser neu gestartet oder neu erstellt wird?
* **Antwort:** Ein einfacher Neustart (`docker restart`) erhält das beschreibbare Container-Layer. Sobald der Container jedoch entfernt und aus einem neuen Image neu erzeugt wird (`docker rm` / `docker compose up -d`), gehen alle Daten im Container-Layer verloren. Persistente Daten gehören daher immer in **Named Volumes** oder **Bind Mounts**.

---

## 3. CI/CD & Automatisierung (Teil 5)

### Frage 6: Wie schützt du Secrets in einer GitHub-Actions-Pipeline?
* **Antwort:** Zugangsdaten werden niemals im Code oder Dockerfile hinterlegt, sondern als **GitHub Encrypted Secrets** (oder noch besser: kurzlebige Tokens über **OIDC** direkt mit AWS IAM). In Workflows werden Secrets nicht in Logs ausgegeben (`echo`), und Deployment-Jobs werden über **GitHub Environments** mit Schutzregeln (z. B. `Required reviewers` für `prod`) abgesichert.

---

## 4. Kubernetes (Teil 6 & 7)

### Frage 7: Ein Pod steckt im Status `CrashLoopBackOff` oder `ImagePullBackOff`. Was ist der Unterschied und wie debuggst du?
* **Antwort:**
  * **`ImagePullBackOff`:** Kubernetes kann das Container-Image nicht herunterladen (Tippfehler im Image-Namen/Tag, private Registry ohne `imagePullSecret` oder Netzwerkproblem). Diagnose: `kubectl describe pod <name>` unter *Events*.
  * **`CrashLoopBackOff`:** Das Image wurde geladen und gestartet, aber der Container stürzt immer wieder ab. Ursache sind meist fehlende Umgebungsvariablen/Secrets, falsche Startbefehle oder ein fehlgeschlagener Health-Check (`livenessProbe`). Diagnose: `kubectl logs <name> --previous`.

### Frage 8: Wann nutzt du einen `Service` (z. B. `ClusterIP` / `LoadBalancer`) und wann einen `Ingress`?
* **Antwort:** Ein **Service** arbeitet auf Layer 4 (TCP/UDP) und gibt einer dynamischen Menge von Pods eine stabile interne IP und DNS-Adresse (`ClusterIP`). Ein **Ingress** arbeitet auf Layer 7 (HTTP/HTTPS) und bündelt den externen Traffic für viele Services über Host- und Pfad-Regeln (`api.example.com/v1`) inklusive zentraler TLS-Terminierung – so spart man sich für jeden Dienst einen eigenen teuren Cloud-Load-Balancer.

### Frage 9: Warum reicht Base64-Kodierung in Kubernetes `Secrets` allein nicht als Sicherheitsmaßnahme aus?
* **Antwort:** Base64 ist lediglich eine Kodierung und keine Verschlüsselung – jeder mit Lesezugriff auf das Secret kann den Wert sofort dekodieren. In Produktion kombiniert man daher **RBAC** (strenge Leserechte), **Encryption at Rest** für `etcd` und idealerweise externe Secret-Stores (z. B. AWS Secrets Manager mit dem *External Secrets Operator*).

---

## 5. Infrastructure as Code & Configuration Management (Teil 8 & 9)

### Frage 10: Warum nutzt man in Teams ein Remote Backend mit State Locking für Terraform?
* **Antwort:** Die Datei `terraform.tfstate` bildet ab, welche Cloud-Ressourcen zu welchem Code-Block gehören, und enthält oft sensible Werte. Ein **Remote Backend** (z. B. AWS S3 mit Verschlüsselung) stellt sicher, dass alle Teammitglieder und CI-Pipelines denselben aktuellen Stand nutzen. **State Locking** verhindert gleichzeitige `terraform apply`-Läufe, die den State sonst korrumpieren würden.

### Frage 11: Was bedeutet „Idempotenz“ in Ansible und warum ist sie wichtig?
* **Antwort:** Idempotenz bedeutet, dass ein Playbook beliebig oft hintereinander ausgeführt werden kann und das Zielsystem immer in denselben definierten Soll-Zustand bringt – ohne doppelte Einträge anzulegen oder bereits laufende Dienste unnötig neu zu starten. Erst dadurch lassen sich Playbooks gefahrlos regelmäßig zur Drift-Behebung ausführen.

---

## 6. Monitoring & Observability (Teil 10)

### Frage 12: Was ist der Unterschied zwischen Monitoring und Observability – und wofür stehen die „Four Golden Signals“?
* **Antwort:** **Monitoring** überwacht bekannte Schwellenwerte und schlägt Alarm, wenn etwas ausfällt (*„Ist das System gesund?“*). **Observability** ermöglicht es, anhand von **Metrics, Logs und Traces** auch unbekannte Fehlerursachen im Systeminneren zu ergründen (*„Warum verhält sich das System gerade so?“*).
* Die **Four Golden Signals** (nach Google SRE) sind:
  1. **Latency:** Wie lange dauert eine Anfrage (insbesondere bei Fehlern)?
  2. **Traffic:** Wie viel Last (Requests/s) liegt auf dem System?
  3. **Errors:** Wie hoch ist die Rate fehlgeschlagener Requests (z. B. HTTP 5xx)?
  4. **Saturation:** Wie stark sind kritische Ressourcen (CPU, RAM, I/O, Queue-Länge) ausgelastet?

---

## Schnell-Checkliste vor dem Interview

```mermaid
flowchart LR
    A["1. Architektur erklären<br/>(Warum dieses Tool?)"] --> B["2. Praxisbeispiel nennen<br/>(Konkreter Workflow / YAML)"]
    B --> C["3. Troubleshooting zeigen<br/>(Logs, Events, Metrics)"]
    C --> D["4. Security & Best Practices<br/>(Least Privilege, State, Secrets)"]
```

**Tipp für das Gespräch:** Beantworte technische Fragen möglichst immer nach diesem 4-Schritt-Muster (*Zweck $\rightarrow$ Praxisbeispiel $\rightarrow$ Debugging $\rightarrow$ Best Practice*). Damit zeigst du nicht nur auswendig gelernte Befehle, sondern echtes Produktionsverständnis.