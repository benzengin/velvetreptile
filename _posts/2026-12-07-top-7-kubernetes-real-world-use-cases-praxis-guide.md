---
title: "Top 7 Kubernetes Real-World Use Cases: Architektur, Autoscaling & Troubleshooting"
date: 2026-12-07 09:00:00 +0100
lang: de
categories: [DevOps, Kurs-Notizen]
tags: [kubernetes, k8s, troubleshooting, autoscaling, gitops, namespaces, security, devops]
mermaid: true
---

> **TL;DR:** Sieben zentrale Kubernetes-Anwendungsfälle aus dem Produktivbetrieb in einem kompakten Praxis-Guide – von **Liveness Probes**, **HPA & Cluster Autoscaling** sowie **Deployments & Services** über **Multi-Cluster GitOps**, **OOMKilled & ImagePullBackOff Troubleshooting** und **Namespace-Absicherung** bis hin zu **Air-Gapped Kubernetes Deployments**.
{: .prompt-info }

## Überblick: Die 7 wichtigsten Real-World Use Cases

```mermaid
flowchart TB
    K8S["Kubernetes Production<br/>Real-World Use Cases"]
    K8S --> UC1["1. Liveness & Readiness Probes<br/>(Self-Healing)"]
    K8S --> UC2["2. HPA & Cluster Autoscaler<br/>(Elastische Skalierung)"]
    K8S --> UC3["3. Deployments & Services<br/>(Rollouts & Traffic-Routing)"]
    K8S --> UC4["4. Multi-Cluster GitOps<br/>(Skalierbares CD)"]
    K8S --> UC5["5. OOMKilled & ImagePullBackOff<br/>(Root-Cause Troubleshooting)"]
    K8S --> UC6["6. Namespace Isolation<br/>(RBAC, Quotas & NetworkPolicies)"]
    K8S --> UC7["7. Air-Gapped Deployments<br/>(Offline-Cluster & Mirroring)"]
```

---

## 1. Kubernetes Liveness Probes: Self-Healing richtig konfigurieren

Ein laufender Container-Prozess (`PID 1`) bedeutet noch lange nicht, dass die Anwendung tatsächlich noch Anfragen verarbeiten kann (z. B. bei einem Deadlock, hängenden Thread-Pool oder blockierten Datenbank-Verbindungen). **Liveness Probes** erkennen genau solche Zustände und starten den Container automatisch neu.

### Zusammenspiel der drei Probe-Typen

* **`startupProbe`:** Schützt langsam startende Anwendungen (z. B. Java/Spring Boot) während der Initialisierung, bevor Liveness- und Readiness-Checks greifen.
* **`readinessProbe`:** Steuert, ob der Pod Traffic über den Kubernetes-`Service` erhält (schlägt sie fehl, wird die Pod-IP aus den `Endpoints` entfernt – **ohne** Neustart).
* **`livenessProbe`:** Prüft, ob die Anwendung intern noch gesund ist (schlägt sie fehl, startet das `kubelet` den Container neu).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: payment-api
  template:
    metadata:
      labels:
        app: payment-api
    spec:
      containers:
        - name: api
          image: ghcr.io/example/payment-api:1.4.0
          ports:
            - containerPort: 8080
          startupProbe:
            httpGet:
              path: /healthz/startup
              port: 8080
            failureThreshold: 30
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /healthz/ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /healthz/live
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20
            failureThreshold: 3
```

> **Wichtige Best Practice:** Prüfe in der `livenessProbe` **keine** externen Abhängigkeiten wie die Datenbank! Wenn die Datenbank kurz ausfällt, würden sonst alle App-Pods gleichzeitig neu gestartet und verursachen eine *Cascading Failure*-Schleife. Externe Abhängigkeiten gehören in die `readinessProbe`.
{: .prompt-warning }

---

## 2. Kubernetes Autoscaling: HPA & Cluster Autoscaler im Zusammenspiel

Elastische Skalierung in Kubernetes arbeitet auf **zwei Ebenen**, die erst zusammen ihre volle Wirkung entfalten:

```mermaid
flowchart LR
    LOAD["Steigende Last<br/>(CPU / RAM / Custom Metrics)"] --> HPA["1. Horizontal Pod Autoscaler (HPA)<br/>Erhöht Pod-Replicas"]
    HPA --> PENDING["Pods im Status 'Pending'<br/>(Node-Kapazität erschöpft)"]
    PENDING --> CA["2. Cluster Autoscaler / Karpenter<br/>Provisioniert neue Worker Nodes"]
    CA --> RUNNING["Neue Pods werden eingeplant<br/>(Status 'Running')"]
