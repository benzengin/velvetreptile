---
title: "DevOps Interview Questions & Antworten: Der tiefgehende Komplett-Check"
date: 2026-12-03 13:00:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [devops, interview, kubernetes, docker, terraform, ansible, cicd, monitoring, linux, aws]
mermaid: true
---

> **TL;DR:** Diese erweiterte Sammlung deckt über **25 praxisnahe Interview- und Szenario-Fragen** aus allen 10 Teilen der DevOps-Reihe ab – inklusive Architektur-Entscheidungen, Live-Debugging-Szenarien, Security-Best-Practices und konkreten CLI-/YAML-Snippets.

---

## 1. DevOps Kultur, Linux & Shell Scripting (Teil 1)

### Frage 1: Was unterscheidet Continuous Integration, Continuous Delivery und Continuous Deployment in der Praxis?
* **Antwort:**
  * **Continuous Integration (CI):** Entwickler führen Code häufig (mehrmals täglich) in den Haupt-Branch zusammen. Jeder Push triggert automatisierte Builds, Linting, Security-Scans und Unit-/Integrationstests.
  * **Continuous Delivery:** Baut auf CI auf und stellt sicher, dass der Code jederzeit in einem deploybaren Zustand ist (z. B. als getestetes Container-Image in einer Registry). Der produktive Rollout erfordert jedoch noch eine bewusste manuelle Freigabe (*Manual Approval* / Business-Entscheidung).
  * **Continuous Deployment:** Geht einen Schritt weiter: Jede Änderung, die alle automatisierten Quality Gates passiert, wird ohne manuellen Eingriff direkt in Produktion ausgerollt.

### Frage 2: Ein Linux-Produktionsserver meldet `No space left on device`, aber `df -h` zeigt noch 35 % freien Speicherplatz. Was ist passiert?
* **Antwort:** Es gibt zwei klassische Ursachen:
  1. **Inodes sind erschöpft:** Millionen winziger Dateien (z. B. Session-Dateien oder unbereinigte Caches) haben alle verfügbaren Inodes belegt. Prüfung mit `df -i`.
  2. **Gelöschte, aber noch geöffnete Dateien:** Ein Prozess (z. B. ein Webserver oder Java-Prozess) hält noch einen offenen File-Descriptor auf eine riesige Logdatei, die bereits mit `rm` gelöscht wurde. Der Speicherplatz wird erst freigegeben, wenn der Prozess neu gestartet oder geleert wird. Prüfung mit `lsof +L1` (listet gelöschte Dateien mit Link-Count 0).

### Frage 3: Ein Webserver auf Linux ist von außen nicht erreichbar, obwohl `systemctl status nginx` `active (running)` anzeigt. Wie gehst du systematisch vor?
* **Antwort:**
  1. **Lokal auf dem Host testen:** `curl -I http://127.0.0.1:80` – antwortet Nginx lokal, liegt das Problem am Netzwerk/Firewall/Binding.
  2. **Listening-Socket prüfen:** `ss -tulnp | grep 80` – lauscht der Dienst nur auf `127.0.0.1:80` statt auf `0.0.0.0:80`?
  3. **Lokale Firewall prüfen:** `sudo ufw status` oder `sudo iptables -L -n -v` kontrollieren.
  4. **Cloud-/Netzwerk-Ebene prüfen:** In AWS z. B. **Security Groups** (stateful), **Network ACLs** (stateless, inkl. Ephemeral Ports), Route Tables und Public IP / Load Balancer Target Group Health Checks prüfen.
  5. **Logs auswerten:** `journalctl -u nginx -n 50` sowie `/var/log/nginx/error.log`.

