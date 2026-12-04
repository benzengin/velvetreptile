---
title: "Prometheus, Grafana & Harbor im Betrieb: Monitoring, Registry & Interview-Spickzettel"
date: 2026-12-04 10:00:00 +0100
categories: [DevOps, Kubernetes & OpenShift]
tags: [prometheus, grafana, harbor, observability, container-registry, kubernetes, openshift, interview-prep]
---

In modernen Kubernetes- und OpenShift-Plattformen gehören **Prometheus**, **Grafana** und **Harbor** zu den zentralen Bausteinen für Betriebssicherheit, Sichtbarkeit und Supply-Chain-Sicherheit. Gerade im Interview für eine L2-/Plattform-Rolle sind Zusammenspiel, Troubleshooting und Sicherheitsaspekte dieser Komponenten ein klassisches Thema.

---

## 1. Rollen und Zusammenspiel der drei Komponenten

* **Prometheus:** Pull-basiertes Monitoring-System, das Metriken über HTTP (`/metrics`) von Exportern, Nodes, Pods und Controllern einsammelt, in einer Time-Series-Datenbank (TSDB) speichert und Alerting-Regeln (über **Alertmanager**) auswertet.
* **Grafana:** Visualisierungs- und Analyse-Plattform für Metriken (Prometheus), Logs (z. B. Loki) und Traces; dient als zentrale Betriebsansicht und Alarm-Übersicht.
* **Harbor:** Enterprise-Container-Registry (CNCF-Projekt) für Images und Helm Charts mit Rollen-/Rechteverwaltung (RBAC), Vulnerability Scanning (z. B. Trivy), Retention Policies, Replication/Mirroring und Image-Signierung/Policy-Enforcement.

> **Typischer Betriebsablauf:** Entwickler pushen Images nach **Harbor** (dort findet Scan & Policy-Check statt) $\rightarrow$ Cluster zieht geprüfte Images $\rightarrow$ **Prometheus** sammelt Cluster- & App-Metriken $\rightarrow$ **Grafana** visualisiert den Zustand und **Alertmanager** alarmiert bei Schwellwertverletzungen.
{: .prompt-info }

---

## 2. Prometheus & Alerting im Cluster-Betrieb

### Zentrale Konzepte im Kubernetes-/OpenShift-Umfeld
* **Scrape-Konfiguration & Service Discovery:** Prometheus findet Ziele dynamisch über Kubernetes-API-Discovery (`ServiceMonitor` / `PodMonitor` beim Prometheus Operator bzw. OpenShift Cluster Monitoring).
* **Metric-Typen:**
  * `Counter`: Monoton steigender Zähler (z. B. `http_requests_total`, `container_cpu_usage_seconds_total`) – für Raten immer `rate()` oder `irate()` verwenden.
  * `Gauge`: Aktueller Wert, der steigen und fallen kann (z. B. Speicherauslastung, Queue-Länge).
  * `Histogram` / `Summary`: Verteilung von Werten (z. B. Request-Latenzen, Buckets `*_bucket`).
* **Alertmanager:** Gruppiert, dedupliziert, silences und routet Alerts (z. B. per E-Mail, Ticket-System, Mattermost/Teams) und verhindert Alert-Fatigue.

### Nützliche PromQL-Beispiele für den Alltag

```promql
# CPU-Auslastung pro Pod (Cores) über die letzten 5 Minuten
sum by (namespace, pod) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))

# Memory-Working-Set pro Pod in GiB
sum by (namespace, pod) (container_memory_working_set_bytes{container!=""} / 1024 / 1024 / 1024)

# Pods mit häufigen Restarts in den letzten 30 Minuten
increase(kube_pod_container_status_restarts_total[30m]) > 0

# Node-Speicherdruck (NotReady / MemoryPressure)
kube_node_status_condition{condition="MemoryPressure", status="true"} == 1
```

> **Praxis-Tipp:** Bei `rate()` immer ein Zeitfenster wählen, das mindestens das Doppelte bis Vierfache des `scrape_interval` beträgt (z. B. `[5m]` bei `15s` oder `30s` Scrape-Intervall), um saubere Werte ohne Lücken zu erhalten.
{: .prompt-tip }

---

## 3. Grafana: Dashboards & sinnvolles Alerting

