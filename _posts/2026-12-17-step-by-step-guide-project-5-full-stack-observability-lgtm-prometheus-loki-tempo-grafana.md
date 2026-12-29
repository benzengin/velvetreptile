---
title: "Project 5 Step-by-Step Guide: Full-Stack Observability with Prometheus, Loki, Tempo & Grafana (LGTM Stack)"
date: 2026-12-17 08:20:00 +0100
categories: [DevOps, Observability & SRE]
tags: [observability, prometheus, loki, tempo, grafana, opentelemetry, sre, monitoring, tracing, portfolio-blueprint]
mermaid: true
---
{% raw %}

> **TL;DR:** This hands-on guide walks you through **Project 5** of the 2027 DevOps Portfolio Series: building a **Full-Stack Observability Platform** using the **LGTM Stack** (**L**oki for logs, **G**rafana for visualization, **T**empo for distributed tracing, and **P**rometheus for metrics) unified by the **OpenTelemetry Collector**. By the end, you will click a single slow trace in Grafana, jump directly to its exact container error logs in Loki, and correlate it with real-time Prometheus latency metrics.
{: .prompt-info }

## 1. Architecture & The Three Pillars of Observability

Monitoring tells you *when* a system is down; **Observability** tells you *why*. Instead of scattering metrics, logs, and traces across disconnected tools, this architecture sends all telemetry via **OTLP (OpenTelemetry Protocol)** to a single collector that fans signals out to specialized backends:

```mermaid
flowchart LR
    APP["Instrumented App<br/>(Node.js / Python / Go)"] -->|"OTLP gRPC :4317<br/>(Metrics, Logs, Traces)"| OTEL["OpenTelemetry Collector"]
    OTEL -->|"Remote Write / Scrape"| PROM["Prometheus<br/>(Metrics & SLO Alerts)"]
    OTEL -->|"OTLP / Push API"| LOKI["Grafana Loki<br/>(Structured JSON Logs)"]
    OTEL -->|"OTLP gRPC"| TEMPO["Grafana Tempo<br/>(Distributed Traces)"]
    PROM & LOKI & TEMPO --> GRAF["Grafana<br/>(Unified Trace ↔ Log ↔ Metric Correlation)"]
```

### Repository Structure

```text
lgtm-observability-blueprint/
├── otel/
│   └── otel-collector-config.yaml
├── prometheus/
│   ├── prometheus.yml
│   └── alerts.yml
├── loki/
│   └── loki-config.yaml
├── tempo/
│   └── tempo-config.yaml
├── grafana/
│   └── provisioning/
│       └── datasources/
│           └── datasources.yaml
├── docker-compose.yml
└── README.md
```

---

## 2. Step-by-Step Implementation

### Step 1: Configure the OpenTelemetry Collector

Create `otel/otel-collector-config.yaml` to ingest OTLP traffic over gRPC (`4317`) and HTTP (`4318`), batch telemetry efficiently, and export traces to Tempo, logs to Loki, and metrics to Prometheus:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true

  otlphttp/loki:
    endpoint: http://loki:3100/otlp

  prometheus:
    endpoint: 0.0.0.0:8889

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/loki]
```

### Step 2: Configure Prometheus & SLO Alerting Rules

Create `prometheus/prometheus.yml` to scrape metrics exposed by the OpenTelemetry Collector and Prometheus itself:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alerts.yml

scrape_configs:
  - job_name: "otel-collector"
    static_configs:
      - targets: ["otel-collector:8889"]

  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

Create `prometheus/alerts.yml` with an actionable **HTTP 5xx Error Rate SLO alert** (instead of noisy CPU spikes):

```yaml
groups:
  - name: slo_alerts
    rules:
      - alert: HighHttpErrorRate
        expr: |
          (
            sum(rate(http_server_requests_total{status_code=~"5.."}[5m]))
            /
            sum(rate(http_server_requests_total[5m]))
          ) > 0.02
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "HTTP 5xx error rate exceeds 2% SLO threshold"
          description: "Service error ratio is {{ $value | humanizePercentage }} over the last 5 minutes."
```

### Step 3: Configure Loki & Tempo Backends

Create `tempo/tempo-config.yaml` for lightweight local trace storage:

```yaml
server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317

