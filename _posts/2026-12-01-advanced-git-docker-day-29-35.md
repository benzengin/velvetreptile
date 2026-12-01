---
title: "Advanced Git & Docker – Tag 29 bis 35: Pull Requests, Reset, Stash, Rebase, Konflikte, Hooks, Docker-Installation"
date: 2026-12-01
tags: [git, pull-request, stash, rebase, merge-konflikte, git-hooks, docker, devops]
---

# Advanced Git & Docker – Tag 29 bis 35

Dieser Artikel fasst den Kursabschnitt **Advanced Git & Docker** zusammen und dient als Nachschlagewerk. Er baut auf dem Artikel **Git Basics (Tag 22–28)** auf, dort sind Clone, Fork, Branches, Merge, Remotes, Revert und Cherry-Pick beschrieben.

Die Reihe im Überblick:

1. Tag 1–7: Linux Basics
2. Tag 8–14: System Administration
3. Tag 15–21: Web Server & Datenbanken
4. Tag 22–28: Git Basics
5. **Tag 29–35: Advanced Git & Docker (dieser Artikel)**

> **Hinweis:** Hostnamen, Branch-Namen und Pfade sind Beispiele. Der Standard-Branch heißt je nach Setup `main` oder `master`.

## Inhaltsverzeichnis

