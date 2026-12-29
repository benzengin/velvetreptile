---
title: "Docker Fundamentals – Tag 36 bis 42: Container, Images, exec, Dockerfile, Netzwerke"
date: 2026-12-01
tags: [docker, container, images, dockerfile, netzwerk, devops, nginx]
---
{% raw %}

# Docker Fundamentals – Tag 36 bis 42

Dieser Artikel fasst den Kursabschnitt **Docker Fundamentals** zusammen und dient als Nachschlagewerk. Er schließt an den Artikel **Advanced Git & Docker (Tag 29–35)** an, dort wurde Docker installiert und der Dienst gestartet.

Die Reihe im Überblick:

1. Tag 1–7: Linux Basics
2. Tag 8–14: System Administration
3. Tag 15–21: Web Server & Datenbanken
4. Tag 22–28: Git Basics
5. Tag 29–35: Advanced Git & Docker
6. **Tag 36–42: Docker Fundamentals (dieser Artikel)**

> **Hinweis:** Container-, Image- und Netzwerknamen sind Beispiele. Befehle setzen voraus, dass Docker läuft (`systemctl status docker`) und der Benutzer in der Gruppe `docker` ist oder `sudo` verwendet.

## Inhaltsverzeichnis

1. [Grundlagen: Images und Container](#grundlagen-images-und-container)
2. [Tag 36 – Nginx-Container bereitstellen](#tag-36--nginx-container-bereitstellen)
3. [Tag 37 – Dateien in einen Container kopieren](#tag-37--dateien-in-einen-container-kopieren)
4. [Tag 38 – Docker Images pullen](#tag-38--docker-images-pullen)
5. [Tag 39 – Image aus einem Container erstellen](#tag-39--image-aus-einem-container-erstellen)
6. [Tag 40 – Docker exec](#tag-40--docker-exec)
7. [Tag 41 – Dockerfile schreiben](#tag-41--dockerfile-schreiben)
8. [Tag 42 – Docker-Netzwerk erstellen](#tag-42--docker-netzwerk-erstellen)
9. [Cheat Sheet](#cheat-sheet)

---

## Grundlagen: Images und Container

```text
Dockerfile --docker build--> Image --docker run--> Container
                              │                       │
                       docker push/pull         docker commit
                              │                       │
                          Registry  <-----------------┘
```

| Begriff | Bedeutung |
|---|---|
| **Image** | Unveränderliche, geschichtete Vorlage (Betriebssystem-Basis + Anwendung + Abhängigkeiten) |
| **Container** | Laufende (oder gestoppte) Instanz eines Images mit beschreibbarer Schicht |
| **Registry** | Ablage für Images, z. B. Docker Hub |
| **Tag** | Versionsbezeichnung eines Images, z. B. `nginx:1.27`, `latest` ist nur der Standardname |
| **Volume** | Persistenter Speicher außerhalb des Container-Dateisystems |

### Lebenszyklus eines Containers

```text
created --start--> running --stop--> exited --rm--> (gelöscht)
                      │  ▲
                 pause│  │unpause
                      ▼  │
                     paused
```

---

## Tag 36 – Nginx-Container bereitstellen

Ein Webserver läuft im Container isoliert vom Host. Der Zugriff von außen erfolgt über **Port-Mapping**.

### Container starten

```bash
docker run -d --name nginx_web -p 8080:80 nginx
```

| Option | Bedeutung |
|---|---|
| `-d` | Im Hintergrund (detached) |
| `--name nginx_web` | Eigener Name statt zufälligem Namen |
| `-p 8080:80` | Host-Port **8080** → Container-Port **80** |
| `nginx` | Image (wird bei Bedarf automatisch geladen) |

Docker lädt das Image `nginx:latest` automatisch von Docker Hub, falls es lokal fehlt.

### Prüfen

```bash
docker ps                               # laufende Container
docker ps -a                            # alle, auch gestoppte
curl -I http://localhost:8080           # HTTP/1.1 200 OK
docker logs nginx_web
docker logs -f --tail 50 nginx_web      # Live-Log
docker inspect nginx_web                # alle Details als JSON
docker port nginx_web                   # Port-Mappings
docker stats --no-stream                # CPU/RAM-Nutzung
```

### Eigene Webseite einbinden (Bind-Mount)

```bash
mkdir -p ~/site
echo "<h1>Hallo aus Docker</h1>" > ~/site/index.html

docker run -d --name nginx_site -p 8081:80 \
    -v ~/site:/usr/share/nginx/html:ro nginx
```

`:ro` bindet das Verzeichnis **nur lesend** ein. Änderungen im Host-Ordner sind sofort sichtbar.

### Container verwalten

```bash
docker stop nginx_web
docker start nginx_web
docker restart nginx_web
docker pause nginx_web / docker unpause nginx_web
docker rm nginx_web                     # gestoppten Container löschen
docker rm -f nginx_web                  # laufenden Container erzwungen löschen
```

### Automatischer Neustart

```bash
docker run -d --name nginx_web --restart unless-stopped -p 8080:80 nginx
docker update --restart unless-stopped nginx_web      # nachträglich ändern
```

| Policy | Verhalten |
|---|---|
| `no` | Nie neu starten (Standard) |
| `on-failure[:n]` | Nur bei Fehler-Exit, optional max. n-mal |
| `always` | Immer, auch nach Docker-Neustart |
| `unless-stopped` | Wie `always`, außer der Container wurde manuell gestoppt |

### Weitere nützliche Optionen

```bash
-e VAR=wert              # Umgebungsvariable
--env-file app.env       # Variablen aus Datei
--memory 256m --cpus 0.5 # Ressourcen begrenzen
-p 127.0.0.1:8080:80     # nur lokal erreichbar
-P                       # alle EXPOSE-Ports auf zufällige Host-Ports
--rm                     # Container nach dem Beenden automatisch löschen
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `port is already allocated` | Port belegt: `ss -tulpn \| grep 8080`, anderen Port wählen |
| Container startet und beendet sich sofort | `docker logs <name>`, Hauptprozess läuft nicht im Vordergrund |
| `curl` kommt nicht durch | Firewall: `firewall-cmd --add-port=8080/tcp --permanent && firewall-cmd --reload` |
| Name bereits vergeben | `docker rm <name>` oder anderen Namen wählen |
| Seite zeigt "403/404" bei Bind-Mount | Pfad, Rechte oder SELinux: Volume mit `:Z` einbinden |

---

## Tag 37 – Dateien in einen Container kopieren

Mit `docker cp` werden Dateien zwischen **Host** und **Container** kopiert, auch bei einem gestoppten Container.

### Syntax

```bash
docker cp <Quelle> <Ziel>
```

Der Container wird mit `NAME:PFAD` angesprochen.

### Host → Container

```bash
docker cp index.html nginx_web:/usr/share/nginx/html/index.html
docker cp ./site/. nginx_web:/usr/share/nginx/html/      # Verzeichnisinhalt
docker cp /tmp/config.conf nginx_web:/etc/nginx/conf.d/
```

### Container → Host

```bash
docker cp nginx_web:/etc/nginx/nginx.conf ./nginx.conf
docker cp nginx_web:/var/log/nginx/. ./logs/
```

### Prüfen

```bash
docker exec nginx_web ls -l /usr/share/nginx/html
docker exec nginx_web cat /usr/share/nginx/html/index.html
curl http://localhost:8080
```

### Typischer Ablauf: Datei kopieren und Dienst neu laden

```bash
docker cp nginx.conf nginx_web:/etc/nginx/nginx.conf
docker exec nginx_web nginx -t                 # Konfiguration prüfen
docker exec nginx_web nginx -s reload          # ohne Neustart neu laden
```

### Wichtige Hinweise

| Punkt | Erklärung |
|---|---|
| Dateirechte | Kopierte Dateien gehören zunächst **root** (UID des `docker cp`-Aufrufers wird nicht übernommen), ggf. `docker exec ... chown` |
| Zielverzeichnis | Muss existieren. Endet das Ziel mit `/`, wird die Datei hineinkopiert |
| Punkt-Notation | `quelle/.` kopiert den **Inhalt** eines Ordners, `quelle` den Ordner selbst |
| Persistenz | Kopierte Dateien existieren nur in **diesem** Container. Wird er gelöscht, sind sie weg |
| Gestoppte Container | `docker cp` funktioniert auch hier |
| Symbolische Links | Werden nicht aufgelöst, mit `-L` kann man dem Link folgen |

> **Merke:** `docker cp` ist gut für schnelle Tests und Einzeldateien. Für dauerhafte Daten eignen sich **Volumes/Bind-Mounts**, für reproduzierbare Images ein **Dockerfile** (`COPY`).

### Dauerhafte Alternative: Volumes

```bash
docker volume create webdata
docker run -d --name nginx_vol -p 8082:80 -v webdata:/usr/share/nginx/html nginx
docker volume ls
docker volume inspect webdata
```

---

## Tag 38 – Docker Images pullen

Ein **Pull** lädt ein Image aus einer Registry (Standard: Docker Hub) auf den lokalen Host.

### Befehle

```bash
docker pull nginx                      # nginx:latest
docker pull nginx:1.27                 # bestimmte Version
docker pull nginx:alpine               # schlanke Alpine-Variante
docker pull ubuntu:24.04
docker pull --platform linux/amd64 nginx
docker pull registry.example.com/team/app:2.1      # private Registry
```

### Image-Namen

```text
[REGISTRY/][NAMESPACE/]REPOSITORY[:TAG | @sha256:DIGEST]

docker.io/library/nginx:1.27
│          │       │     └── Tag
│          │       └──────── Repository
│          └──────────────── Namespace (library = offizielle Images)
└─────────────────────────── Registry (Standard: docker.io)
```

### Lokale Images verwalten

```bash
docker images                          # lokale Images (auch: docker image ls)
docker images --digests
docker image inspect nginx
docker history nginx                   # Schichten des Images
docker rmi nginx:1.27                  # Image löschen
docker image prune                     # ungenutzte (dangling) Images löschen
docker image prune -a                  # alle ungenutzten Images löschen
```

### Images suchen

```bash
docker search nginx
docker search --filter is-official=true nginx
```

Detailinformationen (Tags, Beschreibung) findet man auf hub.docker.com.

### Images taggen und hochladen

```bash
docker tag nginx:latest myrepo/nginx:v1
docker login
docker push myrepo/nginx:v1
docker logout
```

### Offline übertragen

```bash
docker save -o nginx.tar nginx:latest          # Image in Datei speichern
docker load -i nginx.tar                       # Image aus Datei laden
```

### Tags und Versionen

| Tag | Hinweis |
|---|---|
| `latest` | Nur ein Standardname, **kein** Garant für die neueste Version |
| `1.27` / `1.27.3` | Feste Version, reproduzierbar, **empfohlen** in Produktion |
| `alpine` / `slim` | Kleinere Images mit weniger Paketen |
| `@sha256:...` | Exakte, unveränderliche Version (Digest) |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `manifest unknown` | Tag existiert nicht, Schreibweise prüfen |
| `pull access denied` | Image privat oder Name falsch: `docker login` |
| `toomanyrequests` | Docker-Hub-Rate-Limit: anmelden oder später erneut versuchen |
| Timeout / DNS-Fehler | Netzwerk, Proxy oder DNS prüfen (`/etc/docker/daemon.json`) |
| `no matching manifest for linux/arm64` | Plattform angeben: `--platform linux/amd64` |

---

## Tag 39 – Image aus einem Container erstellen

Mit `docker commit` wird der **aktuelle Zustand eines Containers** (inklusive aller Änderungen) als neues **Image** gespeichert.

### Beispiel-Ablauf

```bash
# 1. Container starten und verändern
docker run -d --name nginx_custom -p 8083:80 nginx
docker cp index.html nginx_custom:/usr/share/nginx/html/index.html

# 2. Änderung prüfen
curl http://localhost:8083

# 3. Neues Image erstellen
docker commit nginx_custom mein-nginx:v1

# 4. Ergebnis ansehen
docker images
```

### Optionen

```bash
docker commit -m "Eigene Startseite hinzugefügt" -a "Dein Name" nginx_custom mein-nginx:v1
docker commit --pause=false nginx_custom mein-nginx:v1      # Container nicht anhalten
docker commit -c 'CMD ["nginx","-g","daemon off;"]' nginx_custom mein-nginx:v2
```

| Option | Bedeutung |
|---|---|
| `-m` | Commit-Nachricht |
| `-a` | Autor |
| `-c` | Dockerfile-Anweisung auf das neue Image anwenden (`CMD`, `ENV`, `EXPOSE` usw.) |
| `-p` / `--pause` | Container beim Commit pausieren (Standard: ja) |

### Neues Image testen

```bash
docker run -d --name test -p 8084:80 mein-nginx:v1
curl http://localhost:8084
```

### Änderungen im Container anzeigen

```bash
docker diff nginx_custom
# C /usr/share/nginx/html
# C /usr/share/nginx/html/index.html
```

| Zeichen | Bedeutung |
|---|---|
| `A` | Added (hinzugefügt) |
| `C` | Changed (geändert) |
| `D` | Deleted (gelöscht) |

### Image in eine Registry laden

```bash
docker tag mein-nginx:v1 myrepo/mein-nginx:v1
docker push myrepo/mein-nginx:v1
```

### Commit vs. Dockerfile

| | `docker commit` | `docker build` (Dockerfile) |
|---|---|---|
| Reproduzierbar | Nein, Handarbeit | **Ja**, Schritte sind dokumentiert |
| Nachvollziehbar | Schwer | Gut (versionierbar in Git) |
| Teamarbeit / CI | Ungeeignet | **Standard** |
| Einsatz | Schnelle Tests, Notfall-Snapshots, Debugging | Produktive Images |

> **Merke:** `docker commit` ist praktisch zum Lernen und für Schnappschüsse. Für echte Projekte gehört der Bauplan in ein **Dockerfile**.

### Wichtig zu wissen

- Daten in **Volumes** werden **nicht** ins Image übernommen, nur das Container-Dateisystem
- Laufzeit-Konfiguration wie Port-Mappings (`-p`) oder Umgebungsvariablen von `docker run` gehört nicht zum Image
- Temporäre Dateien und Caches landen mit im Image und lassen es wachsen

---

## Tag 40 – Docker exec

`docker exec` führt einen **Befehl in einem bereits laufenden Container** aus. Damit lässt sich in Container hineinschauen, debuggen und administrieren.

### Syntax

```bash
docker exec [OPTIONEN] CONTAINER BEFEHL [ARGUMENTE]
```

### Beispiele

```bash
# Einzelner Befehl
docker exec nginx_web ls -l /usr/share/nginx/html
docker exec nginx_web cat /etc/nginx/nginx.conf
docker exec nginx_web nginx -v
docker exec nginx_web env

# Interaktive Shell
docker exec -it nginx_web bash
docker exec -it nginx_web sh                  # wenn bash fehlt (z. B. Alpine)

# Als anderer Benutzer
docker exec -u root nginx_web whoami
docker exec -u 1000 nginx_web id

# Anderes Arbeitsverzeichnis
docker exec -w /etc/nginx nginx_web ls

# Umgebungsvariable mitgeben
docker exec -e DEBUG=1 nginx_web env
```

### Optionen

| Option | Bedeutung |
|---|---|
| `-i` | Interaktiv, hält STDIN offen |
| `-t` | Weist ein Pseudo-Terminal zu |
| `-it` | Die übliche Kombination für eine Shell |
| `-u` | Benutzer festlegen |
| `-w` | Arbeitsverzeichnis |
| `-e` | Umgebungsvariable setzen |
| `-d` | Befehl im Hintergrund ausführen |

### Typische Anwendungsfälle

```bash
# Konfiguration testen und neu laden
docker exec nginx_web nginx -t
docker exec nginx_web nginx -s reload

# Datenbank im Container abfragen
docker exec -it mariadb_db mariadb -u root -p
docker exec -it pg_db psql -U postgres

# Netzwerk im Container prüfen
docker exec nginx_web curl -I http://localhost
docker exec nginx_web cat /etc/hosts
docker exec nginx_web ping -c 2 other_container

# Prozesse und Ressourcen
docker exec nginx_web ps aux
docker top nginx_web
```

> Minimale Images (z. B. `alpine`, `slim`) enthalten oft kein `curl`, `ping` oder `ps`. Dann zuerst installieren (`apk add curl` bzw. `apt update && apt install -y curl`) oder einen Debug-Container im selben Netzwerk starten.

### exec vs. run vs. attach

| Befehl | Wirkung |
|---|---|
| `docker run` | Erstellt und startet einen **neuen** Container |
| `docker exec` | Startet einen **zusätzlichen Prozess** in einem laufenden Container |
| `docker attach` | Verbindet sich mit dem **Hauptprozess** des Containers (Beenden kann den Container stoppen) |

Die Shell mit `exit` oder `Strg+D` verlassen. Das beendet nur den `exec`-Prozess, **nicht** den Container.

### Weitere Debugging-Befehle

```bash
docker logs -f nginx_web
docker inspect nginx_web
docker inspect -f '{{.NetworkSettings.IPAddress}}' nginx_web
docker diff nginx_web
docker events
```

### Fehler

| Meldung | Ursache / Lösung |
|---|---|
| `container ... is not running` | Container gestartet? `docker ps -a`, `docker start` |
| `executable file not found in $PATH` | Programm oder Shell im Image nicht vorhanden |
| `the input device is not a TTY` | `-t` in Skripten/Cron weglassen |
| Berechtigung verweigert | Mit `-u root` ausführen |

---

## Tag 41 – Dockerfile schreiben

Ein **Dockerfile** ist die Bauanleitung für ein Image: eine Textdatei mit Anweisungen, die `docker build` Schritt für Schritt ausführt. Jede Anweisung erzeugt eine **Schicht (Layer)**.

### Einfaches Beispiel: Nginx mit eigener Seite

Projektstruktur:

```text
meinprojekt/
├── Dockerfile
└── site/
    └── index.html
```

Datei `Dockerfile`:

```dockerfile
FROM nginx:1.27-alpine

LABEL maintainer="dein-name@example.com"

COPY site/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Bauen und starten

```bash
docker build -t meine-seite:v1 .
docker images
docker run -d --name seite -p 8085:80 meine-seite:v1
curl http://localhost:8085
```

Der Punkt am Ende ist der **Build-Kontext** (Verzeichnis, dessen Dateien für `COPY` zur Verfügung stehen).

```bash
docker build -f Dockerfile.prod -t app:prod .      # andere Datei verwenden
docker build --no-cache -t app:v1 .                # Cache ignorieren
docker build --build-arg VERSION=1.2 -t app .      # Build-Argument
```

### Die wichtigsten Anweisungen

| Anweisung | Bedeutung |
|---|---|
| `FROM` | Basis-Image (erste Anweisung) |
| `LABEL` | Metadaten (Maintainer, Version) |
| `RUN` | Befehl **beim Bauen** ausführen (z. B. Pakete installieren) |
| `COPY` | Dateien vom Host ins Image kopieren |
| `ADD` | Wie `COPY`, kann zusätzlich URLs laden und Archive entpacken (meist `COPY` bevorzugen) |
| `WORKDIR` | Arbeitsverzeichnis setzen |
| `ENV` | Umgebungsvariable setzen |
| `ARG` | Variable, die nur beim Build verfügbar ist |
| `EXPOSE` | Dokumentiert den Port, veröffentlicht ihn **nicht** (dafür `-p`) |
| `USER` | Benutzer für nachfolgende Anweisungen und den Container |
| `VOLUME` | Mountpunkt für persistente Daten |
| `CMD` | Standardbefehl beim Start (kann überschrieben werden) |
| `ENTRYPOINT` | Fester Startbefehl, `CMD` liefert Standardargumente |
| `HEALTHCHECK` | Prüft, ob der Container gesund ist |

### RUN, CMD und ENTRYPOINT

```dockerfile
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*   # beim Build

CMD ["nginx", "-g", "daemon off;"]               # Standardbefehl (überschreibbar)

ENTRYPOINT ["python", "app.py"]                  # fester Befehl
CMD ["--port", "8000"]                           # Standardargumente dazu
```

Die **Exec-Form** (`["cmd", "arg"]`) ist der **Shell-Form** (`cmd arg`) vorzuziehen, da Signale (z. B. `docker stop`) den Prozess direkt erreichen.

### Beispiel: Python-Anwendung

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd -m appuser
USER appuser

EXPOSE 8000
CMD ["python", "app.py"]
```

`requirements.txt` wird **vor** dem restlichen Code kopiert, damit Docker die Abhängigkeits-Schicht zwischenspeichern kann (**Layer-Caching**).

### Beispiel: Apache mit eigener Seite

```dockerfile
FROM httpd:2.4
COPY ./site/ /usr/local/apache2/htdocs/
EXPOSE 80
```

### .dockerignore

Verhindert, dass unnötige Dateien in den Build-Kontext gelangen:

```text
.git
node_modules
*.log
.env
Dockerfile
```

### Multi-Stage-Build (kleine Images)

```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o app .

FROM alpine:3.20
COPY --from=build /src/app /usr/local/bin/app
CMD ["app"]
```

Das Endergebnis enthält nur das fertige Programm, nicht den Compiler.

### Best Practices

- **Feste Versions-Tags** statt `latest`
- Kleine Basis-Images (`alpine`, `slim`)
- Mehrere `RUN`-Befehle mit `&&` verketten und Caches im selben Schritt löschen
- Selten ändernde Schritte **zuerst**, häufig ändernde (Code) **zuletzt**
- Nicht als **root** laufen lassen (`USER`)
- Keine Passwörter oder Schlüssel ins Image schreiben
- Pro Container **ein** Hauptprozess

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `COPY failed: file not found in build context` | Datei liegt außerhalb des Kontexts oder steht in `.dockerignore` |
| `unable to prepare context` | Falsches Verzeichnis, `Dockerfile` heißt anders (`-f` nutzen) |
| Änderungen erscheinen nicht | Cache: `docker build --no-cache`, bzw. Container neu starten |
| Container beendet sich sofort | Hauptprozess läuft im Hintergrund, Vordergrund-Modus nötig (`daemon off;`) |
| Image sehr groß | Multi-Stage-Build, `slim`/`alpine`, Caches löschen |

---

## Tag 42 – Docker-Netzwerk erstellen

Docker-Netzwerke verbinden Container miteinander und mit der Außenwelt. In **benutzerdefinierten Netzwerken** können sich Container gegenseitig **über ihren Namen** erreichen (eingebautes DNS).

### Netzwerktypen

| Treiber | Beschreibung |
|---|---|
| `bridge` | Standard: privates Netzwerk auf dem Host, Zugriff von außen über `-p` |
| `host` | Container nutzt direkt das Host-Netzwerk (kein Port-Mapping, keine Isolation) |
| `none` | Kein Netzwerk |
| `overlay` | Netzwerk über mehrere Docker-Hosts (Swarm) |
| `macvlan` | Container erhält eine eigene MAC-/IP-Adresse im physischen Netz |

### Netzwerke anzeigen

```bash
docker network ls
# NETWORK ID   NAME      DRIVER    SCOPE
# 1a2b3c4d5e6f bridge    bridge    local
# 2b3c4d5e6f7a host      host      local
# 3c4d5e6f7a8b none      null      local
```

### Netzwerk erstellen

```bash
docker network create mein-netz
docker network create --driver bridge mein-netz

# Mit eigenem Adressbereich
docker network create \
    --driver bridge \
    --subnet 172.20.0.0/16 \
    --gateway 172.20.0.1 \
    mein-netz

# Nur interner Zugriff (kein Internet)
docker network create --internal intern-netz
```

### Container im Netzwerk starten

```bash
docker run -d --name web --network mein-netz nginx
docker run -d --name db  --network mein-netz -e POSTGRES_PASSWORD=geheim postgres:16

# Feste IP (nur in benutzerdefiniertem Netz mit --subnet)
docker run -d --name web2 --network mein-netz --ip 172.20.0.10 nginx
```

### Bestehenden Container verbinden / trennen

```bash
docker network connect mein-netz bestehender_container
docker network disconnect mein-netz bestehender_container
```

Ein Container kann in **mehreren Netzwerken** gleichzeitig sein.

### Kommunikation testen

```bash
docker exec web ping -c 2 db                 # Auflösung über den Containernamen
docker exec web getent hosts db
docker exec -it web sh -c "curl -I http://db:5432"
```

> Im **Standard-Bridge-Netzwerk** (`bridge`) funktioniert die Namensauflösung **nicht**. Dafür ist ein **benutzerdefiniertes Netzwerk** nötig.

### Netzwerk untersuchen

```bash
docker network inspect mein-netz
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' mein-netz
docker inspect -f '{{json .NetworkSettings.Networks}}' web
```

### Aufräumen

```bash
docker network rm mein-netz              # nur, wenn kein Container mehr verbunden ist
docker network prune                     # alle ungenutzten Netzwerke löschen
```

### Beispiel: Webanwendung mit Datenbank

```bash
docker network create app-netz

docker run -d --name datenbank --network app-netz \
    -e MARIADB_ROOT_PASSWORD=geheim \
    -e MARIADB_DATABASE=appdb \
    mariadb:11

docker run -d --name webapp --network app-netz -p 8086:80 \
    -e DB_HOST=datenbank \
    meine-seite:v1
```

Die Anwendung erreicht die Datenbank über den Hostnamen `datenbank`. Nur `webapp` ist über `-p` nach außen veröffentlicht, die Datenbank bleibt intern.

### Netzwerk-Modi im Vergleich

```bash
docker run -d --network host nginx        # direkt im Host-Netz, Port 80 des Hosts
docker run -d --network none alpine sleep 3600   # komplett isoliert
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Name wird nicht aufgelöst | Container nicht im selben **benutzerdefinierten** Netzwerk |
| `network ... has active endpoints` | Container zuerst stoppen/trennen, dann `docker network rm` |
| `Pool overlaps with other one` | Subnetz kollidiert mit einem bestehenden: anderen Bereich wählen |
| Kein Zugriff von außen | `-p` fehlt, oder Firewall blockiert den Port |
| Kein Internet im Container | DNS/Forwarding: `sysctl net.ipv4.ip_forward`, `/etc/docker/daemon.json` |

---

## Cheat Sheet

| Thema | Wichtigste Befehle |
|---|---|
| Container starten | `docker run -d --name n -p 8080:80 nginx` |
| Container ansehen | `docker ps -a`, `docker logs -f n`, `docker inspect n` |
| Container steuern | `docker start/stop/restart/rm n` |
| Dateien kopieren | `docker cp datei n:/pfad`, `docker cp n:/pfad ./ziel` |
| Image laden | `docker pull nginx:1.27`, `docker images`, `docker rmi` |
| Image aus Container | `docker commit -m "Text" n mein-image:v1` |
| Befehle ausführen | `docker exec -it n bash` |
| Image bauen | `docker build -t name:tag .` |
| Netzwerk | `docker network create/ls/inspect/connect/rm` |
| Aufräumen | `docker system prune`, `docker image prune -a`, `docker network prune` |

### Wichtige Flags für `docker run`

| Flag | Bedeutung |
|---|---|
| `-d` | Im Hintergrund |
| `-it` | Interaktiv mit Terminal |
| `--name` | Containername |
| `-p host:container` | Port veröffentlichen |
| `-v host:container` | Volume/Bind-Mount |
| `-e KEY=wert` | Umgebungsvariable |
| `--network` | Netzwerk wählen |
| `--restart` | Neustart-Policy |
| `--rm` | Nach Beenden löschen |

### Welcher Weg für welchen Zweck?

| Ziel | Werkzeug |
|---|---|
| Eigene Datei kurz testen | `docker cp` |
| Dauerhafte Daten | Volume oder Bind-Mount |
| Reproduzierbares Image | `Dockerfile` + `docker build` |
| Schnappschuss eines Containers | `docker commit` |
| In Container hineinschauen | `docker exec -it` |
| Container sollen sich per Name finden | Eigenes Netzwerk mit `docker network create` |

---

## Fazit

Mit diesen sieben Tagen sind die Docker-Grundlagen abgedeckt: **Container starten** und verwalten (Tag 36), **Dateien austauschen** (Tag 37), **Images beziehen** (Tag 38), **Images erzeugen**, zuerst per `commit` (Tag 39) und professionell per **Dockerfile** (Tag 41), **in Container hineinschauen** mit `exec` (Tag 40) und **Container vernetzen** (Tag 42). Die wichtigsten Grundsätze: Container sind **kurzlebig**, dauerhafte Daten gehören in **Volumes**, Images werden **reproduzierbar per Dockerfile** gebaut, und Container, die miteinander sprechen sollen, gehören in ein **benutzerdefiniertes Netzwerk**.
{% endraw %}
