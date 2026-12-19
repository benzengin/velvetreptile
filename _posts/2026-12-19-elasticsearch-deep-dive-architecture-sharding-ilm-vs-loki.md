---
title: "Elasticsearch Deep Dive for DevOps: Architecture, Sharding, ILM & When to Choose It vs. Grafana Loki"
date: 2026-12-19 09:26:00 +0100
categories: [DevOps, Observability & Data]
tags: [elasticsearch, elk, loki, observability, logging, search, sharding, docker, devops]
lang: en
mermaid: true
---

> **TL;DR:** While modern Kubernetes stacks often favor **Grafana Loki** for cost-efficient log aggregation, **Elasticsearch** remains a cornerstone across **full-text application search** and **enterprise ELK/EFK logging**. This practical DevOps guide breaks down **Elasticsearch architecture (nodes, indices, primary & replica shards)**, **Index Lifecycle Management (ILM)**, a head-to-head comparison with **Grafana Loki**, a local **Docker Compose lab**, and essential troubleshooting commands.
> {: .prompt-info }

## 1. Core Elasticsearch Architecture

Elasticsearch is a distributed, RESTful search and analytics engine built on top of **Apache Lucene**. Data is stored as JSON **documents**, organized into logical **indices**, and physically split across **shards** distributed over multiple cluster **nodes**:

```mermaid
flowchart TB
    CLIENT["Client / App / Log Shipper<br/>(REST API :9200)"] --> COORD["Coordinating / Ingest Node"]

    subgraph CLUSTER["Elasticsearch Cluster"]
        subgraph N1["Data Node 1"]
            P0["Index: logs-2026.12<br/>Primary Shard P0"]
            R1["Index: logs-2026.12<br/>Replica Shard R1"]
        end
        subgraph N2["Data Node 2"]
            P1["Index: logs-2026.12<br/>Primary Shard P1"]
            R0["Index: logs-2026.12<br/>Replica Shard R0"]
        end
    end

    COORD --> P0 & P1
    P0 -.->|"Sync Replication"| R0
    P1 -.->|"Sync Replication"| R1
```

### Key Concepts Every DevOps Engineer Should Know
* **Cluster & Nodes:** A single cluster runs across one or more nodes (Master-eligible, Data, Ingest, Coordinating).
* **Index:** A logical namespace for similar documents (e.g., `products` or `app-logs-2026.12`).
* **Primary & Replica Shards:** An index is split into primary shards for horizontal write scaling. Replica shards provide **high availability** and **read throughput**—never placed on the same node as their corresponding primary shard.
* **Inverted Index:** Unlike traditional SQL tables that scan rows, Lucene builds an inverted index mapping every token/word directly to the documents containing it—making full-text search blazingly fast.

## 2. Elasticsearch vs. Grafana Loki: Which Should You Choose?

| Criteria | Elasticsearch (ELK / EFK) | Grafana Loki (LGTM Stack) |
| :--- | :--- | :--- |
| **Primary Strength** | Full-text search, complex aggregations, relevance scoring, e-commerce search bars | Cost-efficient Kubernetes log aggregation & correlation with Prometheus/Tempo |
| **Indexing Strategy** | Indexes **every field** inside JSON documents (high RAM/disk overhead) | Indexes **only metadata labels** (`namespace`, `pod`, `app`), stores compressed log chunks |
| **Storage Backend** | Fast local SSD/NVMe disks attached to data nodes | Cheap object storage (Amazon S3, Azure Blob, GCS, MinIO) |
| **Operational Complexity** | Higher (JVM heap tuning, shard sizing, cluster state, ILM) | Lower (stateless/microservices architecture, native Grafana integration) |
| **Best Fit** | Application search engines, SIEM/security analytics, rich ad-hoc log queries | Cloud-native Kubernetes logging where cost and simplicity matter most |

## 3. Local Lab: Start Elasticsearch & Kibana via Docker Compose

Create `docker-compose.yml` to spin up a single-node Elasticsearch 8 instance with Kibana for hands-on testing (development only—security disabled for quick local queries):

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.3
    container_name: es-node01
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ports:
      - "9200:9200"
    volumes:
      - esdata:/usr/share/elasticsearch/data

  kibana:
    image: docker.elastic.co/kibana/kibana:8.15.3
    container_name: kibana
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch

volumes:
  esdata:
```

Start the stack and verify cluster health:

```bash
docker compose up -d
curl -s http://localhost:9200/_cluster/health?pretty
```

## 4. Essential REST API & Index Operations

```bash
# 1. Create an index with explicit shard settings
curl -X PUT "http://localhost:9200/products" -H 'Content-Type: application/json' -d '{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  }
}'

# 2. Index a JSON document
curl -X POST "http://localhost:9200/products/_doc" -H 'Content-Type: application/json' -d '{
  "name": "DevOps Handbook",
  "category": "books",
  "price": 39.90
}'

# 3. Run a full-text match query
curl -s -X GET "http://localhost:9200/products/_search?pretty" -H 'Content-Type: application/json' -d '{
  "query": {
    "match": {
      "name": "DevOps"
    }
  }
}'
```

## 5. Index Lifecycle Management (ILM) & Production Best Practices

Without automated retention policies, logging indices grow until disks fill up and the cluster switches to `read_only_allow_delete`. Always configure **ILM** with four clear phases:

1. **Hot:** Actively written and queried on fast SSD/NVMe nodes.
2. **Warm:** Read-only older indices rolled over and shrunk to fewer shards.
3. **Cold / Frozen:** Rarely queried archival data moved to cheaper storage or searchable snapshots.
4. **Delete:** Automatically purged once retention expires (e.g., 30 or 90 days).

> **Keep Shard Sizes Between 10 GB and 50 GB:** Too many tiny shards (*oversharding*) exhaust JVM heap memory on master and data nodes because every shard carries Lucene metadata overhead. Aim for fewer, larger shards instead of creating one index per day for low-volume services.
> {: .prompt-warning }

## 6. Quick Troubleshooting Cheat Sheet

```bash
# Check overall cluster health (green / yellow / red)
curl -s "http://localhost:9200/_cluster/health?pretty"

# List all indices sorted by size and check health/shard counts
curl -s "http://localhost:9200/_cat/indices?v&s=store.size:desc"

# Explain why a shard is unassigned (yellow/red cluster)
curl -s "http://localhost:9200/_cluster/allocation/explain?pretty"
```

### Common Cluster States
* **`green`:** All primary and replica shards are allocated and healthy.
* **`yellow`:** All primary shards are active (writes work), but one or more **replica** shards are unassigned—most common on single-node labs when `number_of_replicas >= 1`.
* **`red`:** At least one **primary** shard is missing or unassigned—immediate investigation required.

> **Related Posts:** *Project 5 Step-by-Step Guide: Full-Stack Observability with Prometheus, Loki, Tempo & Grafana (LGTM Stack)* and *Kubernetes Pod Internals & Scheduling Deep Dive*.
> {: .prompt-tip }
