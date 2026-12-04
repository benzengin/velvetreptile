---
title: "Ausführliches L1 & L2 Interview-Quiz: DevOps, Kubernetes, OpenShift & Public Sector"
date: 2026-12-04 11:00:00 +0100
categories: [DevOps, Interview-Vorbereitung]
tags: [interview-prep, quiz, l1, l2, openshift, kubernetes, helm, gitops, ansible, terraform, prometheus, harbor, linux, public-sector]
---

In einem **L1-/L2-Interview** geht es nicht nur um Definitionen oder einzelne Befehle. Gesprächspartner auf System-Admin-, Senior- und Architekturebene prüfen, wie du **komplexe Systemzusammenhänge durchdringst**, **Architektur-Trade-offs abwägst**, **Fehler systematisch bis zur Root Cause eingrenzt** und **Plattformen im laufenden Betrieb stabil und wartbar hältst** – gerade auch in einer Übergabesituation im öffentlichen Sektor.

Dieser Artikel bietet ein **stark erweitertes Frage-und-Antwort-Quiz (20 Fragen)** mit Fokus auf L2-Tiefe (ergänzt um zentrale Grundlagen). Du kannst jede Frage zunächst mündlich oder in Stichpunkten beantworten und anschließend die Antwort durchgehen, um deine Argumentation mit den Kernpunkten, der Musterantwort und den Trade-offs abzugleichen.

> **L2-Antwortmuster (2 Minuten):** *Kurzposition / Architektur-Entscheidung* $\rightarrow$ *Begründung & Trade-offs* $\rightarrow$ *Betriebs-/Security-Aspekt* $\rightarrow$ *konkretes Beispiel aus der Praxis*.
> {: .prompt-tip }

---

## Themenbereich 1: OpenShift & Kubernetes (Architektur, Security & Betrieb)

### L2-01: Security Context Constraints (SCCs) & Least Privilege auf OpenShift

**Frage:** Ein bestehendes Helm Chart läuft auf Vanilla Kubernetes problemlos, schlägt auf OpenShift aber mit `Permission denied` oder `CreateContainerConfigError` fehl. Wie analysieren Sie das Problem und welche Lösung setzen Sie im produktiven Betrieb um?

* **Diagnose:** Mit `oc describe pod <pod>` und `oc get pod <pod> -o yaml | grep -i scc` prüfen, welche SCC angewendet wurde und ob das Image `runAsUser: 0` (oder eine feste UID/GID) benötigt bzw. in ein nicht beschreibbares Verzeichnis schreiben will.
* **Lösung im Betrieb:** Priorität hat **Least Privilege** – das Container-Image so härten, dass es mit beliebiger UID und `GID 0` (bzw. schreibbaren `emptyDir`-Volumes für Temp-/Cache-Pfade) läuft. Falls ein Workload zwingend eine erweiterte SCC braucht, wird gezielt eine passende SCC an einen **eigenen `ServiceAccount`** gebunden (`oc adm policy add-scc-to-user ... -z <sa>`), niemals an `default` oder pauschal `privileged`.
* **L2-Trade-off:** `anyuid` oder `privileged` ist ein schneller Workaround für Legacy-Software, vergrößert aber die Angriffsfläche bei Container-Ausbrüchen und sollte im regulierten Umfeld dokumentiert und zeitlich/inhaltlich begrenzt werden.

### L2-02: Routes, TLS-Terminierung & Netzwerkpfad auf OpenShift

**Frage:** Eine Anwendung hinter einer OpenShift `Route` liefert sporadisch `503 Service Unavailable` oder TLS-Handshake-Fehler. Welche Unterschiede zwischen `Edge`, `Passthrough` und `Re-encrypt` spielen hier eine Rolle und wie grenzen Sie den Fehler ein?

* **TLS-Modi:**
  * *Edge:* TLS endet am OpenShift-Router (HAProxy), intern läuft HTTP zum Pod.
  * *Passthrough:* Verschlüsselter Traffic geht unverändert zum Pod durch (SNI-basiertes Routing, Terminierung im Pod).
  * *Re-encrypt:* TLS endet am Router und wird mit einem eigenen Zertifikat neu verschlüsselt zum Pod aufgebaut (wichtig bei Ende-zu-Ende-Verschlüsselung im regulierten Umfeld).
