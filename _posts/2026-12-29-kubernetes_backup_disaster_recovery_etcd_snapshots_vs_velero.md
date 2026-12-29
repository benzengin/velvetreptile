---
title: "Kubernetes Backup & Disaster Recovery: etcd Snapshots vs. Velero"
date: 2026-12-29 08:31:00 +0100
categories: [DevOps, Kubernetes]
tags: [kubernetes, disaster-recovery, backup, etcd, velero, sre, platform-engineering, devops]
lang: en
mermaid: true
---

> **TL;DR:** A Kubernetes backup is only useful when you can actually restore it. Cluster state (**control plane**) and application data (**namespaces, manifests & Persistent Volumes**) require different recovery strategies. This guide breaks down **etcd snapshots** vs. **Velero**, with a Mermaid DR architecture diagram, ready-to-run `etcdctl` and `velero` commands, and a practical restore-testing checklist.
> {: .prompt-info }

## 1. Two Layers of Kubernetes Disaster Recovery

When a production cluster goes down, you quickly realize that backing up Kubernetes isn't a single tool—it's two distinct layers:

```mermaid
flowchart LR
    subgraph CP["Control Plane Layer"]
        ETCD["etcd Database<br/>(Cluster State & API Objects)"]
    end

    subgraph APP["Application & Data Layer"]
        RES["Namespaces, Deployments,<br/>ConfigMaps, Secrets, CRDs"]
        PV["Persistent Volumes (PVs)<br/>(Databases & Stateful Data)"]
    end

    ETCD -->|"etcdctl snapshot save"| SNAP["Control-Plane Snapshot<br/>(Encrypted Off-Cluster Storage)"]
    RES -->|"velero backup create"| S3["Object Storage Bucket<br/>(S3 / Azure Blob / GCS)"]
    PV -->|"CSI Volume Snapshot /<br/>Velero File-System Backup"| S3

    SNAP -.->|"Full Cluster Recovery"| DR1["Restored Control Plane"]
    S3 -.->|"Granular / Cross-Cluster Restore"| DR2["Restored Apps & Data"]
```

## 2. etcd Snapshots vs. Velero at a Glance

| Aspect | **etcd Snapshots** | **Velero** |
| :--- | :--- | :--- |
| **Primary Scope** | Full Kubernetes control-plane state (all API objects) | Applications, namespaces, CRDs, and Persistent Volumes |
| **Granularity** | All-or-nothing (full cluster restore) | Granular (single namespace, label selector, or cluster-wide) |
| **Persistent Volume Data** | ❌ **No** — metadata only, not volume contents | ✅ **Yes** — via CSI snapshots or file-system backup (Kopia/Restic) |
| **Cross-Cluster Migration** | ❌ Not designed for partial/cross-version moves | ✅ Ideal for cluster upgrades, DR regions, and migrations |
| **Managed K8s (EKS / AKS / GKE)** | Managed by cloud provider (no direct etcd access) | ✅ Standard choice for workload & PV backups |

> **Why Many Teams Use Both:** On self-managed Kubernetes (`kubeadm`, bare-metal, OpenShift), **etcd snapshots** protect the control plane itself, while **Velero** protects stateful application data and enables fast, granular restores without rebuilding the entire cluster.
> {: .prompt-tip }

## 3. Control-Plane Backups with `etcdctl`

On self-managed clusters where you control etcd, schedule automated, encrypted snapshots shipped **off the control-plane nodes**:

```bash
# 1. Take an etcd snapshot
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot-$(date +%F).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# 2. Verify snapshot integrity (never skip this!)
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot-$(date +%F).db --write-out=table
```

To restore an etcd snapshot during a full cluster recovery:

```bash
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot-2026-12-29.db \
  --data-dir=/var/lib/etcd-restored
```

## 4. Application & Volume Backups with Velero

Velero runs inside your cluster, snapshots Kubernetes manifests to object storage (S3, Azure Blob, GCS, MinIO), and coordinates Persistent Volume snapshots.

```bash
# 1. Create an on-demand backup of a specific namespace (including PVs)
velero backup create orders-backup-20261229 \
  --include-namespaces orders \
  --default-volumes-to-fs-backup \
  --ttl 720h

# 2. Check backup status and verify no partial errors occurred
velero backup describe orders-backup-20261229 --details

# 3. Schedule a daily automated backup at 02:00 UTC
velero schedule create daily-production-backup \
  --schedule="0 2 * * *" \
  --include-namespaces orders,payments,identity \
  --ttl 720h
```

To test a **non-destructive restore** into a separate namespace:

```bash
# Restore into an isolated namespace to validate safely
velero restore create orders-drill-20261229 \
  --from-backup orders-backup-20261229 \
  --namespace-mappings orders:orders-restore-test

# Watch restore progress
velero restore describe orders-drill-20261229 --details
```

> **Database Consistency Warning:** Raw volume snapshots taken mid-write can leave databases in a crash-recovery state. Use **Velero Pre/Post Backup Hooks** (e.g., `fsfreeze`, `pg_dump`, or database-native operators) to guarantee application-consistent backups for PostgreSQL, MySQL, or Elasticsearch.
> {: .prompt-warning }

## 5. Restore-Testing Checklist

**An untested backup is just an assumption.** Run these checks during regular DR drills:

- **Off-cluster storage:** Are backups stored in a separate region/account from the primary cluster?
- **Encryption keys:** Are KMS keys, Vault unseal keys, or Sealed Secrets certificates also backed up safely?
- **StorageClass mapping:** Does the DR cluster have matching `StorageClasses` (or Velero `ConfigMap` mappings)?
- **GitOps interaction:** If Argo CD or Flux manages the cluster, pause auto-sync during a DR restore so it doesn't overwrite restored state.
- **Measure RTO & RPO:** Track how long the restore actually took (**RTO**) and how much data was lost (**RPO**) against your SLA.

> **Key Takeaway:** Don't just schedule backups—**regularly test your restores**. Whether it's an **etcd snapshot** for your control plane or **Velero** for your workloads and Persistent Volumes, confidence comes from proven recovery drills.
> {: .prompt-info }

> **Related Posts:** *How to Debug a Stuck Kubernetes Rollout: Image Pulls, Probes, Scheduling & Recovery* and *Kubernetes Network Security: Network Policies, Calico/Cilium, TLS & Zero Trust Networking*.
> {: .prompt-tip }
