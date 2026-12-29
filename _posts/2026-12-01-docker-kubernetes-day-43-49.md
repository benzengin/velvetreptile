---
title: "Docker & Kubernetes – Tag 43 bis 49: Port-Mapping, Compose, Dockerfile-Fehler, Python-App, Pods, Deployments"
date: 2026-12-01
tags: [docker, docker-compose, dockerfile, python, flask, kubernetes, pods, deployments, kubectl, devops]
---
{% raw %}

# Docker & Kubernetes – Tag 43 bis 49

Dieser Artikel fasst den Kursabschnitt **Docker & Kubernetes** zusammen und dient als Nachschlagewerk. Er baut auf **Docker Fundamentals (Tag 36–42)** auf. Dort sind Container, Images, `exec`, Dockerfile und Netzwerke beschrieben.

Die Reihe im Überblick:

1. Tag 1–7: Linux Basics
2. Tag 8–14: System Administration
3. Tag 15–21: Web Server & Datenbanken
4. Tag 22–28: Git Basics
5. Tag 29–35: Advanced Git & Docker
6. Tag 36–42: Docker Fundamentals
7. **Tag 43–49: Docker & Kubernetes (dieser Artikel)**

> **Hinweis:** Image-, Container- und Dateinamen sind Beispiele. Alle Befehle verwenden das moderne `docker compose` (Compose v2, Plugin). Das ältere `docker-compose` mit Bindestrich funktioniert analog.

## Inhaltsverzeichnis