* **Diagnose:** `oc get route <name> -o yaml`, `oc get endpoints <svc>`, Readiness-Probes der Pods sowie Router-Logs prüfen (`503` entsteht häufig durch fehlende Endpoints, fehlschlagende Readiness-Probes oder Timeout-Konfigurationen). Bei `Re-encrypt` muss das Zielzertifikat des Pods/Services zum konfigurierten `destinationCACertificate` passen.
* **L2-Trade-off:** `Re-encrypt` erhöht die Sicherheitsstufe auf dem internen Netz, erfordert aber sauberes Zertifikats-Lifecycle-Management zwischen Router und Backend.

### L2-03: RHCOS, Machine Config Operator (MCO) & Node-Stabilität

**Frage:** Ein Worker-Node auf OpenShift steht auf `NotReady` oder `SchedulingDisabled`, während ein `MachineConfigPool` (MCP) nicht fertig wird. Wie gehen Sie vor, ohne den Cluster-Betrieb zu gefährden?

* **Diagnose:** `oc get mcp` zeigt den Status (`Updating`, `Degraded`, `Updated`). Mit `oc describe mcp worker` und `oc describe node <node>` prüfen, ob ein Drain hängt (z. B. durch PodDisruptionBudgets, lokale Volumes oder nicht startende Pods), ein `MachineConfig` fehlerhaft ist oder `kubelet`/`crio` Probleme hat.
* **Eingriff:** Bei Bedarf `oc debug node/<node>` nutzen, um `journalctl -u kubelet -u crio` zu prüfen, statt blind per SSH einzugreifen. Niemals `Degraded`-Zustände ignorieren, da weitere MCO-Rollouts sonst blockiert bleiben.
* **L2-Trade-off:** PodDisruptionBudgets (PDBs) schützen Workloads während eines Drains, können aber bei zu restriktiver Konfiguration (`maxUnavailable: 0` ohne Ersatzkapazität) Upgrades oder MCO-Rollouts verzögern.

### L2-04: Scheduling, Requests/Limits & QoS-Klassen

**Frage:** Wie wirken sich `requests` und `limits` bei CPU und Memory auf Scheduling, Eviction und `OOMKilled` aus – und warum warnen viele Plattform-Teams vor unüberlegten CPU-Limits?

* **Scheduling & QoS:** `requests` bestimmen die Platzierung durch den Scheduler; daran richten sich auch die QoS-Klassen (`Guaranteed`, `Burstable`, `BestEffort`).
* **Memory vs. CPU:** Überschreitet ein Container sein Memory-`limit`, wird er direkt durch den Kernel/Kubelet mit Exit Code `137` (`OOMKilled`) beendet. CPU hingegen wird gedrosselt (`CFS throttling`), was zu Latenzspitzen und Timeouts führen kann, obwohl noch freie CPU auf dem Node vorhanden wäre.
* **L2-Trade-off:** Strenge CPU-Limits schützen vor noisy neighbors, können aber bei bursty Workloads (z. B. JVM-/Go-Start oder Lastspitzen) zu unnötigem Throttling führen – daher immer mit realen Metriken (`container_cpu_cfs_throttled_periods_total`) kalibrieren.

### L2-05: Probes (`startupProbe`, `livenessProbe`, `readinessProbe`) im Betrieb

**Frage:** Ein Dienst startet langsam (z. B. 90 Sekunden beim Initialisieren) und wird nach dem Deployment immer wieder neu gestartet, obwohl die App nach dem Start stabil läuft. Welche Probe ist falsch konfiguriert und wie lösen Sie das sauber?

* **Diagnose:** `kubectl describe pod <pod>` / `oc describe pod <pod>` zeigt `Liveness probe failed` oder `Back-off restarting failed container`. Eine zu aggressiv eingestellte `livenessProbe` tötet den Container noch während der Initialisierungsphase.
* **Lösung:** `startupProbe` für langsame Startphasen nutzen (blockiert `liveness` und `readiness`, bis sie erfolgreich ist), `readinessProbe` für die Verkehrsfreigabe (kein Traffic, solange nicht bereit) und `livenessProbe` konservativ für Deadlocks/Hänger auslegen.
* **L2-Trade-off:** Zu komplexe HTTP/DB-Abfragen in der `livenessProbe` können bei kurzer Lastspitze Kaskaden-Restarts auslösen – `liveness` soll nur echte Hänger erkennen, nicht vorübergehende Abhängigkeitsprobleme.