### Frage 4: Warum setzt man am Anfang produktiver Bash-Skripte `set -euo pipefail`?
* **Antwort:**
  * `-e` (`errexit`): Bricht das Skript sofort ab, sobald ein Befehl einen Exit-Code $\neq 0$ liefert (verhindert Folgefehler).
  * `-u` (`nounset`): Behandelt den Zugriff auf nicht gesetzte Variablen als Fehler statt als leeren String (schützt z. B. vor fatalem `rm -rf /$UNSET_VAR`).
  * `-o pipefail`: Sorgt dafür, dass eine Pipe (`cmd1 | cmd2`) den Fehlercode von `cmd1` zurückgibt, wenn `cmd1` fehlschlägt – nicht nur den Exit-Code des letzten Befehls.

---

## 2. Git, GitHub & Environment Management (Teil 2)

### Frage 5: Wann nutzt du `git merge`, wann `git rebase` und wann `git revert`?
* **Antwort:**
  * **`git merge`:** Bewahrt die exakte zeitliche Historie und erzeugt einen Merge-Commit. Ideal beim Integrieren von Feature-Branches in `main` über Pull Requests.
  * **`git rebase`:** Überträgt lokale Commits auf die aktuelle Spitze eines Ziel-Branches (`git rebase main`) und schafft eine saubere, lineare Historie ohne unnötige Merge-Commits. **Wichtig:** Niemals auf bereits gepushten, gemeinsam genutzten Branches wie `main` anwenden!
  * **`git revert <commit>`:** Erzeugt einen *neuen* Commit, der die Änderungen eines fehlerhaften Commits rückgängig macht, ohne die Git-Historie umzuschreiben – der sichere Weg für Hotfixes auf `main`.

### Frage 6: Ein Entwickler hat versehentlich einen AWS-API-Key committed und auf GitHub gepusht. Reicht ein neuer Commit, der den Key löscht?
* **Antwort:** **Nein, auf keinen Fall.** Der Key bleibt sowohl in der Git-Historie als auch ggf. in GitHub-Caches/Forks sichtbar. Richtige Reihenfolge:
  1. **Sofort rotieren/widerrufen:** Den geleakten Key in AWS IAM unverzüglich deaktivieren und einen neuen erstellen (oberste Priorität!).
  2. **Git-Historie bereinigen:** Den Commit mit `git filter-repo` (oder BFG Repo-Cleaner) komplett aus der Historie entfernen und Force-Push ausführen.
  3. **Prävention einführen:** Pre-Commit-Hooks (`gitleaks` / `trufflehog`) und GitHub Secret Scanning / Push Protection aktivieren.

### Frage 7: Wie trennst du Konfigurationen sauber zwischen `dev`, `staging` und `prod` (12-Factor-App-Prinzip)?
* **Antwort:** Nach dem Prinzip *"Build once, deploy anywhere"* wird exakt **dasselbe** Artefakt (z. B. Docker-Image mit unveränderlichem Tag) durch alle Umgebungen befördert. Unterschiede wie Datenbank-URLs, API-Endpunkte oder Feature-Flags werden ausschließlich über **Umgebungsvariablen**, **ConfigMaps/Secrets** oder **Secret Manager** zur Laufzeit injiziert – niemals über unterschiedliche Code-Branches oder hartcodierte `if (env == "prod")`-Abfragen im Build.

---

## 3. Container & Docker (Teil 3 & 4)

### Frage 8: Was passiert unter der Haube von Linux, wenn Docker einen Container startet?
* **Antwort:** Ein Container ist keine virtuelle Maschine mit eigenem Kernel, sondern ein isolierter Linux-Prozess auf dem Host-Kernel. Docker kombiniert dafür vor allem:
  * **Namespaces:** Isolieren die Sichtbarkeit (z. B. `pid` für Prozesse, `net` für Netzwerkschnittstellen, `mnt` für Dateisysteme, `uts` für Hostnamen).
  * **cgroups (Control Groups):** Begrenzen und messen Ressourcenverbrauch wie CPU, Arbeitsspeicher und I/O, damit ein Container nicht den gesamten Host lahmlegt.
  * **Union File System (OverlayFS):** Schichtet read-only Image-Layer übereinander und legt oben ein dünnes beschreibbares Container-Layer an (*Copy-on-Write*).

