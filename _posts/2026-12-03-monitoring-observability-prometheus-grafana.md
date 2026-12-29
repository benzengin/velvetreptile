---
title: "Monitoring & Observability: Prometheus, Grafana & Alerting"
date: 2026-12-03 12:30:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [monitoring, observability, prometheus, grafana, alerting, devops]
mermaid: true
---
{% raw %}

> **TL;DR:** **Monitoring** beantwortet die Frage, *ob* ein System gesund läuft (Schwellenwerte & Alerts), während **Observability** hilft zu verstehen, *warum* sich ein System unerwartet verhält. **Prometheus** sammelt zeitbasierte Metriken über ein Pull-Modell (`/metrics`), **Grafana** visualisiert diese in Dashboards, und der **Alertmanager** benachrichtigt das Team bei Störungen.

## 1. Die drei Säulen der Observability & Architektur

```mermaid
flowchart LR
    APP["Anwendung / Kubernetes Pods<br/>(/metrics Endpunkt)"] -->|"HTTP Pull (Scrape)"| PROM["Prometheus Server<br/>(TSDB + PromQL)"]
    NODE["Node Exporter<br/>(CPU, RAM, Disk)"] -->|"HTTP Pull (Scrape)"| PROM
    PROM -->|"PromQL Queries"| GRAF["Grafana<br/>(Dashboards & Visualisierung)"]
    PROM -->|"Regelverletzung"| ALERT["Alertmanager<br/>(Slack, E-Mail, PagerDuty)"]
```

### Die drei Säulen im Überblick

| Säule | Was wird erfasst? | Typische Werkzeuge |
| :--- | :--- | :--- |
| **Metrics** | Numerische Messwerte über die Zeit (z. B. CPU-Last, HTTP-Requests/s, Fehlerrate, Latenz). | Prometheus, Node Exporter, kube-state-metrics |
| **Logs** | Strukturierte oder unstrukturierte Ereignisprotokolle einzelner Container oder Dienste. | Grafana Loki, Elasticsearch / OpenSearch, Fluent Bit |
| **Traces** | Verfolgung einer einzelnen Anfrage über mehrere Microservices hinweg (*Distributed Tracing*). | OpenTelemetry, Jaeger, Grafana Tempo |

## 2. Prometheus & PromQL Grundlagen

Prometheus arbeitet nach dem **Pull-Prinzip**: Der Prometheus-Server fragt in regelmäßigen Intervallen (`scrape_interval`, z. B. `15s`) HTTP-Endpunkte (meist `:9090/metrics` oder Exporter-Ports) ab und speichert die Werte in seiner **Time-Series Database (TSDB)**.

### Beispiel: `prometheus.yml` Scrape-Konfiguration

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["10.0.1.10:9100", "10.0.1.11:9100"]

  - job_name: "web-api"
    metrics_path: /metrics
    static_configs:
      - targets: ["web-api-svc:8080"]
```

### Wichtige PromQL-Abfragen für den Alltag

```promql
# 1. Ist das Target erreichbar? (1 = up, 0 = down)
up

# 2. HTTP-Requests pro Sekunde der letzten 5 Minuten
rate(http_requests_total[5m])

# 3. Anteil der HTTP-5xx-Fehler an allen Requests in Prozent
sum(rate(http_requests_total{status=~"5.."}[5m])) 
/ 
sum(rate(http_requests_total[5m])) * 100

# 4. Freier Arbeitsspeicher auf Linux-Nodes in Prozent
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

## 3. Grafana & Alerting in der Praxis

* **Grafana Dashboards:** Verbindet Prometheus (und weitere Quellen wie Loki oder CloudWatch) als *Data Source* und stellt Metriken über Graphen, Gauges und Tabellen dar. Bewährt haben sich die **Four Golden Signals** (Latenz, Traffic, Fehler, Sättigung).
* **Alerting Rules:** Statt manuell auf Dashboards zu starren, definieren wir Schwellenwerte als Code – erst wenn ein Zustand über eine definierte Dauer (`for: 5m`) anhält, feuert ein Alert.

### Beispiel: Prometheus Alert-Regel (`alerts.yml`)

```yaml
groups:
  - name: instance-health
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Instanz {{ $labels.instance }} ist nicht erreichbar"
          description: "Das Scrape-Target {{ $labels.job }} antwortet seit über 2 Minuten nicht."
```

## 4. Typische Stolperfallen & Best Practices

* **Alert Fatigue (Alarm-Müdigkeit):**
  Zu viele unkritische oder sofort feuernde Alerts führen dazu, dass Benachrichtigungen ignoriert werden. Lösung: Immer eine sinnvolle `for:`-Dauer setzen, nach Schweregrad (`warning` vs. `critical`) trennen und nur Alerts definieren, die konkretes Handeln erfordern.
* **Hohe Kardinalität bei Labels:**
  Dynamische Werte wie `user_id`, `request_id` oder volle URLs mit Query-Parametern als Prometheus-Labels erzeugen Millionen neuer Zeitreihen und überlasten den Arbeitsspeicher. Lösung: Labels auf feste, begrenzte Dimensionen beschränken (z. B. `method`, `status_code`, `environment`).
* **Fehlende Persistenz für Prometheus & Grafana:**
  Ohne PersistentVolume gehen beim Neustart des Containers alle historischen Metriken und selbst gebauten Dashboards verloren. Lösung: PVC für Prometheus-TSDB einbinden und Grafana-Dashboards als JSON im Git-Repository (*Dashboards as Code*) versionieren.

---

### Rückblick: Die komplette DevOps-Reihe im Überblick

1. **Teil 1:** DevOps Grundlagen – Lifecycle, Linux & Shell Scripting
2. **Teil 2:** Git, GitHub & Environment Management
3. **Teil 3:** Container-Basics – Docker & Docker Compose
4. **Teil 4:** Docker vertieft – Volumes, Networking, Registry & Zusammenspiel
5. **Teil 5:** CI/CD & Automatisierung – CI, GitHub Actions, AWS EC2 & CD
6. **Teil 6:** Kubernetes Grundlagen & Cluster-Architektur
7. **Teil 7:** Kubernetes vertieft – ConfigMaps, Secrets, Storage & Ingress
8. **Teil 8:** Infrastructure as Code (IaC) mit Terraform
9. **Teil 9:** Configuration Management mit Ansible
10. **Teil 10:** Monitoring & Observability – Prometheus, Grafana & Alerting{% endraw %}
