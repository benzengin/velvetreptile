---
title: "Kubernetes Basics – Tag 50 bis 56: Resource Limits, Rolling Updates, Rollback, Volumes, Sidecar, Nginx-Deployment"
date: 2026-12-01
tags: [kubernetes, kubectl, resource-limits, rolling-update, rollback, volumes, sidecar, nginx, devops]
---

# Kubernetes Basics – Tag 50 bis 56

Dieser Artikel fasst den Kursabschnitt **Kubernetes Basics** zusammen und dient als Nachschlagewerk. Er baut auf **Docker & Kubernetes (Tag 43–49)** auf. Dort sind Pods, Deployments und Services beschrieben.

Die Reihe im Überblick:

1. Tag 1–7: Linux Basics
2. Tag 8–14: System Administration
3. Tag 15–21: Web Server & Datenbanken
4. Tag 22–28: Git Basics
5. Tag 29–35: Advanced Git & Docker
6. Tag 36–42: Docker Fundamentals
7. Tag 43–49: Docker & Kubernetes
8. **Tag 50–56: Kubernetes Basics (dieser Artikel)**

> **Hinweis:** Namen, Images, Ports und Pfade sind Beispiele. Alle Befehle setzen einen funktionierenden Cluster und konfiguriertes `kubectl` voraus (`kubectl get nodes`).

## Inhaltsverzeichnis

