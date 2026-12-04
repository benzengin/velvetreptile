---
title: "Kubernetes vertieft: ConfigMaps, Secrets, Storage & Ingress"
date: 2026-12-03 11:45:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [kubernetes, k8s, configmap, secrets, persistent-volumes, ingress, helm, devops]
mermaid: true
---

> **TL;DR:** Für produktionsnahe Workloads trennt Kubernetes Konfiguration (**ConfigMaps**) und sensible Zugangsdaten (**Secrets**) strikt vom Container-Image. **PersistentVolumes (PV)** und **PersistentVolumeClaims (PVC)** sichern zustandsbehaftete Daten über Pod-Neustarts hinweg, während ein **Ingress** den externen HTTP/HTTPS-Traffic über Host- und Pfad-Regeln auf interne Services verteilt.

## 1. Zusammenspiel von Konfiguration, Storage & Routing

```mermaid
flowchart LR
    EXT["Client (HTTPS)"] --> ING["Ingress Controller<br/>(z. B. NGINX / ALB)"]
    ING -->|"/api -> Port 80"| SVC["Service (ClusterIP)"]
    SVC --> POD["Pod"]
    CM["ConfigMap<br/>(App-Config)"] -.->|"env / Volume"| POD
    SEC["Secret<br/>(DB-Passwort / TLS)"] -.->|"env / Volume"| POD
    POD <-->|"Mount"| PVC["PersistentVolumeClaim<br/>(PVC)"]
    PVC <--> PV["PersistentVolume<br/>(EBS / StorageClass)"]
```

## 2. ConfigMaps & Secrets

Anstatt Konfigurationswerte fest in Docker-Images zu verankern, werden sie zur Laufzeit in den Pod injiziert:

| Objekt | Zweck | Besonderheiten |
| :--- | :--- | :--- |
| **ConfigMap** | Nicht-sensible Konfigurationsdaten (z. B. `APP_ENV`, Feature-Flags, `nginx.conf`). | Speichert Key-Value-Paare oder komplette Konfigurationsdateien im Klartext. |
| **Secret** | Sensible Daten (z. B. Passwörter, API-Tokens, TLS-Zertifikate). | Werte sind Base64-kodiert (keine Verschlüsselung ab Werk – *Encryption at Rest* in `etcd` und RBAC aktivieren!). |

### Beispiel: ConfigMap & Secret im Deployment einbinden

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
---
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_PASSWORD: "SicheresPasswort123!"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend-api
  template:
    metadata:
      labels:
        app: backend-api
    spec:
      containers:
        - name: api
          image: meine-org/backend-api:1.2.0
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: DB_PASSWORD
```

## 3. Persistenter Speicher (PV, PVC & StorageClass)

Container-Dateisysteme sind flüchtig (*ephemeral*). Wird ein Pod neu gestartet oder auf einen anderen Node verschoben, gehen lokale Änderungen verloren.

* **PersistentVolume (PV):** Eine Speicherressource im Cluster (z. B. AWS EBS, EFS oder lokaler Speicher), bereitgestellt durch einen Administrator oder dynamisch über eine **StorageClass**.
* **PersistentVolumeClaim (PVC):** Die Speicheranforderung eines Workloads (z. B. `10Gi` mit `ReadWriteOnce`), die an ein passendes PV gebunden wird.
* **StatefulSet vs. Deployment:** Datenbanken und zustandsbehaftete Dienste nutzen meist **StatefulSets**, da sie stabile Pod-Namen (`db-0`, `db-1`) und dedizierte PVCs pro Instanz garantieren.

### Beispiel: PVC an einen Pod mounten

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```

## 4. Ingress & externes Routing

Während ein `Service` vom Typ `LoadBalancer` für jeden einzelnen Dienst einen eigenen Cloud-Load-Balancer anlegt, bündelt ein **Ingress** den eingehenden HTTP/HTTPS-Traffic über einen zentralen **Ingress Controller** (z. B. NGINX Ingress Controller oder AWS Load Balancer Controller):

* **Host-basiertes Routing:** `api.example.com` $\rightarrow$ `api-service`, `app.example.com` $\rightarrow$ `frontend-service`.
* **Pfad-basiertes Routing:** `/api` $\rightarrow$ `api-service`, `/` $\rightarrow$ `frontend-service`.
* **TLS-Terminierung:** HTTPS-Zertifikate aus einem Kubernetes-`Secret` (oft automatisiert über `cert-manager`).

### Beispiel: Ingress-Manifest

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-api-svc
                port:
                  number: 80
```

## 5. Typische Stolperfallen & Debugging

* **Pod hängt im Status `Pending` wegen Storage:**
  Der `PersistentVolumeClaim` findet kein passendes `PersistentVolume` oder die angegebene `storageClassName` existiert nicht. Lösung: `kubectl get pvc` und `kubectl describe pvc <pvc-name>` prüfen.
* **Änderung an einer ConfigMap/einem Secret greift nicht im laufenden Pod:**
  Als Umgebungsvariable (`env` / `envFrom`) eingebundene Werte werden nur beim Container-Start gelesen. Lösung: Ein Rollout anstoßen (`kubectl rollout restart deployment/<name>`).
* **Ingress liefert `404 Not Found` oder `503 Service Temporarily Unavailable`:**
  `ingressClassName` fehlt, der `host`-Header stimmt nicht überein oder der referenzierte `Service` hat keine aktiven Endpoints. Lösung: `kubectl describe ingress <ingress-name>` und `kubectl get endpoints` kontrollieren.

---

**Vorheriger Teil:** *Teil 6 – Kubernetes Grundlagen & Cluster-Architektur*