### Frage 9: Wie optimierst du ein Dockerfile für Produktion hinsichtlich Image-Größe, Build-Geschwindigkeit und Security?
* **Antwort:**
  1. **Multi-Stage Builds:** Build-Abhängigkeiten (z. B. Maven, Go-Compiler, `npm install`) in einer Builder-Stage ausführen und nur das fertige Binary / Build-Artefakt in ein minimales Runtime-Image (`alpine` oder `gcr.io/distroless/...`) kopieren.
  2. **Layer-Caching nutzen:** Dateien, die sich selten ändern (`package.json`, `requirements.txt`), vor dem eigentlichen Quellcode (`COPY . .`) kopieren und installieren.
  3. **`.dockerignore` pflegen:** `.git`, `node_modules`, `.env` und lokale Logs ausschließen.
  4. **Least Privilege:** Einen dedizierten Non-Root-Benutzer (`USER 1001`) anlegen und keine Secrets per `ARG` oder `ENV` ins Image backen.

### Frage 10: Warum sollten zwei Container in Docker Compose über einen benutzerdefinierten Bridge-Netzwerk-Namen kommunizieren statt über IP-Adressen?
* **Antwort:** Container-IPs werden bei jedem Neustart dynamisch vergeben. In einem benutzerdefinierten Docker-Bridge-Netzwerk stellt Docker einen **eingebauten DNS-Server** bereit, über den Container sich zuverlässig über ihren Service- oder Container-Namen (z. B. `postgres:5432`) erreichen. Zudem isoliert ein eigenes Netzwerk den Traffic von anderen Compose-Stacks auf demselben Host.

---

## 4. CI/CD & Automatisierung (Teil 5)

### Frage 11: Wie sicherst du eine GitHub-Actions-Pipeline gegen Supply-Chain-Angriffe und Credential-Leaks ab?
* **Antwort:**
  * **OIDC statt langlebiger Cloud-Keys:** Mit OpenID Connect (`id-token: write`) tauscht GitHub Actions ein kurzlebiges JWT-Token gegen temporäre AWS-IAM-Credentials – ganz ohne gespeicherte `AWS_SECRET_ACCESS_KEY`s.
  * **Actions pinnen:** Drittanbieter-Actions nicht nur auf `@v4`, sondern auf einen unveränderlichen **Commit-SHA** pinnen (`uses: actions/checkout@<full-sha>`).
  * **Minimale `permissions:`:** `GITHUB_TOKEN` standardmäßig auf `read-only` setzen und nur dem jeweiligen Job gezielte Rechte geben.
  * **Environment Protection Rules:** Deployments auf `production` über manuelle Reviewer und Branch-Restrictions (`main` only) absichern.

### Frage 12: Wie realisierst du ein Zero-Downtime-Deployment auf einer einzelnen AWS EC2-Instanz mit Docker?
* **Antwort:** Statt den alten Container zu stoppen und erst danach den neuen zu starten (was zu einer kurzen Downtime führt), nutzt man ein **Blue/Green- oder Rolling-Prinzip** hinter einem Reverse Proxy (z. B. Nginx oder Traefik):
  1. Neuen Container (`app-v2`) parallel auf einem anderen internen Port starten.
  2. Health-Check-Endpunkt (`/healthz`) abfragen, bis `app-v2` `200 OK` liefert.
  3. Reverse-Proxy-Konfiguration auf `app-v2` umschalten und mit `nginx -s reload` unterbrechungsfrei neu laden.
  4. Alten Container (`app-v1`) sauber stoppen (`docker stop`) und entfernen.

---

## 5. Kubernetes Architektur & Workloads (Teil 6 & 7)

### Frage 13: Beschreibe Schritt für Schritt, was im Kubernetes-Cluster passiert, wenn du `kubectl apply -f deployment.yaml` ausführst.
* **Antwort:**