### L2-06: NetworkPolicies, RBAC & Multi-Tenancy (Projects/Namespaces)

**Frage:** Wie trennen Sie Teams, Workloads und Netzwerkflüsse in einem geteilten Kubernetes-/OpenShift-Cluster, wenn mehrere Anwendungen im selben oder in benachbarten Projekten laufen?

* **Netzwerk & Zugriff:** Standardmäßig darf in vielen Setups Pod-zu-Pod-Kommunikation breit offen sein – `NetworkPolicy`-Ressourcen (`DefaultDeny` Ingress/Egress plus explizite Freigaben) schränken Traffic gezielt ein. Auf Zugriffsebene sorgen `Role` / `ClusterRole` + `RoleBinding` / `ClusterRoleBinding` (Least Privilege) für saubere Berechtigungen.
* **Mandanten-Struktur:** In OpenShift bieten `Project`s zusätzliche Metadaten und Default-Limits (`LimitRange`, `ResourceQuota`), damit ein einzelnes Projekt weder Nodes noch Quotas sprengt.
* **L2-Trade-off:** Strikte `DefaultDeny`-Policies erhöhen die Sicherheit deutlich, erfordern aber saubere Dokumentation und Tests, damit DNS, Monitoring/Metrics und interne APIs nicht unbeabsichtigt blockiert werden.

---

## Themenbereich 2: Helm, GitOps, Ansible & Terraform

### L2-07: Helm-Struktur, Multi-Environment-Values & Idempotenz

**Frage:** Wie strukturieren Sie Helm Charts und `values.yaml`-Dateien für `dev`, `stage` und `prod`, und wie verhindern Sie unbeabsichtigte Seiteneffekte bei Upgrades und Rollbacks?

* **Struktur:** Ein Basis-Chart mit sinnvollen Defaults in `values.yaml` und umgebungsspezifischen Overrides (`values-dev.yaml`, `values-stage.yaml`, `values-prod.yaml`), ergänzt um `Chart.yaml` (`version` vs. `appVersion`) und `_helpers.tpl`.
* **Sichere Rollouts:** Vorab `helm lint` und `helm template` / `helm diff` prüfen; im Deployment `helm upgrade --install` mit `--atomic` (automatisches Rollback bei Fehlschlag) sowie Checksum-Annotations auf `ConfigMap`/`Secret` einsetzen, damit Konfigurationsänderungen Pods zuverlässig aktualisieren.
* **L2-Trade-off:** Sehr stark verschachtelte `if`/`range`-Logik in Helm-Templates wird schwer lesbar – komplexe Varianten lassen sich oft sauberer über Werte-Strukturen oder Kustomize-Overlays abbilden.

### L2-08: GitOps mit Argo CD / Flux – Drift, Sync & Secrets

**Frage:** Welche Vorteile bietet GitOps gegenüber klassischen Push-Pipelines in regulierten Umgebungen, und wie gehen Sie mit Configuration Drift und Secrets um?

* **Vorteile:** Pull-Modell (Controller im Cluster zieht aus Git) bedeutet: CI-Pipelines brauchen keine direkten Cluster-Schreibrechte; jede Änderung ist über Git-Commits/PRs auditierbar und leicht rückgängig machbar (`git revert`).
* **Drift & Sync:** Drift entsteht oft durch manuelle Hotfixes oder dynamische Felder (z. B. HPA-Replicas oder Controller-Mutationen). In der Praxis: manuelle Änderungen vermeiden und als PR nachziehen; für legitim dynamische Felder gezielt `ignoreDifferences` definieren.
* **Secrets:** Niemals Klartext-Secrets in Git committen – stattdessen **External Secrets Operator** (aus Vault/Secret Store) oder verschlüsselte Manifeste (**SOPS** / **Sealed Secrets**).

### L2-09: Terraform vs. Ansible – Abgrenzung & Zusammenspiel

**Frage:** Wann nutzen Sie Terraform und wann Ansible, und wie vermeiden Sie Überschneidungen oder Konflikte zwischen beiden Werkzeugen?

