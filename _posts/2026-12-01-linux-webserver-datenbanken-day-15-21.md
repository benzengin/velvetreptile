---
title: "Web Server & Datenbanken – Tag 15 bis 21: Nginx SSL, Load Balancer, PostgreSQL, LAMP, PHP-FPM, Git"
date: 2026-12-01
tags: [linux, nginx, ssl, loadbalancer, postgresql, lamp, php-fpm, git, sysadmin]
---

# Web Server & Datenbanken – Tag 15 bis 21

Dieser Artikel fasst den Kursabschnitt **Web Servers & Databases** zusammen und dient als Nachschlagewerk. Er schließt an den Artikel zu Tag 8 bis 14 an.

> **Hinweis:** Befehle sind für RHEL/Rocky/Alma (`dnf`) und Debian/Ubuntu (`apt`) angegeben, wo es Unterschiede gibt. Pfade, Hostnamen, IPs und Passwörter sind Beispiele und müssen angepasst werden.

## Inhaltsverzeichnis

1. [Tag 15 – SSL für Nginx einrichten](#tag-15--ssl-für-nginx-einrichten)
2. [Tag 16 – Nginx als Load Balancer](#tag-16--nginx-als-load-balancer)
3. [Tag 17 – PostgreSQL installieren und konfigurieren](#tag-17--postgresql-installieren-und-konfigurieren)
4. [Tag 18 – LAMP-Server konfigurieren](#tag-18--lamp-server-konfigurieren)
5. [Tag 19 – Webanwendung installieren und konfigurieren](#tag-19--webanwendung-installieren-und-konfigurieren)
6. [Tag 20 – Nginx + PHP-FPM über Unix Socket](#tag-20--nginx--php-fpm-über-unix-socket)
7. [Tag 21 – Git-Repository auf dem Storage Server](#tag-21--git-repository-auf-dem-storage-server)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 15 – SSL für Nginx einrichten

**TLS/SSL** verschlüsselt die Verbindung zwischen Browser und Server. Man benötigt ein **Zertifikat** (öffentlicher Teil) und einen **privaten Schlüssel**. Im Lab wird meist ein selbstsigniertes Zertifikat genutzt, in Produktion ein Zertifikat einer CA (z. B. Let's Encrypt).

### Nginx installieren

```bash
# RHEL-Familie
sudo dnf install -y nginx
# Debian / Ubuntu
sudo apt install -y nginx

sudo systemctl enable --now nginx
```

### Selbstsigniertes Zertifikat erstellen

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/nginx.key \
    -out /etc/nginx/ssl/nginx.crt \
    -subj "/C=DE/ST=BW/L=Pforzheim/O=Lab/CN=example.local"

sudo chmod 600 /etc/nginx/ssl/nginx.key
```

### Server-Block mit HTTPS

Datei `/etc/nginx/conf.d/example.conf`:

```nginx
server {
    listen 80;
    server_name example.local;
    return 301 https://$host$request_uri;   # HTTP -> HTTPS
}

server {
    listen 443 ssl;
    server_name example.local;

    ssl_certificate     /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root  /usr/share/nginx/html;
    index index.html;
}
```

```bash
sudo nginx -t                  # Syntax prüfen
sudo systemctl reload nginx
```

### Firewall und Test

```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

curl -k https://localhost                       # -k: Zertifikatsprüfung ignorieren
curl -kI https://localhost
openssl s_client -connect localhost:443 -servername example.local
openssl x509 -in /etc/nginx/ssl/nginx.crt -noout -dates -subject
```

### Let's Encrypt (Produktion)

```bash
sudo dnf install -y certbot python3-certbot-nginx     # bzw. apt install
sudo certbot --nginx -d example.com -d www.example.com
sudo certbot renew --dry-run
```

### Typische Fehler

| Problem | Ursache / Lösung |
|---|---|
| `nginx: [emerg] cannot load certificate` | Pfad falsch oder Datei nicht lesbar |
| Browser warnt vor dem Zertifikat | Normal bei selbstsignierten Zertifikaten |
| Port 443 nicht erreichbar | Firewall bzw. Security Group; `ss -tulpn \| grep 443` |
| Key passt nicht zum Zertifikat | Modulus vergleichen (siehe unten) |

```bash
openssl x509 -noout -modulus -in nginx.crt | openssl md5
openssl rsa  -noout -modulus -in nginx.key | openssl md5   # Hashes müssen gleich sein
```

---

## Tag 16 – Nginx als Load Balancer

Ein **Load Balancer (LBR)** verteilt Anfragen auf mehrere Backend-Server. Das erhöht Verfügbarkeit und Skalierbarkeit.

### Aufbau

```text
Client  ->  Nginx (LBR)  ->  app01:8080
                         ->  app02:8080
                         ->  app03:8080
```

### Konfiguration

Datei `/etc/nginx/conf.d/lb.conf`:

```nginx
upstream backend {
    server 172.16.238.10:8080;
    server 172.16.238.11:8080;
    server 172.16.238.12:8080 backup;     # nur bei Ausfall der anderen
}

server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://backend;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

> Entferne ggf. den Standard-Server in `/etc/nginx/nginx.conf` bzw. `sites-enabled/default`, wenn er denselben Port belegt.

### Verteilungsmethoden

| Methode | Direktive | Verhalten |
|---|---|---|
| Round Robin | (Standard) | Reihum |
| Gewichtet | `server ... weight=3;` | Mehr Last auf stärkere Server |
| Least Connections | `least_conn;` | Server mit den wenigsten aktiven Verbindungen |
| IP Hash | `ip_hash;` | Gleicher Client landet immer auf demselben Server (Sticky) |

```nginx
upstream backend {
    least_conn;
    server app01:8080 weight=3;
    server app02:8080;
    server app03:8080 max_fails=3 fail_timeout=30s;
    server app04:8080 down;               # temporär aus der Rotation
}
```

### Testen

```bash
for i in {1..6}; do curl -s http://localhost/; echo; done
curl -I http://localhost
```

Wenn die Backends unterschiedliche Seiten liefern (z. B. Hostname), sieht man die Verteilung direkt.

### SELinux (RHEL-Familie)

Nginx darf standardmäßig keine Netzwerkverbindungen zu Backends aufbauen:

```bash
sudo setsebool -P httpd_can_network_connect 1
```

### Troubleshooting

- **502 Bad Gateway:** Backend nicht erreichbar, falscher Port, SELinux, Firewall
- **504 Gateway Timeout:** Backend zu langsam, `proxy_read_timeout` erhöhen
- Logs: `/var/log/nginx/error.log` und `/var/log/nginx/access.log`

---

## Tag 17 – PostgreSQL installieren und konfigurieren

### Installation

```bash
# RHEL-Familie
sudo dnf install -y postgresql-server postgresql-contrib
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql

# Debian / Ubuntu (initialisiert automatisch)
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql

systemctl status postgresql
```

### Erster Zugriff

```bash
sudo -i -u postgres
psql
```

### Benutzer und Datenbank anlegen

```sql
CREATE USER appuser WITH PASSWORD 'StarkesPasswort';
CREATE DATABASE appdb OWNER appuser;
GRANT ALL PRIVILEGES ON DATABASE appdb TO appuser;
```

Alternativ per Shell:

```bash
sudo -u postgres createuser --pwprompt appuser
sudo -u postgres createdb -O appuser appdb
```

### Remote-Zugriff erlauben

**1. `postgresql.conf`** (Debian: `/etc/postgresql/<version>/main/`, RHEL: `/var/lib/pgsql/data/`)

```text
listen_addresses = '*'          # oder gezielt: 'localhost,192.168.1.20'
port = 5432
```

**2. `pg_hba.conf`** – regelt, wer sich wie authentifizieren darf:

```text
# TYPE  DATABASE  USER      ADDRESS            METHOD
local   all       postgres                     peer
host    appdb     appuser   192.168.1.0/24     scram-sha-256
```

**3. Neu laden und Firewall öffnen**

```bash
sudo systemctl restart postgresql
sudo firewall-cmd --permanent --add-port=5432/tcp
sudo firewall-cmd --reload
```

### Verbindung testen

```bash
psql -h 192.168.1.20 -U appuser -d appdb
ss -tulpn | grep 5432
```

### Wichtige psql-Befehle

| Befehl | Bedeutung |
|---|---|
| `\l` | Datenbanken auflisten |
| `\c appdb` | Zu Datenbank wechseln |
| `\dt` | Tabellen auflisten |
| `\d tabelle` | Tabellenstruktur |
| `\du` | Benutzer/Rollen |
| `\conninfo` | Verbindungsinfo |
| `\q` | Beenden |

### Backup und Restore

```bash
pg_dump -U appuser -h localhost appdb > appdb.sql
pg_dumpall -U postgres > alle_dbs.sql
psql -U appuser -d appdb < appdb.sql
```

### Troubleshooting

```bash
journalctl -u postgresql -n 50
sudo tail -f /var/lib/pgsql/data/log/*.log        # RHEL
sudo tail -f /var/log/postgresql/postgresql-*.log # Debian
```

| Meldung | Ursache |
|---|---|
| `Peer authentication failed` | `pg_hba.conf` verlangt `peer`; passenden Systemuser nutzen oder Methode ändern |
| `no pg_hba.conf entry for host` | Eintrag für Client-IP fehlt |
| `Connection refused` | Dienst läuft nicht oder `listen_addresses` falsch |
| `password authentication failed` | Passwort falsch oder Methode stimmt nicht |

---

## Tag 18 – LAMP-Server konfigurieren

**LAMP** = **L**inux, **A**pache, **M**ariaDB/MySQL, **P**HP.

### Installation

```bash
# RHEL-Familie
sudo dnf install -y httpd mariadb-server php php-mysqlnd

# Debian / Ubuntu
sudo apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql

sudo systemctl enable --now httpd mariadb      # Debian: apache2 statt httpd
```

### Firewall

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

### MariaDB absichern und Datenbank anlegen

```bash
sudo mysql_secure_installation
```

```sql
CREATE DATABASE webdb;
CREATE USER 'webuser'@'localhost' IDENTIFIED BY 'StarkesPasswort';
GRANT ALL PRIVILEGES ON webdb.* TO 'webuser'@'localhost';
FLUSH PRIVILEGES;
```

### PHP testen

```bash
echo "<?php phpinfo();" | sudo tee /var/www/html/info.php
curl http://localhost/info.php | head
```

> ⚠️ `info.php` nach dem Test wieder löschen, die Seite verrät sensible Details.

### Datenbankverbindung testen

```php
<?php
$conn = new mysqli("localhost", "webuser", "StarkesPasswort", "webdb");
if ($conn->connect_error) {
    die("Fehler: " . $conn->connect_error);
}
echo "Verbindung erfolgreich";
```

### Wichtige Apache-Pfade

| Pfad | Inhalt |
|---|---|
| `/etc/httpd/conf/httpd.conf` (RHEL) | Hauptkonfiguration |
| `/etc/apache2/apache2.conf` (Debian) | Hauptkonfiguration |
| `/etc/httpd/conf.d/` | Zusätzliche Konfigurationen |
| `/var/www/html/` | Standard-DocumentRoot |
| `/var/log/httpd/` bzw. `/var/log/apache2/` | Logs |

### Konfiguration prüfen

```bash
sudo apachectl configtest        # bzw. httpd -t / apache2ctl configtest
sudo systemctl reload httpd
```

### Troubleshooting

- **PHP-Code wird als Text angezeigt:** PHP-Modul nicht installiert/geladen, Apache neu starten
- **Datenbankfehler im PHP:** `php-mysqlnd` fehlt, oder SELinux blockiert:

```bash
sudo setsebool -P httpd_can_network_connect_db 1
```

- **403 Forbidden:** Dateirechte oder SELinux-Kontext prüfen:

```bash
sudo chown -R apache:apache /var/www/html
sudo restorecon -Rv /var/www/html
```

---

## Tag 19 – Webanwendung installieren und konfigurieren

Eine Webanwendung wird auf dem Webserver bereitgestellt, unter einem eigenen Pfad oder Port erreichbar gemacht und ggf. mit einer Datenbank verbunden. Das Beispiel nutzt **Apache (httpd)**.

> **Hinweis:** Dieser Abschnitt zeigt das allgemeine Vorgehen. Die konkrete Anwendung und Ports im Kurs-Lab können abweichen.

### 1. Webserver und Abhängigkeiten installieren

```bash
sudo dnf install -y httpd php php-mysqlnd
sudo systemctl enable --now httpd
```

### 2. Anwendung bereitstellen

```bash
sudo mkdir -p /var/www/html/myapp
sudo cp -r /home/user/myapp/* /var/www/html/myapp/
sudo chown -R apache:apache /var/www/html/myapp
sudo find /var/www/html/myapp -type d -exec chmod 755 {} \;
sudo find /var/www/html/myapp -type f -exec chmod 644 {} \;
sudo restorecon -Rv /var/www/html/myapp
```

Erreichbar unter `http://server/myapp`.

### 3. Anderen Port verwenden

In `/etc/httpd/conf/httpd.conf`:

```apache
Listen 8080
```

```bash
# SELinux muss den Port kennen
sudo semanage port -a -t http_port_t -p tcp 8080
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo systemctl restart httpd
```

### 4. Virtual Host (mehrere Seiten auf einem Server)

Datei `/etc/httpd/conf.d/myapp.conf`:

```apache
<VirtualHost *:80>
    ServerName myapp.example.local
    DocumentRoot /var/www/html/myapp

    <Directory /var/www/html/myapp>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  /var/log/httpd/myapp_error.log
    CustomLog /var/log/httpd/myapp_access.log combined
</VirtualHost>
```

### 5. Alias (Verzeichnis außerhalb von DocumentRoot einbinden)

```apache
Alias /blog /var/www/blog

<Directory /var/www/blog>
    Require all granted
</Directory>
```

### 6. Datenbank anbinden

```bash
mysql -u root -p -e "CREATE DATABASE appdb;"
mysql -u root -p appdb < /home/user/myapp/schema.sql
```

Zugangsdaten stehen in der Konfigurationsdatei der Anwendung (z. B. `config.php`, `.env`). Diese Datei sollte nicht öffentlich lesbar sein:

```bash
sudo chmod 640 /var/www/html/myapp/config.php
```

### 7. Prüfen

```bash
sudo apachectl configtest
sudo systemctl reload httpd
curl -I http://localhost/myapp
sudo tail -f /var/log/httpd/error_log
```

---

## Tag 20 – Nginx + PHP-FPM über Unix Socket

Nginx kann kein PHP ausführen. Dafür wird **PHP-FPM** (FastCGI Process Manager) genutzt. Nginx leitet `.php`-Anfragen per FastCGI an PHP-FPM weiter, entweder über **TCP** (`127.0.0.1:9000`) oder über einen **Unix Socket**. Der Socket ist lokal etwas schneller und lässt sich über Dateirechte absichern.

### Installation

```bash
# RHEL-Familie
sudo dnf install -y nginx php-fpm php-mysqlnd

# Debian / Ubuntu
sudo apt install -y nginx php-fpm php-mysql
```

### PHP-FPM auf Unix Socket konfigurieren

Datei `/etc/php-fpm.d/www.conf` (Debian: `/etc/php/<version>/fpm/pool.d/www.conf`):

```ini
user  = nginx
group = nginx

listen = /run/php-fpm/www.sock
listen.owner = nginx
listen.group = nginx
listen.mode  = 0660
```

> Auf Debian/Ubuntu ist der Webserver-User `www-data` statt `nginx`.

```bash
sudo systemctl enable --now php-fpm        # Debian: php8.x-fpm
ls -l /run/php-fpm/www.sock
```

### Nginx konfigurieren

Datei `/etc/nginx/conf.d/php.conf`:

```nginx
server {
    listen 80;
    server_name _;

    root  /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php-fpm/www.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

```bash
sudo nginx -t
sudo systemctl restart nginx php-fpm
```

### Testen

```bash
echo "<?php phpinfo();" | sudo tee /var/www/html/info.php
curl -I http://localhost/info.php
```

Danach `info.php` wieder löschen.

### Socket vs. TCP

| | Unix Socket | TCP (127.0.0.1:9000) |
|---|---|---|
| Performance | Etwas schneller (lokal) | Etwas mehr Overhead |
| Absicherung | Dateirechte | Firewall/Bindung |
| Verteilt auf mehrere Hosts | Nein | Ja |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `502 Bad Gateway` | PHP-FPM läuft nicht oder Socket-Pfad stimmt nicht |
| `connect() to unix:... failed (13: Permission denied)` | `listen.owner`/`listen.group`/`listen.mode` passt nicht zum Nginx-User |
| `File not found.` | `SCRIPT_FILENAME` bzw. `root` falsch |
| PHP-Datei wird heruntergeladen | `location ~ \.php$` fehlt oder greift nicht |

```bash
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/php-fpm/www-error.log
ps aux | grep php-fpm
```

---

## Tag 21 – Git-Repository auf dem Storage Server

Ein zentrales Repository auf einem Server ist ein **Bare Repository**: Es enthält nur die Git-Daten, kein Arbeitsverzeichnis. Entwickler klonen es, pushen und pullen darüber.

### Git installieren

```bash
sudo dnf install -y git          # bzw. apt install -y git
git --version
```

### Bare Repository anlegen

```bash
sudo mkdir -p /opt/project.git
cd /opt/project.git
sudo git init --bare
sudo chown -R devuser:devuser /opt/project.git
```

Standard-Branch festlegen (optional):

```bash
git symbolic-ref HEAD refs/heads/main
```

### Repository klonen und nutzen

```bash
# Auf dem Client
git clone devuser@storage-server:/opt/project.git
cd project
echo "Hallo" > README.md
git add README.md
git commit -m "Initial commit"
git push origin main
```

### Bestehendes Projekt anbinden

```bash
cd mein-projekt
git remote add origin devuser@storage-server:/opt/project.git
git push -u origin main
git remote -v
```

### Gemeinsamer Zugriff mehrerer Benutzer

```bash
sudo groupadd gitusers
sudo usermod -aG gitusers alice
sudo chgrp -R gitusers /opt/project.git
sudo chmod -R g+rwX /opt/project.git
sudo git -C /opt/project.git config core.sharedRepository group
```

### Hook: Automatisches Deployment nach Push

Datei `/opt/project.git/hooks/post-receive`:

```bash
#!/bin/bash
TARGET="/var/www/html"
GIT_DIR="/opt/project.git"

git --work-tree="$TARGET" --git-dir="$GIT_DIR" checkout -f main
```

```bash
chmod +x /opt/project.git/hooks/post-receive
```

Nach jedem `git push` wird der Stand in den Webroot ausgecheckt.

### Nützliche Git-Befehle

| Befehl | Bedeutung |
|---|---|
| `git status` | Zustand des Arbeitsverzeichnisses |
| `git log --oneline --graph` | Kompakte Historie |
| `git branch -a` | Alle Branches |
| `git fetch` / `git pull` | Änderungen holen |
| `git tag v1.0` | Tag setzen |
| `git remote -v` | Remotes anzeigen |

### Troubleshooting

- **Permission denied (publickey):** SSH-Key des Clients per `ssh-copy-id` hinterlegen
- **`fatal: not a git repository`:** Pfad prüfen, ist es wirklich das `.git`-Verzeichnis bzw. Bare Repo?
- **`insufficient permission for adding an object`:** Gruppenrechte und `core.sharedRepository` prüfen
- **`dubious ownership`:** `git config --global --add safe.directory /opt/project.git`

---

## Cheat Sheet

| Thema | Wichtigste Befehle / Dateien |
|---|---|
| Nginx SSL | `openssl req -x509`, `ssl_certificate`, `nginx -t`, `curl -k` |
| Nginx LBR | `upstream`, `proxy_pass`, `least_conn`, `ip_hash`, `weight` |
| PostgreSQL | `postgresql-setup --initdb`, `pg_hba.conf`, `psql`, `pg_dump` |
| LAMP | `httpd`, `mariadb`, `php`, `apachectl configtest` |
| Web-App | `DocumentRoot`, `Listen`, `VirtualHost`, `Alias`, `restorecon` |
| PHP-FPM | `listen = /run/php-fpm/www.sock`, `fastcgi_pass unix:...` |
| Git | `git init --bare`, `git clone`, `post-receive` Hook |

### Die häufigsten Fehlerquellen im Überblick

1. **Dienst läuft nicht:** `systemctl status`, `journalctl -u <dienst>`
2. **Port blockiert:** `ss -tulpn`, Firewall (`firewall-cmd --list-all`)
3. **Rechte:** Besitzer/Gruppe und Modus der Dateien, Socket und Verzeichnisse
4. **SELinux:** `getenforce`, `ausearch -m avc -ts recent`, `restorecon`, `setsebool`
5. **Konfigurationsfehler:** `nginx -t`, `apachectl configtest`
6. **Logs lesen:** `/var/log/nginx/`, `/var/log/httpd/`, PostgreSQL-Log, PHP-FPM-Log

---

## Fazit

Dieser Abschnitt baut den kompletten Weg einer Webanwendung auf: **absichern** (SSL), **skalieren** (Load Balancer), **Daten speichern** (PostgreSQL, MariaDB), **Anwendung betreiben** (LAMP, Nginx + PHP-FPM) und **Code verwalten** (zentrales Git-Repository). Bei jedem Problem hilft dieselbe Reihenfolge: Dienststatus, Konfiguration testen, Logs lesen, Ports und Firewall prüfen, Rechte und SELinux kontrollieren.