```mermaid
flowchart LR
    KUB["kubectl apply"] -->|"1. AuthN/AuthZ + Validierung"| API["kube-apiserver"]
    API -->|"2. Zustand speichern"| ETCD["etcd"]
    DEPLOY["Deployment Controller"] -->|"3. ReplicaSet anlegen"| API
    RS["ReplicaSet Controller"] -->|"4. Pod-Objekte erstellen"| API
    SCHED["kube-scheduler"] -->|"5. Node zuweisen"| API
    KUBELET["kubelet auf Worker Node"] -->|"6. Container starten"| CRI["containerd"]
```

  1. **`kube-apiserver`** authentifiziert und autorisiert die Anfrage (RBAC), validiert das Manifest und speichert das `Deployment`-Objekt in **`etcd`**.
  2. Der **Deployment Controller** erkennt das neue Deployment und erstellt ein passendes **`ReplicaSet`**.
  3. Der **ReplicaSet Controller** erstellt die gewünschte Anzahl an **`Pod`**-Objekten (noch ohne zugewiesenen Node).
  4. Der **`kube-scheduler`** erkennt unzugewiesene Pods, prüft Ressourcenanforderungen (`requests`), Taints/Tolerations und Affinity-Regeln und weist den Pod einem geeigneten Worker Node zu.
  5. Das **`kubelet`** auf diesem Worker Node bemerkt die Zuweisung, weist die Container Runtime (**`containerd`**) an, das Image zu pullen und die Container zu starten, und meldet den Status zurück an den API Server.

### Frage 14: Was ist der Unterschied zwischen `livenessProbe`, `readinessProbe` und `startupProbe`?
* **Antwort:**
  * **`startupProbe`:** Prüft, ob eine langsam startende Anwendung (z. B. Legacy-Java-App) überhaupt hochgefahren ist. Solange sie nicht erfolgreich ist, bleiben Liveness- und Readiness-Probes deaktiviert.
  * **`readinessProbe`:** Entscheidet, ob ein Pod bereit ist, **Traffic zu empfangen**. Schlägt sie fehl, entfernt Kubernetes die Pod-IP aus den `Endpoints` des Services (der Pod wird aber *nicht* neu gestartet).
  * **`livenessProbe`:** Prüft, ob die Anwendung noch gesund läuft oder in einem Deadlock hängt. Schlägt sie fehl, startet das `kubelet` den Container neu.

### Frage 15: Warum sind `resources.requests` und `resources.limits` in produktiven Deployments unverzichtbar?
* **Antwort:**
  * **`requests`:** Garantierte Mindestressourcen, anhand derer der **Scheduler** entscheidet, auf welchen Node ein Pod passt.
  * **`limits`:** Obergrenze, die ein Container nicht überschreiten darf. Überschreitet ein Container sein **Memory-Limit**, wird er vom Linux-Kernel sofort per **OOMKilled (Exit Code 137)** beendet. Überschreitet er sein **CPU-Limit**, wird er gedrosselt (*CPU Throttling*), läuft aber weiter. Ohne Requests/Limits kann ein einzelner fehlerhafter Pod einen kompletten Worker Node destabilisieren (*Noisy Neighbor*).

### Frage 16: Ein Service hat keine Endpoints (`kubectl get endpoints my-svc` ist leer). Wie behebst du das?
* **Antwort:**
  1. **Labels abgleichen:** Der `spec.selector` im `Service` muss exakt mit `spec.template.metadata.labels` im `Deployment` übereinstimmen (`kubectl get pods --show-labels`).
  2. **Namespace prüfen:** `Service` und `Pods` müssen im selben Namespace liegen.
  3. **Readiness-Status prüfen:** Pods, deren `readinessProbe` fehlschlägt, werden standardmäßig nicht als aktive Endpoints aufgenommen (`kubectl describe pod <name>`).

