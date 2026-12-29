## title: "Kubernetes Deployment vs. StatefulSet: Same Pods, Different Rules"
date: 2026-12-29 09:16:00 +0100
categories: \[DevOps, Kubernetes\]
tags: \[kubernetes, deployment, statefulset, workloads, storage, headless-service, databases, devops\]
lang: en
mermaid: true

> **TL;DR:** Both `Deployment` and `StatefulSet` manage Pods—but with very different guarantees. **Deployments** treat Pods as interchangeable cattle (ideal for stateless APIs and frontends), while **StatefulSets** give every Pod a stable identity, ordered rollout/scaling, and dedicated persistent storage (ideal for databases and clustered state).
> {: .prompt-info }

## 1. Architectural Differences at a Glance

```
flowchart LR
    subgraph DEP["Deployment (Stateless / Cattle)"]
        D_CTRL["Deployment Controller"] --> D_RS["ReplicaSet"]
        D_RS --> DP1["api-7c9d4b..."]
        D_RS --> DP2["api-8f2a1c..."]
        D_SVC["ClusterIP Service"] --> DP1
        D_SVC --> DP2
    end

    subgraph STS["StatefulSet (Stateful / Named Identity)"]
        S_CTRL["StatefulSet Controller"] --> SP0["db-0<br/>(PVC: data-db-0)"]
        S_CTRL --> SP1["db-1<br/>(PVC: data-db-1)"]
        S_SVC["Headless Service<br/>(clusterIP: None)"] -.->|"db-0.db.ns.svc"| SP0
        S_SVC -.->|"db-1.db.ns.svc"| SP1
    end

```

## 2. Deployment vs. StatefulSet Comparison

| Dimension | `Deployment` | `StatefulSet` | 
| ----- | ----- | ----- | 
| **Pod Identity** | Random hash suffix; interchangeable | Deterministic ordinal name (`db-0`, `db-1`, `db-2`) | 
| **Network DNS** | Routed via Service IP; no fixed Pod DNS | Headless Service + stable per-Pod DNS entries | 
| **Storage Binding** | Shared Pod template; not bound to ordinal PVC | `volumeClaimTemplates` binds each PVC to its index | 
| **Rollout & Scaling** | Parallel rolling updates (`maxSurge` / `maxUnavailable`) | Ordered by default (`0` → `N-1`), unless `podManagementPolicy: Parallel` | 
| **Best Fit** | Stateless web apps, REST/gRPC APIs, workers | PostgreSQL, MySQL, Kafka, ZooKeeper, Elasticsearch | 

## 3. Production YAML Examples

### Stateless Workload: `Deployment`

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout-api
  template:
    metadata:
      labels:
        app: checkout-api
    spec:
      containers:
        - name: api
          image: ghcr.io/your-org/checkout-api:1.4.2
          ports:
            - containerPort: 8080

```

### Stateful Workload: `StatefulSet` + Headless Service

```
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
      name: pg
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless
  replicas: 2
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: db
          image: postgres:16
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 50Gi

```

## 4. Operational Caveats to Keep in Mind

* **Storage is not high availability:** A `StatefulSet` keeps `db-0` attached to `data-db-0` across rescheduling, but replication topology, failover, and quorum still depend on the database engine or operator.

* **Backups remain mandatory:** Pair `StatefulSet` workloads with tested snapshots and restore drills—see *Kubernetes Backup & Disaster Recovery: etcd Snapshots vs. Velero*.

* **Managed databases are still valid:** For many teams, offloading relational databases to RDS/Cloud SQL while keeping stateless services in `Deployment` reduces operational toil.

> **Rule of Thumb:** Stateless app? Use a **`Deployment`**. Database or quorum cluster? Use a **`StatefulSet`**—and verify your backup/restore runbooks before going to production.
> {: .prompt-tip }

> **Related Posts:** *Kubernetes Backup & Disaster Recovery: etcd Snapshots vs. Velero* and *How to Debug a Stuck Kubernetes Rollout: Image Pulls, Probes, Scheduling & Recovery*.
> {: .prompt-info }
