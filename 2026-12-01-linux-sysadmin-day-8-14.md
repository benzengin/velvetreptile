---
title: "Linux System Administration – Tag 8 bis 14: Ansible, MariaDB, Bash, Tomcat, Netzwerk, iptables, Prozesse"
date: 2026-12-01
tags: [linux, sysadmin, ansible, mariadb, bash, tomcat, iptables, troubleshooting]
---

# Linux System Administration – Tag 8 bis 14

Dieser Artikel fasst sieben Lerntage aus dem Kurs **System Administration** zusammen. Er dient als Nachschlagewerk: Zu jedem Thema gibt es die wichtigsten Konzepte, typische Befehle und Hinweise zur Fehlersuche.

> **Hinweis:** Befehle sind für RHEL/Rocky/Alma (`dnf`) und Debian/Ubuntu (`apt`) angegeben, wo es Unterschiede gibt. Passe Pfade, Versionen und Hostnamen an deine Umgebung an.

## Inhaltsverzeichnis

1. [Tag 8 – Ansible installieren](#tag-8--ansible-installieren)
2. [Tag 9 – MariaDB Troubleshooting](#tag-9--mariadb-troubleshooting)
3. [Tag 10 – Linux Bash Scripts](#tag-10--linux-bash-scripts)
4. [Tag 11 – Tomcat Server installieren und konfigurieren](#tag-11--tomcat-server-installieren-und-konfigurieren)
5. [Tag 12 – Linux Network Services](#tag-12--linux-network-services)
6. [Tag 13 – iptables installieren und konfigurieren](#tag-13--iptables-installieren-und-konfigurieren)
7. [Tag 14 – Linux Process Troubleshooting](#tag-14--linux-process-troubleshooting)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 8 – Ansible installieren

**Ansible** ist ein agentenloses Automatisierungstool. Der Control Node verbindet sich per SSH mit den verwalteten Hosts (Managed Nodes) und führt dort Aufgaben aus. Auf den Zielsystemen wird nur Python benötigt.

### Installation

```bash
# RHEL / Rocky / Alma
sudo dnf install -y epel-release
sudo dnf install -y ansible-core

# Debian / Ubuntu
sudo apt update
sudo apt install -y ansible

# Alternativ per pip (in einer venv empfohlen)
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
pip install ansible

# Prüfen
ansible --version
```

### SSH-Zugang einrichten

```bash
ssh-keygen -t ed25519
ssh-copy-id user@192.168.1.10
```

### Inventory

Datei `inventory.ini`:

```ini
[webservers]
web01 ansible_host=192.168.1.10
web02 ansible_host=192.168.1.11

[db]
db01 ansible_host=192.168.1.20

[all:vars]
ansible_user=devops
ansible_python_interpreter=/usr/bin/python3
```

### ansible.cfg (optional, im Projektordner)

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = False
remote_user = devops
```

### Erste Tests (Ad-hoc-Befehle)

```bash
ansible all -m ping
ansible webservers -m command -a "uptime"
ansible all -b -m package -a "name=htop state=present"   # -b = become (sudo)
```

### Erstes Playbook

```yaml
---
- name: Webserver einrichten
  hosts: webservers
  become: true
  tasks:
    - name: nginx installieren
      ansible.builtin.package:
        name: nginx
        state: present

    - name: nginx starten und aktivieren
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook playbook.yml --check   # Trockenlauf
ansible-playbook playbook.yml
```

### Typische Fehler

| Problem | Ursache / Lösung |
|---|---|
| `UNREACHABLE` | SSH-Key fehlt, falscher User oder Host nicht erreichbar |
| `Permission denied` | `become: true` bzw. `-b` vergessen, sudo-Rechte prüfen |
| `/usr/bin/python not found` | `ansible_python_interpreter` setzen oder Python installieren |
| Host-Key-Warnung | Host einmal per SSH verbinden oder `host_key_checking` anpassen |

---

## Tag 9 – MariaDB Troubleshooting

### Vorgehen bei Problemen

Immer in dieser Reihenfolge prüfen: **Dienststatus → Logs → Ports → Speicherplatz → Rechte → Konfiguration**.

```bash
systemctl status mariadb
journalctl -u mariadb --no-pager -n 100
sudo tail -n 100 /var/log/mariadb/mariadb.log     # RHEL-Familie
sudo tail -n 100 /var/log/mysql/error.log         # Debian-Familie
```

### Häufige Ursachen, wenn MariaDB nicht startet

**1. Festplatte voll**

```bash
df -h
df -i          # Inodes prüfen
du -sh /var/lib/mysql
```

**2. Falsche Rechte auf dem Datenverzeichnis**

```bash
ls -ld /var/lib/mysql
sudo chown -R mysql:mysql /var/lib/mysql
sudo chmod 755 /var/lib/mysql
```

**3. Port 3306 bereits belegt oder falsch gebunden**

```bash
ss -tulpn | grep 3306
```

**4. SELinux blockiert (RHEL-Familie)**

```bash
getenforce
sudo ausearch -m avc -ts recent
sudo restorecon -Rv /var/lib/mysql
```

**5. Fehlerhafte Konfiguration**

```bash
# Konfigurationsdateien
/etc/my.cnf
/etc/my.cnf.d/
/etc/mysql/

# Effektive Werte anzeigen
mariadbd --print-defaults
```

**6. Veraltete Socket- oder PID-Datei**

```bash
ls -l /var/lib/mysql/mysql.sock
sudo systemctl stop mariadb
sudo rm -f /var/lib/mysql/mysql.sock
sudo systemctl start mariadb
```

### Root-Passwort zurücksetzen

```bash
sudo systemctl stop mariadb
sudo mysqld_safe --skip-grant-tables --skip-networking &
mysql -u root
```

```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NeuesSicheresPasswort';
FLUSH PRIVILEGES;
EXIT;
```

```bash
sudo pkill mysqld
sudo systemctl start mariadb
```

### Nützliche Befehle

```bash
mysql -u root -p -e "SHOW PROCESSLIST;"
mysql -u root -p -e "SHOW GLOBAL STATUS LIKE 'Threads_connected';"
mysql -u root -p -e "SHOW VARIABLES LIKE 'max_connections';"
mysqlcheck -u root -p --all-databases --check
mysqlcheck -u root -p --all-databases --auto-repair
mysqldump -u root -p --all-databases > backup.sql
```

### Fehlermeldungen

| Meldung | Bedeutung |
|---|---|
| `Can't connect to local MySQL server through socket` | Dienst läuft nicht oder Socket-Pfad falsch |
| `Access denied for user` | Passwort, Host-Teil des Users oder Berechtigungen prüfen |
| `Too many connections` | `max_connections` erhöhen oder Verbindungen schließen |
| `Table is marked as crashed` | `mysqlcheck --auto-repair` bzw. `REPAIR TABLE` |

---

## Tag 10 – Linux Bash Scripts

### Grundgerüst

```bash
#!/usr/bin/env bash
set -euo pipefail   # Abbruch bei Fehlern, undefinierten Variablen und Pipe-Fehlern

echo "Hallo, $USER"
```

```bash
chmod +x script.sh
./script.sh
```

### Variablen und Argumente

```bash
NAME="Welt"
echo "Hallo ${NAME}"

echo "Skriptname: $0"
echo "Erstes Argument: $1"
echo "Alle Argumente: $@"
echo "Anzahl Argumente: $#"
echo "Letzter Exit-Code: $?"

# Befehlsausgabe speichern
DATUM=$(date +%F)
```

### Bedingungen

```bash
if [[ -f /etc/passwd ]]; then
    echo "Datei existiert"
elif [[ -d /etc/passwd ]]; then
    echo "Ist ein Verzeichnis"
else
    echo "Nicht vorhanden"
fi
```

| Test | Bedeutung |
|---|---|
| `-f` / `-d` | Datei / Verzeichnis existiert |
| `-r` / `-w` / `-x` | lesbar / schreibbar / ausführbar |
| `-z` / `-n` | String leer / nicht leer |
| `-eq`, `-ne`, `-lt`, `-gt` | Zahlenvergleich |
| `==`, `!=` | String-Vergleich |

### Schleifen

```bash
for i in 1 2 3; do
    echo "Durchlauf $i"
done

for datei in /var/log/*.log; do
    echo "$datei"
done

while read -r zeile; do
    echo "$zeile"
done < liste.txt

counter=0
while [[ $counter -lt 5 ]]; do
    ((counter++))
done
```

### Funktionen

```bash
log() {
    echo "[$(date '+%F %T')] $*"
}

log "Backup gestartet"
```

### case

```bash
case "$1" in
    start)   echo "Starte..." ;;
    stop)    echo "Stoppe..." ;;
    *)       echo "Usage: $0 {start|stop}"; exit 1 ;;
esac
```

### Praxisbeispiel: Backup-Skript

```bash
#!/usr/bin/env bash
set -euo pipefail

SRC="/var/www"
DEST="/backup"
KEEP_DAYS=7
DATUM=$(date +%F_%H-%M)

mkdir -p "$DEST"

tar -czf "$DEST/www_$DATUM.tar.gz" "$SRC"
echo "Backup erstellt: $DEST/www_$DATUM.tar.gz"

# Alte Backups löschen
find "$DEST" -name "www_*.tar.gz" -mtime +"$KEEP_DAYS" -delete
```

### Automatisieren mit Cron

```bash
crontab -e
# Minute Stunde Tag Monat Wochentag Befehl
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

### Tipps

- Variablen immer in Anführungszeichen setzen: `"$VAR"`
- Skripte mit `bash -n script.sh` auf Syntaxfehler prüfen
- Debuggen mit `bash -x script.sh`
- Mit `shellcheck script.sh` findet man viele typische Fehler

---

## Tag 11 – Tomcat Server installieren und konfigurieren

**Apache Tomcat** ist ein Servlet-Container, der Java-Webanwendungen (WAR-Dateien) ausführt. Standardport ist **8080**.

### 1. Java installieren

```bash
# RHEL-Familie
sudo dnf install -y java-17-openjdk-devel

# Debian / Ubuntu
sudo apt install -y openjdk-17-jdk

java -version
```

### 2. Eigenen Benutzer anlegen

```bash
sudo useradd -r -m -U -d /opt/tomcat -s /bin/false tomcat
```

### 3. Tomcat herunterladen und entpacken

```bash
cd /tmp
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.XX/bin/apache-tomcat-10.1.XX.tar.gz
sudo mkdir -p /opt/tomcat
sudo tar -xzf apache-tomcat-10.1.XX.tar.gz -C /opt/tomcat --strip-components=1
sudo chown -R tomcat:tomcat /opt/tomcat
sudo chmod +x /opt/tomcat/bin/*.sh
```

> Ersetze `XX` durch die aktuelle Version von der [Tomcat-Downloadseite](https://tomcat.apache.org/download-10.cgi).

### 4. systemd-Service anlegen

Datei `/etc/systemd/system/tomcat.service`:

```ini
[Unit]
Description=Apache Tomcat
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M"

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
systemctl status tomcat
```

### 5. Firewall öffnen

```bash
# firewalld
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload

# ufw
sudo ufw allow 8080/tcp
```

Test: `http://<server-ip>:8080`

### 6. Manager- und Host-Manager-Zugang

Datei `/opt/tomcat/conf/tomcat-users.xml`:

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<user username="admin" password="StarkesPasswort" roles="manager-gui,admin-gui"/>
```

Standardmäßig ist der Zugriff nur von localhost erlaubt. Für Remote-Zugriff die Datei `webapps/manager/META-INF/context.xml` anpassen (`RemoteAddrValve` auf erlaubte IPs einschränken, **nicht** komplett öffnen).

### Wichtige Pfade

| Pfad | Inhalt |
|---|---|
| `/opt/tomcat/conf/server.xml` | Hauptkonfiguration (Ports, Connector) |
| `/opt/tomcat/conf/tomcat-users.xml` | Benutzer und Rollen |
| `/opt/tomcat/webapps/` | Deployte Anwendungen (WAR) |
| `/opt/tomcat/logs/catalina.out` | Hauptlog |

### Anwendung deployen

```bash
sudo cp meineapp.war /opt/tomcat/webapps/
sudo chown tomcat:tomcat /opt/tomcat/webapps/meineapp.war
# Tomcat entpackt automatisch; Aufruf: http://server:8080/meineapp
```

### Port ändern

In `server.xml` den Connector anpassen:

```xml
<Connector port="8081" protocol="HTTP/1.1" connectionTimeout="20000" redirectPort="8443" />
```

### Troubleshooting

```bash
tail -f /opt/tomcat/logs/catalina.out
ss -tulpn | grep 8080
journalctl -u tomcat -n 50
```

- **Dienst startet nicht:** `JAVA_HOME` falsch, Rechte auf `/opt/tomcat` falsch
- **Seite nicht erreichbar:** Firewall oder Security Group blockiert Port 8080
- **403 im Manager:** `RemoteAddrValve` bzw. Benutzerrolle prüfen
- **OutOfMemoryError:** `CATALINA_OPTS` (`-Xmx`) erhöhen

---

## Tag 12 – Linux Network Services

### Netzwerkkonfiguration prüfen

```bash
ip addr show               # IP-Adressen
ip route show              # Routing-Tabelle
ip link show               # Interfaces
hostnamectl                # Hostname
nmcli device status        # NetworkManager
nmcli connection show
```

### Verbindungen und Ports

```bash
ss -tulpn                  # lauschende Ports + Prozesse
ss -tn state established   # aktive TCP-Verbindungen
ping -c 4 8.8.8.8
traceroute example.com
curl -I https://example.com
nc -zv server 22           # Port-Test
```

### DNS

```bash
cat /etc/resolv.conf
cat /etc/hosts
dig example.com
dig @8.8.8.8 example.com MX
nslookup example.com
resolvectl status          # systemd-resolved
```

**Reihenfolge der Namensauflösung:** `/etc/nsswitch.conf` (Zeile `hosts:`) legt fest, ob zuerst `/etc/hosts` oder DNS befragt wird.

### SSH

```bash
sudo systemctl status sshd
sudo vim /etc/ssh/sshd_config
```

Empfohlene Härtung:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

```bash
sudo sshd -t                     # Konfiguration prüfen
sudo systemctl reload sshd
```

### Webserver (Beispiel nginx / httpd)

```bash
sudo systemctl enable --now nginx      # bzw. httpd
sudo nginx -t                          # Konfiguration testen
curl -I http://localhost
```

### Zeitsynchronisation (NTP)

```bash
timedatectl
chronyc sources -v
chronyc tracking
```

### Firewall (firewalld)

```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

### Feste IP mit nmcli

```bash
sudo nmcli con mod "eth0" ipv4.method manual \
    ipv4.addresses 192.168.1.50/24 \
    ipv4.gateway 192.168.1.1 \
    ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli con up "eth0"
```

### Vorgehen bei Netzwerkproblemen (von unten nach oben)

1. **Link:** `ip link` – Interface up?
2. **IP:** `ip addr` – Adresse vorhanden?
3. **Gateway:** `ping <gateway>`
4. **Internet per IP:** `ping 8.8.8.8`
5. **DNS:** `ping example.com` bzw. `dig example.com`
6. **Dienst/Port:** `ss -tulpn`, `nc -zv host port`
7. **Firewall:** `firewall-cmd --list-all` bzw. `iptables -L -n`

---

## Tag 13 – iptables installieren und konfigurieren

**iptables** steuert den Netfilter-Paketfilter im Kernel. Regeln werden in **Tabellen** und **Chains** organisiert.

### Grundbegriffe

| Tabelle | Zweck |
|---|---|
| `filter` | Standard: Pakete erlauben/blocken |
| `nat` | Adressübersetzung (NAT, Port-Forwarding) |
| `mangle` | Pakete verändern |

| Chain | Bedeutung |
|---|---|
| `INPUT` | Eingehend zum lokalen System |
| `OUTPUT` | Ausgehend vom lokalen System |
| `FORWARD` | Weitergeleitet (Router-Funktion) |

**Targets:** `ACCEPT`, `DROP` (still verwerfen), `REJECT` (mit Fehlermeldung ablehnen), `LOG`.

### Installation

```bash
# RHEL-Familie (firewalld deaktivieren, um Konflikte zu vermeiden)
sudo systemctl disable --now firewalld
sudo dnf install -y iptables-services
sudo systemctl enable --now iptables

# Debian / Ubuntu
sudo apt install -y iptables iptables-persistent
```

### Regeln anzeigen

```bash
sudo iptables -L -n -v --line-numbers
sudo iptables -t nat -L -n -v
sudo iptables -S
```

### Grundkonfiguration (Whitelist-Ansatz)

> ⚠️ **Warnung:** Bei Remote-Servern **zuerst SSH erlauben**, bevor die Default-Policy auf `DROP` gesetzt wird. Sonst sperrst du dich aus!

```bash
# Loopback erlauben
sudo iptables -A INPUT -i lo -j ACCEPT

# Bestehende Verbindungen erlauben
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# SSH, HTTP, HTTPS erlauben
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Ping erlauben
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Standard-Policy: alles andere blocken
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
```

### Weitere nützliche Regeln

```bash
# Bestimmte IP blockieren
sudo iptables -I INPUT -s 203.0.113.50 -j DROP

# SSH nur aus einem Netz erlauben
sudo iptables -A INPUT -p tcp -s 192.168.1.0/24 --dport 22 -j ACCEPT

# Mehrere Ports auf einmal
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443,8080 -j ACCEPT

# Logging vor dem Verwerfen
sudo iptables -A INPUT -j LOG --log-prefix "IPT-DROP: " --log-level 4
```

### Regeln löschen und einfügen

```bash
sudo iptables -D INPUT 3                 # Regel Nr. 3 löschen
sudo iptables -I INPUT 1 -p tcp --dport 8080 -j ACCEPT   # an Position 1 einfügen
sudo iptables -F                         # alle Regeln leeren (Policy beachten!)
```

### NAT und Port-Forwarding

```bash
# IP-Forwarding aktivieren
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system

# Masquerading (Internet-Sharing)
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# Port-Forwarding: extern 8080 -> intern 192.168.1.100:80
sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.100:80
sudo iptables -A FORWARD -p tcp -d 192.168.1.100 --dport 80 -j ACCEPT
```

### Regeln dauerhaft speichern

```bash
# RHEL-Familie
sudo service iptables save          # schreibt nach /etc/sysconfig/iptables

# Debian / Ubuntu
sudo netfilter-persistent save      # schreibt nach /etc/iptables/rules.v4

# Manuell
sudo iptables-save > rules.v4
sudo iptables-restore < rules.v4
```

### Sicherheitsnetz beim Arbeiten per SSH

```bash
# Regeln nach 5 Minuten automatisch zurücksetzen, falls man sich aussperrt
sudo iptables-save > /tmp/iptables.backup
echo "iptables-restore < /tmp/iptables.backup" | at now + 5 minutes
```

---

## Tag 14 – Linux Process Troubleshooting

### Prozesse anzeigen

```bash
ps aux
ps -ef --forest                    # Baumansicht
ps aux --sort=-%cpu | head -10     # Top-CPU
ps aux --sort=-%mem | head -10     # Top-Speicher
pgrep -a nginx
pstree -p
top                                # interaktiv
htop                               # komfortabler (falls installiert)
```

### Wichtige Prozesszustände (Spalte STAT)

| Status | Bedeutung |
|---|---|
| `R` | Running |
| `S` | Sleeping (wartet) |
| `D` | Uninterruptible Sleep (meist I/O-Wait) |
| `T` | Gestoppt |
| `Z` | Zombie (beendet, Eltern haben Status nicht abgeholt) |

### Prozesse beenden

```bash
kill <PID>            # SIGTERM (15) – sauber beenden
kill -9 <PID>         # SIGKILL – erzwingt Beenden (letzter Ausweg)
kill -HUP <PID>       # Konfiguration neu laden
pkill nginx
killall nginx
```

Reihenfolge: erst `SIGTERM`, kurz warten, dann bei Bedarf `SIGKILL`.

### Load Average verstehen

```bash
uptime
# load average: 1.20, 0.80, 0.50  (1, 5, 15 Minuten)
nproc
```

Faustregel: Ein Load dauerhaft **über der Anzahl der CPU-Kerne** deutet auf Überlastung hin. Hoher Load bei niedriger CPU-Auslastung weist oft auf **I/O-Wait** hin.

### Speicher und Swap

```bash
free -h
vmstat 1 5
cat /proc/meminfo | head
```

### Disk-I/O

```bash
iostat -xz 1        # Paket sysstat
iotop               # pro Prozess
```

### Offene Dateien und Ports pro Prozess

```bash
lsof -p <PID>
lsof -i :8080                 # wer nutzt Port 8080?
lsof +L1                      # gelöschte, aber noch offene Dateien (belegen Platz!)
ss -tulpn
```

### Systemaufrufe verfolgen

```bash
sudo strace -p <PID>
sudo strace -f -e trace=network,file -p <PID>
strace -c ls                  # Statistik
```

### Priorität ändern

```bash
nice -n 10 ./job.sh           # mit niedrigerer Priorität starten
renice -n 5 -p <PID>          # laufenden Prozess anpassen
```

### Zombies

Zombies lassen sich nicht per `kill` entfernen. Den **Elternprozess** neu starten oder beenden:

```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
```

### OOM-Killer (Out of Memory)

```bash
sudo dmesg -T | grep -i -E "out of memory|killed process"
journalctl -k | grep -i oom
```

### systemd-Dienste untersuchen

```bash
systemctl status <dienst>
systemctl list-units --failed
journalctl -u <dienst> -f             # Live-Log
journalctl -p err -b                  # Fehler seit letztem Boot
systemd-analyze blame                 # langsame Bootvorgänge
```

### Checkliste bei „Server ist langsam“

1. `uptime` / `top` – Load und Top-Prozesse
2. `free -h` – RAM und Swap
3. `df -h` und `df -i` – Platz und Inodes
4. `iostat -xz 1` – Disk-I/O
5. `ss -s` – Verbindungsanzahl
6. `journalctl -p err -b` und `dmesg -T | tail` – Fehlermeldungen
7. Verdächtigen Prozess mit `strace` / `lsof` analysieren

---

## Cheat Sheet

| Thema | Wichtigste Befehle |
|---|---|
| Ansible | `ansible all -m ping`, `ansible-playbook play.yml --check` |
| MariaDB | `systemctl status mariadb`, `journalctl -u mariadb`, `mysqlcheck` |
| Bash | `set -euo pipefail`, `bash -x`, `shellcheck` |
| Tomcat | `systemctl status tomcat`, `tail -f catalina.out`, Port 8080 |
| Netzwerk | `ip a`, `ss -tulpn`, `dig`, `curl -I`, `nc -zv` |
| iptables | `iptables -L -n -v`, `iptables -A/-I/-D`, `iptables-save` |
| Prozesse | `ps aux`, `top`, `kill`, `lsof`, `strace`, `dmesg` |

---

## Fazit

Die sieben Tage decken einen kompletten Admin-Workflow ab: **automatisieren** (Ansible, Bash), **Dienste betreiben** (MariaDB, Tomcat), **absichern und vernetzen** (Netzwerkdienste, iptables) und **Fehler finden** (Prozess-Troubleshooting). Das Wichtigste bleibt ein systematisches Vorgehen: Status prüfen, Logs lesen, Ressourcen kontrollieren, dann erst Änderungen vornehmen.