1. [Tag 43 – Docker Port-Mapping](#tag-43--docker-port-mapping)
2. [Tag 44 – Docker-Compose-Datei schreiben](#tag-44--docker-compose-datei-schreiben)
3. [Tag 45 – Dockerfile-Probleme beheben](#tag-45--dockerfile-probleme-beheben)
4. [Tag 46 – Anwendung in Docker-Containern bereitstellen](#tag-46--anwendung-in-docker-containern-bereitstellen)
5. [Tag 47 – Python-App in Docker](#tag-47--python-app-in-docker)
6. [Tag 48 – Pods im Kubernetes-Cluster bereitstellen](#tag-48--pods-im-kubernetes-cluster-bereitstellen)
7. [Tag 49 – Anwendungen mit Kubernetes Deployments](#tag-49--anwendungen-mit-kubernetes-deployments)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 43 – Docker Port-Mapping

Container haben ein eigenes Netzwerk. Damit ein Dienst im Container von **außen** erreichbar ist, wird ein Container-Port auf einen **Host-Port** abgebildet (veröffentlicht).

### Syntax

```text
-p [HOST-IP:]HOST-PORT:CONTAINER-PORT[/PROTOKOLL]
```

```bash
docker run -d --name web -p 8080:80 nginx
# Host-Port 8080  ->  Container-Port 80
```

```text
Client --> Host:8080 --(iptables/NAT)--> Container:80
```

### Varianten

```bash
docker run -d -p 8080:80 nginx                    # alle Host-Interfaces, Port 8080
docker run -d -p 127.0.0.1:8080:80 nginx          # nur lokal erreichbar
docker run -d -p 192.168.1.10:8080:80 nginx       # nur an einer bestimmten IP
docker run -d -p 80 nginx                         # zufälliger Host-Port
docker run -d -P nginx                            # alle EXPOSE-Ports auf zufällige Host-Ports
docker run -d -p 5353:53/udp dns-server           # UDP
docker run -d -p 8080:80 -p 8443:443 nginx        # mehrere Ports
docker run -d -p 8000-8010:8000-8010 app          # Port-Bereich
```

### Mapping prüfen

```bash
docker ps                                 # Spalte PORTS: 0.0.0.0:8080->80/tcp
docker port web                           # nur die Port-Mappings
docker port web 80                        # Host-Seite für Container-Port 80
docker inspect -f '{{json .NetworkSettings.Ports}}' web
ss -tulpn | grep 8080                     # lauscht der Host auf dem Port?
curl -I http://localhost:8080
```

### EXPOSE vs. -p

| | Wirkung |
|---|---|
| `EXPOSE 80` im Dockerfile | **Dokumentation**: der Dienst nutzt Port 80, veröffentlicht ihn aber **nicht** |
| `-p 8080:80` bei `docker run` | **Veröffentlicht** den Port tatsächlich auf dem Host |
| `-P` | Veröffentlicht alle `EXPOSE`-Ports auf zufälligen Host-Ports |

### Port nachträglich ändern

Ein Mapping lässt sich bei einem bestehenden Container **nicht** ändern. Container neu anlegen:

```bash
docker stop web && docker rm web
docker run -d --name web -p 9090:80 nginx
```

### Firewall

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

> Docker schreibt eigene **iptables**-Regeln für veröffentlichte Ports. Diese können `firewalld`- oder `ufw`-Regeln **umgehen**. Soll ein Port nur lokal erreichbar sein, gezielt `127.0.0.1:` voranstellen.

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `port is already allocated` | Host-Port belegt: `ss -tulpn \| grep <port>`, anderen Port wählen |
| `Connection refused` von außen | Dienst im Container lauscht nur auf `127.0.0.1` statt `0.0.0.0` |
| `Connection reset by peer` | Falscher Container-Port: `docker exec <name> ss -tulpn` |
| Nur lokal erreichbar | Mapping mit `127.0.0.1:` oder Firewall/Security Group blockiert |
| Mapping fehlt in `docker ps` | `-p` vergessen, Container neu starten |

---

## Tag 44 – Docker-Compose-Datei schreiben

**Docker Compose** beschreibt mehrere Container, Netzwerke und Volumes in einer **YAML-Datei** (`compose.yaml` oder `docker-compose.yml`). Statt langer `docker run`-Befehle genügt ein `docker compose up`.

### Beispiel: Webserver + Datenbank

Datei `compose.yaml`:

```yaml
services:
  web:
    image: nginx:1.27
    container_name: web
    ports:
      - "8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: mariadb:11
    container_name: db
    environment:
      MARIADB_ROOT_PASSWORD: geheim
      MARIADB_DATABASE: appdb
      MARIADB_USER: appuser
      MARIADB_PASSWORD: apppass
    volumes:
      - dbdata:/var/lib/mysql
    restart: unless-stopped

volumes:
  dbdata:
```

> Das Feld `version:` ist bei aktuellem Compose **nicht mehr nötig** und wird ignoriert.

### Wichtigste Befehle

```bash
docker compose up -d                  # alles erstellen und im Hintergrund starten
docker compose down                   # stoppen und Container/Netzwerke entfernen
docker compose down -v                # zusätzlich Volumes löschen (Daten weg!)
docker compose ps                     # Status der Dienste
docker compose logs -f web            # Live-Logs eines Dienstes
docker compose exec web bash          # Shell im Dienst
docker compose restart web
docker compose stop / start
docker compose pull                   # Images aktualisieren
docker compose build                  # Images aus Dockerfile bauen
docker compose up -d --build          # bauen und starten
docker compose config                 # Datei prüfen und aufgelöst anzeigen
```

### Wichtige Schlüsselwörter

| Schlüssel | Bedeutung |
|---|---|
| `image` | Image aus einer Registry |
| `build` | Image aus einem Dockerfile bauen |
| `ports` | Port-Mapping (`"host:container"`) |
| `volumes` | Volumes und Bind-Mounts |
| `environment` / `env_file` | Umgebungsvariablen |
| `depends_on` | Startreihenfolge |
| `networks` | Zugeordnete Netzwerke |
| `restart` | Neustart-Policy |
| `command` / `entrypoint` | Startbefehl überschreiben |
| `healthcheck` | Zustandsprüfung |

### Image selbst bauen

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: meine-app:v1
    ports:
      - "5000:5000"
    environment:
      - DEBUG=1
```

### Netzwerke

Compose legt automatisch ein **eigenes Netzwerk** für das Projekt an. Dienste erreichen sich gegenseitig **über den Dienstnamen** (z. B. `db`).

```yaml
services:
  web:
    image: nginx
    networks: [frontend]
  app:
    image: meine-app:v1
    networks: [frontend, backend]
  db:
    image: mariadb:11
    networks: [backend]

networks:
  frontend:
  backend:
```

### Umgebungsvariablen aus Datei

`.env` im selben Ordner wird automatisch gelesen:

```text
DB_PASSWORD=geheim
WEB_PORT=8080
```

```yaml
services:
  web:
    image: nginx
    ports:
      - "${WEB_PORT}:80"
  db:
    image: mariadb:11
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_PASSWORD}
```

> `.env` mit Passwörtern **nicht** ins Git-Repository einchecken (`.gitignore`).

### Healthcheck und `depends_on`

`depends_on` wartet nur auf den **Start**, nicht auf Bereitschaft. Für echte Abhängigkeit:

```yaml
services:
  db:
    image: mariadb:11
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5
  app:
    image: meine-app:v1
    depends_on:
      db:
        condition: service_healthy
```

### Projektname und Mehrfachumgebungen

```bash
docker compose -p meinprojekt up -d
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `yaml: line X: mapping values are not allowed` | Einrückung falsch, nur **Leerzeichen**, keine Tabs |
| `no configuration file provided` | Falsches Verzeichnis oder falscher Dateiname (`-f` nutzen) |
| `port is already allocated` | Host-Port belegt |
| Datenbank-Initialisierung läuft nicht erneut | Volume existiert schon: `docker compose down -v` |
| Dienst erreicht anderen nicht | Hostname = **Dienstname**, Dienste im selben Netzwerk? |
| Änderungen am Dockerfile greifen nicht | `docker compose up -d --build` |

---

## Tag 45 – Dockerfile-Probleme beheben

Fehler in Dockerfiles zeigen sich **beim Bauen** (`docker build`) oder **beim Starten** (`docker run`). Ein systematisches Vorgehen spart Zeit.

### Vorgehen

```bash
docker build -t test:v1 .                 # Fehlermeldung lesen: welche Zeile/Schritt?
docker build --no-cache -t test:v1 .      # Cache ausschließen
docker build --progress=plain -t test:v1 .    # ausführliche Ausgabe
docker run --rm -it test:v1 sh            # in das Image hineinschauen
docker logs <container>                   # warum beendet sich der Container?
docker history test:v1                    # Schichten ansehen
```

### Typische Fehler beim Build

**1. Dateiname oder Pfad falsch**

```text
unable to prepare context: unable to evaluate symlinks in Dockerfile path
failed to read dockerfile: open Dockerfile: no such file or directory
```

Dateiname muss `Dockerfile` heißen (Groß-/Kleinschreibung!) oder mit `-f` angegeben werden.

**2. `COPY` findet die Datei nicht**

```text
COPY failed: file not found in build context or excluded by .dockerignore
```

Ursachen: Datei liegt **außerhalb** des Build-Kontexts, steht in `.dockerignore`, Pfad falsch geschrieben.

```dockerfile
# Falsch: absoluter Hostpfad
COPY /home/user/app/index.html /usr/share/nginx/html/
# Richtig: relativ zum Build-Kontext
COPY index.html /usr/share/nginx/html/
```

**3. Basis-Image existiert nicht**

```text
manifest for nginx:1.99 not found
pull access denied, repository does not exist
```

Tag und Namen prüfen (`docker search`, hub.docker.com).

**4. Paketinstallation scheitert**

```dockerfile
# Falsch: fehlendes -y, veralteter Paketindex
RUN apt-get install curl

# Richtig
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

Alpine nutzt `apk add --no-cache curl`, RHEL-Images `dnf install -y`.

**5. Syntaxfehler**

```text
unknown instruction: COPPY
dockerfile parse error: ...
```

Anweisungen (`FROM`, `RUN`, `COPY` ...) richtig schreiben. Mehrzeilige Befehle mit `\` am Zeilenende.

**6. Unterschiedliche Architektur**

```text
exec format error
```

Image für andere CPU-Architektur gebaut: `--platform linux/amd64` angeben.

### Typische Fehler beim Starten

**1. Container beendet sich sofort**

```bash
docker ps -a                  # Status "Exited (1)"
docker logs <name>
```

Ursachen: Hauptprozess läuft im **Hintergrund** statt im Vordergrund oder schlägt fehl.

```dockerfile
# Falsch (Dienst forkt in den Hintergrund, Container endet)
CMD ["service", "nginx", "start"]
# Richtig
CMD ["nginx", "-g", "daemon off;"]
# Apache
CMD ["httpd-foreground"]
```

**2. Falscher Startbefehl / ENTRYPOINT**

```text
exec: "app": executable file not found in $PATH
```

Pfad zum Programm prüfen, Skript ausführbar machen:

```dockerfile
COPY start.sh /usr/local/bin/start.sh
RUN chmod +x /usr/local/bin/start.sh
CMD ["start.sh"]
```

**3. Windows-Zeilenenden im Skript**

```text
/bin/sh^M: bad interpreter
```

Mit `dos2unix start.sh` oder im Dockerfile `RUN sed -i 's/\r$//' /usr/local/bin/start.sh` beheben.

**4. Dienst lauscht auf dem falschen Port oder Interface**

Anwendung muss auf `0.0.0.0` lauschen, nicht auf `127.0.0.1`, sonst ist sie trotz `-p` nicht erreichbar.

**5. Konfiguration per `sed` im Dockerfile anpassen (z. B. Apache-Port)**

```dockerfile
FROM httpd:2.4
RUN sed -i 's/^Listen 80$/Listen 8080/' /usr/local/apache2/conf/httpd.conf
COPY index.html /usr/local/apache2/htdocs/
EXPOSE 8080
```

Nach dem Bauen prüfen, ob die Änderung wirklich greift:

```bash
docker run --rm test:v1 grep -n "^Listen" /usr/local/apache2/conf/httpd.conf
```

**6. Rechte-Probleme bei `USER`**

```text
Permission denied
```

Dateien vor dem Wechsel auf den Benutzer mit `COPY --chown=appuser:appuser` oder `RUN chown -R` zuweisen. Ports unter 1024 dürfen Nicht-Root-Benutzer nicht belegen.

### Cache-Probleme

Docker verwendet Schichten aus dem Cache, solange sich die Anweisung und die kopierten Dateien nicht ändern. Greifen Änderungen nicht:

```bash
docker build --no-cache -t test:v1 .
```

Reihenfolge optimieren: selten Geändertes **zuerst** (Abhängigkeiten), häufig Geändertes **zuletzt** (Quellcode).

### Debuggen im Zwischenstand

```bash
# Container aus fehlgeschlagenem Build ist nicht verfügbar, daher:
# 1. Problemzeile auskommentieren, bauen, in Image schauen
docker run --rm -it test:v1 sh
# 2. Befehl manuell ausführen und Fehler beobachten
```

### Checkliste

1. Dateiname `Dockerfile`, Build-Kontext (`.`) korrekt?
2. `FROM`-Image und Tag existieren?
3. Pfade in `COPY` relativ zum Kontext, nicht in `.dockerignore`?
4. Paketmanager: Index aktualisiert, `-y` gesetzt?
5. `CMD`/`ENTRYPOINT` läuft im Vordergrund und ist ausführbar?
6. Dienst lauscht auf `0.0.0.0`, Port richtig (`EXPOSE` + `-p`)?
7. Logs gelesen: `docker logs`, `docker build --progress=plain`?

---

## Tag 46 – Anwendung in Docker-Containern bereitstellen

Eine typische Anwendung besteht aus **mehreren Containern**: z. B. Webserver/Anwendung und Datenbank. Die Bausteine kennst du aus den vorherigen Tagen: eigenes Netzwerk, Volumes, Umgebungsvariablen und Port-Mapping.

> **Hinweis:** Dieser Abschnitt zeigt das allgemeine Vorgehen am Beispiel PHP-Anwendung + MariaDB. Die konkrete Anwendung im Kurs-Lab kann abweichen.

### Variante A: Mit einzelnen `docker run`-Befehlen

```bash
# 1. Netzwerk
docker network create app-netz

# 2. Datenbank mit persistentem Volume
docker run -d --name db --network app-netz \
    -e MARIADB_ROOT_PASSWORD=geheim \
    -e MARIADB_DATABASE=appdb \
    -e MARIADB_USER=appuser \
    -e MARIADB_PASSWORD=apppass \
    -v dbdata:/var/lib/mysql \
    --restart unless-stopped \
    mariadb:11

# 3. Anwendung (PHP + Apache), Quellcode eingebunden
docker run -d --name app --network app-netz \
    -p 8080:80 \
    -e DB_HOST=db -e DB_NAME=appdb -e DB_USER=appuser -e DB_PASS=apppass \
    -v "$PWD/src":/var/www/html \
    --restart unless-stopped \
    php:8.3-apache
```

Die Anwendung erreicht die Datenbank über den Containernamen **`db`**.

### Variante B: Mit Docker Compose (empfohlen)

```yaml
services:
  app:
    image: php:8.3-apache
    ports:
      - "8080:80"
    environment:
      DB_HOST: db
      DB_NAME: appdb
      DB_USER: appuser
      DB_PASS: apppass
    volumes:
      - ./src:/var/www/html
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: mariadb:11
    environment:
      MARIADB_ROOT_PASSWORD: geheim
      MARIADB_DATABASE: appdb
      MARIADB_USER: appuser
      MARIADB_PASSWORD: apppass
    volumes:
      - dbdata:/var/lib/mysql
    restart: unless-stopped

volumes:
  dbdata:
```

```bash
docker compose up -d
docker compose ps
```

> Das Image `php:8.3-apache` enthält standardmäßig **keine** MySQL-Erweiterung. Für Datenbankzugriff ein eigenes Image bauen:
>
> ```dockerfile
> FROM php:8.3-apache
> RUN docker-php-ext-install mysqli pdo pdo_mysql
> ```

### Bereitstellung prüfen

```bash
docker ps
docker logs app
docker logs db
curl -I http://localhost:8080
docker exec -it db mariadb -u appuser -papppass appdb -e "SHOW TABLES;"
docker exec app ping -c 2 db
```

### Daten importieren

```bash
docker exec -i db mariadb -u root -pgeheim appdb < schema.sql
docker exec db mariadb-dump -u root -pgeheim appdb > backup.sql
```

### Aktualisieren und neu bereitstellen

```bash
docker compose pull
docker compose up -d                  # nur geänderte Dienste werden neu erstellt
docker compose logs -f app
```

### Typische Probleme

| Problem | Ursache / Lösung |
|---|---|
| Anwendung erreicht DB nicht | Nicht im selben Netzwerk oder falscher Hostname (`DB_HOST=db`) |
| `Connection refused` direkt nach Start | DB noch nicht bereit: Healthcheck + `depends_on: condition: service_healthy` |
| DB-Variablen haben keine Wirkung | Volume existiert bereits, Initialisierung läuft nur beim **ersten** Start |
| Daten nach `docker rm` weg | Kein Volume: persistenten Speicher (`-v dbdata:...`) verwenden |
| `403 Forbidden` bei Bind-Mount | Rechte oder SELinux: `:Z` anhängen (`-v ./src:/var/www/html:Z`) |

---

## Tag 47 – Python-App in Docker

Eine Python-Anwendung (hier mit **Flask**) wird in ein Image verpackt und als Container gestartet.

### Projektstruktur

```text
pythonapp/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

### app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hallo aus dem Docker-Container!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

> Wichtig: **`host="0.0.0.0"`**. Mit dem Standard `127.0.0.1` ist die App außerhalb des Containers nicht erreichbar.

### requirements.txt

```text
flask==3.0.3
```

### Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000
CMD ["python", "app.py"]
```

### .dockerignore

```text
__pycache__
*.pyc
.git
.venv
.env
```

### Bauen und starten

```bash
docker build -t python-app:v1 .
docker run -d --name pyapp -p 5000:5000 python-app:v1
curl http://localhost:5000
docker logs pyapp
```

### Mit Umgebungsvariablen und Volume (Entwicklung)

```bash
docker run -d --name pyapp -p 5000:5000 \
    -e FLASK_DEBUG=1 \
    -v "$PWD":/app \
    python-app:v1
```

Der eingebundene Quellcode wird sofort im Container verwendet (Reload im Debug-Modus).

### Produktivbetrieb mit Gunicorn

Der eingebaute Flask-Server ist nur für die Entwicklung gedacht.

`requirements.txt`:

```text
flask==3.0.3
gunicorn==22.0.0
```

Dockerfile (Ausschnitt):

```dockerfile
EXPOSE 5000
CMD ["gunicorn", "-b", "0.0.0.0:5000", "-w", "2", "app:app"]
```

`app:app` bedeutet: Modul `app` (Datei `app.py`), darin die Variable `app`.

### Nicht als root laufen lassen

```dockerfile
RUN useradd -m appuser
USER appuser
```

### Mit Compose

```yaml
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      - FLASK_DEBUG=0
    restart: unless-stopped
```

```bash
docker compose up -d --build
```

### Image-Größe und Cache

- `python:3.12-slim` oder `-alpine` statt des vollen Images
- `requirements.txt` **vor** dem Quellcode kopieren (Layer-Cache)
- `--no-cache-dir` bei `pip` spart Platz

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Seite nicht erreichbar | App lauscht auf `127.0.0.1`: `host="0.0.0.0"` setzen |
| `ModuleNotFoundError` | Paket fehlt in `requirements.txt`, Image neu bauen |
| Container beendet sich sofort | `docker logs pyapp`, Syntaxfehler oder falscher Dateiname in `CMD` |
| Ausgabe von `print` erscheint verzögert | `ENV PYTHONUNBUFFERED=1` im Dockerfile oder `python -u` |
| Änderungen am Code fehlen | Image neu bauen oder Code per Volume einbinden |
| `Address already in use` | Host-Port belegt, anderes Mapping wählen (`-p 5001:5000`) |

---

## Tag 48 – Pods im Kubernetes-Cluster bereitstellen

**Kubernetes (K8s)** orchestriert Container über viele Server hinweg. Die kleinste bereitstellbare Einheit ist der **Pod**.

### Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **Cluster** | Gesamtheit aus Control Plane und Worker Nodes |
| **Node** | Server (physisch oder virtuell), auf dem Pods laufen |
| **Pod** | Kleinste Einheit: ein oder mehrere Container mit gemeinsamem Netzwerk und Speicher |
| **Namespace** | Logische Trennung von Ressourcen im Cluster |
| **Label** | Schlüssel-Wert-Paar zur Kennzeichnung und Auswahl von Objekten |
| **kubectl** | Kommandozeilen-Werkzeug für die Cluster-API |

### Architektur (Überblick)

```text
Control Plane:  kube-apiserver | etcd | kube-scheduler | kube-controller-manager
Worker Node:    kubelet | kube-proxy | Container-Runtime (containerd)
```

### Cluster prüfen

```bash
kubectl version
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl get namespaces
kubectl config get-contexts
kubectl config current-context
```

### Pod schnell erstellen (imperativ)

```bash
kubectl run nginx-pod --image=nginx:1.27
kubectl run nginx-pod --image=nginx:1.27 --port=80 --labels="app=web,tier=frontend"
```

### Pod per YAML (deklarativ, empfohlen)

Datei `pod-nginx.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx-container
      image: nginx:1.27
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f pod-nginx.yaml
kubectl create -f pod-nginx.yaml          # nur anlegen, Fehler wenn vorhanden
```

YAML-Vorlage erzeugen, ohne etwas anzulegen:

```bash
kubectl run nginx-pod --image=nginx:1.27 --dry-run=client -o yaml > pod.yaml
```

### Pods anzeigen und untersuchen

```bash
kubectl get pods
kubectl get pods -o wide                  # inkl. Node und IP
kubectl get pods --show-labels
kubectl get pods -l app=nginx             # nach Label filtern
kubectl get pods -A                       # alle Namespaces
kubectl get pod nginx-pod -o yaml

kubectl describe pod nginx-pod            # Details und Events (wichtig zur Fehlersuche)
kubectl logs nginx-pod
kubectl logs -f nginx-pod
kubectl logs nginx-pod -c nginx-container # bei mehreren Containern
kubectl logs nginx-pod --previous         # Log des vorherigen (abgestürzten) Containers
```

### In den Pod hinein

```bash
kubectl exec -it nginx-pod -- bash
kubectl exec -it nginx-pod -- sh
kubectl exec nginx-pod -- nginx -v
kubectl exec nginx-pod -c nginx-container -- ls /usr/share/nginx/html
```

### Zugriff von außen testen

```bash
kubectl port-forward pod/nginx-pod 8080:80
# in zweitem Terminal:
curl http://localhost:8080
```

### Pod löschen

```bash
kubectl delete pod nginx-pod
kubectl delete -f pod-nginx.yaml
kubectl delete pod nginx-pod --grace-period=0 --force     # nur im Notfall
```

> Ein **einzelner Pod** wird bei Ausfall **nicht** neu erstellt. Dafür sind Deployments zuständig (Tag 49).

### Pod mit mehreren Containern

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-pod
spec:
  containers:
    - name: web
      image: nginx:1.27
    - name: helper
      image: busybox:1.36
      command: ["sh", "-c", "while true; do echo helper; sleep 10; done"]
```

Die Container teilen sich **IP-Adresse und Ports** und können über `localhost` kommunizieren.

### Umgebungsvariablen, Ressourcen, Befehl

```yaml
spec:
  containers:
    - name: app
      image: python-app:v1
      env:
        - name: APP_MODE
          value: "production"
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
      command: ["python", "app.py"]
```

### Pod-Zustände

| Status | Bedeutung |
|---|---|
| `Pending` | Pod angenommen, aber noch nicht gestartet (Scheduling, Image-Download) |
| `ContainerCreating` | Container wird erstellt |
| `Running` | Mindestens ein Container läuft |
| `Succeeded` | Alle Container erfolgreich beendet |
| `Failed` | Container mit Fehler beendet |
| `CrashLoopBackOff` | Container stürzt wiederholt ab |
| `ImagePullBackOff` / `ErrImagePull` | Image kann nicht geladen werden |

### Troubleshooting

```bash
kubectl describe pod <name>        # Abschnitt "Events" am Ende lesen
kubectl logs <name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

| Problem | Ursache / Lösung |
|---|---|
| `ImagePullBackOff` | Image-Name/Tag falsch, Registry nicht erreichbar, fehlende Zugangsdaten (`imagePullSecrets`) |
| `CrashLoopBackOff` | Anwendung beendet sich: `kubectl logs --previous`, Startbefehl/Konfiguration prüfen |
| `Pending` dauerhaft | Zu wenig Ressourcen, keine passende Node: `describe` → Events |
| `CreateContainerConfigError` | Fehlende ConfigMap/Secret oder falsche Konfiguration |
| `error validating data` | YAML-Fehler: Einrückung, `apiVersion`, `kind` prüfen |

---

## Tag 49 – Anwendungen mit Kubernetes Deployments

Ein **Deployment** verwaltet eine Gruppe identischer Pods über ein **ReplicaSet**. Es sorgt dafür, dass immer die gewünschte **Anzahl an Replikas** läuft, ersetzt ausgefallene Pods und ermöglicht **Updates ohne Ausfall** sowie **Rollbacks**.

```text
Deployment  -->  ReplicaSet  -->  Pod, Pod, Pod
```

### Deployment per YAML

Datei `deployment-nginx.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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
```

> `selector.matchLabels` muss zu den **Labels im Pod-Template** passen, sonst lehnt Kubernetes das Deployment ab.

```bash
kubectl apply -f deployment-nginx.yaml
```

### Imperativ

```bash
kubectl create deployment nginx-deployment --image=nginx:1.27 --replicas=3
kubectl create deployment nginx-deployment --image=nginx:1.27 --dry-run=client -o yaml > deploy.yaml
```

### Status prüfen

```bash
kubectl get deployments
kubectl get deploy,rs,pods
kubectl get pods -l app=nginx -o wide
kubectl describe deployment nginx-deployment
kubectl rollout status deployment/nginx-deployment
```

Ausgabe von `kubectl get deployments`:

```text
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           1m
```

### Skalieren

```bash
kubectl scale deployment nginx-deployment --replicas=5
kubectl scale deployment nginx-deployment --replicas=2

# Automatisch nach CPU-Last (Metrics Server nötig)
kubectl autoscale deployment nginx-deployment --min=2 --max=10 --cpu-percent=70
```

### Update (Rolling Update)

```bash
# Image ändern
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
# oder YAML anpassen und erneut anwenden
kubectl apply -f deployment-nginx.yaml

kubectl rollout status deployment/nginx-deployment
```

Beim **Rolling Update** werden Pods schrittweise ersetzt, sodass die Anwendung verfügbar bleibt. Die Strategie lässt sich anpassen:

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

### Rollback

```bash
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment                  # eine Revision zurück
kubectl rollout undo deployment/nginx-deployment --to-revision=1
kubectl rollout pause deployment/nginx-deployment
kubectl rollout resume deployment/nginx-deployment
kubectl rollout restart deployment/nginx-deployment               # Pods neu starten
```

### Anwendung per Service erreichbar machen

Pods bekommen wechselnde IPs. Ein **Service** bietet eine stabile Adresse und verteilt die Last.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f service-nginx.yaml
kubectl get svc
curl http://<node-ip>:30080

# Schnell per Befehl
kubectl expose deployment nginx-deployment --type=NodePort --port=80
```

| Service-Typ | Zugriff |
|---|---|
| `ClusterIP` (Standard) | Nur **innerhalb** des Clusters |
| `NodePort` | Von außen über Port `30000–32767` auf jedem Node |
| `LoadBalancer` | Externer Load Balancer (Cloud-Umgebungen) |

### Umgebungsvariablen und Konfiguration

```yaml
containers:
  - name: app
    image: python-app:v1
    env:
      - name: APP_MODE
        value: "production"
    envFrom:
      - configMapRef:
          name: app-config
```

```bash
kubectl create configmap app-config --from-literal=APP_MODE=production
kubectl create secret generic db-secret --from-literal=password=geheim
```

### Health Checks

```yaml
containers:
  - name: nginx
    image: nginx:1.27
    readinessProbe:          # bereit für Datenverkehr?
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
    livenessProbe:           # läuft der Container noch?
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 15
      periodSeconds: 20
```

### Selbstheilung testen

```bash
kubectl get pods
kubectl delete pod <einer-der-pods>
kubectl get pods -w              # neuer Pod wird automatisch erstellt
```

### Aufräumen

```bash
kubectl delete deployment nginx-deployment
kubectl delete -f deployment-nginx.yaml
kubectl delete svc nginx-service
```

### Pod vs. ReplicaSet vs. Deployment

| Objekt | Zweck |
|---|---|
| **Pod** | Einzelne Instanz, keine Selbstheilung |
| **ReplicaSet** | Hält eine feste Anzahl identischer Pods |
| **Deployment** | Verwaltet ReplicaSets, ermöglicht Updates und Rollbacks (**Standard** für zustandslose Anwendungen) |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `READY 0/3` | Pods starten nicht: `kubectl describe pod`, `kubectl logs` |
| `selector does not match template labels` | Labels in `selector` und `template` abgleichen |
| Update hängt | Neue Pods werden nicht `Ready`: Probes, Image, Ressourcen prüfen. Dann `rollout undo` |
| Service erreicht keine Pods | Selector passt nicht zu Pod-Labels: `kubectl get endpoints <svc>` |
| `ImagePullBackOff` nach Update | Falscher Tag, Registry-Zugang prüfen |
| Pods bleiben `Pending` | Zu wenig CPU/RAM auf den Nodes, `resources.requests` senken oder Nodes ergänzen |

---

## Cheat Sheet

| Thema | Wichtigste Befehle |
|---|---|
| Port-Mapping | `docker run -p 8080:80`, `docker port <name>`, `-P` |
| Compose | `docker compose up -d`, `down`, `ps`, `logs -f`, `exec`, `up -d --build` |
| Dockerfile-Fehler | `docker build --no-cache --progress=plain`, `docker logs`, `docker run --rm -it <img> sh` |
| App-Bereitstellung | Netzwerk + Volume + `-e` + `-p`, oder Compose |
| Python-App | `FROM python:3.12-slim`, `host="0.0.0.0"`, `CMD ["python","app.py"]` |
| Pods | `kubectl run`, `kubectl apply -f`, `get pods`, `describe`, `logs`, `exec` |
| Deployments | `kubectl create deployment`, `scale`, `set image`, `rollout status/undo` |

### Docker → Kubernetes: Begriffe im Vergleich

| Docker / Compose | Kubernetes |
|---|---|
| Container | Container im **Pod** |
| `docker run` | `kubectl run` / Pod-YAML |
| Compose-Dienst mit mehreren Containern | **Deployment** mit `replicas` |
| `-p 8080:80` | **Service** (`NodePort`/`LoadBalancer`) |
| `-e VAR=wert` | `env` / **ConfigMap** / **Secret** |
| `-v` Volume | **PersistentVolume** / `volumes` |
| `docker logs` | `kubectl logs` |
| `docker exec -it` | `kubectl exec -it` |
| `docker compose up` | `kubectl apply -f` |

### kubectl: Häufig genutzte Optionen

| Option | Bedeutung |
|---|---|
| `-n <namespace>` | Namespace angeben |
| `-A` | Alle Namespaces |
| `-o wide` / `-o yaml` / `-o json` | Ausgabeformat |
| `-l key=value` | Nach Label filtern |
| `-w` | Änderungen live beobachten |
| `--dry-run=client -o yaml` | YAML erzeugen, ohne etwas anzulegen |

### Fehlersuche in Kubernetes: Reihenfolge

1. `kubectl get pods` → Status ansehen
2. `kubectl describe pod <name>` → **Events** am Ende lesen
3. `kubectl logs <name>` (ggf. `--previous`) → Anwendungsfehler
4. `kubectl get events --sort-by=.metadata.creationTimestamp`
5. `kubectl exec -it <name> -- sh` → im Pod prüfen
6. `kubectl get svc,endpoints` → Service und Selector prüfen

---

## Fazit

Dieser Abschnitt führt von einzelnen Containern zur **Orchestrierung**: **Port-Mapping** macht Dienste erreichbar (Tag 43), **Compose** beschreibt ganze Anwendungen als Code (Tag 44, 46), ein sauberes **Dockerfile** und systematische Fehlersuche (Tag 45, 47) liefern verlässliche Images. **Kubernetes** hebt das Prinzip auf Cluster-Ebene: **Pods** als kleinste Einheit (Tag 48) und **Deployments** für Skalierung, Selbstheilung und Rolling Updates (Tag 49). Der rote Faden bleibt die **deklarative Beschreibung**: Man legt den gewünschten Zustand in YAML fest, das System stellt ihn her und hält ihn aufrecht.
{% endraw %}
