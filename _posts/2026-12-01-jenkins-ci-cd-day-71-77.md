---
title: "Jenkins CI/CD – Tag 71 bis 77: Package-Job, Parameter, Zeitpläne, DB-Backup, Agents, Projektsicherheit, Deploy-Pipeline"
date: 2026-12-01
tags: [jenkins, ci-cd, pipeline, parameterized-builds, cron, backup, agents, security, devops]
---

# Jenkins CI/CD – Tag 71 bis 77

Dieser Artikel fasst den Kursabschnitt **Jenkins CI/CD** zusammen und dient als Nachschlagewerk. Er baut auf **Kubernetes Deep Dive (Tag 64–70)** auf. Dort wurden Jenkins installiert, Plugins eingerichtet und Benutzerrechte konfiguriert.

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
10. Tag 64–70: Kubernetes Deep Dive
11. **Tag 71–77: Jenkins CI/CD (dieser Artikel)**

> **Hinweis:** Hostnamen, Benutzer, Pfade und Job-Namen sind Beispiele. Passwörter gehören immer in den **Credentials-Store** von Jenkins, nie in Job-Skripte oder Git.

## Inhaltsverzeichnis

1. [Tag 71 – Jenkins-Job für Paketinstallation](#tag-71--jenkins-job-für-paketinstallation)
2. [Tag 72 – Parametrisierte Builds](#tag-72--parametrisierte-builds)
3. [Tag 73 – Zeitgesteuerte Jobs](#tag-73--zeitgesteuerte-jobs)
4. [Tag 74 – Datenbank-Backup-Job](#tag-74--datenbank-backup-job)
5. [Tag 75 – Jenkins-Agents (Slave Nodes)](#tag-75--jenkins-agents-slave-nodes)
6. [Tag 76 – Projektsicherheit](#tag-76--projektsicherheit)
7. [Tag 77 – Deploy-Pipeline](#tag-77--deploy-pipeline)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 71 – Jenkins-Job für Paketinstallation

Ein Jenkins-Job kann Pakete auf dem Jenkins-Server oder auf einem **Zielserver** installieren. Das ist der klassische Einstieg in Automatisierung mit einem **Freestyle-Job**.

### Variante A: Installation auf dem Jenkins-Server selbst

Der Benutzer `jenkins` braucht dafür `sudo`-Rechte **ohne Passwortabfrage**, aber **nur für die nötigen Befehle**:

```bash
sudo visudo -f /etc/sudoers.d/jenkins
```

```text
jenkins ALL=(ALL) NOPASSWD: /usr/bin/dnf install -y *, /usr/bin/apt-get install -y *
```

> Nicht pauschal `NOPASSWD: ALL` vergeben. Jeder Job könnte sonst beliebige Root-Befehle ausführen.

Test:

```bash
sudo -u jenkins sudo -n dnf install -y httpd
```

### Job anlegen

1. **New Item** → Name `install-httpd` → **Freestyle project**
2. **Build Steps → Execute shell**:

```bash
#!/bin/bash
set -e
if rpm -q httpd >/dev/null 2>&1; then
    echo "httpd ist bereits installiert"
else
    sudo dnf install -y httpd
fi
sudo systemctl enable --now httpd
systemctl is-active httpd
```

3. **Save** → **Build Now** → **Console Output** prüfen (`Finished: SUCCESS`)

### Variante B: Installation auf einem Remote-Server (SSH)

**1. SSH-Schlüssel für den Benutzer `jenkins`** erzeugen und auf den Zielserver kopieren:

```bash
sudo -u jenkins ssh-keygen -t ed25519 -f /var/lib/jenkins/.ssh/id_ed25519 -N ""
sudo -u jenkins ssh-copy-id deploy@app-server
sudo -u jenkins ssh deploy@app-server hostname        # Test
```

**2. Besser: Schlüssel im Credentials-Store** ablegen (*Manage Jenkins → Credentials → Add Credentials → SSH Username with private key*) und per Plugin **SSH Agent** nutzen:

```bash
# Build Step: Execute shell, Build Environment: "SSH Agent" mit gewählter Credential
ssh -o StrictHostKeyChecking=accept-new deploy@app-server \
    "sudo dnf install -y httpd && sudo systemctl enable --now httpd"
```

**3. Alternative: Plugin „Publish Over SSH"**: Server unter *Manage Jenkins → System* hinterlegen, im Job *Send files or execute commands over SSH* nutzen.

### Als Pipeline

```groovy
pipeline {
    agent any
    stages {
        stage('Install Package') {
            steps {
                sh '''
                    set -e
                    rpm -q httpd || sudo dnf install -y httpd
                    sudo systemctl enable --now httpd
                '''
            }
        }
        stage('Verify') {
            steps { sh 'systemctl is-active httpd && curl -sI http://localhost | head -1' }
        }
    }
}
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `sudo: a terminal is required` / `a password is required` | `NOPASSWD`-Regel fehlt oder passt nicht zum Befehl |
| `Permission denied (publickey)` | Schlüssel nicht auf dem Zielserver, falscher Benutzer |
| `Host key verification failed` | Host einmal verbinden oder `StrictHostKeyChecking=accept-new` |
| Job-Status `FAILURE` trotz „Erfolg" | Letzter Befehl liefert Exit-Code ≠ 0; mit `set -e` und Exit-Codes arbeiten |
| `dnf: command not found` | Falscher Paketmanager für die Distribution |
| Job hängt | Befehl wartet auf Eingabe: `-y` verwenden |

---

## Tag 72 – Parametrisierte Builds

Mit **Parametern** lässt sich ein Job bei jedem Start anpassen. Dadurch genügt **ein** Job für viele Fälle, z. B. verschiedene Pakete, Umgebungen oder Versionen.

### Parameter aktivieren (Freestyle)

Job → **Configure** → **This project is parameterized** → **Add Parameter**.

| Typ | Verwendung |
|---|---|
| **String Parameter** | Freitext (Paketname, Version) |
| **Choice Parameter** | Auswahlliste (`dev`, `staging`, `prod`) |
| **Boolean Parameter** | Ja/Nein-Schalter |
| **Text Parameter** | Mehrzeiliger Text |
| **Password Parameter** | Geheimer Wert (maskiert) |
| **File Parameter** | Datei beim Start hochladen |
| **Run Parameter** | Auswahl eines Builds eines anderen Jobs |
| **Credentials Parameter** | Auswahl vorhandener Zugangsdaten |

### Parameter im Shell-Schritt nutzen

Parameter stehen als **Umgebungsvariablen** zur Verfügung:

```bash
echo "Umgebung: $ENVIRONMENT"
echo "Paket:    $PACKAGE_NAME"

if [ "$RESTART_SERVICE" = "true" ]; then
    sudo systemctl restart "$PACKAGE_NAME"
fi

sudo dnf install -y "$PACKAGE_NAME"
```

Parameter **immer in Anführungszeichen** setzen, damit Leerzeichen und Sonderzeichen nichts kaputt machen.

### Beispiel: Paket-Installations-Job mit Parametern

| Parameter | Typ | Standard |
|---|---|---|
| `PACKAGE_NAME` | String | `httpd` |
| `ENVIRONMENT` | Choice | `dev`, `staging`, `prod` |
| `ENABLE_SERVICE` | Boolean | `true` |

### In der Pipeline

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'PACKAGE_NAME', defaultValue: 'httpd', description: 'Zu installierendes Paket')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Zielumgebung')
        booleanParam(name: 'ENABLE_SERVICE', defaultValue: true, description: 'Dienst aktivieren')
        password(name: 'API_TOKEN', defaultValue: '', description: 'Token (optional)')
    }
    stages {
        stage('Install') {
            steps {
                echo "Installiere ${params.PACKAGE_NAME} in ${params.ENVIRONMENT}"
                sh "sudo dnf install -y '${params.PACKAGE_NAME}'"
            }
        }
        stage('Enable') {
            when { expression { params.ENABLE_SERVICE } }
            steps { sh "sudo systemctl enable --now '${params.PACKAGE_NAME}'" }
        }
    }
}
```

> Beim **ersten Lauf** einer Pipeline mit `parameters {}` zeigt Jenkins noch **kein** Formular. Die Parameter werden erst nach diesem Lauf registriert. Danach erscheint **Build with Parameters**.

### Job per URL oder API starten

```bash
# Ohne Parameter
curl -X POST http://jenkins:8080/job/install-package/build --user admin:API_TOKEN

# Mit Parametern
curl -X POST "http://jenkins:8080/job/install-package/buildWithParameters?PACKAGE_NAME=nginx&ENVIRONMENT=dev" \
    --user admin:API_TOKEN
```

API-Token: Benutzer → **Security** → **API Token**. Bei aktiviertem CSRF-Schutz wird mit API-Token authentifiziert, das genügt.

### Sicherheit bei Parametern

- Parameter-Werte **validieren**: bei Freitext droht **Command Injection**, wenn sie ungeprüft in Shell-Befehle gelangen
- Statt Freitext möglichst **Choice** verwenden
- Geheimnisse als **Password-** oder **Credentials-Parameter** statt String
- Parameter nicht in `echo` ausgeben

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Variable ist leer | Parametername falsch geschrieben (Groß-/Kleinschreibung) |
| Nur „Build Now", kein Formular | Job nicht als parametrisiert markiert, bzw. Pipeline noch nicht einmal gelaufen |
| Wert mit Leerzeichen bricht Befehl | Anführungszeichen setzen: `"$PARAM"` |
| Boolean-Vergleich scheitert | In Shell ist der Wert der **String** `"true"`/`"false"` |
| `buildWithParameters` liefert 403 | Fehlende Rechte oder falsches API-Token |

---

## Tag 73 – Zeitgesteuerte Jobs

Jenkins kann Jobs **periodisch** starten (wie Cron) oder regelmäßig den Quellcode auf Änderungen **prüfen**.

### Build periodically

Job → **Configure** → **Build Triggers** → **Build periodically** → Zeitplan eintragen.

### Syntax

Fünf Felder, wie bei Cron, mit zusätzlichem **`H`** (Hash):

```text
MINUTE  STUNDE  TAG  MONAT  WOCHENTAG
0-59    0-23    1-31 1-12   0-7 (0 und 7 = Sonntag)
```

| Ausdruck | Bedeutung |
|---|---|
| `* * * * *` | Jede Minute |
| `*/15 * * * *` | Alle 15 Minuten |
| `H/15 * * * *` | Alle 15 Minuten, Startminute per Hash verteilt |
| `H * * * *` | Einmal pro Stunde, zu einer zufällig festen Minute |
| `0 2 * * *` | Täglich um 02:00 Uhr genau |
| `H 2 * * *` | Täglich zwischen 02:00 und 02:59 Uhr |
| `H 9-17/2 * * 1-5` | Montag bis Freitag, alle 2 Stunden zwischen 9 und 17 Uhr |
| `H 0 1 * *` | Monatlich am 1. nach Mitternacht |
| `@daily`, `@hourly`, `@weekly`, `@monthly` | Kurzformen (zufällig verteilt) |

**Warum `H`?** Mit `0 2 * * *` starten viele Jobs gleichzeitig und belasten den Server. `H` verteilt die Startzeit anhand des Job-Namens gleichmäßig. Beim Speichern zeigt Jenkins an, wann der Job zuletzt und als Nächstes laufen würde.

### Poll SCM

Prüft regelmäßig, ob es **neue Commits** gibt, und baut **nur dann**:

```text
H/5 * * * *        # alle 5 Minuten nach Änderungen suchen
```

| | Build periodically | Poll SCM |
|---|---|---|
| Löst aus | **Immer** zur angegebenen Zeit | Nur bei **Änderungen** im Repository |
| Einsatz | Backups, Berichte, Aufräumen | Einfache CI ohne Webhook |

> **Besser als Polling:** ein **Webhook** (GitHub/GitLab/Gitea ruft Jenkins bei Push auf). Das ist schneller und spart Last. Trigger: **GitHub hook trigger for GITScm polling** bzw. **Generic Webhook Trigger**.

### In der Pipeline

```groovy
pipeline {
    agent any
    triggers {
        cron('H 2 * * *')                 // täglich nachts
        // pollSCM('H/5 * * * *')         // oder nach Änderungen suchen
    }
    stages {
        stage('Job') {
            steps { sh 'date; echo "Zeitgesteuerter Lauf"' }
        }
    }
}
```

Für Zeitzonen im Zeitplan:

```text
TZ=Europe/Berlin
H 2 * * *
```

### Beispiel: Logdatei periodisch auswerten

```bash
#!/bin/bash
echo "Lauf: $(date '+%F %T')"
tail -n 20 /var/log/httpd/access_log | grep -c " 200 " || true
```

### Weitere Trigger

| Trigger | Wirkung |
|---|---|
| **Build after other projects are built** | Startet nach einem anderen Job |
| **Trigger builds remotely** | Start per URL mit Token |
| **GitHub hook trigger** | Start bei Push |
| **Schedule per Pipeline** (`triggers {}`) | Zeitplan als Code |

### Prüfen und Fehlersuche

```bash
# Jenkins-Zeitzone/Servertime
timedatectl
date
```

- **Build History** zeigt automatisch gestartete Builds (*Started by timer*)
- **Polling Log** (Job → *Git Polling Log*) zeigt Ergebnis der SCM-Abfrage
- Systemlog: *Manage Jenkins → System Log*

| Problem | Ursache / Lösung |
|---|---|
| Job läuft nicht zur erwarteten Zeit | `H` verschiebt die Startzeit, Zeitzone des Servers (UTC?) prüfen |
| Syntaxwarnung beim Speichern | Falsche Feldanzahl oder Werte |
| Poll SCM baut nie | Keine neuen Commits, falscher Branch, fehlende Zugangsdaten |
| Mehrere Jobs gleichzeitig | Auf `H` umstellen |
| Job startet nach Neustart nicht | Jenkins muss laufen. Zeitplan wird neu geladen, verpasste Läufe werden nicht nachgeholt |

---

## Tag 74 – Datenbank-Backup-Job

Ein Jenkins-Job kann **regelmäßig Datenbank-Backups** erstellen und auf einen **Backup-Server** kopieren. Das kombiniert Zeitplan (Tag 73), Credentials und SSH.

### Ablauf

```text
Zeitplan (täglich) -> mysqldump auf DB-Server -> Komprimieren -> Kopie auf Backup-Server -> Alte Backups löschen
```

### 1. Zugangsdaten im Credentials-Store

*Manage Jenkins → Credentials → Add Credentials*:

- **Username with password** (ID: `db-backup`) für die Datenbank
- **SSH Username with private key** (ID: `backup-ssh`) für den Backup-Server

Eigenen Datenbank-Benutzer mit **minimalen Rechten** anlegen:

```sql
CREATE USER 'backup'@'%' IDENTIFIED BY 'BackupPasswort123';
GRANT SELECT, SHOW VIEW, LOCK TABLES, TRIGGER, EVENT, PROCESS ON *.* TO 'backup'@'%';
FLUSH PRIVILEGES;
```

### 2. Freestyle-Job

- **Build Environment → Use secret text(s) or file(s)** → Username/Password (separated) → Variablen `DB_USER`, `DB_PASS`
- **Build Triggers → Build periodically**: `H 1 * * *`
- **Execute shell**:

```bash
#!/bin/bash
set -euo pipefail

DB_HOST="db-server"
DB_NAME="appdb"
BACKUP_DIR="/var/backups/db"
BACKUP_HOST="backup@backup-server"
STAMP=$(date +%F_%H-%M)
FILE="${DB_NAME}_${STAMP}.sql.gz"

mkdir -p "$BACKUP_DIR"

# Passwort nicht auf der Kommandozeile übergeben
export MYSQL_PWD="$DB_PASS"
mysqldump -h "$DB_HOST" -u "$DB_USER" --single-transaction --routines --triggers "$DB_NAME" \
    | gzip > "$BACKUP_DIR/$FILE"
unset MYSQL_PWD

# Prüfen, dass die Datei nicht leer ist
test -s "$BACKUP_DIR/$FILE"

# Auf Backup-Server kopieren
scp "$BACKUP_DIR/$FILE" "$BACKUP_HOST:/backups/db/"

# Lokale Kopien älter als 7 Tage löschen
find "$BACKUP_DIR" -name "${DB_NAME}_*.sql.gz" -mtime +7 -delete

echo "Backup erfolgreich: $FILE"
```

`set -euo pipefail` sorgt dafür, dass ein fehlgeschlagener `mysqldump` den Job als **FAILURE** markiert und nicht stillschweigend eine leere Datei erzeugt.

### 3. Als Pipeline

```groovy
pipeline {
    agent { label 'db-backup' }
    triggers { cron('H 1 * * *') }
    environment {
        DB_HOST = 'db-server'
        DB_NAME = 'appdb'
        STAMP   = sh(script: "date +%F_%H-%M", returnStdout: true).trim()
    }
    stages {
        stage('Dump') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'db-backup',
                                 usernameVariable: 'DB_USER', passwordVariable: 'MYSQL_PWD')]) {
                    sh '''
                        mkdir -p backups
                        mysqldump -h "$DB_HOST" -u "$DB_USER" --single-transaction "$DB_NAME" \
                            | gzip > "backups/${DB_NAME}_${STAMP}.sql.gz"
                        test -s "backups/${DB_NAME}_${STAMP}.sql.gz"
                    '''
                }
            }
        }
        stage('Upload') {
            steps {
                sshagent(credentials: ['backup-ssh']) {
                    sh 'scp backups/*.sql.gz backup@backup-server:/backups/db/'
                }
            }
        }
        stage('Cleanup') {
            steps { sh 'find backups -name "*.sql.gz" -mtime +7 -delete' }
        }
    }
    post {
        success { echo 'Backup abgeschlossen' }
        failure { echo 'Backup FEHLGESCHLAGEN' }   // hier E-Mail/Slack-Benachrichtigung
    }
}
```

### Andere Datenbanken

```bash
# PostgreSQL
PGPASSWORD="$DB_PASS" pg_dump -h db-server -U "$DB_USER" appdb | gzip > backup.sql.gz
# MongoDB
mongodump --uri="mongodb://$DB_USER:$DB_PASS@db-server/appdb" --archive=backup.archive --gzip
```

### Restore testen

Ein Backup ist erst gültig, wenn eine **Wiederherstellung funktioniert**:

```bash
gunzip -c appdb_2026-12-01_01-00.sql.gz | mysql -u root -p appdb_test
```

### Best Practices

- **Zugangsdaten nur über Credentials**, nie im Skript
- Backup-Benutzer mit **Leserechten**
- Backups **an anderen Ort** kopieren (anderer Server, Objektspeicher)
- **Aufbewahrungsfrist** definieren und alte Backups löschen
- **Erfolg prüfen** (Dateigröße, Exit-Code) und bei Fehlern **benachrichtigen**
- Regelmäßig **Restore testen**
- Alte Builds mit **Discard old builds** begrenzen
- Backup-Dateien ggf. **verschlüsseln** (`gpg`, `openssl`)

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `mysqldump: command not found` | Client-Paket auf dem ausführenden Node fehlt (`mariadb`/`mysql`-Client) |
| `Access denied` | Benutzer, Passwort oder Host-Berechtigung falsch |
| Datei leer (0 Byte) | Fehler in der Pipe: `set -o pipefail`, `test -s` |
| `Permission denied (publickey)` beim `scp` | SSH-Credential/Zielbenutzer prüfen |
| Passwort im Konsolenlog sichtbar | Nicht mit `echo` ausgeben, `withCredentials` maskiert Werte nur bei genauer Übereinstimmung |
| Job läuft nicht automatisch | Trigger prüfen (Tag 73), Jenkins-Zeitzone |
| Festplatte läuft voll | Aufbewahrung/`find ... -delete`, *Discard old builds* |

---

## Tag 75 – Jenkins-Agents (Slave Nodes)

Der Jenkins-**Controller** sollte Builds nicht selbst ausführen. **Agents** (früher *Slave Nodes*) sind weitere Rechner, auf denen Builds laufen. Das bringt **Skalierung, Isolation und unterschiedliche Umgebungen** (Linux, Windows, bestimmte Tools).

> **Hinweis:** Der Begriff „Slave" ist veraltet. Jenkins nennt sie heute **Nodes** bzw. **Agents**. In Kursunterlagen findet man beide Begriffe.

```text
Controller (Jenkins-Server) --verbindet--> Agent 1 (Linux, label: linux)
                            --verbindet--> Agent 2 (Docker, label: docker)
```

### Voraussetzungen auf dem Agent

- **Java** (gleiche Hauptversion wie der Controller empfohlen)
- Benutzer (z. B. `jenkins`) mit Home-/Arbeitsverzeichnis
- Netzwerkzugriff vom Controller (SSH-Port 22) oder zum Controller (Inbound)
- Tools, die die Jobs brauchen (git, docker, mysql-Client ...)

```bash
# Auf dem Agent
sudo dnf install -y java-17-openjdk git
sudo useradd -m -s /bin/bash jenkins
sudo mkdir -p /opt/jenkins-agent && sudo chown jenkins:jenkins /opt/jenkins-agent
```

### SSH-Zugang für den Controller

```bash
# Auf dem Controller: Schlüssel erzeugen und auf den Agent kopieren
sudo -u jenkins ssh-keygen -t ed25519 -f /var/lib/jenkins/.ssh/id_ed25519 -N ""
sudo -u jenkins ssh-copy-id jenkins@agent01
sudo -u jenkins ssh jenkins@agent01 "java -version"
```

In Jenkins als **SSH Username with private key** unter *Credentials* hinterlegen (Schlüssel und Benutzer `jenkins`).

### Node anlegen (Weboberfläche)

*Manage Jenkins → Nodes → New Node*:

| Feld | Beispielwert | Bedeutung |
|---|---|---|
| **Node name** | `agent01` | Eindeutiger Name |
| **Type** | Permanent Agent | Dauerhafter Rechner |
| **Number of executors** | `2` | Parallele Builds (grob = CPU-Kerne) |
| **Remote root directory** | `/opt/jenkins-agent` | Arbeitsverzeichnis auf dem Agent |
| **Labels** | `linux docker` | Kennzeichnung für die Job-Zuordnung |
| **Usage** | Only build jobs with label expressions matching this node | Nur passende Jobs |
| **Launch method** | Launch agents via SSH | Controller baut die Verbindung auf |
| **Host** | `agent01` oder IP | Zielhost |
| **Credentials** | SSH-Credential | Zugangsdaten |
| **Host Key Verification Strategy** | Known hosts file / Manually trusted | Schutz vor Man-in-the-Middle |

Danach **Save**. Der Status zeigt *In sync*, wenn die Verbindung steht. Details und Fehler: Node → **Log**.

### Alternative: Inbound-Agent (Agent verbindet sich zum Controller)

Sinnvoll hinter Firewalls oder bei Windows-Hosts.

1. Node anlegen mit **Launch method: Launch agent by connecting it to the controller**
2. Auf der Node-Seite stehen Befehl und **Secret**:

```bash
curl -sO http://jenkins:8080/jnlpJars/agent.jar
java -jar agent.jar -url http://jenkins:8080/ -secret <SECRET> -name agent01 -webSocket -workDir /opt/jenkins-agent
```

Als Dienst per systemd betreiben:

```ini
[Unit]
Description=Jenkins Agent
After=network-online.target

[Service]
User=jenkins
WorkingDirectory=/opt/jenkins-agent
ExecStart=/usr/bin/java -jar /opt/jenkins-agent/agent.jar -url http://jenkins:8080/ -secret <SECRET> -name agent01 -webSocket -workDir /opt/jenkins-agent
Restart=always

[Install]
WantedBy=multi-user.target
```

### Jobs einem Agent zuweisen

**Freestyle:** Job → **Configure → General → Restrict where this project can be run** → Label eintragen (z. B. `linux && docker`).

**Pipeline:**

```groovy
pipeline {
    agent { label 'linux && docker' }
    stages {
        stage('Info') {
            steps { sh 'hostname; whoami; pwd' }
        }
    }
}
```

```groovy
pipeline {
    agent none
    stages {
        stage('Build')  { agent { label 'linux' }   steps { sh 'make build' } }
        stage('Deploy') { agent { label 'deploy' }  steps { sh './deploy.sh' } }
    }
}
```

Im Konsolenlog steht `Running on agent01 in /opt/jenkins-agent/workspace/...`.

### Verwaltung

| Aktion | Wo |
|---|---|
| Node ansehen/trennen | *Manage Jenkins → Nodes* |
| Vorübergehend offline nehmen | Node → **Mark this node temporarily offline** |
| Executor-Auslastung | Startseite → *Build Executor Status* |
| Built-In Node entlasten | *Built-In Node → Configure*: Executors auf `0` |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Node „offline", `Connection refused` | SSH-Dienst/Firewall auf dem Agent, falsche Host/Port |
| `Permission denied (publickey)` | Schlüssel/Benutzer in Credential falsch |
| `Host key verification failed` | Strategie anpassen oder Host in `known_hosts` eintragen |
| `java: command not found` | Java auf dem Agent installieren |
| `Remote root directory` nicht beschreibbar | Besitzer des Verzeichnisses auf `jenkins` setzen |
| Job bleibt in der Warteschlange | Kein Node mit passendem Label frei: Label und Usage-Einstellung prüfen |
| Inbound-Agent trennt sich | Secret falsch, Netzwerk/WebSocket, Dienst nicht dauerhaft gestartet |
| Tool im Job fehlt | Auf dem Agent installieren (git, docker, mysql ...) |

---

## Tag 76 – Projektsicherheit

Neben der globalen Sicherheit (Tag 70) lassen sich Rechte **pro Projekt** festlegen: Wer darf welchen Job sehen, bauen oder ändern?

### Projektbezogene Matrix-Rechte

1. **Manage Jenkins → Security → Authorization → Project-based Matrix Authorization Strategy** wählen
2. Globale Rechte setzen (Admin mit **Administer**; normale Benutzer nur **Overall/Read**)
3. Im Job: **Configure → General → Enable project-based security**
4. **Add user or group** und Rechte für diesen Job anhaken: **Read**, **Build**, **Configure**, **Cancel**, **Workspace**, **Delete**

| Benutzer | Globale Rechte | Rechte im Job `deploy-prod` |
|---|---|---|
| `admin` | Administer | alle |
| `alice` (Developer) | Overall/Read | Job: Read, Build, Cancel, Workspace |
| `bob` (Tester) | Overall/Read | Job: Read |
| `anonymous` | – | – |

Die Matrix prüft die **Summe** aus globalen und projektbezogenen Rechten. **Inherit permissions from parent ACL** bestimmt, ob globale Rechte zusätzlich gelten.

### Alternative: Rollen mit Mustern

Mit dem Plugin **Role-based Authorization Strategy** (Tag 70) lassen sich Jobs per **Namensmuster** schützen, z. B. `prod-.*` nur für das Release-Team. Das skaliert besser als Einzelkonfiguration pro Job.

### Ordner (Folders) als Sicherheitsgrenze

Mit dem Plugin **Folders** werden Jobs gruppiert und Rechte **pro Ordner** vergeben:

```text
/team-a/       (nur Team A)
   build-app
   deploy-app
/team-b/       (nur Team B)
```

Credentials lassen sich ebenfalls **auf Ordnerebene** anlegen und sind dann nur für Jobs in diesem Ordner nutzbar.

### Zugangsdaten sicher verwenden

```groovy
withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) {
    sh 'curl -H "Authorization: Bearer $TOKEN" https://api.example.com/deploy'
}
```

- Werte werden im Konsolenlog **maskiert** (`****`)
- Einfache Anführungszeichen im `sh`-Block verwenden, damit die Shell die Variable ersetzt (nicht Groovy)
- Credential-Scopes: **Global**, **System**, **Ordner/Projekt**
- Nur nötigen Gruppen die Rechte **Credentials/View** und **Use** geben

### Pipeline-Sicherheit

| Thema | Empfehlung |
|---|---|
| **Script Security / Sandbox** | Skripte laufen in der Sandbox. Nicht freigegebene Methoden werden blockiert und müssen von Admins geprüft werden |
| **Jenkinsfile im Repository** | Änderungen durch Pull Requests prüfen lassen |
| **Pull-Request-Builds** | Keine Secrets für Builds aus Forks bereitstellen |
| **Agent → Controller Security** | Aktiviert lassen |
| **Builds auf Controller** | Vermeiden (Executors `0`) |
| **Shell-Injection** | Parameter nicht ungeprüft in `sh "..."` einsetzen |

### Weitere Härtung pro Job

- **Discard old builds**: Begrenzung von Verlauf und Artefakten
- **Do not allow concurrent builds**: verhindert parallele Deployments
- **Disable this project**: Job vorübergehend sperren
- **Throttle**: Anzahl paralleler Läufe begrenzen
- **Audit**: Plugin *Audit Trail* protokolliert Aktionen

### Prüfen

- Mit Testbenutzer in einem **privaten Fenster** anmelden und Menüpunkte (Build, Configure) vergleichen
- Als **anonymer** Benutzer: keine Jobs sichtbar
- Jobs ohne passende Rechte erscheinen **nicht** in der Liste

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Job für Benutzer unsichtbar | **Overall/Read** oder **Job/Read** fehlt |
| Button *Build Now* fehlt | **Job/Build** nicht vergeben |
| Projekt-Rechte wirken nicht | Falsche Authorization-Strategie (kein *Project-based Matrix*) |
| Credential nicht in der Auswahl | Scope/Ordner passt nicht, Recht **Use** fehlt |
| Skript blockiert: `RejectedAccessException` | Sandbox verhindert Methode: Admin in *In-process Script Approval* prüfen |
| Admin ausgesperrt | Wiederherstellung über `config.xml` (siehe Tag 70) |

---

## Tag 77 – Deploy-Pipeline

Eine **Deploy-Pipeline** automatisiert den Weg vom Quellcode zur laufenden Anwendung: **Checkout → Build → Test → Deploy → Verifizieren**. Sie liegt als **Jenkinsfile** im Repository.

### Pipeline-Typen

| Typ | Eigenschaft |
|---|---|
| **Declarative** | Strukturiert (`pipeline { ... }`), empfohlen |
| **Scripted** | Freies Groovy (`node { ... }`), flexibler, komplexer |

### Beispiel: Statische Website aus Git auf Webserver ausliefern

```groovy
pipeline {
    agent any

    parameters {
        choice(name: 'BRANCH', choices: ['main', 'develop'], description: 'Zu deployender Branch')
    }

    environment {
        APP_SERVER = 'deploy@app-server'
        WEB_ROOT   = '/var/www/html'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${params.BRANCH}",
                    url: 'https://git.example.com/team/website.git',
                    credentialsId: 'git-credentials'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'              // einfache Prüfung
                sh 'echo "Tests erfolgreich"'
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['deploy-ssh']) {
                    sh '''
                        rsync -avz --delete -e "ssh -o StrictHostKeyChecking=accept-new" \
                            ./ ${APP_SERVER}:${WEB_ROOT}/
                    '''
                }
            }
        }

        stage('Verify') {
            steps {
                sh 'curl -fsS http://app-server | head -5'
            }
        }
    }

    post {
        success { echo "Deployment erfolgreich (${params.BRANCH})" }
        failure { echo 'Deployment fehlgeschlagen' }
        always  { cleanWs() }
    }
}
```

### Pipeline in Jenkins einrichten

1. **New Item** → Name `deploy-website` → **Pipeline**
2. Unter **Pipeline → Definition**:
   - **Pipeline script**: Code direkt einfügen (zum Testen)
   - **Pipeline script from SCM**: `Jenkinsfile` aus dem Repository (**empfohlen**)
3. **Save** → **Build with Parameters**
4. Verlauf in **Stage View** oder **Console Output** beobachten

Bei **Pipeline script from SCM**: SCM `Git`, Repository-URL, Credentials, Branch, **Script Path** `Jenkinsfile`.

### Automatisch auslösen

```groovy
triggers {
    pollSCM('H/5 * * * *')          // bei Änderungen alle 5 Minuten prüfen
}
```

Besser per **Webhook**: Im Git-Server (GitHub/GitLab/Gitea) einen Webhook auf `http://jenkins:8080/github-webhook/` bzw. das Pendant des jeweiligen Plugins anlegen.

### Freigabe vor Produktion

```groovy
stage('Freigabe') {
    when { branch 'main' }
    steps {
        input message: 'In Produktion deployen?', ok: 'Ja, deployen',
              submitter: 'release-team'
    }
}
```

### Docker- und Kubernetes-Deployment (Überblick)

```groovy
stage('Image bauen') {
    steps {
        sh 'docker build -t registry.example.com/team/app:${BUILD_NUMBER} .'
    }
}
stage('Image pushen') {
    steps {
        withCredentials([usernamePassword(credentialsId: 'registry',
                         usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
            sh '''
                echo "$REG_PASS" | docker login registry.example.com -u "$REG_USER" --password-stdin
                docker push registry.example.com/team/app:${BUILD_NUMBER}
            '''
        }
    }
}
stage('Deploy auf Kubernetes') {
    steps {
        sh '''
            kubectl set image deployment/app app=registry.example.com/team/app:${BUILD_NUMBER}
            kubectl rollout status deployment/app --timeout=120s
        '''
    }
}
```

Bei Fehlschlag automatisch zurückrollen:

```groovy
post {
    failure { sh 'kubectl rollout undo deployment/app' }
}
```

### Nützliche Pipeline-Elemente

| Element | Zweck |
|---|---|
| `stages` / `stage` | Abschnitte der Pipeline |
| `steps` | Eigentliche Befehle |
| `agent` | Wo die Pipeline läuft (`any`, `label`, `docker`, `none`) |
| `environment` | Umgebungsvariablen |
| `parameters` | Eingabeparameter |
| `when` | Bedingte Ausführung (Branch, Ausdruck) |
| `parallel` | Stages parallel ausführen |
| `post` | Aktionen nach dem Lauf (`always`, `success`, `failure`, `unstable`) |
| `options` | Timeout, Wiederholungen, Verlaufsbegrenzung |
| `input` | Manuelle Freigabe |
| `tools` | Bereitgestellte Werkzeuge (JDK, Maven) |

### Parallele Stages

```groovy
stage('Tests') {
    parallel {
        stage('Unit')        { steps { sh 'make unit-test' } }
        stage('Integration') { steps { sh 'make integration-test' } }
    }
}
```

### Best Practices

- **Jenkinsfile im Repository** versionieren
- **Builds idempotent** und wiederholbar gestalten
- **Immer verifizieren** (Health-Check nach dem Deployment)
- **Rollback** vorbereiten (`kubectl rollout undo`, Vorgängerversion)
- **Credentials nur über den Store**
- Builds auf **Agents** statt auf dem Controller (Tag 75)
- **Timeouts** und `disableConcurrentBuilds()` setzen
- **Benachrichtigung** bei Fehlern (E-Mail, Slack)
- **Artefakte** archivieren: `archiveArtifacts artifacts: 'dist/**', fingerprint: true`

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `WorkflowScript: ... unexpected token` | Groovy-/Syntaxfehler: Klammern, Anführungszeichen prüfen. *Pipeline Syntax*-Generator nutzen |
| Parameter erscheinen nicht | Pipeline einmal laufen lassen, damit `parameters {}` registriert wird |
| `git` Checkout schlägt fehl | URL, Branch, Credentials oder Netzwerkzugriff prüfen |
| `Permission denied (publickey)` beim Deploy | `sshagent`-Credential/Zielbenutzer falsch |
| `rsync: command not found` | Auf Agent **und** Zielserver installieren |
| `Host key verification failed` | `known_hosts` oder `StrictHostKeyChecking=accept-new` |
| Variable wird im `sh` nicht ersetzt | Groovy vs. Shell: `"..."` ersetzt Groovy-Variablen, `'''...'''` die Shell |
| `docker: command not found` / Rechte | Docker auf dem Agent installieren, Benutzer `jenkins` in Gruppe `docker` |
| Pipeline hängt bei `input` | Wartet auf Freigabe: Build öffnen und bestätigen, Timeout setzen |
| Deployment erfolgreich, Seite alt | Falscher Zielpfad, Cache, Verify-Stage ergänzen |

---

## Cheat Sheet

| Thema | Wichtigste Punkte |
|---|---|
| Paket-Job | `sudo` nur für nötige Befehle (`NOPASSWD`), SSH-Credential, `set -e`, idempotent |
| Parameter | `string`, `choice`, `booleanParam`, `password`; `$PARAM` bzw. `params.PARAM`, `buildWithParameters` |
| Zeitpläne | `H/15 * * * *`, `H 2 * * *`, `pollSCM`, `triggers { cron() }`, besser: Webhook |
| DB-Backup | `mysqldump` + `gzip`, Credentials, `scp`, `find -mtime -delete`, Restore testen |
| Agents | Java + SSH, Labels, `agent { label '...' }`, Executors, Built-In Node = 0 |
| Projektsicherheit | Project-based Matrix, Role-Strategy mit Mustern, Folders, `withCredentials` |
| Deploy-Pipeline | `Jenkinsfile`, Stages, `sshagent`, `input`, `post`, Verify + Rollback |

### Cron-Schnellreferenz für Jenkins

| Ziel | Ausdruck |
|---|---|
| Alle 5 Minuten (verteilt) | `H/5 * * * *` |
| Stündlich | `H * * * *` |
| Täglich nachts | `H 2 * * *` |
| Werktags morgens | `H 8 * * 1-5` |
| Wöchentlich sonntags | `H 3 * * 0` |
| Monatlich | `H 4 1 * *` |

### Freestyle vs. Pipeline

| | Freestyle | Pipeline |
|---|---|---|
| Konfiguration | Weboberfläche | Code (`Jenkinsfile`) |
| Versionierung | Schwierig | **Git** |
| Komplexe Abläufe | Eingeschränkt | **Stark** (Stages, parallel, Bedingungen) |
| Wiederverwendung | Gering | Shared Libraries |
| Einsatz | Einfache, schnelle Aufgaben | **Standard** für CI/CD |

### Fehlersuche in Jenkins: Reihenfolge

1. **Console Output** des fehlgeschlagenen Builds lesen (erste Fehlermeldung, nicht die letzte)
2. Auf welchem **Node** lief der Build (`Running on ...`)? Tools und Rechte dort prüfen
3. **Credentials** und Scopes prüfen
4. Befehl **manuell** als Benutzer `jenkins` auf dem Node nachstellen (`sudo -u jenkins ...`)
5. **Jenkins-Log** (*Manage Jenkins → System Log*, `journalctl -u jenkins`)
6. **Pipeline Syntax**-Generator und *Replay* nutzen, um Änderungen schnell zu testen

---

## Fazit

Dieser Abschnitt zeigt, wie aus Jenkins eine **Automatisierungsplattform** wird: Einfache **Jobs** installieren Pakete (Tag 71), **Parameter** machen sie flexibel (Tag 72), **Zeitpläne** lassen sie selbstständig laufen (Tag 73) und typische Betriebsaufgaben wie **Datenbank-Backups** werden automatisiert (Tag 74). **Agents** verteilen die Last und trennen Build-Umgebungen vom Controller (Tag 75), **Projektsicherheit** und sauber verwaltete **Credentials** schützen Jobs und Geheimnisse (Tag 76). Mit der **Deploy-Pipeline** (Tag 77) fließt alles in einen versionierten, wiederholbaren Ablauf von Code bis Produktion. Die wichtigsten Grundsätze: **Pipeline as Code**, **Secrets nur über Credentials**, **Builds auf Agents**, **Ergebnisse verifizieren** und **Rollback vorbereiten**.