```

1. **Horizontal Pod Autoscaler (HPA):** Skaliert die Anzahl der Pod-Replicas dynamisch anhand von CPU-, Memory- oder Custom-Metriken (z. B. HTTP-Requests pro Sekunde). Voraussetzung: Im Container müssen `resources.requests` definiert sein und der `metrics-server` muss laufen.
2. **Cluster Autoscaler (oder Karpenter):** Beobachtet unschedulable Pods (`Pending`, weil keine CPU/RAM mehr auf vorhandenen Nodes frei ist) und skaliert die darunterliegenden Cloud-Worker-Nodes (z. B. AWS EC2 Auto Scaling Groups) hoch – bzw. baut unterausgelastete Nodes nach einer Wartezeit wieder ab.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payment-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## 3. Deployments & Services: Pods deklarativ verwalten und erreichbar machen

Ein einzelner Pod ist vergänglich (`ephemeral`): Bei einem Node-Ausfall oder Deployment-Update erhält der neue Pod eine neue IP-Adresse. Deshalb verwaltet man Workloads über **Deployments** und abstrahiert den Netzwerkzugriff über **Services**.

* **Deployment:** Steuert ein `ReplicaSet`, sorgt für die gewünschte Anzahl an Replicas (`spec.replicas`) und ermöglicht unterbrechungsfreie **Rolling Updates** (`maxUnavailable: 0`, `maxSurge: 1`) sowie sofortige Rollbacks (`kubectl rollout undo`).
* **Service:** Bietet eine stabile virtuelle Cluster-IP und einen internen DNS-Namen (`<service>.<namespace>.svc.cluster.local`) und verteilt Anfragen per Label-Selector (`spec.selector`) auf alle gesunden Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-api-svc
spec:
  type: ClusterIP   # ClusterIP (intern), NodePort oder LoadBalancer (extern)
  selector:
    app: payment-api
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

---

## 4. Was bei Multi-Cluster GitOps-Setups zuerst bricht

GitOps mit **ArgoCD** oder **Flux** funktioniert auf einem einzelnen Cluster meist reibungslos. Sobald Teams jedoch auf Dutzende Cluster (`dev`, `staging`, `prod-eu`, `prod-us`, Edge-Cluster) skalieren, treten typische Engpässe auf:

| Typischer Bruchpunkt | Warum es passiert | Bewährte Gegenmaßnahme |
| :--- | :--- | :--- |
| **Repo- & Config-Explosion** | Copy-Paste von Manifesten pro Cluster führt zu unübersichtlichen Verzeichnissen und Drift. | **ApplicationSets** (ArgoCD) mit Cluster-Generatoren und **Kustomize Overlays** nutzen. |
| **Secret-Synchronisation** | Jedes Cluster benötigt eigene Credentials/Zertifikate, die nicht im Klartext in Git liegen dürfen. | **External Secrets Operator (ESO)** pro Cluster an AWS Secrets Manager / Vault anbinden. |
| **Controller-Überlastung & API-Rate-Limits** | Ein zentraler ArgoCD-Controller pollt zu viele Repos/Cluster gleichzeitig und drosselt die Git- oder K8s-API. | Sharding für den Application Controller aktivieren, Webhooks statt Polling nutzen und Sync-Intervalle staffeln. |
| **Netzwerk- & RBAC-Drift zwischen Clustern** | Neue Cluster werden ohne einheitliche NetworkPolicies, Ingress-Controller oder RBAC-Rollen ausgerollt. | Zentrale **Cluster-Bootstrap-Repos** (App-of-Apps Pattern) für Add-ons und Baseline-Policies erzwingen. |

---

## 5. `OOMKilled` und `ImagePullBackOff` systematisch beheben

Diese beiden Statusmeldungen gehören zu den häufigsten Fehlerbildern im Kubernetes-Alltag – und lassen sich mit einem klaren Playbook schnell lösen:

### Fall A: `OOMKilled` (Exit Code `137`)

* **Ursache:** Ein Container verbraucht mehr Arbeitsspeicher als in `resources.limits.memory` erlaubt (oder der gesamte Worker Node gerät unter Speicherdruck), woraufhin der Linux-Kernel **OOM-Killer** den Prozess sofort beendet.
* **Diagnose:**
  ```bash
  kubectl describe pod <pod-name> -n <namespace>   # Prüfe "Last State: Terminated / Reason: OOMKilled"
  kubectl top pod <pod-name> -n <namespace>        # Aktuellen Speicherverbrauch prüfen
  kubectl logs <pod-name> --previous -n <namespace>
  ```
* **Lösung:**
  1. `resources.limits.memory` realistisch anheben (und `requests.memory` passend dimensionieren).
  2. Bei Laufzeitumgebungen wie Java (`-XX:MaxRAMPercentage=75.0`) oder Node.js (`--max-old-space-size`) das Heap-Limit an das Container-Memory-Limit anpassen, damit die Runtime rechtzeitig Garbage Collection ausführt.
  3. Anwendung auf Memory Leaks profilen.

### Fall B: `ImagePullBackOff` / `ErrImagePull`

* **Ursache:** Das `kubelet` auf dem Worker Node kann das Container-Image nicht aus der Registry laden.
* **Diagnose:**
  ```bash
  kubectl describe pod <pod-name> -n <namespace>   # Ganz unten unter "Events:" steht die exakte Fehlermeldung
  ```
* **Häufigste Ursachen & Lösungen:**
  1. **Tippfehler in Image-Name oder Tag:** Image-URI und Tag in der Registry verifizieren (`latest` vermeiden!).
  2. **Fehlende Registry-Authentifizierung (`401 Unauthorized` / `403 Forbidden`):** `imagePullSecret` erstellen und im Pod oder `ServiceAccount` hinterlegen – bzw. auf AWS EKS die IAM-Rolle der Worker Nodes (`AmazonEC2ContainerRegistryReadOnly`) prüfen.
  3. **Netzwerk-/Firewall-Blockade:** Egress-Zugriff zur Container-Registry (NAT Gateway, Proxy, DNS) prüfen.

---

## 6. Kubernetes mit Namespaces effektiv schützen & isolieren

Ein **Namespace** allein ist zunächst nur eine logische Gruppierung – **ohne zusätzliche Policies können Pods aus verschiedenen Namespaces weiterhin frei miteinander kommunizieren** und unbegrenzt Cluster-Ressourcen verbrauchen. Echte Mandanten- und Umgebungstrennung entsteht erst durch die Kombination aus vier Bausteinen:

1. **RBAC (`Role` & `RoleBinding`):** Berechtigungen strikt auf den jeweiligen Namespace begrenzen statt `ClusterRoleBindings` zu vergeben.
2. **ResourceQuotas & LimitRanges:** Verhindern, dass ein einzelnes Team oder ein fehlerhaftes Deployment sämtliche CPU- und RAM-Ressourcen des Clusters erschöpft.
3. **NetworkPolicies (Default-Deny):** Eingehenden und ausgehenden Traffic zwischen Namespaces standardmäßig blockieren und nur gezielt erlauben.
4. **Pod Security Standards (PSS):** Über Namespace-Labels (`pod-security.kubernetes.io/enforce: restricted`) privilegierte Container und Root-Execution unterbinden.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: finance-prod
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: finance-quota
  namespace: finance-prod
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: finance-prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

---

## 7. Kubernetes in Air-Gapped Networks deployen

In hochsensiblen Umgebungen (Finanzsektor, Verteidigung, Industrieanlagen, On-Premises-Rechenzentren) haben Kubernetes-Cluster **keinen direkten Zugang zum Internet**. Damit Installation und Betrieb dennoch zuverlässig funktionieren, sind vier Vorbereitungen entscheidend:

```mermaid
flowchart LR
    INET["Internet / Bastion Staging<br/>(Externer Download)"] -->|"1. Images, Helm Charts,<br/>OS-Pakete & Binaries"| BUNDLE["2. Signiertes Offline-Bundle<br/>(z. B. Zarf / Hauler / tar)"]
    BUNDLE -->|"3. Physischer / geprüfter Transfer"| REG["4. Interne Container Registry<br/>(Harbor) & Package Mirror"]
    REG -->|"5. Lokaler Pull"| AIRK8S["6. Air-Gapped Kubernetes Cluster<br/>(Interne CA-Zertifikate & NTP)"]