### Frage 17: Wann nutzt du ein `Deployment` und wann ein `StatefulSet`?
* **Antwort:**
  * **`Deployment`:** Für zustandslose (*stateless*) Anwendungen (APIs, Frontends, Worker). Pods sind austauschbar, haben zufällige Namen (`api-7d9f8b-xk2p9`) und teilen sich ggf. einen gemeinsamen Speicher.
  * **`StatefulSet`:** Für zustandsbehaftete (*stateful*) Systeme (Datenbanken, Kafka, Elasticsearch). Garantierte, stabile Netzwerk-Identitäten (`db-0`, `db-1`), geordnete Start-/Stopp-Reihenfolge und ein eigenes, dediziertes `PersistentVolumeClaim` pro Pod-Replikat.

---

## 6. Infrastructure as Code mit Terraform (Teil 8)

### Frage 18: Was passiert bei `terraform plan` vs. `terraform apply` vs. `terraform refresh`?
* **Antwort:**
  * **`terraform plan`:** Liest den aktuellen Zustand aus der Cloud und dem State-File, vergleicht ihn mit den `.tf`-Dateien und erstellt einen unverbindlichen Ausführungsplan (`+ create`, `~ update in-place`, `-/+ destroy and replace`).
  * **`terraform apply`:** Führt genau diesen Plan aus und aktualisiert anschließend `terraform.tfstate`. In CI-Pipelines nutzt man `terraform plan -out=tfplan` gefolgt von `terraform apply tfplan`, um exakt den geprüften Stand auszurollen.
  * **`terraform refresh` (bzw. `apply -refresh-only`):** Gleicht nur das State-File mit der realen Infrastruktur ab, ohne Ressourcen zu verändern – nützlich zur Erkennung von *Configuration Drift*.

### Frage 19: Wie gehst du vor, wenn du eine bestehende AWS-Ressource (z. B. eine manuell erstellte S3-Bucket- oder EC2-Instanz) nachträglich unter Terraform-Verwaltung stellen willst?
* **Antwort:**
  1. Den passenden `resource`-Block in HCL schreiben.
  2. Die bestehende Ressource über einen **`import`-Block** (seit Terraform 1.5 deklarativ im Code) oder `terraform import <adresse> <cloud-id>` in den Terraform State aufnehmen.
  3. `terraform plan` ausführen und die Attribute im HCL-Code so lange anpassen, bis Terraform `No changes. Your infrastructure matches the configuration.` meldet.

### Frage 20: Was ist der Unterschied zwischen `count` und `for_each` in Terraform – und warum wird `for_each` meist bevorzugt?
* **Antwort:** `count` adressiert Ressourcen über einen numerischen Index (`aws_subnet.private[0]`, `[1]`, `[2]`). Wird das erste Element aus einer Liste entfernt, verschieben sich alle Indizes – Terraform zerstört und erstellt daraufhin alle nachfolgenden Ressourcen neu! **`for_each`** adressiert Ressourcen über stabile Map- oder Set-Keys (`aws_subnet.private["eu-central-1a"]`), sodass beim Entfernen eines Elements nur genau diese eine Ressource gelöscht wird.

---

## 7. Configuration Management mit Ansible (Teil 9)

### Frage 21: Wie grenzen sich Terraform und Ansible ab – und wie kombiniert man beide in einer Pipeline?
* **Antwort:** **Terraform** kümmert sich um das *Infrastruktur-Provisioning* (VPCs, Subnets, EC2-Instanzen, RDS, Load Balancer). **Ansible** übernimmt danach das *Configuration Management* auf Betriebssystem-Ebene (Benutzer, SSH-Härtung, Systempakete, Konfigurationen).
  * **Kombination:** Terraform erstellt die EC2-Instanzen und gibt deren IP-Adressen als Output aus (oder Ansible nutzt ein **AWS Dynamic Inventory Plugin** wie `amazon.aws.aws_ec2`, das Instanzen automatisch anhand ihrer AWS-Tags findet). Direkt danach konfiguriert Ansible die neuen Server.