* **Abgrenzung:** **Terraform** ist ideal für deklaratives Provisionieren und Verwalten von Infrastruktur-Ressourcen und deren Lifecycle über einen State (z. B. VPCs, Netzwerke, Load Balancer, Cluster-Ressourcen, IAM/Policies). **Ansible** spielt seine Stärke bei Konfigurationsmanagement, Betriebssystem-/Host-Härtung, paketbasierten Aufgaben und orchestrierten Workflows aus.
* **Saubere Schnittstelle:** Klare Ownership definieren – Terraform erzeugt die Infrastruktur und gibt Outputs/Inventar-Daten aus, Ansible konfiguriert darauf aufbauend Hosts oder spezifische Dienste, ohne Terraform-verwaltete Ressourcen wieder zu überschreiben.
* **L2-Trade-off:** State-Locking, Remote-State-Zugriff und modulare Versionierung sind bei Terraform kritisch; bei Ansible sind Idempotenz, saubere Roles/Playbooks und Vault-/Variablen-Struktur entscheidend.

### L2-10: Git-Workflows, Branching & Release-Nachvollziehbarkeit

**Frage:** Wie gestalten Sie Git-Workflows und Release-Prozesse für Infrastruktur- und Plattform-Repositories, damit Änderungen schnell und dennoch revisionssicher ausrollbar bleiben?

* **Workflow:** Trunk-based oder schlanker Git-Flow mit geschütztem `main`-Branch, Pull-/Merge-Requests, Code-Reviews und automatisierten Checks (`lint`, `validate`, `plan`/`template`).
* **Nachvollziehbarkeit:** Jeder Release oder Konfigurationsstand ist über Commit-SHA, Tag oder PR verknüpft; Rollbacks erfolgen sauber über Revert-Commits oder definierte Revisionen statt direkter Eingriffe auf dem Zielsystem.
* **L2-Trade-off:** Zu viele verpflichtende Freigabeschritte können Notfall-Fixes verlangsamen – daher für echte Störungen einen klaren, aber weiterhin protokollierten Hotfix-Pfad vorsehen.

### L2-11: Terraform State, Locking & Change-Sicherheit

**Frage:** Was sind die größten Risiken beim Arbeiten mit Terraform im Team und wie sichern Sie den State sowie kritische Infrastrukturänderungen ab?

* **Risiken:** Gleichzeitige Runs ohne State-Locking, ungesicherte Secrets im State-File, unübersichtliche `terraform apply`-Läufe oder versehentliches Löschen/Neu-Erstellen (`destroy`/`replace`) kritischer Ressourcen.
* **Schutzmaßnahmen:** Remote-Backend mit **State Locking** nutzen, State-Zugriffe streng einschränken, `terraform plan` vor jedem Apply prüfen/freigeben lassen und sensible Ressourcen mit `lifecycle` (`prevent_destroy`, `create_before_destroy`) absichern.
* **L2-Trade-off:** `create_before_destroy` vermeidet Ausfallzeiten bei Ersatz-Ressourcen, setzt aber voraus, dass Namen/Ports/Kapazitäten parallel existieren können.

---

## Themenbereich 3: Prometheus, Grafana, Harbor & Linux-Troubleshooting

### L2-12: Prometheus & Alerting – PromQL, Kardinallität & Alert-Qualität

**Frage:** Ein Prometheus-Cluster verbraucht plötzlich stark ansteigend Arbeitsspeicher oder feuert zu viele unklare Alerts. Was sind typische Ursachen und wie gehen Sie vor?

* **Ursachen:** Hohe **Label-Kardinalität** (z. B. dynamische Request-IDs, User-IDs oder unbegrenzte Pod-/Container-Labels in vielen Time Series), zu kurze Scrape-Intervalle bei riesigen Target-Zahlen oder schlecht kalibrierte Schwellwerte/fehlende `for`-Dauer bei Alerts.
* **Analyse & Abhilfe:** High-Cardinality-Metriken/-Labels identifizieren, Scrape-Configs/`metric_relabel_configs` bereinigen, `rate()` mit passendem Zeitfenster nutzen und Alerts auf **Symptome & Nutzerwirkung** (mit `for`-Dauer und Runbook-Link) statt auf reines Rauschen ausrichten.
* **L2-Trade-off:** Mehr Detail-Labels helfen beim Debuggen, erhöhen aber Speicher- und CPU-Last der TSDB – ein bewusster Kompromiss zwischen Granularität und Betriebskosten.