1. [Tag 50 – Resource Limits in Pods setzen](#tag-50--resource-limits-in-pods-setzen)
2. [Tag 51 – Rolling Updates durchführen](#tag-51--rolling-updates-durchführen)
3. [Tag 52 – Deployment auf frühere Version zurücksetzen](#tag-52--deployment-auf-frühere-version-zurücksetzen)
4. [Tag 53 – VolumeMounts-Probleme beheben](#tag-53--volumemounts-probleme-beheben)
5. [Tag 54 – Shared Volumes](#tag-54--shared-volumes)
6. [Tag 55 – Sidecar-Container](#tag-55--sidecar-container)
7. [Tag 56 – Nginx-Webserver im Kubernetes-Cluster bereitstellen](#tag-56--nginx-webserver-im-kubernetes-cluster-bereitstellen)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 50 – Resource Limits in Pods setzen

Ohne Vorgaben darf ein Container so viel CPU und RAM verbrauchen, wie der Node hergibt. Das kann andere Pods verdrängen. **Requests** und **Limits** steuern das.

| Begriff | Bedeutung |
|---|---|
| **Request** | Garantierte Mindestmenge. Der Scheduler platziert den Pod nur auf einem Node, der diese Menge frei hat |
| **Limit** | Obergrenze, die der Container nicht überschreiten darf |

### Einheiten

| Ressource | Schreibweise | Bedeutung |
|---|---|---|
| CPU | `1` = 1 Kern, `500m` = 0,5 Kern, `100m` = 0,1 Kern | Millicores |
| Speicher | `128Mi`, `1Gi` (Binär), `128M`, `1G` (Dezimal) | Mebibyte / Gibibyte |

### Pod mit Requests und Limits

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-pod
spec:
  containers:
    - name: app
      image: nginx:1.27
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

```bash
kubectl apply -f resource-pod.yaml
kubectl describe pod resource-pod | grep -A6 -i -E "limits|requests"
```

### Im Deployment

```yaml
spec:
  template:
    spec:
      containers:
        - name: app
          image: nginx:1.27
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits:   { cpu: "500m", memory: "512Mi" }
```

Nachträglich per Befehl ändern:

```bash
kubectl set resources deployment nginx-deployment \
    --requests=cpu=100m,memory=128Mi --limits=cpu=500m,memory=256Mi
```

### Was passiert beim Überschreiten?

| Ressource | Folge |
|---|---|
| **CPU** über Limit | Container wird **gedrosselt** (Throttling), läuft aber weiter |
| **Speicher** über Limit | Container wird beendet: **`OOMKilled`** (Exit-Code 137) und neu gestartet |
| Request größer als freie Node-Kapazität | Pod bleibt **`Pending`** |

### Aktuelle Auslastung ansehen

```bash
kubectl top pods                  # benötigt den Metrics Server
kubectl top nodes
kubectl top pod resource-pod --containers
kubectl describe node <node> | grep -A10 "Allocated resources"
```

### QoS-Klassen (Quality of Service)

Kubernetes leitet aus Requests und Limits eine Klasse ab. Sie bestimmt, welche Pods bei Speichermangel zuerst beendet werden.

| Klasse | Bedingung | Bei Knappheit |
|---|---|---|
| **Guaranteed** | Requests = Limits für CPU **und** Speicher in allen Containern | Zuletzt beendet |
| **Burstable** | Mindestens ein Request oder Limit gesetzt, aber nicht Guaranteed | Mittel |
| **BestEffort** | Weder Requests noch Limits | Zuerst beendet |

```bash
kubectl get pod resource-pod -o jsonpath='{.status.qosClass}'
```

### Standardwerte und Kontingente für einen Namespace

**LimitRange**: Standard- und Grenzwerte pro Container:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      max:
        cpu: "1"
        memory: "1Gi"
```

**ResourceQuota**: Gesamtgrenze für einen Namespace:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Pod `Pending`, Event `Insufficient cpu/memory` | Requests zu hoch oder Cluster zu klein |
| `OOMKilled` / Neustarts | Speicher-Limit zu niedrig: `kubectl describe pod` → *Last State* |
| Pod wird abgelehnt: `exceeded quota` | ResourceQuota im Namespace ausgeschöpft |
| `Limits must be >= requests` | Limit darf nicht kleiner als Request sein |
| `kubectl top` liefert Fehler | Metrics Server nicht installiert |

---

## Tag 51 – Rolling Updates durchführen

Beim **Rolling Update** ersetzt ein Deployment die Pods **schrittweise** durch Pods der neuen Version. Die Anwendung bleibt währenddessen erreichbar.

```text
Schritt 1:  [v1][v1][v1]
Schritt 2:  [v1][v1][v1][v2]        (maxSurge: zusätzlicher Pod)
Schritt 3:  [v1][v1][v2][v2]
Schritt 4:  [v1][v2][v2][v2]
Schritt 5:  [v2][v2][v2]
```

### Ausgangsdeployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.26
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f web.yaml
kubectl rollout status deployment/web
```

### Strategie-Parameter

| Parameter | Bedeutung |
|---|---|
| `maxSurge` | Wie viele Pods **zusätzlich** zur Soll-Anzahl existieren dürfen (Zahl oder Prozent, Standard 25 %) |
| `maxUnavailable` | Wie viele Pods **gleichzeitig nicht verfügbar** sein dürfen (Standard 25 %) |

| Einstellung | Wirkung |
|---|---|
| `maxSurge: 1`, `maxUnavailable: 0` | Kein Kapazitätsverlust, braucht kurz mehr Ressourcen |
| `maxSurge: 0`, `maxUnavailable: 1` | Spart Ressourcen, kurzzeitig weniger Kapazität |
| `strategy: Recreate` | Alle alten Pods werden beendet, dann starten die neuen (**mit Ausfallzeit**) |

### Update auslösen

```bash
# Variante 1: Image direkt ändern (Container-Name = nginx)
kubectl set image deployment/web nginx=nginx:1.27

# Variante 2: YAML ändern und erneut anwenden
kubectl apply -f web.yaml

# Variante 3: Bearbeiten im Editor
kubectl edit deployment web
```

Ein Update wird **nur** durch Änderungen am **Pod-Template** ausgelöst (Image, Env, Ressourcen ...), nicht durch `replicas`.

### Verlauf beobachten

```bash
kubectl rollout status deployment/web
kubectl get pods -w                          # Pods live beobachten
kubectl get rs                               # altes und neues ReplicaSet
kubectl describe deployment web | grep -i -E "image|replicas|strategy"
```

### Änderungsgrund dokumentieren

`--record` ist veraltet. Stattdessen per Annotation:

```bash
kubectl annotate deployment/web kubernetes.io/change-cause="Update auf nginx 1.27"
kubectl rollout history deployment/web
```

### Update steuern

```bash
kubectl rollout pause deployment/web         # anhalten (z. B. für Canary-Test)
kubectl rollout resume deployment/web
kubectl rollout restart deployment/web       # Pods neu starten ohne Spec-Änderung
```

### Sichere Updates: Probes und Wartezeit

Damit Kubernetes weiß, wann ein neuer Pod wirklich bereit ist:

```yaml
containers:
  - name: nginx
    image: nginx:1.27
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
spec:
  minReadySeconds: 10          # Pod muss 10 s bereit sein, bevor er als verfügbar zählt
  progressDeadlineSeconds: 300 # nach 5 Min ohne Fortschritt gilt das Update als fehlgeschlagen
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Update hängt bei z. B. `2 out of 4 updated` | Neue Pods werden nicht `Ready`: `kubectl describe pod`, `logs` |
| `ImagePullBackOff` | Falscher Image-Name/Tag |
| `Progress deadline exceeded` | Update zu langsam oder fehlgeschlagen: Ursache beheben oder Rollback (Tag 52) |
| Alte Pods bleiben bestehen | `maxUnavailable`/`maxSurge` blockieren wegen fehlender Ressourcen |
| Keine Aktualisierung nach `kubectl apply` | Pod-Template unverändert (nur `replicas` geändert?) |

---

## Tag 52 – Deployment auf frühere Version zurücksetzen

Läuft nach einem Update etwas schief, setzt ein **Rollback** das Deployment auf eine frühere Revision zurück. Kubernetes bewahrt dafür alte **ReplicaSets** auf.

### Revisionen anzeigen

```bash
kubectl rollout history deployment/web

# REVISION  CHANGE-CAUSE
# 1         Initiale Version nginx 1.26
# 2         Update auf nginx 1.27
# 3         Update auf nginx:doesnotexist
```

Details einer Revision:

```bash
kubectl rollout history deployment/web --revision=2
```

### Rollback

```bash
kubectl rollout undo deployment/web                       # zur vorherigen Revision
kubectl rollout undo deployment/web --to-revision=1       # zu einer bestimmten Revision
kubectl rollout status deployment/web
```

### Beispiel: Fehlerhaftes Update zurücknehmen

```bash
kubectl set image deployment/web nginx=nginx:doesnotexist
kubectl rollout status deployment/web         # hängt
kubectl get pods                              # ImagePullBackOff bei den neuen Pods

kubectl rollout undo deployment/web
kubectl rollout status deployment/web         # successfully rolled out
kubectl get pods
kubectl describe deployment web | grep Image
```

Während eines fehlgeschlagenen Updates bleiben die **alten Pods** laufen, die Anwendung ist also meist weiter erreichbar.

### Wie Revisionen funktionieren

- Jede Änderung am Pod-Template erzeugt ein neues **ReplicaSet** (neue Revision)
- Beim Rollback wird das **alte ReplicaSet wieder hochskaliert**, das aktuelle herunterskaliert
- Die Revisionsnummer wird dabei **neu vergeben**: Ein Rollback auf Revision 1 wird zu einer neuen höchsten Revision
- `spec.revisionHistoryLimit` (Standard **10**) legt fest, wie viele alte ReplicaSets erhalten bleiben

```bash
kubectl get rs -l app=web
kubectl patch deployment web -p '{"spec":{"revisionHistoryLimit":5}}'
```

### Rollback per YAML (GitOps-Stil)

Statt `rollout undo` kann man die frühere YAML-Version erneut anwenden. Das ist nachvollziehbar, wenn die Manifeste in Git liegen:

```bash
git checkout <alter-commit> -- web.yaml
kubectl apply -f web.yaml
```

### Weitere Möglichkeiten bei Problemen

```bash
kubectl rollout pause deployment/web         # weiteres Ausrollen anhalten
kubectl scale deployment/web --replicas=0    # Notbremse: alles stoppen
kubectl rollout restart deployment/web
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `no rollout history found` | Noch keine zweite Revision vorhanden |
| `unable to find specified revision` | Revision wurde durch `revisionHistoryLimit` bereits gelöscht |
| `CHANGE-CAUSE` zeigt `<none>` | Annotation `kubernetes.io/change-cause` nicht gesetzt |
| Nach Rollback läuft weiter die falsche Version | `kubectl describe deployment` prüfen, ggf. Image-Tag in YAML ebenfalls zurücksetzen, sonst überschreibt `kubectl apply` das Rollback |

> **Merke:** `rollout undo` ändert nur den Cluster-Zustand. Liegen die Manifeste in Git, muss die Datei **ebenfalls** angepasst werden, sonst ist der nächste `kubectl apply` wieder die fehlerhafte Version.

---

## Tag 53 – VolumeMounts-Probleme beheben

Ein Volume besteht aus **zwei Teilen** im Pod-Spec, die zusammenpassen müssen:

1. `spec.volumes`: **definiert** das Volume (Name + Typ)
2. `spec.containers[].volumeMounts`: **bindet** es in einen Container ein (Name + Pfad)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: vol-pod
spec:
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: html-vol           # muss einem Namen unter "volumes" entsprechen
          mountPath: /usr/share/nginx/html
  volumes:
    - name: html-vol
      emptyDir: {}
```

### Häufige Fehler

**1. Name in `volumeMounts` passt nicht zum Namen in `volumes`**

```text
The Pod "vol-pod" is invalid: spec.containers[0].volumeMounts[0].name: Not found: "html-volume"
```

```yaml
# Falsch
volumeMounts:
  - name: html-volume      # Tippfehler
volumes:
  - name: html-vol
# Richtig: beide Namen identisch
```

**2. Volume definiert, aber nicht eingebunden**

Das Volume ist im Pod vorhanden, im Container aber nicht sichtbar. `volumeMounts` im richtigen Container ergänzen.

**3. `volumeMounts` im falschen Container oder an falscher Stelle**

`volumeMounts` gehört **in den Container**, `volumes` auf **Pod-Ebene** (`spec`). Auf Einrückung achten.

**4. Falscher `mountPath`**

Die Anwendung erwartet ihre Daten an einem bestimmten Pfad. Ein falscher Pfad führt zu leerem Verzeichnis oder 404.

```bash
kubectl exec vol-pod -- ls -l /usr/share/nginx/html
```

**5. Mount überdeckt vorhandene Dateien**

Ein Volume auf einem **nicht leeren** Pfad **verdeckt** die dort im Image vorhandenen Dateien (z. B. die Standard-`index.html` von Nginx). Mit `subPath` lässt sich gezielt eine einzelne Datei einbinden:

```yaml
volumeMounts:
  - name: config-vol
    mountPath: /etc/nginx/conf.d/default.conf
    subPath: default.conf
```

**6. PersistentVolumeClaim nicht gebunden**

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-pvc
```

```bash
kubectl get pvc
kubectl get pv
kubectl describe pvc data-pvc
```

Pod hängt in `Pending` mit `persistentvolumeclaim "data-pvc" not found` bzw. PVC im Status `Pending`: PVC existiert nicht, passende PV/StorageClass fehlt, Größe oder `accessModes` passen nicht.

**7. `readOnly` blockiert Schreibzugriffe**

```yaml
volumeMounts:
  - name: data
    mountPath: /data
    readOnly: true          # Schreiben schlägt mit "Read-only file system" fehl
```

**8. ConfigMap/Secret existiert nicht**

```text
MountVolume.SetUp failed for volume "cfg": configmap "app-config" not found
```

```bash
kubectl get configmap
kubectl create configmap app-config --from-file=default.conf
```

**9. hostPath: Pfad existiert nicht oder falscher Node**

`hostPath` liegt auf dem **Node**. Der Pfad muss dort existieren (oder `type: DirectoryOrCreate`), und der Pod muss auf diesem Node laufen.

```yaml
volumes:
  - name: host-vol
    hostPath:
      path: /data
      type: DirectoryOrCreate
```

**10. Berechtigungen**

Läuft der Container als Nicht-Root-Benutzer, braucht er Schreibrechte auf dem Volume:

```yaml
spec:
  securityContext:
    fsGroup: 2000
    runAsUser: 1000
```

### Vorgehen bei der Fehlersuche

```bash
kubectl apply -f pod.yaml                         # Validierungsfehler direkt lesen
kubectl get pod vol-pod
kubectl describe pod vol-pod                      # Events: FailedMount, Not found ...
kubectl get pod vol-pod -o yaml | grep -A8 -E "volumes:|volumeMounts:"
kubectl exec vol-pod -- df -h
kubectl exec vol-pod -- ls -la /mount/pfad
kubectl exec vol-pod -- touch /mount/pfad/test    # Schreibtest
```

### Typische Meldungen

| Meldung | Bedeutung |
|---|---|
| `volumeMounts[0].name: Not found` | Name stimmt mit keinem Eintrag in `volumes` überein |
| `FailedMount` / `MountVolume.SetUp failed` | Quelle (ConfigMap, Secret, PVC, NFS) fehlt oder ist nicht erreichbar |
| `Unable to attach or mount volumes: timed out waiting` | Storage-Backend/CSI-Treiber-Problem |
| `Read-only file system` | `readOnly: true` oder Volume read-only |
| `Permission denied` | Benutzer/Gruppe, `fsGroup` prüfen |
| `volumeMounts[0].mountPath: Invalid value` | `mountPath` leer oder Format ungültig (muss absolut sein) |

---

## Tag 54 – Shared Volumes

Container innerhalb **eines Pods** teilen sich Netzwerk, aber **nicht automatisch** das Dateisystem. Ein **gemeinsames Volume** (Shared Volume), das in mehrere Container eingebunden wird, ermöglicht den Datenaustausch.

### Beispiel mit `emptyDir`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-pod
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c", "while true; do date >> /shared/log.txt; sleep 5; done"]
      volumeMounts:
        - name: shared-data
          mountPath: /shared

    - name: reader
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /data/log.txt"]
      volumeMounts:
        - name: shared-data
          mountPath: /data          # anderer Pfad im anderen Container ist erlaubt

  volumes:
    - name: shared-data
      emptyDir: {}
```

```bash
kubectl apply -f shared-pod.yaml
kubectl get pod shared-pod
kubectl logs shared-pod -c reader
kubectl exec shared-pod -c writer -- cat /shared/log.txt
kubectl exec shared-pod -c reader -- ls -l /data
```

Beide Container sehen dieselben Dateien, nur unter jeweils eigenem Mount-Pfad.

### Manuell testen

```bash
kubectl exec -it shared-pod -c writer -- sh -c "echo 'Hallo' > /shared/test.txt"
kubectl exec shared-pod -c reader -- cat /data/test.txt
```

### Volume-Typen im Überblick

| Typ | Lebensdauer / Besonderheit | Einsatz |
|---|---|---|
| `emptyDir` | Existiert, solange der **Pod** auf dem Node läuft. Beim Löschen des Pods weg | Austausch zwischen Containern, Zwischenspeicher |
| `emptyDir` mit `medium: Memory` | Liegt im RAM (tmpfs), zählt zum Speicherlimit | Schnelle, flüchtige Daten |
| `hostPath` | Verzeichnis auf dem **Node** | Zugriff auf Node-Dateien (Logs, Docker-Socket), Tests. Auf produktiven Clustern vorsichtig einsetzen |
| `configMap` / `secret` | Konfiguration/Zugangsdaten als Dateien | Konfigurationsdateien, Zertifikate |
| `persistentVolumeClaim` | Unabhängig vom Pod, bleibt erhalten | Datenbanken, dauerhafte Daten |
| `nfs` / CSI-Volumes | Netzwerkspeicher, von mehreren Nodes nutzbar | Gemeinsamer Speicher über Nodes hinweg |

### emptyDir mit Größenlimit und im RAM

```yaml
volumes:
  - name: cache
    emptyDir:
      sizeLimit: 500Mi
  - name: fast
    emptyDir:
      medium: Memory
      sizeLimit: 128Mi
```

### hostPath

```yaml
volumes:
  - name: host-logs
    hostPath:
      path: /var/log
      type: Directory
```

> `hostPath` bindet den Pod an das Dateisystem eines **bestimmten Nodes**. Wird der Pod auf einem anderen Node gestartet, sind die Daten dort nicht vorhanden.

### Persistentes Shared Volume mit PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-pvc
spec:
  accessModes:
    - ReadWriteMany            # von mehreren Nodes gleichzeitig beschreibbar (z. B. NFS)
  resources:
    requests:
      storage: 1Gi
```

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: shared-pvc
```

| Access Mode | Bedeutung |
|---|---|
| `ReadWriteOnce` (RWO) | Von **einem Node** les-/schreibbar |
| `ReadOnlyMany` (ROX) | Von vielen Nodes **nur lesbar** |
| `ReadWriteMany` (RWX) | Von vielen Nodes les-/schreibbar |
| `ReadWriteOncePod` | Nur von **einem Pod** les-/schreibbar |

Mehrere Pods auf **verschiedenen Nodes** brauchen `ReadWriteMany`-fähigen Speicher (z. B. NFS, CephFS). Der Standard bei vielen Clouds (`RWO`-Blockspeicher) erlaubt das nicht.

### Typischer Praxisfall: Webserver und Content-Generator

```yaml
containers:
  - name: nginx
    image: nginx:1.27
    volumeMounts:
      - name: html
        mountPath: /usr/share/nginx/html
        readOnly: true
  - name: content-updater
    image: busybox:1.36
    command: ["sh", "-c", "while true; do date > /html/index.html; sleep 10; done"]
    volumeMounts:
      - name: html
        mountPath: /html
volumes:
  - name: html
    emptyDir: {}
```

Der zweite Container erzeugt Inhalte, Nginx liefert sie aus.

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Container sieht die Datei des anderen nicht | Unterschiedliche Volume-Namen oder Volume nicht in beiden Containern eingebunden |
| Daten nach Pod-Neustart weg | `emptyDir` ist flüchtig: PVC verwenden |
| `Read-only file system` | `readOnly: true` oder falscher Zugriffsmodus |
| Pod bleibt `Pending` mit PVC | PVC nicht gebunden: `kubectl describe pvc` |
| `Multi-Attach error` | RWO-Volume wird von Pod auf anderem Node verwendet |
| `Permission denied` | `fsGroup`/`runAsUser` im `securityContext` setzen |

---

## Tag 55 – Sidecar-Container

Ein **Sidecar** ist ein **Hilfscontainer**, der **neben** dem Hauptcontainer im selben Pod läuft. Er erweitert die Anwendung, ohne sie zu verändern.

### Typische Einsatzzwecke

| Einsatz | Beispiel |
|---|---|
| **Logging** | Liest Logdateien des Hauptcontainers und leitet sie weiter (Fluent Bit, Filebeat) |
| **Proxy** | TLS-Terminierung, Service Mesh (Envoy, Istio) |
| **Synchronisation** | Holt Inhalte aus Git/S3 und aktualisiert sie regelmäßig |
| **Monitoring** | Metrik-Exporter |
| **Konfiguration** | Lädt Konfiguration/Secrets nach |

### Gemeinsamer Nenner

Container im selben Pod teilen:

- **Netzwerk**: gleiche IP, Kommunikation über `localhost`
- **Volumes**: bei Bedarf gemeinsam eingebunden
- **Lebenszyklus**: werden gemeinsam geplant, gestartet und gelöscht

### Beispiel: Nginx + Log-Sidecar

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
spec:
  containers:
    - name: nginx                       # Hauptcontainer
      image: nginx:1.27
      ports:
        - containerPort: 80
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx

    - name: log-sidecar                 # Sidecar
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /var/log/nginx/access.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
          readOnly: true

  volumes:
    - name: logs
      emptyDir: {}
```

Hinweis: Das offizielle `nginx`-Image verlinkt `access.log` auf `/dev/stdout`. Damit das Beispiel Dateien erzeugt, wird das Verzeichnis per `emptyDir` **überdeckt**, Nginx schreibt dann echte Dateien hinein.

### Testen

```bash
kubectl apply -f web-with-sidecar.yaml
kubectl get pod web-with-sidecar                     # READY 2/2
kubectl port-forward pod/web-with-sidecar 8080:80 &
curl http://localhost:8080
kubectl logs web-with-sidecar -c log-sidecar         # zeigt die Zugriffe
kubectl logs web-with-sidecar -c nginx
kubectl exec -it web-with-sidecar -c nginx -- sh
```

Bei mehreren Containern immer **`-c <containername>`** angeben.

### Beispiel: Content-Sync-Sidecar

```yaml
containers:
  - name: web
    image: nginx:1.27
    volumeMounts:
      - name: content
        mountPath: /usr/share/nginx/html
  - name: content-sync
    image: alpine/git:latest
    command: ["sh", "-c", "while true; do git clone --depth 1 https://example.com/site.git /content/tmp && cp -r /content/tmp/. /content/ && rm -rf /content/tmp; sleep 300; done"]
    volumeMounts:
      - name: content
        mountPath: /content
volumes:
  - name: content
    emptyDir: {}
```

### Native Sidecar-Container (neuere Kubernetes-Versionen)

Neuere Versionen kennen **echte Sidecars**: Sie werden als `initContainers` mit `restartPolicy: Always` definiert (Feature ab Version 1.29 als Beta, seit 1.33 stabil). Vorteile: Sie starten **vor** dem Hauptcontainer, laufen **weiter** und werden **nach** dem Hauptcontainer beendet. Das ist besonders für **Jobs** wichtig, die sonst nie "fertig" würden.

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: busybox:1.36
      restartPolicy: Always          # macht den Init-Container zum Sidecar
      command: ["sh", "-c", "tail -F /logs/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs
  containers:
    - name: app
      image: meine-app:v1
      volumeMounts:
        - name: logs
          mountPath: /logs
  volumes:
    - name: logs
      emptyDir: {}
```

### Init-Container vs. Sidecar

| | Init-Container | Sidecar |
|---|---|---|
| Läuft | **Vor** den Hauptcontainern, bis er beendet ist | **Parallel** zum Hauptcontainer |
| Zweck | Einmalige Vorbereitung (Migration, Wartezeit auf Dienste) | Dauerhafte Zusatzfunktion |
| Neustart | Läuft einmal, bei Erfolg beendet | Läuft dauerhaft |

### Befehle für Pods mit mehreren Containern

```bash
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'
kubectl logs <pod> -c <container>
kubectl logs <pod> --all-containers=true
kubectl exec -it <pod> -c <container> -- sh
kubectl describe pod <pod>
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `READY 1/2` | Ein Container läuft nicht: `kubectl describe pod`, `logs -c` |
| `a container name must be specified` | `-c <name>` fehlt |
| Sidecar sieht keine Logdateien | Volume nicht in **beiden** Containern oder falscher Pfad |
| Sidecar beendet sich sofort | Befehl ohne Endlosschleife/`tail -F`, `kubectl logs --previous` |
| Job wird nie `Completed` | Sidecar läuft weiter: native Sidecars (`restartPolicy: Always`) nutzen |
| Pod braucht viel Ressourcen | Requests/Limits **pro Container** setzen, Summe zählt für den Pod |

---

## Tag 56 – Nginx-Webserver im Kubernetes-Cluster bereitstellen

Ziel: Nginx hochverfügbar im Cluster betreiben und von außen erreichbar machen. Dafür werden ein **Deployment** und ein **Service** kombiniert.

### 1. Namespace (optional)

```bash
kubectl create namespace web
kubectl config set-context --current --namespace=web
```

### 2. Deployment

Datei `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: web
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "250m"
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
```

### 3. Service (NodePort)

Datei `nginx-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: web
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80            # Port des Services im Cluster
      targetPort: 80      # Port im Container
      nodePort: 30080     # Port auf jedem Node (30000–32767)
```

### 4. Bereitstellen und prüfen

```bash
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml

kubectl get deployments
kubectl get pods -o wide
kubectl get svc
kubectl get endpoints nginx-service          # sollten die Pod-IPs zeigen
kubectl rollout status deployment/nginx-deployment
```

### 5. Zugriff testen

```bash
# Node-IP ermitteln
kubectl get nodes -o wide

curl http://<NODE-IP>:30080

# Alternativ ohne NodePort
kubectl port-forward svc/nginx-service 8080:80
curl http://localhost:8080
```

Von innerhalb des Clusters über den Service-Namen:

```bash
kubectl run test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://nginx-service
```

### Eigene Startseite per ConfigMap

```bash
kubectl create configmap nginx-html --from-file=index.html
```

```yaml
spec:
  template:
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          volumeMounts:
            - name: html
              mountPath: /usr/share/nginx/html
      volumes:
        - name: html
          configMap:
            name: nginx-html
```

### Schnell per Befehl (imperativ)

```bash
kubectl create deployment nginx-deployment --image=nginx:1.27 --replicas=3
kubectl expose deployment nginx-deployment --type=NodePort --port=80 --name=nginx-service
kubectl patch svc nginx-service -p '{"spec":{"ports":[{"port":80,"nodePort":30080}]}}'
```

### Service-Typen im Überblick

| Typ | Erreichbar von | Einsatz |
|---|---|---|
| `ClusterIP` | Nur im Cluster | Interne Dienste (Standard) |
| `NodePort` | Außen über `<Node-IP>:<Port>` (30000–32767) | Tests, einfache Setups, Lab |
| `LoadBalancer` | Außen über Cloud-Load-Balancer | Produktion in der Cloud |
| `Ingress` (Zusatzobjekt) | Außen über Hostnamen/Pfade und HTTPS | Mehrere Webdienste hinter einer IP |

### Skalieren, aktualisieren, aufräumen

```bash
kubectl scale deployment nginx-deployment --replicas=5
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
kubectl rollout undo deployment/nginx-deployment

kubectl delete -f nginx-service.yaml -f nginx-deployment.yaml
kubectl delete namespace web
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Kein Zugriff über NodePort | Firewall/Security Group blockiert den Port, falsche Node-IP |
| `kubectl get endpoints` leer | `selector` im Service passt nicht zu den Pod-Labels |
| `provided port is not in the valid range` | `nodePort` außerhalb 30000–32767 |
| `port is already allocated` | NodePort bereits von anderem Service belegt |
| Pods `CrashLoopBackOff` | `kubectl logs`, ggf. Konfiguration oder Ressourcenlimits prüfen |
| Pods `Pending` | Zu wenig Ressourcen auf den Nodes: `kubectl describe pod` |
| `ImagePullBackOff` | Image-Name/Tag falsch oder Registry nicht erreichbar |
| Verbindung hängt | `readinessProbe` schlägt fehl: Pod ist nicht in den Endpoints |

---

## Cheat Sheet

| Thema | Wichtigste Befehle / Felder |
|---|---|
| Resource Limits | `resources.requests/limits`, `kubectl top pods`, `kubectl set resources` |
| Rolling Update | `kubectl set image`, `rollout status`, `strategy.rollingUpdate` |
| Rollback | `rollout history`, `rollout undo [--to-revision=N]` |
| VolumeMounts-Fehler | `describe pod`, Namen in `volumes` und `volumeMounts` vergleichen |
| Shared Volumes | `emptyDir`, gleiches Volume in mehreren Containern, `-c <container>` |
| Sidecar | Mehrere `containers` im Pod, `logs -c`, native Sidecars mit `restartPolicy: Always` |
| Nginx-Deployment | `Deployment` + `Service` (`NodePort`), `get endpoints`, `port-forward` |

### Aufbau eines Volumes im Pod

```text
spec:
  containers:
    - name: app
      volumeMounts:          # ← WO wird eingebunden (Container-Ebene)
        - name: data         #    muss zu "volumes.name" passen
          mountPath: /data
  volumes:                   # ← WAS wird eingebunden (Pod-Ebene)
    - name: data
      emptyDir: {}
```

### Requests und Limits auf einen Blick

| Frage | Antwort |
|---|---|
| Wo wird der Pod platziert? | Nach **Requests** (Scheduler) |
| Was begrenzt den Verbrauch? | **Limits** |
| Speicher über Limit? | `OOMKilled`, Neustart |
| CPU über Limit? | Drosselung |
| Sicherste QoS-Klasse? | `Guaranteed` (Requests = Limits) |

### Rolling Update und Rollback im Ablauf

```bash
kubectl annotate deployment/web kubernetes.io/change-cause="Update auf 1.27"
kubectl set image deployment/web nginx=nginx:1.27
kubectl rollout status deployment/web
# Fehler?
kubectl rollout undo deployment/web
kubectl rollout history deployment/web
```

### Fehlersuche für Pods mit Volumes und mehreren Containern

1. `kubectl get pod` → Status und `READY x/y`
2. `kubectl describe pod` → Events (`FailedMount`, `Not found`, `Insufficient ...`)
3. `kubectl logs <pod> -c <container>` (ggf. `--previous`)
4. `kubectl exec <pod> -c <container> -- ls -la <mountPath>`
5. YAML prüfen: Namen, Einrückung, Container-Ebene vs. Pod-Ebene
6. `kubectl get pvc,pv,configmap,secret` → existieren die Quellen?

---

## Fazit

Dieser Abschnitt vertieft den Kubernetes-Alltag: **Resource Limits** schützen den Cluster vor gierigen Pods (Tag 50), **Rolling Updates** und **Rollbacks** machen Releases sicher und umkehrbar (Tag 51, 52). **Volumes** sind die Grundlage für Datenaustausch und Persistenz. Typische Fehler liegen meist in nicht passenden Namen oder falscher Ebene (Tag 53), und **Shared Volumes** verbinden Container im selben Pod (Tag 54). **Sidecar-Container** erweitern Anwendungen um Logging, Proxy oder Synchronisation (Tag 55). Mit **Deployment + Service** (Tag 56) steht schließlich ein vollständiger, skalierbarer und erreichbarer Webdienst. Das Grundprinzip bleibt: gewünschten Zustand **deklarativ** beschreiben, mit `describe`, `logs` und `events` prüfen und bei Problemen schnell **zurückrollen**.