### Frage 22: Was ist der Unterschied zwischen `import_tasks` / `import_playbook` und `include_tasks` in Ansible?
* **Antwort:**
  * **`import_*` (statisch):** Wird bereits beim Parsen des Playbooks vor der Ausführung aufgelöst. Schleifen (`loop`) funktionieren damit nicht, und Tags werden statisch vererbt.
  * **`include_*` (dynamisch):** Wird erst zur Laufzeit während der Playbook-Ausführung geladen – ideal in Kombination mit `when:`-Bedingungen oder `loop:`.

---

## 8. Monitoring, Observability & Incident Response (Teil 10)

### Frage 23: Warum nutzt Prometheus ein Pull-Modell (Scraping) statt eines Push-Modells?
* **Antwort:**
  1. **Einfache Health-Erkennung:** Wenn Prometheus einen `/metrics`-Endpunkt nicht erreichen kann, weiß es sofort durch die eigene Metrik `up == 0`, dass das Target down ist.
  2. **Kontrolle über Last & Rate:** Prometheus bestimmt selbst das Scrape-Intervall und kann nicht von fehlerhaften Clients mit Daten geflutet werden.
  3. **Service Discovery:** In dynamischen Umgebungen wie Kubernetes erkennt Prometheus neue Pods automatisch über die Kubernetes-API, ohne dass jeder Pod wissen muss, wo der Monitoring-Server liegt.
  *(Ausnahme: Kurzlebige Batch-Jobs nutzen den Prometheus **Pushgateway**.)*

### Frage 24: Wann nutzt du in PromQL `rate()` und wann `irate()`?
* **Antwort:** Beide Funktionen berechnen die Steigerungsrate pro Sekunde für **Counter**-Metriken (z. B. `http_requests_total`) und berücksichtigen automatisch Counter-Resets bei Pod-Neustarts:
  * **`rate(http_requests_total[5m])`:** Berechnet die durchschnittliche Rate über das gesamte Zeitfenster (`5m`). Ideal für **Alerting-Regeln** und Trends, da kurzzeitige Ausreißer geglättet werden.
  * **`irate(http_requests_total[5m])`:** Berechnet die Rate ausschließlich aus den letzten beiden Datenpunkten im Fenster. Ideal für hochauflösende **Grafana-Dashboards**, um schnelle, kurzzeitige Traffic-Spitzen (*Spikes*) sichtbar zu machen.

### Frage 25: Nach einem Produktiv-Release steigt die HTTP-5xx-Fehlerrate sprunghaft an. Wie läuft ein sauberer Incident-Response-Prozess ab?
* **Antwort:**
  1. **Mitigate first (Schaden begrenzen):** Nicht erst im Live-System nach dem Bug suchen, sondern sofort auf die vorherige stabile Version zurückrollen (`kubectl rollout undo deployment/<name>` oder Pipeline-Rollback).
  2. **Kommunikation:** Team und Stakeholder über Status-Kanal informieren.
  3. **Ursachenanalyse (Root Cause Analysis):** Anhand von **Metrics** (wann genau begann der Anstieg?), **Logs** (Stacktraces in Loki/CloudWatch) und **Traces** den Fehler in Ruhe reproduzieren.
  4. **Blameless Postmortem:** Vorfall dokumentieren, ohne Einzelpersonen zu beschuldigen, und konkrete Präventionsmaßnahmen (z. B. fehlender Integrationstest oder Canary-Rollout) als Tickets ableiten.

---

## 9. Das 4-Schritt-Muster für jede Interview-Antwort

```mermaid
flowchart LR
    A["1. Konzept & Zweck<br/>(Was löst es?)"] --> B["2. Konkretes Beispiel<br/>(YAML / CLI / Architektur)"]
    B --> C["3. Troubleshooting<br/>(Typische Fehler & Logs)"]
    C --> D["4. Security & Trade-offs<br/>(Best Practices & Grenzen)"]
```

> **Tipp für das Gespräch:** Strukturiere deine Antworten möglichst nach diesem 4-Schritt-Muster (*Konzept → Praxisbeispiel → Troubleshooting → Security & Trade-offs*). Damit zeigst du nicht nur auswendig gelernte Befehle, sondern echtes Produktionsverständnis.