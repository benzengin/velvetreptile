---
title: "Architektur-Blueprint: AI-Ready Multi-Tenant SaaS-Plattformen auf Amazon EKS (GitOps & Agentic Workloads)"
date: 2026-12-14 09:10:00 +0100
lang: de
categories: [DevOps, Kubernetes]
tags: [aws, eks, kubernetes, multi-tenancy, gitops, argocd, karpenter, ai-workloads, saas, devops]
mermaid: true
---
{% raw %}

> **TL;DR:** Wie entwirft man eine skalierbare **Multi-Tenant SaaS-Plattform auf Amazon EKS**, die klassische Microservices und **Agentic AI Workloads** sicher betreibt? Dieser Architektur-Blueprint zeigt dir die drei entscheidenden Bausteine: **strikte Tenant-Isolation** (*Namespaces, NetworkPolicies, EKS Pod Identity, ResourceQuotas*), **deklaratives GitOps-Onboarding** (*Argo CD ApplicationSets*) sowie **elastische Skalierung** (*Karpenter & KEDA*) für bursty KI-Agenten.
{: .prompt-info }

## 1. Warum Agentic AI Workloads besondere Anforderungen an EKS stellen

Klassische Web-APIs weisen meist gleichmäßige Lastkurven und kurze Request-Antwort-Zyklen auf. **Agentic AI Workloads** (autonome KI-Agenten, die mehrstufige Tool-Calls, Code-Ausführung, RAG-Abfragen und LLM-Aufrufe orchestrieren) verhalten sich grundlegend anders:

* **Bursty & unvorhersehbare Lastspitzen:** Ein einzelner Nutzer-Trigger kann dutzende parallele Sub-Agenten und Tool-Container starten.
* **Erhöhte Sicherheitsanforderungen:** Wenn Agenten Code ausführen oder externe APIs und Mandantendaten abrufen, muss ein Ausbruch (*Noisy Neighbor* oder *Cross-Tenant Data Leak*) technisch ausgeschlossen sein.
* **Heterogene Compute-Profile:** Während Orchestrierungs-Services auf Standard-CPU-Nodes laufen, benötigen Embedding-, Inference- oder Sandbox-Tasks spezielle Node-Pools.

```mermaid
flowchart TB
    GIT["Git Repository (Single Source of Truth)<br/>Tenant Configs, Policies & Helm Charts"] -->|"Sync / Drift-Heilung"| ARGO["Argo CD (ApplicationSet Controller)"]
    ARGO -->|"Automatisiertes Onboarding"| T_A["Namespace: tenant-alpha<br/>NetworkPolicy + ResourceQuota + Pod Identity"]
    ARGO -->|"Automatisiertes Onboarding"| T_B["Namespace: tenant-beta<br/>NetworkPolicy + ResourceQuota + Pod Identity"]
    T_A & T_B -->|"Skalierung bei Agent-Bursts"| KARP["Karpenter & KEDA<br/>Elastisches Node- & Pod-Autoscaling"]
    T_A -.->|"IAM Role Tenant A"| AWS_A["Isolierte Tenant-A Ressourcen<br/>(S3 Prefix, DynamoDB, Bedrock / Secrets)"]
    T_B -.->|"IAM Role Tenant B"| AWS_B["Isolierte Tenant-B Ressourcen<br/>(S3 Prefix, DynamoDB, Bedrock / Secrets)"]
```

## 2. Die vier Architektur-Säulen einer AI-Ready SaaS-Plattform

| Säule | Kubernetes / AWS Bausteine | Ziel in der Multi-Tenant-Plattform |
| :--- | :--- | :--- |
| **1. Tenant Isolation** | Namespaces, `NetworkPolicy` (Cilium/Calico), `ResourceQuota`, `LimitRange` | Verhindert gegenseitige Störungen (*Noisy Neighbor*) sowie unautorisierten Netzwerkverkehr zwischen Mandanten. |
| **2. Cloud-Identität pro Tenant** | **EKS Pod Identity** (oder IRSA) | Jeder Mandant nutzt eigene IAM-Berechtigungen für Amazon S3, Secrets Manager oder Amazon Bedrock. |
| **3. GitOps Tenant Onboarding** | **Argo CD `ApplicationSet`**, Helm / Kustomize | Neues Tenant-Setup per Git-Pull-Request in Sekunden – vollständig reproduzierbar und auditierbar. |
| **4. Elastische Skalierung** | **KEDA** (Event-Driven) + **Karpenter** (Node Provisioning) | Skaliert Agent-Worker auf Basis von Queue-Tiefe/Token-Last und provisioniert passende EC2-Nodes in Sekunden. |

## 3. Praxis-Umsetzung: Isolation, GitOps & Autoscaling

