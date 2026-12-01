---
title: "Introduction & Linux Basics – Tag 1 bis 7: Benutzer, SSH, Berechtigungen, SELinux, Cron"
date: 2026-12-01
tags: [linux, sysadmin, ssh, selinux, cron, benutzerverwaltung, berechtigungen]
---

# Introduction & Linux Basics – Tag 1 bis 7

Dieser Artikel fasst den Einstieg in den Kurs **100 Days of DevOps** zusammen (Modul 1: Introduction and Linux Basics) und dient als Nachschlagewerk. Er ist der Start einer Artikelreihe:

1. **Tag 1–7: Linux Basics (dieser Artikel)**
2. Tag 8–14: System Administration
3. Tag 15–21: Web Server & Datenbanken
4. Tag 22–28: Git Basics

> **Hinweis:** Befehle sind für RHEL/Rocky/Alma/CentOS und Debian/Ubuntu angegeben, wo es Unterschiede gibt. Benutzernamen, Hostnamen und Pfade sind Beispiele. Änderungen an Benutzern, SSH und SELinux erfordern `root` oder `sudo`.

## Inhaltsverzeichnis

1. [Tag 1 – Benutzer mit Non-Interactive Shell anlegen](#tag-1--benutzer-mit-non-interactive-shell-anlegen)
2. [Tag 2 – Temporärer Benutzer mit Ablaufdatum](#tag-2--temporärer-benutzer-mit-ablaufdatum)
3. [Tag 3 – Root-SSH-Zugriff absichern](#tag-3--root-ssh-zugriff-absichern)
4. [Tag 4 – Ausführungsrechte für Skripte](#tag-4--ausführungsrechte-für-skripte)
5. [Tag 5 – SELinux installieren und konfigurieren](#tag-5--selinux-installieren-und-konfigurieren)
6. [Tag 6 – Cron Job erstellen](#tag-6--cron-job-erstellen)
7. [Tag 7 – SSH-Authentifizierung mit Schlüsseln](#tag-7--ssh-authentifizierung-mit-schlüsseln)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 1 – Benutzer mit Non-Interactive Shell anlegen

Manche Benutzerkonten (Service- oder Backup-Accounts) sollen **sich nicht interaktiv anmelden** können. Dafür bekommen sie statt `/bin/bash` eine **Non-Interactive Shell**, z. B. `/sbin/nologin`.

### Benutzer anlegen

```bash
sudo useradd -s /sbin/nologin svc_backup
# Debian/Ubuntu: /usr/sbin/nologin

# Mit Home-Verzeichnis und Kommentar
sudo useradd -m -s /sbin/nologin -c "Backup Service" svc_backup

# Systembenutzer (UID im Systembereich, kein Home)
sudo useradd -r -s /sbin/nologin svc_app
```

### Prüfen

```bash
id svc_backup
getent passwd svc_backup
grep svc_backup /etc/passwd
# svc_backup:x:1001:1001:Backup Service:/home/svc_backup:/sbin/nologin

sudo su - svc_backup
# This account is currently not available.
```

### Shell eines bestehenden Benutzers ändern

```bash
sudo usermod -s /sbin/nologin username
sudo chsh -s /sbin/nologin username
```

### Verfügbare Shells und Unterschied

```bash
cat /etc/shells
```

| Shell | Verhalten |
|---|---|
| `/bin/bash` | Normale interaktive Anmeldung |
| `/sbin/nologin` | Verweigert Login mit Hinweis „This account is currently not available“ |
| `/bin/false` | Verweigert Login ohne Meldung (Exit-Code 1) |

> **Wichtig:** `nologin` verhindert nur die **Shell-Anmeldung**. Dienste, die unter diesem Benutzer laufen (z. B. per systemd `User=`), funktionieren weiterhin. Auch `sudo -u svc_backup <befehl>` kann Befehle ausführen.

### Nützliche Dateien

| Datei | Inhalt |
|---|---|
| `/etc/passwd` | Benutzerkonten (Name, UID, GID, Home, Shell) |
| `/etc/shadow` | Passwort-Hashes und Ablaufinfos |
| `/etc/group` | Gruppen |
| `/etc/login.defs` | Standardwerte für `useradd` |

### Benutzer löschen

```bash
sudo userdel svc_backup         # Benutzer entfernen
sudo userdel -r svc_backup      # inkl. Home und Mail-Spool
```

---

## Tag 2 – Temporärer Benutzer mit Ablaufdatum

Für Praktikanten, Auditoren oder externe Dienstleister legt man Konten an, die **automatisch ablaufen**.

### Benutzer mit Ablaufdatum anlegen

```bash
sudo useradd -e 2026-12-31 tempuser
sudo passwd tempuser
```

Das Datum hat das Format `YYYY-MM-DD`. Ab diesem Tag ist das **Konto gesperrt**.

### Ablauf prüfen

```bash
sudo chage -l tempuser
```

Ausgabe (gekürzt):

```text
Last password change                : Dec 01, 2026
Password expires                    : never
Account expires                     : Dec 31, 2026
```

### Ablaufdatum nachträglich ändern

```bash
sudo usermod -e 2027-01-31 tempuser     # neues Datum
sudo chage -E 2027-01-31 tempuser       # dasselbe mit chage
sudo chage -E -1 tempuser               # Ablauf entfernen (nie)
```

### Konto vs. Passwort: Der Unterschied

| Option | Wirkung |
|---|---|
| **Account expiry** (`-e` / `chage -E`) | Das ganze Konto wird gesperrt |
| **Password expiry** (`chage -M`) | Passwort muss nach X Tagen geändert werden |

### Passwortrichtlinie mit chage

```bash
sudo chage -M 90 -m 7 -W 14 tempuser
# -M max. Tage gültig   -m min. Tage zwischen Änderungen   -W Warnung X Tage vorher
sudo chage -d 0 tempuser                 # Passwortänderung beim nächsten Login erzwingen
```

### Konto sperren und entsperren

```bash
sudo usermod -L tempuser         # sperren (lock)
sudo usermod -U tempuser         # entsperren (unlock)
sudo passwd -l tempuser          # Alternative
sudo passwd -u tempuser
```

### Aufräumen nach Ablauf

```bash
sudo userdel -r tempuser
```

---

## Tag 3 – Root-SSH-Zugriff absichern

Direkter SSH-Login als `root` ist ein hohes Risiko: Der Benutzername ist bekannt, Angreifer müssen nur das Passwort erraten. Best Practice: **Root-Login per SSH deaktivieren** und stattdessen mit einem normalen Benutzer + `sudo` arbeiten.

> ⚠️ **Wichtig:** Erst einen normalen Benutzer mit `sudo`-Rechten anlegen und dessen Login testen. Danach Root-Login deaktivieren. Die bestehende SSH-Sitzung offen lassen, bis der Test erfolgreich war.

### Vorbereitung: Admin-Benutzer anlegen

```bash
sudo useradd -m -G wheel admin       # RHEL-Familie (Gruppe: wheel)
# Debian/Ubuntu: sudo useradd -m -G sudo -s /bin/bash admin
sudo passwd admin
```

### SSH-Konfiguration anpassen

Datei `/etc/ssh/sshd_config`:

```text
PermitRootLogin no
```

Mögliche Werte:

| Wert | Bedeutung |
|---|---|
| `yes` | Root darf sich per SSH anmelden (unsicher) |
| `no` | Root-Login komplett verboten |
| `prohibit-password` | Root nur mit SSH-Key, nicht mit Passwort |
| `forced-commands-only` | Root nur für fest vorgegebene Befehle |

### Konfiguration prüfen und neu laden

```bash
sudo sshd -t                          # Syntaxprüfung (keine Ausgabe = OK)
sudo systemctl reload sshd            # Debian/Ubuntu: ssh statt sshd
sudo sshd -T | grep -i permitrootlogin   # tatsächlich aktive Einstellung
```

### Testen

```bash
ssh root@server        # -> Permission denied
ssh admin@server       # -> funktioniert
sudo -i                # danach bei Bedarf Root-Rechte holen
```

### Weitere sinnvolle Härtungen

```text
PasswordAuthentication no        # nur Key-Login (erst nach Key-Setup, siehe Tag 7)
MaxAuthTries 3
LoginGraceTime 30
AllowUsers admin devops          # nur bestimmte Benutzer zulassen
Port 2222                        # optional: anderer Port (Firewall/SELinux anpassen)
```

### Fehlersuche

```bash
sudo journalctl -u sshd -n 50
sudo tail -f /var/log/secure             # RHEL-Familie
sudo tail -f /var/log/auth.log           # Debian/Ubuntu
```

---

## Tag 4 – Ausführungsrechte für Skripte

Damit ein Skript direkt gestartet werden kann (`./script.sh`), braucht es das **Execute-Bit** und eine korrekte **Shebang**-Zeile.

### Berechtigungen verstehen

```text
-rwxr-xr--  1 alice dev  120 Dec  1 10:00 script.sh
 │└┬┘└┬┘└┬┘
 │ │  │  └── Others (Rest):  r--  = 4
 │ │  └───── Group:          r-x  = 5
 │ └──────── Owner:          rwx  = 7
 └────────── Dateityp (- Datei, d Verzeichnis, l Link)
```

| Recht | Datei | Verzeichnis | Zahl |
|---|---|---|---|
| `r` | lesen | Inhalt auflisten | 4 |
| `w` | ändern | Dateien anlegen/löschen | 2 |
| `x` | ausführen | hineinwechseln (`cd`) | 1 |

### Ausführungsrecht setzen

```bash
chmod +x script.sh               # für alle
chmod u+x script.sh              # nur für den Besitzer
chmod 755 script.sh              # rwxr-xr-x (Standard für Skripte)
chmod 750 script.sh              # rwxr-x--- (Others ausgeschlossen)
chmod -R 755 /opt/scripts        # rekursiv
```

### Symbolische Schreibweise

```bash
chmod u+x,g+x,o-rwx script.sh
chmod a+r datei.txt              # a = alle
chmod g-w datei.txt
```

### Besitzer ändern

```bash
sudo chown alice script.sh
sudo chown alice:dev script.sh
sudo chown -R alice:dev /opt/scripts
sudo chgrp dev script.sh
```

### Skript vorbereiten und ausführen

```bash
cat > hello.sh << 'EOF'
#!/bin/bash
echo "Hallo von $(hostname)"
EOF

chmod +x hello.sh
./hello.sh
```

### Typische Fehler

| Meldung | Ursache / Lösung |
|---|---|
| `Permission denied` | Execute-Bit fehlt: `chmod +x` |
| `bad interpreter: No such file or directory` | Shebang falsch oder Windows-Zeilenenden: `dos2unix script.sh` |
| `command not found` | Skript liegt nicht im `PATH`: `./script.sh` oder vollen Pfad nutzen |
| Ausführen trotz `x` nicht möglich | Dateisystem mit `noexec` gemountet: `mount \| grep noexec` |

### Skripte auch ohne Execute-Bit starten

```bash
bash script.sh
```

### Spezialrechte

| Recht | Befehl | Wirkung |
|---|---|---|
| SUID | `chmod u+s datei` | Programm läuft mit Rechten des Besitzers |
| SGID | `chmod g+s verzeichnis` | Neue Dateien erben die Gruppe |
| Sticky Bit | `chmod +t verzeichnis` | Nur Besitzer darf Dateien löschen (z. B. `/tmp`) |

### Standardrechte neuer Dateien: umask

```bash
umask            # z. B. 0022 -> neue Dateien 644, Verzeichnisse 755
umask 027        # neue Dateien 640, Verzeichnisse 750
```

---

## Tag 5 – SELinux installieren und konfigurieren

**SELinux** (Security-Enhanced Linux) ist ein **Mandatory Access Control**-System im Kernel. Es ergänzt die klassischen Dateirechte: Selbst wenn ein Prozess laut `chmod` Zugriff hätte, kann SELinux ihn verbieten. Standard bei RHEL, Rocky, Alma, CentOS und Fedora.

### Installation (falls nicht vorhanden)

```bash
sudo dnf install -y selinux-policy selinux-policy-targeted \
    policycoreutils policycoreutils-python-utils setools-console
```

### Modi

| Modus | Verhalten |
|---|---|
| `Enforcing` | Regeln werden durchgesetzt, Verstöße blockiert und geloggt |
| `Permissive` | Verstöße werden nur geloggt, nicht blockiert (zum Testen) |
| `Disabled` | SELinux ist aus |

### Status prüfen

```bash
getenforce
sestatus
```

### Modus wechseln

```bash
# Temporär (bis zum Neustart)
sudo setenforce 0       # Permissive
sudo setenforce 1       # Enforcing

# Dauerhaft: /etc/selinux/config
SELINUX=enforcing        # enforcing | permissive | disabled
SELINUXTYPE=targeted
```

> ⚠️ Wechsel von `disabled` zu `enforcing` erfordert ein vollständiges **Relabeling** beim nächsten Boot:
>
> ```bash
> sudo touch /.autorelabel
> sudo reboot
> ```
>
> Dauert je nach Dateisystem einige Minuten. Zuerst auf `permissive` stellen und Logs prüfen, ist der sicherere Weg.

### Security-Kontexte

```bash
ls -Z /var/www/html
ps -eZ | grep httpd
id -Z
```

Format: `user:role:type:level`, in der Praxis ist meist der **Type** entscheidend:

```text
system_u:object_r:httpd_sys_content_t:s0  index.html
```

### Kontext anpassen

```bash
# Temporär ändern
sudo chcon -t httpd_sys_content_t /srv/www/index.html

# Dauerhaft festlegen (überlebt Relabeling)
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/www(/.*)?"
sudo restorecon -Rv /srv/www

# Standardkontext wiederherstellen
sudo restorecon -Rv /var/www/html
```

### Booleans (Schalter für Richtlinien)

```bash
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on        # -P = dauerhaft
sudo setsebool -P httpd_can_network_connect_db on
sudo setsebool -P httpd_enable_homedirs on
```

### Ports freigeben

```bash
sudo semanage port -l | grep http
sudo semanage port -a -t http_port_t -p tcp 8080
sudo semanage port -a -t ssh_port_t  -p tcp 2222      # SSH auf anderem Port
```

### Fehlersuche

```bash
sudo ausearch -m avc -ts recent                  # Ablehnungen (AVC) anzeigen
sudo sealert -a /var/log/audit/audit.log         # verständliche Analyse (setroubleshoot)
sudo grep denied /var/log/audit/audit.log
sudo journalctl -t setroubleshoot

# Regel aus Ablehnungen erzeugen (nur nach Prüfung!)
sudo ausearch -m avc -ts recent | audit2allow -M meinmodul
sudo semodule -i meinmodul.pp
```

### Typische Probleme

| Symptom | Lösung |
|---|---|
| Webserver liefert 403, obwohl Rechte stimmen | `restorecon -Rv` bzw. richtiger Type (`httpd_sys_content_t`) |
| Dienst startet nicht auf neuem Port | `semanage port -a ...` |
| Webanwendung erreicht Datenbank/Netzwerk nicht | `setsebool -P httpd_can_network_connect(_db) on` |
| Dateien nach `mv` im falschen Kontext | `mv` behält den alten Kontext; `restorecon` ausführen |

> **Merke:** SELinux nicht dauerhaft abschalten, nur weil etwas nicht funktioniert. Erst `Permissive` nutzen, Logs lesen und die passende Regel setzen.

---

## Tag 6 – Cron Job erstellen

**Cron** führt Befehle zeitgesteuert aus. Der Dienst heißt `crond` (RHEL) bzw. `cron` (Debian).

### Dienst sicherstellen

```bash
sudo dnf install -y cronie                 # RHEL-Familie
sudo systemctl enable --now crond          # Debian/Ubuntu: cron

systemctl status crond
```

### Crontab bearbeiten

```bash
crontab -e                  # eigene Crontab bearbeiten
crontab -l                  # anzeigen
crontab -r                  # alles löschen (Vorsicht!)
sudo crontab -e -u alice    # Crontab eines anderen Benutzers
```

### Syntax

```text
┌───────── Minute        (0–59)
│ ┌─────── Stunde        (0–23)
│ │ ┌───── Tag des Monats (1–31)
│ │ │ ┌─── Monat         (1–12)
│ │ │ │ ┌─ Wochentag     (0–7, 0 und 7 = Sonntag)
│ │ │ │ │
* * * * *  Befehl
```

### Beispiele

```cron
# Jeden Tag um 02:30
30 2 * * * /usr/local/bin/backup.sh

# Alle 5 Minuten
*/5 * * * * /usr/local/bin/check.sh

# Montags bis freitags um 08:00
0 8 * * 1-5 /usr/local/bin/report.sh

# Am 1. jedes Monats um Mitternacht
0 0 1 * * /usr/local/bin/monthly.sh

# Alle 2 Stunden
0 */2 * * * /usr/local/bin/sync.sh

# Mit Logging (stdout und stderr)
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1

# Beim Systemstart
@reboot /usr/local/bin/startup.sh
```

### Sonderzeichen

| Zeichen | Bedeutung | Beispiel |
|---|---|---|
| `*` | jeder Wert | `* * * * *` = jede Minute |
| `,` | Liste | `1,15 * * * *` |
| `-` | Bereich | `0 9-17 * * *` |
| `/` | Schrittweite | `*/10 * * * *` |

Abkürzungen: `@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly`, `@reboot`.

### Systemweite Cron-Jobs

```bash
/etc/crontab               # mit zusätzlichem Benutzerfeld
/etc/cron.d/               # eigene Dateien (Format wie /etc/crontab)
/etc/cron.daily/           # Skripte, die täglich laufen
/etc/cron.hourly/  /etc/cron.weekly/  /etc/cron.monthly/
```

Beispiel `/etc/cron.d/backup`:

```cron
# Minute Stunde Tag Monat Wochentag Benutzer Befehl
30 2 * * * root /usr/local/bin/backup.sh
```

### Zugriff steuern

```text
/etc/cron.allow     # nur diese Benutzer dürfen cron nutzen
/etc/cron.deny      # diese Benutzer sind ausgeschlossen
```

### Logs und Fehlersuche

```bash
sudo tail -f /var/log/cron              # RHEL-Familie
sudo grep CRON /var/log/syslog          # Debian/Ubuntu
sudo journalctl -u crond -n 50
```

**Häufige Ursachen, wenn ein Job nicht läuft:**

- Skript nicht ausführbar (`chmod +x`) oder Pfad nicht absolut
- Cron hat eine **minimale Umgebung** und kennt nicht das gleiche `PATH` wie die Shell: volle Pfade verwenden oder oben in der Crontab `PATH=...` setzen
- `%` muss in Crontab-Zeilen mit `\%` maskiert werden (z. B. bei `date +\%F`)
- Fehlende Newline am Ende der Crontab
- Ausgabe wird per Mail verschickt, die niemand liest: Ausgabe umleiten
- SELinux blockiert das Skript

### Alternative: systemd-Timer

```bash
systemctl list-timers
```

Vorteile: Logging über `journalctl`, Abhängigkeiten, Zufallsverzögerung, Nachholen verpasster Läufe.

---

## Tag 7 – SSH-Authentifizierung mit Schlüsseln

Statt Passwort wird ein **Schlüsselpaar** genutzt: Der **private Schlüssel** bleibt beim Client, der **öffentliche Schlüssel** liegt auf dem Server in `~/.ssh/authorized_keys`. Das ist sicherer als Passwörter und ermöglicht Login ohne Eingabe (z. B. für Skripte oder Ansible).

### Schlüsselpaar erzeugen (Client)

```bash
ssh-keygen -t ed25519 -C "dein-name@laptop"
# oder RSA:
ssh-keygen -t rsa -b 4096
```

Es entstehen:

| Datei | Inhalt |
|---|---|
| `~/.ssh/id_ed25519` | **Privater** Schlüssel, niemals weitergeben |
| `~/.ssh/id_ed25519.pub` | **Öffentlicher** Schlüssel |

Eine **Passphrase** schützt den privaten Schlüssel zusätzlich (empfohlen). Mit `ssh-agent` muss sie nur einmal pro Sitzung eingegeben werden.

### Öffentlichen Schlüssel auf den Server kopieren

```bash
ssh-copy-id user@server
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server
ssh-copy-id -p 2222 user@server
```

Manuell:

```bash
cat ~/.ssh/id_ed25519.pub | ssh user@server \
    "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### Anmelden

```bash
ssh user@server
ssh -i ~/.ssh/id_ed25519 user@server
ssh -p 2222 user@server
```

### Komfort: ~/.ssh/config

```text
Host webserver
    HostName 192.168.1.10
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host *
    ServerAliveInterval 60
```

Danach reicht `ssh webserver`.

### ssh-agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

### Passwort-Login abschalten (nach erfolgreichem Key-Test!)

In `/etc/ssh/sshd_config` auf dem Server:

```text
PubkeyAuthentication yes
PasswordAuthentication no
```

```bash
sudo sshd -t && sudo systemctl reload sshd
```

> ⚠️ Vorher in einer **zweiten Sitzung** testen, ob der Key-Login funktioniert, sonst sperrt man sich aus.

### Wichtige Berechtigungen (häufigste Fehlerquelle)

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod go-w ~                     # Home-Verzeichnis darf nicht gruppen-/weltbeschreibbar sein
```

Auf SELinux-Systemen zusätzlich:

```bash
restorecon -Rv ~/.ssh
```

### Fehlersuche

```bash
ssh -v user@server               # ausführlich (-vv, -vvv für mehr)
sudo journalctl -u sshd -n 50
sudo tail -f /var/log/secure     # bzw. /var/log/auth.log
```

| Problem | Ursache / Lösung |
|---|---|
| `Permission denied (publickey)` | Key nicht in `authorized_keys`, falscher User, falsche Rechte |
| Passwort wird trotz Key gefragt | Rechte auf `~/.ssh` oder `authorized_keys` falsch, SELinux-Kontext |
| `WARNING: UNPROTECTED PRIVATE KEY FILE` | `chmod 600` auf den privaten Schlüssel |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Server neu installiert: `ssh-keygen -R server` |
| Verbindung hängt/Timeout | Firewall, falscher Port, Server nicht erreichbar |

### Nützliche Zusatzbefehle

```bash
ssh user@server "uptime"                   # einzelnen Befehl ausführen
scp datei.txt user@server:/tmp/            # Datei kopieren
scp -r ordner user@server:/tmp/
rsync -avz ordner/ user@server:/tmp/ordner/
ssh -L 8080:localhost:80 user@server       # Port-Forwarding (lokal)
```

---

## Cheat Sheet

| Thema | Wichtigste Befehle / Dateien |
|---|---|
| Non-Interactive User | `useradd -s /sbin/nologin`, `usermod -s`, `/etc/passwd` |
| Ablaufdatum | `useradd -e YYYY-MM-DD`, `chage -l`, `chage -E`, `usermod -L/-U` |
| Root-SSH absichern | `PermitRootLogin no`, `sshd -t`, `systemctl reload sshd` |
| Berechtigungen | `chmod 755`, `chmod +x`, `chown user:group`, `umask` |
| SELinux | `getenforce`, `setenforce`, `restorecon`, `semanage`, `setsebool -P`, `ausearch -m avc` |
| Cron | `crontab -e/-l`, Format `m h dom mon dow cmd`, `/var/log/cron` |
| SSH-Keys | `ssh-keygen`, `ssh-copy-id`, `authorized_keys`, `~/.ssh/config` |

### Berechtigungen auf einen Blick

| Zahl | Rechte | Typische Verwendung |
|---|---|---|
| `600` | `rw-------` | Private Schlüssel, `authorized_keys` |
| `644` | `rw-r--r--` | Normale Dateien |
| `700` | `rwx------` | `~/.ssh`, private Verzeichnisse |
| `755` | `rwxr-xr-x` | Skripte, Programme, Verzeichnisse |
| `750` | `rwxr-x---` | Skripte nur für Gruppe |

### Sicherheits-Checkliste für neue Server

1. Eigenen Admin-Benutzer mit `sudo` anlegen
2. SSH-Key-Login einrichten und testen
3. `PermitRootLogin no` und `PasswordAuthentication no` setzen
4. SELinux auf `Enforcing` lassen
5. Service-Konten mit `nologin` anlegen
6. Temporäre Konten mit Ablaufdatum versehen
7. Skripte und Schlüssel mit minimalen Rechten versehen (Least Privilege)
8. Regelmäßige Aufgaben per Cron/systemd-Timer automatisieren und Logs prüfen

---

## Fazit

Die ersten sieben Tage legen das Fundament für alles Weitere: **Benutzer und Rechte** sauber verwalten (Tag 1, 2, 4), **Zugänge absichern** (Tag 3, 7), **Zugriffskontrolle auf Systemebene** mit SELinux (Tag 5) und **Routineaufgaben automatisieren** mit Cron (Tag 6). Das durchgehende Prinzip ist *Least Privilege*: Jeder Benutzer, jeder Prozess und jede Datei bekommt nur die Rechte, die tatsächlich nötig sind.
