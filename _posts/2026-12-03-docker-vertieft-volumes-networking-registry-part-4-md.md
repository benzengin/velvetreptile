---
title: "Docker vertieft: Volumes, Networking, Registry & Zusammenspiel"
date: 2026-12-03 11:05:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [docker, volumes, networking, registry, docker-hub, devops]
mermaid: true
---

> **TL;DR:** Container sind standardmäßig flüchtig (ephemeral) und isoliert. **Docker Volumes** sichern persistente Daten über den Lebenszyklus von Containern hinweg, **Docker Networks** ermöglichen gezielte Kommunikation zwischen Containern, und **Registries** (wie Docker Hub oder AWS ECR) dienen zum Teilen und Versionieren deiner Images.

---

## 1. Zusammenspiel der drei Konzepte

```mermaid
flowchart LR
    DEV["Entwickler / CI"] -->|"docker push / pull"| REG["Docker Registry<br/>(z. B. Docker Hub)"]
    REG --> CNT1["Container A<br/>(App / API)"]
    REG --> CNT2["Container B<br/>(Datenbank)"]
    CNT1 <-->|"Custom Bridge Network<br/>(DNS per Container-Name)"| CNT2
    CNT2 <-->|"Named Volume<br/>(Persistente Daten)"| VOL["Docker Volume<br/>(/var/lib/docker/volumes)"]
```

---

## 2. Docker Volumes & Persistenz

Standardmäßig liegt alles, was in einem Container geschrieben wird, in dessen beschreibbarer Schicht (*writable layer*). Wird der Container gelöscht, sind diese Änderungen weg. Für Datenbanken, Uploads oder Konfigurationen nutzt man **Volumes** oder **Bind Mounts**.

### Volumes vs. Bind Mounts vs. tmpfs

| Typ | Speicherort | Typischer Einsatzfall | Besonderheit |
| :--- | :--- | :--- | :--- |
| **Named Volume** | Von Docker verwaltet (`/var/lib/docker/volumes/...`) | Datenbanken, persistente App-Daten in Prod & Dev | Überlebt `docker rm` und `docker compose down` (ohne `-v`). |
| **Bind Mount** | Beliebiger Pfad auf dem Host-Rechner | Lokale Entwicklung (Live-Code-Reload), Config-Dateien | Direkter Zugriff vom Host; Pfad- und Rechteabhängigkeit. |
| **tmpfs Mount** | Im RAM des Hosts (nicht auf Festplatte) | Temporäre/sensible Daten, die nie auf Disk landen sollen | Verschwindet beim Stoppen des Containers. |

### Volume CLI Cheat-Sheet
```bash
docker volume create app-data           # Benanntes Volume anlegen
docker volume ls                        # Alle Volumes auflisten
docker volume inspect app-data          # Details & Mountpoint anzeigen
docker volume rm app-data               # Ungenutztes Volume löschen
docker volume prune                     # Alle ungenutzten Volumes entfernen

# Named Volume an Container anhängen
docker run -d --name db -v app-data:/var/lib/postgresql/data postgres:16-alpine

# Bind Mount (aktuelles Verzeichnis in Container einhängen)
docker run -d --name dev-app -v "$(pwd)":/app -p 3000:3000 node:20-alpine
```

---

## 3. Docker Networking

Docker-Netzwerke trennen Dienste voneinander und steuern, welche Container miteinander kommunizieren dürfen.

### Wichtige Netzwerk-Treiber
* **`bridge` (Standard):** Standard-Netzwerk für einzelne Container auf demselben Host. *Wichtig:* Im Default-`bridge`-Netzwerk funktioniert **keine automatische Namensauflösung (DNS)** über Containernamen – in einem **benutzerdefinierten Bridge-Netzwerk (`docker network create`)** schon!
* **`host`:** Container teilt sich direkt den Netzwerk-Stack des Hosts (keine Port-Isolation, nur auf Linux verfügbar).
* **`none`:** Komplette Netzwerk-Isolation (nur Loopback-Interface).

### Network CLI Cheat-Sheet
```bash
docker network create backend-net       # Eigenes Bridge-Netzwerk erstellen
docker network ls                       # Netzwerke auflisten
docker network inspect backend-net      # Verbundene Container & IPs anzeigen
docker network connect backend-net api  # Laufenden Container mit Netzwerk verbinden
docker network disconnect backend-net api
docker network prune                    # Ungenutzte Netzwerke aufräumen
```

---

## 4. Docker Registry (Images teilen & versionieren)

Eine **Registry** speichert Docker-Images zentral (z. B. **Docker Hub**, **GitHub Container Registry (GHCR)** oder **AWS ECR**). Damit Images sauber zugeordnet werden können, nutzt man das Tagging-Schema:

`<registry-url>/<namespace-oder-user>/<image-name>:<tag>`  
*(Beispiel Docker Hub: `deinuser/meine-api:1.0.0`)*

### Registry Workflow Cheat-Sheet
```bash
docker login                            # Bei Docker Hub anmelden (bzw. Registry-URL angeben)

# Image lokal bauen und direkt passend taggen
docker build -t deinuser/meine-api:1.0.0 -t deinuser/meine-api:latest .

# Image in Registry hochladen
docker push deinuser/meine-api:1.0.0
docker push deinuser/meine-api:latest

# Image auf anderem Server/Host herunterladen
docker pull deinuser/meine-api:1.0.0

docker logout                           # Von Registry abmelden
```

---

## 5. Zusammenspiel in der Praxis (Komplett-Szenario)

So greifen Netzwerk, Volume und Image aus einer Registry zusammen, wenn du ein eigenes Netzwerk und ein persistentes Volume manuell anlegst:

```bash
# 1. Gemeinsames Netzwerk und persistentes Volume anlegen
docker network create app-net
docker volume create db-data

# 2. Datenbank im Netzwerk mit persistentem Volume starten
docker run -d --name db \
  --network app-net \
  -v db-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=geheim \
  -e MYSQL_DATABASE=shop \
  mysql:8.0

# 3. Eigene App aus der Registry ziehen und mit der DB verbinden
docker pull deinuser/shop-api:1.0.0
docker run -d --name api \
  --network app-net \
  -p 8080:3000 \
  -e DB_HOST=db \
  -e DB_NAME=shop \
  deinuser/shop-api:1.0.0
```

---

## 6. Typische Stolperfallen & Debugging

* **Containernamen lassen sich nicht anpingen (`ping: bad address 'db'`):**
  Beide Container laufen vermutlich im Standard-`bridge`-Netzwerk statt in einem eigenen `docker network create ...`-Netzwerk. Lösung: Eigenes Netzwerk erstellen und beide Container damit verbinden.
* **`denied: requested access to the resource is denied` beim `docker push`:**
  Entweder nicht eingeloggt (`docker login` fehlt) oder der Image-Name beginnt nicht mit deinem Registry-Benutzernamen / Namespace (z. B. `meine-api:1.0` statt `deinuser/meine-api:1.0`).
* **Daten in der Datenbank sind nach Neustart weg:**
  Es wurde kein Volume gemountet oder der Container wurde mit `docker compose down -v` gestoppt. Immer benannte Volumes für Datenbanken nutzen und auf `-v` achten.

---

**Vorheriger Teil:** *Teil 3 – Container-Basics: Docker & Docker Compose*  
**Weiter zu Teil 5:** *CI/CD & Automatisierung – CI, GitHub Actions, AWS EC2 & CD* (Lektionen 11–14)