### Schritt 1: Tenant-Isolation mit ResourceQuota & NetworkPolicy

Für jeden Mandanten wird eine harte Ressourcen-Obergrenze sowie eine **Default-Deny-Netzwerkrichtlinie** definiert, damit Pods aus `tenant-alpha` niemals direkt mit Pods aus `tenant-beta` kommunizieren können:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-compute-quota
  namespace: tenant-alpha
spec:
  hard:
    requests.cpu: "16"
    requests.memory: 32Gi
    limits.cpu: "32"
    limits.memory: 64Gi
    pods: "50"
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-cross-tenant
  namespace: tenant-alpha
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector: {} # Nur Pods innerhalb desselben Tenant-Namespaces
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
  egress:
    - to:
        - podSelector: {}
    - to: # DNS-Auflösung im Cluster erlauben
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
    - to: # HTTPS nach außen (z. B. AWS APIs / LLM Endpoints)
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8 # Internes VPC-Netzwerk blockieren
      ports:
        - protocol: TCP
          port: 443
```

### Schritt 2: Automatisiertes Tenant-Onboarding mit Argo CD `ApplicationSet`

Statt neue Mandanten manuell per `kubectl` anzulegen, reicht ein neuer Eintrag im Git-Repository (`tenants/tenant-alpha.yaml`, `tenants/tenant-beta.yaml`). Das Argo CD `ApplicationSet` rollt automatisch alle benötigten Ressourcen aus:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: saas-tenant-onboarding
  namespace: argocd
spec:
  generators:
    - git:
        repoURL: https://github.com/myorg/eks-saas-platform.git
        revision: main
        files:
          - path: "tenants/*.yaml"
  template:
    metadata:
      name: "tenant-{{tenant.name}}"
    spec:
      project: saas-tenants
      source:
        repoURL: https://github.com/myorg/eks-saas-platform.git
        targetRevision: main
        path: charts/tenant-stack
        helm:
          valueFiles:
            - "../../tenants/{{tenant.name}}.yaml"
      destination:
        server: https://kubernetes.default.svc
        namespace: "tenant-{{tenant.name}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

### Schritt 3: Elastisches Node-Provisioning mit Karpenter für Agent-Bursts

Wenn mehrere KI-Agenten gleichzeitig anspringen und neue Pods starten, provisioniert **Karpenter** passgenaue EC2-Instanzen (inklusive Spot-Kapazität und Konsolidierung bei sinkender Last):

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: agentic-workloads
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64", "arm64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 60s
```

## 4. Drei Stufen der Multi-Tenancy: Wann wählt man welches Modell?

Je nach Compliance- und Sicherheitsanforderungen deiner SaaS-Kunden lässt sich das Isolationsmodell auf EKS abstufen:

| Isolationsmodell | Technische Umsetzung auf EKS | Geeignet für |
| :--- | :--- | :--- |
| **1. Pooled (Soft Multi-Tenancy)** | Geteilte Namespaces, logische Trennung auf Anwendungsebene (`tenant_id` in DB/Token) | Kostenoptimierte Freemium- & Standard-Tarife mit geringen Compliance-Hürden |
| **2. Namespace- & Node-Isoliert (Hybrid)** | Eigener Namespace, `NetworkPolicy`, `EKS Pod Identity` + dedizierte `NodePools` (Taints/Tolerations) | **Standard für B2B-SaaS & Agentic Workloads** (optimaler Mix aus Sicherheit & Effizienz) |
| **3. Siloed (Hard Multi-Tenancy)** | Dedizierter EKS-Cluster pro Enterprise-Kunde (verwaltet über Argo CD Multi-Cluster) | Stark regulierte Branchen (FinTech, Healthcare, Enterprise-Verträge) |

> **Wichtige Sicherheitsregel für Agentic Workloads:** Wenn KI-Agenten dynamisch generierten Code oder Shell-Befehle ausführen, reicht ein Standard-Container nicht aus. Nutze dafür isolierte Sandbox-Runtimes wie **Kata Containers**, **gVisor** oder **AWS Firecracker** sowie strikte Egress-Regeln, damit kein Agent auf das AWS Instance Metadata Service (`169.254.169.254`) oder interne Cluster-Dienste zugreifen kann.
{: .prompt-warning }

> **Verwandte Artikel:** *DevSecOps & GitOps Mega-Projekt auf AWS EKS mit Jenkins, SonarQube, Trivy & Argo CD*, *End-to-End Kubernetes Project Blueprint auf AWS EKS* sowie *Das komplette Kubernetes-Ökosystem: Die 18 wichtigsten Cloud-Native-Tools für Produktion*.
{: .prompt-tip }
{% endraw %}
