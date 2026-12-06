---
title: "DevOps Lernpfad & Artikel-Index: Von den Grundlagen bis zur Produktion"
date: 2026-12-06 10:00:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [devops, roadmap, index, kubernetes, docker, terraform, ansible, cicd, gitops, devsecops]
mermaid: true
pin: true
---

> **TL;DR:** Dein zentraler Einstiegspunkt in die gesamte DevOps-Wissensbasis. Alle **10 Kernmodule**, **4 Deep-Dive-Guides**, die **Interview-Vorbereitung (DE & EN)** sowie das **Master-CheatSheet** in empfohlener Lernreihenfolge.

## Die DevOps-Roadmap im Überblick

```mermaid
flowchart LR
    P1["Phase 1: Fundament<br/>Linux, Git & Container<br/>(Teil 1 – 4)"] --> P2["Phase 2: Automatisierung<br/>CI/CD & GitOps<br/>(Teil 5 + GitOps)"]
    P2 --> P3["Phase 3: Orchestrierung<br/>Kubernetes, Helm & Security<br/>(Teil 6 – 7 + Deep Dives)"]
    P3 --> P4["Phase 4: Infrastruktur & Ops<br/>Terraform, Ansible & Monitoring<br/>(Teil 8 – 10 + Cloud Arch)"]
    P4 --> P5["Phase 5: Mastery<br/>Interview Guides & CheatSheet"]
```

## Phase 1: Fundament – Linux, Git & Container (Teil 1 bis 4)

Hier baust du das technische Fundament auf, ohne das weder CI/CD-Pipelines noch Kubernetes-Cluster zuverlässig betrieben werden können.

| Nr. | Thema | Schwerpunkte | Sprache |
| :--- | :--- | :--- | :--- |
| **Teil 1** | **DevOps Grundlagen – Lifecycle, Linux & Shell Scripting** | DevOps-Kultur, Linux-Dateisystem, Prozesse, Rechte, `systemd` & sichere Bash-Skripte. | DE |
| **Teil 2** | **Git, GitHub & Environment Management** | Branching-Strategien, Pull Requests, Merge vs. Rebase, Reverts & 12-Factor-Config. | DE |
| **Teil 3** | **Container-Basics – Docker & Docker Compose** | Images, `Dockerfile`, Container-Lifecycle, Port-Mapping & Multi-Container-Stacks. | DE |
| **Teil 4** | **Docker vertieft – Volumes, Networking & Registry** | Persistente Volumes, Bridge-Netzwerke, Multi-Stage Builds & Container Registries. | DE |

## Phase 2: Automatisierung – CI/CD & GitOps (Teil 5 + Deep Dive)

Sobald Anwendungen sauber paketiert sind, automatisierst du Build, Test, Security-Checks und Auslieferung.

| Nr. | Thema | Schwerpunkte | Sprache |
| :--- | :--- | :--- | :--- |
| **Teil 5** | **CI/CD & Automatisierung – GitHub Actions & AWS EC2** | Workflows, Jobs, Secrets, automatisierte Tests & Continuous Delivery auf EC2. | DE |
| **Deep Dive** | **GitOps: Deklaratives CD mit Kubernetes, ArgoCD & Flux** | Pull-basiertes Reconciliation-Modell, Single Source of Truth, Drift-Erkennung & Self-Healing. | DE |

## Phase 3: Container-Orchestrierung, Packaging & Security (Teil 6 & 7 + Deep Dives)

Für skalierbare Produktionsumgebungen orchestrierst du Container mit Kubernetes und sicherst den gesamten Lieferprozess ab.

| Nr. | Thema | Schwerpunkte | Sprache |
| :--- | :--- | :--- | :--- |
| **Teil 6** | **Kubernetes Grundlagen & Cluster-Architektur** | Control Plane (`etcd`, API Server, Scheduler), Worker Nodes, Pods, Deployments & Services. | DE |
| **Teil 7** | **Kubernetes vertieft – ConfigMaps, Secrets, Storage & Ingress** | Konfigurationstrennung, PersistentVolumes (PV/PVC), StatefulSets & HTTP/HTTPS-Ingress. | DE |
| **Deep Dive** | **Helm & Kustomize: Kubernetes Packaging & Configuration** | Parametrisierte Charts vs. Template-freie Overlays (`base` & `overlays`) für Multi-Stage-Deployments. | EN |
| **Deep Dive** | **DevSecOps & Container Security: Shifting Security Left** | Distroless-Images, Trivy CVE/IaC-Scans, SBOM, Cosign-Signaturen, RBAC & NetworkPolicies. | EN |

## Phase 4: Infrastructure as Code, Cloud & Observability (Teil 8 bis 10 + Deep Dive)

Infrastruktur reproduzierbar als Code aufbauen, Server konfigurieren und Produktivsysteme messbar machen.

| Nr. | Thema | Schwerpunkte | Sprache |
| :--- | :--- | :--- | :--- |
| **Teil 8** | **Infrastructure as Code (IaC) mit Terraform** | HCL-Syntax, `init` / `plan` / `apply`, Remote State (S3 + Locking) & Drift-Vermeidung. | DE |
| **Teil 9** | **Configuration Management mit Ansible** | Agentenlose SSH-Automatisierung, Inventories, idempotente Playbooks, Roles & Ansible Vault. | DE |
| **Teil 10** | **Monitoring & Observability – Prometheus, Grafana & Alerting** | Metrics, Logs & Traces, PromQL-Abfragen, Four Golden Signals & Alertmanager-Regeln. | DE |
| **Deep Dive** | **Cloud Architecture & Production Patterns (AWS + Terraform)** | Multi-AZ VPC-Design, Public/Private Subnets, NAT, IAM/OIDC, EKS/ECS, RDS & High Availability. | EN |

## Phase 5: Nachschlagewerk & Interview-Vorbereitung

Ideal zur gezielten Wiederholung vor technischen Interviews oder als schnelle Befehlsreferenz im Arbeitsalltag:

* **DevOps Master CheatSheet (English):** Alle wichtigen CLI-Befehle, PromQL-Muster und eine Quick-Troubleshooting-Matrix (*Symptom → Ursache → erster Debug-Befehl*).
* **DevOps Interview Questions & Antworten (Deutsch):** 25+ praxisnahe Szenario-Fragen mit Troubleshooting-Schritten und dem 4-Schritt-Antwortmuster.
* **DevOps Interview Questions & Answers: The Deep-Dive Guide (English):** 28+ tiefgehende Interview-Fragen inklusive GitOps, Helm/Kustomize und DevSecOps.

> **Empfohlene Lernstrategie:** Arbeite die Module der Reihe nach durch, baue parallel ein kleines Ende-zu-Ende-Projekt (*App → Docker → GitHub Actions → Terraform/AWS → Kubernetes/GitOps → Prometheus*) und nutze anschließend die Interview-Guides zum aktiven Selbsttest.