```

1. **Lokale Container Registry & Image-Mirroring:** Alle benötigten System-Images (`kube-apiserver`, `coredns`, CNI-Plugins, Ingress-Controller) und Anwendungs-Images werden vorab gespiegelt (z. B. mit `skopeo`, `crane` oder **Harbor**) und über `containerd`-Registry-Mirrors umgeleitet.
2. **Helm Charts, Binaries & OS-Pakete offline bündeln:** Werkzeuge wie **Zarf** oder **Hauler** verpacken Container-Images, Helm-Charts, Manifeste und Binaries in ein deklaratives, prüfbares Offline-Archiv.
3. **Interne PKI & TLS-Zertifikate:** Da externe Let's-Encrypt-ACME-Challenges nicht erreichbar sind, stellt eine interne Certificate Authority (z. B. HashiCorp Vault oder `cert-manager` mit internem CA-Issuer) Zertifikate aus – und alle Nodes sowie Pods vertrauen dem internen Root-CA-Zertifikat.
4. **Zeit-Synchronisation (NTP) & internes DNS:** Ein lokaler NTP-Server und ein interner DNS-Resolver sind Pflicht, da TLS-Zertifikatsprüfungen und `etcd`-Raft-Konsens bei Zeitabweichungen sofort fehlschlagen.

> **Verwandte Artikel:** *Teil 6 & 7 – Kubernetes Grundlagen & Praxis*, *GitOps mit Kubernetes, ArgoCD & Flux*, *DevSecOps & Container Security* sowie *End-to-End Kubernetes Project Blueprint auf AWS EKS*.
{: .prompt-tip }