1. [Tag 29 – Pull Requests verwalten](#tag-29--pull-requests-verwalten)
2. [Tag 30 – Git Hard Reset](#tag-30--git-hard-reset)
3. [Tag 31 – Git Stash](#tag-31--git-stash)
4. [Tag 32 – Git Rebase](#tag-32--git-rebase)
5. [Tag 33 – Merge-Konflikte lösen](#tag-33--merge-konflikte-lösen)
6. [Tag 34 – Git Hooks](#tag-34--git-hooks)
7. [Tag 35 – Docker installieren und Dienst starten](#tag-35--docker-installieren-und-dienst-starten)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 29 – Pull Requests verwalten

Ein **Pull Request (PR)** (bei GitLab: *Merge Request*) ist eine Anfrage, Änderungen aus einem Branch in einen anderen zu übernehmen. Er bietet Platz für **Code-Review, Diskussion und automatische Prüfungen**, bevor etwas in den Hauptzweig gelangt.

> Pull Requests sind ein Feature der Hosting-Plattform (GitHub, GitLab, Gitea, Bitbucket), kein Git-Befehl.

### Workflow

```text
feature-Branch  --push-->  Remote  --Pull Request-->  Review  --Approve + Merge-->  main
```

### 1. Branch anlegen, committen, pushen

```bash
git switch main
git pull
git switch -c feature/neue-seite

# Änderungen ...
git add .
git commit -m "Neue Seite hinzugefügt"
git push -u origin feature/neue-seite
```

### 2. Pull Request erstellen

In der Weboberfläche: **New Pull Request** → Quell-Branch (`feature/neue-seite`) und Ziel-Branch (`main`) wählen → Titel und Beschreibung → **Create**.

Per Kommandozeile mit der GitHub CLI:

```bash
gh pr create --base main --head feature/neue-seite \
    --title "Neue Seite hinzufügen" --body "Beschreibung der Änderung"
gh pr list
gh pr view 12
gh pr checkout 12          # PR lokal testen
gh pr merge 12 --squash
```

### 3. Review

Reviewer können:

- einzelne Zeilen kommentieren
- Änderungen anfordern (*Request changes*)
- freigeben (*Approve*)

Änderungen nach dem Review werden einfach in denselben Branch gepusht, der PR aktualisiert sich automatisch:

```bash
git add .
git commit -m "Review-Feedback eingearbeitet"
git push
```

### 4. Merge-Strategien

| Strategie | Ergebnis | Geeignet für |
|---|---|---|
| **Merge commit** | Alle Commits bleiben, zusätzlicher Merge-Commit | Vollständige Historie |
| **Squash and merge** | Alle Commits werden zu einem zusammengefasst | Saubere, lineare Historie |
| **Rebase and merge** | Commits werden einzeln und linear angehängt | Lineare Historie ohne Merge-Commit |

### 5. Nach dem Merge aufräumen

```bash
git switch main
git pull
git branch -d feature/neue-seite
git push origin --delete feature/neue-seite
git fetch --prune
```

### Pull Request prüfen, bevor man ihn freigibt

```bash
# PR-Branch lokal anschauen
git fetch origin
git switch feature/neue-seite
git log main..feature/neue-seite --oneline
git diff main...feature/neue-seite
```

### Gute Praxis

- Kleine, fokussierte PRs sind schneller zu prüfen
- Aussagekräftiger Titel und Beschreibung (Was? Warum? Wie getestet?)
- PR-Branch vor dem Merge mit dem Ziel-Branch aktuell halten
- Branch Protection: Merge nur nach Review und erfolgreichen Checks erlauben

---

## Tag 30 – Git Hard Reset

`git reset --hard` setzt den aktuellen Branch **und** das Arbeitsverzeichnis auf einen früheren Commit zurück. Alle Commits danach und alle nicht committeten Änderungen gehen verloren (zumindest aus dem Arbeitsverzeichnis).

### Die drei Modi im Vergleich

| Modus | Branch-Zeiger | Staging Area | Working Directory |
|---|---|---|---|
| `--soft` | zurück | behalten | behalten |
| `--mixed` (Standard) | zurück | geleert | behalten |
| `--hard` | zurück | geleert | **überschrieben** |

### Befehle

```bash
git log --oneline                     # Ziel-Commit finden
# e5f6a7b Fehlerhafte Änderung
# c3d4e5f Gute Änderung
# a1b2c3d Initial commit

git reset --hard c3d4e5f              # auf bestimmten Commit zurücksetzen
git reset --hard HEAD~1               # einen Commit zurück
git reset --hard HEAD~3               # drei Commits zurück
git reset --hard origin/main          # exakt auf den Stand des Remotes setzen
git reset --hard HEAD                 # nur ungespeicherte Änderungen verwerfen
```

### Reset auf den Remote-Stand

Wenn der Remote schon den "richtigen" Stand hat und lokal alles verworfen werden soll:

```bash
git fetch origin
git reset --hard origin/main
git clean -fd                         # zusätzlich unversionierte Dateien/Ordner löschen
```

> Vor dem Löschen mit `git clean -n` (Trockenlauf) anzeigen lassen, was entfernt würde.

### Reset auf dem Remote durchsetzen

Nach einem `reset --hard` weicht der lokale Branch vom Remote ab. Ein normaler `git push` wird abgelehnt:

```bash
git push --force-with-lease origin main
```

> ⚠️ **`--force-with-lease`** ist sicherer als `--force`: Der Push scheitert, wenn jemand anderes inzwischen neue Commits hochgeladen hat. Auf **geteilten** Branches nur nach Absprache mit dem Team verwenden. Für bereits veröffentlichte Fehler ist `git revert` der bessere Weg.

### Verlorene Commits wiederherstellen (reflog)

Auch nach `reset --hard` sind Commits meist noch eine Weile abrufbar:

```bash
git reflog
# 1a2b3c4 HEAD@{0}: reset: moving to HEAD~1
# e5f6a7b HEAD@{1}: commit: Fehlerhafte Änderung

git reset --hard e5f6a7b              # Zustand wiederherstellen
git switch -c rettung e5f6a7b         # oder als eigenen Branch sichern
```

> **Nicht** wiederherstellbar: nie committete Änderungen im Arbeitsverzeichnis. Im Zweifel vorher `git stash` nutzen.

### Reset vs. Revert

| | `git reset --hard` | `git revert` |
|---|---|---|
| Historie | wird umgeschrieben | bleibt erhalten, neuer Commit |
| Geteilte Branches | **nein** (Force-Push nötig) | **ja** |
| Datenverlust | möglich | nein |

### Sicherheitsnetz vor riskanten Aktionen

```bash
git branch backup-vor-reset           # Zeiger als Sicherung
git reset --hard HEAD~3
# Bei Bedarf: git reset --hard backup-vor-reset
```

---

## Tag 31 – Git Stash

**Stash** legt nicht committete Änderungen **zwischen**, sodass das Arbeitsverzeichnis wieder sauber ist. Typischer Fall: Du arbeitest an einem Feature, musst aber kurz auf einen anderen Branch wechseln (z. B. für einen Hotfix).

### Grundbefehle

```bash
git stash                              # Änderungen zwischenspeichern
git stash push -m "Login-Formular halbfertig"
git stash list                         # alle Stashes anzeigen
git stash pop                          # neuesten Stash anwenden und löschen
git stash apply                        # anwenden, Stash bleibt erhalten
git stash drop stash@{0}               # einen Stash löschen
git stash clear                        # alle Stashes löschen
```

### Beispiel-Ablauf

```bash
# Mitten in der Arbeit kommt ein dringender Bugfix
git stash push -m "WIP: neue Funktion"
git switch main
git switch -c hotfix/login
# ... Fix, Commit, Push ...
git switch feature/neue-funktion
git stash pop
```

### Was wird gestasht?

| Standardmäßig | Optional |
|---|---|
| Geänderte, versionierte Dateien (staged und unstaged) | Neue, unversionierte Dateien: `-u` |
| | Zusätzlich ignorierte Dateien: `-a` |

```bash
git stash -u                           # inkl. neuer Dateien
git stash push -m "Nur Konfig" -- config/app.conf     # nur bestimmte Dateien
git stash push -p                      # interaktiv auswählen
git stash --keep-index                 # Staging Area behalten
```

### Stashes ansehen und gezielt anwenden

```bash
git stash list
# stash@{0}: On feature: WIP neue Funktion
# stash@{1}: On main: Konfig-Experiment

git stash show stash@{1}               # Zusammenfassung der Änderungen
git stash show -p stash@{1}            # kompletter Diff
git stash apply stash@{1}              # gezielt einen älteren Stash anwenden
git stash pop stash@{1}
```

### Stash in einen Branch umwandeln

```bash
git stash branch feature/aus-stash stash@{0}
```

Erstellt einen neuen Branch am ursprünglichen Commit, wendet den Stash an und löscht ihn bei Erfolg.

### Konflikte beim Anwenden

Hat sich die Datei inzwischen verändert, kann `stash pop` einen Konflikt melden. Der Stash bleibt dann erhalten:

```bash
git status                             # Konfliktdateien ansehen
# Konflikte lösen, dann:
git add datei.txt
git stash drop                         # Stash manuell löschen
```

### Typische Probleme

| Situation | Hinweis |
|---|---|
| Neue Datei fehlt nach `git stash` | `-u` verwenden, sonst bleibt sie im Arbeitsverzeichnis |
| Stash "verschwunden" | `git fsck --unreachable \| grep commit` kann gelöschte Stashes finden |
| Viele alte Stashes | Beschreibung mit `-m` vergeben und regelmäßig `git stash list` aufräumen |

### Stash vs. Commit

Stash ist für **kurzfristiges** Zwischenspeichern gedacht. Für längere Arbeit ist ein WIP-Commit auf einem eigenen Branch sicherer.

---

## Tag 32 – Git Rebase

**Rebase** setzt die Commits eines Branches auf eine **neue Basis**. Das Ergebnis ist eine **lineare Historie** ohne Merge-Commit.

```text
Vorher:     A---B---E---F   main
                 \
                  C---D     feature

Nach "git rebase main" auf feature:

            A---B---E---F   main
                         \
                          C'---D'   feature
```

`C'` und `D'` sind **neue Commits** mit gleichem Inhalt, aber anderen IDs.

### Grundbefehle

```bash
git switch feature
git rebase main                     # feature auf aktuellen main aufsetzen

# Danach in main übernehmen (Fast-Forward)
git switch main
git merge feature
```

### Konflikte beim Rebase

```bash
git rebase main
# CONFLICT ...

git status                          # Konfliktdateien ansehen
# Datei bearbeiten, Marker entfernen
git add datei.txt
git rebase --continue               # nächsten Commit anwenden

git rebase --skip                   # diesen Commit überspringen
git rebase --abort                  # alles abbrechen, Zustand wie vorher
```

### Interaktives Rebase: Historie aufräumen

```bash
git rebase -i HEAD~4                # letzte 4 Commits bearbeiten
git rebase -i main                  # alle Commits seit Abzweigung von main
```

Im Editor erscheint eine Liste:

```text
pick a1b2c3d Login-Formular hinzugefügt
pick b2c3d4e Tippfehler korrigiert
pick c3d4e5f Noch ein Tippfehler
pick d4e5f6a Validierung ergänzt
```

| Befehl | Wirkung |
|---|---|
| `pick` | Commit unverändert übernehmen |
| `reword` | Commit-Nachricht ändern |
| `edit` | Anhalten, um den Commit zu verändern |
| `squash` | Mit vorherigem Commit verschmelzen (Nachrichten werden kombiniert) |
| `fixup` | Wie squash, verwirft aber die Nachricht |
| `drop` | Commit löschen |

Beispiel: Tippfehler-Commits in den ersten Commit einbinden:

```text
pick a1b2c3d Login-Formular hinzugefügt
fixup b2c3d4e Tippfehler korrigiert
fixup c3d4e5f Noch ein Tippfehler
pick d4e5f6a Validierung ergänzt
```

Reihenfolge der Zeilen ändern = Reihenfolge der Commits ändern.

### Rebase beim Pull

```bash
git pull --rebase                   # statt Merge-Commit beim Holen
git config --global pull.rebase true
```

### Feature-Branch auf dem Laufenden halten

```bash
git fetch origin
git rebase origin/main
git push --force-with-lease         # nötig, da Historie umgeschrieben wurde
```

### Merge vs. Rebase

| | Merge | Rebase |
|---|---|---|
| Historie | Spiegelt tatsächlichen Verlauf, Merge-Commit | Linear und aufgeräumt |
| Commits | Bleiben unverändert | Werden neu erzeugt (neue IDs) |
| Konflikte | Einmal am Ende | Möglicherweise pro Commit |
| Geteilte Branches | **Sicher** | **Gefährlich** |

### Goldene Regel

> **Niemals Commits rebasen, die bereits auf einem geteilten Remote liegen und von anderen genutzt werden.** Rebase schreibt die Historie um, andere Entwickler bekommen sonst Konflikte und doppelte Commits.

### Rebase rückgängig machen

```bash
git reflog
git reset --hard HEAD@{5}           # Stand vor dem Rebase wiederherstellen
```

### Weitere Variante: --onto

Einen Teil eines Branches auf eine andere Basis verschieben:

```bash
git rebase --onto main alt-basis feature
```

---

## Tag 33 – Merge-Konflikte lösen

Ein **Konflikt** entsteht, wenn Git Änderungen nicht automatisch zusammenführen kann, typischerweise wenn beide Branches **dieselbe Zeile** verändert haben, oder wenn eine Datei auf einer Seite gelöscht und auf der anderen geändert wurde.

### Konflikt erkennen

```bash
git merge feature
# Auto-merging index.html
# CONFLICT (content): Merge conflict in index.html
# Automatic merge failed; fix conflicts and then commit the result.

git status
# Unmerged paths:
#   both modified:   index.html
```

### Konfliktmarker

```text
<<<<<<< HEAD
<h1>Willkommen bei uns</h1>
=======
<h1>Herzlich willkommen</h1>
>>>>>>> feature
```

| Marker | Bedeutung |
|---|---|
| `<<<<<<< HEAD` | Beginn: Version des **aktuellen** Branches |
| `=======` | Trenner |
| `>>>>>>> feature` | Ende: Version des **einzumergenden** Branches |

### Schritt für Schritt lösen

1. `git status` ausführen und betroffene Dateien notieren
2. Datei öffnen, gewünschte Version wählen oder beide kombinieren
3. **Alle Marker** (`<<<<<<<`, `=======`, `>>>>>>>`) entfernen
4. Datei mit `git add` als gelöst markieren
5. Merge abschließen

```bash
vim index.html
git add index.html
git commit                           # Standard-Merge-Nachricht übernehmen
git push
```

### Hilfsmittel

```bash
git diff                             # verbleibende Konflikte anzeigen
git diff --name-only --diff-filter=U # nur Dateien mit ungelösten Konflikten
git log --merge -p datei.txt         # Commits, die am Konflikt beteiligt sind
git mergetool                        # grafisches Merge-Tool (z. B. vimdiff, meld)
git config --global merge.tool vimdiff
git config --global merge.conflictstyle diff3     # zeigt zusätzlich die gemeinsame Basis
```

### Eine Seite komplett bevorzugen

```bash
git checkout --ours   datei.txt      # Version des aktuellen Branches
git checkout --theirs datei.txt      # Version des einzumergenden Branches
git add datei.txt

# Für den ganzen Merge
git merge -X ours feature
git merge -X theirs feature
```

> Beim **Rebase** sind `ours` und `theirs` vertauscht: `ours` ist der Branch, auf den aufgesetzt wird, `theirs` sind die eigenen Commits.

### Abbrechen

```bash
git merge --abort
git rebase --abort
git cherry-pick --abort
```

### Konflikt bei gelöschter Datei

```bash
# "deleted by us" / "deleted by them"
git add datei.txt            # Datei behalten
git rm datei.txt             # Löschung übernehmen
```

### Konflikte im Pull Request

Zeigt die Plattform "This branch has conflicts", gibt es zwei Wege:

```bash
# Weg 1: Ziel-Branch in den Feature-Branch mergen
git switch feature
git fetch origin
git merge origin/main
# Konflikte lösen, committen, pushen

# Weg 2: Feature-Branch auf den Ziel-Branch rebasen
git rebase origin/main
git push --force-with-lease
```

### Konflikte vermeiden

- Branches **kurzlebig** halten und häufig mit dem Hauptzweig synchronisieren
- Kleine, fokussierte Commits
- Absprache im Team, wer woran arbeitet
- Einheitliche Formatierung (Linter, `.editorconfig`), damit keine Whitespace-Konflikte entstehen
- Keine generierten Dateien (Build-Artefakte, Lockfiles manuell zusammenführen) ohne Plan committen

### Nach dem Lösen prüfen

```bash
grep -rn '<<<<<<<\|>>>>>>>' .        # keine Marker vergessen?
git diff --check                     # findet verbliebene Marker und Whitespace-Fehler
# Projekt bauen/Tests laufen lassen, bevor gepusht wird
```

---

## Tag 34 – Git Hooks

**Hooks** sind Skripte, die Git bei bestimmten Ereignissen automatisch ausführt, z. B. vor einem Commit oder nach einem Push. Sie liegen in `.git/hooks/` und müssen **ausführbar** sein.

> **Hinweis:** In der Kursstruktur ist für Tag 34 nur eine HTML-Seite (Lab-Aufgabe) ohne Video vorhanden. Dieser Abschnitt erklärt daher die allgemeinen Konzepte und ein typisches Beispiel.

### Hooks anzeigen

```bash
ls -l .git/hooks/
# applypatch-msg.sample  commit-msg.sample  post-update.sample
# pre-commit.sample      pre-push.sample    pre-rebase.sample  ...
```

Die Endung `.sample` entfernen (und ausführbar machen), um einen Hook zu aktivieren.

### Client-seitige Hooks (lokales Repository)

| Hook | Zeitpunkt | Typischer Einsatz |
|---|---|---|
| `pre-commit` | Vor dem Commit | Linter, Tests, Formatierung prüfen |
| `prepare-commit-msg` | Vor dem Editor für die Commit-Nachricht | Standardtext einfügen |
| `commit-msg` | Nach Eingabe der Nachricht | Nachrichtenformat prüfen |
| `post-commit` | Nach dem Commit | Benachrichtigung |
| `pre-push` | Vor dem Push | Tests ausführen |
| `post-checkout` / `post-merge` | Nach Branch-Wechsel/Merge | Abhängigkeiten aktualisieren |

### Server-seitige Hooks (Bare Repository, siehe Tag 21)

| Hook | Zeitpunkt | Typischer Einsatz |
|---|---|---|
| `pre-receive` | Vor Annahme eines Pushs | Richtlinien durchsetzen, Push ablehnen |
| `update` | Pro Branch beim Push | Branch-spezifische Regeln |
| `post-receive` | Nach erfolgreichem Push | Deployment, Benachrichtigung |
| `post-update` | Nach Aktualisierung der Referenzen | Tags setzen, Mirror aktualisieren |

### Beispiel 1: pre-commit (Datei `.git/hooks/pre-commit`)

```bash
#!/bin/bash
# Verhindert Commits mit TODO-Markierungen
if git diff --cached | grep -n "TODO"; then
    echo "Fehler: Commit enthält TODO. Bitte zuerst erledigen."
    exit 1
fi
exit 0
```

```bash
chmod +x .git/hooks/pre-commit
```

Ein **Exit-Code ungleich 0** bricht die Aktion ab.

### Beispiel 2: commit-msg (Nachrichtenformat erzwingen)

```bash
#!/bin/bash
MSG_FILE="$1"
if ! grep -qE "^(feat|fix|docs|chore|refactor|test): .{5,}" "$MSG_FILE"; then
    echo "Commit-Nachricht muss mit 'feat:', 'fix:', 'docs:' usw. beginnen."
    exit 1
fi
```

### Beispiel 3: post-update auf dem Server (Release-Tag setzen)

Datei `/opt/project.git/hooks/post-update`:

```bash
#!/bin/bash
# Nach jedem Push auf master einen Release-Tag mit Datum anlegen
cd /opt/project.git || exit 1
TAG="release-$(date +%F)"
if git rev-parse --verify refs/heads/master >/dev/null 2>&1; then
    git tag -f "$TAG" master
fi
```

```bash
chmod +x /opt/project.git/hooks/post-update
```

### Beispiel 4: post-receive (Deployment)

```bash
#!/bin/bash
TARGET="/var/www/html"
GIT_DIR="/opt/project.git"
git --work-tree="$TARGET" --git-dir="$GIT_DIR" checkout -f main
```

### Hooks im Team teilen

`.git/hooks` wird **nicht** mit dem Repository versioniert. Lösung: Hooks in einem Projektordner ablegen und Git darauf zeigen lassen:

```bash
mkdir .githooks
cp pre-commit .githooks/
chmod +x .githooks/*
git config core.hooksPath .githooks
```

### Hooks umgehen

```bash
git commit --no-verify
git push --no-verify
```

> Client-seitige Hooks sind nur eine Hilfe, keine Sicherheitsgarantie: Jeder kann sie umgehen. Verbindliche Regeln gehören in **server-seitige Hooks** oder in CI/CD und Branch Protection.

### Fehlersuche

| Problem | Ursache / Lösung |
|---|---|
| Hook wird nicht ausgeführt | Datei nicht ausführbar (`chmod +x`), Name falsch (keine Endung), falsches Verzeichnis |
| `bad interpreter` | Shebang falsch oder Windows-Zeilenenden: `dos2unix` |
| Hook läuft, bricht aber unerwartet ab | Exit-Code prüfen, mit `bash -x .git/hooks/pre-commit` debuggen |
| Server-Hook funktioniert nicht | Rechte für den Git-Benutzer, SELinux-Kontext, richtiges Bare-Repo-Verzeichnis |

---

## Tag 35 – Docker installieren und Dienst starten

**Docker** führt Anwendungen in **Containern** aus: leichtgewichtige, isolierte Umgebungen, die alle Abhängigkeiten mitbringen.

### Begriffe

| Begriff | Bedeutung |
|---|---|
| **Image** | Unveränderliche Vorlage (Anwendung + Abhängigkeiten) |
| **Container** | Laufende Instanz eines Images |
| **Docker Engine / Daemon** (`dockerd`) | Dienst, der Container verwaltet |
| **Registry** | Ablage für Images (z. B. Docker Hub) |
| **Dockerfile** | Bauanleitung für ein Image |

### Installation auf RHEL / Rocky / Alma / CentOS

```bash
# Alte Pakete entfernen (falls vorhanden)
sudo dnf remove -y docker docker-client docker-common docker-engine podman-docker

# Repository hinzufügen
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Docker-Pakete installieren
sudo dnf install -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin
```

### Installation auf Debian / Ubuntu

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin
```

> Für Debian in der URL `linux/debian` statt `linux/ubuntu` verwenden. Im Zweifel die aktuelle Anleitung unter docs.docker.com/engine/install prüfen.

### Dienst starten und aktivieren

```bash
sudo systemctl start docker
sudo systemctl enable docker           # Start beim Booten
sudo systemctl enable --now docker     # beides in einem Schritt

systemctl status docker
```

### Installation prüfen

```bash
docker --version
sudo docker info
sudo docker run hello-world
```

Meldet `hello-world` "Hello from Docker!", funktioniert die Installation.

### Docker ohne `sudo` nutzen

```bash
sudo usermod -aG docker $USER
newgrp docker                          # oder abmelden und neu anmelden
docker ps
```

> ⚠️ Mitglieder der Gruppe `docker` haben praktisch **Root-Rechte** auf dem Host. Nur vertrauenswürdige Benutzer aufnehmen.

### Erste Befehle

```bash
docker pull nginx                      # Image laden
docker images                          # lokale Images
docker run -d --name web -p 8080:80 nginx
docker ps                              # laufende Container
docker ps -a                           # alle Container
docker logs web
docker exec -it web bash               # Shell im Container
docker stop web
docker start web
docker rm web                          # Container löschen
docker rmi nginx                       # Image löschen
```

| Option | Bedeutung |
|---|---|
| `-d` | Im Hintergrund (detached) |
| `-p 8080:80` | Host-Port 8080 auf Container-Port 80 |
| `--name` | Eigener Containername |
| `-e VAR=wert` | Umgebungsvariable |
| `-v /host:/container` | Volume/Bind-Mount |
| `--restart unless-stopped` | Automatischer Neustart |

### Docker im Alltag aufräumen

```bash
docker system df                       # Speicherverbrauch
docker system prune                    # ungenutzte Container, Netzwerke, Images
docker volume prune
```

### Firewall und Ports

Mit `-p` veröffentlichte Ports werden von Docker über **iptables** freigegeben und umgehen unter Umständen `firewalld`/`ufw`-Regeln. Mit `-p 127.0.0.1:8080:80` kann ein Port gezielt nur lokal gebunden werden.

### Troubleshooting

```bash
sudo journalctl -u docker -n 50
sudo systemctl status docker
```

| Problem | Ursache / Lösung |
|---|---|
| `Cannot connect to the Docker daemon` | Dienst läuft nicht: `systemctl start docker` |
| `permission denied ... docker.sock` | Benutzer nicht in der Gruppe `docker`, oder `sudo` verwenden |
| Paketkonflikt mit `podman` (RHEL) | Konfliktpakete entfernen (siehe oben) |
| `port is already allocated` | Port belegt: `ss -tulpn \| grep 8080` |
| Pull-Fehler / Timeout | Netzwerk, DNS oder Proxy prüfen |
| SELinux blockiert Volumes | Volume mit `:z` bzw. `:Z` einbinden: `-v /data:/data:Z` |

### Konfiguration

```text
/etc/docker/daemon.json      # Daemon-Konfiguration (z. B. Logging, Registry-Mirror)
/var/lib/docker/             # Images, Container, Volumes
```

Nach Änderungen an `daemon.json`:

```bash
sudo systemctl restart docker
```

---

## Cheat Sheet

| Thema | Wichtigste Befehle |
|---|---|
| Pull Request | `git push -u origin <branch>`, PR in Plattform, `gh pr create/list/merge` |
| Hard Reset | `git reset --hard <commit>`, `git reset --hard origin/main`, `git reflog` |
| Stash | `git stash push -m`, `git stash list`, `git stash pop/apply`, `git stash -u` |
| Rebase | `git rebase main`, `git rebase -i HEAD~N`, `--continue/--abort/--skip` |
| Konflikte | `git status`, Marker entfernen, `git add`, `git commit`, `git merge --abort` |
| Hooks | `.git/hooks/`, `chmod +x`, `core.hooksPath`, Exit-Code ≠ 0 bricht ab |
| Docker | `systemctl enable --now docker`, `docker run hello-world`, `usermod -aG docker` |

### Entscheidungshilfe: Welches Git-Werkzeug wann?

| Situation | Werkzeug |
|---|---|
| Änderungen kurz beiseitelegen | `git stash` |
| Fehler in **bereits gepushten** Commits beheben | `git revert` |
| Lokale, ungepushte Commits verwerfen | `git reset --hard` |
| Historie vor dem PR aufräumen | `git rebase -i` |
| Feature-Branch aktualisieren | `git rebase origin/main` oder `git merge origin/main` |
| Einzelnen Commit übernehmen | `git cherry-pick` |
| Änderungen in den Hauptzweig bringen | Pull Request + Merge |

### Docker: Wichtigste Dateien und Pfade

| Pfad | Inhalt |
|---|---|
| `/var/run/docker.sock` | Socket des Docker-Daemons |
| `/etc/docker/daemon.json` | Daemon-Konfiguration |
| `/var/lib/docker/` | Daten (Images, Container, Volumes) |

---

## Fazit

Dieser Abschnitt erweitert das Git-Wissen um die Werkzeuge für **professionelle Teamarbeit**: **Pull Requests** sichern die Qualität, **Stash** und **Hard Reset** helfen beim lokalen Arbeiten, **Rebase** hält die Historie sauber, **Konfliktlösung** gehört zum Alltag und **Hooks** automatisieren Prüfungen und Abläufe. Mit **Docker** beginnt zusätzlich der Einstieg in die Container-Welt. Die wichtigste Regel bleibt: Historie, die andere schon haben, wird nicht umgeschrieben (`revert` statt `reset`, kein Rebase auf geteilten Branches).
