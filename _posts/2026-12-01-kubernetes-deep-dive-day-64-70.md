---
title: "Kubernetes Deep Dive – Tag 64 bis 70: Python-App reparieren, Redis, MySQL, Guest Book, Jenkins"
date: 2026-12-01
tags: [kubernetes, redis, mysql, guestbook, jenkins, ci-cd, troubleshooting, devops]
---

# Kubernetes Deep Dive – Tag 64 bis 70

Dieser Artikel fasst den Kursabschnitt **Kubernetes Deep Dive** zusammen und dient als Nachschlagewerk. Er baut auf **Kubernetes Advanced (Tag 57–63)** auf. Dort sind Secrets, Persistent Volumes, Init Containers und Fehlersuche beschrieben. Ab Tag 68 beginnt der Einstieg in **Jenkins**.

Die Reihe im Überblick:

1. Tag 1–7: Linux Basics
2. Tag 8–14: System Administration
3. Tag 15–21: Web Server & Datenbanken
4. Tag 22–28: Git Basics
5. Tag 29–35: Advanced Git & Docker
6. Tag 36–42: Docker Fundamentals
7. Tag 43–49: Docker & Kubernetes
8. Tag 50–56: Kubernetes Basics
9. Tag 57–63: Kubernetes Advanced
10. **Tag 64–70: Kubernetes Deep Dive (dieser Artikel)**

> **Hinweis:** Namen, Images, Ports und Passwörter sind Beispiele. Die Passwörter sind Platzhalter und gehören nicht in echte Repositories. Bei Aufgaben mit festen Vorgaben (Namen, Ports, Images) gelten die Werte aus deiner Aufgabenstellung.

## Inhaltsverzeichnis

