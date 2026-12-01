---
title: "Kubernetes Advanced – Tag 57 bis 63: Umgebungsvariablen, Grafana, Troubleshooting, Persistent Volumes, Init Containers, Secrets, Mehrschicht-App"
date: 2026-12-01
tags: [kubernetes, kubectl, env, grafana, troubleshooting, persistent-volume, init-container, secrets, devops]
---

# Kubernetes Advanced – Tag 57 bis 63

Dieser Artikel fasst den Kursabschnitt **Kubernetes Advanced** zusammen und dient als Nachschlagewerk. Er baut auf **Kubernetes Basics (Tag 50–56)** auf. Dort sind Resource Limits, Rolling Updates, Volumes, Sidecars und Services beschrieben.

Die Reihe im Überblick:

1. Tag 1–7: Linux Basics
2. Tag 8–14: System Administration
3. Tag 15–21: Web Server & Datenbanken
4. Tag 22–28: Git Basics
5. Tag 29–35: Advanced Git & Docker
6. Tag 36–42: Docker Fundamentals
7. Tag 43–49: Docker & Kubernetes
8. Tag 50–56: Kubernetes Basics
9. **Tag 57–63: Kubernetes Advanced (dieser Artikel)**

> **Hinweis:** Namen, Images, Ports und Passwörter sind Beispiele. Alle Befehle setzen einen funktionierenden Cluster und konfiguriertes `kubectl` voraus. Passwörter in den Beispielen sind Platzhalter und gehören **nicht** in echte Repositories.

## Inhaltsverzeichnis

