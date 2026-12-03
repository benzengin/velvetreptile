---
title: "Container-Basics: Docker & Docker Compose"
date: 2026-12-03 10:00:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [docker, docker-compose, containers, dockerfile, devops]
mermaid: true
---

> **TL;DR:** Docker verpackt Anwendungen inklusive aller Abhängigkeiten in isolierte, portable Container – damit verschwindet das klassische *„Auf meinem Rechner läuft’s“*-Problem. Mit **Docker Compose** lassen sich komplette Multi-Container-Setups (z. B. Frontend, Backend und Datenbank) deklarativ über eine einzige YAML-Datei starten und vernetzen.

---

## 1. Docker Architektur & Kernkonzepte

```mermaid
flowchart LR
    DF["Dockerfile<br/>(Bauplan)"] -->|"docker build"| IMG["Docker Image<br/>(Read-Only Template)"]
    IMG -->|"docker run"| CNT["Docker Container<br/>(Laufende Instanz)"]
    IMG <-->|"docker push / pull"| REG["Docker Registry<br/>(z. B. Docker Hub)"]
```

| Begriff | Erklärung | Vergleich aus der Praxis |
| :--- | :--- | :--- |
| **Dockerfile** | Textdatei mit schrittweisen Anweisungen zum Bau eines Images. | Kochrezept |
| **Image** | Unveränderliches, geschichtetes Paket aus Code, Runtime & Libraries. | Eingefrorene Mahlzeit / Klasse (OOP) |
| **Container** | Isolierter, laufender Prozess auf Basis eines Images (mit eigener dünner Schreibschicht). | Servierte Mahlzeit / Instanz (OOP) |
| **Registry** | Speicherort zum Teilen und Versionieren von Images (z. B. Docker Hub, AWS ECR). | App Store / GitHub für Images |

---

## 2. Das Dockerfile (Best Practices)

Ein gutes `Dockerfile` nutzt Layer-Caching optimal aus (selten geänderte Schritte nach oben, häufig geänderten Quellcode nach unten) und hält das Image schlank.

```dockerfile
# 1. Schlankes Basis-Image wählen (Alpine spart viel Speicherplatz)
FROM node:20-alpine

# 2. Arbeitsverzeichnis im Container festlegen
WORKDIR /app

# 3. Erst package.json kopieren -> nutzt Docker Layer-Cache bei npm install!
COPY package*.json ./
RUN npm ci --only=production

# 4. Restlichen Anwendungscode kopieren
COPY . .

# 5. Dokumentieren, auf welchem Port die App lauscht
EXPOSE 3000

# 6. Aus Sicherheitsgründen nicht als root laufen lassen
USER node

# 7. Startbefehl beim Starten des Containers
CMD ["node", "server.js"]
```

### `.dockerignore` nicht vergessen!
Genau wie `.gitignore` verhindert eine `.dockerignore` im selben Verzeichnis, dass unnötige oder sensible Dateien in den Build-Kontext kopiert werden:
```text
node_modules
.git
.env
*.log
```

---

## 3. Wichtigste Docker CLI-Befehle (Cheat-Sheet)

### Images verwalten
```bash
docker images                       # Alle lokal gespeicherten Images auflisten
docker build -t meine-app:1.0 .     # Image aus Dockerfile im aktuellen Ordner bauen
docker pull nginx:alpine            # Image aus Docker Hub herunterladen
docker rmi meine-app:1.0            # Image lokal löschen
```

### Container starten & steuern
```bash
# Container im Hintergrund (-d) starten, Port 8080 (Host) auf 3000 (Container) mappen
docker run -d --name web-app -p 8080:3000 -e NODE_ENV=production meine-app:1.0

docker ps                           # Alle aktuell laufenden Container anzeigen
docker ps -a                        # Alle Container inkl. gestoppter anzeigen
docker stop web-app                 # Container sauber stoppen
docker start web-app                # Gestoppten Container wieder starten
docker rm web-app                   # Gestoppten Container löschen
docker rm -f web-app                # Laufenden Container sofort erzwingen zu löschen
```

### Debugging & Inspektion
```bash
docker logs -f web-app              # Live-Logs eines Containers verfolgen
docker exec -it web-app sh          # Interaktive Shell im laufenden Container öffnen
docker inspect web-app              # Detaillierte Konfiguration (IP, Volumes, Env) als JSON
docker stats                        # Live CPU- & RAM-Verbrauch aller Container
docker system prune -a              # Ungenutzte Container, Netzwerke & Images aufräumen
```

---

## 4. Docker Compose (Multi-Container-Apps)

Sobald eine Anwendung aus mehreren Diensten besteht (z. B. Node.js-Backend + MongoDB/PostgreSQL + Redis), wird `docker run` unübersichtlich. **Docker Compose** definiert alle Services, Netzwerke und Volumes in einer `docker-compose.yml`.

### Beispiel: Node.js API + PostgreSQL (`docker-compose.yml`)
```yaml
services:
  api:
    build: .
    container_name: backend-api
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgres://admin:secret@db:5432/appdb
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    container_name: postgres-db
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

> **Wichtiges Detail:** Innerhalb von Docker Compose erreichen sich Container gegenseitig über ihren **Service-Namen** als Hostname (hier `db` in `postgres://admin:secret@db:5432/appdb`) – **nicht** über `localhost`!

### Docker Compose Cheat-Sheet
```bash
docker compose up -d                # Alle Services bauen (falls nötig) & im Hintergrund starten
docker compose up -d --build        # Images vor dem Start zwingend neu bauen
docker compose ps                   # Status der Compose-Services anzeigen
docker compose logs -f api          # Logs eines bestimmten Services verfolgen
docker compose down                 # Container & Netzwerke stoppen und entfernen
docker compose down -v              # Wie oben, löscht aber AUCH die benannten Volumes (Daten weg!)
```

---

## 5. Typische Stolperfallen & Debugging

* **`localhost` funktioniert im Container nicht für die Datenbank:**
  Innerhalb eines Containers zeigt `localhost` (`127.0.0.1`) immer auf den Container selbst, nicht auf den Host-Rechner oder einen Nachbar-Container. In Compose immer den **Service-Namen** (z. B. `db` oder `mongo`) als Host angeben.
* **Code-Änderungen werden nach `docker compose up` nicht übernommen:**
  Docker nutzt gecachte Image-Layer. Bei Änderungen am Code oder Dockerfile `docker compose up -d --build` ausführen (oder für lokale Entwicklung einen Bind Mount nutzen).
* **Port-Konflikt (`Bind for 0.0.0.0:3000 failed: port is already allocated`):**
  Auf dem Host läuft bereits ein Prozess oder ein alter Container auf Port `3000`. Mit `docker ps` prüfen oder den Host-Port auf der linken Seite ändern (z. B. `"3001:3000"`).
* **Container beendet sich sofort nach `docker run` (`Exited (0)`):**
  Ein Container lebt nur so lange, wie sein Hauptprozess (`CMD`/`ENTRYPOINT`) im Vordergrund läuft. Beendet sich das Start-Skript oder läuft ein Dienst fälschlicherweise als Hintergrund-Daemon, stoppt der Container sofort.

---

**Vorheriger Teil:** *Teil 2 – Git, GitHub & Environment Management*  
**Weiter zu Teil 4:** *Docker vertieft – Volumes, Networking & Registry* (Lektionen 17–20)