### L2-13: Grafana – Dashboards, Datasources & Betriebssicht

**Frage:** Wie bauen Sie Grafana-Dashboards so auf, dass sie im Incident-Fall wirklich helfen und nicht überladen wirken?

* **Aufbau:** Klare Hierarchie von oben nach unten – z. B. Überblicks-Row (Verfügbarkeit, Error-Rate, Latenz, Sättigung), gefolgt von Detail-Rows je Komponente und Filtern über Variablen (`namespace`, `cluster`, `instance`).
* **Wartbarkeit:** Dashboards und Datasources idealerweise deklarativ (als JSON/YAML im Git) verwalten, Einheiten (`percent`, `bytes`, `s`) sauber setzen und in jedem Panel klare Beschriftungen verwenden.
* **L2-Trade-off:** Dutzende Einzelpanels auf einem Board verlangsamen das Laden und lenken ab – besser wenige prägnante Panels mit gezielten Drilldowns.

### L2-14: Harbor im Betrieb – Vulnerability Scanning, Retention & Storage

**Frage:** Welche Betriebs- und Sicherheitsaufgaben fallen bei einer Container-Registry wie Harbor an, wenn der Plattenspeicher knapp wird oder kritische CVEs auftauchen?

* **Storage & Cleanup:** Gelöschte Tags geben nicht sofort Speicher frei; zuerst **Retention Policies** (z. B. letzte $N$ Tags oder Tage behalten) definieren und anschließend **Garbage Collection** sauber einplanen.
* **Security & Supply Chain:** Vulnerability Scanner (z. B. Trivy) aktiv halten, **Deployment Security / Prevention Policies** für kritische Schweregrade prüfen und Image-Pulls bzw. Mirroring/Proxy-Cache stabil halten.
* **L2-Trade-off:** Zu aggressive Block-Policies können Releases stoppen, wenn Upstream-Basis-Images noch keinen Patch haben – daher klare Ausnahme-/Freigabeprozesse mit Security/Entwicklung abstimmen.

### L2-15: Linux- & Netzwerk-Troubleshooting bis in den Cluster

**Frage:** Ein Dienst im Cluster kann eine externe API oder Datenbank nicht erreichen, obwohl der Pod läuft. Wie grenzen Sie das Problem schrittweise von innen nach außen ein?

* **Schrittweise Eingrenzung:**
  1. **Anwendung & Pod:** Pod-Logs, Umgebungsvariablen/Endpoints, DNS-Auflösung (`nslookup`/`dig` / CoreDNS) und egress/ingress `NetworkPolicies` prüfen.
  2. **Service / Route / Ingress / Proxy:** Service-Selector, Endpoints, Proxy-Variablen (`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`) und TLS-/CA-Zertifikate kontrollieren.
  3. **Host / Netzwerk:** Auf Node-Ebene (`oc debug node/...` bzw. SSH auf Linux-Hosts) Firewall/Routing/Sockets (`ip route`, `ss -tulnp`, `journalctl`) sowie externe Firewalls/Security Groups/Proxies prüfen.
* **L2-Trade-off:** In gehärteten Container-Images fehlen oft Tools wie `curl` oder `nc` – dann gezielt Debug-Container (`kubectl debug` / `oc debug`) oder System-Tools auf dem Node nutzen, statt Images dauerhaft aufzublähen.

### L2-16: Linux-Systemadministration – Services, Filesystem, Logs & Performance

**Frage:** Ein Linux-Host oder -Node reagiert träge oder meldet Speicher-/Festplattenprobleme. Welche ersten Checks führen Sie durch?

* **Systemchecks:** `uptime` / Load Average im Verhältnis zur CPU-Anzahl prüfen, `free -h` / `vmstat` für Memory/Swap, `df -h` und `df -i` (Inodes!) für Filesystems sowie `journalctl -xe` / `/var/log/` für System- und Kernel-Meldungen.
* **Typische Ursachen:** Volle Inodes trotz freier Bytes, wachsende Log- oder Container-/Image-Verzeichnisse, Swap-Thrashing oder blockierte I/O (`iowait`).
* **L2-Trade-off:** Auf produktiven Systemen erst nicht-invasive Diagnosebefehle ausführen, bevor Dienste neu gestartet oder Dateien gelöscht werden (ggf. Logs sichern statt blind löschen).