1. [Tag 57 – Umgebungsvariablen ausgeben](#tag-57--umgebungsvariablen-ausgeben)
2. [Tag 58 – Grafana im Kubernetes-Cluster bereitstellen](#tag-58--grafana-im-kubernetes-cluster-bereitstellen)
3. [Tag 59 – Deployment-Probleme beheben](#tag-59--deployment-probleme-beheben)
4. [Tag 60 – Persistent Volumes](#tag-60--persistent-volumes)
5. [Tag 61 – Init Containers](#tag-61--init-containers)
6. [Tag 62 – Secrets verwalten](#tag-62--secrets-verwalten)
7. [Tag 63 – Mehrschichtige Anwendung bereitstellen (Iron Gallery)](#tag-63--mehrschichtige-anwendung-bereitstellen-iron-gallery)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 57 – Umgebungsvariablen ausgeben

Umgebungsvariablen reichen Konfiguration in Container hinein. In Kubernetes werden sie im Pod-Spec definiert und lassen sich im laufenden Container auslesen.

### Pod mit Umgebungsvariablen, der sie ausgibt

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: print-envars
spec:
  restartPolicy: Never
  containers:
    - name: env-printer
      image: busybox:1.36
      command: ["sh", "-c", "echo \"Gruss: $GREETING $COMPANY\"; printenv | sort"]
      env:
        - name: GREETING
          value: "Willkommen bei"
        - name: COMPANY
          value: "DevOps-Lab"
```

```bash
kubectl apply -f print-envars.yaml
kubectl get pod print-envars              # STATUS: Completed
kubectl logs print-envars
```

`restartPolicy: Never` verhindert, dass der Pod nach Ende des Befehls endlos neu startet.

### Variablen eines laufenden Pods auslesen

```bash
kubectl exec <pod> -- printenv
kubectl exec <pod> -- printenv GREETING
kubectl exec <pod> -- env | grep COMPANY
kubectl exec <pod> -c <container> -- printenv      # bei mehreren Containern
```

### Quellen für Umgebungsvariablen

**1. Direkt als Wert**

```yaml
env:
  - name: APP_MODE
    value: "production"
```

**2. Aus einer ConfigMap**

```bash
kubectl create configmap app-config --from-literal=APP_MODE=production --from-literal=LOG_LEVEL=info
```

```yaml
env:
  - name: APP_MODE
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: APP_MODE
# oder alle Schlüssel auf einmal
envFrom:
  - configMapRef:
      name: app-config
```

**3. Aus einem Secret**

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```

**4. Aus Pod-Metadaten (Downward API)**

```yaml
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: POD_NAMESPACE
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
  - name: POD_IP
    valueFrom:
      fieldRef:
        fieldPath: status.podIP
  - name: NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName
  - name: CPU_LIMIT
    valueFrom:
      resourceFieldRef:
        containerName: env-printer
        resource: limits.cpu
```

**5. Variablen aufeinander aufbauen**

```yaml
env:
  - name: HOST
    value: "db"
  - name: DB_URL
    value: "mysql://$(HOST):3306/appdb"      # $(VAR) bezieht sich auf eine vorher definierte Variable
```

### Automatisch gesetzte Service-Variablen

Kubernetes legt für jeden Service, der **vor** dem Pod existierte, Variablen an:

```text
MY_SERVICE_SERVICE_HOST=10.96.12.34
MY_SERVICE_SERVICE_PORT=80
```

Besser ist die Namensauflösung per DNS (`my-service` bzw. `my-service.namespace.svc.cluster.local`).

### Im Deployment

```yaml
spec:
  template:
    spec:
      containers:
        - name: app
          image: meine-app:v1
          env:
            - name: APP_MODE
              value: "production"
```

Nachträglich ändern:

```bash
kubectl set env deployment/web APP_MODE=staging
kubectl set env deployment/web --list
kubectl set env deployment/web APP_MODE-          # Variable entfernen
```

> Eine geänderte Umgebungsvariable löst einen **Rolling Update** aus (Pod-Template ändert sich). Laufende Pods übernehmen Änderungen an ConfigMaps/Secrets **nicht** automatisch, wenn diese als Env-Variablen genutzt werden: `kubectl rollout restart` ist nötig.

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Variable ist leer oder fehlt | Name falsch geschrieben (Groß-/Kleinschreibung), falscher Container |
| `CreateContainerConfigError` | ConfigMap oder Secret bzw. Key existiert nicht: `kubectl describe pod` |
| `$VARIABLE` wird im `command` nicht aufgelöst | Ohne Shell: `["sh","-c","echo $VAR"]` verwenden oder `$(VAR)` |
| `logs` ist leer | Pod ist noch nicht gelaufen oder Befehl gibt nichts aus |
| Pod startet ständig neu | `restartPolicy: Never` bzw. `OnFailure` setzen für einmalige Aufgaben |

---

## Tag 58 – Grafana im Kubernetes-Cluster bereitstellen

**Grafana** ist ein Dashboard-Werkzeug zur Visualisierung von Metriken und Logs (häufig mit Prometheus). Es lauscht standardmäßig auf Port **3000**.

> **Hinweis:** Dieser Abschnitt zeigt eine Grundbereitstellung mit Deployment und NodePort-Service. Ports und Namen im Kurs-Lab können abweichen.

### Deployment

Datei `grafana-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-deployment
  labels:
    app: grafana
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:11.2.0
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /api/health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 10
```

### Service

Datei `grafana-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: grafana-service
spec:
  type: NodePort
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 32000
```

```bash
kubectl apply -f grafana-deployment.yaml
kubectl apply -f grafana-service.yaml
kubectl get deployments,pods,svc
kubectl rollout status deployment/grafana-deployment
```

### Zugriff

```bash
kubectl get nodes -o wide                  # Node-IP
# Browser: http://<NODE-IP>:32000
# Anmeldung: admin / admin (beim ersten Login Passwort ändern)

kubectl port-forward svc/grafana-service 3000:3000
# Browser: http://localhost:3000
```

### Admin-Passwort über Secret setzen

```bash
kubectl create secret generic grafana-admin \
    --from-literal=admin-user=admin \
    --from-literal=admin-password='StarkesPasswort123'
```

```yaml
env:
  - name: GF_SECURITY_ADMIN_USER
    valueFrom:
      secretKeyRef:
        name: grafana-admin
        key: admin-user
  - name: GF_SECURITY_ADMIN_PASSWORD
    valueFrom:
      secretKeyRef:
        name: grafana-admin
        key: admin-password
```

Grafana liest Einstellungen aus Variablen im Schema `GF_<ABSCHNITT>_<SCHLÜSSEL>`.

### Daten dauerhaft speichern (PVC)

Ohne Volume gehen Dashboards und Einstellungen beim Löschen des Pods verloren.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: grafana-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

```yaml
# im Deployment
containers:
  - name: grafana
    image: grafana/grafana:11.2.0
    volumeMounts:
      - name: grafana-storage
        mountPath: /var/lib/grafana
securityContext:
  fsGroup: 472                 # Grafana-Gruppe, damit Schreibrechte bestehen
volumes:
  - name: grafana-storage
    persistentVolumeClaim:
      claimName: grafana-pvc
```

`securityContext` gehört auf **Pod-Ebene** (`spec.template.spec`), `volumeMounts` in den Container.

### Datenquelle automatisch einrichten (Provisioning)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources
data:
  datasources.yaml: |
    apiVersion: 1
    datasources:
      - name: Prometheus
        type: prometheus
        access: proxy
        url: http://prometheus-service:9090
        isDefault: true
```

```yaml
volumeMounts:
  - name: datasources
    mountPath: /etc/grafana/provisioning/datasources
volumes:
  - name: datasources
    configMap:
      name: grafana-datasources
```

### Wichtige Pfade in Grafana

| Pfad | Inhalt |
|---|---|
| `/var/lib/grafana` | Datenbank (SQLite), Plugins |
| `/etc/grafana/grafana.ini` | Konfiguration |
| `/etc/grafana/provisioning/` | Automatische Datenquellen und Dashboards |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Seite nicht erreichbar | Firewall blockiert NodePort, falsche Node-IP, `kubectl get endpoints grafana-service` leer |
| `Permission denied` auf `/var/lib/grafana` | `fsGroup: 472` fehlt |
| Pod startet neu (`CrashLoopBackOff`) | `kubectl logs`, oft Rechte- oder Konfigurationsfehler |
| Login mit `admin/admin` klappt nicht | Passwort bereits geändert oder per Secret gesetzt; bei bestehendem Volume wirkt `GF_SECURITY_ADMIN_PASSWORD` nicht erneut |
| Dashboards nach Neustart weg | Kein persistentes Volume |
| Datenquelle nicht erreichbar | Service-Namen/Namespace prüfen: `http://<svc>.<namespace>.svc.cluster.local:<port>` |

---

## Tag 59 – Deployment-Probleme beheben

Bei einem fehlerhaften Deployment hilft ein **systematisches Vorgehen** von außen nach innen: Deployment → ReplicaSet → Pod → Container → Anwendung.

### Schritt 1: Überblick

```bash
kubectl get deployments
kubectl get rs,pods -o wide
kubectl get pods --show-labels
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Schritt 2: Details und Ereignisse

```bash
kubectl describe deployment <name>
kubectl describe pod <pod>          # Abschnitt "Events" ganz unten zuerst lesen!
kubectl logs <pod>
kubectl logs <pod> --previous       # Log des abgestürzten Containers
kubectl logs <pod> -c <container>
```

### Schritt 3: Im Pod prüfen

```bash
kubectl exec -it <pod> -- sh
kubectl port-forward pod/<pod> 8080:80
```

### Fehlerbilder und Lösungen

| Status / Symptom | Typische Ursache | Lösung |
|---|---|---|
| `ImagePullBackOff` / `ErrImagePull` | Image-Name oder Tag falsch, privates Repo ohne Zugang | Schreibweise prüfen, `imagePullSecrets` setzen |
| `CrashLoopBackOff` | Anwendung beendet sich: Fehler im Code/Konfiguration, falscher Startbefehl | `kubectl logs --previous`, `command`/`args` prüfen |
| `Pending` | Zu wenig CPU/RAM, PVC nicht gebunden, `nodeSelector`/Taints passen nicht | `describe pod` → Events (`FailedScheduling`) |
| `CreateContainerConfigError` | ConfigMap/Secret/Key fehlt | Objekt anlegen, Namen prüfen |
| `ContainerCreating` hängt | Volume-Mount-Fehler, Image-Download dauert | `describe pod`, Events |
| `OOMKilled` | Speicherlimit zu niedrig | `limits.memory` erhöhen |
| `Running`, aber `READY 0/1` | `readinessProbe` schlägt fehl | Probe-Pfad/Port prüfen |
| `Error` / `Completed` bei dauerhaftem Dienst | Hauptprozess endet | Prozess muss im Vordergrund laufen |
| `0/3` im Deployment, keine Pods | Selector passt nicht zum Template, ResourceQuota erreicht | `describe deployment`/`rs`, `kubectl get resourcequota` |
| Service erreicht keine Pods | Selector passt nicht, falscher `targetPort` | `kubectl get endpoints <svc>` |

### Häufige Konfigurationsfehler im YAML

```yaml
# 1. Image-Tag existiert nicht
image: nginx:1.99.9
# 2. Selector und Template-Labels passen nicht
selector:
  matchLabels:
    app: web
template:
  metadata:
    labels:
      app: webserver        # Falsch: muss "web" sein
# 3. Falscher containerPort / targetPort
# 4. Tippfehler in Namen von ConfigMap, Secret, Volume, PVC
# 5. Einrückung falsch (volumeMounts außerhalb des Containers)
# 6. Falsche apiVersion (z. B. extensions/v1beta1 statt apps/v1)
```

### YAML vor dem Anwenden prüfen

```bash
kubectl apply -f deployment.yaml --dry-run=client
kubectl apply -f deployment.yaml --dry-run=server        # prüft gegen den API-Server
kubectl diff -f deployment.yaml                          # Unterschiede zum Cluster
kubectl explain deployment.spec.strategy
```

### Service und Netzwerk prüfen

```bash
kubectl get svc,endpoints
kubectl describe svc <name>
kubectl run test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://<svc>:<port>
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup <svc>
kubectl get networkpolicy
```

### Änderungen korrigieren

```bash
kubectl edit deployment <name>                           # direkt im Cluster ändern
kubectl set image deployment/<name> <container>=<image>:<tag>
kubectl apply -f deployment.yaml                         # korrigierte Datei anwenden
kubectl rollout undo deployment/<name>                   # zurück zur letzten funktionierenden Version
kubectl rollout restart deployment/<name>
kubectl delete pod <pod>                                 # Pod neu erzeugen lassen
```

### Cluster- und Node-Probleme

```bash
kubectl get nodes
kubectl describe node <node>        # Conditions: Ready, MemoryPressure, DiskPressure
kubectl get pods -n kube-system
kubectl top nodes
kubectl cordon <node>               # keine neuen Pods mehr auf den Node
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
```

### Merksatz zur Fehlersuche

1. **Status** ansehen (`get pods`)
2. **Events** lesen (`describe pod`)
3. **Logs** prüfen (`logs`, `--previous`)
4. **Konfiguration** vergleichen (Namen, Labels, Ports, Einrückung)
5. **Abhängigkeiten** prüfen (ConfigMap, Secret, PVC, Service, Registry)
6. Fix anwenden und mit `rollout status` verifizieren

---

## Tag 60 – Persistent Volumes

Pods sind kurzlebig, ihre Dateisysteme ebenfalls. **Persistent Volumes** liefern Speicher, der **unabhängig vom Pod** weiterlebt, zum Beispiel für Datenbanken.

### Die drei Objekte

| Objekt | Rolle | Wer legt es an? |
|---|---|---|
| **PersistentVolume (PV)** | Konkreter Speicher im Cluster (Disk, NFS, hostPath ...), clusterweit | Administrator oder StorageClass (automatisch) |
| **PersistentVolumeClaim (PVC)** | **Anforderung** von Speicher durch einen Nutzer/Pod (Größe, Zugriffsmodus), namespace-gebunden | Anwender |
| **StorageClass** | Beschreibt Speicher-Art und ermöglicht **dynamische Bereitstellung** | Administrator |

```text
Pod  --nutzt-->  PVC  --gebunden an-->  PV  --liegt auf-->  Speicher (Disk/NFS/Cloud)
```

### Statische Bereitstellung (PV manuell)

**PV** (`hostPath` nur für Tests und Single-Node-Labs!):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
```

**PVC**:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
```

**Pod, der das PVC nutzt**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pv-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: pvc-demo
```

```bash
kubectl apply -f pv.yaml -f pvc.yaml -f pod.yaml
kubectl get pv,pvc
```

Erwartet: PVC `STATUS: Bound`, PV `STATUS: Bound` mit `CLAIM: default/pvc-demo`.

### Bindung funktioniert, wenn …

- `storageClassName` in PV und PVC **identisch** ist
- Das PV mindestens die **angeforderte Größe** hat (PV 2Gi darf PVC 1Gi bedienen, es wird dann das ganze PV reserviert)
- Die `accessModes` des PVC vom PV **unterstützt** werden
- Das PV noch `Available` ist

### Dynamische Bereitstellung (StorageClass)

Mit einer StorageClass entsteht das PV **automatisch**, sobald ein PVC angelegt wird:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-dynamic
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard          # Name einer vorhandenen StorageClass
  resources:
    requests:
      storage: 5Gi
```

```bash
kubectl get storageclass
kubectl get sc                         # (default) markiert die Standardklasse
```

### Access Modes

| Modus | Kürzel | Bedeutung |
|---|---|---|
| `ReadWriteOnce` | RWO | Les-/schreibbar von **einem Node** |
| `ReadOnlyMany` | ROX | Nur lesbar von vielen Nodes |
| `ReadWriteMany` | RWX | Les-/schreibbar von vielen Nodes (z. B. NFS, CephFS) |
| `ReadWriteOncePod` | RWOP | Les-/schreibbar von **einem Pod** |

### Reclaim Policy: Was passiert nach dem Löschen des PVC?

| Policy | Verhalten |
|---|---|
| `Retain` | PV und Daten bleiben erhalten (Status `Released`), manuelle Bereinigung nötig |
| `Delete` | PV und zugrunde liegender Speicher werden gelöscht (Standard bei dynamischer Bereitstellung) |
| `Recycle` | Veraltet |

```bash
kubectl patch pv pv-demo -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

### Datenpersistenz testen

```bash
kubectl exec pv-pod -- sh -c "echo 'bleibt erhalten' > /usr/share/nginx/html/index.html"
kubectl delete pod pv-pod
kubectl apply -f pod.yaml
kubectl exec pv-pod -- cat /usr/share/nginx/html/index.html      # Daten sind noch da
```

### PVC vergrößern

```bash
kubectl patch pvc pvc-demo -p '{"spec":{"resources":{"requests":{"storage":"3Gi"}}}}'
```

Funktioniert nur, wenn die StorageClass `allowVolumeExpansion: true` hat.

### Für Datenbanken: StatefulSet mit `volumeClaimTemplates`

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: mariadb
          image: mariadb:11
          env:
            - name: MARIADB_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: root-password
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
```

### Troubleshooting

```bash
kubectl get pv,pvc
kubectl describe pvc <name>        # Events: warum Pending?
kubectl describe pv <name>
```

| Problem | Ursache / Lösung |
|---|---|
| PVC bleibt `Pending` | Kein passendes PV (Größe, `storageClassName`, `accessModes`) oder keine StorageClass/Provisioner |
| Pod bleibt `Pending`/`ContainerCreating` | PVC nicht gebunden oder Mount fehlgeschlagen |
| PV Status `Released` | PVC wurde gelöscht, PV hängt noch an altem Claim: `claimRef` entfernen (`kubectl patch pv <pv> -p '{"spec":{"claimRef":null}}'`) |
| `Multi-Attach error` | RWO-Volume wird von Pod auf anderem Node verwendet |
| `Permission denied` im Pod | `securityContext.fsGroup`/`runAsUser` setzen |
| Daten fehlen auf anderem Node | `hostPath` ist node-lokal: Netzwerkspeicher nutzen |
| PVC lässt sich nicht löschen | Schutz `kubernetes.io/pvc-protection`: erst die Pods löschen, die es nutzen |

---

## Tag 61 – Init Containers

**Init Containers** laufen **vor** den Hauptcontainern und müssen **erfolgreich beendet** sein, bevor die Anwendung startet. Sie laufen **nacheinander**, jeder bis zum Ende.

```text
Init 1 (fertig) --> Init 2 (fertig) --> App-Container starten
```

### Beispiel

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
    - name: init-setup
      image: busybox:1.36
      command: ["sh", "-c", "echo 'Vorbereitung abgeschlossen' > /work/ready.txt"]
      volumeMounts:
        - name: workdir
          mountPath: /work
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "cat /work/ready.txt; sleep 3600"]
      volumeMounts:
        - name: workdir
          mountPath: /work
  volumes:
    - name: workdir
      emptyDir: {}
```

```bash
kubectl apply -f init-demo.yaml
kubectl get pod init-demo -w            # Status: Init:0/1 -> PodInitializing -> Running
kubectl logs init-demo -c init-setup    # Log des Init-Containers
kubectl logs init-demo -c app
kubectl describe pod init-demo
```

### Typische Einsatzzwecke

| Einsatz | Beispiel |
|---|---|
| **Auf Abhängigkeit warten** | Warten, bis Datenbank oder Dienst erreichbar ist |
| **Daten vorbereiten** | Dateien klonen/herunterladen in ein gemeinsames Volume |
| **Konfiguration erzeugen** | Config-Dateien aus Templates/Secrets generieren |
| **Berechtigungen setzen** | `chown`/`chmod` auf Volumes |
| **Datenbank-Migration** | Schema anlegen vor dem Start der App |
| **Mit höheren Rechten arbeiten** | Tools nutzen, die im App-Image nicht vorhanden sein sollen |

### Warten auf einen Dienst

```yaml
initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command: ["sh", "-c", "until nc -z db-service 3306; do echo 'warte auf DB'; sleep 2; done"]
```

Alternativ mit DNS-Prüfung:

```yaml
command: ["sh", "-c", "until nslookup db-service.default.svc.cluster.local; do sleep 2; done"]
```

### Inhalt per Git laden

```yaml
initContainers:
  - name: clone-repo
    image: alpine/git:latest
    args: ["clone", "--depth", "1", "https://example.com/site.git", "/content"]
    volumeMounts:
      - name: content
        mountPath: /content
```

### Berechtigungen auf Volume setzen

```yaml
initContainers:
  - name: fix-perms
    image: busybox:1.36
    command: ["sh", "-c", "chown -R 1000:1000 /data"]
    securityContext:
      runAsUser: 0
    volumeMounts:
      - name: data
        mountPath: /data
```

### Eigenschaften

- Init Containers unterstützen **dieselben Felder** wie normale Container (Image, Env, Volumes, Ressourcen, SecurityContext), aber **keine** Probes (`readinessProbe` usw.)
- Sie können **eigene Images** nutzen (mit Tools, die im App-Image fehlen)
- Schlägt ein Init Container fehl, wird er gemäß `restartPolicy` **wiederholt**. Bei `Always` (Standard im Deployment) immer wieder, bis er erfolgreich ist
- Wird der Pod neu gestartet, laufen die Init Containers **erneut**: Sie müssen **idempotent** sein
- Ressourcenberechnung: effektive Anforderung = Maximum aus dem größten Init Container und der Summe der App-Container

### Pod-Status im Zusammenhang

| Status | Bedeutung |
|---|---|
| `Init:0/2` | 0 von 2 Init Containers sind fertig |
| `Init:Error` | Ein Init Container ist fehlgeschlagen |
| `Init:CrashLoopBackOff` | Ein Init Container stürzt wiederholt ab |
| `PodInitializing` | Init abgeschlossen, App-Container starten |

### Init Container im Deployment

```yaml
spec:
  template:
    spec:
      initContainers:
        - name: wait-for-db
          image: busybox:1.36
          command: ["sh", "-c", "until nc -z db 3306; do sleep 2; done"]
      containers:
        - name: app
          image: meine-app:v1
```

### Init Container vs. Sidecar

| | Init Container | Sidecar |
|---|---|---|
| Läuft | **Vor** dem Start, einmalig bis zum Ende | **Parallel** zur Anwendung |
| Zweck | Vorbereitung | Dauerhafte Zusatzfunktion |
| Fehlerfall | Pod startet nicht | Pod läuft weiter (bzw. Teil-Ausfall) |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Pod hängt in `Init:0/1` | Init Container wartet oder läuft nicht durch: `kubectl logs <pod> -c <init>` |
| `Init:CrashLoopBackOff` | Befehl schlägt fehl: Logs, Befehl und Pfade prüfen |
| Dateien des Init Containers fehlen in der App | Kein gemeinsames Volume oder falsche `mountPath` |
| Warteschleife endet nie | Service-Name, Port oder Namespace falsch |
| `kubectl logs <pod>` zeigt nichts | Ohne `-c` nur Hauptcontainer, `-c <init-name>` angeben |

---

## Tag 62 – Secrets verwalten

**Secrets** speichern **vertrauliche Daten** (Passwörter, Tokens, Schlüssel, Zertifikate) getrennt von Images und Pod-Definitionen.

> ⚠️ **Wichtig:** Secrets sind standardmäßig **nur Base64-kodiert**, **nicht verschlüsselt**. Jeder mit Leserechten auf das Secret kann den Inhalt dekodieren. Zugriff über **RBAC** einschränken und **Encryption at Rest** für etcd aktivieren.

### Secret erstellen

**1. Per Befehl**

```bash
kubectl create secret generic db-secret \
    --from-literal=username=appuser \
    --from-literal=password='S3cr3t!Passwort'

kubectl create secret generic app-secret --from-file=./config.json
kubectl create secret generic ssh-key --from-file=id_rsa=./id_rsa
```

**2. Per YAML mit Klartext (`stringData`)**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  username: appuser
  password: S3cr3t!Passwort
```

**3. Per YAML mit Base64 (`data`)**

```bash
echo -n 'appuser' | base64              # YXBwdXNlcg==
echo -n 'S3cr3t!Passwort' | base64
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YXBwdXNlcg==
  password: UzNjcjN0IVBhc3N3b3J0
```

> Mit `echo -n` arbeiten: Ohne `-n` wird ein Zeilenumbruch mitkodiert und das Passwort ist falsch.

### Anzeigen und dekodieren

```bash
kubectl get secrets
kubectl describe secret db-secret                     # zeigt nur Größen, keine Werte
kubectl get secret db-secret -o yaml
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
```

### Secret als Umgebungsvariable nutzen

```yaml
containers:
  - name: app
    image: meine-app:v1
    env:
      - name: DB_USER
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: username
      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: password
    # oder alle Schlüssel auf einmal
    envFrom:
      - secretRef:
          name: db-secret
```

### Secret als Datei einbinden (Volume)

```yaml
containers:
  - name: app
    image: meine-app:v1
    volumeMounts:
      - name: secret-vol
        mountPath: /etc/secrets
        readOnly: true
volumes:
  - name: secret-vol
    secret:
      secretName: db-secret
      defaultMode: 0400
```

Im Container entstehen die Dateien `/etc/secrets/username` und `/etc/secrets/password`.

### Env vs. Volume

| | Umgebungsvariable | Volume |
|---|---|---|
| Aktualisierung bei Änderung des Secrets | **Nein** (Pod-Neustart nötig) | **Ja** (nach kurzer Zeit automatisch) |
| Sicherheit | Variablen können in Logs/Crash-Dumps/`printenv` auftauchen | Datei mit eingeschränkten Rechten, besser |
| Handhabung | Einfach | Anwendung muss Datei lesen |

### Secret-Typen

| Typ | Verwendung |
|---|---|
| `Opaque` | Beliebige Schlüssel-Wert-Paare (Standard) |
| `kubernetes.io/tls` | TLS-Zertifikat und Schlüssel (`tls.crt`, `tls.key`) |
| `kubernetes.io/dockerconfigjson` | Zugangsdaten für private Container-Registrys |
| `kubernetes.io/basic-auth` | Benutzername und Passwort |
| `kubernetes.io/ssh-auth` | SSH-Schlüssel |

### Private Registry und TLS

```bash
kubectl create secret docker-registry regcred \
    --docker-server=registry.example.com \
    --docker-username=user \
    --docker-password='passwort' \
    --docker-email=user@example.com

kubectl create secret tls web-tls --cert=tls.crt --key=tls.key
```

```yaml
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: app
      image: registry.example.com/team/app:1.0
```

### Secret ändern und löschen

```bash
kubectl edit secret db-secret
kubectl apply -f secret.yaml
kubectl delete secret db-secret

# Änderungen in Env-Variablen übernehmen
kubectl rollout restart deployment/<name>
```

### Unveränderliche Secrets

```yaml
immutable: true
```

Verhindert versehentliche Änderungen und entlastet den API-Server.

### Sicherheits-Best-Practices

- **Keine** Secrets in Git einchecken (auch nicht Base64-kodiert). Alternativen: Sealed Secrets, External Secrets Operator, SOPS, HashiCorp Vault
- **RBAC**: Nur nötige Benutzer/ServiceAccounts dürfen Secrets lesen
- **Encryption at Rest** für etcd aktivieren
- Secrets als **Volume** statt Env-Variable einbinden, wenn möglich
- Secrets regelmäßig **rotieren**
- Pro Anwendung eigene Secrets, nur im benötigten **Namespace**
- Nicht in Logs ausgeben

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `CreateContainerConfigError` / `secret "x" not found` | Secret fehlt oder liegt in anderem Namespace |
| `couldn't find key password in Secret` | Schlüsselname im `secretKeyRef` falsch |
| Passwort funktioniert nicht | Zeilenumbruch kodiert: `echo -n` verwenden, oder `stringData` nutzen |
| Änderung am Secret kommt nicht an | Env-Variable: Pod neu starten. Volume: kurz warten |
| `ErrImagePull` bei privater Registry | `imagePullSecrets` fehlt oder falscher Namespace |
| `invalid base64` | Wert in `data` ist kein gültiges Base64 |
| `Forbidden` beim Lesen | Fehlende RBAC-Rechte |

---

## Tag 63 – Mehrschichtige Anwendung bereitstellen (Iron Gallery)

Eine typische **Zwei-Schichten-Anwendung** besteht aus einem **Frontend** (Web-Anwendung) und einem **Backend** (Datenbank). Hier das Vorgehen am Beispiel einer Galerie-Anwendung mit MariaDB-Datenbank.

> **Hinweis:** Die genauen Images, Namen, Namespaces und Ports der Kurs-Aufgabe sind mir nicht bekannt. Die Namen unten (`iron-gallery`, `iron-db`, `iron-namespace`) und die Platzhalter-Images sind Beispiele. Setze die Angaben aus deiner Aufgabenstellung ein.

### Architektur

```text
Browser --> NodePort Service --> Frontend (Deployment) --> ClusterIP Service --> MariaDB (Deployment)
                                                                                    │
                                                                       PVC / emptyDir (Daten)
```

### 1. Namespace

```bash
kubectl create namespace iron-namespace
kubectl config set-context --current --namespace=iron-namespace
```

### 2. Secret für Datenbank-Zugangsdaten

```bash
kubectl create secret generic db-secret -n iron-namespace \
    --from-literal=MYSQL_ROOT_PASSWORD='RootPasswort123' \
    --from-literal=MYSQL_DATABASE=gallerydb \
    --from-literal=MYSQL_USER=galleryuser \
    --from-literal=MYSQL_PASSWORD='UserPasswort123'
```

### 3. Datenbank: Deployment und Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-db-deployment
  namespace: iron-namespace
  labels:
    db: mariadb
spec:
  replicas: 1
  selector:
    matchLabels:
      db: mariadb
  template:
    metadata:
      labels:
        db: mariadb
    spec:
      containers:
        - name: iron-db
          image: mariadb:11                  # bzw. Image aus der Aufgabe
          ports:
            - containerPort: 3306
          envFrom:
            - secretRef:
                name: db-secret
          volumeMounts:
            - name: db-data
              mountPath: /var/lib/mysql
      volumes:
        - name: db-data
          emptyDir: {}                       # für Lab; produktiv: PVC
---
apiVersion: v1
kind: Service
metadata:
  name: iron-db-service
  namespace: iron-namespace
spec:
  type: ClusterIP
  selector:
    db: mariadb
  ports:
    - port: 3306
      targetPort: 3306
```

Das offizielle `mariadb`-Image erkennt auch die Variablen `MARIADB_*`. Die Variablen `MYSQL_*` funktionieren als Alias weiterhin.

### 4. Frontend: Deployment und Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-gallery-deployment
  namespace: iron-namespace
  labels:
    run: iron-gallery
spec:
  replicas: 1
  selector:
    matchLabels:
      run: iron-gallery
  template:
    metadata:
      labels:
        run: iron-gallery
    spec:
      initContainers:
        - name: wait-for-db
          image: busybox:1.36
          command: ["sh", "-c", "until nc -z iron-db-service 3306; do echo warte auf DB; sleep 2; done"]
      containers:
        - name: iron-gallery
          image: <FRONTEND-IMAGE>             # Image aus der Aufgabe
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "100Mi"
            limits:
              cpu: "200m"
              memory: "200Mi"
          env:
            - name: DB_HOST
              value: iron-db-service
            - name: DB_NAME
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: MYSQL_DATABASE
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: MYSQL_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: MYSQL_PASSWORD
---
apiVersion: v1
kind: Service
metadata:
  name: iron-gallery-service
  namespace: iron-namespace
spec:
  type: NodePort
  selector:
    run: iron-gallery
  ports:
    - port: 80
      targetPort: 80
      nodePort: 32678
```

### 5. Bereitstellen und prüfen

```bash
kubectl apply -f db.yaml
kubectl apply -f frontend.yaml

kubectl get all -n iron-namespace
kubectl get pods -n iron-namespace -w
kubectl rollout status deployment/iron-db-deployment -n iron-namespace
kubectl rollout status deployment/iron-gallery-deployment -n iron-namespace
kubectl get endpoints -n iron-namespace
```

### 6. Zugriff

```bash
kubectl get nodes -o wide
curl http://<NODE-IP>:32678

kubectl port-forward svc/iron-gallery-service 8080:80 -n iron-namespace
```

### 7. Verbindung zur Datenbank prüfen

```bash
kubectl exec -it deploy/iron-db-deployment -n iron-namespace -- \
    mariadb -u galleryuser -p'UserPasswort123' gallerydb -e "SHOW TABLES;"

kubectl exec deploy/iron-gallery-deployment -n iron-namespace -- \
    sh -c "nc -zv iron-db-service 3306"

kubectl logs deploy/iron-gallery-deployment -n iron-namespace
```

### Wichtige Regeln für Mehrschicht-Anwendungen

| Punkt | Umsetzung |
|---|---|
| Frontend erreicht Datenbank | Über den **Service-Namen** (`iron-db-service`), nicht über Pod-IPs |
| Datenbank nicht von außen erreichbar | Service-Typ **ClusterIP** |
| Frontend von außen erreichbar | Service-Typ **NodePort** oder Ingress/LoadBalancer |
| Zugangsdaten | In **Secrets**, nicht im YAML/Image |
| Startreihenfolge | **Init Container** wartet auf die Datenbank |
| Persistenz | **PVC** für die Datenbank (Tag 60) |
| Struktur | Eigener **Namespace** |
| Stabilität | **Requests/Limits** und **Probes** |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Frontend zeigt Datenbankfehler | Host, Port, Benutzer oder Passwort in den Variablen falsch |
| `Unknown database` | `MYSQL_DATABASE`/`MARIADB_DATABASE` wurde beim **ersten** Start nicht gesetzt oder Volume enthielt alte Daten |
| Variablen der Datenbank wirken nicht | Initialisierung läuft nur bei **leerem** Datenverzeichnis |
| Frontend bleibt in `Init:0/1` | Datenbank-Service nicht erreichbar: Service-Name, Namespace, Selector prüfen |
| `get endpoints` leer | Service-Selector passt nicht zu Pod-Labels |
| Seite nicht erreichbar | NodePort durch Firewall blockiert oder falsche Node-IP |
| Pods `Pending` | Zu wenig Ressourcen, PVC nicht gebunden |
| Falscher Namespace | `-n iron-namespace` vergessen: `kubectl get pods -A` |

---

## Cheat Sheet

| Thema | Wichtigste Befehle / Felder |
|---|---|
| Env-Variablen | `env`, `envFrom`, `valueFrom` (`configMapKeyRef`, `secretKeyRef`, `fieldRef`), `kubectl exec -- printenv`, `kubectl set env` |
| Grafana | Image `grafana/grafana`, Port **3000**, NodePort-Service, PVC auf `/var/lib/grafana`, `fsGroup: 472` |
| Troubleshooting | `get pods` → `describe pod` (Events) → `logs [--previous]` → YAML prüfen → `rollout undo` |
| Persistent Volumes | PV + PVC + StorageClass, `accessModes`, `persistentVolumeReclaimPolicy`, `kubectl get pv,pvc` |
| Init Containers | `initContainers:`, `logs -c <init>`, Status `Init:0/1` |
| Secrets | `kubectl create secret generic`, `secretKeyRef`, `base64 -d`, `imagePullSecrets` |
| Mehrschicht-App | Namespace, Secret, DB (ClusterIP) + Frontend (NodePort), Init-Container, `get endpoints` |

### Konfigurationsquellen im Vergleich

| | ConfigMap | Secret |
|---|---|---|
| Inhalt | Nicht-vertrauliche Konfiguration | Vertrauliche Daten |
| Speicherung | Klartext | Base64 (nicht verschlüsselt, daher RBAC + Encryption at Rest) |
| Nutzung | Env-Variablen oder Volume | Env-Variablen oder Volume |
| Größe | Max. ca. 1 MiB | Max. ca. 1 MiB |

### Pod-Status und was sie bedeuten

| Status | Erster Blick |
|---|---|
| `Pending` | Scheduling/Ressourcen/PVC |
| `Init:x/y` | Init Container läuft oder hängt |
| `ContainerCreating` | Image/Volume/Secret wird bereitgestellt |
| `ImagePullBackOff` | Image-Name, Tag, Registry-Zugang |
| `CrashLoopBackOff` | `logs --previous`, Startbefehl |
| `CreateContainerConfigError` | ConfigMap/Secret/Key fehlt |
| `OOMKilled` | Speicherlimit zu niedrig |
| `Running` + `READY 0/1` | Readiness-Probe schlägt fehl |

### Nützliche Zusatzbefehle

```bash
kubectl get all -n <namespace>
kubectl get pods -A
kubectl api-resources
kubectl explain pod.spec.containers.env
kubectl config set-context --current --namespace=<ns>
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl top pods
kubectl logs -f deploy/<name>
kubectl exec -it deploy/<name> -- sh
```

---

## Fazit

Dieser Abschnitt bringt die Bausteine für **echte Anwendungen** zusammen: **Umgebungsvariablen** (Tag 57) und **Secrets** (Tag 62) trennen Konfiguration vom Image. **Persistent Volumes** (Tag 60) sichern Daten über die Lebensdauer von Pods hinaus. **Init Containers** (Tag 61) stellen die richtige Startreihenfolge sicher. Mit **Grafana** (Tag 58) und der **mehrschichtigen Anwendung** (Tag 63) werden die Teile zu vollständigen Bereitstellungen aus Deployment, Service, Secret und Speicher verbunden. Mit dem **systematischen Troubleshooting** (Tag 59) lassen sich Fehler zügig eingrenzen: erst Status und Events, dann Logs, dann Konfiguration.