storage:
  trace:
    backend: local
    local:
      path: /var/tempo/traces
    wal:
      path: /var/tempo/wal
```

Create `loki/loki-config.yaml` enabling native OTLP ingestion:

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
```

### Step 4: Auto-Provision Grafana Datasources (Trace ↔ Log Correlation)

Create `grafana/provisioning/datasources/datasources.yaml` so Grafana links Tempo traces directly to Loki logs using `trace_id`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    uid: prometheus
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    uid: loki
    url: http://loki:3100
    jsonData:
      derivedFields:
        - name: TraceID
          matcherRegex: '"trace_id":"([a-f0-9]+)"'
          url: "$${__value.raw}"
          datasourceUid: tempo

  - name: Tempo
    type: tempo
    uid: tempo
    url: http://tempo:3200
    jsonData:
      tracesToLogsV2:
        datasourceUid: loki
        filterByTraceID: true
        filterBySpanID: false
```

### Step 5: Launch the Complete LGTM Stack via Docker Compose

Create `docker-compose.yml`:

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    command: ["--config=/etc/otelcol/config.yaml"]
    volumes:
      - ./otel/otel-collector-config.yaml:/etc/otelcol/config.yaml:ro
    ports:
      - "4317:4317" # OTLP gRPC
      - "4318:4318" # OTLP HTTP
      - "8889:8889" # Prometheus exporter

  prometheus:
    image: prom/prometheus:latest
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./prometheus/alerts.yml:/etc/prometheus/alerts.yml:ro
    ports:
      - "9090:9090"

  loki:
    image: grafana/loki:3.1.1
    command: ["-config.file=/etc/loki/local-config.yaml"]
    volumes:
      - ./loki/loki-config.yaml:/etc/loki/local-config.yaml:ro
    ports:
      - "3100:3100"

  tempo:
    image: grafana/tempo:2.6.1
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./tempo/tempo-config.yaml:/etc/tempo.yaml:ro
    ports:
      - "3200:3200"

  grafana:
    image: grafana/grafana:11.2.0
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
    volumes:
      - ./grafana/provisioning/datasources/datasources.yaml:/etc/grafana/provisioning/datasources/datasources.yaml:ro
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
      - loki
      - tempo
```

Start the stack and verify all five containers are running:

```bash
docker compose up -d
docker compose ps
```

> **Production Security Reminder:** Anonymous Admin access in Grafana (`GF_AUTH_ANONYMOUS_ENABLED=true`) is strictly for local portfolio labs. In production, enforce SSO/OIDC authentication (Entra ID, Okta, or Keycloak) and configure S3/GCS object storage for Loki and Tempo retention.
{: .prompt-warning }

---

## 3. Verifying Your Observability Stack (Portfolio Demo Proof)

1. **Open Grafana:** Navigate to `http://localhost:3000` → **Connections → Data sources** and confirm **Prometheus**, **Loki**, and **Tempo** all show a green *"Data source is working"* badge.
2. **Send a Test OTLP Trace:** Run a quick `telemetrygen` container to emit synthetic traces:
   ```bash
   docker run --rm --network host ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest \
     traces --otlp-insecure --otlp-endpoint=localhost:4317 --traces=10
   ```
3. **Trace-to-Log Drilldown:** Open **Grafana → Explore → Tempo**, click any trace, and capture a screenshot showing the span waterfall and the **"Logs for this span"** button linked directly to Loki.

---

## 4. Common Troubleshooting Issues

* **Tempo or Loki fails to bind port on startup:** Verify no previous local instances are running on ports `3100`, `3200`, `4317`, or `9090` via `ss -tulpn`.
* **No metrics appearing in Prometheus:** Open `http://localhost:8889/metrics` directly to confirm the OpenTelemetry Collector is exporting Prometheus-formatted samples.
* **Clean Teardown:**
  ```bash
  docker compose down -v
  ```

> **Next in the Series:** **Project 6 Step-by-Step Guide: Multi-Tier Application Deployment Across Both AWS EKS and Azure AKS** — building portable Kubernetes manifests, Helm charts, and cloud-agnostic Ingress routing across two major cloud providers.
{: .prompt-tip }
{% endraw %}
