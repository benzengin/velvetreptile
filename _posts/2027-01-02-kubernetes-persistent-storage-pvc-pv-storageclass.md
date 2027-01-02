---
title: "Kubernetes Persistent Storage: PVC, PV, StorageClass & the EBS CSI Driver"
date: 2027-01-02 10:00:00 +0100
categories: [Tech, Kubernetes, AWS]
tags: [kubernetes, storage, pvc, pv, storageclass, ebs, aws, devops]
toc: true
---
{% raw %}
Containers are temporary. Database data should not be.

If a Pod restarts, the container filesystem is wiped. If you run MySQL in a Pod without persistent storage, your data is gone on the next restart. That is the problem Kubernetes persistent storage solves.

This guide walks through the moving parts: PVC, PV, StorageClass, the AWS EBS CSI driver, and how they fit together.

---

## 1. The Moving Parts

### PersistentVolumeClaim (PVC)
A PVC is a request for storage. You specify the size and access mode, for example 10Gi.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-data
  namespace: database
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```

The PVC is what your Pod references. It does not provision anything by itself — it asks the cluster for storage.

### StorageClass
A StorageClass defines **how** storage is provisioned. It maps to a provisioner (for example, the AWS EBS CSI driver) and defines parameters like volume type and reclaim policy.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
```

Key fields:
- **provisioner** — which CSI driver creates the volume
- **parameters** — volume type, filesystem, IOPS
- **reclaimPolicy** — what happens to the volume when the PVC is deleted
- **volumeBindingMode** — when the volume is bound to a node

### AWS EBS CSI Driver
The EBS CSI driver is the provisioner that creates EBS volumes and attaches them to nodes. Without it, a StorageClass pointing to `ebs.csi.aws.com` cannot provision anything.

### PersistentVolume (PV)
A PV represents the actual volume in the cluster. When a PVC is bound, the PV is created by the provisioner (dynamic provisioning) or exists beforehand (static provisioning).

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  csi:
    driver: ebs.csi.aws.com
    volumeHandle: vol-0123456789abcdef0
```

With dynamic provisioning, you usually do not write the PV yourself — the StorageClass creates it.

### The Pod
The Pod mounts the PVC at a path, for example `/var/lib/mysql`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql
  namespace: database
spec:
  containers:
    - name: mysql
      image: mysql:8.0
      env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
      volumeMounts:
        - name: mysql-data
          mountPath: /var/lib/mysql
  volumes:
    - name: mysql-data
      persistentVolumeClaim:
        claimName: mysql-data
```

---

## 2. How the Pieces Fit Together

The flow looks like this:

1. You create a **PVC** requesting 10Gi.
2. The **StorageClass** tells Kubernetes which provisioner to use.
3. The **EBS CSI driver** creates an EBS volume and a **PV** in the cluster.
4. The **PVC** binds to the **PV**.
5. The **Pod** mounts the **PVC** at `/var/lib/mysql`.

When the Pod is deleted, the PVC and PV remain. When the Pod is recreated, it mounts the same PVC and sees the same data.

**Takeaway:** Deleting a Pod does not delete its PVC. But deleting the PVC can delete the data — depending on the reclaim policy.

---

## 3. Reclaim Policies: The Data Safety Switch

The reclaim policy on the StorageClass or PV determines what happens when the PVC is deleted:

- **Delete** — the PV and the underlying volume are deleted. Data is gone.
- **Retain** — the PV and the underlying volume are kept. You must clean them up manually.
- **Recycle** — deprecated; do not use.

For databases and critical data, use **Retain**. For ephemeral caches, **Delete** is fine.

**Takeaway:** If losing the data would hurt, use `Retain`.

---

## 4. Access Modes: What RWO, ROX, RWX Mean

- **ReadWriteOnce (RWO)** — the volume can be mounted by a single node.
- **ReadOnlyMany (ROX)** — mounted read-only by many nodes.
- **ReadWriteMany (RWX)** — mounted read-write by many nodes.

EBS volumes are **RWO** only. If you need RWX on AWS, you need EFS (with the EFS CSI driver) or another shared filesystem.

**Takeaway:** Do not request RWX for an EBS-backed PVC. It will not bind.

---

## 5. `volumeBindingMode`: WaitForFirstConsumer vs. Immediate

- **Immediate** — the volume is provisioned as soon as the PVC is created.
- **WaitForFirstConsumer** — the volume is provisioned when a Pod using the PVC is scheduled.

`WaitForFirstConsumer` is often better on AWS because it lets the scheduler pick a node in the same Availability Zone as the EBS volume. With `Immediate`, the volume may be provisioned in a different AZ than the Pod, and the Pod cannot schedule.

**Takeaway:** On AWS, prefer `WaitForFirstConsumer` for EBS-backed StorageClasses.

---

## 6. Common Storage Mistakes

- **No PVC for a database** — data is lost on Pod restart.
- **Using `Delete` reclaim policy for critical data** — deleting the PVC deletes the volume.
- **Requesting RWX for EBS** — it will not bind.
- **Using `Immediate` binding on AWS** — the volume may land in the wrong AZ.
- **No backup** — a PVC is not a backup. Use volume snapshots or database dumps.
- **Forgetting the CSI driver** — a StorageClass without a provisioner cannot provision anything.

**Takeaway:** A PVC protects data from Pod restarts. It does not protect data from deleted PVCs, wrong reclaim policies, or missing backups.

---

## 7. Backups: PVC Is Not a Backup

A PersistentVolume protects against Pod restarts. It does **not** protect against:

- A deleted PVC with `Delete` reclaim policy
- A corrupted database
- An accidental `DROP TABLE`
- A lost Availability Zone

For backups, use:
- **Volume snapshots** (CSI VolumeSnapshot)
- **Database dumps** (`mysqldump`, `pg_dump`) to object storage
- **Velero** for cluster-level backup and restore

**Takeaway:** PVC is persistence. Backup is a separate concern.

---

## Final Thoughts

Kubernetes persistent storage is a chain: PVC → StorageClass → provisioner → PV → Pod. Each link has a job, and each link can fail.

For a database, the safe pattern is: PVC with `ReadWriteOnce`, StorageClass with `Retain` and `WaitForFirstConsumer`, a CSI driver that actually provisions, and a backup strategy that does not depend on the PVC.

**What is the storage mistake you see most often in Kubernetes clusters?**
{% endraw %}
