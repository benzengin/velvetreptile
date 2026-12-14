## title: "Kubernetes Traffic-Flow verstehen: Pod → Service → Ingress → User (End-to-End)"
date: 2026-12-14 09:00:00 +0100
lang: de
categories: \[DevOps, Kubernetes\]
tags: \[kubernetes, ingress, service, pod, endpointslice, kube-proxy, networking, interview, devops\]
mermaid: true

> **TL;DR:** Wie gelangt eine HTTPS-Anfrage eines Nutzers bis in den richtigen Application-Container in Kubernetes – und wie findet die Antwort wieder zurück? Dieser Guide zerlegt den kompletten **End-to-End Request- & Response-Pfad** über **Load Balancer, Ingress Controller, Ingress, Service, EndpointSlice, Pod und Container** inklusive Praxis-Manifesten, Troubleshooting (`404`/`502`/`503`) und einer prägnanten Interview-Antwort.
> {: .prompt-info }

## 1. Der exakte Request- & Response-Pfad im Überblick

In Kubernetes treffen zwei Welten aufeinander: externe HTTP/HTTPS-Anfragen (Layer 7) und hochdynamische Container-IPs (Layer 3/4), die bei jedem Rollout oder Neustart wechseln. Damit der Traffic trotzdem zuverlässig ankommt, durchläuft jedes Paket eine klar definierte Kette:

```
flowchart LR
    USER["User / Browser"] -->|"1. HTTPS Request"| LB["Cloud Load Balancer &<br/>Ingress Controller (NGINX/Traefik)"]
    LB -->|"2. Prüft Routing-Regeln"| ING["Ingress Ressource<br/>(Host & Pfad)"]
    ING -->|"3. Ziel-Service"| SVC["Kubernetes Service<br/>(ClusterIP & DNS)"]
    SVC -->|"4. Gesunde Ziel-IPs"| EPS["EndpointSlice<br/>(Readiness Probe = OK)"]
    EPS -->|"5. kube-proxy / CNI"| POD["Pod (z. B. 10.244.1.25)"]
    POD -->|"6. Container Port 8080"| CONT["Application Container"]
    CONT -.->|"Response-Pfad zurück"| USER

```

* **Request-Pfad (Hinweg):** `User → Load Balancer / Ingress Controller → Ingress → Service → EndpointSlice → Pod → Container`

* **Response-Pfad (Rückweg):** `Container → Pod → Service → Ingress Controller → User`

## 2. Schritt-für-Schritt-Ablauf im Detail

### Schritt 1: Der Pod führt die Anwendung aus

Deine Anwendung läuft in einem oder mehreren **Pods** (z. B. `Pod IP: 10.244.1.25`, `Container Port: 8080`). Da Pods flüchtig (*ephemeral*) sind, ändert sich ihre IP-Adresse bei jedem Neustart, Autoscaling-Event oder Node-Wechsel. Clients dürfen sich daher **niemals** direkt an eine Pod-IP binden.

### Schritt 2: Der Service liefert einen stabilen Endpunkt

Ein **Kubernetes Service** abstrahiert diese wechselnden Pod-IPs. Über einen Label-Selector (`app: backend`) erkennt der Service alle zugehörigen Pods und stellt ihnen:

1. eine feste virtuelle IP-Adresse (**ClusterIP**) und

2. einen internen Cluster-DNS-Namen (`backend-service.default.svc.cluster.local`) bereit.

Welche Pods aktuell tatsächlich Traffic empfangen dürfen (nur Pods mit bestandener `readinessProbe`), verwaltet Kubernetes intern über **EndpointSlice**-Objekte.

### Schritt 3: Die Ingress-Ressource definiert HTTP/HTTPS-Routingregeln

Eine `Ingress`-Ressource ist selbst noch kein laufender Proxy, sondern lediglich ein deklarativer **Regelsatz** für Layer-7-Routing:

* Host-basiertes Routing (z. B. `app.example.com`)

* Pfad-basiertes Routing (z. B. `/api → backend-service:80`)

* TLS-Termination (HTTPS-Zertifikate über Secrets / `cert-manager`)

### Schritt 4: Der Ingress Controller verarbeitet die Anfrage