1. [Tag 64 – Python-App im Kubernetes-Cluster reparieren](#tag-64--python-app-im-kubernetes-cluster-reparieren)
2. [Tag 65 – Redis-Deployment bereitstellen](#tag-65--redis-deployment-bereitstellen)
3. [Tag 66 – MySQL auf Kubernetes bereitstellen](#tag-66--mysql-auf-kubernetes-bereitstellen)
4. [Tag 67 – Guest-Book-Anwendung bereitstellen](#tag-67--guest-book-anwendung-bereitstellen)
5. [Tag 68 – Jenkins-Server einrichten](#tag-68--jenkins-server-einrichten)
6. [Tag 69 – Jenkins-Plugins installieren](#tag-69--jenkins-plugins-installieren)
7. [Tag 70 – Jenkins-Benutzerzugriff konfigurieren](#tag-70--jenkins-benutzerzugriff-konfigurieren)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 64 – Python-App im Kubernetes-Cluster reparieren

Bei einer fehlerhaft bereitgestellten Anwendung gilt dasselbe Vorgehen wie bei Tag 59: **von außen nach innen** prüfen. Python-Webanwendungen (Flask, Django) haben dabei einige typische Stolperfallen.

### Soll-Zustand: funktionierende Python-App

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-deployment
  labels:
    app: python-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: python-app
  template:
    metadata:
      labels:
        app: python-app
    spec:
      containers:
        - name: python-container
          image: meine-registry/python-app:v1
          ports:
            - containerPort: 5000
          readinessProbe:
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: python-service
spec:
  type: NodePort
  selector:
    app: python-app
  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 32345
```

### Vorgehen

```bash
kubectl get deploy,rs,pods,svc,endpoints -o wide
kubectl describe pod <pod>              # Events am Ende lesen
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl get deploy python-deployment -o yaml
kubectl exec -it <pod> -- sh
```

### Typische Fehler und Lösungen

| Symptom | Ursache | Lösung |
|---|---|---|
| `ImagePullBackOff` / `ErrImagePull` | Image-Name oder Tag falsch (Tippfehler, nicht vorhanden) | Name und Tag prüfen, `kubectl set image` |
| `CrashLoopBackOff` | Fehler im Code, fehlendes Modul, falscher Startbefehl | `kubectl logs --previous`, `command`/`args` prüfen |
| `ModuleNotFoundError` | Abhängigkeit fehlt im Image | `requirements.txt` ergänzen, Image neu bauen |
| Pod `Running`, aber nicht erreichbar | App lauscht auf `127.0.0.1` statt `0.0.0.0` | `app.run(host="0.0.0.0")` |
| `Connection refused` über Service | `targetPort` ≠ Port der App | `targetPort` angleichen |
| `kubectl get endpoints` leer | Service-Selector passt nicht zu Pod-Labels | Labels/Selector angleichen |
| NodePort nicht erreichbar | Port außerhalb 30000–32767, Firewall | Port prüfen, Firewall öffnen |
| `READY 0/1` | Readiness-Probe schlägt fehl (falscher Pfad/Port) | Probe korrigieren |
| `CreateContainerConfigError` | ConfigMap/Secret/Key fehlt | Objekt anlegen, Namen prüfen |
| `OOMKilled` | Speicherlimit zu niedrig | `limits.memory` erhöhen |
| App beendet sich sofort (`Completed`) | Falscher Befehl, z. B. `python` ohne Datei | Startbefehl prüfen |
| Falsche Version läuft | Alter Tag/Cache | `imagePullPolicy: Always`, eindeutigen Tag nutzen |

### Fehler in der Praxis beheben

```bash
# Falsches Image korrigieren
kubectl set image deployment/python-deployment python-container=meine-registry/python-app:v2

# Port im Service korrigieren
kubectl patch svc python-service -p '{"spec":{"ports":[{"port":5000,"targetPort":5000,"nodePort":32345}]}}'

# Direkt im Cluster bearbeiten
kubectl edit deployment python-deployment

# Neue Datei anwenden
kubectl apply -f deployment.yaml

# Neustart ohne Änderung
kubectl rollout restart deployment/python-deployment

# Verlauf prüfen
kubectl rollout status deployment/python-deployment
kubectl rollout undo deployment/python-deployment
```

### Test von außen und innen

```bash
kubectl get nodes -o wide
curl http://<NODE-IP>:32345

kubectl port-forward deploy/python-deployment 8080:5000
curl http://localhost:8080

kubectl run test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://python-service:5000
```

### Merkliste für Python in Containern

- App auf **`0.0.0.0`** lauschen lassen
- `containerPort`, `targetPort` und App-Port müssen **übereinstimmen**
- Produktiv **Gunicorn** statt des Flask-Entwicklungsservers
- `PYTHONUNBUFFERED=1` setzen, damit Logs sofort erscheinen
- Abhängigkeiten in `requirements.txt` mit **festen Versionen**
- Konfiguration über **Env/ConfigMap/Secret**, nicht im Code

---

## Tag 65 – Redis-Deployment bereitstellen

**Redis** ist ein In-Memory-Datenspeicher, genutzt als Cache, Session-Speicher und Message Broker. Standardport: **6379**.

### Einfaches Deployment mit Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis-container
          image: redis:7.2-alpine
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: "100m"
              memory: "100Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: redis-service
spec:
  type: ClusterIP
  selector:
    app: redis
  ports:
    - port: 6379
      targetPort: 6379
```

```bash
kubectl apply -f redis.yaml
kubectl get deploy,pods,svc
```

### Mit Konfiguration (ConfigMap) und Volume

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-config
data:
  redis.conf: |
    maxmemory 100mb
    maxmemory-policy allkeys-lru
    appendonly yes
```

```yaml
spec:
  template:
    spec:
      containers:
        - name: redis-container
          image: redis:7.2-alpine
          command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
          ports:
            - containerPort: 6379
          volumeMounts:
            - name: config
              mountPath: /usr/local/etc/redis
            - name: data
              mountPath: /data
      volumes:
        - name: config
          configMap:
            name: redis-config
        - name: data
          emptyDir: {}                     # Test; produktiv: PVC
```

### Mit Passwort

```bash
kubectl create secret generic redis-secret --from-literal=password='RedisPasswort123'
```

```yaml
containers:
  - name: redis-container
    image: redis:7.2-alpine
    command: ["sh", "-c", "redis-server --requirepass \"$REDIS_PASSWORD\""]
    env:
      - name: REDIS_PASSWORD
        valueFrom:
          secretKeyRef:
            name: redis-secret
            key: password
```

### Testen

```bash
kubectl exec -it deploy/redis-deployment -- redis-cli ping            # PONG
kubectl exec -it deploy/redis-deployment -- redis-cli set name test
kubectl exec -it deploy/redis-deployment -- redis-cli get name
kubectl exec -it deploy/redis-deployment -- redis-cli info memory
kubectl exec -it deploy/redis-deployment -- redis-cli -a 'RedisPasswort123' ping    # mit Passwort

kubectl logs deploy/redis-deployment
kubectl port-forward svc/redis-service 6379:6379
redis-cli -h 127.0.0.1 ping
```

### Wichtige Redis-Befehle

| Befehl | Bedeutung |
|---|---|
| `PING` | Verbindungstest, Antwort `PONG` |
| `SET key value` / `GET key` | Wert schreiben/lesen |
| `KEYS *` / `SCAN 0` | Schlüssel auflisten (`SCAN` produktiv bevorzugen) |
| `DEL key` | Schlüssel löschen |
| `EXPIRE key 60` / `TTL key` | Ablaufzeit setzen/anzeigen |
| `INFO` | Serverstatus |
| `DBSIZE` | Anzahl der Schlüssel |
| `FLUSHALL` | **Alles löschen** (Vorsicht) |

### Persistenz

| Verfahren | Beschreibung |
|---|---|
| **RDB** | Schnappschüsse in Intervallen (`save 900 1`) |
| **AOF** (`appendonly yes`) | Jede Schreiboperation wird protokolliert, sicherer |

Ohne Volume gehen Daten beim Neustart des Pods verloren. Für dauerhafte Daten ein **PVC** auf `/data` einbinden (siehe Tag 60).

### Hinweise zu Replikation und Hochverfügbarkeit

- Redis ist **single-threaded** bei Befehlen und nicht für Deployments mit mehreren Replikas als gemeinsamer Speicher gedacht. Jeder Pod hätte **eigene Daten**.
- Für Replikation: Leader/Follower (siehe Tag 67), **StatefulSet**, Redis Sentinel oder Redis Cluster
- Als Cache hinter einer Anwendung genügt oft **ein** Pod

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Pod `CrashLoopBackOff` | Fehler in `redis.conf` oder Startbefehl: `kubectl logs` |
| `NOAUTH Authentication required` | Passwort fehlt: `-a` bzw. `AUTH` |
| Anwendung erreicht Redis nicht | Service-Name/Port prüfen, `kubectl get endpoints redis-service` |
| `Connection refused` von außen | Service ist `ClusterIP`, `NodePort` oder `port-forward` nutzen |
| `OOM command not allowed` | `maxmemory` erreicht: Policy, Limit oder Speicher anpassen |
| Daten nach Neustart weg | Kein Volume/keine Persistenz |
| `Can't open the append only file` | Rechte auf `/data`: `fsGroup` bzw. `runAsUser` prüfen |

---

## Tag 66 – MySQL auf Kubernetes bereitstellen

Eine Datenbank braucht **dauerhaften Speicher**, **Zugangsdaten** (Secret) und einen **Service**, über den Anwendungen sie erreichen. Standardport: **3306**.

### 1. Secret

```bash
kubectl create secret generic mysql-secret \
    --from-literal=MYSQL_ROOT_PASSWORD='RootPasswort123' \
    --from-literal=MYSQL_DATABASE=kodedb \
    --from-literal=MYSQL_USER=kodeuser \
    --from-literal=MYSQL_PASSWORD='UserPasswort123'
```

### 2. Persistent Volume und Claim

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data/mysql
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 3Gi
```

> `hostPath` eignet sich nur für Single-Node-Labs. Auf echten Clustern eine StorageClass mit dynamischer Bereitstellung verwenden und das PV weglassen.

### 3. Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
  labels:
    app: mysql
spec:
  replicas: 1
  strategy:
    type: Recreate                 # wichtig bei RWO-Volume und einer Instanz
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
          envFrom:
            - secretRef:
                name: mysql-secret
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              memory: "1Gi"
          readinessProbe:
            exec:
              command: ["sh", "-c", "mysqladmin ping -h 127.0.0.1 -p\"$MYSQL_ROOT_PASSWORD\""]
            initialDelaySeconds: 20
            periodSeconds: 10
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pvc
```

`strategy: Recreate` beendet den alten Pod **vor** dem Start des neuen. Mit `RollingUpdate` würden zwei MySQL-Instanzen auf demselben Datenverzeichnis starten und sich blockieren.

### 4. Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-service
spec:
  type: ClusterIP                  # NodePort nur für Tests von außen
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
```

Mit `type: NodePort` und `nodePort: 30007` ist die Datenbank von außen erreichbar. Das sollte nur in Lab-Umgebungen genutzt werden.

### 5. Bereitstellen und prüfen

```bash
kubectl apply -f mysql-secret.yaml -f mysql-pv-pvc.yaml -f mysql-deployment.yaml -f mysql-service.yaml
kubectl get pv,pvc,deploy,pods,svc
kubectl logs deploy/mysql-deployment
kubectl rollout status deployment/mysql-deployment
```

### 6. Zugriff und Test

```bash
kubectl exec -it deploy/mysql-deployment -- mysql -u root -p
kubectl exec -it deploy/mysql-deployment -- mysql -u kodeuser -p'UserPasswort123' kodedb -e "SHOW DATABASES; SELECT VERSION();"

# Temporärer Client-Pod
kubectl run mysql-client --rm -it --image=mysql:8.0 --restart=Never -- \
    mysql -h mysql-service -u kodeuser -p'UserPasswort123' kodedb

kubectl port-forward svc/mysql-service 3306:3306
mysql -h 127.0.0.1 -P 3306 -u kodeuser -p
```

### Backup und Restore

```bash
kubectl exec deploy/mysql-deployment -- sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" --all-databases' > backup.sql
kubectl exec -i deploy/mysql-deployment -- sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD"' < backup.sql
```

### Umgebungsvariablen des Images

| Variable | Bedeutung |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Root-Passwort (**erforderlich**) |
| `MYSQL_DATABASE` | Datenbank, die beim ersten Start angelegt wird |
| `MYSQL_USER` / `MYSQL_PASSWORD` | Zusätzlicher Benutzer mit Rechten auf `MYSQL_DATABASE` |
| `MYSQL_ALLOW_EMPTY_PASSWORD` | Leeres Root-Passwort erlauben (nur Test) |

Die Variablen wirken nur bei der **Erstinitialisierung** eines **leeren** Datenverzeichnisses.

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| PVC `Pending` | Kein passendes PV: `storageClassName`, Größe, `accessModes` abgleichen |
| `database is uninitialized and password option is not specified` | `MYSQL_ROOT_PASSWORD` fehlt: Secret-Namen und Key prüfen |
| `--initialize specified but the data directory has files in it` | Datenverzeichnis nicht leer (z. B. `lost+found` auf eigenem Dateisystem): Unterordner nutzen (`subPath: mysql`) |
| Pod `CrashLoopBackOff` mit Rechtefehlern | Volume-Rechte: `securityContext.fsGroup: 999` |
| Anwendung: `Access denied` | Passwort/Benutzer falsch, Secret nach Erststart geändert (wirkt nicht auf bestehende Daten) |
| Anwendung erreicht DB nicht | Service-Name, Namespace und Selector prüfen, `kubectl get endpoints mysql-service` |
| Zwei Pods blockieren sich | `strategy: Recreate` verwenden |
| `Multi-Attach error` | RWO-Volume ist noch an Pod auf anderem Node gebunden |
| Daten weg nach Pod-Neustart | Kein PVC oder `emptyDir` verwendet |

`subPath`-Beispiel:

```yaml
volumeMounts:
  - name: mysql-storage
    mountPath: /var/lib/mysql
    subPath: mysql
```

### Hinweis: Deployment oder StatefulSet?

Für **eine** Datenbankinstanz reicht ein Deployment mit `Recreate`. Für **mehrere Replikas mit eigenem Speicher** und stabilen Namen (Replikation, Cluster) ist ein **StatefulSet** mit `volumeClaimTemplates` richtig.

---

## Tag 67 – Guest-Book-Anwendung bereitstellen

Die **Guest-Book-Anwendung** ist ein klassisches Kubernetes-Beispiel für eine **mehrschichtige Anwendung**: ein PHP-Frontend speichert Einträge in Redis. Redis läuft als **Leader** (Schreiben) und **Follower** (Lesen).

> **Hinweis:** Dieser Abschnitt folgt dem bekannten Beispiel aus der Kubernetes-Dokumentation. Images, Namen und Ports der Kurs-Aufgabe können abweichen. Die Images stammen aus der Google-Samples-Registry. Prüfe, ob sie in deiner Umgebung erreichbar sind.

### Architektur

```text
Browser --> frontend (NodePort, 3 Replikas)
              ├── schreibt --> redis-leader   (Service, 1 Pod)
              └── liest   --> redis-follower  (Service, 2 Pods) <-- repliziert von redis-leader
```

### 1. Redis-Leader

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-leader
  labels:
    app: redis
    role: leader
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
        role: leader
        tier: backend
    spec:
      containers:
        - name: leader
          image: redis:6.0.5
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis-leader
  labels:
    app: redis
    role: leader
    tier: backend
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
    role: leader
    tier: backend
```

### 2. Redis-Follower

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-follower
  labels:
    app: redis
    role: follower
    tier: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
        role: follower
        tier: backend
    spec:
      containers:
        - name: follower
          image: us-docker.pkg.dev/google-samples/containers/gke/gb-redis-follower:v2
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis-follower
  labels:
    app: redis
    role: follower
    tier: backend
spec:
  ports:
    - port: 6379
  selector:
    app: redis
    role: follower
    tier: backend
```

Der Follower verbindet sich per DNS-Name `redis-leader` mit dem Leader. Deshalb muss der **Service-Name** `redis-leader` heißen.

> **Achtung bei den Selektoren:** Die `matchLabels` der beiden Redis-Deployments dürfen sich nicht gegenseitig die Pods "wegnehmen". Im Original sind die Selektoren des Deployments durch die zusätzlichen Labels `role`/`tier` abgesichert. Prüfe mit `kubectl get pods --show-labels`, dass jedes Deployment nur seine eigenen Pods verwaltet. Im Zweifel `role` in den `matchLabels` ergänzen.

### 3. Frontend

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
      tier: frontend
  template:
    metadata:
      labels:
        app: guestbook
        tier: frontend
    spec:
      containers:
        - name: php-redis
          image: us-docker.pkg.dev/google-samples/containers/gke/gb-frontend:v5
          env:
            - name: GET_HOSTS_FROM
              value: "dns"
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30009
  selector:
    app: guestbook
    tier: frontend
```

### 4. Bereitstellen und prüfen

```bash
kubectl apply -f redis-leader.yaml -f redis-follower.yaml -f frontend.yaml

kubectl get deployments
kubectl get pods --show-labels
kubectl get svc
kubectl get endpoints
kubectl rollout status deployment/frontend
```

### 5. Zugriff

```bash
kubectl get nodes -o wide
# Browser: http://<NODE-IP>:30009

kubectl port-forward svc/frontend 8080:80
# Browser: http://localhost:8080
```

Nachrichten ins Gästebuch eintragen. Sie landen im Leader und werden an die Follower repliziert.

### 6. Funktion und Replikation prüfen

```bash
kubectl exec deploy/redis-leader -- redis-cli info replication
kubectl exec deploy/redis-leader -- redis-cli keys '*'
kubectl exec deploy/redis-follower -- redis-cli info replication
kubectl logs deploy/frontend
```

### 7. Skalieren

```bash
kubectl scale deployment/frontend --replicas=5
kubectl scale deployment/redis-follower --replicas=3
kubectl get pods -l tier=frontend
```

### 8. Aufräumen

```bash
kubectl delete -f frontend.yaml -f redis-follower.yaml -f redis-leader.yaml
```

### Konzepte, die dieses Beispiel zeigt

| Konzept | Umsetzung |
|---|---|
| Mehrschichtige Architektur | Frontend + Backend (Redis) |
| Service Discovery per DNS | `redis-leader`, `redis-follower` als Hostnamen |
| Trennung von Lesen/Schreiben | Leader schreibt, Follower lesen |
| Skalierung | Frontend und Follower einzeln skalierbar |
| Labels und Selektoren | `app`, `role`, `tier` ordnen Pods den Services zu |
| Externer Zugriff | NodePort-Service nur für das Frontend |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Frontend zeigt Redis-Fehler | `redis-leader`/`redis-follower`-Service fehlt, Name falsch, Pods nicht `Ready` |
| `ImagePullBackOff` | Image-Registry/Tag nicht erreichbar: Image-Namen prüfen |
| Einträge gehen nach Neustart verloren | Redis ohne persistentes Volume (im Beispiel bewusst einfach) |
| Follower repliziert nicht | `redis-cli info replication`, DNS-Name `redis-leader` auflösbar? |
| Seite nicht erreichbar | NodePort/Firewall, `kubectl get endpoints frontend` |
| Deployments "stehlen" Pods | Selektoren überlappen, Labels präzisieren |
| Lese-/Schreibfehler | `GET_HOSTS_FROM=dns` fehlt |

---

## Tag 68 – Jenkins-Server einrichten

**Jenkins** ist ein Open-Source-Automatisierungsserver für **CI/CD**: Er baut, testet und liefert Software automatisch aus. Er ist in Java geschrieben und läuft standardmäßig auf Port **8080**.

### Begriffe

| Begriff | Bedeutung |
|---|---|
| **Job / Projekt** | Konfigurierte Aufgabe (Freestyle, Pipeline) |
| **Pipeline** | Build-/Deploy-Ablauf als Code (`Jenkinsfile`) |
| **Agent / Node** | Rechner, auf dem Builds laufen |
| **Plugin** | Erweiterung, die Funktionen ergänzt (Git, Docker, Kubernetes ...) |
| **JENKINS_HOME** | Datenverzeichnis (`/var/lib/jenkins`) |
| **Controller** | Der Jenkins-Server selbst, der Jobs verwaltet |

### Voraussetzungen

- Java 17 oder 21 (je nach Jenkins-Version, in der Dokumentation prüfen)
- Mindestens 2 GB RAM empfohlen, ausreichend Plattenplatz
- Offener Port 8080

### Installation auf RHEL / Rocky / Alma

```bash
sudo dnf install -y fontconfig java-17-openjdk

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key

sudo dnf install -y jenkins
sudo systemctl daemon-reload
sudo systemctl enable --now jenkins
```

### Installation auf Debian / Ubuntu

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-17-jre

sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
    https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | \
    sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
```

> Schlüsseldatei und Repository-URL ändern sich gelegentlich. Prüfe sie vor der Veröffentlichung gegen jenkins.io/doc/book/installing/linux.

### Installation mit Docker

```bash
docker run -d --name jenkins \
    -p 8080:8080 -p 50000:50000 \
    -v jenkins_home:/var/jenkins_home \
    --restart unless-stopped \
    jenkins/jenkins:lts-jdk17
```

### Status, Firewall, Logs

```bash
systemctl status jenkins
sudo journalctl -u jenkins -f
ss -tulpn | grep 8080

sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
# Ubuntu: sudo ufw allow 8080/tcp
```

### Ersteinrichtung im Browser

1. `http://<server-ip>:8080` aufrufen
2. Initiales Admin-Passwort lesen:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
# Docker: docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

3. **Install suggested plugins** wählen (oder Plugins selbst auswählen)
4. **Ersten Admin-Benutzer** anlegen
5. **Jenkins-URL** bestätigen

### Wichtige Pfade

| Pfad | Inhalt |
|---|---|
| `/var/lib/jenkins` | `JENKINS_HOME`: Jobs, Konfiguration, Plugins, Benutzer |
| `/var/lib/jenkins/jobs/` | Job-Konfigurationen und Build-Verläufe |
| `/var/lib/jenkins/plugins/` | Installierte Plugins |
| `/var/lib/jenkins/secrets/` | Geheimnisse, initiales Passwort |
| `/var/log/jenkins/jenkins.log` | Logdatei |
| `/etc/sysconfig/jenkins` (RHEL älter) oder systemd-Override | Startoptionen |

### Port oder Java-Optionen ändern

```bash
sudo systemctl edit jenkins
```

```ini
[Service]
Environment="JENKINS_PORT=9090"
Environment="JAVA_OPTS=-Xms512m -Xmx1536m -Djava.awt.headless=true"
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart jenkins
```

### Ersten Job testen (Freestyle)

1. **New Item** → Name → **Freestyle project**
2. Unter **Build Steps** → **Execute shell**: `echo "Hallo von Jenkins"; hostname; date`
3. **Save** → **Build Now** → Build #1 → **Console Output**

### Erste Pipeline

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { sh 'echo Baue Anwendung' }
        }
        stage('Test') {
            steps { sh 'echo Teste Anwendung' }
        }
        stage('Deploy') {
            steps { sh 'echo Deploye Anwendung' }
        }
    }
}
```

### Reverse Proxy und HTTPS

Jenkins sollte produktiv hinter Nginx/Apache mit **HTTPS** laufen. Dann in **Manage Jenkins → System → Jenkins URL** die externe URL eintragen.

### Backup

```bash
sudo systemctl stop jenkins
sudo tar -czf jenkins-backup-$(date +%F).tar.gz /var/lib/jenkins
sudo systemctl start jenkins
```

Gesichert werden vor allem `config.xml`, `jobs/`, `users/`, `plugins/`, `secrets/` und `credentials.xml`.

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Dienst startet nicht | `journalctl -u jenkins`: meist falsche Java-Version oder Port belegt |
| `Job for jenkins.service failed` | Java fehlt oder ist zu alt: `java -version` |
| Port 8080 belegt | `ss -tulpn \| grep 8080`, anderen Port setzen |
| Seite nicht erreichbar | Firewall/Security Group, Dienst läuft nicht |
| Initiales Passwort nicht auffindbar | `/var/lib/jenkins/secrets/initialAdminPassword`, Docker: Container-Log |
| Wenig Speicher | `-Xmx` anpassen, Swap, Server vergrößern |
| `No valid crumb` | Reverse Proxy entfernt Header, Jenkins-URL und Proxy-Konfiguration prüfen |
| Plugins lassen sich nicht laden | Kein Internetzugang/Proxy: Proxy unter *Manage Jenkins → Plugins → Advanced* setzen |

---

## Tag 69 – Jenkins-Plugins installieren

**Plugins** erweitern Jenkins um Funktionen (Quellcodeverwaltung, Build-Werkzeuge, Benachrichtigungen, Cloud-Anbindung ...). Fast alle Fähigkeiten von Jenkins kommen aus Plugins.

### Über die Weboberfläche

1. **Manage Jenkins** → **Plugins**
2. Reiter **Available plugins**: Plugin suchen (z. B. `Git`, `Pipeline`, `Docker`)
3. Plugin anhaken → **Install** (bzw. **Install after restart**)
4. Auf der Fortschrittsseite **Restart Jenkins when installation is complete and no jobs are running** wählen, falls nötig

Weitere Reiter:

| Reiter | Inhalt |
|---|---|
| **Updates** | Verfügbare Aktualisierungen installierter Plugins |
| **Available plugins** | Plugins aus dem Update-Center |
| **Installed plugins** | Installierte Plugins (aktivieren, deaktivieren, deinstallieren) |
| **Advanced settings** | Proxy, manueller Upload (`.hpi`), Update-Site |

### Nützliche Plugins

| Plugin | Zweck |
|---|---|
| **Git** / **GitHub** / **GitLab** | Quellcode holen, Webhooks |
| **Pipeline** | Pipelines als Code (`Jenkinsfile`) |
| **Credentials Binding** | Zugangsdaten sicher in Builds nutzen |
| **SSH Agent** | SSH-Schlüssel in Pipelines verwenden |
| **Docker Pipeline** | Docker in Pipelines |
| **Kubernetes** | Build-Agenten als Pods im Cluster |
| **Role-based Authorization Strategy** | Rollenbasierte Zugriffsrechte (Tag 70) |
| **Matrix Authorization Strategy** | Rechte-Matrix |
| **Email Extension** / **Slack Notification** | Benachrichtigungen |
| **Blue Ocean** | Alternative Pipeline-Oberfläche |
| **Timestamper** | Zeitstempel in der Konsolenausgabe |
| **Workspace Cleanup** | Arbeitsverzeichnis aufräumen |
| **Configuration as Code** | Jenkins-Konfiguration per YAML |

### Per Kommandozeile (Jenkins CLI)

```bash
# CLI-Client herunterladen
wget http://localhost:8080/jnlpJars/jenkins-cli.jar

# Plugin installieren (Benutzer und API-Token nötig)
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN install-plugin git
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN install-plugin git workflow-aggregator -restart
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN list-plugins
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN safe-restart
```

API-Token erzeugen: Benutzer (oben rechts) → **Security** → **API Token** → **Add new Token**.

### Manuell (`.hpi`/`.jpi`-Datei, auch offline)

```bash
# Per Weboberfläche: Plugins → Advanced settings → Deploy Plugin (Datei hochladen)

# Oder direkt ins Verzeichnis kopieren
sudo cp git.hpi /var/lib/jenkins/plugins/
sudo chown jenkins:jenkins /var/lib/jenkins/plugins/git.hpi
sudo systemctl restart jenkins
```

Abhängigkeiten müssen dabei **selbst** mitinstalliert werden.

### Im Docker-Image einbauen

```dockerfile
FROM jenkins/jenkins:lts-jdk17
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
```

`plugins.txt`:

```text
git:latest
workflow-aggregator:latest
credentials-binding:latest
role-strategy:latest
```

### Neustart

```text
http://<server>:8080/safeRestart     # wartet, bis laufende Builds fertig sind
http://<server>:8080/restart         # sofortiger Neustart
```

```bash
sudo systemctl restart jenkins
```

### Plugins aktualisieren und entfernen

- **Updates**: Reiter *Updates* → auswählen → **Update** (vorher Backup von `JENKINS_HOME`)
- **Deaktivieren/Deinstallieren**: Reiter *Installed plugins*
- **Abhängigkeiten** beachten: Andere Plugins können das Plugin benötigen

### Plugin installiert, aber nicht sichtbar?

```bash
ls /var/lib/jenkins/plugins/
sudo tail -f /var/log/jenkins/jenkins.log
```

Neue Plugins erscheinen oft erst **nach einem Neustart** in den Job-Konfigurationen.

### Best Practices

- Nur **benötigte** Plugins installieren (weniger Angriffsfläche, weniger Updates)
- Regelmäßig auf **Sicherheitswarnungen** prüfen (*Manage Jenkins* zeigt Hinweise)
- Vor Updates **Backup** von `JENKINS_HOME`
- Plugins in **Test-Instanz** prüfen
- Versionen in `plugins.txt` **festlegen**, wenn reproduzierbare Installationen nötig sind
- Nicht mehr gepflegte Plugins ersetzen

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Liste der verfügbaren Plugins ist leer | Kein Zugriff auf das Update-Center: Internet/Proxy prüfen, *Check now* |
| Installation schlägt fehl | Abhängigkeiten fehlen oder Jenkins-Version zu alt: Fehlermeldung prüfen |
| `Failed to load: ...` nach Neustart | Inkompatible Plugin-Version: Plugin deaktivieren/aktualisieren |
| Jenkins startet nach Update nicht | Plugin aus `plugins/` entfernen (`.jpi` und gleichnamigen Ordner), Neustart |
| `SSL`-Fehler beim Laden | Proxy/Zertifikat; Zeit des Servers prüfen (`timedatectl`) |
| Plugin-Funktion fehlt im Job | Neustart nötig, oder Plugin deaktiviert |

---

## Tag 70 – Jenkins-Benutzerzugriff konfigurieren

Jenkins trennt zwei Dinge:

| Konzept | Frage | Einstellung |
|---|---|---|
| **Security Realm** (Authentifizierung) | **Wer** bist du? | Benutzerdatenbank: Jenkins-intern, LDAP, Active Directory, GitHub OAuth ... |
| **Authorization** (Autorisierung) | **Was** darfst du? | Rechtemodell: Matrix, rollenbasiert, projektbasiert ... |

Konfiguration unter **Manage Jenkins → Security**.

### 1. Security Realm: Benutzer verwalten

- Option **Jenkins' own user database**
- **Allow users to sign up** nur zum Testen aktivieren (sonst können sich Unbekannte registrieren)

Benutzer anlegen: **Manage Jenkins → Users → Create User**. Eingaben: Benutzername, Passwort, Name, E-Mail.

### 2. Authorization: Rechtemodelle

| Modell | Beschreibung |
|---|---|
| **Anyone can do anything** | Kein Schutz (nur für Tests) |
| **Legacy mode** | Veraltet |
| **Logged-in users can do anything** | Jeder angemeldete Benutzer hat volle Rechte. Option, anonymen Lesezugriff zu verbieten |
| **Matrix-based security** | Rechte pro Benutzer/Gruppe in einer Tabelle |
| **Project-based Matrix Authorization Strategy** | Matrix global **plus** zusätzliche Rechte pro Job |
| **Role-Based Strategy** (Plugin) | Rollen mit Rechten, Benutzer werden Rollen zugewiesen |

### 3. Matrix-based security einrichten

1. **Manage Jenkins → Security → Authorization → Matrix-based security**
2. **Add user or group**: Benutzernamen eintragen (Gruppen wie `authenticated`, `anonymous` gibt es vordefiniert)
3. Rechte in der Matrix anhaken
4. **Save**

> ⚠️ **Zuerst** den Admin-Benutzer mit **Administer** eintragen, sonst sperrt man sich aus.

Wichtige Rechte:

| Bereich | Recht | Bedeutung |
|---|---|---|
| Overall | **Administer** | Volle Kontrolle |
| Overall | **Read** | Jenkins ansehen und anmelden |
| Job | **Read** | Jobs ansehen |
| Job | **Build** | Builds starten |
| Job | **Configure** | Jobs bearbeiten |
| Job | **Create** / **Delete** | Jobs anlegen/löschen |
| Job | **Cancel** | Builds abbrechen |
| Job | **Workspace** | Arbeitsverzeichnis lesen |
| Run | **Delete** / **Update** | Build-Verlauf verwalten |
| View | **Read** / **Configure** / **Create** | Ansichten |
| Credentials | **View** / **Create** / **Update** | Zugangsdaten verwalten |
| Agent | **Connect** / **Configure** | Build-Agenten |

### Beispielrechte

| Benutzer | Rechte |
|---|---|
| `admin` | Overall: Administer |
| `developer` | Overall: Read, Job: Read, Build, Cancel, Workspace |
| `viewer` | Overall: Read, Job: Read |
| `anonymous` | keine |

### 4. Role-Based Authorization Strategy

Dafür das Plugin **Role-based Authorization Strategy** installieren (Tag 69), danach unter **Authorization** die Option **Role-Based Strategy** wählen.

1. **Manage Jenkins → Manage and Assign Roles → Manage Roles**
   - **Global roles**: z. B. `admin`, `developer`, `viewer`
   - **Item roles**: Rollen für Jobs per **Regex-Muster**, z. B. `dev-.*` oder `prod-.*`
2. **Assign Roles**: Benutzer den Rollen zuweisen

Beispiel:

| Rolle | Typ | Muster | Rechte |
|---|---|---|---|
| `admin` | Global | – | alle |
| `developer` | Global | – | Overall/Read |
| `dev-team` | Item | `dev-.*` | Build, Configure, Read, Workspace |
| `prod-readonly` | Item | `prod-.*` | Read |

Dadurch dürfen Entwickler nur Jobs mit Präfix `dev-` bearbeiten und Jobs mit `prod-` nur ansehen.

### 5. Projektbezogene Rechte

Bei **Project-based Matrix Authorization**: im Job unter **Configure → Enable project-based security** zusätzliche Rechte für einzelne Benutzer setzen.

### 6. Weitere Sicherheitseinstellungen

| Einstellung | Empfehlung |
|---|---|
| **Anonymous read access** | Deaktivieren |
| **CSRF Protection** (Crumb Issuer) | Aktiviert lassen |
| **Agent → Controller Security** | Aktiviert lassen |
| **API-Token** statt Passwort für Skripte | Pro Benutzer erzeugen (Benutzer → Security) |
| **HTTPS** | Über Reverse Proxy |
| **Zugangsdaten** | Im Credentials-Store, nie im Job-Skript |
| **Controller** | Keine Builds auf dem Controller (`Built-In Node` mit 0 Executors) |

### 7. Externe Benutzerverwaltung (Überblick)

- **LDAP / Active Directory**: Security Realm → LDAP, Server, Base-DN und Bind-Benutzer eintragen
- **GitHub/GitLab OAuth**: Plugin installieren, OAuth-App anlegen
- **SAML/OIDC**: Plugins für Single Sign-On

### 8. Aussperren: Zugriff wiederherstellen

Hat man sich ausgesperrt, Sicherheit **vorübergehend** abschalten:

```bash
sudo systemctl stop jenkins
sudo cp /var/lib/jenkins/config.xml /var/lib/jenkins/config.xml.bak
sudo vim /var/lib/jenkins/config.xml
```

Im `config.xml` den Block `<useSecurity>true</useSecurity>` auf `false` setzen (und ggf. `<authorizationStrategy>`/`<securityRealm>`-Abschnitte entfernen):

```bash
sudo systemctl start jenkins
```

Danach unter **Manage Jenkins → Security** Sicherheit sofort wieder korrekt einrichten.

### 9. Prüfen

- Mit Testbenutzer in privatem Fenster anmelden
- Prüfen, ob **Build Now**, **Configure** und die Menüpunkte der Rolle entsprechen
- Als **anonymer** Benutzer: Zugriff auf `http://<server>:8080` sollte Anmeldung verlangen

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Benutzer sieht keine Jobs | **Overall: Read** und **Job: Read** fehlen |
| `Access Denied` / `... is missing the Overall/Read permission` | Benutzer in der Matrix nicht eingetragen |
| Benutzer kann nicht bauen | **Job: Build** fehlt |
| Nach Umstellung kein Admin-Zugriff | Admin nicht mit **Administer** eingetragen: Wiederherstellung (Punkt 8) |
| Rollen wirken nicht | Falsche Authorization-Strategie gewählt, Muster (Regex) passt nicht |
| Benutzer fehlt in der Liste | Benutzer wurde noch nicht angelegt oder hat sich noch nie angemeldet |
| Skript-Zugriff scheitert (`403`) | API-Token statt Passwort nutzen, Crumb/CSRF beachten |

---

## Cheat Sheet

| Thema | Wichtigste Befehle / Konzepte |
|---|---|
| Python-App reparieren | `get pods,svc,endpoints`, `describe`, `logs --previous`, `0.0.0.0`, Ports abgleichen |
| Redis | `redis-cli ping`, Port 6379, ConfigMap für `redis.conf`, Volume auf `/data` |
| MySQL | Secret + PV/PVC + Deployment (`Recreate`) + Service, Port 3306, `subPath` bei `lost+found` |
| Guest Book | Frontend (NodePort) + Redis Leader/Follower, DNS-Namen als Hosts |
| Jenkins-Server | Java, Repo, `systemctl enable --now jenkins`, Port 8080, `initialAdminPassword` |
| Jenkins-Plugins | *Manage Jenkins → Plugins*, `jenkins-cli.jar install-plugin`, `safeRestart` |
| Jenkins-Zugriff | Security Realm + Authorization, Matrix oder Role-Based, Admin zuerst eintragen |

### Datenbank-Bereitstellungen im Vergleich

| | Redis (Tag 65) | MySQL (Tag 66) |
|---|---|---|
| Port | 6379 | 3306 |
| Zweck | Cache, Sessions, Queue | Relationale Daten |
| Persistenz | Optional (RDB/AOF) | **Pflicht** (PVC) |
| Zugangsdaten | `requirepass` per Secret | Root-/User-Passwort per Secret |
| Deployment-Strategie | Standard | `Recreate` bei RWO-Volume |
| Test | `redis-cli ping` | `mysql -u ... -e "SHOW DATABASES;"` |

### Jenkins: Wichtige Pfade und Adressen

| Pfad / URL | Bedeutung |
|---|---|
| `/var/lib/jenkins` | Datenverzeichnis `JENKINS_HOME` |
| `/var/lib/jenkins/secrets/initialAdminPassword` | Erstes Admin-Passwort |
| `/var/log/jenkins/jenkins.log` | Logdatei |
| `http://<server>:8080/safeRestart` | Sicherer Neustart |
| `http://<server>:8080/jnlpJars/jenkins-cli.jar` | CLI-Client |
| *Manage Jenkins → Plugins / Security / Users* | Verwaltung in der Oberfläche |

### Fehlersuche: Anwendung auf Kubernetes funktioniert nicht

1. `kubectl get pods,svc,endpoints` → Status, Endpoints
2. `kubectl describe pod` → Events
3. `kubectl logs [--previous]` → Fehlermeldung der Anwendung
4. Labels, Selektoren, Ports und Namen vergleichen
5. Von innen testen (`kubectl run test ... wget`), dann von außen (NodePort)
6. Fix anwenden (`set image`, `patch`, `edit`, `apply`) und `rollout status` prüfen

---

## Fazit

Dieser Abschnitt vertieft Kubernetes mit **praxisnahen Anwendungsfällen**: eine fehlerhafte **Python-App** systematisch reparieren (Tag 64), **Redis** (Tag 65) und **MySQL** (Tag 66) als typische Backend-Dienste betreiben und im **Guest Book** (Tag 67) mehrere Schichten zu einer vollständigen Anwendung verbinden. Danach beginnt mit **Jenkins** der Einstieg in **CI/CD**: Server einrichten (Tag 68), mit **Plugins** erweitern (Tag 69) und mit Benutzern, Rollen und Rechten **absichern** (Tag 70). Der gemeinsame Nenner ist das saubere Zusammenspiel aus **Konfiguration, Speicher, Netzwerk und Zugriffsrechten**, und dass man bei Problemen immer zuerst Status, Events und Logs prüft.