* **Dashboards:** Trennung zwischen **Cluster-/Node-Übersicht** (Nodes, Control Plane, Storage, API-Latenz), **Workload-Sicht** (CPU, Memory, Restarts, Network) und **Anwendungs-/Business-Metriken** (Error Rate, Latenz, Durchsatz).
* **Provisioning & Infrastructure-as-Code:** Dashboards und Datasources idealerweise als JSON/YAML (ConfigMaps / GitOps) verwalten, statt nur manuell im UI zu klicken.
* **Alerting-Grundsatz:** Immer auf **Symptome und Nutzer-/Betriebsauswirkungen** alarmieren (z. B. hohe `5xx`-Rate, Target Down, Storage fast voll, Pod `CrashLoopBackOff`), nicht auf jedes belanglose Rauschen.

---

## 4. Harbor: Registry-Betrieb & Security

In regulierten oder sicherheitsbewussten Umgebungen ist eine eigene Registry wie **Harbor** weit mehr als nur ein Ablageort für Images:

* **Vulnerability Scanning:** Automatischer Scan auf bekannte CVEs beim Push oder zeitgesteuert; **Deployment Security / Prevention Policy** kann blockieren, dass Images oberhalb eines definierten Schweregrads (`CRITICAL` / `HIGH`) gepullt werden.
* **Retention Policies & Garbage Collection:** Alte/ungenutzte Tags per Retention-Regel bereinigen und anschließend **Garbage Collection** ausführen, damit der Storage (z. B. S3 oder Filesystem/PVC) nicht vollläuft.
* **Replication / Proxy Cache:** Spiegelung von Upstream-Registries (Pull-Through-Cache / Replication) reduziert externe Abhängigkeiten und Rate-Limits.
* **Cluster-Anbindung:** `ImagePullSecret` (oder Registry-Credentials/Pull-Secret in OpenShift) sauber anlegen und ggf. internes TLS-/CA-Zertifikat von Harbor im Cluster vertrauen.

> **Wichtiger Betriebshinweis:** In Harbor freigegebenen Speicherplatz durch gelöschte Tags gibt der Storage erst nach einem **Garbage Collection**-Lauf (idealerweise im Wartungsfenster bzw. mit passendem Modus) tatsächlich frei.
{: .prompt-warning }

---

## 5. Troubleshooting-Spickzettel: Monitoring & Registry

| Symptom | Typische Ursache | Diagnose | Lösungsansatz |
| :--- | :--- | :--- | :--- |
| **Target in Prometheus `DOWN`** | Falscher Port/Path, NetworkPolicy blockiert Scrape, Pod/Exporter nicht erreichbar | Prometheus UI (`Status -> Targets`) & Pod-Logs prüfen | `ServiceMonitor`/Endpoints, Labels und NetworkPolicies prüfen. |
| **Grafana zeigt „No data“** | Falsche Datasource, falscher Namespace/Label-Filter oder Zeitbereich ohne Daten | Query Inspector in Grafana nutzen & Metric in Prometheus testen | Label-Namen (`pod`, `namespace`, `container`) und Metric-Namen abgleichen. |
| **Pod schlägt beim Pull aus Harbor fehl (`x509` / `unauthorized`)** | Abgelaufenes/fehlendes Pull-Secret oder nicht vertrautes Harbor-CA-Zertifikat | `kubectl describe pod <pod>` / `oc describe pod <pod>` | Secret aktualisieren/verknüpfen oder CA-Zertifikat im Cluster/Node hinterlegen. |
| **Storage von Harbor läuft voll** | Viele alte Image-Tags und fehlende Retention/Garbage Collection | Harbor Project Quotas & Storage-Metriken prüfen | Retention-Regel definieren und Garbage Collection einplanen. |

---

## 6. 60-Sekunden-Interview-Antwort

> **Frage:** *„Welche Rolle spielen Prometheus, Grafana und Harbor im Betrieb einer Container-Plattform und worauf achten Sie dabei?“*
>
> **Antwort-Leitfaden:**
> 1. **Observability mit Prometheus & Grafana:** Prometheus erfasst kontinuierlich Cluster- und Anwendungsmetriken und löst gezielte Alerts aus; Grafana bereitet diese strukturiert auf, damit Engpässe oder Störungen schnell erkannt werden.
> 2. **Sichere Artefaktversorgung mit Harbor:** Harbor dient als kontrollierte Registry mit Vulnerability Scanning, Zugangssteuerung, Retention/GC und ggf. Mirroring, sodass nur geprüfte und verfügbare Images ausgerollt werden.
> 3. **Betriebsreife & Nachvollziehbarkeit:** Sowohl Monitoring-Konfigurationen/Dashboards als auch Registry-Regeln und Cluster-Zugänge halte ich möglichst deklarativ, wartbar und sauber dokumentiert.
{: .prompt-tip }
