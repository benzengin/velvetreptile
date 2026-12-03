---
title: "Git, GitHub & Environment Management"
date: 2026-12-03 09:30:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [git, github, branching, environment-variables, dotenv, devops]
mermaid: true
---

> **TL;DR:** Git sorgt für lückenlose Versionskontrolle und ermöglicht über Branching-Workflows sauberes Arbeiten im Team sowie automatisierte CI/CD-Trigger auf GitHub. Environment Management trennt sensiblen Konfigurationscode (API-Keys, DB-URLs) strikt vom Quellcode.

---

## 1. Git Grundlagen & Workflow

Git verwaltet Änderungen in drei lokalen Bereichen, bevor sie auf ein Remote-Repository (wie GitHub) übertragen werden:

```mermaid
flowchart LR
    WD["Working Directory<br/>(Lokale Dateien)"] -->|"git add"| SA["Staging Area<br/>(Index)"]
    SA -->|"git commit"| LR["Local Repository<br/>(.git History)"]
    LR -->|"git push"| RR["Remote Repository<br/>(GitHub)"]
    RR -->|"git pull / fetch"| WD
```

### Basis-Befehle (Cheat-Sheet)

```bash
# Repository initialisieren oder klonen
git init
git clone git@github.com:username/projekt.git

# Status prüfen & Änderungen vormerken
git status
git diff                        # Unstaged Änderungen anzeigen
git add index.js                # Einzelne Datei stagen
git add .                       # Alle Änderungen stagen

# Commit erstellen & hochladen
git commit -m "feat: add user authentication"
git push origin main

# Änderungen vom Server holen
git fetch origin                # Nur Metadaten/Commits laden (noch nicht mergen)
git pull origin main            # Fetch + Merge in aktuellen Branch
```

---

## 2. Branching, Merging & Pull Requests (GitHub)

In DevOps-Workflows wird niemals direkt auf `main` entwickelt. Stattdessen nutzt man Feature-Branches und Pull Requests (PRs) als Qualitäts-Gate (hier greifen später auch CI-Checks).

### Branch- & Merge-Befehle

```bash
git branch                      # Lokale Branches anzeigen
git checkout -b feature/login   # Neuen Branch erstellen & direkt wechseln
# (Alternativ modern: git switch -c feature/login)

# Änderungen auf main zusammenführen
git switch main
git pull origin main
git merge feature/login

# Branch nach erfolgreichem Merge aufräumen
git branch -d feature/login
git push origin --delete feature/login
```

### Merge vs. Rebase (Kurzvergleich)

| Strategie | Funktionsweise | Wann nutzen? |
| :--- | :--- | :--- |
| **`git merge`** | Erstellt einen neuen Merge-Commit und erhält die exakte Historie. | Standard für Pull Requests und gemeinsame Branches. |
| **`git rebase`** | Hängt eigene Commits sauber an die Spitze des Ziel-Branches an (lineare Historie). | Lokal auf eigenen Feature-Branches, **bevor** man einen PR öffnet. |

> **Goldene Regel:** Führe niemals ein `git rebase` auf öffentlichen Branches aus, auf denen bereits andere Teammitglieder arbeiten (wie `main`).

### Änderungen rückgängig machen & Zwischenspeichern

```bash
git stash                       # Ungespeicherte Änderungen temporär parken
git stash pop                   # Geparkte Änderungen wiederherstellen

git restore datei.txt           # Lokale Änderungen verwerfen
git reset --soft HEAD~1         # Letzten Commit rückgängig machen, Änderungen bleiben staged
git revert <commit-hash>        # Erstellt einen neuen Gegen-Commit (sicher für main!)
```

---

## 3. GitHub Essentials für DevOps

* **SSH-Authentifizierung:** Statt Passwort/Token bei jedem Push nutzt man ein SSH-Schlüsselpaar (`ssh-keygen -t ed25519 -C "email@example.com"`), dessen Public Key (`~/.ssh/id_ed25519.pub`) in GitHub hinterlegt wird.
* **Pull Requests (PRs):** Zentrale Stelle für Code Reviews und automatisierte CI-Checks (Linting, Tests, Build), bevor Code gemerged werden darf.
* **Branch Protection Rules:** Einstellungen auf GitHub (`Settings -> Branches`), die direkte Pushes auf `main` verbieten und mindestens 1 Review sowie bestandene CI-Checks erzwingen.
* **`.gitignore`:** Datei im Projekt-Root, die verhindert, dass Build-Artefakte, Dependencies oder Secrets im Repo landen:
  ```gitignore
  node_modules/
  dist/
  .env
  .env.local
  *.log
  ```

---

## 4. Environment Management (Umgebungsvariablen)

Eine Anwendung läuft in verschiedenen Umgebungen (**Development**, **Staging**, **Production**), die unterschiedliche Datenbanken, Ports oder API-Keys nutzen. Diese Werte gehören **niemals hartcodiert in den Quellcode** (12-Factor-App-Prinzip).

### Aufbau einer `.env`-Datei

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgres://user:secretpassword@localhost:5432/appdb
JWT_SECRET=super-geheimer-schluessel
```

### Best Practices für Secrets & Environments

1. **`.env` niemals committen:** Immer sofort in die `.gitignore` eintragen.
2. **`.env.example` bereitstellen:** Eine Vorlage ohne echte Passwörter ins Git-Repo einchecken, damit andere Entwickler wissen, welche Variablen benötigt werden:
   ```env
   NODE_ENV=development
   PORT=3000
   DATABASE_URL=postgres://user:password@localhost:5432/dbname
   JWT_SECRET=change_me
   ```
3. **Umgebungsvariablen in der Shell setzen (Linux/macOS):**
   ```bash
   export PORT=8080            # Variable für aktuelle Session & Subprozesse setzen
   printenv PORT               # Wert einer Variable prüfen
   ```
4. **In CI/CD & Cloud:** Auf GitHub Actions, Docker oder AWS werden keine `.env`-Dateien hochgeladen, sondern die Variablen über **GitHub Secrets**, Docker-Flags (`-e`) oder Cloud-Secret-Manager injiziert.

---

## 5. Typische Stolperfallen & Debugging

* **`.env` versehentlich auf GitHub gepusht:**
  Es reicht nicht, die Datei im nächsten Commit zu löschen – sie bleibt in der Git-Historie sichtbar!
  *Sofortmaßnahme:* Alle darin enthaltenen Passwörter/API-Keys sofort rotieren (neu generieren) und erst danach die Datei aus der Git-Historie entfernen (`git rm --cached .env`).
* **`.gitignore` greift nicht bei bereits getrackten Dateien:**
  Wenn eine Datei schon einmal committed wurde, ignoriert Git sie trotz Eintrag in `.gitignore` weiter.
  *Lösung:* Aus dem Git-Index entfernen (lokale Datei bleibt erhalten):
  ```bash
  git rm --cached dateiname
  git commit -m "chore: stop tracking file"
  ```
* **Merge-Konflikte lösen:**
  Git markiert Konflikte in der Datei mit `<<<<<<< HEAD`, `=======` und `>>>>>>> branch-name`. Gewünschten Code behalten, Marker löschen, dann `git add <datei>` und `git commit`.

---

**Vorheriger Teil:** *Teil 1 – DevOps Grundlagen: Lifecycle, Linux & Shell Scripting*  
**Weiter zu Teil 3:** *Container-Basics: Docker & Docker Compose*