### L2-17: Storage, PersistentVolumes & Stateful Workloads

**Frage:** Was müssen Sie beim Betrieb zustandsbehafteter Workloads (z. B. Datenbanken, Harbor, Prometheus) mit `PersistentVolumeClaim`s und `StorageClass`es beachten?

* **Betrieb & Lifecycle:** `AccessModes` (`ReadWriteOnce`, `ReadWriteMany`), `volumeBindingMode` (`Immediate` vs. `WaitForFirstConsumer`), `reclaimPolicy` (`Retain` vs. `Delete`) und `allowVolumeExpansion` genau kennen.
* **Sicherheit:** Bei `Delete` auf kritischen Daten droht Datenverlust – `Retain` schützt zwar Daten, erfordert aber manuelle Bereinigung verwaister Volumes. Backups/Snapshots müssen regelmäßig getestet werden.
* **L2-Trade-off:** `ReadWriteMany` (z. B. NFS/EFS) ist praktisch für geteilte Dateien, passt aber nicht für jeden Datenbank-Workload (Latenz, Locking, IOPS).

---

## Themenbereich 4: Übergabe, Dokumentation & Öffentlicher Sektor

### L2-18: Kontinuität & Übergabe nach Ausscheiden eines Teammitglieds

**Frage:** Diese Rolle soll die Kontinuität übernehmen, nachdem ein erfahrenes Teammitglied ausgeschieden ist. Wie gehen Sie in den ersten 30 Tagen vor, um Wissen zu sichern und Risiken zu minimieren?

* **Woche 1–2 (Sichten & Verstehen):** Bestehende Architektur, Git-Repositories, Helm/Ansible/Terraform-Stände, Monitoring/Alerts und vorhandene Dokumentation sichten; gezielte Fragen bündeln und kritische Abhängigkeiten/Single Points of Failure notieren.
* **Woche 2–4 (Stabilisieren & Dokumentieren):** Laufende L2-Aufgaben verlässlich abarbeiten, fehlende Runbooks/SOPs für wiederkehrende Incidents und Deployments nachziehen und offene Punkte transparent mit dem Team abstimmen.
* **L2-Trade-off:** Nicht sofort „alles neu bauen“, sondern erst den bestehenden Betrieb verstehen und stabil halten, bevor größere Umbauten oder Refaktorings vorgeschlagen werden.

### L2-19: Technische Dokumentation & Runbooks im laufenden Betrieb

**Frage:** Wie halten Sie technische Dokumentation und Runbooks aktuell, damit sie im Alltag wirklich genutzt werden und nicht nach zwei Monaten veraltet sind?

* **Praxis:** Dokumentation nah am Code/System pflegen (im Git-Repo mit PR-Pflicht bei Architektur-/Prozessänderungen), kurze Schritt-für-Schritt-Runbooks mit Prüf- und Rollback-Befehlen schreiben und bei jedem Incident prüfen, ob ein Runbook ergänzt werden muss.
* **L2-Trade-off:** Zu lange Fließtext-Dokumente werden selten gelesen – kompakte Checklisten, Diagramme/Tabellen und klare Verantwortlichkeiten bleiben am ehesten aktuell.

### L2-20: Rahmenbedingungen, SÜ2/ZÜ & Revisionssicherheit im Public Sector

**Frage:** Was unterscheidet den Plattformbetrieb im öffentlichen Sektor und mit Sicherheitsüberprüfung (SÜ2 / ZÜ) oft von einem klassischen Start-up- oder freien Cloud-Projekt?

* **Struktur & Nachvollziehbarkeit:** Höheres Gewicht auf formale Prozesse, Nachvollziehbarkeit von Änderungen, Freigaben, Dokumentation und klaren Verantwortlichkeiten.
* **Sicherheits- & Compliance-Anforderungen:** Strengere Vorgaben bei Zugriffen, Verschlüsselung, Netzwerktrennung, Daten-/Geheimnisschutz und der Mitwirkung an SÜ2/ZÜ sowie vereinbarten Präsenzterminen.
* **L2-Trade-off:** Prozesse können manchmal träger wirken als in sehr agilen Umgebungen – wer das mit Geduld, Struktur und klarer Kommunikation verbindet, schafft schnell Vertrauen.
