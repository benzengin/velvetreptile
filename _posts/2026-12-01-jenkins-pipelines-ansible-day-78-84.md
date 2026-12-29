---
title: "Jenkins Pipelines & Ansible – Tag 78 bis 84: Bedingungen, Deployment, Chained Builds, Multistage, Inventory, Playbooks, Dateien kopieren"
date: 2026-12-01
tags: [jenkins, pipeline, ansible, inventory, playbook, copy, deployment, ci-cd, devops]
---
{% raw %}

# Jenkins Pipelines & Ansible – Tag 78 bis 84

Dieser Artikel fasst den Kursabschnitt **Jenkins Pipelines** zusammen und dient als Nachschlagewerk. Er baut auf **Jenkins CI/CD (Tag 71–77)** auf. Ab Tag 82 kehrt die Reihe zu **Ansible** zurück, das in **System Administration (Tag 8–14)** installiert wurde.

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
11. Tag 71–77: Jenkins CI/CD
12. **Tag 78–84: Jenkins Pipelines & Ansible (dieser Artikel)**

> **Hinweis:** Hostnamen, Benutzer, Pfade und Job-Namen sind Beispiele. Passwörter in Beispielen sind Platzhalter. Zugangsdaten gehören in den Jenkins-Credentials-Store bzw. in **Ansible Vault**, nie im Klartext in ein Repository.

## Inhaltsverzeichnis

