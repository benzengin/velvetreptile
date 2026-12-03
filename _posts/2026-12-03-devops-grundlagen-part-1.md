---
title: "DevOps Grundlagen: Lifecycle, Linux & Shell Scripting"
date: 2026-12-03 09:00:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [devops, linux, bash, shell-scripting, lifecycle]
mermaid: true
---

> **TL;DR:** DevOps verbindet Softwareentwicklung (Dev) und IT-Betrieb (Ops) durch Automatisierung, kontinuierliche Integration und schnelles Feedback. Das technische Fundament dafür bilden fast immer Linux-Server und Shell-Skripte zur Automatisierung wiederkehrender Aufgaben.

---

## 1. Der DevOps Lifecycle

Der DevOps-Lifecycle wird oft als liegende Acht (Infinity Loop) dargestellt, da Entwicklung und Betrieb nahtlos ineinander übergehen und sich kontinuierlich wiederholen:

```mermaid
flowchart LR
    Plan --> Code --> Build --> Test --> Release --> Deploy --> Operate --> Monitor --> Plan
```

| Phase | Fokus | Typische Tools |
| :--- | :--- | :--- |
| **Plan** | Anforderungen, Backlog, Sprint-Planung | Jira, Trello, GitHub Issues |
| **Code** | Quellcode schreiben & versionieren | Git, GitHub, VS Code |
| **Build** | Code kompilieren, Artefakte/Images bauen | Maven, npm, Docker |
| **Test** | Automatisierte Unit-, Integrations- & Linting-Tests | Jest, PyTest, ESLint |
| **Release** | Versionierung & Freigabe für Deployment | GitHub Releases, Nexus |
| **Deploy** | Ausrollen auf Staging/Produktion | GitHub Actions, Jenkins, Kubernetes |
| **Operate** | Infrastruktur verwalten & skalieren | AWS, Docker, Kubernetes |
| **Monitor** | Logs, Metriken & Verfügbarkeit überwachen | Prometheus, Grafana, CloudWatch |

---

## 2. Linux in DevOps (Cheat-Sheet)

Da der Großteil aller Cloud-Server und Container auf Linux läuft, sind sichere CLI-Kenntnisse Pflicht.

### Navigation & Dateiverwaltung
```bash
pwd                     # Aktuelles Verzeichnis anzeigen
ls -la                  # Alle Dateien inkl. versteckter Dateien & Berechtigungen auflisten
cd /var/log             # Ins Verzeichnis wechseln
mkdir -p app/config     # Verschachtelte Verzeichnisse erstellen
cp -r src/ backup/      # Verzeichnis rekursiv kopieren
mv alt.txt neu.txt      # Datei umbenennen oder verschieben
rm -rf temp/            # Verzeichnis inkl. Inhalt unwiderruflich löschen (Vorsicht!)
```

### Dateien inspizieren & durchsuchen
```bash
cat config.yaml         # Gesamten Dateiinhalt ausgeben
less app.log            # Große Dateien seitenweise lesen (Beenden mit 'q')
tail -f app.log         # Log-Datei live verfolgen (wichtig fürs Debugging)
grep -rn "ERROR" ./logs # Rekursiv nach "ERROR" inkl. Zeilennummer suchen
```

### Rechte & Prozesse
```bash
chmod +x deploy.sh      # Datei ausführbar machen
chmod 600 id_rsa        # Nur Eigentümer darf lesen/schreiben (Pflicht für SSH-Keys!)
chown user:group file   # Besitzer und Gruppe ändern
ps aux | grep node      # Laufende Prozesse nach "node" filtern
kill -9 <PID>           # Prozess sofort beenden
df -h                   # Freien Speicherplatz auf Festplatten prüfen
free -m                 # RAM-Auslastung in MB prüfen
```

---

## 3. Shell Scripting Basics (Bash)

Shell-Skripte automatisieren manuelle Befehlsketten (z. B. Backups, Server-Setup, Deployments).

### Grundgerüst eines Skripts
Jedes Bash-Skript beginnt mit dem **Shebang** (`#!/bin/bash`), damit das System weiß, welcher Interpreter genutzt werden soll.

```bash
#!/bin/bash
set -e  # Skript sofort abbrechen, wenn ein Befehl fehlschlägt (Best Practice!)

# Variablen (keine Leerzeichen um das '='!)
APP_NAME="devops-demo"
DEPLOY_DIR="/var/www/$APP_NAME"

echo "Starte Deployment für $APP_NAME..."

# Bedingung prüfen: Existiert das Verzeichnis?
if [ -d "$DEPLOY_DIR" ]; then
    echo "Verzeichnis existiert bereits."
else
    echo "Erstelle Verzeichnis $DEPLOY_DIR..."
    mkdir -p "$DEPLOY_DIR"
fi

# Schleife über eine Liste
SERVICES=("nginx" "docker" "ssh")
for service in "${SERVICES[@]}"; do
    echo "Prüfe Status von: $service"
done
```

### Wichtige Test-Operatoren für `if`-Bedingungen
* `[ -f "datei.txt" ]` – Wahr, wenn die Datei existiert
* `[ -d "/pfad" ]` – Wahr, wenn das Verzeichnis existiert
* `[ -z "$VAR" ]` – Wahr, wenn die Variable leer ist
* `[ "$A" == "$B" ]` – Wahr, wenn beide Strings identisch sind
* `[ $NUM -gt 10 ]` – Wahr, wenn Zahl größer als 10 ist (`-lt` = kleiner, `-eq` = gleich)

---

## 4. Lokales Setup & Projekt-Übersicht

Für den Einstieg in die Praxisprojekte des Kurses sollten folgende Basis-Werkzeuge lokal eingerichtet sein:
* **Terminal / Shell:** Linux-Terminal, macOS Terminal oder unter Windows **WSL2 (Windows Subsystem for Linux)** / Git Bash.
* **Editor:** VS Code (empfohlene Extensions: *Docker*, *YAML*, *GitLens*, *ShellCheck*).
* **Versionskontrolle:** Git lokal installiert + GitHub-Account.

### Typische Projektstruktur (Referenz)
```text
projekt-root/
├── src/                # Anwendungscode (z. B. Node.js / MERN)
├── scripts/            # Automatisierungs- & Deployment-Skripte (.sh)
├── .github/workflows/  # CI/CD-Pipelines (GitHub Actions)
├── Dockerfile          # Bauplan für den Container
├── docker-compose.yml  # Orchestrierung mehrerer Container
└── README.md           # Projektdokumentation
```

---

## 5. Typische Stolperfallen & Debugging

* **`Permission denied` beim Ausführen eines Skripts:**
  Vergessen, die Ausführungsrechte zu setzen. Lösung: `chmod +x script.sh` und Aufruf via `./script.sh`.
* **Windows-Zeilenumbrüche (`\r\n`) brechen Bash-Skripte:**
  Wenn ein Skript unter Windows geschrieben und auf Linux ausgeführt wird, erscheint oft `bad interpreter: No such file or directory`. Lösung: In VS Code unten rechts von `CRLF` auf `LF` umstellen oder `dos2unix script.sh` ausführen.
* **Skript läuft trotz Fehler einfach weiter:**
  Ohne `set -e` am Anfang eines Skripts ignoriert Bash fehlgeschlagene Befehle und führt den Rest trotzdem aus – im schlimmsten Fall auf einem leeren/falschen Verzeichnis.

---

**Weiter zu Teil 2:** *Git, GitHub & Environment Management*