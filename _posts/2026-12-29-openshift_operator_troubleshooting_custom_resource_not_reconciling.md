---
title: "OpenShift Operator Troubleshooting: Why Is My Custom Resource Not Reconciling?"
date: 2026-12-29 08:01:00 +0100
categories: [DevOps, OpenShift & Kubernetes]
tags: [openshift, kubernetes, operators, olm, troubleshooting, rbac, crd, devops, sre]
lang: en
mermaid: true
---

> **TL;DR:** Your Operator Pod is `Running` and your ClusterServiceVersion (CSV) shows `Succeeded`—yet creating a Custom Resource (CR) produces no Pods, Services, or PVCs. This practical troubleshooting guide walks through the **Operator Reconciliation Loop**, the **top four root causes**, and a **step-by-step `oc` diagnostic checklist** to pinpoint and fix stalled Custom Resources fast.
> {: .prompt-info }

## 1. How the Operator Reconciliation Loop Works

A green CSV in Red Hat OpenShift only confirms that the **Operator Lifecycle Manager (OLM)** installed the Operator and started its controller pod. It does **not** guarantee that your **Custom Resource (CR)** is valid or that the controller has the permissions and dependencies required to act on it.

```mermaid
flowchart LR
    CR["1. Create / Update CR<br/>(Custom Resource)"] --> WATCH["2. Operator Controller<br/>(Watches CR Events)"]
    WATCH --> LOOP["3. Reconciliation Loop<br/>(Desired vs. Actual State)"]
    LOOP --> RES["4. Creates / Updates<br/>(Pods, Services, PVCs, Routes)"]
    RES -.->|"Status Conditions<br/>& Events"| CR
```

When everything is healthy, the controller continuously compares **Desired State** (your CR `spec`) against **Actual State** (cluster resources) and automatically creates or updates child resources.

## 2. Common Reasons a Custom Resource Fails to Reconcile

| Root Cause | What Happens | Typical Clue |
| :--- | :--- | :--- |
| **RBAC Permission Issue** | The Operator's ServiceAccount lacks `create`, `update`, or `watch` permissions on target resources | `Forbidden` / `cannot create resource` in Operator logs |
| **Missing Dependency** | A required `CRD`, `Secret`, `ConfigMap`, or `PVC` referenced by the CR does not exist | `not found` or `pending` status conditions |
| **Invalid CR `spec`** | Missing required fields, wrong API version, or typo in field names | Validation error in `oc describe` or controller logs |
| **Reconciliation Error** | Runtime failure while generating manifests, webhooks blocking creation, or API conflicts | Repeated stack traces / backoff errors in Operator logs |

## 3. Step-by-Step Troubleshooting Workflow

Follow these five checks in order whenever a Custom Resource sits idle:

### Step 1: Check CR Status & Conditions
Start with the Custom Resource itself—most well-written Operators write the exact failure reason into `.status.conditions`.

```bash
oc get <cr-kind> <cr-name> -n <namespace> -o yaml
oc describe <cr-kind> <cr-name> -n <namespace>
```

### Step 2: Verify the Operator Pod & OLM Health
Confirm the controller pod is actually `Running` and `Ready` (no `CrashLoopBackOff` or OOMKills) and check the CSV status.

```bash
oc get pods -n <operator-namespace>
oc get csv -n <operator-namespace>
```

### Step 3: Inspect Operator Controller Logs
The Operator logs reveal reconciliation errors, RBAC denials, and missing secrets immediately.

```bash
oc logs <operator-pod> -n <operator-namespace> --tail=100 -f
```

### Step 4: Check Namespace Events
If the Operator tried to create a child resource (like a `Pod` or `PVC`) and OpenShift rejected it due to **Security Context Constraints (SCC)**, quotas, or admission webhooks, it will appear in the namespace events.

```bash
oc get events -n <namespace> --sort-by='.lastTimestamp'
```

### Step 5: Validate CR `spec` & Dependencies
Compare your CR fields against the installed CustomResourceDefinition schema, and verify every referenced `Secret` or `ConfigMap` exists in the expected namespace.

```bash
oc explain <cr-kind>.spec
oc get secrets,configmaps,pvc -n <namespace>
```

> **Pro Tip — Stuck Deletions & Finalizers:** If a CR hangs in `Terminating` state instead of deleting, inspect `metadata.finalizers` via `oc get <cr-kind> <cr-name> -n <namespace> -o jsonpath='{.metadata.finalizers}'`. Operators attach finalizers to clean up external resources; if the controller pod is down, the CR will wait indefinitely until the controller recovers (or the finalizer is carefully cleared).
> {: .prompt-warning }

## 4. Quick `oc` Cheat Sheet

```bash
# List CRs in a namespace
oc get cr <name> -n <ns>

# Inspect CR spec, status, conditions & events
oc describe cr <name> -n <ns>

# Check Operator pod status
oc get pods -n <operator-ns>

# Stream Operator logs for reconcile errors
oc logs <operator-pod> -n <operator-ns>

# Review recent cluster/namespace events
oc get events -n <ns>
```

> **Key Takeaway:** The Operator reconciliation loop only succeeds when **three conditions** are met simultaneously: the **CR is valid**, all **dependencies exist**, and the Operator holds the right **RBAC permissions**.
> {: .prompt-tip }

> **Related Posts:** *Project 8 Step-by-Step Guide: GitLab CI/CD End-to-End to Red Hat OpenShift* and *Kubernetes Pod Internals & Scheduling Deep Dive*.
> {: .prompt-info }