1. [Tag 78 – Bedingte Pipelines](#tag-78--bedingte-pipelines)
2. [Tag 79 – Deployment-Job](#tag-79--deployment-job)
3. [Tag 80 – Chained Builds](#tag-80--chained-builds)
4. [Tag 81 – Multistage-Pipeline](#tag-81--multistage-pipeline)
5. [Tag 82 – Ansible-Inventory für App-Server](#tag-82--ansible-inventory-für-app-server)
6. [Tag 83 – Ansible-Playbook erstellen und Fehler beheben](#tag-83--ansible-playbook-erstellen-und-fehler-beheben)
7. [Tag 84 – Daten mit Ansible auf App-Server kopieren](#tag-84--daten-mit-ansible-auf-app-server-kopieren)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 78 – Bedingte Pipelines

Nicht jede Stage soll bei jedem Lauf ausgeführt werden. Mit **Bedingungen** steuert man, **wann** ein Schritt läuft, z. B. Deployment nur auf `main` oder nur, wenn ein Parameter gesetzt ist.

### `when` in Declarative Pipelines

```groovy
pipeline {
    agent any
    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Zielumgebung')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Tests ausführen')
    }
    stages {
        stage('Test') {
            when { expression { params.RUN_TESTS } }
            steps { sh 'echo "Tests laufen"' }
        }
        stage('Deploy Dev') {
            when { expression { params.ENVIRONMENT == 'dev' } }
            steps { sh 'echo "Deploy nach DEV"' }
        }
        stage('Deploy Prod') {
            when {
                allOf {
                    branch 'main'
                    expression { params.ENVIRONMENT == 'prod' }
                }
            }
            steps {
                input message: 'In Produktion deployen?'
                sh 'echo "Deploy nach PROD"'
            }
        }
    }
}
```

### Bedingungen im Überblick

| Bedingung | Bedeutung |
|---|---|
| `branch 'main'` | Nur auf diesem Branch (Multibranch-Pipeline) |
| `environment name: 'DEPLOY', value: 'yes'` | Umgebungsvariable hat bestimmten Wert |
| `expression { ... }` | Beliebiger Groovy-Ausdruck, der `true` ergibt |
| `not { ... }` | Verneinung |
| `allOf { ... }` | **Alle** Bedingungen müssen zutreffen (UND) |
| `anyOf { ... }` | **Mindestens eine** muss zutreffen (ODER) |
| `changeset 'src/**'` | Nur bei Änderungen in bestimmten Dateien |
| `tag 'release-*'` | Nur bei passendem Git-Tag |
| `triggeredBy 'TimerTrigger'` | Nur, wenn durch Timer/Benutzer/SCM ausgelöst |
| `buildingTag()` | Build läuft für einen Tag |
| `equals expected: 'x', actual: y` | Gleichheitsvergleich |

```groovy
when { anyOf { branch 'main'; branch 'release/*' } }
when { not { environment name: 'SKIP_DEPLOY', value: 'true' } }
when { beforeAgent true; branch 'main' }       // Bedingung vor dem Anfordern des Agents prüfen
```

`beforeAgent true` spart Ressourcen: Der Agent wird nur reserviert, wenn die Bedingung erfüllt ist.

### if/else mit `script {}`

Innerhalb von `steps` braucht man für Verzweigungen einen **script-Block**:

```groovy
stage('Deploy') {
    steps {
        script {
            if (params.ENVIRONMENT == 'prod') {
                echo 'Produktion: vorsichtig deployen'
            } else if (params.ENVIRONMENT == 'staging') {
                echo 'Staging'
            } else {
                echo 'Dev'
            }
        }
    }
}
```

### Shell-Bedingungen

```groovy
sh '''
    if [ -f /var/www/html/index.html ]; then
        echo "Datei vorhanden"
    else
        echo "Datei fehlt"; exit 1
    fi
'''
```

### Ergebnis des Builds steuern

```groovy
steps {
    script {
        def rc = sh(script: './run-checks.sh', returnStatus: true)
        if (rc == 0) {
            echo 'OK'
        } else if (rc == 2) {
            unstable('Warnungen gefunden')          // Build gelb (UNSTABLE)
        } else {
            error('Prüfung fehlgeschlagen')         // Build rot (FAILURE)
        }
    }
}
```

| Status | Bedeutung |
|---|---|
| `SUCCESS` | Alles in Ordnung |
| `UNSTABLE` | Build fertig, aber mit Problemen (z. B. fehlgeschlagene Tests) |
| `FAILURE` | Build fehlgeschlagen |
| `ABORTED` | Manuell oder per Timeout abgebrochen |

### Fehlerbehandlung

```groovy
stage('Optional') {
    steps {
        catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
            sh './optional-step.sh'             // Fehler soll den Build nicht abbrechen
        }
    }
}
```

```groovy
script {
    try {
        sh './deploy.sh'
    } catch (err) {
        echo "Fehler: ${err}"
        currentBuild.result = 'FAILURE'
        throw err
    }
}
```

```groovy
retry(3) { sh './flaky-step.sh' }
timeout(time: 5, unit: 'MINUTES') { sh './long-step.sh' }
```

### `post`-Bedingungen

```groovy
post {
    always   { echo 'Immer' }
    success  { echo 'Erfolgreich' }
    failure  { echo 'Fehlgeschlagen' }
    unstable { echo 'Instabil' }
    changed  { echo 'Status hat sich gegenüber letztem Build geändert' }
    fixed    { echo 'Wieder repariert' }
}
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Stage wird übersprungen (grau) | `when`-Bedingung ist nicht erfüllt: Werte mit `echo` ausgeben |
| `branch` greift nicht | Funktioniert nur in **Multibranch**-Pipelines, sonst `env.BRANCH_NAME`/`expression` nutzen |
| `params.X` ist `null` | Pipeline lief noch nie mit `parameters {}`, Name falsch |
| String-Vergleich schlägt fehl | Boolean vs. String: `params.FLAG == 'true'` bei String-Parameter, `params.FLAG` bei `booleanParam` |
| `if` außerhalb von `script` | Syntaxfehler: `script { }` verwenden |
| `NotSerializableException` | Nicht serialisierbare Objekte (z. B. Matcher) in `script`-Blöcken vermeiden |

---

## Tag 79 – Deployment-Job

Ein **Deployment-Job** bringt eine neue Version einer Anwendung auf den **Zielserver**. Typischer Ablauf bei einer Webseite: Code aus Git holen, auf den Webserver bringen, prüfen.

### Ablauf

```text
Git-Repository --> Jenkins-Job --> Webserver (/var/www/html) --> Verifizierung per HTTP
```

### Variante A: `git pull` auf dem Webserver

Auf dem Webserver liegt ein Klon des Repositorys im Webroot. Der Job aktualisiert ihn per SSH.

**Vorbereitung auf dem Webserver:**

```bash
sudo git clone https://git.example.com/team/website.git /var/www/html
sudo chown -R deploy:deploy /var/www/html
git config --global --add safe.directory /var/www/html
```

**Job (Freestyle) → Build Step: Execute shell** (mit *SSH Agent*-Credential):

```bash
#!/bin/bash
set -e
ssh -o StrictHostKeyChecking=accept-new deploy@app-server \
    "cd /var/www/html && git fetch --all && git checkout main && git pull origin main"
curl -fsS -o /dev/null -w "HTTP-Status: %{http_code}\n" http://app-server/
```

### Variante B: Dateien per `rsync` ausliefern

```bash
rsync -avz --delete -e "ssh -o StrictHostKeyChecking=accept-new" \
    --exclude '.git' --exclude 'Jenkinsfile' \
    "$WORKSPACE/" deploy@app-server:/var/www/html/
```

### Variante C: Plugin **Publish Over SSH**

*Manage Jenkins → System → Publish over SSH*: Server mit Hostname, Benutzer und Schlüssel eintragen. Im Job **Post-build Actions → Send build artifacts over SSH**:

| Feld | Beispiel |
|---|---|
| Source files | `**/*` |
| Remote directory | `/var/www/html` |
| Exec command | `sudo systemctl reload httpd` |

### Job als Pipeline

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Zu deployender Branch')
    }
    environment {
        TARGET = 'deploy@app-server'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: "${params.BRANCH}", url: 'https://git.example.com/team/website.git',
                    credentialsId: 'git-credentials'
            }
        }
        stage('Deploy') {
            steps {
                sshagent(credentials: ['deploy-ssh']) {
                    sh '''
                        rsync -avz --delete --exclude '.git' ./ ${TARGET}:/var/www/html/
                        ssh ${TARGET} "sudo systemctl reload httpd"
                    '''
                }
            }
        }
        stage('Verify') {
            steps { sh 'curl -fsS http://app-server | head -5' }
        }
    }
    post {
        failure { echo 'Deployment fehlgeschlagen' }
    }
}
```

### Rollback

```bash
# Auf der Basis von Git: auf Tag oder Commit zurücksetzen
ssh deploy@app-server "cd /var/www/html && git checkout v1.4.2"
```

Im Job einen Parameter `VERSION` (Tag/Commit) vorsehen, damit sich frühere Versionen jederzeit erneut ausliefern lassen.

### Versionierte Releases (Symlink-Methode)

```bash
RELEASE=/var/www/releases/$(date +%Y%m%d%H%M%S)
ssh deploy@app-server "mkdir -p $RELEASE"
rsync -az ./ deploy@app-server:$RELEASE/
ssh deploy@app-server "ln -sfn $RELEASE /var/www/current"
```

Rollback bedeutet dann nur: Symlink auf den vorherigen Ordner setzen. Das geht ohne Downtime.

### Best Practices

- **Dedizierter Deploy-Benutzer** mit minimalen Rechten, kein `root`
- **Idempotent**: mehrfaches Ausführen liefert dasselbe Ergebnis
- **Verifizieren** nach dem Deployment (HTTP-Status, Health-Check)
- **Rollback** vorbereiten
- **Gleichzeitige Deployments** verhindern (`disableConcurrentBuilds()`)
- **Dienst nur bei Bedarf neu laden**, `reload` statt `restart`
- **Benachrichtigung** bei Erfolg/Fehler

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `Permission denied (publickey)` | SSH-Credential oder Zielbenutzer falsch |
| `fatal: detected dubious ownership` | `git config --global --add safe.directory <pfad>` |
| `Permission denied` beim Schreiben ins Webroot | Besitzer/Rechte des Webroots für den Deploy-Benutzer |
| `sudo: a password is required` | `NOPASSWD` nur für `systemctl reload httpd` einrichten |
| Seite zeigt alte Inhalte | Falsches Verzeichnis, Browser-/Proxy-Cache, SELinux-Kontext (`restorecon -Rv /var/www/html`) |
| `403 Forbidden` nach Deployment | Dateirechte (`644`/`755`) oder SELinux-Kontext |
| `rsync: command not found` | Auf Jenkins-Agent **und** Zielserver installieren |

---

## Tag 80 – Chained Builds

**Chained Builds** verketten mehrere Jobs: Der **Upstream-Job** löst nach seinem Ende einen **Downstream-Job** aus, z. B. *Build → Test → Deploy*.

```text
build-app  --(bei Erfolg)-->  test-app  --(bei Erfolg)-->  deploy-app
(Upstream)                     (Downstream/Upstream)         (Downstream)
```

### Variante 1: „Build other projects" (Post-build Action im Upstream-Job)

Job `build-app` → **Configure → Post-build Actions → Build other projects**

| Feld | Wert |
|---|---|
| Projects to build | `test-app` |
| Trigger only if build is stable | ausgewählt |

Weitere Optionen: *Trigger even if the build is unstable* / *fails*.

### Variante 2: „Build after other projects are built" (Trigger im Downstream-Job)

Job `test-app` → **Build Triggers → Build after other projects are built** → `build-app`.

Beide Varianten erzeugen dieselbe Kette. Die Konfiguration ist nur an einer anderen Stelle hinterlegt.

### Variante 3: Parameter weitergeben (Parameterized Trigger Plugin)

Im Upstream-Job unter **Post-build Actions → Trigger parameterized build on other projects**:

| Feld | Beispiel |
|---|---|
| Projects to build | `deploy-app` |
| Trigger when build is | Stable |
| Predefined parameters | `VERSION=${BUILD_NUMBER}` und `ENVIRONMENT=staging` |
| Current build parameters | Aktuelle Parameter weiterreichen |

### Variante 4: Pipeline mit `build`-Schritt

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { sh 'echo "Anwendung bauen"' }
        }
        stage('Test') {
            steps {
                build job: 'test-app', wait: true, propagate: true
            }
        }
        stage('Deploy') {
            steps {
                build job: 'deploy-app',
                      parameters: [
                          string(name: 'VERSION', value: "${env.BUILD_NUMBER}"),
                          string(name: 'ENVIRONMENT', value: 'staging')
                      ],
                      wait: true
            }
        }
    }
}
```

| Option | Bedeutung |
|---|---|
| `wait: true` | Wartet, bis der Downstream-Job fertig ist |
| `wait: false` | Startet ihn und läuft sofort weiter („Fire and forget") |
| `propagate: true` | Fehlschlag des Downstream-Jobs lässt auch diesen Job fehlschlagen |
| `propagate: false` | Ergebnis wird ignoriert |

### Artefakte weitergeben

Dateien des Upstream-Jobs im Downstream-Job nutzen:

```groovy
// Upstream
archiveArtifacts artifacts: 'dist/**', fingerprint: true

// Downstream (Plugin "Copy Artifact")
copyArtifacts projectName: 'build-app', selector: lastSuccessful()
```

### Ergebnis von Builds und Ketten

| Upstream-Ergebnis | „Only if stable" | „Even if unstable" | „Even if fails" |
|---|---|---|---|
| SUCCESS | startet | startet | startet |
| UNSTABLE | **startet nicht** | startet | startet |
| FAILURE | startet nicht | startet nicht | startet |

### Kette ansehen und prüfen

- Im Job: **Upstream Projects** / **Downstream Projects** werden auf der Job-Seite angezeigt
- Im Build: **Started by upstream project "build-app" build number 17**
- Mit **Build Pipeline Plugin** oder **Delivery Pipeline** lässt sich die Kette grafisch darstellen

### Vorsicht bei Ketten

- **Endlosschleifen** vermeiden: Job A startet B, B startet A
- Zu lange Ketten sind unübersichtlich: besser **eine Pipeline mit Stages** (Tag 81)
- Wird der Downstream-Job nicht nur durch die Kette gestartet, kann `propagate`/`wait` Ergebnisse verfälschen
- **Concurrent Builds**: parallele Läufe der Kette können sich überschneiden (`disableConcurrentBuilds()`)

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Downstream-Job startet nicht | Upstream-Build war nicht stabil, falscher Jobname, fehlende Rechte |
| `No such job: test-app` | Jobname/Ordnerpfad falsch (`folder/job`) |
| Parameter kommen nicht an | Im Downstream-Job nicht als Parameter definiert |
| Kette bricht in der Mitte ab | `propagate`/„stable only" prüfen, Build-Log des Downstream-Jobs lesen |
| Mehrere Downstream-Builds gleichzeitig | Concurrent Builds im Downstream-Job begrenzen |
| Build läuft ewig | `wait: true` wartet auf Job in der Warteschlange: freie Executors/Agents |

---

## Tag 81 – Multistage-Pipeline

Eine **Multistage-Pipeline** teilt den Ablauf in **Stages** auf: *Build → Test → Package → Deploy*. Jede Stage ist in der **Stage View** sichtbar. Fehler lassen sich so genau einer Phase zuordnen.

### Vollständiges Beispiel

```groovy
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    environment {
        APP_NAME = 'meine-app'
        VERSION  = "1.0.${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                stash name: 'source', includes: '**'       // Quellcode für spätere Stages merken
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Baue ${APP_NAME} ${VERSION}"'
                sh 'mkdir -p dist && echo "${VERSION}" > dist/version.txt'
                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }

        stage('Tests') {
            failFast true
            parallel {
                stage('Unit Tests') {
                    steps { sh 'echo "Unit-Tests laufen"' }
                }
                stage('Lint') {
                    steps { sh 'echo "Code-Analyse läuft"' }
                }
                stage('Security Scan') {
                    steps { sh 'echo "Sicherheitsprüfung läuft"' }
                }
            }
        }

        stage('Package') {
            steps { sh 'tar -czf ${APP_NAME}-${VERSION}.tar.gz dist/' }
        }

        stage('Deploy Staging') {
            steps { sh 'echo "Deploy nach Staging"' }
        }

        stage('Approval') {
            when { branch 'main' }
            steps { input message: "Version ${VERSION} in Produktion ausliefern?", ok: 'Freigeben' }
        }

        stage('Deploy Production') {
            when { branch 'main' }
            steps { sh 'echo "Deploy nach Produktion"' }
        }
    }

    post {
        success { echo "Pipeline ${VERSION} erfolgreich" }
        failure { echo 'Pipeline fehlgeschlagen' }
        always  { cleanWs() }
    }
}
```

### Bausteine für Multistage-Pipelines

| Baustein | Zweck |
|---|---|
| `stage` | Eigener, sichtbarer Abschnitt |
| `parallel` | Stages **gleichzeitig** ausführen, spart Zeit |
| `failFast true` | Bricht die übrigen parallelen Stages bei einem Fehler ab |
| `stash` / `unstash` | Dateien zwischen Stages oder **Agents** weitergeben |
| `archiveArtifacts` | Ergebnisse dauerhaft speichern und herunterladen |
| `agent` pro Stage | Verschiedene Umgebungen je Stage |
| `when` | Stage bedingt ausführen (Tag 78) |
| `input` | Manuelle Freigabe |
| `environment` pro Stage | Variablen nur für eine Stage |
| `options` pro Stage | Timeout/Retry nur für diese Stage |
| `matrix` | Kombinationen (z. B. mehrere OS/Versionen) |

### Unterschiedliche Agents je Stage

```groovy
pipeline {
    agent none
    stages {
        stage('Build') {
            agent { label 'linux' }
            steps {
                sh 'make build'
                stash name: 'build-output', includes: 'dist/**'
            }
        }
        stage('Test') {
            agent { label 'test' }
            steps {
                unstash 'build-output'
                sh 'make test'
            }
        }
        stage('Deploy') {
            agent { label 'deploy' }
            steps {
                unstash 'build-output'
                sh './deploy.sh'
            }
        }
    }
}
```

Jede Stage kann auf einem **anderen Rechner** laufen. Mit `stash`/`unstash` werden Dateien übertragen. Das Arbeitsverzeichnis ist **nicht** automatisch geteilt.

### Matrix: mehrere Kombinationen testen

```groovy
stage('Test Matrix') {
    matrix {
        axes {
            axis { name 'PYTHON'; values '3.10', '3.11', '3.12' }
            axis { name 'OS';     values 'linux', 'windows' }
        }
        stages {
            stage('Test') {
                steps { echo "Teste mit Python ${PYTHON} auf ${OS}" }
            }
        }
    }
}
```

### Wiederholen und Timeouts pro Stage

```groovy
stage('Flaky Integration') {
    options { retry(2); timeout(time: 10, unit: 'MINUTES') }
    steps { sh './integration-tests.sh' }
}
```

### Ab einer Stage neu starten

Schlägt eine späte Stage fehl (z. B. Deployment), lässt sich der Lauf in der **Stage View** über **Restart from Stage** wieder aufnehmen, ohne Build und Tests zu wiederholen (Declarative Pipeline, Jenkins-Oberfläche).

### Pipeline aus Git (empfohlen)

```text
Pipeline → Definition: Pipeline script from SCM
SCM: Git
Repository URL: https://git.example.com/team/app.git
Script Path: Jenkinsfile
```

Für mehrere Branches: **Multibranch Pipeline**. Jenkins legt für jeden Branch (und Pull Request) automatisch einen Job an, wenn dort ein `Jenkinsfile` liegt.

### Pipeline-Syntax-Hilfen

- **Pipeline Syntax** (Snippet Generator) auf der Job-Seite
- **Declarative Directive Generator** für `when`, `options`, `environment`
- **Replay**: Pipeline mit Änderungen erneut ausführen, ohne zu committen
- **Linter**: `curl -X POST -F "jenkinsfile=<Jenkinsfile" http://jenkins:8080/pipeline-model-converter/validate`

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Datei fehlt in späterer Stage | Anderer Agent/Workspace: `stash`/`unstash` verwenden |
| `Expected a stage` / Syntaxfehler | Struktur: `pipeline > stages > stage > steps` einhalten |
| Parallele Stages blockieren sich | Zu wenig Executors/Agents, gemeinsames Workspace-Verzeichnis |
| Pipeline hängt bei `input` | Freigabe offen, `timeout` um `input` ergänzen |
| Stage View zeigt nichts | Plugin *Pipeline: Stage View* installieren, mindestens ein Lauf nötig |
| Alte Dateien stören den Build | `cleanWs()` oder `deleteDir()` am Anfang/Ende |
| Variable in `environment` ist leer | `env.BUILD_NUMBER` etc. nur in Groovy-Strings (`"..."`) auflösbar |

---

## Tag 82 – Ansible-Inventory für App-Server

Das **Inventory** teilt Ansible mit, **welche Server** verwaltet werden und **wie** man sie erreicht (Benutzer, Port, Schlüssel). Es kann eine einfache Textdatei (INI) oder YAML sein.

### Einfaches INI-Inventory

Datei `inventory`:

```ini
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony
stapp02 ansible_host=172.16.238.11 ansible_user=steve
stapp03 ansible_host=172.16.238.12 ansible_user=banner

[app_servers:vars]
ansible_ssh_private_key_file=~/.ssh/id_ed25519
ansible_python_interpreter=/usr/bin/python3
```

### Wichtige Inventory-Variablen

| Variable | Bedeutung |
|---|---|
| `ansible_host` | IP oder DNS-Name, falls vom Inventory-Namen abweichend |
| `ansible_user` | SSH-Benutzer |
| `ansible_port` | SSH-Port (Standard 22) |
| `ansible_ssh_private_key_file` | Pfad zum privaten Schlüssel |
| `ansible_ssh_pass` | SSH-Passwort (nur Test, besser Schlüssel oder Vault) |
| `ansible_become` | `true` für Rechteerhöhung (sudo) |
| `ansible_become_user` | Zielbenutzer (Standard `root`) |
| `ansible_become_pass` | sudo-Passwort (nur über Vault) |
| `ansible_python_interpreter` | Python auf dem Zielhost |
| `ansible_connection` | `ssh` (Standard), `local`, `winrm`, `docker` |

> **Passwörter im Inventory** nur für Labs. In der Praxis **SSH-Schlüssel** nutzen oder Werte mit **Ansible Vault** verschlüsseln.

### Gruppen und Untergruppen

```ini
[web]
web01
web02

[db]
db01

[app_servers:children]
web
db

[all:vars]
ansible_user=devops
```

- `all` und `ungrouped` sind eingebaute Gruppen
- `[gruppe:children]` fasst Gruppen zusammen
- `[gruppe:vars]` setzt Variablen für alle Mitglieder

### Bereiche und Muster

```ini
[web]
web[01:05].example.com          # web01 bis web05
db-[a:c].example.com            # db-a bis db-c
```

### YAML-Inventory

```yaml
all:
  children:
    app_servers:
      hosts:
        stapp01:
          ansible_host: 172.16.238.10
          ansible_user: tony
        stapp02:
          ansible_host: 172.16.238.11
          ansible_user: steve
      vars:
        ansible_python_interpreter: /usr/bin/python3
```

### `host_vars` und `group_vars`

```text
project/
├── ansible.cfg
├── inventory
├── group_vars/
│   ├── all.yml
│   └── app_servers.yml
└── host_vars/
    └── stapp01.yml
```

`group_vars/app_servers.yml`:

```yaml
ansible_user: deploy
http_port: 8080
```

`host_vars/stapp01.yml`:

```yaml
http_port: 9090
```

Rangfolge (vereinfacht): `all` < Gruppe < Host. Host-Variablen überschreiben Gruppenvariablen.

### `ansible.cfg` im Projekt

```ini
[defaults]
inventory = ./inventory
host_key_checking = False
remote_user = devops
forks = 10

[privilege_escalation]
become = True
become_method = sudo
```

### Inventory prüfen und testen

```bash
ansible-inventory -i inventory --list
ansible-inventory -i inventory --graph
ansible-inventory -i inventory --host stapp01

ansible -i inventory app_servers --list-hosts
ansible -i inventory all -m ping
ansible -i inventory app_servers -m command -a "hostname"
ansible -i inventory app_servers -m setup -a "filter=ansible_distribution*"
```

Erwartete Ausgabe bei Erfolg:

```text
stapp01 | SUCCESS => { "changed": false, "ping": "pong" }
```

### Host-Auswahl mit Mustern

```bash
ansible 'web:db' -m ping              # web ODER db
ansible 'web:&staging' -m ping        # web UND staging
ansible 'web:!web03' -m ping          # web ohne web03
ansible 'stapp*' -m ping              # Wildcard
ansible app_servers -m ping --limit stapp01
```

### Troubleshooting

| Meldung / Problem | Ursache / Lösung |
|---|---|
| `UNREACHABLE! ... Permission denied (publickey,password)` | Benutzer, Schlüssel oder Passwort falsch |
| `Failed to connect to the host via ssh` | Host nicht erreichbar, Port/Firewall, falscher `ansible_host` |
| `Using a SSH password instead of a key is not possible ...` | `sshpass` installieren oder Schlüssel nutzen |
| `Host key verification failed` | `host_key_checking = False` (Lab) oder Host in `known_hosts` |
| `/usr/bin/python: not found` | `ansible_python_interpreter` setzen oder Python installieren |
| `Missing sudo password` | `ansible_become_pass`, `-K` oder passwortloses sudo |
| `[WARNING]: Unable to parse inventory` | Syntaxfehler, `ansible-inventory --list` zeigt die Stelle |
| `Could not match supplied host pattern` | Gruppe/Host existiert nicht, Schreibweise prüfen |
| Variable wird ignoriert | Rangfolge (`host_vars` vs. `group_vars`), falscher Dateiname |

---

## Tag 83 – Ansible-Playbook erstellen und Fehler beheben

Ein **Playbook** ist eine YAML-Datei, die beschreibt, **was auf welchen Hosts** getan werden soll. Es besteht aus **Plays**, diese aus **Tasks**, die **Module** aufrufen.

### Aufbau

```yaml
---
- name: Webserver einrichten              # Play
  hosts: app_servers                      # Zielgruppe
  become: true                            # mit sudo ausführen
  vars:
    package_name: httpd
    web_root: /var/www/html

  tasks:
    - name: Paket installieren            # Task
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present

    - name: Startseite bereitstellen
      ansible.builtin.copy:
        content: "Willkommen auf {{ inventory_hostname }}\n"
        dest: "{{ web_root }}/index.html"
        owner: root
        group: root
        mode: '0644'
      notify: Webserver neu laden

    - name: Dienst starten und aktivieren
      ansible.builtin.service:
        name: "{{ package_name }}"
        state: started
        enabled: true

  handlers:
    - name: Webserver neu laden
      ansible.builtin.service:
        name: "{{ package_name }}"
        state: reloaded
```

### Ausführen

```bash
ansible-playbook -i inventory playbook.yml
ansible-playbook playbook.yml --syntax-check       # nur Syntax prüfen
ansible-playbook playbook.yml --check              # Trockenlauf (Dry-Run)
ansible-playbook playbook.yml --check --diff       # zeigt Änderungen
ansible-playbook playbook.yml -v                   # ausführlich (-vv, -vvv)
ansible-playbook playbook.yml --limit stapp01      # nur ein Host
ansible-playbook playbook.yml --tags install       # nur markierte Tasks
ansible-playbook playbook.yml -e "package_name=nginx"
ansible-playbook playbook.yml --list-tasks
ansible-playbook playbook.yml --list-hosts
ansible-playbook playbook.yml --start-at-task "Dienst starten und aktivieren"
ansible-playbook playbook.yml --step               # Task für Task bestätigen
```

### Ergebnis lesen (PLAY RECAP)

```text
PLAY RECAP *****************************************
stapp01 : ok=4  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

| Wert | Bedeutung |
|---|---|
| `ok` | Task erfolgreich (inkl. unverändert) |
| `changed` | Task hat etwas verändert |
| `unreachable` | Host nicht erreichbar |
| `failed` | Task fehlgeschlagen |
| `skipped` | Übersprungen (`when` nicht erfüllt) |

Ein zweiter Lauf sollte `changed=0` zeigen. Das nennt man **Idempotenz**.

### Häufige Fehler und Lösungen

**1. YAML-Syntaxfehler**

```text
ERROR! Syntax Error while loading YAML.
mapping values are not allowed in this context
```

- Nur **Leerzeichen**, keine Tabs
- Einrückung einheitlich (2 Leerzeichen)
- Nach `:` ein Leerzeichen
- Werte mit `{{ }}` am Anfang in Anführungszeichen setzen: `"{{ var }}"`

**2. Falscher Modulname oder -parameter**

```text
ERROR! couldn't resolve module/action 'copyy'
Unsupported parameters for (copy) module: destination
```

Dokumentation prüfen:

```bash
ansible-doc ansible.builtin.copy
ansible-doc -l | grep -i firewall
```

**3. Fehlende Rechte**

```text
Permission denied / This command has to be run under the root user
```

`become: true` ergänzen (am Play oder Task).

**4. Host nicht erreichbar**

Inventory, SSH-Schlüssel/Benutzer und Netzwerk prüfen (siehe Tag 82). `ansible all -m ping` testen.

**5. Variable nicht definiert**

```text
'package_name' is undefined
```

Variable unter `vars`, in `group_vars`, per `-e` oder via `register` definieren. Mit `default` absichern:

```yaml
name: "{{ package_name | default('httpd') }}"
```

**6. Falsche Einrückung von `tasks`, `hosts` oder Modulparametern**

Parameter gehören **unter** das Modul, `name`, `become` und `when` auf die Ebene des Modulnamens.

**7. Handler läuft nicht**

Handler laufen nur bei **`changed`** und **am Ende des Plays**. Name in `notify` muss **exakt** dem Handler-Namen entsprechen. Sofort ausführen: `meta: flush_handlers`.

**8. Paket-/Dienstname je Distribution**

```yaml
- name: Paket installieren
  ansible.builtin.package:
    name: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
    state: present
```

**9. Shell/Command statt Modul**

`command`/`shell` sind nicht idempotent. Wenn nötig, `creates`, `removes` oder `changed_when` ergänzen:

```yaml
- name: Skript einmalig ausführen
  ansible.builtin.command: /opt/setup.sh
  args:
    creates: /opt/.setup_done
```

**10. Python/Module fehlen auf dem Zielhost**

`ansible_python_interpreter` setzen oder Python installieren (`raw`-Modul).

### Fehlersuche im Playbook

```yaml
- name: Variable anzeigen
  ansible.builtin.debug:
    msg: "OS: {{ ansible_distribution }} {{ ansible_distribution_version }}"

- name: Ergebnis eines Befehls speichern
  ansible.builtin.command: systemctl is-active httpd
  register: httpd_status
  changed_when: false
  failed_when: false

- name: Ausgabe prüfen
  ansible.builtin.debug:
    var: httpd_status
```

```bash
ansible-lint playbook.yml         # Stil- und Fehlerprüfung (pip install ansible-lint)
yamllint playbook.yml
```

### Nützliche Konstrukte

**Bedingungen und Schleifen:**

```yaml
- name: Mehrere Pakete installieren
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - git
    - curl
    - vim
  when: ansible_os_family == "RedHat"
```

**Fehler abfangen:**

```yaml
- block:
    - name: Riskante Aufgabe
      ansible.builtin.command: /bin/false
  rescue:
    - name: Aufräumen
      ansible.builtin.debug:
        msg: "Fehler abgefangen"
  always:
    - name: Immer ausführen
      ansible.builtin.debug:
        msg: "Fertig"
```

**Fehler ignorieren:**

```yaml
- name: Optionaler Schritt
  ansible.builtin.command: /opt/optional.sh
  ignore_errors: true
```

**Tags:**

```yaml
- name: Paket installieren
  ansible.builtin.package: { name: httpd, state: present }
  tags: [install]
```

### Vorgehen bei fehlerhaftem Playbook

1. `ansible-playbook --syntax-check` → Syntaxfehler
2. Fehlermeldung genau lesen: **Task-Name, Host, Modul, Meldung**
3. Mit `-v`/`-vvv` mehr Details holen
4. Modul-Parameter mit `ansible-doc` prüfen
5. Mit `--check --diff` vorab testen, mit `--limit` auf einem Host ausprobieren
6. Zweiten Lauf durchführen: `changed=0` bestätigt Idempotenz

---

## Tag 84 – Daten mit Ansible auf App-Server kopieren

Dateien und Verzeichnisse lassen sich mit Ansible **auf viele Server gleichzeitig** verteilen. Die wichtigsten Module: `copy`, `template`, `synchronize`, `unarchive`, `fetch`.

### Modul `copy`: Dateien vom Control Node auf Hosts

**Ad-hoc (einmaliger Befehl):**

```bash
ansible app_servers -m ansible.builtin.copy \
    -a "src=/usr/src/data/index.html dest=/opt/data/index.html owner=root group=root mode=0644" -b
```

**Im Playbook:**

```yaml
---
- name: Daten auf App-Server kopieren
  hosts: app_servers
  become: true
  tasks:
    - name: Zielverzeichnis anlegen
      ansible.builtin.file:
        path: /opt/data
        state: directory
        owner: root
        group: root
        mode: '0755'

    - name: Datei kopieren
      ansible.builtin.copy:
        src: /usr/src/data/index.html
        dest: /opt/data/index.html
        owner: root
        group: root
        mode: '0644'
        backup: true
```

### Wichtige Parameter von `copy`

| Parameter | Bedeutung |
|---|---|
| `src` | Quelldatei/-verzeichnis auf dem **Control Node** (oder Host bei `remote_src`) |
| `dest` | Ziel auf dem Host (**absoluter Pfad**) |
| `content` | Inhalt direkt als Text statt `src` |
| `owner` / `group` / `mode` | Besitzer, Gruppe, Rechte |
| `backup: true` | Sichert vorhandene Datei vor dem Überschreiben |
| `remote_src: true` | Quelle liegt **auf dem Zielhost** (Kopie innerhalb des Hosts) |
| `force: false` | Vorhandene Datei nicht überschreiben |
| `validate` | Datei vor dem Ablegen prüfen (z. B. `nginx -t -c %s`) |
| `directory_mode` | Rechte für neu angelegte Unterordner |

### Verzeichnisse kopieren: Schrägstrich beachten

```yaml
# Mit Schrägstrich am Ende: INHALT des Ordners wird kopiert
- ansible.builtin.copy:
    src: /usr/src/data/
    dest: /opt/data/

# Ohne Schrägstrich: der Ordner selbst wird mitkopiert -> /opt/data/data/...
- ansible.builtin.copy:
    src: /usr/src/data
    dest: /opt/data
```

### Kopie innerhalb des Zielhosts

```yaml
- name: Datei auf dem Host kopieren
  ansible.builtin.copy:
    src: /opt/data/index.html
    dest: /var/www/html/index.html
    remote_src: true
```

### Archive entpacken (`unarchive`)

```yaml
- name: Archiv übertragen und entpacken
  ansible.builtin.unarchive:
    src: /usr/src/data/site.tar.gz        # liegt auf dem Control Node
    dest: /var/www/html/
    owner: apache
    group: apache

- name: Archiv, das bereits auf dem Host liegt, entpacken
  ansible.builtin.unarchive:
    src: /tmp/site.tar.gz
    dest: /var/www/html/
    remote_src: true
```

Unterstützte Formate: `.tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.zip`.

### Große Datenmengen: `synchronize` (rsync)

```yaml
- name: Verzeichnis per rsync synchronisieren
  ansible.posix.synchronize:
    src: /usr/src/data/
    dest: /opt/data/
    delete: true
    recursive: true
    rsync_opts:
      - "--exclude=.git"
```

Voraussetzung: `rsync` auf beiden Seiten und die Collection `ansible.posix` (`ansible-galaxy collection install ansible.posix`). `synchronize` ist bei vielen Dateien deutlich schneller als `copy`.

### Dateien mit Variablen: `template`

```yaml
- name: Konfiguration aus Vorlage erzeugen
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
    owner: root
    mode: '0644'
  notify: Dienst neu starten
```

`app.conf.j2`:

```jinja
# Verwaltet durch Ansible
server_name = {{ inventory_hostname }}
port = {{ http_port | default(8080) }}
```

### Dateien vom Host holen: `fetch`

```yaml
- name: Logdatei sichern
  ansible.builtin.fetch:
    src: /var/log/httpd/access_log
    dest: ./logs/{{ inventory_hostname }}/
    flat: false
```

### Prüfen, ob die Kopie funktioniert hat

```bash
ansible app_servers -m command -a "ls -l /opt/data/"
ansible app_servers -m command -a "cat /opt/data/index.html"
ansible app_servers -m stat -a "path=/opt/data/index.html"
ansible app_servers -m command -a "sha256sum /opt/data/index.html"
ansible-playbook copy.yml --check --diff
```

### Unterschiedliche Quelle je Host

```yaml
- name: Hostspezifische Datei kopieren
  ansible.builtin.copy:
    src: "files/{{ inventory_hostname }}.conf"
    dest: /etc/app/app.conf
```

Dateien liegen im Verzeichnis `files/` neben dem Playbook (**relative Pfade** in `copy` und `template` werden dort bzw. in `templates/` gesucht).

### SELinux-Kontext nach dem Kopieren

```yaml
- name: SELinux-Kontext korrigieren
  ansible.builtin.command: restorecon -Rv /var/www/html
  changed_when: false
```

Oder mit Parametern `setype: httpd_sys_content_t` im `copy`-Modul.

### Best Practices

- **Idempotenz** nutzen: `copy` kopiert nur, wenn sich Inhalt oder Rechte unterscheiden
- Zielverzeichnisse mit `file` **vorher anlegen**
- **Rechte und Besitzer** immer angeben
- `backup: true` bei wichtigen Konfigurationsdateien
- `template` statt `copy`, wenn Inhalte je Host variieren
- Mit `--check --diff` vorab prüfen
- **Keine Geheimnisse im Klartext**: `ansible-vault encrypt file`
- Bei vielen/großen Dateien `synchronize` oder `unarchive`

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `Could not find or access '...'` | Quelle existiert nicht auf dem **Control Node** (oder `remote_src: true` fehlt) |
| `Destination directory ... does not exist` | Zielordner vorher mit `file: state=directory` anlegen |
| `Permission denied` | `become: true`, Rechte auf Zielverzeichnis |
| Datei kommt mit falschen Rechten an | `owner`/`group`/`mode` angeben, `umask` auf dem Host prüfen |
| Verzeichnis liegt doppelt (`/opt/data/data`) | Schrägstrich am Quellpfad ergänzen |
| `synchronize`: `rsync: command not found` | rsync auf beiden Seiten installieren |
| `synchronize` bricht bei `become` ab | `rsync_path: "sudo rsync"` setzen, Collection `ansible.posix` installieren |
| Webserver liefert 403 nach Kopieren | Dateirechte oder SELinux-Kontext prüfen |
| Ergebnis zeigt immer `changed` | Rechte/Besitzer weichen ab oder `command`/`shell` statt Modul genutzt |

---

## Cheat Sheet

| Thema | Wichtigste Punkte |
|---|---|
| Bedingte Pipeline | `when { branch / expression / allOf / anyOf / not }`, `script { if }`, `catchError`, `post` |
| Deployment-Job | `git pull` per SSH oder `rsync`, Credentials, Verify-Stage, Rollback per Tag/Symlink |
| Chained Builds | *Build other projects*, `build job: '...', wait/propagate`, Parameter weiterreichen |
| Multistage | `stages`, `parallel`, `stash/unstash`, `archiveArtifacts`, `input`, *Restart from Stage* |
| Ansible-Inventory | INI/YAML, Gruppen, `ansible_host/user`, `ansible-inventory --graph`, `ansible all -m ping` |
| Playbook | `hosts`, `become`, `tasks`, `handlers`; `--syntax-check`, `--check --diff`, `-v` |
| Daten kopieren | `copy`, `template`, `unarchive`, `synchronize`, `fetch`; Schrägstrich bei Verzeichnissen |

### Ansible: Module für typische Aufgaben

| Aufgabe | Modul |
|---|---|
| Pakete | `ansible.builtin.package`, `dnf`, `apt` |
| Dienste | `ansible.builtin.service` / `systemd` |
| Dateien und Verzeichnisse | `file`, `copy`, `template`, `lineinfile`, `blockinfile` |
| Archive | `unarchive` |
| Benutzer | `user`, `group` |
| Befehle | `command`, `shell` (nur wenn kein Modul existiert) |
| Firewall | `ansible.posix.firewalld`, `ufw` |
| SELinux | `ansible.posix.seboolean`, `sefcontext` |
| Git | `ansible.builtin.git` |
| Cron | `ansible.builtin.cron` |

### Jenkins-Pipeline: Wann welches Konstrukt?

| Ziel | Konstrukt |
|---|---|
| Stage nur auf `main` | `when { branch 'main' }` |
| Mehrere Prüfungen gleichzeitig | `parallel { ... }` |
| Dateien an andere Stage/Agent geben | `stash` / `unstash` |
| Anderen Job starten | `build job: 'name'` |
| Manuelle Freigabe | `input message: '...'` |
| Fehler tolerieren | `catchError`, `unstable()` |
| Aufräumen nach Lauf | `post { always { cleanWs() } }` |

### Fehlersuche: Reihenfolge

**Jenkins:** Console Output (erste Fehlermeldung) → Node/Agent und Tools prüfen → Credentials → Befehl manuell als Benutzer `jenkins` nachstellen → Replay mit Änderungen.

**Ansible:** `--syntax-check` → `ansible all -m ping` → `-vvv` → `ansible-doc <modul>` → `--check --diff` → auf einem Host mit `--limit` testen → zweiter Lauf (`changed=0`).

---

## Fazit

Der erste Teil dieses Abschnitts vertieft **Jenkins Pipelines**: **Bedingungen** machen Abläufe flexibel (Tag 78), **Deployment-Jobs** liefern Software auf Server aus (Tag 79), **Chained Builds** verbinden Jobs zu Ketten (Tag 80) und die **Multistage-Pipeline** bündelt Build, Test und Deployment in einem versionierten Ablauf (Tag 81). Im zweiten Teil kommt **Ansible** zurück: Das **Inventory** beschreibt die Zielserver (Tag 82), **Playbooks** automatisieren Konfiguration reproduzierbar, und eine saubere Fehlersuche macht sie zuverlässig (Tag 83). Mit den **Kopiermodulen** lassen sich Daten auf viele Server verteilen (Tag 84). Gemeinsam ist beiden Welten das Prinzip **Automatisierung als Code**: versionierbar, wiederholbar, nachvollziehbar und mit **Verifikation** am Ende jedes Schritts.
{% endraw %}
