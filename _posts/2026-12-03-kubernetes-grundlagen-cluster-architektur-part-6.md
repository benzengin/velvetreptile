---
title: "Kubernetes Grundlagen & Cluster-Architektur"
date: 2026-12-03 11:30:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [kubernetes, k8s, cluster, pods, deployments, services, kubectl, devops]
mermaid: true
---

> **TL;DR:** **Kubernetes** orchestriert containerisierte Anwendungen automatisiert über mehrere Hosts hinweg. Die **Control Plane** steuert den gewünschten Zustand (*desired state*) des Clusters über `etcd`, API-Server, Scheduler und Controller, während **Worker Nodes** mit `kubelet`, Container-Runtime und `kube-proxy` die eigentlichen **Pods** ausführen.

## 1. Cluster-Architektur im Überblick

```mermaid
flowchart LR
    ADMIN["kubectl / CI-CD"] --> API["API Server<br/>(Control Plane)"]
    API <--> ETCD["etcd<br/>(Cluster-State)"]
    SCHED["Scheduler"] --> API
    CTRL["Controller Manager"] --> API

    subgraph WN["Worker Node"]
        KUBELET["kubelet"] <--> RUNTIME["Container Runtime<br/>(containerd)"]
        PROXY["kube-proxy"]
        POD1["Pod: API"]
        POD2["Pod: Worker"]
    end

    API <--> KUBELET
    API <--> PROXY
```

### Control Plane vs. Worker Nodes

| Komponente | Rolle | Kurzbeschreibung |
| :--- | :--- | :--- |
| **API Server (`kube-apiserver`)** | Control Plane | Zentrale Schnittstelle für `kubectl`, Controller und Nodes; validiert und persistiert Objekte. |
| **etcd** | Control Plane | Konsistenter Key-Value-Store für den gesamten Cluster-Zustand und Konfigurationen. |
| **Scheduler (`kube-scheduler`)** | Control Plane | Weist neue, noch nicht zugewiesene Pods anhand von Ressourcen und Regeln einem passenden Node zu. |
| **Controller Manager** | Control Plane | Gleicht Ist- und Soll-Zustand kontinuierlich ab (z. B. ReplicaSets, Nodes, Endpoints). |
| **kubelet** | Worker Node | Agent auf jedem Node; startet/überwacht Pods über die Container-Runtime und meldet Status an den API Server. |
| **Container Runtime** | Worker Node | Führt die Container auf dem Node aus (z. B. `containerd`). |
| **kube-proxy** | Worker Node | Regelt Netzwerkregeln und Service-Routing auf dem jeweiligen Node. |

## 2. Zentrale Workload- & Netzwerk-Objekte

* **Pod:** Kleinste deploybare Einheit in Kubernetes. Ein Pod umschließt einen oder mehrere eng gekoppelte Container, die sich Netzwerk-IP und Speicher-Volumes teilen.
* **ReplicaSet & Deployment:** Ein **Deployment** verwaltet **ReplicaSets**, um eine definierte Anzahl identischer Pods am Laufen zu halten, Rolling Updates durchzuführen und bei Fehlern Rollbacks zu ermöglichen.
* **Service:** Gibt einer dynamischen Gruppe von Pods eine stabile interne Cluster-IP und DNS-Adresse (z. B. `ClusterIP`, `NodePort`, `LoadBalancer`), damit andere Dienste oder externe Clients zuverlässig zugreifen können.
* **Namespace:** Logische Trennung innerhalb eines Clusters (z. B. `default`, `kube-system`, `dev`, `prod`) für Namensräume, Quotas und Zugriffsrechte.

## 3. Deklaratives Arbeiten & `kubectl` Cheat-Sheet

In Kubernetes beschreibt man den gewünschten Zustand meist deklarativ in YAML-Manifesten und wendet ihn mit `kubectl apply` an.

### Beispiel: Deployment + ClusterIP Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-api
  labels:
    app: web-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-api
  template:
    metadata:
      labels:
        app: web-api
    spec:
      containers:
        - name: api
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-api-svc
spec:
  type: ClusterIP
  selector:
    app: web-api
  ports:
    - port: 80
      targetPort: 80
```

### Häufige `kubectl`-Befehle

```bash
kubectl cluster-info                        # Cluster-Endpunkte prüfen
kubectl get nodes                           # Status aller Worker/Control-Plane Nodes anzeigen
kubectl get pods -A                         # Alle Pods über alle Namespaces hinweg auflisten
kubectl apply -f manifest.yaml              # Manifest anwenden oder aktualisieren
kubectl describe pod <pod-name>             # Events, Status und Details eines Pods einsehen
kubectl logs <pod-name> -f                  # Container-Logs live verfolgen
kubectl rollout status deployment/web-api   # Status eines Rollouts prüfen
kubectl rollout undo deployment/web-api     # Auf vorherige Deployment-Revision zurückrollen
```

## 4. Typische Stolperfallen & Debugging

* **`ImagePullBackOff` beim Pod-Start:**
  Das angegebene Image existiert nicht, hat ein falsches Tag oder erfordert Registry-Credentials (`imagePullSecrets`). Lösung: Image-Namen prüfen und mit `kubectl describe pod <pod-name>` das genaue Event lesen.

* **`CrashLoopBackOff`:**
  Der Container startet zwar, beendet sich aber direkt wieder (z. B. fehlende Umgebungsvariable, falscher Startbefehl oder App-Fehler). Lösung: `kubectl logs <pod-name> --previous` und `kubectl describe pod <pod-name>` prüfen.

* **Service hat keine Endpoints / erreicht die Pods nicht:**
  Der `selector` im `Service` passt nicht exakt zu den `labels` der Pod-Templates oder der `targetPort` stimmt nicht mit dem Port im Container überein. Lösung: `kubectl get endpoints <service-name>` und Labels vergleichen.

**Vorheriger Teil:** *Teil 5 – CI/CD & Automatisierung: CI, GitHub Actions, AWS EC2 & CD*