Erst ein **Ingress Controller** (wie **NGINX Ingress Controller**, **Traefik** oder **HAProxy**) liest die `Ingress`-Regeln aus der Kubernetes API, nimmt den externen Traffic vom Cloud Load Balancer entgegen, beendet TLS und leitet die Anfrage an den passenden Ziel-Service weiter.

### Schritt 5: Service & EndpointSlice routen an einen gesunden Pod

Die Service-Data-Plane (in vielen Clustern über **`kube-proxy`** mit `iptables`/`IPVS` oder direkt über **eBPF/Cilium** umgesetzt) nutzt die aktuellen IP-Adressen aus dem `EndpointSlice`, um die Anfrage per Load Balancing an genau einen gesunden Backend-Pod weiterzuleiten.

### Schritt 6: Pod & Container verarbeiten die Anfrage

Der ausgewählte Pod empfängt das Paket auf seinem Container-Port (`8080`), der Anwendungsprozess verarbeitet die Anfrage und sendet die HTTP-Antwort entlang desselben Pfads zurück bis zum Browser des Nutzers.

## 3. Praxis-Beispiel: Deployment, Service & Ingress (YAML)

Hier siehst du das vollständige Zusammenspiel der drei Ressourcen in einem kompakten Beispiel:

```
# 1. Deployment: Startet die Pods mit Label "app: backend"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend-api
          image: ghcr.io/example/backend-api:1.4.0
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
---
# 2. Service: Stabiler Endpunkt (Port 80 -> targetPort 8080)
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      port: 80
      targetPort: 8080
---
# 3. Ingress: HTTP/HTTPS Routing-Regel für app.example.com/api
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: backend-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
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
                name: backend-service
                port:
                  number: 80

```

> **Port-Mapping-Merksatz:** Im `Ingress` gibst du immer den `port` des **Service** (`80`) an – niemals direkt den `containerPort` des Pods (`8080`). Die Übersetzung von `80` auf `8080` übernimmt erst der Service über `targetPort`.
> {: .prompt-tip }

## 4. Troubleshooting-Guide: Wenn der Request unterwegs hängen bleibt

| HTTP-Fehler / Symptom | Wo in der Kette klemmt es? | Diagnose-Befehl & Lösung | 
| ----- | ----- | ----- | 
| **`404 Not Found` (vom Ingress Controller)** | **Ingress-Regel / `ingressClassName`** | `kubectl get ingress` & `kubectl describe ingress backend-ingress` prüfen: Stimmen `host`, `path` und `ingressClassName` exakt überein? | 
| **`503 Service Temporarily Unavailable`** | **Service ↔ EndpointSlice ↔ Pod** | `kubectl get endpointslices -l kubernetes.io/service-name=backend-service`: Ist die Liste leer, passen Service-`selector` und Pod-`labels` nicht zusammen oder die `readinessProbe` schlägt fehl. | 
| **`502 Bad Gateway`** | **Service `targetPort` ↔ Container** | Der Pod ist zwar im `EndpointSlice`, aber die App lauscht auf dem falschen Port oder stürzt beim Request ab (`kubectl logs -l app=backend`). | 
| **Connection Timeout von außen** | **Cloud Load Balancer / Firewall** | Prüfen, ob der Ingress-Controller-Service (`type: LoadBalancer`) eine externe IP erhalten hat (`kubectl get svc -n ingress-nginx`). | 

## 5. Kompakte Interview-Antwort (30-Sekunden-Pitch)

> **Perfekt für DevOps- & Kubernetes-Interviews:**
> „Eine Nutzeranfrage trifft zuerst auf den externen Load Balancer bzw. den **Ingress Controller**. Dieser wertet die **Ingress-Regeln** für Hostname und Pfad aus und leitet den Traffic an den passenden **Kubernetes Service** weiter. Der Service bietet eine stabile ClusterIP sowie einen internen DNS-Namen und wählt mithilfe von **EndpointSlices** und `kube-proxy` einen gesunden Backend-**Pod** aus. Schließlich verarbeitet der Application-**Container** im Pod die Anfrage, und die Antwort läuft denselben Weg zurück zum Nutzer.“
> {: .prompt-info }

> **Verwandte Artikel:** *Das komplette Kubernetes-Ökosystem: Die 18 wichtigsten Cloud-Native-Tools für Produktion*, *Top 7 Kubernetes Real-World Use Cases* sowie *Top 180 DevOps Interview-Fragen & Antworten*.
> {: .prompt-tip }
