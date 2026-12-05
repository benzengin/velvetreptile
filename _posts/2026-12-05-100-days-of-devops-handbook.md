---
title: "100 Days of DevOps: The Complete English Handbook"
date: 2026-12-05
tags: [devops, linux, git, docker, kubernetes, jenkins, ansible, terraform, aws, handbook, cheat-sheet]
---

{% raw %}
# 100 Days of DevOps: The Complete English Handbook

This handbook combines my notes from the **100 Days of DevOps** course into a single reference. It covers 100 days of hands-on topics: Linux administration, Git, Docker, Kubernetes, Jenkins, Ansible and Terraform. Each day has the key concepts, the most useful commands and configuration examples, and a short troubleshooting guide.

**How to use it**

- Read it front to back as a learning path, or jump to a day when you need a reference.
- Commands are shown for the RHEL family (`dnf`) and Debian/Ubuntu (`apt`) where they differ.
- Hostnames, users, paths, IPs, ports and passwords are **examples**. Replace them with your own values.
- Never commit real passwords, tokens or private keys. Use a secret store (Jenkins credentials, Kubernetes Secrets, Ansible Vault, a cloud secret manager).
- Cloud resources (AWS in Part 14) can cost money. Run `terraform destroy` after experiments.

> **Note:** I wrote these notes while following the course videos. Where a lab used specific names or values, I describe the typical scenario instead. Adjust the details to your own environment.

## Table of Contents

1. [Part 1: Linux Basics (Days 1-7)](#part-1-linux-basics-days-1-7)
2. [Part 2: System Administration (Days 8-14)](#part-2-system-administration-days-8-14)
3. [Part 3: Web Servers and Databases (Days 15-21)](#part-3-web-servers-and-databases-days-15-21)
4. [Part 4: Git Basics (Days 22-28)](#part-4-git-basics-days-22-28)
5. [Part 5: Advanced Git and Docker Setup (Days 29-35)](#part-5-advanced-git-and-docker-setup-days-29-35)
6. [Part 6: Docker Fundamentals (Days 36-42)](#part-6-docker-fundamentals-days-36-42)
7. [Part 7: Docker and Kubernetes (Days 43-49)](#part-7-docker-and-kubernetes-days-43-49)
8. [Part 8: Kubernetes Basics (Days 50-56)](#part-8-kubernetes-basics-days-50-56)
9. [Part 9: Kubernetes Advanced (Days 57-63)](#part-9-kubernetes-advanced-days-57-63)
10. [Part 10: Kubernetes Deep Dive and Jenkins Setup (Days 64-70)](#part-10-kubernetes-deep-dive-and-jenkins-setup-days-64-70)
11. [Part 11: Jenkins CI/CD (Days 71-77)](#part-11-jenkins-cicd-days-71-77)
12. [Part 12: Jenkins Pipelines and Ansible (Days 78-84)](#part-12-jenkins-pipelines-and-ansible-days-78-84)
13. [Part 13: Ansible Automation (Days 85-91)](#part-13-ansible-automation-days-85-91)
14. [Part 14: Terraform IaC (Days 92-100)](#part-14-terraform-iac-days-92-100)

## Day Index

| Day | Topic | Day | Topic |
|---|---|---|---|
| 1 | Users with a non-interactive shell | 51 | Rolling updates in Kubernetes |
| 2 | Temporary users with expiry | 52 | Revert a deployment |
| 3 | Secure root SSH access | 53 | Fix VolumeMounts issues |
| 4 | Script execution permissions | 54 | Shared volumes |
| 5 | SELinux | 55 | Sidecar containers |
| 6 | Cron jobs | 56 | Deploy Nginx on Kubernetes |
| 7 | SSH key authentication | 57 | Print environment variables |
| 8 | Install Ansible | 58 | Deploy Grafana |
| 9 | MariaDB troubleshooting | 59 | Troubleshoot deployments |
| 10 | Bash scripts | 60 | Persistent volumes |
| 11 | Tomcat server | 61 | Init containers |
| 12 | Linux network services | 62 | Secrets |
| 13 | iptables | 63 | Multi-tier app (Iron Gallery) |
| 14 | Process troubleshooting | 64 | Fix a Python app on Kubernetes |
| 15 | SSL for Nginx | 65 | Redis on Kubernetes |
| 16 | Nginx load balancer | 66 | MySQL on Kubernetes |
| 17 | PostgreSQL | 67 | Guest Book app |
| 18 | LAMP server | 68 | Jenkins server |
| 19 | Deploy a web application | 69 | Jenkins plugins |
| 20 | Nginx + PHP-FPM via Unix socket | 70 | Jenkins user access |
| 21 | Git repository on a storage server | 71 | Jenkins job for package install |
| 22 | Clone a repository | 72 | Parameterized builds |
| 23 | Fork a repository | 73 | Scheduled jobs |
| 24 | Create branches | 74 | Database backup job |
| 25 | Merge branches | 75 | Jenkins agents |
| 26 | Manage remotes | 76 | Project security |
| 27 | Revert changes | 77 | Deploy pipeline |
| 28 | Cherry-pick | 78 | Conditional pipelines |
| 29 | Pull requests | 79 | Deployment job |
| 30 | Git hard reset | 80 | Chained builds |
| 31 | Git stash | 81 | Multistage pipeline |
| 32 | Git rebase | 82 | Ansible inventory |
| 33 | Resolve merge conflicts | 83 | Ansible playbook troubleshooting |
| 34 | Git hooks | 84 | Copy data with Ansible |
| 35 | Install Docker | 85 | Create files with Ansible |
| 36 | Nginx container | 86 | Ansible ping module |
| 37 | Copy files into a container | 87 | Install packages with Ansible |
| 38 | Pull Docker images | 88 | Ansible blockinfile |
| 39 | Create an image from a container | 89 | Manage services with Ansible |
| 40 | Docker exec | 90 | ACLs with Ansible |
| 41 | Write a Dockerfile | 91 | Ansible lineinfile |
| 42 | Docker networks | 92 | Jinja2 templates |
| 43 | Docker port mapping | 93 | Ansible conditionals |
| 44 | Docker Compose | 94 | Terraform: VPC |
| 45 | Resolve Dockerfile issues | 95 | Terraform: security group |
| 46 | Deploy an app on containers | 96 | Terraform: EC2 instance |
| 47 | Docker Python app | 97 | Terraform: IAM policy |
| 48 | Kubernetes pods | 98 | Terraform: EC2 in a private subnet |
| 49 | Kubernetes deployments | 99 | Terraform: IAM policy for DynamoDB |
| 50 | Resource limits | 100 | Terraform: CloudWatch alarm |

---

## Part 1: Linux Basics (Days 1-7)

Users, secure access, permissions, SELinux, cron and SSH keys. The guiding principle is **least privilege**: every user, process and file gets only the rights it needs.

### Day 1: Users with a Non-Interactive Shell

Service and backup accounts should not be able to log in interactively. Give them a shell such as `/sbin/nologin` (Debian/Ubuntu: `/usr/sbin/nologin`).

```bash
sudo useradd -s /sbin/nologin svc_backup
sudo useradd -m -s /sbin/nologin -c "Backup Service" svc_backup   # with home and comment
sudo useradd -r -s /sbin/nologin svc_app                          # system user, no home

id svc_backup
getent passwd svc_backup
sudo su - svc_backup          # "This account is currently not available."

sudo usermod -s /sbin/nologin username     # change an existing user's shell
sudo userdel -r svc_backup                 # delete user including home
```

| Shell | Behavior |
|---|---|
| `/bin/bash` | Normal interactive login |
| `/sbin/nologin` | Refuses login with a message |
| `/bin/false` | Refuses login silently (exit code 1) |

`nologin` only blocks **shell logins**. Services running as that user (for example systemd `User=`) still work, and `sudo -u svc_backup <command>` can still run commands.

Useful files: `/etc/passwd` (accounts), `/etc/shadow` (password hashes), `/etc/group`, `/etc/login.defs` (defaults for `useradd`).

### Day 2: Temporary Users with Expiry

Accounts for interns, auditors or contractors can expire automatically.

```bash
sudo useradd -e 2026-12-31 tempuser       # account expires on this date (YYYY-MM-DD)
sudo passwd tempuser
sudo chage -l tempuser                    # show expiry info

sudo usermod -e 2027-01-31 tempuser       # change the date
sudo chage -E -1 tempuser                 # remove expiry
sudo usermod -L tempuser                  # lock
sudo usermod -U tempuser                  # unlock
sudo userdel -r tempuser                  # clean up
```

| Setting | Effect |
|---|---|
| Account expiry (`useradd -e`, `chage -E`) | The whole account is locked on that date |
| Password expiry (`chage -M`) | The password must be changed after N days |

```bash
sudo chage -M 90 -m 7 -W 14 tempuser      # max 90 days, min 7, warn 14 days before
sudo chage -d 0 tempuser                  # force a password change at next login
```

### Day 3: Secure Root SSH Access

Direct SSH login as `root` is risky because the username is known. Disable it and use a normal user with `sudo`.

> **Warning:** Create an admin user and test its login first. Keep your current SSH session open until the test succeeds.

```bash
sudo useradd -m -G wheel admin            # Debian/Ubuntu: -G sudo -s /bin/bash
sudo passwd admin
```

In `/etc/ssh/sshd_config`:

```text
PermitRootLogin no
```

| Value | Meaning |
|---|---|
| `yes` | Root may log in via SSH (insecure) |
| `no` | Root login forbidden |
| `prohibit-password` | Root only with an SSH key |
| `forced-commands-only` | Root only for fixed commands |

```bash
sudo sshd -t                                   # syntax check (no output = OK)
sudo systemctl reload sshd                     # Debian/Ubuntu: ssh
sudo sshd -T | grep -i permitrootlogin         # effective setting

ssh root@server        # -> Permission denied
ssh admin@server       # -> works
```

More hardening: `PasswordAuthentication no` (after key setup), `MaxAuthTries 3`, `LoginGraceTime 30`, `AllowUsers admin devops`.

Logs: `journalctl -u sshd -n 50`, `/var/log/secure` (RHEL) or `/var/log/auth.log` (Debian).

### Day 4: Script Execution Permissions

A script needs the **execute bit** and a valid **shebang** (`#!/bin/bash`) to run as `./script.sh`.

```text
-rwxr-xr--  1 alice dev  120 Dec  1 10:00 script.sh
 │└┬┘└┬┘└┬┘
 │ │  │  └── others: r--  = 4
 │ │  └───── group:  r-x  = 5
 │ └──────── owner:  rwx  = 7
 └────────── type (- file, d directory, l link)
```

| Permission | File | Directory | Value |
|---|---|---|---|
| `r` | read | list contents | 4 |
| `w` | modify | create/delete files | 2 |
| `x` | execute | enter (`cd`) | 1 |

```bash
chmod +x script.sh              # for everyone
chmod u+x script.sh             # owner only
chmod 755 script.sh             # rwxr-xr-x (typical for scripts)
chmod 750 script.sh             # no access for others
chmod -R 755 /opt/scripts

sudo chown alice:dev script.sh
sudo chown -R alice:dev /opt/scripts

bash script.sh                  # run without the execute bit
umask 027                       # new files 640, directories 750
```

| Special bit | Command | Effect |
|---|---|---|
| SUID | `chmod u+s file` | Runs with the owner's rights |
| SGID | `chmod g+s dir` | New files inherit the group |
| Sticky | `chmod +t dir` | Only the owner can delete files (like `/tmp`) |

| Error | Cause / fix |
|---|---|
| `Permission denied` | Missing execute bit: `chmod +x` |
| `bad interpreter: No such file or directory` | Wrong shebang or Windows line endings: `dos2unix script.sh` |
| `command not found` | Not in `PATH`: use `./script.sh` or the full path |
| Fails despite `x` | Filesystem mounted with `noexec` (`mount \| grep noexec`) |

### Day 5: SELinux

**SELinux** is a mandatory access control system in the kernel. It adds a second layer on top of file permissions: even if `chmod` allows access, SELinux can deny it. It is the default on RHEL, Rocky, Alma, CentOS and Fedora.

```bash
sudo dnf install -y selinux-policy selinux-policy-targeted \
    policycoreutils policycoreutils-python-utils setools-console

getenforce
sestatus
```

| Mode | Behavior |
|---|---|
| `Enforcing` | Rules are enforced, violations are blocked and logged |
| `Permissive` | Violations are only logged (for testing) |
| `Disabled` | SELinux is off |

```bash
sudo setenforce 0       # Permissive until reboot
sudo setenforce 1       # Enforcing
```

Permanent setting in `/etc/selinux/config`: `SELINUX=enforcing` and `SELINUXTYPE=targeted`.

> Switching from `disabled` to `enforcing` requires a full relabel: `sudo touch /.autorelabel && sudo reboot`. Start with `permissive` and read the logs first.

**Contexts** have the form `user:role:type:level`. The **type** matters most:

```bash
ls -Z /var/www/html
ps -eZ | grep httpd

sudo chcon -t httpd_sys_content_t /srv/www/index.html            # temporary
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/www(/.*)?" # permanent rule
sudo restorecon -Rv /srv/www                                      # apply rules
```

**Booleans** and **ports**:

```bash
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on       # -P = persistent
sudo setsebool -P httpd_can_network_connect_db on

sudo semanage port -l | grep http
sudo semanage port -a -t http_port_t -p tcp 8080
sudo semanage port -a -t ssh_port_t  -p tcp 2222
```

**Troubleshooting**

```bash
sudo ausearch -m avc -ts recent
sudo sealert -a /var/log/audit/audit.log
sudo ausearch -m avc -ts recent | audit2allow -M mymodule && sudo semodule -i mymodule.pp   # only after review
```

| Symptom | Fix |
|---|---|
| Web server returns 403 although permissions are right | `restorecon -Rv`, correct type (`httpd_sys_content_t`) |
| Service will not start on a new port | `semanage port -a ...` |
| Web app cannot reach database or network | `setsebool -P httpd_can_network_connect(_db) on` |
| Files in the wrong context after `mv` | `mv` keeps the old context: run `restorecon` |

Do not disable SELinux just because something fails. Use permissive mode, read the logs and add the right rule.

### Day 6: Cron Jobs

```bash
sudo dnf install -y cronie
sudo systemctl enable --now crond            # Debian/Ubuntu: cron

crontab -e                  # edit your crontab
crontab -l                  # list
crontab -r                  # delete all (careful)
sudo crontab -e -u alice
```

```text
┌───────── minute        (0-59)
│ ┌─────── hour          (0-23)
│ │ ┌───── day of month  (1-31)
│ │ │ ┌─── month         (1-12)
│ │ │ │ ┌─ day of week   (0-7, 0 and 7 = Sunday)
* * * * *  command
```

```cron
30 2 * * * /usr/local/bin/backup.sh                       # daily at 02:30
*/5 * * * * /usr/local/bin/check.sh                       # every 5 minutes
0 8 * * 1-5 /usr/local/bin/report.sh                      # weekdays at 08:00
0 0 1 * * /usr/local/bin/monthly.sh                       # 1st of the month
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
@reboot /usr/local/bin/startup.sh
```

Special characters: `*` any value, `,` list, `-` range, `/` step. Shortcuts: `@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly`, `@reboot`.

System-wide jobs: `/etc/crontab`, `/etc/cron.d/` (with a user field), and `/etc/cron.hourly|daily|weekly|monthly/`. Access control: `/etc/cron.allow` and `/etc/cron.deny`.

Logs: `/var/log/cron` (RHEL), `grep CRON /var/log/syslog` (Debian), `journalctl -u crond`.

**If a job does not run:** the script is not executable or the path is relative; cron has a minimal `PATH` (use full paths); `%` must be escaped as `\%`; the crontab lacks a trailing newline; output is mailed to nobody (redirect it); SELinux blocks it. `systemd` timers (`systemctl list-timers`) are a modern alternative.

### Day 7: SSH Key Authentication

The **private key** stays on your client, the **public key** goes into `~/.ssh/authorized_keys` on the server. This is safer than passwords and enables scripted logins (for example Ansible).

```bash
ssh-keygen -t ed25519 -C "you@laptop"          # or: ssh-keygen -t rsa -b 4096
ssh-copy-id user@server
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 user@server

ssh user@server
ssh -i ~/.ssh/id_ed25519 -p 2222 user@server
```

`~/.ssh/config`:

```text
Host webserver
    HostName 192.168.1.10
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host *
    ServerAliveInterval 60
```

```bash
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519     # enter the passphrase once per session
```

After testing the key login in a **second session**, disable passwords on the server: `PubkeyAuthentication yes` and `PasswordAuthentication no` in `sshd_config`, then `sudo sshd -t && sudo systemctl reload sshd`.

**Correct permissions are the most common fix:**

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod go-w ~                  # home must not be group/world writable
restorecon -Rv ~/.ssh         # SELinux systems
```

```bash
ssh -v user@server            # -vv, -vvv for more detail
ssh user@server "uptime"
scp file.txt user@server:/tmp/
rsync -avz dir/ user@server:/tmp/dir/
ssh -L 8080:localhost:80 user@server       # local port forwarding
```

| Problem | Cause / fix |
|---|---|
| `Permission denied (publickey)` | Key not in `authorized_keys`, wrong user, wrong permissions |
| Password still requested | Wrong permissions on `~/.ssh`, SELinux context |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600` on the private key |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Server was reinstalled: `ssh-keygen -R server` |

**New-server security checklist:** create an admin user with `sudo`, set up and test key login, set `PermitRootLogin no` and `PasswordAuthentication no`, keep SELinux enforcing, use `nologin` for service accounts, give temporary accounts an expiry date, and keep permissions minimal.

---

## Part 2: System Administration (Days 8-14)

Ansible installation, MariaDB troubleshooting, Bash scripting, Tomcat, network services, iptables and process troubleshooting.

### Day 8: Install Ansible

**Ansible** is an agentless automation tool. The control node connects to managed nodes over SSH. Managed nodes only need Python.

```bash
# RHEL family
sudo dnf install -y epel-release && sudo dnf install -y ansible-core
# Debian / Ubuntu
sudo apt update && sudo apt install -y ansible
# or with pip in a virtual environment
python3 -m venv ~/ansible-venv && source ~/ansible-venv/bin/activate && pip install ansible

ansible --version

ssh-keygen -t ed25519
ssh-copy-id user@192.168.1.10
```

`inventory.ini`:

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

Optional `ansible.cfg` in the project folder:

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = False
remote_user = devops
```

```bash
ansible all -m ping
ansible webservers -m command -a "uptime"
ansible all -b -m package -a "name=htop state=present"     # -b = become (sudo)
```

First playbook:

```yaml
---
- name: Set up web server
  hosts: webservers
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present
    - name: Start and enable nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook playbook.yml --check     # dry run
ansible-playbook playbook.yml
```

| Problem | Cause / fix |
|---|---|
| `UNREACHABLE` | SSH key missing, wrong user, host unreachable |
| `Permission denied` | `become: true` / `-b` missing, check sudo rights |
| `/usr/bin/python not found` | Set `ansible_python_interpreter` or install Python |

### Day 9: MariaDB Troubleshooting

Check in this order: **service status, logs, ports, disk space, permissions, configuration**.

```bash
systemctl status mariadb
journalctl -u mariadb --no-pager -n 100
sudo tail -n 100 /var/log/mariadb/mariadb.log        # RHEL
sudo tail -n 100 /var/log/mysql/error.log            # Debian
```

| Cause | Check / fix |
|---|---|
| Disk full | `df -h`, `df -i`, `du -sh /var/lib/mysql` |
| Wrong data directory permissions | `sudo chown -R mysql:mysql /var/lib/mysql; sudo chmod 755 /var/lib/mysql` |
| Port 3306 in use | `ss -tulpn \| grep 3306` |
| SELinux | `getenforce`, `ausearch -m avc -ts recent`, `restorecon -Rv /var/lib/mysql` |
| Broken configuration | `/etc/my.cnf`, `/etc/my.cnf.d/`; `mariadbd --print-defaults` |
| Stale socket | Stop the service, remove `/var/lib/mysql/mysql.sock`, start again |

**Reset the root password:**

```bash
sudo systemctl stop mariadb
sudo mysqld_safe --skip-grant-tables --skip-networking &
mysql -u root
```

```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewStrongPassword';
FLUSH PRIVILEGES;
```

```bash
sudo pkill mysqld && sudo systemctl start mariadb
```

Useful commands:

```bash
mysql -u root -p -e "SHOW PROCESSLIST;"
mysql -u root -p -e "SHOW VARIABLES LIKE 'max_connections';"
mysqlcheck -u root -p --all-databases --check          # or --auto-repair
mysqldump -u root -p --all-databases > backup.sql
```

| Message | Meaning |
|---|---|
| `Can't connect to local MySQL server through socket` | Service not running or wrong socket path |
| `Access denied for user` | Wrong password, host part of the user or privileges |
| `Too many connections` | Raise `max_connections` or close connections |
| `Table is marked as crashed` | `mysqlcheck --auto-repair` / `REPAIR TABLE` |

### Day 10: Bash Scripts

```bash
#!/usr/bin/env bash
set -euo pipefail      # stop on errors, undefined variables and pipe failures

NAME="World"
echo "Hello ${NAME}"
echo "Script: $0, first arg: $1, all: $@, count: $#, last exit code: $?"
TODAY=$(date +%F)
```

```bash
chmod +x script.sh && ./script.sh
```

Conditions, loops, functions and `case`:

```bash
if [[ -f /etc/passwd ]]; then echo "file exists"
elif [[ -d /etc/passwd ]]; then echo "directory"
else echo "missing"; fi

for i in 1 2 3; do echo "run $i"; done
for f in /var/log/*.log; do echo "$f"; done
while read -r line; do echo "$line"; done < list.txt

log() { echo "[$(date '+%F %T')] $*"; }
log "Backup started"

case "$1" in
    start) echo "Starting" ;;
    stop)  echo "Stopping" ;;
    *)     echo "Usage: $0 {start|stop}"; exit 1 ;;
esac
```

| Test | Meaning |
|---|---|
| `-f` / `-d` | file / directory exists |
| `-r` `-w` `-x` | readable / writable / executable |
| `-z` / `-n` | string empty / not empty |
| `-eq -ne -lt -gt` | numeric comparison |
| `==` `!=` | string comparison |

Practical backup script:

```bash
#!/usr/bin/env bash
set -euo pipefail
SRC="/var/www"; DEST="/backup"; KEEP_DAYS=7
STAMP=$(date +%F_%H-%M)

mkdir -p "$DEST"
tar -czf "$DEST/www_$STAMP.tar.gz" "$SRC"
find "$DEST" -name "www_*.tar.gz" -mtime +"$KEEP_DAYS" -delete
echo "Backup created: $DEST/www_$STAMP.tar.gz"
```

Schedule it with cron: `30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1`.

Tips: always quote variables (`"$VAR"`), check syntax with `bash -n`, debug with `bash -x`, and lint with `shellcheck`.

### Day 11: Install and Configure Tomcat

**Apache Tomcat** runs Java web applications (WAR files). Default port: **8080**.

```bash
sudo dnf install -y java-17-openjdk-devel        # Debian: apt install -y openjdk-17-jdk
java -version

sudo useradd -r -m -U -d /opt/tomcat -s /bin/false tomcat
cd /tmp && wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.XX/bin/apache-tomcat-10.1.XX.tar.gz
sudo mkdir -p /opt/tomcat
sudo tar -xzf apache-tomcat-10.1.XX.tar.gz -C /opt/tomcat --strip-components=1
sudo chown -R tomcat:tomcat /opt/tomcat && sudo chmod +x /opt/tomcat/bin/*.sh
```

Replace `XX` with the current version. systemd unit `/etc/systemd/system/tomcat.service`:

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
sudo systemctl daemon-reload && sudo systemctl enable --now tomcat
sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload
```

Manager access in `/opt/tomcat/conf/tomcat-users.xml`:

```xml
<role rolename="manager-gui"/>
<user username="admin" password="StrongPassword" roles="manager-gui"/>
```

By default the manager is reachable only from localhost. For remote access, edit `webapps/manager/META-INF/context.xml` and restrict `RemoteAddrValve` to trusted IPs.

| Path | Content |
|---|---|
| `/opt/tomcat/conf/server.xml` | Main configuration (ports, connectors) |
| `/opt/tomcat/webapps/` | Deployed applications (WAR) |
| `/opt/tomcat/logs/catalina.out` | Main log |

Deploy: `sudo cp myapp.war /opt/tomcat/webapps/` (auto-unpacked, available at `http://server:8080/myapp`). Change the port by editing the `<Connector port="8080" ...>` in `server.xml`.

Troubleshooting: `tail -f /opt/tomcat/logs/catalina.out`, `ss -tulpn | grep 8080`, `journalctl -u tomcat`. Typical causes: wrong `JAVA_HOME`, wrong ownership of `/opt/tomcat`, firewall, `OutOfMemoryError` (raise `-Xmx`), 403 in the manager (valve or role).

### Day 12: Linux Network Services

```bash
ip addr show; ip route show; ip link show
hostnamectl; nmcli device status; nmcli connection show

ss -tulpn                          # listening ports and processes
ss -tn state established
ping -c 4 8.8.8.8; traceroute example.com
curl -I https://example.com
nc -zv server 22                   # port test

cat /etc/resolv.conf /etc/hosts
dig example.com; dig @8.8.8.8 example.com MX; resolvectl status
```

Name resolution order is set in `/etc/nsswitch.conf` (`hosts:` line).

**SSH hardening** (`/etc/ssh/sshd_config`): `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`. Then `sudo sshd -t && sudo systemctl reload sshd`.

```bash
sudo systemctl enable --now nginx          # or httpd
sudo nginx -t && curl -I http://localhost

timedatectl; chronyc sources -v; chronyc tracking     # time sync

sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload

sudo nmcli con mod "eth0" ipv4.method manual \
    ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli con up "eth0"
```

**Troubleshoot bottom-up:** link (`ip link`) → IP (`ip addr`) → gateway (`ping <gateway>`) → internet by IP (`ping 8.8.8.8`) → DNS (`dig example.com`) → service and port (`ss -tulpn`, `nc -zv`) → firewall (`firewall-cmd --list-all`, `iptables -L -n`).

### Day 13: iptables

**iptables** controls the kernel's Netfilter packet filter through **tables** and **chains**.

| Table | Purpose |
|---|---|
| `filter` | Default: allow/block packets |
| `nat` | Address translation (NAT, port forwarding) |
| `mangle` | Packet modification |

Chains: `INPUT` (to this host), `OUTPUT` (from this host), `FORWARD` (routed traffic). Targets: `ACCEPT`, `DROP` (silent), `REJECT` (with error), `LOG`.

```bash
# RHEL family: disable firewalld to avoid conflicts
sudo systemctl disable --now firewalld
sudo dnf install -y iptables-services && sudo systemctl enable --now iptables
# Debian / Ubuntu
sudo apt install -y iptables iptables-persistent

sudo iptables -L -n -v --line-numbers
sudo iptables -t nat -L -n -v
```

> **Warning:** On a remote server allow SSH **before** setting the default policy to `DROP`, or you will lock yourself out.

```bash
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
```

More rules:

```bash
sudo iptables -I INPUT -s 203.0.113.50 -j DROP                         # block an IP
sudo iptables -A INPUT -p tcp -s 192.168.1.0/24 --dport 22 -j ACCEPT   # SSH from one network
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443,8080 -j ACCEPT
sudo iptables -A INPUT -j LOG --log-prefix "IPT-DROP: "
sudo iptables -D INPUT 3                                               # delete rule 3
sudo iptables -I INPUT 1 -p tcp --dport 8080 -j ACCEPT                 # insert at position 1
```

NAT and port forwarding:

```bash
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-forward.conf && sudo sysctl --system
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.100:80
sudo iptables -A FORWARD -p tcp -d 192.168.1.100 --dport 80 -j ACCEPT
```

Persist rules: `sudo service iptables save` (RHEL, writes `/etc/sysconfig/iptables`), `sudo netfilter-persistent save` (Debian), or `iptables-save > rules.v4` and `iptables-restore < rules.v4`.

**Safety net while working over SSH:**

```bash
sudo iptables-save > /tmp/iptables.backup
echo "iptables-restore < /tmp/iptables.backup" | at now + 5 minutes
```

### Day 14: Process Troubleshooting

```bash
ps aux
ps -ef --forest
ps aux --sort=-%cpu | head -10
ps aux --sort=-%mem | head -10
pgrep -a nginx; pstree -p
top; htop
```

| State (STAT) | Meaning |
|---|---|
| `R` | Running |
| `S` | Sleeping |
| `D` | Uninterruptible sleep (usually I/O wait) |
| `T` | Stopped |
| `Z` | Zombie (finished, parent has not collected its status) |

```bash
kill <PID>            # SIGTERM (15): clean shutdown
kill -9 <PID>         # SIGKILL: last resort
kill -HUP <PID>       # reload configuration
pkill nginx; killall nginx
```

Try `SIGTERM` first, wait a moment, then `SIGKILL` if needed.

**Load average** (`uptime`): compare with the number of cores (`nproc`). A load above the core count means overload. High load with low CPU usually means **I/O wait**.

```bash
free -h; vmstat 1 5                  # memory
iostat -xz 1; iotop                  # disk I/O
lsof -p <PID>; lsof -i :8080         # open files and ports
lsof +L1                             # deleted but still open files (they use disk space)
sudo strace -p <PID>
sudo strace -f -e trace=network,file -p <PID>
nice -n 10 ./job.sh; renice -n 5 -p <PID>
```

Zombies cannot be killed: restart or end the **parent** process (`ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'`).

OOM killer: `sudo dmesg -T | grep -i -E "out of memory|killed process"`.

systemd: `systemctl list-units --failed`, `journalctl -u <service> -f`, `journalctl -p err -b`, `systemd-analyze blame`.

**"The server is slow" checklist:** `uptime`/`top` → `free -h` → `df -h` and `df -i` → `iostat -xz 1` → `ss -s` → `journalctl -p err -b` and `dmesg -T | tail` → inspect the suspicious process with `strace`/`lsof`.

---

## Part 3: Web Servers and Databases (Days 15-21)

Nginx with SSL, load balancing, PostgreSQL, LAMP, web application deployment, PHP-FPM and a central Git repository.

### Day 15: SSL for Nginx

**TLS/SSL** encrypts traffic between browser and server. You need a **certificate** (public) and a **private key**. Labs use a self-signed certificate; production uses a CA such as Let's Encrypt.

```bash
sudo dnf install -y nginx            # Debian: apt install -y nginx
sudo systemctl enable --now nginx

sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt \
    -subj "/C=DE/ST=BW/L=Pforzheim/O=Lab/CN=example.local"
sudo chmod 600 /etc/nginx/ssl/nginx.key
```

`/etc/nginx/conf.d/example.conf`:

```nginx
server {
    listen 80;
    server_name example.local;
    return 301 https://$host$request_uri;      # HTTP -> HTTPS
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
sudo nginx -t && sudo systemctl reload nginx
sudo firewall-cmd --permanent --add-service=https && sudo firewall-cmd --reload

curl -k https://localhost                       # -k ignores certificate validation
openssl s_client -connect localhost:443 -servername example.local
openssl x509 -in /etc/nginx/ssl/nginx.crt -noout -dates -subject

# Production: Let's Encrypt
sudo certbot --nginx -d example.com -d www.example.com
sudo certbot renew --dry-run
```

| Problem | Cause / fix |
|---|---|
| `cannot load certificate` | Wrong path or unreadable file |
| Browser warning | Normal for self-signed certificates |
| Port 443 unreachable | Firewall or security group; `ss -tulpn \| grep 443` |
| Key does not match certificate | Compare `openssl x509 -noout -modulus` and `openssl rsa -noout -modulus` hashes |

### Day 16: Nginx as a Load Balancer

A load balancer distributes requests across several backends for availability and scale.

```nginx
upstream backend {
    server 172.16.238.10:8080;
    server 172.16.238.11:8080;
    server 172.16.238.12:8080 backup;      # used only if the others fail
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

Remove the default server block if it uses the same port.

| Method | Directive | Behavior |
|---|---|---|
| Round robin | (default) | In turn |
| Weighted | `server ... weight=3;` | More traffic to stronger servers |
| Least connections | `least_conn;` | Server with the fewest active connections |
| IP hash | `ip_hash;` | Same client always reaches the same server |

```nginx
upstream backend {
    least_conn;
    server app01:8080 weight=3;
    server app02:8080;
    server app03:8080 max_fails=3 fail_timeout=30s;
    server app04:8080 down;                 # temporarily out of rotation
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
for i in {1..6}; do curl -s http://localhost/; echo; done
sudo setsebool -P httpd_can_network_connect 1      # SELinux: allow proxying to backends
```

**502 Bad Gateway:** backend unreachable, wrong port, SELinux or firewall. **504 Gateway Timeout:** backend too slow (`proxy_read_timeout`). Logs: `/var/log/nginx/error.log` and `access.log`.

### Day 17: PostgreSQL

```bash
# RHEL family
sudo dnf install -y postgresql-server postgresql-contrib
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
# Debian / Ubuntu (initializes automatically)
sudo apt install -y postgresql postgresql-contrib

sudo -i -u postgres
psql
```

```sql
CREATE USER appuser WITH PASSWORD 'StrongPassword';
CREATE DATABASE appdb OWNER appuser;
GRANT ALL PRIVILEGES ON DATABASE appdb TO appuser;
```

**Remote access** needs two files (`/var/lib/pgsql/data/` on RHEL, `/etc/postgresql/<version>/main/` on Debian).

`postgresql.conf`:

```text
listen_addresses = '*'          # or 'localhost,192.168.1.20'
port = 5432
```

`pg_hba.conf` (who may connect and how):

```text
# TYPE  DATABASE  USER      ADDRESS            METHOD
local   all       postgres                     peer
host    appdb     appuser   192.168.1.0/24     scram-sha-256
```

```bash
sudo systemctl restart postgresql
sudo firewall-cmd --permanent --add-port=5432/tcp && sudo firewall-cmd --reload
psql -h 192.168.1.20 -U appuser -d appdb

pg_dump -U appuser -h localhost appdb > appdb.sql
pg_dumpall -U postgres > all_dbs.sql
psql -U appuser -d appdb < appdb.sql
```

| psql | Meaning |
|---|---|
| `\l` | List databases |
| `\c appdb` | Connect to a database |
| `\dt` / `\d table` | List tables / describe a table |
| `\du` | List roles |
| `\q` | Quit |

| Message | Cause |
|---|---|
| `Peer authentication failed` | `pg_hba.conf` requires `peer`: use the matching OS user or change the method |
| `no pg_hba.conf entry for host` | Client IP not allowed |
| `Connection refused` | Service down or `listen_addresses` wrong |
| `password authentication failed` | Wrong password or method |

### Day 18: LAMP Server

**LAMP** = Linux, Apache, MariaDB/MySQL, PHP.

```bash
sudo dnf install -y httpd mariadb-server php php-mysqlnd
# Debian: apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql
sudo systemctl enable --now httpd mariadb            # Debian: apache2

sudo firewall-cmd --permanent --add-service={http,https} && sudo firewall-cmd --reload
sudo mysql_secure_installation
```

```sql
CREATE DATABASE webdb;
CREATE USER 'webuser'@'localhost' IDENTIFIED BY 'StrongPassword';
GRANT ALL PRIVILEGES ON webdb.* TO 'webuser'@'localhost';
FLUSH PRIVILEGES;
```

Test PHP and the database connection (delete test files afterwards):

```bash
echo "<?php phpinfo();" | sudo tee /var/www/html/info.php
curl http://localhost/info.php | head
```

```php
<?php
$conn = new mysqli("localhost", "webuser", "StrongPassword", "webdb");
if ($conn->connect_error) { die("Error: " . $conn->connect_error); }
echo "Connection successful";
```

| Path | Content |
|---|---|
| `/etc/httpd/conf/httpd.conf` (RHEL), `/etc/apache2/apache2.conf` (Debian) | Main configuration |
| `/etc/httpd/conf.d/` | Additional configuration |
| `/var/www/html/` | Default DocumentRoot |
| `/var/log/httpd/`, `/var/log/apache2/` | Logs |

```bash
sudo apachectl configtest && sudo systemctl reload httpd
```

Troubleshooting: PHP shown as plain text means the PHP module is missing (restart Apache). Database errors from PHP: install `php-mysqlnd` and run `sudo setsebool -P httpd_can_network_connect_db 1`. 403 Forbidden: `sudo chown -R apache:apache /var/www/html && sudo restorecon -Rv /var/www/html`.

### Day 19: Install and Configure a Web Application

> The lab application and ports may differ. This is the general procedure with Apache.

```bash
sudo dnf install -y httpd php php-mysqlnd && sudo systemctl enable --now httpd

sudo mkdir -p /var/www/html/myapp
sudo cp -r /home/user/myapp/* /var/www/html/myapp/
sudo chown -R apache:apache /var/www/html/myapp
sudo find /var/www/html/myapp -type d -exec chmod 755 {} \;
sudo find /var/www/html/myapp -type f -exec chmod 644 {} \;
sudo restorecon -Rv /var/www/html/myapp
```

**Use a different port** (`/etc/httpd/conf/httpd.conf`: `Listen 8080`):

```bash
sudo semanage port -a -t http_port_t -p tcp 8080       # SELinux must know the port
sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload
sudo systemctl restart httpd
```

**Virtual host** `/etc/httpd/conf.d/myapp.conf`:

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

**Alias** (serve a directory outside the DocumentRoot):

```apache
Alias /blog /var/www/blog
<Directory /var/www/blog>
    Require all granted
</Directory>
```

Database: `mysql -u root -p -e "CREATE DATABASE appdb;"` and import `schema.sql`. Credentials live in the app config (`config.php`, `.env`): `chmod 640` it.

Verify: `sudo apachectl configtest && sudo systemctl reload httpd`, `curl -I http://localhost/myapp`, `sudo tail -f /var/log/httpd/error_log`.

### Day 20: Nginx and PHP-FPM via Unix Socket

Nginx cannot run PHP itself. It forwards `.php` requests to **PHP-FPM** via FastCGI, over TCP (`127.0.0.1:9000`) or a **Unix socket** (slightly faster locally and protected by file permissions).

```bash
sudo dnf install -y nginx php-fpm php-mysqlnd          # Debian: nginx php-fpm php-mysql
```

PHP-FPM pool `/etc/php-fpm.d/www.conf` (Debian: `/etc/php/<version>/fpm/pool.d/www.conf`, user `www-data`):

```ini
user  = nginx
group = nginx
listen = /run/php-fpm/www.sock
listen.owner = nginx
listen.group = nginx
listen.mode  = 0660
```

`/etc/nginx/conf.d/php.conf`:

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

    location ~ /\.ht { deny all; }
}
```

```bash
sudo systemctl enable --now php-fpm        # Debian: php8.x-fpm
sudo nginx -t && sudo systemctl restart nginx php-fpm
ls -l /run/php-fpm/www.sock

echo "<?php phpinfo();" | sudo tee /var/www/html/info.php && curl -I http://localhost/info.php
```

| | Unix socket | TCP |
|---|---|---|
| Speed | Slightly faster (local) | Slightly more overhead |
| Protection | File permissions | Firewall / bind address |
| Across hosts | No | Yes |

| Problem | Cause / fix |
|---|---|
| `502 Bad Gateway` | PHP-FPM not running or wrong socket path |
| `connect() to unix:... failed (13: Permission denied)` | `listen.owner/group/mode` do not match the Nginx user |
| `File not found.` | Wrong `root` or `SCRIPT_FILENAME` |
| PHP file is downloaded | `location ~ \.php$` missing or not matching |

Logs: `/var/log/nginx/error.log`, `/var/log/php-fpm/www-error.log`.

### Day 21: Git Repository on a Storage Server

A central repository is a **bare repository**: it holds only Git data and has no working directory.

```bash
sudo dnf install -y git
sudo mkdir -p /opt/project.git && cd /opt/project.git
sudo git init --bare
sudo chown -R devuser:devuser /opt/project.git
git symbolic-ref HEAD refs/heads/main            # optional: default branch
```

Use it from a client:

```bash
git clone devuser@storage-server:/opt/project.git
cd project && echo "Hello" > README.md
git add README.md && git commit -m "Initial commit" && git push origin main

# or connect an existing project
git remote add origin devuser@storage-server:/opt/project.git
git push -u origin main
```

Shared access for several users:

```bash
sudo groupadd gitusers && sudo usermod -aG gitusers alice
sudo chgrp -R gitusers /opt/project.git && sudo chmod -R g+rwX /opt/project.git
sudo git -C /opt/project.git config core.sharedRepository group
```

**Hook for automatic deployment** (`/opt/project.git/hooks/post-receive`, then `chmod +x`):

```bash
#!/bin/bash
TARGET="/var/www/html"
GIT_DIR="/opt/project.git"
git --work-tree="$TARGET" --git-dir="$GIT_DIR" checkout -f main
```

Troubleshooting: `Permission denied (publickey)` (add your key with `ssh-copy-id`), `not a git repository` (check the path), `insufficient permission for adding an object` (group permissions and `core.sharedRepository`), `dubious ownership` (`git config --global --add safe.directory /opt/project.git`).

---

## Part 4: Git Basics (Days 22-28)

Clone, fork, branches, merge, remotes, revert and cherry-pick.

```text
Working Directory --git add--> Staging Area --git commit--> Local Repository --git push--> Remote
```

One-time setup:

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```

The default branch is `main` or `master` depending on the setup.

### Day 22: Clone a Repository

Cloning creates a full local copy including history. The source is registered as the remote `origin`.

```bash
git clone devuser@storage-server:/opt/project.git                 # SSH (see Day 21)
git clone devuser@storage-server:/opt/project.git /home/dev/myproject
git clone https://github.com/user/repo.git                        # HTTPS
git clone -b develop --single-branch https://github.com/user/repo.git
git clone --depth 1 https://github.com/user/repo.git              # shallow clone

cd project
git remote -v; git branch -a; git log --oneline -5; git status
```

| Problem | Cause / fix |
|---|---|
| `Permission denied (publickey)` | `ssh-copy-id devuser@storage-server` |
| `repository ... does not exist` | Wrong path or hostname |
| `destination path already exists` | Target folder is not empty |
| `dubious ownership` | `git config --global --add safe.directory /path/to/repo` |

### Day 23: Fork a Repository

A **fork** is your own server-side copy of someone else's repository (GitHub, GitLab, Gitea). It is a platform feature, not a Git command. You push to your fork and open a **pull request** back to the original.

```bash
# 1. Click "Fork" in the web UI
git clone https://github.com/YOUR-USER/project.git && cd project
git remote add upstream https://github.com/ORIGINAL-USER/project.git
git remote -v

git switch -c feature/my-feature
git add . && git commit -m "Describe the change"
git push -u origin feature/my-feature          # then open a pull request
```

Keep the fork up to date:

```bash
git fetch upstream
git switch main
git merge upstream/main           # or: git rebase upstream/main
git push origin main
```

| | Clone | Fork |
|---|---|---|
| Level | Local (your machine) | Server (platform) |
| Write access | Only if the remote allows it | Always on your own fork |
| Purpose | Work locally | Contribute to other projects |

### Day 24: Create Branches

A **branch** is a movable pointer to a commit. It lets you work in parallel without touching the main line.

```bash
git branch                    # local branches (* = current)
git branch -a                 # incl. remote branches
git branch -vv                # tracking info

git branch feature-login
git switch feature-login             # git checkout feature-login (classic)
git switch -c feature-login          # create and switch
git switch -c hotfix abc1234         # start at a specific commit

git branch -m old new                # rename
git branch -d feature-login          # delete (only if merged)
git branch -D feature-login          # force delete
git push origin --delete feature-login

git push -u origin feature-login     # -u sets tracking
```

Typical flow: `git switch main && git pull && git switch -c feature/new-page`, work, `git add . && git commit -m "..."`, `git push -u origin feature/new-page`.

Prefixes: `feature/`, `bugfix/`, `hotfix/`, `release/`.

### Day 25: Merge Branches

Switch to the **target** branch, then merge.

```bash
git switch main
git merge feature-login
```

**Fast-forward:** if `main` has no new commits, the pointer just moves forward. **Three-way merge:** if both branches have new commits, Git creates a merge commit.

```bash
git merge --no-ff feature-login      # always create a merge commit
git merge --ff-only feature-login    # abort unless fast-forward is possible
git merge --squash feature-login     # combine all commits, then commit yourself
```

**Resolving conflicts** (both branches changed the same lines):

```text
<<<<<<< HEAD
Version from main
=======
Version from feature-login
>>>>>>> feature-login
```

```bash
git status                    # files marked "both modified"
# edit the file, keep what you want, REMOVE the markers
git add index.html
git commit                    # accept the default merge message
git merge --abort             # or cancel the merge

git checkout --ours   file.txt     # take the current branch's version
git checkout --theirs file.txt     # take the incoming branch's version
```

Clean up: `git branch -d feature-login`, `git push origin main`, `git push origin --delete feature-login`.

| | Merge | Rebase |
|---|---|---|
| History | Preserved, merge commit added | Linearized, commits rewritten |
| Use for | Shared/public branches | Local, unpushed branches |

### Day 26: Manage Remotes

A **remote** is a named reference to another repository. `origin` is the default created by `git clone`.

```bash
git remote -v
git remote show origin
git remote add backup devuser@storage-server:/opt/backup.git
git remote rename backup mirror
git remote set-url origin https://github.com/user/new-repo.git
git remote remove mirror

git fetch origin; git fetch --all         # download only
git pull; git pull --rebase               # fetch + merge / rebase
git push origin main
git push -u origin main                   # set upstream
git push --all origin; git push --tags

git branch -vv
git branch -u origin/main
git fetch --prune                         # remove stale remote-tracking branches
```

| Command | Effect |
|---|---|
| `git fetch` | Downloads new commits; your working state stays untouched |
| `git pull` | `fetch` plus merge into the current branch |

Use several remotes at once: add `origin` and `storage`, then `git push origin main` and `git push storage main`.

| Problem | Cause / fix |
|---|---|
| `remote origin already exists` | Use `git remote set-url` |
| `rejected (non-fast-forward)` | Remote has new commits: `git pull`, then push |
| `no upstream branch` | `git push -u origin <branch>` |

### Day 27: Revert Changes

| Situation | Command |
|---|---|
| Discard working-directory changes | `git restore file` |
| Remove a file from staging | `git restore --staged file` |
| Fix the last commit | `git commit --amend` |
| Undo a **published** commit | `git revert <commit>` |
| Move the branch back (local only) | `git reset` |

```bash
git restore file.txt            # back to last commit
git restore .                   # discard everything (irreversible)
git restore --staged file.txt   # unstage, keep the change

git log --oneline
git revert e5f6a7b              # new commit that undoes e5f6a7b
git revert --no-edit HEAD
git revert HEAD~2..HEAD
git revert -n e5f6a7b           # apply but do not commit
git revert -m 1 <merge-commit>
git push
```

`revert` keeps the history and adds an inverse commit, which is why it is safe for shared branches.

```bash
git reset --soft  HEAD~1     # undo commit, keep changes staged
git reset --mixed HEAD~1     # (default) undo commit, keep changes unstaged
git reset --hard  HEAD~1     # undo commit AND delete changes
```

| Mode | Commit | Staging | Working directory |
|---|---|---|---|
| `--soft` | undone | kept | kept |
| `--mixed` | undone | cleared | kept |
| `--hard` | undone | cleared | **overwritten** |

> Never use `reset --hard` plus `push --force` on shared branches.

```bash
git add forgotten.txt && git commit --amend -m "New message"
git reflog                       # find "lost" commits
git reset --hard HEAD@{2}
git switch -c rescue <commit>
```

### Day 28: Cherry-Pick

Cherry-pick applies **individual commits** from another branch to the current one. Git creates a new commit with the same change but a different ID.

```bash
git log feature --oneline          # find the commit ID
git switch main
git cherry-pick e5f6a7b

git cherry-pick a1b2c3d e5f6a7b          # several commits
git cherry-pick a1b2c3d^..e5f6a7b        # a range, including the first
git cherry-pick -n e5f6a7b               # apply without committing
git cherry-pick -x e5f6a7b               # add "cherry picked from ..." to the message
git cherry-pick -m 1 <merge-commit>
```

Conflicts:

```bash
git status
# fix the files
git add file.txt && git cherry-pick --continue
git cherry-pick --abort       # or --skip
```

Typical uses: take a **hotfix** into a release branch, move a commit made on the **wrong branch**, or pull a single feature forward. The commit now exists twice (different IDs), which can cause conflicts on later merges. Pick dependent commits in their original order.

**Git cheat sheet**

| Task | Command |
|---|---|
| Clone | `git clone <url>` |
| New branch | `git switch -c <name>` |
| Merge | `git switch main && git merge <branch>` |
| Abort merge | `git merge --abort` |
| Add remote | `git remote add <name> <url>` |
| Push new branch | `git push -u origin <branch>` |
| Discard file changes | `git restore <file>` |
| Undo shared commit | `git revert <commit>` |
| Take one commit | `git cherry-pick <commit>` |
| Recover lost commits | `git reflog` |

**Rules of thumb:** never rewrite history that others already have (`revert` for shared, `reset` only locally); check `git status` and `git log --oneline` before big operations; pull before you push; keep commits small and meaningful.

---

## Part 5: Advanced Git and Docker Setup (Days 29-35)

Pull requests, hard reset, stash, rebase, merge conflicts, hooks and installing Docker.

### Day 29: Manage Pull Requests

A **pull request (PR)** (GitLab: *merge request*) asks to merge one branch into another. It gives room for code review, discussion and automated checks before code reaches the main branch. PRs are a hosting-platform feature (GitHub, GitLab, Gitea, Bitbucket), not a Git command.

```text
feature branch --push--> remote --pull request--> review --approve + merge--> main
```

```bash
git switch main && git pull
git switch -c feature/new-page
git add . && git commit -m "Add new page"
git push -u origin feature/new-page          # then open the PR in the web UI

# GitHub CLI
gh pr create --base main --head feature/new-page --title "Add new page" --body "What and why"
gh pr list; gh pr view 12
gh pr checkout 12                             # test a PR locally
gh pr merge 12 --squash
```

Address review feedback by committing to the same branch and pushing. The PR updates automatically.

| Merge strategy | Result | Good for |
|---|---|---|
| Merge commit | All commits plus a merge commit | Full history |
| Squash and merge | All commits become one | Clean linear history |
| Rebase and merge | Commits appended one by one | Linear history without merge commit |

After merging: `git switch main && git pull`, `git branch -d feature/new-page`, `git push origin --delete feature/new-page`, `git fetch --prune`.

Review locally: `git log main..feature/new-page --oneline` and `git diff main...feature/new-page`.

Good practice: small focused PRs, a clear title and description (what, why, how tested), keep the branch current with the target, and use branch protection (review plus passing checks).

### Day 30: Git Hard Reset

`git reset --hard` moves the current branch **and** overwrites the working directory. Later commits and uncommitted changes are lost from your working tree.

```bash
git log --oneline
git reset --hard c3d4e5f          # to a specific commit
git reset --hard HEAD~1           # one commit back
git reset --hard HEAD~3
git reset --hard origin/main      # exactly match the remote
git reset --hard HEAD             # only discard uncommitted changes
```

Match the remote exactly and remove untracked files:

```bash
git fetch origin
git reset --hard origin/main
git clean -n          # dry run first
git clean -fd
```

A normal `push` is rejected after a reset because histories diverge:

```bash
git push --force-with-lease origin main
```

`--force-with-lease` is safer than `--force`: it fails if someone else pushed in the meantime. On shared branches, coordinate with your team, or use `git revert` instead.

**Recover with the reflog:**

```bash
git reflog
git reset --hard e5f6a7b            # restore the old state
git switch -c rescue e5f6a7b        # or keep it as a branch
```

Changes that were **never committed** cannot be recovered, so use `git stash` first when in doubt. Before risky resets create a safety pointer: `git branch backup-before-reset`.

| | `git reset --hard` | `git revert` |
|---|---|---|
| History | Rewritten | Kept, new commit added |
| Shared branches | **No** (needs force push) | **Yes** |
| Data loss | Possible | No |

### Day 31: Git Stash

**Stash** shelves uncommitted changes so you get a clean working directory, for example to switch branches for a hotfix.

```bash
git stash                              # shelve changes
git stash push -m "login form WIP"
git stash list
git stash pop                          # apply the newest stash and drop it
git stash apply                        # apply but keep it
git stash drop stash@{0}
git stash clear

git stash -u                           # include untracked files
git stash push -m "config only" -- config/app.conf
git stash push -p                      # choose interactively
git stash show -p stash@{1}            # show the diff
git stash apply stash@{1}              # apply a specific stash
git stash branch feature/from-stash stash@{0}
```

Example: `git stash push -m "WIP"` → `git switch main` → fix → `git switch feature` → `git stash pop`.

By default only changes to **tracked** files are stashed. New files need `-u`. If `stash pop` conflicts, the stash is kept: resolve the files, `git add`, then `git stash drop`. For long-running work, a WIP commit on its own branch is safer than a stash.

### Day 32: Git Rebase

**Rebase** replays your commits on top of a new base for a **linear history**.

```text
Before:   A---B---E---F   main
               \
                C---D     feature

After "git rebase main" on feature:

          A---B---E---F   main
                       \
                        C'---D'   feature      (new commits, new IDs)
```

```bash
git switch feature
git rebase main
git switch main && git merge feature      # fast-forward

# conflicts
git status
# fix the files
git add file.txt
git rebase --continue
git rebase --skip
git rebase --abort
```

**Interactive rebase** to clean up history:

```bash
git rebase -i HEAD~4
git rebase -i main
```

```text
pick   a1b2c3d Add login form
fixup  b2c3d4e Fix typo
fixup  c3d4e5f Another typo
pick   d4e5f6a Add validation
```

| Command | Effect |
|---|---|
| `pick` | Keep the commit |
| `reword` | Change the commit message |
| `edit` | Stop to amend the commit |
| `squash` | Meld into the previous commit (combine messages) |
| `fixup` | Like squash, discard the message |
| `drop` | Delete the commit |

```bash
git pull --rebase
git config --global pull.rebase true

git fetch origin && git rebase origin/main
git push --force-with-lease            # needed because history changed

git reflog && git reset --hard HEAD@{5}   # undo a rebase
git rebase --onto main old-base feature   # move part of a branch
```

| | Merge | Rebase |
|---|---|---|
| History | True history, merge commit | Linear and tidy |
| Commits | Unchanged | Recreated (new IDs) |
| Conflicts | Once | Possibly per commit |
| Shared branches | **Safe** | **Dangerous** |

> **Golden rule:** never rebase commits that are already on a shared remote and used by others.

### Day 33: Resolve Merge Conflicts

A conflict occurs when Git cannot combine changes automatically, typically when both branches changed the same lines or one deleted a file the other changed.

```bash
git merge feature
# CONFLICT (content): Merge conflict in index.html
git status
# both modified:   index.html
```

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Start: version from the **current** branch |
| `=======` | Separator |
| `>>>>>>> feature` | End: version from the **incoming** branch |

Steps: run `git status`, open each file, choose or combine, **remove all markers**, `git add <file>`, then finish.

```bash
vim index.html
git add index.html
git commit
git push
```

Helpers:

```bash
git diff
git diff --name-only --diff-filter=U        # unresolved files
git log --merge -p file.txt
git mergetool                               # vimdiff, meld, ...
git config --global merge.conflictstyle diff3   # also shows the common base

git checkout --ours   file.txt              # current branch
git checkout --theirs file.txt              # incoming branch
git merge -X ours feature                   # prefer one side for the whole merge

git merge --abort; git rebase --abort; git cherry-pick --abort
```

During a **rebase**, `ours` and `theirs` are swapped: `ours` is the branch you rebase onto, `theirs` are your own commits.

For "deleted by us/them" conflicts: `git add file` keeps the file, `git rm file` accepts the deletion.

If a PR shows "This branch has conflicts": either `git fetch && git merge origin/main` into your branch, or `git rebase origin/main` and `git push --force-with-lease`.

**Avoid conflicts:** short-lived branches, sync often, small commits, team communication, shared formatting rules (linters, `.editorconfig`). Afterwards check with `grep -rn '<<<<<<<\|>>>>>>>' .` and `git diff --check`, then build and test before pushing.

### Day 34: Git Hooks

**Hooks** are scripts that Git runs on certain events. They live in `.git/hooks/` and must be executable. (This day's lab was an HTML task without a video, so this section covers general concepts and a typical example.)

```bash
ls -l .git/hooks/           # *.sample files: remove .sample and chmod +x to enable
```

| Client-side hook | When | Typical use |
|---|---|---|
| `pre-commit` | Before a commit | Lint, tests, formatting |
| `prepare-commit-msg` | Before the message editor | Default text |
| `commit-msg` | After the message is written | Check message format |
| `post-commit` | After a commit | Notification |
| `pre-push` | Before a push | Run tests |
| `post-checkout` / `post-merge` | After switching branch / merge | Update dependencies |

| Server-side hook | When | Typical use |
|---|---|---|
| `pre-receive` | Before accepting a push | Enforce policy, reject the push |
| `update` | Per branch on push | Branch-specific rules |
| `post-receive` | After a successful push | Deployment, notification |
| `post-update` | After refs are updated | Create tags, update a mirror |

`.git/hooks/pre-commit`:

```bash
#!/bin/bash
if git diff --cached | grep -n "TODO"; then
    echo "Error: commit contains TODO. Please resolve it first."
    exit 1          # a non-zero exit code aborts the action
fi
exit 0
```

`commit-msg` (enforce a format):

```bash
#!/bin/bash
if ! grep -qE "^(feat|fix|docs|chore|refactor|test): .{5,}" "$1"; then
    echo "Commit message must start with feat:, fix:, docs: ..."
    exit 1
fi
```

Server-side `post-update` (tag a release after a push to master):

```bash
#!/bin/bash
cd /opt/project.git || exit 1
TAG="release-$(date +%F)"
git rev-parse --verify refs/heads/master >/dev/null 2>&1 && git tag -f "$TAG" master
```

Remember `chmod +x` on every hook.

`.git/hooks` is **not** versioned. To share hooks:

```bash
mkdir .githooks && cp pre-commit .githooks/ && chmod +x .githooks/*
git config core.hooksPath .githooks
```

Client-side hooks can be bypassed (`git commit --no-verify`), so enforce binding rules in server-side hooks or CI.

| Problem | Cause / fix |
|---|---|
| Hook does not run | Not executable, wrong name (no extension), wrong directory |
| `bad interpreter` | Wrong shebang or Windows line endings: `dos2unix` |
| Hook aborts unexpectedly | Check the exit code, debug with `bash -x` |
| Server hook fails | Permissions of the git user, SELinux, correct bare repo directory |

### Day 35: Install Docker and Start the Service

**Docker** runs applications in isolated, lightweight **containers**.

| Term | Meaning |
|---|---|
| Image | Immutable template (app plus dependencies) |
| Container | Running instance of an image |
| Docker daemon (`dockerd`) | Service that manages containers |
| Registry | Image storage (for example Docker Hub) |
| Dockerfile | Build recipe for an image |

**RHEL / Rocky / Alma / CentOS:**

```bash
sudo dnf remove -y docker docker-client docker-common docker-engine podman-docker
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Debian / Ubuntu:**

```bash
sudo apt update && sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Use `linux/debian` in the URL on Debian. Check the current instructions at docs.docker.com/engine/install before use.

```bash
sudo systemctl enable --now docker
systemctl status docker
docker --version
sudo docker run hello-world

sudo usermod -aG docker $USER && newgrp docker      # run docker without sudo
```

> Members of the `docker` group effectively have root on the host. Add only trusted users.

First commands:

```bash
docker pull nginx
docker images
docker run -d --name web -p 8080:80 nginx
docker ps; docker ps -a
docker logs web
docker exec -it web bash
docker stop web; docker start web; docker rm web; docker rmi nginx
docker system df; docker system prune
```

Config: `/etc/docker/daemon.json` (then `sudo systemctl restart docker`), data in `/var/lib/docker/`.

| Problem | Cause / fix |
|---|---|
| `Cannot connect to the Docker daemon` | `systemctl start docker` |
| `permission denied ... docker.sock` | User not in `docker` group, or use `sudo` |
| Package conflict with `podman` (RHEL) | Remove the conflicting packages (see above) |
| `port is already allocated` | `ss -tulpn \| grep 8080` |
| SELinux blocks volumes | Mount with `:z` or `:Z` |

Published ports (`-p`) are opened through iptables and may bypass `firewalld`/`ufw` rules. Use `-p 127.0.0.1:8080:80` to bind to localhost only.

---

## Part 6: Docker Fundamentals (Days 36-42)

Running containers, copying files, pulling images, committing images, `exec`, writing Dockerfiles and networks.

```text
Dockerfile --docker build--> Image --docker run--> Container
                              │                       │
                       docker push/pull         docker commit
                              │                       │
                          Registry  <-----------------┘
```

| Term | Meaning |
|---|---|
| **Image** | Immutable, layered template (base OS plus application plus dependencies) |
| **Container** | Running (or stopped) instance of an image with a writable layer |
| **Registry** | Image storage such as Docker Hub |
| **Tag** | Version label such as `nginx:1.27`. `latest` is just the default name |
| **Volume** | Persistent storage outside the container filesystem |

Container life cycle: `created` → `running` → `exited` → removed (`docker rm`). A running container can be `paused`/`unpaused`.

Commands assume Docker is running (`systemctl status docker`) and that you are in the `docker` group or use `sudo`.

### Day 36: Deploy an Nginx Container

```bash
docker run -d --name nginx_web -p 8080:80 nginx
```

| Option | Meaning |
|---|---|
| `-d` | Run in the background (detached) |
| `--name nginx_web` | Fixed name instead of a random one |
| `-p 8080:80` | Host port **8080** to container port **80** |
| `nginx` | Image (pulled automatically if missing) |

```bash
docker ps                               # running containers
docker ps -a                            # including stopped ones
curl -I http://localhost:8080           # HTTP/1.1 200 OK
docker logs nginx_web
docker logs -f --tail 50 nginx_web
docker inspect nginx_web
docker port nginx_web
docker stats --no-stream
```

Serve your own site with a **bind mount** (`:ro` = read-only):

```bash
mkdir -p ~/site && echo "<h1>Hello from Docker</h1>" > ~/site/index.html
docker run -d --name nginx_site -p 8081:80 -v ~/site:/usr/share/nginx/html:ro nginx
```

Manage containers:

```bash
docker stop nginx_web; docker start nginx_web; docker restart nginx_web
docker pause nginx_web; docker unpause nginx_web
docker rm nginx_web            # stopped container
docker rm -f nginx_web         # force remove a running one
```

Restart policies:

```bash
docker run -d --name nginx_web --restart unless-stopped -p 8080:80 nginx
docker update --restart unless-stopped nginx_web
```

| Policy | Behavior |
|---|---|
| `no` | Never restart (default) |
| `on-failure[:n]` | Only on non-zero exit, optionally at most n times |
| `always` | Always, also after a Docker restart |
| `unless-stopped` | Like `always`, except after a manual stop |

Other useful options: `-e VAR=value`, `--env-file app.env`, `--memory 256m --cpus 0.5`, `-p 127.0.0.1:8080:80` (localhost only), `-P` (publish all `EXPOSE`d ports to random host ports), `--rm` (delete after exit).

| Problem | Cause / fix |
|---|---|
| `port is already allocated` | `ss -tulpn \| grep 8080`, choose another port |
| Container exits immediately | `docker logs <name>`: the main process is not in the foreground |
| `curl` fails from another host | Open the port: `firewall-cmd --add-port=8080/tcp --permanent && firewall-cmd --reload` |
| Name already in use | `docker rm <name>` or pick another name |
| 403/404 with a bind mount | Path, permissions or SELinux: mount with `:Z` |

### Day 37: Copy Files to a Docker Container

`docker cp` copies files between **host** and **container**, also for stopped containers. Address the container as `NAME:PATH`.

```bash
# host -> container
docker cp index.html nginx_web:/usr/share/nginx/html/index.html
docker cp ./site/. nginx_web:/usr/share/nginx/html/        # contents of a directory
docker cp /tmp/config.conf nginx_web:/etc/nginx/conf.d/

# container -> host
docker cp nginx_web:/etc/nginx/nginx.conf ./nginx.conf
docker cp nginx_web:/var/log/nginx/. ./logs/

# verify
docker exec nginx_web ls -l /usr/share/nginx/html
curl http://localhost:8080

# typical: copy a config, test and reload without a restart
docker cp nginx.conf nginx_web:/etc/nginx/nginx.conf
docker exec nginx_web nginx -t
docker exec nginx_web nginx -s reload
```

| Point | Explanation |
|---|---|
| Ownership | Copied files belong to root; fix with `docker exec ... chown` if needed |
| Target directory | Must exist. A target ending in `/` receives the file inside it |
| `src/.` vs `src` | `src/.` copies the **contents**, `src` copies the folder itself |
| Persistence | Files exist only in **this** container. If it is deleted, they are gone |
| Symlinks | Not followed unless you use `-L` |

`docker cp` is good for quick tests and single files. For permanent data use **volumes/bind mounts**, for reproducible images use `COPY` in a **Dockerfile**.

```bash
docker volume create webdata
docker run -d --name nginx_vol -p 8082:80 -v webdata:/usr/share/nginx/html nginx
docker volume ls; docker volume inspect webdata
```

### Day 38: Pull Docker Images

```bash
docker pull nginx                      # nginx:latest
docker pull nginx:1.27                 # specific version
docker pull nginx:alpine               # slim variant
docker pull ubuntu:24.04
docker pull --platform linux/amd64 nginx
docker pull registry.example.com/team/app:2.1      # private registry
```

Image name format:

```text
[REGISTRY/][NAMESPACE/]REPOSITORY[:TAG | @sha256:DIGEST]

docker.io/library/nginx:1.27
 registry   namespace  repository  tag
```

Manage local images:

```bash
docker images; docker images --digests
docker image inspect nginx
docker history nginx                   # layers
docker rmi nginx:1.27
docker image prune                     # dangling images
docker image prune -a                  # all unused images
docker search nginx
docker search --filter is-official=true nginx
```

Tag, push and move images:

```bash
docker tag nginx:latest myrepo/nginx:v1
docker login && docker push myrepo/nginx:v1 && docker logout
docker save -o nginx.tar nginx:latest          # export to a file
docker load -i nginx.tar                       # import from a file
```

| Tag | Note |
|---|---|
| `latest` | Only a default name, **not** guaranteed to be the newest |
| `1.27` / `1.27.3` | Pinned version, reproducible, **recommended** in production |
| `alpine` / `slim` | Smaller images with fewer packages |
| `@sha256:...` | Exact, immutable digest |

| Problem | Cause / fix |
|---|---|
| `manifest unknown` | Tag does not exist |
| `pull access denied` | Private image or wrong name: `docker login` |
| `toomanyrequests` | Docker Hub rate limit: log in or retry later |
| Timeout / DNS error | Check network, proxy and DNS (`/etc/docker/daemon.json`) |
| `no matching manifest for linux/arm64` | Use `--platform linux/amd64` |

### Day 39: Create an Image from a Container

`docker commit` saves the **current state of a container** (including its changes) as a new **image**.

```bash
docker run -d --name nginx_custom -p 8083:80 nginx
docker cp index.html nginx_custom:/usr/share/nginx/html/index.html
curl http://localhost:8083

docker commit nginx_custom my-nginx:v1
docker images

docker run -d --name test -p 8084:80 my-nginx:v1 && curl http://localhost:8084
```

```bash
docker commit -m "Added custom start page" -a "Your Name" nginx_custom my-nginx:v1
docker commit --pause=false nginx_custom my-nginx:v1
docker commit -c 'CMD ["nginx","-g","daemon off;"]' nginx_custom my-nginx:v2
docker diff nginx_custom           # A added, C changed, D deleted
docker tag my-nginx:v1 myrepo/my-nginx:v1 && docker push myrepo/my-nginx:v1
```

| Option | Meaning |
|---|---|
| `-m` | Commit message |
| `-a` | Author |
| `-c` | Apply a Dockerfile instruction (`CMD`, `ENV`, `EXPOSE`, ...) |
| `-p` / `--pause` | Pause the container during commit (default: yes) |

| | `docker commit` | `docker build` (Dockerfile) |
|---|---|---|
| Reproducible | No, manual | **Yes**, steps are documented |
| Traceable | Hard | Good (version it in Git) |
| Teams / CI | Unsuitable | **Standard** |
| Use | Quick tests, snapshots, debugging | Production images |

Notes: data in **volumes** is not part of the image; run-time settings such as `-p` and environment variables from `docker run` are not stored either; temporary files and caches end up in the image and make it larger.

### Day 40: Docker EXEC Operations

`docker exec` runs a command **inside a running container**.

```bash
docker exec [OPTIONS] CONTAINER COMMAND [ARGS]

docker exec nginx_web ls -l /usr/share/nginx/html
docker exec nginx_web cat /etc/nginx/nginx.conf
docker exec nginx_web nginx -v
docker exec nginx_web env

docker exec -it nginx_web bash        # interactive shell
docker exec -it nginx_web sh          # when bash is missing (Alpine)
docker exec -u root nginx_web whoami
docker exec -w /etc/nginx nginx_web ls
docker exec -e DEBUG=1 nginx_web env
```

| Option | Meaning |
|---|---|
| `-i` | Interactive, keep STDIN open |
| `-t` | Allocate a pseudo-terminal |
| `-u` | User |
| `-w` | Working directory |
| `-e` | Environment variable |
| `-d` | Run in the background |

Typical uses:

```bash
docker exec nginx_web nginx -t && docker exec nginx_web nginx -s reload
docker exec -it mariadb_db mariadb -u root -p
docker exec -it pg_db psql -U postgres
docker exec nginx_web curl -I http://localhost
docker exec nginx_web ps aux; docker top nginx_web
```

Minimal images (`alpine`, `slim`) often lack `curl`, `ping` or `ps`. Install them (`apk add curl`, `apt update && apt install -y curl`) or start a debug container in the same network.

| Command | Effect |
|---|---|
| `docker run` | Creates and starts a **new** container |
| `docker exec` | Starts an **additional process** in a running container |
| `docker attach` | Connects to the container's **main process** (ending it can stop the container) |

Leaving the shell (`exit`, `Ctrl+D`) ends only the exec process, not the container.

More debugging: `docker logs -f`, `docker inspect`, `docker inspect -f '{{.NetworkSettings.IPAddress}}' nginx_web`, `docker diff`, `docker events`.

| Message | Cause / fix |
|---|---|
| `container ... is not running` | `docker ps -a`, `docker start` |
| `executable file not found in $PATH` | Program or shell is not in the image |
| `the input device is not a TTY` | Drop `-t` in scripts and cron |
| Permission denied | Run with `-u root` |

### Day 41: Write a Dockerfile

A **Dockerfile** is the build recipe for an image. Each instruction creates a **layer**.

```text
myproject/
├── Dockerfile
└── site/
    └── index.html
```

```dockerfile
FROM nginx:1.27-alpine

LABEL maintainer="your-name@example.com"

COPY site/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

```bash
docker build -t my-site:v1 .
docker images
docker run -d --name site -p 8085:80 my-site:v1
curl http://localhost:8085

docker build -f Dockerfile.prod -t app:prod .      # other file name
docker build --no-cache -t app:v1 .
docker build --build-arg VERSION=1.2 -t app .
```

The final `.` is the **build context** (the directory whose files `COPY` can use).

| Instruction | Meaning |
|---|---|
| `FROM` | Base image (first instruction) |
| `LABEL` | Metadata |
| `RUN` | Command executed **at build time** |
| `COPY` | Copy files from the host into the image |
| `ADD` | Like `COPY`, but also fetches URLs and unpacks archives (prefer `COPY`) |
| `WORKDIR` | Set the working directory |
| `ENV` / `ARG` | Environment variable / build-time variable |
| `EXPOSE` | Documents a port, does **not** publish it (use `-p`) |
| `USER` | User for later instructions and the container |
| `VOLUME` | Mount point for persistent data |
| `CMD` | Default start command (overridable) |
| `ENTRYPOINT` | Fixed start command, `CMD` supplies default arguments |
| `HEALTHCHECK` | Checks whether the container is healthy |

Prefer the **exec form** (`["cmd", "arg"]`) over the shell form so signals such as `docker stop` reach the process.

Python example (note the layer-cache-friendly order):

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -m appuser
USER appuser
EXPOSE 8000
CMD ["python", "app.py"]
```

`.dockerignore`:

```text
.git
node_modules
*.log
.env
Dockerfile
```

Multi-stage build for small images:

```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o app .

FROM alpine:3.20
COPY --from=build /src/app /usr/local/bin/app
CMD ["app"]
```

Best practices: pinned version tags instead of `latest`, small base images, chain `RUN` commands with `&&` and clean caches in the same step, put rarely changing steps first, do not run as root, never put secrets in the image, one main process per container.

| Problem | Cause / fix |
|---|---|
| `COPY failed: file not found in build context` | File outside the context or listed in `.dockerignore` |
| `unable to prepare context` | Wrong directory or Dockerfile name (use `-f`) |
| Changes do not show up | Cache: `docker build --no-cache`, restart the container |
| Container exits immediately | Main process daemonizes (use foreground mode, for example `daemon off;`) |
| Image very large | Multi-stage build, `slim`/`alpine`, remove caches |

### Day 42: Create a Docker Network

In **user-defined networks**, containers can reach each other **by name** (built-in DNS).

| Driver | Description |
|---|---|
| `bridge` | Default: private network on the host, outside access through `-p` |
| `host` | Container uses the host network directly (no port mapping, no isolation) |
| `none` | No networking |
| `overlay` | Multi-host networking (Swarm) |
| `macvlan` | Container gets its own MAC/IP on the physical network |

```bash
docker network ls
docker network create my-net
docker network create --driver bridge --subnet 172.20.0.0/16 --gateway 172.20.0.1 my-net
docker network create --internal internal-net          # no external access

docker run -d --name web --network my-net nginx
docker run -d --name db  --network my-net -e POSTGRES_PASSWORD=secret postgres:16
docker run -d --name web2 --network my-net --ip 172.20.0.10 nginx    # fixed IP (needs --subnet)

docker network connect my-net existing_container
docker network disconnect my-net existing_container
```

A container can be in several networks at once.

```bash
docker exec web ping -c 2 db
docker exec web getent hosts db
docker network inspect my-net
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' my-net

docker network rm my-net            # only if no container is connected
docker network prune
```

> Name resolution does **not** work in the default `bridge` network. Use a user-defined network.

Example web app plus database (only the web app is published):

```bash
docker network create app-net
docker run -d --name database --network app-net \
    -e MARIADB_ROOT_PASSWORD=secret -e MARIADB_DATABASE=appdb mariadb:11
docker run -d --name webapp --network app-net -p 8086:80 -e DB_HOST=database my-site:v1
```

Modes: `docker run -d --network host nginx` shares the host network; `docker run -d --network none alpine sleep 3600` is fully isolated.

| Problem | Cause / fix |
|---|---|
| Name is not resolved | Containers are not in the same **user-defined** network |
| `network ... has active endpoints` | Stop or disconnect containers first |
| `Pool overlaps with other one` | Subnet collides with another network |
| No access from outside | `-p` missing or firewall blocks the port |
| No internet in the container | Check DNS and forwarding (`sysctl net.ipv4.ip_forward`, `daemon.json`) |

**Docker cheat sheet**

| Task | Command |
|---|---|
| Start a container | `docker run -d --name n -p 8080:80 nginx` |
| Inspect | `docker ps -a`, `docker logs -f n`, `docker inspect n` |
| Control | `docker start/stop/restart/rm n` |
| Copy files | `docker cp file n:/path`, `docker cp n:/path ./dest` |
| Images | `docker pull`, `docker images`, `docker rmi` |
| Image from container | `docker commit -m "text" n my-image:v1` |
| Run commands | `docker exec -it n bash` |
| Build | `docker build -t name:tag .` |
| Networks | `docker network create/ls/inspect/connect/rm` |
| Clean up | `docker system prune`, `docker image prune -a`, `docker network prune` |

Principles: containers are **ephemeral**, durable data belongs in **volumes**, images are built **reproducibly from a Dockerfile**, and containers that talk to each other belong in a **user-defined network**.

---

## Part 7: Docker and Kubernetes (Days 43-49)

Port mapping, Docker Compose, fixing Dockerfile problems, deploying apps in containers, a Python app, and the first Kubernetes objects: pods and deployments.

### Day 43: Docker Port Mapping

Containers have their own network. To reach a service from outside, a container port is **published** on a host port.

```text
-p [HOST-IP:]HOST-PORT:CONTAINER-PORT[/PROTOCOL]
Client --> Host:8080 --(iptables/NAT)--> Container:80
```

```bash
docker run -d --name web -p 8080:80 nginx
docker run -d -p 127.0.0.1:8080:80 nginx          # localhost only
docker run -d -p 192.168.1.10:8080:80 nginx       # one specific host IP
docker run -d -p 80 nginx                         # random host port
docker run -d -P nginx                            # all EXPOSEd ports to random host ports
docker run -d -p 5353:53/udp dns-server           # UDP
docker run -d -p 8080:80 -p 8443:443 nginx        # several ports
docker run -d -p 8000-8010:8000-8010 app          # port range

docker ps                                 # PORTS column: 0.0.0.0:8080->80/tcp
docker port web; docker port web 80
docker inspect -f '{{json .NetworkSettings.Ports}}' web
ss -tulpn | grep 8080
curl -I http://localhost:8080
```

| | Effect |
|---|---|
| `EXPOSE 80` in the Dockerfile | **Documentation** only, does not publish the port |
| `-p 8080:80` on `docker run` | **Publishes** the port on the host |
| `-P` | Publishes all `EXPOSE`d ports to random host ports |

You cannot change the mapping of an existing container. Remove it and run it again:

```bash
docker stop web && docker rm web
docker run -d --name web -p 9090:80 nginx
```

Firewall: `sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload`. Docker writes its own iptables rules for published ports, which can **bypass** `firewalld`/`ufw`. For local-only access prefix `127.0.0.1:`.

| Problem | Cause / fix |
|---|---|
| `port is already allocated` | `ss -tulpn \| grep <port>`, choose another |
| `Connection refused` from outside | The app listens on `127.0.0.1` instead of `0.0.0.0` |
| `Connection reset by peer` | Wrong container port: `docker exec <name> ss -tulpn` |
| Reachable only locally | Mapping bound to `127.0.0.1` or firewall/security group |

### Day 44: Write a Docker Compose File

**Docker Compose** describes several containers, networks and volumes in one YAML file (`compose.yaml` or `docker-compose.yml`). The `version:` key is obsolete and ignored.

```yaml
services:
  web:
    image: nginx:1.27
    container_name: web
    ports:
      - "8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: mariadb:11
    container_name: db
    environment:
      MARIADB_ROOT_PASSWORD: secret
      MARIADB_DATABASE: appdb
      MARIADB_USER: appuser
      MARIADB_PASSWORD: apppass
    volumes:
      - dbdata:/var/lib/mysql
    restart: unless-stopped

volumes:
  dbdata:
```

```bash
docker compose up -d                  # create and start everything
docker compose down                   # stop and remove containers/networks
docker compose down -v                # also remove volumes (data is lost!)
docker compose ps
docker compose logs -f web
docker compose exec web bash
docker compose restart web
docker compose pull
docker compose build
docker compose up -d --build
docker compose config                 # validate and show the resolved file
docker compose -p myproject up -d
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

| Key | Meaning |
|---|---|
| `image` / `build` | Use an image / build from a Dockerfile |
| `ports` | Port mapping (`"host:container"`) |
| `volumes` | Volumes and bind mounts |
| `environment` / `env_file` | Environment variables |
| `depends_on` | Start order |
| `networks` | Attached networks |
| `restart` | Restart policy |
| `command` / `entrypoint` | Override the start command |
| `healthcheck` | Health probe |

Build your own image:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: my-app:v1
    ports:
      - "5000:5000"
```

Compose creates a **project network** automatically. Services reach each other **by service name** (for example `db`). Custom networks:

```yaml
services:
  web: { image: nginx, networks: [frontend] }
  app: { image: my-app:v1, networks: [frontend, backend] }
  db:  { image: mariadb:11, networks: [backend] }
networks:
  frontend:
  backend:
```

A `.env` file in the same folder is read automatically:

```text
DB_PASSWORD=secret
WEB_PORT=8080
```

```yaml
services:
  web:
    image: nginx
    ports:
      - "${WEB_PORT}:80"
  db:
    image: mariadb:11
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_PASSWORD}
```

Do not commit `.env` files with passwords.

`depends_on` only waits for the **start**, not for readiness. Use a healthcheck:

```yaml
services:
  db:
    image: mariadb:11
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5
  app:
    image: my-app:v1
    depends_on:
      db:
        condition: service_healthy
```

| Problem | Cause / fix |
|---|---|
| `mapping values are not allowed` | Wrong indentation: use spaces only, no tabs |
| `no configuration file provided` | Wrong directory or file name (use `-f`) |
| `port is already allocated` | Host port in use |
| DB initialization does not run again | Volume exists: `docker compose down -v` |
| One service cannot reach another | The hostname is the **service name**; same network? |
| Dockerfile changes are ignored | `docker compose up -d --build` |

### Day 45: Resolve Dockerfile Issues

Errors show up at **build time** (`docker build`) or **run time** (`docker run`).

```bash
docker build -t test:v1 .                      # read which step fails
docker build --no-cache -t test:v1 .
docker build --progress=plain -t test:v1 .
docker run --rm -it test:v1 sh                 # look inside the image
docker logs <container>
docker history test:v1
```

**Build errors**

1. File name or path: the file must be called `Dockerfile` (case sensitive) or be selected with `-f`.
2. `COPY failed: file not found in build context`: the file is outside the context, listed in `.dockerignore` or misspelled. Use paths relative to the context, not absolute host paths.
3. Base image missing: `manifest for nginx:1.99 not found`. Check the name and tag.
4. Package installation fails:

```dockerfile
# wrong: missing -y and no package index update
RUN apt-get install curl
# right
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

Alpine: `apk add --no-cache curl`; RHEL images: `dnf install -y`.

5. Typos in instructions (`COPPY`), missing `\` on multi-line commands.
6. `exec format error`: wrong CPU architecture, use `--platform linux/amd64`.

**Run-time errors**

1. Container exits at once: the main process runs in the **background**.

```dockerfile
# wrong (forks into the background, container ends)
CMD ["service", "nginx", "start"]
# right
CMD ["nginx", "-g", "daemon off;"]
# Apache
CMD ["httpd-foreground"]
```

2. `executable file not found in $PATH`: check the path, make scripts executable:

```dockerfile
COPY start.sh /usr/local/bin/start.sh
RUN chmod +x /usr/local/bin/start.sh
CMD ["start.sh"]
```

3. `/bin/sh^M: bad interpreter`: Windows line endings. Fix with `dos2unix` or `RUN sed -i 's/\r$//' /usr/local/bin/start.sh`.
4. App listens on `127.0.0.1`: it must listen on `0.0.0.0` to be reachable through `-p`.
5. Edit configuration with `sed` at build time (for example the Apache port) and verify it:

```dockerfile
FROM httpd:2.4
RUN sed -i 's/^Listen 80$/Listen 8080/' /usr/local/apache2/conf/httpd.conf
COPY index.html /usr/local/apache2/htdocs/
EXPOSE 8080
```

```bash
docker run --rm test:v1 grep -n "^Listen" /usr/local/apache2/conf/httpd.conf
```

6. `Permission denied` with `USER`: use `COPY --chown=appuser:appuser` or `RUN chown -R`. Non-root users cannot bind ports below 1024.

**Cache:** Docker reuses layers while an instruction and its files are unchanged. If changes do not show up, use `--no-cache`. Put rarely changing steps (dependencies) first and often changing steps (code) last.

**Checklist:** 1) `Dockerfile` name and build context, 2) `FROM` image and tag exist, 3) `COPY` paths relative to the context and not ignored, 4) package index updated and `-y` set, 5) `CMD`/`ENTRYPOINT` runs in the foreground and is executable, 6) app listens on `0.0.0.0` and the port is right (`EXPOSE` plus `-p`), 7) logs read (`docker logs`, `--progress=plain`).

### Day 46: Deploy an App on Docker Containers

A typical application has several containers, for example the app plus a database. The building blocks are a network, volumes, environment variables and port mapping. Example: PHP application with MariaDB (the lab application may differ).

**With `docker run`:**

```bash
docker network create app-net

docker run -d --name db --network app-net \
    -e MARIADB_ROOT_PASSWORD=secret -e MARIADB_DATABASE=appdb \
    -e MARIADB_USER=appuser -e MARIADB_PASSWORD=apppass \
    -v dbdata:/var/lib/mysql --restart unless-stopped mariadb:11

docker run -d --name app --network app-net -p 8080:80 \
    -e DB_HOST=db -e DB_NAME=appdb -e DB_USER=appuser -e DB_PASS=apppass \
    -v "$PWD/src":/var/www/html --restart unless-stopped php:8.3-apache
```

**With Compose (recommended):**

```yaml
services:
  app:
    image: php:8.3-apache
    ports:
      - "8080:80"
    environment:
      DB_HOST: db
      DB_NAME: appdb
      DB_USER: appuser
      DB_PASS: apppass
    volumes:
      - ./src:/var/www/html
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: mariadb:11
    environment:
      MARIADB_ROOT_PASSWORD: secret
      MARIADB_DATABASE: appdb
      MARIADB_USER: appuser
      MARIADB_PASSWORD: apppass
    volumes:
      - dbdata:/var/lib/mysql
    restart: unless-stopped

volumes:
  dbdata:
```

The stock `php:8.3-apache` image has no MySQL extension. Build your own:

```dockerfile
FROM php:8.3-apache
RUN docker-php-ext-install mysqli pdo pdo_mysql
```

Verify and operate:

```bash
docker compose up -d && docker compose ps
docker logs app; docker logs db
curl -I http://localhost:8080
docker exec -it db mariadb -u appuser -papppass appdb -e "SHOW TABLES;"
docker exec app ping -c 2 db

docker exec -i db mariadb -u root -psecret appdb < schema.sql          # import
docker exec db mariadb-dump -u root -psecret appdb > backup.sql        # export

docker compose pull && docker compose up -d                            # update
```

| Problem | Cause / fix |
|---|---|
| App cannot reach the DB | Not in the same network or wrong hostname (`DB_HOST=db`) |
| `Connection refused` right after start | DB not ready: healthcheck plus `condition: service_healthy` |
| DB variables have no effect | Volume already exists: initialization only runs on the **first** start |
| Data lost after `docker rm` | No volume used |
| `403 Forbidden` with a bind mount | Permissions or SELinux: add `:Z` |

### Day 47: Docker Python App

Project layout: `app.py`, `requirements.txt`, `Dockerfile`, `.dockerignore`.

`app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from the Docker container!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

> Important: `host="0.0.0.0"`. With the default `127.0.0.1` the app is not reachable from outside the container.

`requirements.txt`: `flask==3.0.3`

`Dockerfile`:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

`.dockerignore`: `__pycache__`, `*.pyc`, `.git`, `.venv`, `.env`

```bash
docker build -t python-app:v1 .
docker run -d --name pyapp -p 5000:5000 python-app:v1
curl http://localhost:5000
docker logs pyapp

# development: mount the code
docker run -d --name pyapp -p 5000:5000 -e FLASK_DEBUG=1 -v "$PWD":/app python-app:v1
```

Production with **Gunicorn** (the built-in Flask server is for development only): add `gunicorn==22.0.0` to `requirements.txt` and use

```dockerfile
CMD ["gunicorn", "-b", "0.0.0.0:5000", "-w", "2", "app:app"]
```

(`app:app` = module `app`, variable `app`.) Run as a non-root user: `RUN useradd -m appuser` and `USER appuser`.

Compose:

```yaml
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      - FLASK_DEBUG=0
    restart: unless-stopped
```

| Problem | Cause / fix |
|---|---|
| Page not reachable | App listens on `127.0.0.1`: set `host="0.0.0.0"` |
| `ModuleNotFoundError` | Dependency missing in `requirements.txt`, rebuild the image |
| Container exits at once | `docker logs pyapp`: syntax error or wrong file name in `CMD` |
| `print` output is delayed | `ENV PYTHONUNBUFFERED=1` or `python -u` |
| Code changes missing | Rebuild the image or mount the code |
| `Address already in use` | Host port busy: `-p 5001:5000` |

### Day 48: Deploy Pods in a Kubernetes Cluster

**Kubernetes** orchestrates containers across many servers. The smallest deployable unit is the **pod**.

| Term | Meaning |
|---|---|
| Cluster | Control plane plus worker nodes |
| Node | Machine (physical or virtual) running pods |
| Pod | One or more containers sharing network and storage |
| Namespace | Logical separation of resources |
| Label | Key/value pair for tagging and selecting objects |
| `kubectl` | Command line client for the cluster API |

Control plane: `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`. Worker: `kubelet`, `kube-proxy`, container runtime (containerd).

```bash
kubectl version
kubectl cluster-info
kubectl get nodes -o wide
kubectl get namespaces
kubectl config get-contexts
```

Create a pod imperatively or, better, declaratively:

```bash
kubectl run nginx-pod --image=nginx:1.27 --port=80 --labels="app=web,tier=frontend"
```

`pod-nginx.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx-container
      image: nginx:1.27
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f pod-nginx.yaml
kubectl run nginx-pod --image=nginx:1.27 --dry-run=client -o yaml > pod.yaml    # generate a template

kubectl get pods; kubectl get pods -o wide; kubectl get pods --show-labels
kubectl get pods -l app=nginx; kubectl get pods -A
kubectl describe pod nginx-pod            # details and events: first stop for debugging
kubectl logs nginx-pod; kubectl logs -f nginx-pod
kubectl logs nginx-pod -c nginx-container; kubectl logs nginx-pod --previous
kubectl exec -it nginx-pod -- bash
kubectl port-forward pod/nginx-pod 8080:80          # then: curl http://localhost:8080
kubectl delete pod nginx-pod
```

A standalone pod is **not** recreated if it fails. Use deployments (Day 49).

Containers in one pod share the IP address and can talk over `localhost`:

```yaml
spec:
  containers:
    - name: web
      image: nginx:1.27
    - name: helper
      image: busybox:1.36
      command: ["sh", "-c", "while true; do echo helper; sleep 10; done"]
```

Environment variables and resources:

```yaml
containers:
  - name: app
    image: python-app:v1
    env:
      - name: APP_MODE
        value: "production"
    resources:
      requests: { cpu: "100m", memory: "128Mi" }
      limits:   { cpu: "500m", memory: "256Mi" }
```

| Status | Meaning |
|---|---|
| `Pending` | Accepted but not started (scheduling, image download) |
| `ContainerCreating` | Container is being created |
| `Running` | At least one container runs |
| `Succeeded` / `Failed` | All containers finished OK / with errors |
| `CrashLoopBackOff` | Container keeps crashing |
| `ImagePullBackOff` / `ErrImagePull` | Image cannot be pulled |

| Problem | Cause / fix |
|---|---|
| `ImagePullBackOff` | Wrong image name/tag, registry unreachable, missing credentials (`imagePullSecrets`) |
| `CrashLoopBackOff` | `kubectl logs --previous`, check command and configuration |
| `Pending` for long | Not enough resources or no suitable node: `describe` → Events |
| `CreateContainerConfigError` | Missing ConfigMap/Secret or bad config |
| `error validating data` | YAML mistakes: indentation, `apiVersion`, `kind` |

### Day 49: Deploy Applications with Kubernetes Deployments

A **Deployment** manages identical pods through a **ReplicaSet**. It keeps the desired number of replicas, replaces failed pods, and enables **rolling updates** and **rollbacks**.

```text
Deployment  -->  ReplicaSet  -->  Pod, Pod, Pod
```

`deployment-nginx.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

`selector.matchLabels` **must match** the labels in the pod template.

```bash
kubectl apply -f deployment-nginx.yaml
kubectl create deployment nginx-deployment --image=nginx:1.27 --replicas=3        # imperative
kubectl get deployments; kubectl get deploy,rs,pods
kubectl describe deployment nginx-deployment
kubectl rollout status deployment/nginx-deployment

kubectl scale deployment nginx-deployment --replicas=5
kubectl autoscale deployment nginx-deployment --min=2 --max=10 --cpu-percent=70    # needs the metrics server

kubectl set image deployment/nginx-deployment nginx=nginx:1.28                     # rolling update
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment --to-revision=1
kubectl rollout restart deployment/nginx-deployment
```

Rolling update strategy:

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

**Service** (stable address and load balancing, because pod IPs change):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f service-nginx.yaml
kubectl get svc
curl http://<node-ip>:30080
kubectl expose deployment nginx-deployment --type=NodePort --port=80
```

| Service type | Access |
|---|---|
| `ClusterIP` (default) | Only inside the cluster |
| `NodePort` | From outside via port 30000-32767 on every node |
| `LoadBalancer` | External load balancer (cloud) |

Self-healing test: `kubectl delete pod <pod>` and watch with `kubectl get pods -w` as the deployment creates a new one. Probes:

```yaml
readinessProbe:        # ready for traffic?
  httpGet: { path: /, port: 80 }
  initialDelaySeconds: 5
  periodSeconds: 10
livenessProbe:         # still alive?
  httpGet: { path: /, port: 80 }
  initialDelaySeconds: 15
  periodSeconds: 20
```

| Object | Purpose |
|---|---|
| Pod | Single instance, no self-healing |
| ReplicaSet | Keeps a fixed number of identical pods |
| Deployment | Manages ReplicaSets, updates and rollbacks (standard for stateless apps) |

| Problem | Cause / fix |
|---|---|
| `READY 0/3` | Pods do not start: `describe pod`, `logs` |
| `selector does not match template labels` | Align labels |
| Update hangs | New pods never become ready: probes, image, resources. Then `rollout undo` |
| Service reaches no pods | Selector mismatch: `kubectl get endpoints <svc>` |
| `ImagePullBackOff` after update | Wrong tag, registry access |

**Docker to Kubernetes**

| Docker / Compose | Kubernetes |
|---|---|
| Container | Container in a **pod** |
| `docker run` | `kubectl run` / pod YAML |
| Compose service with several containers | **Deployment** with `replicas` |
| `-p 8080:80` | **Service** (`NodePort`/`LoadBalancer`) |
| `-e VAR=value` | `env` / **ConfigMap** / **Secret** |
| `-v` volume | **PersistentVolume** / `volumes` |
| `docker logs` / `docker exec -it` | `kubectl logs` / `kubectl exec -it` |
| `docker compose up` | `kubectl apply -f` |

Useful `kubectl` options: `-n <namespace>`, `-A`, `-o wide|yaml|json`, `-l key=value`, `-w`, `--dry-run=client -o yaml`.

**Debug order:** `kubectl get pods` → `kubectl describe pod <name>` (read the **Events**) → `kubectl logs <name>` (`--previous`) → `kubectl get events --sort-by=.metadata.creationTimestamp` → `kubectl exec -it <name> -- sh` → `kubectl get svc,endpoints`.

---

## Part 8: Kubernetes Basics (Days 50-56)

Resource limits, rolling updates, rollbacks, volume problems, shared volumes, sidecar containers and an Nginx web server on Kubernetes.

### Day 50: Set Resource Limits in Kubernetes Pods

Without limits a container may use all CPU and memory of a node and starve other pods. **Requests** and **limits** control this.

| Term | Meaning |
|---|---|
| **Request** | Guaranteed minimum. The scheduler only places the pod on a node with this much free |
| **Limit** | Upper bound the container may not exceed |

| Resource | Notation | Meaning |
|---|---|---|
| CPU | `1` = one core, `500m` = 0.5 core, `100m` = 0.1 core | Millicores |
| Memory | `128Mi`, `1Gi` (binary), `128M`, `1G` (decimal) | Mebibytes / gibibytes |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-pod
spec:
  containers:
    - name: app
      image: nginx:1.27
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

```bash
kubectl apply -f resource-pod.yaml
kubectl describe pod resource-pod | grep -A6 -i -E "limits|requests"

# on a deployment
kubectl set resources deployment nginx-deployment \
    --requests=cpu=100m,memory=128Mi --limits=cpu=500m,memory=256Mi
```

| Resource | What happens when the limit is exceeded |
|---|---|
| CPU | The container is **throttled** but keeps running |
| Memory | The container is killed: **`OOMKilled`** (exit code 137) and restarted |
| Request larger than any node's free capacity | The pod stays **`Pending`** |

```bash
kubectl top pods                         # needs the metrics server
kubectl top nodes
kubectl top pod resource-pod --containers
kubectl describe node <node> | grep -A10 "Allocated resources"
kubectl get pod resource-pod -o jsonpath='{.status.qosClass}'
```

**QoS classes** decide which pods are evicted first under memory pressure:

| Class | Condition | Under pressure |
|---|---|---|
| **Guaranteed** | Requests = limits for CPU and memory in every container | Evicted last |
| **Burstable** | At least one request or limit, but not Guaranteed | In between |
| **BestEffort** | No requests or limits | Evicted first |

**LimitRange** (defaults and bounds per container) and **ResourceQuota** (namespace total):

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:        { cpu: "500m", memory: "256Mi" }
      defaultRequest: { cpu: "100m", memory: "128Mi" }
      max:            { cpu: "1",    memory: "1Gi" }
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
```

| Problem | Cause / fix |
|---|---|
| Pod `Pending`, event `Insufficient cpu/memory` | Requests too high or cluster too small |
| `OOMKilled` / restarts | Memory limit too low: see *Last State* in `describe pod` |
| Pod rejected: `exceeded quota` | ResourceQuota used up |
| `Limits must be >= requests` | A limit may not be below its request |
| `kubectl top` errors | Metrics server not installed |

### Day 51: Execute Rolling Updates in Kubernetes

A **rolling update** replaces pods of the old version step by step, so the application stays available.

```text
[v1][v1][v1][v1]  ->  [v1][v1][v1][v1][v2]  ->  [v1][v1][v2][v2]  ->  [v2][v2][v2][v2]
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.26
          ports:
            - containerPort: 80
```

| Parameter | Meaning |
|---|---|
| `maxSurge` | How many pods **above** the desired count may exist (number or percent, default 25 %) |
| `maxUnavailable` | How many pods may be **unavailable** at once (default 25 %) |

| Setting | Effect |
|---|---|
| `maxSurge: 1`, `maxUnavailable: 0` | No capacity loss, needs extra resources briefly |
| `maxSurge: 0`, `maxUnavailable: 1` | Saves resources, briefly less capacity |
| `strategy: Recreate` | Stops all old pods first, then starts new ones (**downtime**) |

```bash
kubectl apply -f web.yaml && kubectl rollout status deployment/web

kubectl set image deployment/web nginx=nginx:1.27      # container name = nginx
kubectl apply -f web.yaml                              # after editing the YAML
kubectl edit deployment web

kubectl rollout status deployment/web
kubectl get pods -w
kubectl get rs                                         # old and new ReplicaSets

kubectl annotate deployment/web kubernetes.io/change-cause="Update to nginx 1.27"   # --record is deprecated
kubectl rollout history deployment/web

kubectl rollout pause deployment/web                   # e.g. for a canary check
kubectl rollout resume deployment/web
kubectl rollout restart deployment/web                 # restart pods without a spec change
```

Only a change to the **pod template** (image, env, resources, ...) triggers an update, not a change of `replicas`.

For safe updates, add a readiness probe and:

```yaml
spec:
  minReadySeconds: 10            # a pod must be ready 10 s before it counts as available
  progressDeadlineSeconds: 300   # fail the rollout after 5 min without progress
```

| Problem | Cause / fix |
|---|---|
| Update stuck at e.g. `2 out of 4 updated` | New pods do not become ready: `describe pod`, `logs` |
| `ImagePullBackOff` | Wrong image name or tag |
| `Progress deadline exceeded` | Update failed or too slow: fix it or roll back (Day 52) |
| Old pods remain | `maxUnavailable`/`maxSurge` blocked by missing resources |
| No update after `kubectl apply` | Pod template unchanged (only `replicas`?) |

### Day 52: Revert a Deployment to the Previous Version

A **rollback** restores an earlier revision. Kubernetes keeps old **ReplicaSets** for this.

```bash
kubectl rollout history deployment/web
# REVISION  CHANGE-CAUSE
# 1         Initial version nginx 1.26
# 2         Update to nginx 1.27
# 3         Update to nginx:doesnotexist

kubectl rollout history deployment/web --revision=2

kubectl rollout undo deployment/web                    # previous revision
kubectl rollout undo deployment/web --to-revision=1
kubectl rollout status deployment/web
```

Example: undo a bad update.

```bash
kubectl set image deployment/web nginx=nginx:doesnotexist
kubectl rollout status deployment/web         # hangs
kubectl get pods                              # ImagePullBackOff on the new pods
kubectl rollout undo deployment/web
kubectl rollout status deployment/web         # successfully rolled out
kubectl describe deployment web | grep Image
```

During a failed update the **old pods keep running**, so the app is usually still reachable.

How revisions work: every change to the pod template creates a new ReplicaSet (a new revision). A rollback scales the **old ReplicaSet back up** and the current one down; the revision number is reassigned (rolling back to revision 1 creates a new highest revision). `spec.revisionHistoryLimit` (default **10**) controls how many old ReplicaSets are kept.

```bash
kubectl get rs -l app=web
kubectl patch deployment web -p '{"spec":{"revisionHistoryLimit":5}}'
```

With manifests in Git, you can also roll back by re-applying an older file: `git checkout <old-commit> -- web.yaml && kubectl apply -f web.yaml`. Emergency options: `kubectl rollout pause`, `kubectl scale deployment/web --replicas=0`, `kubectl rollout restart`.

| Problem | Cause / fix |
|---|---|
| `no rollout history found` | No second revision yet |
| `unable to find specified revision` | Removed by `revisionHistoryLimit` |
| `CHANGE-CAUSE` shows `<none>` | Annotation `kubernetes.io/change-cause` not set |
| Wrong version after rollback | If manifests live in Git, fix the file too, otherwise the next `kubectl apply` redeploys the bad version |

### Day 53: Resolve VolumeMounts Issues

A volume has **two parts** that must match:

1. `spec.volumes`: **defines** the volume (name and type)
2. `spec.containers[].volumeMounts`: **mounts** it into a container (name and path)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: vol-pod
spec:
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: html-vol                 # must equal a name under "volumes"
          mountPath: /usr/share/nginx/html
  volumes:
    - name: html-vol
      emptyDir: {}
```

**Common mistakes**

1. **Name mismatch:** `volumeMounts[0].name: Not found: "html-volume"`. Make both names identical.
2. **Volume defined but not mounted:** add `volumeMounts` to the right container.
3. **Wrong level:** `volumeMounts` belong **inside the container**, `volumes` at **pod level** (`spec`). Check the indentation.
4. **Wrong `mountPath`:** the app expects its data elsewhere. Check with `kubectl exec vol-pod -- ls -l /usr/share/nginx/html`.
5. **A mount hides existing files:** mounting on a non-empty path hides the image's files (for example the default `index.html`). Use `subPath` to mount a single file:

```yaml
volumeMounts:
  - name: config-vol
    mountPath: /etc/nginx/conf.d/default.conf
    subPath: default.conf
```

6. **PersistentVolumeClaim not bound:**

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-pvc
```

```bash
kubectl get pvc; kubectl get pv; kubectl describe pvc data-pvc
```

7. **`readOnly: true`** causes `Read-only file system` on writes.
8. **ConfigMap or Secret missing:** `MountVolume.SetUp failed ... configmap "app-config" not found` → `kubectl create configmap app-config --from-file=default.conf`.
9. **`hostPath`:** the path lives on the **node**; it must exist (or use `type: DirectoryOrCreate`) and the pod must run on that node.
10. **Permissions:** for non-root containers set `securityContext` (`fsGroup: 2000`, `runAsUser: 1000`).

**Debug flow**

```bash
kubectl apply -f pod.yaml                         # validation errors show immediately
kubectl get pod vol-pod
kubectl describe pod vol-pod                      # events: FailedMount, Not found, ...
kubectl get pod vol-pod -o yaml | grep -A8 -E "volumes:|volumeMounts:"
kubectl exec vol-pod -- df -h
kubectl exec vol-pod -- ls -la /mount/path
kubectl exec vol-pod -- touch /mount/path/test    # write test
```

| Message | Meaning |
|---|---|
| `volumeMounts[0].name: Not found` | Name does not match any entry in `volumes` |
| `FailedMount` / `MountVolume.SetUp failed` | Source (ConfigMap, Secret, PVC, NFS) missing or unreachable |
| `timed out waiting for the condition` | Storage backend or CSI driver problem |
| `Read-only file system` | `readOnly: true` or read-only volume |
| `Permission denied` | Check user/group and `fsGroup` |
| `mountPath: Invalid value` | Empty or not an absolute path |

### Day 54: Kubernetes Shared Volumes

Containers in a pod share the network but **not automatically the filesystem**. A **shared volume** mounted into several containers lets them exchange data.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-pod
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c", "while true; do date >> /shared/log.txt; sleep 5; done"]
      volumeMounts:
        - name: shared-data
          mountPath: /shared

    - name: reader
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /data/log.txt"]
      volumeMounts:
        - name: shared-data
          mountPath: /data              # a different path in the other container is fine

  volumes:
    - name: shared-data
      emptyDir: {}
```

```bash
kubectl apply -f shared-pod.yaml
kubectl logs shared-pod -c reader
kubectl exec shared-pod -c writer -- cat /shared/log.txt
kubectl exec -it shared-pod -c writer -- sh -c "echo 'Hello' > /shared/test.txt"
kubectl exec shared-pod -c reader -- cat /data/test.txt
```

| Volume type | Lifetime / notes | Use |
|---|---|---|
| `emptyDir` | Lives as long as the **pod** is on the node; gone when the pod is deleted | Data exchange between containers, scratch space |
| `emptyDir` with `medium: Memory` | Backed by RAM (tmpfs), counts toward memory | Fast, volatile data |
| `hostPath` | Directory on the **node** | Node files (logs), tests; use carefully |
| `configMap` / `secret` | Configuration or credentials as files | Config files, certificates |
| `persistentVolumeClaim` | Independent of the pod | Databases, durable data |
| `nfs` / CSI | Network storage usable from several nodes | Shared storage across nodes |

```yaml
volumes:
  - name: cache
    emptyDir:
      sizeLimit: 500Mi
  - name: fast
    emptyDir:
      medium: Memory
      sizeLimit: 128Mi
  - name: host-logs
    hostPath:
      path: /var/log
      type: Directory
```

`hostPath` ties a pod to one node's filesystem; if the pod lands on another node, the data is not there.

Persistent shared volume with a PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
```

| Access mode | Meaning |
|---|---|
| `ReadWriteOnce` (RWO) | Read-write from **one node** |
| `ReadOnlyMany` (ROX) | Read-only from many nodes |
| `ReadWriteMany` (RWX) | Read-write from many nodes (NFS, CephFS) |
| `ReadWriteOncePod` | Read-write from **one pod** |

Pods on **different nodes** need RWX-capable storage. Typical cloud block storage is RWO only.

Practical case: web server plus content updater sharing an `emptyDir` (Nginx mounts it read-only at `/usr/share/nginx/html`, a busybox container writes `index.html` into `/html`).

| Problem | Cause / fix |
|---|---|
| A container does not see the other's file | Different volume names or not mounted in both |
| Data gone after pod restart | `emptyDir` is ephemeral: use a PVC |
| `Read-only file system` | `readOnly: true` or wrong access mode |
| Pod `Pending` with PVC | PVC not bound: `kubectl describe pvc` |
| `Multi-Attach error` | RWO volume still attached to a pod on another node |
| `Permission denied` | Set `fsGroup` / `runAsUser` in `securityContext` |

### Day 55: Kubernetes Sidecar Containers

A **sidecar** is a helper container that runs **next to** the main container in the same pod and extends it without changing it.

| Use | Example |
|---|---|
| Logging | Reads the main container's log files and ships them (Fluent Bit, Filebeat) |
| Proxy | TLS termination, service mesh (Envoy, Istio) |
| Synchronization | Pulls content from Git/S3 and refreshes it |
| Monitoring | Metrics exporter |
| Configuration | Fetches configuration or secrets |

Containers in a pod share the **network** (same IP, `localhost`), optionally **volumes**, and the **life cycle** (scheduled, started and deleted together).

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
spec:
  containers:
    - name: nginx                       # main container
      image: nginx:1.27
      ports:
        - containerPort: 80
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx

    - name: log-sidecar                 # sidecar
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /var/log/nginx/access.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
          readOnly: true

  volumes:
    - name: logs
      emptyDir: {}
```

The official `nginx` image links `access.log` to `/dev/stdout`. In this example the `emptyDir` hides that directory, so Nginx writes real files. Test it in your lab before publishing it.

```bash
kubectl apply -f web-with-sidecar.yaml
kubectl get pod web-with-sidecar                     # READY 2/2
kubectl port-forward pod/web-with-sidecar 8080:80 &
curl http://localhost:8080
kubectl logs web-with-sidecar -c log-sidecar
kubectl logs web-with-sidecar -c nginx
kubectl exec -it web-with-sidecar -c nginx -- sh
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'
kubectl logs <pod> --all-containers=true
```

With several containers always pass **`-c <container>`**.

**Native sidecar containers** (newer Kubernetes: beta from 1.29, stable since 1.33) are defined as `initContainers` with `restartPolicy: Always`. They start **before** the main container, keep running, and stop **after** it. This matters for **Jobs**, which would otherwise never complete.

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: busybox:1.36
      restartPolicy: Always            # makes the init container a sidecar
      command: ["sh", "-c", "tail -F /logs/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs
  containers:
    - name: app
      image: my-app:v1
      volumeMounts:
        - name: logs
          mountPath: /logs
  volumes:
    - name: logs
      emptyDir: {}
```

| | Init container | Sidecar |
|---|---|---|
| Runs | **Before** the app, until it finishes | **In parallel** with the app |
| Purpose | One-time preparation | Permanent extra function |

| Problem | Cause / fix |
|---|---|
| `READY 1/2` | One container is not running: `describe pod`, `logs -c` |
| `a container name must be specified` | Add `-c <name>` |
| Sidecar sees no log files | Volume not mounted in both containers or wrong path |
| Sidecar exits immediately | Command has no endless loop (`tail -F`): `kubectl logs --previous` |
| Job never completes | Sidecar keeps running: use native sidecars |
| Pod uses a lot of resources | Set requests/limits per container; the sum counts for the pod |

### Day 56: Deploy an Nginx Web Server on a Kubernetes Cluster

Goal: run Nginx highly available and reachable from outside, with a **Deployment** plus a **Service**.

```bash
kubectl create namespace web
kubectl config set-context --current --namespace=web
```

`nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: web
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests: { cpu: "100m", memory: "64Mi" }
            limits:   { cpu: "250m", memory: "128Mi" }
          readinessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 10
            periodSeconds: 10
```

`nginx-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: web
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80            # service port inside the cluster
      targetPort: 80      # container port
      nodePort: 30080     # port on every node (30000-32767)
```

```bash
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml

kubectl get deployments; kubectl get pods -o wide; kubectl get svc
kubectl get endpoints nginx-service              # should list the pod IPs
kubectl rollout status deployment/nginx-deployment

kubectl get nodes -o wide
curl http://<NODE-IP>:30080
kubectl port-forward svc/nginx-service 8080:80   # without NodePort
kubectl run test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://nginx-service
```

Custom start page from a ConfigMap:

```bash
kubectl create configmap nginx-html --from-file=index.html
```

```yaml
containers:
  - name: nginx
    image: nginx:1.27
    volumeMounts:
      - name: html
        mountPath: /usr/share/nginx/html
volumes:
  - name: html
    configMap:
      name: nginx-html
```

Imperative shortcut:

```bash
kubectl create deployment nginx-deployment --image=nginx:1.27 --replicas=3
kubectl expose deployment nginx-deployment --type=NodePort --port=80 --name=nginx-service
```

| Service type | Reachable from | Use |
|---|---|---|
| `ClusterIP` | Inside the cluster | Internal services (default) |
| `NodePort` | `<node-ip>:<port>` (30000-32767) | Tests, simple setups, labs |
| `LoadBalancer` | Cloud load balancer | Production in the cloud |
| Ingress (extra object) | Host names, paths and HTTPS | Several web services behind one IP |

Scale, update, clean up:

```bash
kubectl scale deployment nginx-deployment --replicas=5
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
kubectl rollout undo deployment/nginx-deployment
kubectl delete -f nginx-service.yaml -f nginx-deployment.yaml
kubectl delete namespace web
```

| Problem | Cause / fix |
|---|---|
| NodePort unreachable | Firewall/security group, wrong node IP |
| `kubectl get endpoints` empty | Service `selector` does not match pod labels |
| `provided port is not in the valid range` | `nodePort` outside 30000-32767 |
| `port is already allocated` | NodePort used by another service |
| Pods `CrashLoopBackOff` | `kubectl logs`, check config and limits |
| Pods `Pending` | Not enough resources: `kubectl describe pod` |
| Connection hangs | Readiness probe fails, so the pod is not in the endpoints |

**Part 8 cheat sheet**

| Topic | Key points |
|---|---|
| Resource limits | `resources.requests/limits`, `kubectl top pods`, `OOMKilled`, QoS classes |
| Rolling update | `kubectl set image`, `rollout status`, `maxSurge`/`maxUnavailable` |
| Rollback | `rollout history`, `rollout undo [--to-revision=N]` |
| Volume mount errors | `describe pod`, compare names in `volumes` and `volumeMounts` |
| Shared volumes | `emptyDir`, same volume in several containers, `-c <container>` |
| Sidecar | Several `containers` in one pod, `logs -c`, native sidecars with `restartPolicy: Always` |
| Nginx on Kubernetes | Deployment plus NodePort Service, `get endpoints`, `port-forward` |

---

## Part 9: Kubernetes Advanced (Days 57-63)

Environment variables, Grafana, deployment troubleshooting, persistent volumes, init containers, secrets and a multi-tier application.

Passwords in the examples are placeholders and do not belong in real repositories.

### Day 57: Print Environment Variables

Environment variables pass configuration into containers. In Kubernetes they are defined in the pod spec and can be read in the running container.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: print-envars
spec:
  restartPolicy: Never
  containers:
    - name: env-printer
      image: busybox:1.36
      command: ["sh", "-c", "echo \"Greeting: $GREETING $COMPANY\"; printenv | sort"]
      env:
        - name: GREETING
          value: "Welcome to"
        - name: COMPANY
          value: "DevOps-Lab"
```

```bash
kubectl apply -f print-envars.yaml
kubectl get pod print-envars              # STATUS: Completed
kubectl logs print-envars

kubectl exec <pod> -- printenv
kubectl exec <pod> -- printenv GREETING
kubectl exec <pod> -c <container> -- printenv      # several containers
```

`restartPolicy: Never` stops the pod from restarting endlessly after the command ends.

**Sources of environment variables**

```yaml
env:
  # 1. literal value
  - name: APP_MODE
    value: "production"
  # 2. from a ConfigMap
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: LOG_LEVEL
  # 3. from a Secret
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
  # 4. from pod metadata (Downward API)
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: POD_IP
    valueFrom:
      fieldRef:
        fieldPath: status.podIP
  - name: NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName
  - name: CPU_LIMIT
    valueFrom:
      resourceFieldRef:
        containerName: env-printer
        resource: limits.cpu
  # 5. build on earlier variables with $(VAR)
  - name: HOST
    value: "db"
  - name: DB_URL
    value: "mysql://$(HOST):3306/appdb"
envFrom:                      # all keys of a ConfigMap at once
  - configMapRef:
      name: app-config
```

```bash
kubectl create configmap app-config --from-literal=APP_MODE=production --from-literal=LOG_LEVEL=info
```

Kubernetes also injects variables like `MY_SERVICE_SERVICE_HOST` and `MY_SERVICE_SERVICE_PORT` for services that existed **before** the pod. DNS names (`my-service`, `my-service.namespace.svc.cluster.local`) are the better choice.

On a deployment:

```bash
kubectl set env deployment/web APP_MODE=staging
kubectl set env deployment/web --list
kubectl set env deployment/web APP_MODE-          # remove a variable
```

A changed env variable triggers a **rolling update**. Pods do **not** pick up changes to a ConfigMap or Secret used as env variables automatically: run `kubectl rollout restart`.

| Problem | Cause / fix |
|---|---|
| Variable empty or missing | Misspelled name (case), wrong container |
| `CreateContainerConfigError` | ConfigMap, Secret or key does not exist: `kubectl describe pod` |
| `$VARIABLE` not expanded in `command` | There is no shell: use `["sh","-c","echo $VAR"]` or `$(VAR)` |
| `logs` is empty | Pod has not run yet or prints nothing |
| Pod restarts constantly | Use `restartPolicy: Never` or `OnFailure` for one-off tasks |

### Day 58: Deploy Grafana on a Kubernetes Cluster

**Grafana** visualizes metrics and logs (often together with Prometheus). It listens on port **3000** by default. This is a basic deployment with a NodePort service; lab ports and names may differ.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-deployment
  labels:
    app: grafana
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:11.2.0
          ports:
            - containerPort: 3000
          resources:
            requests: { cpu: "100m", memory: "128Mi" }
            limits:   { cpu: "500m", memory: "512Mi" }
          readinessProbe:
            httpGet: { path: /api/health, port: 3000 }
            initialDelaySeconds: 10
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: grafana-service
spec:
  type: NodePort
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 32000
```

```bash
kubectl apply -f grafana.yaml
kubectl get deployments,pods,svc
kubectl rollout status deployment/grafana-deployment

kubectl get nodes -o wide              # http://<NODE-IP>:32000, login admin / admin (change it)
kubectl port-forward svc/grafana-service 3000:3000
```

Check the current Grafana version on Docker Hub and pick the one you want.

**Admin password from a Secret:**

```bash
kubectl create secret generic grafana-admin \
    --from-literal=admin-user=admin --from-literal=admin-password='StrongPassword123'
```

```yaml
env:
  - name: GF_SECURITY_ADMIN_USER
    valueFrom:
      secretKeyRef:
        name: grafana-admin
        key: admin-user
  - name: GF_SECURITY_ADMIN_PASSWORD
    valueFrom:
      secretKeyRef:
        name: grafana-admin
        key: admin-password
```

Grafana reads settings from variables of the form `GF_<SECTION>_<KEY>`.

**Persist data with a PVC** (otherwise dashboards are lost when the pod is deleted):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: grafana-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
```

In the deployment, `volumeMounts` goes into the container, while `securityContext` and `volumes` go at pod level:

```yaml
spec:
  template:
    spec:
      securityContext:
        fsGroup: 472                 # Grafana's group, so it can write
      containers:
        - name: grafana
          image: grafana/grafana:11.2.0
          volumeMounts:
            - name: grafana-storage
              mountPath: /var/lib/grafana
      volumes:
        - name: grafana-storage
          persistentVolumeClaim:
            claimName: grafana-pvc
```

**Provision a data source** via ConfigMap mounted at `/etc/grafana/provisioning/datasources`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources
data:
  datasources.yaml: |
    apiVersion: 1
    datasources:
      - name: Prometheus
        type: prometheus
        access: proxy
        url: http://prometheus-service:9090
        isDefault: true
```

| Path | Content |
|---|---|
| `/var/lib/grafana` | Database (SQLite), plugins |
| `/etc/grafana/grafana.ini` | Configuration |
| `/etc/grafana/provisioning/` | Automatic data sources and dashboards |

| Problem | Cause / fix |
|---|---|
| Page not reachable | Firewall blocks the NodePort, wrong node IP, `kubectl get endpoints grafana-service` empty |
| `Permission denied` on `/var/lib/grafana` | `fsGroup: 472` missing |
| `CrashLoopBackOff` | `kubectl logs`: usually permissions or configuration |
| `admin/admin` does not work | Password already changed or set via Secret. With an existing volume, `GF_SECURITY_ADMIN_PASSWORD` has no effect |
| Dashboards gone after restart | No persistent volume |
| Data source unreachable | Check service name and namespace: `http://<svc>.<namespace>.svc.cluster.local:<port>` |

### Day 59: Troubleshoot Deployment Issues in Kubernetes

Work from the outside in: Deployment → ReplicaSet → Pod → container → application.

```bash
# 1. overview
kubectl get deployments
kubectl get rs,pods -o wide
kubectl get pods --show-labels
kubectl get events --sort-by=.metadata.creationTimestamp

# 2. details and events
kubectl describe deployment <name>
kubectl describe pod <pod>           # read "Events" at the bottom first
kubectl logs <pod>; kubectl logs <pod> --previous; kubectl logs <pod> -c <container>

# 3. inside the pod
kubectl exec -it <pod> -- sh
kubectl port-forward pod/<pod> 8080:80
```

| Status / symptom | Typical cause | Fix |
|---|---|---|
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name or tag, private repo without access | Check spelling, set `imagePullSecrets` |
| `CrashLoopBackOff` | App exits: code/config error, wrong start command | `kubectl logs --previous`, check `command`/`args` |
| `Pending` | Not enough CPU/RAM, PVC unbound, `nodeSelector`/taints do not match | `describe pod` → Events (`FailedScheduling`) |
| `CreateContainerConfigError` | ConfigMap/Secret/key missing | Create the object, check names |
| `ContainerCreating` stuck | Volume mount error, slow image pull | `describe pod`, Events |
| `OOMKilled` | Memory limit too low | Raise `limits.memory` |
| `Running` but `READY 0/1` | Readiness probe fails | Check probe path and port |
| `Completed` for a long-running service | Main process ends | It must run in the foreground |
| `0/3` and no pods | Selector does not match the template, quota reached | `describe deployment`/`rs`, `kubectl get resourcequota` |
| Service reaches no pods | Selector mismatch, wrong `targetPort` | `kubectl get endpoints <svc>` |

Typical YAML mistakes: a non-existent image tag, `selector.matchLabels` that do not match the template labels, a wrong `containerPort`/`targetPort`, typos in the names of ConfigMap/Secret/volume/PVC, wrong indentation (`volumeMounts` outside the container), an outdated `apiVersion`.

Validate before applying:

```bash
kubectl apply -f deployment.yaml --dry-run=client
kubectl apply -f deployment.yaml --dry-run=server        # validates against the API server
kubectl diff -f deployment.yaml
kubectl explain deployment.spec.strategy
```

Services and networking:

```bash
kubectl get svc,endpoints
kubectl describe svc <name>
kubectl run test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://<svc>:<port>
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup <svc>
kubectl get networkpolicy
```

Fixing things:

```bash
kubectl edit deployment <name>
kubectl set image deployment/<name> <container>=<image>:<tag>
kubectl apply -f deployment.yaml
kubectl rollout undo deployment/<name>
kubectl rollout restart deployment/<name>
kubectl delete pod <pod>                                 # let it be recreated
```

Node and cluster problems:

```bash
kubectl get nodes
kubectl describe node <node>        # Conditions: Ready, MemoryPressure, DiskPressure
kubectl get pods -n kube-system
kubectl top nodes
kubectl cordon <node>               # no new pods
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
```

**Rule of thumb:** status → events (`describe pod`) → logs (`--previous`) → compare configuration (names, labels, ports, indentation) → check dependencies (ConfigMap, Secret, PVC, Service, registry) → fix and verify with `rollout status`.

### Day 60: Persistent Volumes in Kubernetes

Pods and their filesystems are short-lived. **Persistent volumes** provide storage that lives **independently of the pod**.

| Object | Role | Created by |
|---|---|---|
| **PersistentVolume (PV)** | Actual storage in the cluster (disk, NFS, hostPath, ...), cluster-wide | Admin or a StorageClass (automatically) |
| **PersistentVolumeClaim (PVC)** | A user's **request** for storage (size, access mode), namespaced | User |
| **StorageClass** | Describes a kind of storage and enables **dynamic provisioning** | Admin |

```text
Pod --uses--> PVC --bound to--> PV --backed by--> storage (disk / NFS / cloud)
```

**Static provisioning** (hostPath is for tests and single-node labs only):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: pv-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: pvc-demo
```

```bash
kubectl apply -f pv.yaml -f pvc.yaml -f pod.yaml
kubectl get pv,pvc          # both should be Bound
```

Binding works when `storageClassName` is identical, the PV is at least as large as the request, the access modes are supported, and the PV is still `Available`.

**Dynamic provisioning:** with a StorageClass the PV is created automatically:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-dynamic
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard           # an existing StorageClass
  resources:
    requests:
      storage: 5Gi
```

```bash
kubectl get storageclass     # (default) marks the default class
```

| Access mode | Short | Meaning |
|---|---|---|
| `ReadWriteOnce` | RWO | Read-write from **one node** |
| `ReadOnlyMany` | ROX | Read-only from many nodes |
| `ReadWriteMany` | RWX | Read-write from many nodes (NFS, CephFS) |
| `ReadWriteOncePod` | RWOP | Read-write from **one pod** |

| Reclaim policy | After the PVC is deleted |
|---|---|
| `Retain` | PV and data stay (`Released`), manual cleanup |
| `Delete` | PV and the underlying storage are deleted (default for dynamic provisioning) |

```bash
kubectl patch pv pv-demo -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'

# test persistence
kubectl exec pv-pod -- sh -c "echo 'kept' > /usr/share/nginx/html/index.html"
kubectl delete pod pv-pod && kubectl apply -f pod.yaml
kubectl exec pv-pod -- cat /usr/share/nginx/html/index.html

# expand (needs allowVolumeExpansion: true on the StorageClass)
kubectl patch pvc pvc-demo -p '{"spec":{"resources":{"requests":{"storage":"3Gi"}}}}'
```

For databases use a **StatefulSet** with `volumeClaimTemplates`:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: mariadb
          image: mariadb:11
          env:
            - name: MARIADB_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: root-password
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
```

| Problem | Cause / fix |
|---|---|
| PVC stays `Pending` | No matching PV (size, `storageClassName`, `accessModes`) or no StorageClass/provisioner |
| Pod `Pending`/`ContainerCreating` | PVC not bound or mount failed: `kubectl describe pvc <name>` |
| PV status `Released` | Old claim still referenced: `kubectl patch pv <pv> -p '{"spec":{"claimRef":null}}'` |
| `Multi-Attach error` | RWO volume attached to a pod on another node |
| `Permission denied` | Set `securityContext.fsGroup`/`runAsUser` |
| Data missing on another node | `hostPath` is node-local: use network storage |
| PVC cannot be deleted | Protection `kubernetes.io/pvc-protection`: delete the pods using it first |

### Day 61: Init Containers in Kubernetes

**Init containers** run **before** the main containers and must **finish successfully** before the app starts. They run one after another.

```text
Init 1 (done) --> Init 2 (done) --> app containers start
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
    - name: init-setup
      image: busybox:1.36
      command: ["sh", "-c", "echo 'Preparation finished' > /work/ready.txt"]
      volumeMounts:
        - name: workdir
          mountPath: /work
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "cat /work/ready.txt; sleep 3600"]
      volumeMounts:
        - name: workdir
          mountPath: /work
  volumes:
    - name: workdir
      emptyDir: {}
```

```bash
kubectl apply -f init-demo.yaml
kubectl get pod init-demo -w            # Init:0/1 -> PodInitializing -> Running
kubectl logs init-demo -c init-setup
kubectl logs init-demo -c app
kubectl describe pod init-demo
```

| Use | Example |
|---|---|
| Wait for a dependency | Wait until the database or a service is reachable |
| Prepare data | Clone or download files into a shared volume |
| Generate configuration | Render config files from templates or secrets |
| Set permissions | `chown`/`chmod` on volumes |
| Database migration | Create the schema before the app starts |
| Use tools not in the app image | Elevated or special tooling |

```yaml
initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command: ["sh", "-c", "until nc -z db-service 3306; do echo 'waiting for DB'; sleep 2; done"]
  - name: clone-repo
    image: alpine/git:latest
    args: ["clone", "--depth", "1", "https://example.com/site.git", "/content"]
    volumeMounts:
      - name: content
        mountPath: /content
  - name: fix-perms
    image: busybox:1.36
    command: ["sh", "-c", "chown -R 1000:1000 /data"]
    securityContext:
      runAsUser: 0
    volumeMounts:
      - name: data
        mountPath: /data
```

Properties: init containers support the **same fields** as normal containers (image, env, volumes, resources, securityContext) but **no probes**; they can use **their own images**; a failing init container is retried according to the pod's `restartPolicy`; when a pod restarts they run **again**, so make them **idempotent**; the effective resource request is the maximum of the largest init container and the sum of the app containers.

| Status | Meaning |
|---|---|
| `Init:0/2` | 0 of 2 init containers finished |
| `Init:Error` | An init container failed |
| `Init:CrashLoopBackOff` | An init container keeps crashing |
| `PodInitializing` | Init done, app containers starting |

Use `initContainers:` the same way in a Deployment's pod template.

| | Init container | Sidecar |
|---|---|---|
| Runs | **Before** the app, once, to completion | **In parallel** with the app |
| Purpose | Preparation | Permanent extra function |
| On failure | Pod does not start | Pod keeps running |

| Problem | Cause / fix |
|---|---|
| Pod stuck at `Init:0/1` | Init container waits or fails: `kubectl logs <pod> -c <init>` |
| `Init:CrashLoopBackOff` | Command fails: check logs, command and paths |
| Init files missing in the app | No shared volume or wrong `mountPath` |
| Wait loop never ends | Service name, port or namespace wrong |
| `kubectl logs <pod>` shows nothing | Without `-c` only the main container is shown |

### Day 62: Manage Secrets in Kubernetes

**Secrets** store confidential data (passwords, tokens, keys, certificates) separately from images and pod definitions.

> **Important:** Secrets are only **Base64-encoded**, **not encrypted**, by default. Anyone who can read the Secret can decode it. Restrict access with **RBAC** and enable **encryption at rest** for etcd.

```bash
kubectl create secret generic db-secret \
    --from-literal=username=appuser --from-literal=password='S3cr3t!Passwd'
kubectl create secret generic app-secret --from-file=./config.json
kubectl create secret generic ssh-key --from-file=id_rsa=./id_rsa
```

YAML with plain text (`stringData`):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  username: appuser
  password: S3cr3t!Passwd
```

YAML with Base64 (`data`):

```bash
echo -n 'appuser' | base64              # YXBwdXNlcg==
```

```yaml
data:
  username: YXBwdXNlcg==
  password: UzNjcjN0IVBhc3N3ZA==
```

Use `echo -n`: without `-n` a newline is encoded and the password is wrong.

```bash
kubectl get secrets
kubectl describe secret db-secret                     # shows sizes only
kubectl get secret db-secret -o yaml
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
```

As environment variables:

```yaml
containers:
  - name: app
    image: my-app:v1
    env:
      - name: DB_USER
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: username
      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: password
    envFrom:
      - secretRef:
          name: db-secret
```

As files (volume):

```yaml
containers:
  - name: app
    image: my-app:v1
    volumeMounts:
      - name: secret-vol
        mountPath: /etc/secrets
        readOnly: true
volumes:
  - name: secret-vol
    secret:
      secretName: db-secret
      defaultMode: 0400
```

This creates `/etc/secrets/username` and `/etc/secrets/password`.

| | Environment variable | Volume |
|---|---|---|
| Updated when the Secret changes | **No** (restart needed) | **Yes** (after a short delay) |
| Security | May leak in logs, crash dumps, `printenv` | File with restricted permissions: better |
| Handling | Simple | App must read the file |

| Secret type | Use |
|---|---|
| `Opaque` | Arbitrary key/value pairs (default) |
| `kubernetes.io/tls` | TLS certificate and key (`tls.crt`, `tls.key`) |
| `kubernetes.io/dockerconfigjson` | Private registry credentials |
| `kubernetes.io/basic-auth` | Username and password |
| `kubernetes.io/ssh-auth` | SSH key |

```bash
kubectl create secret docker-registry regcred \
    --docker-server=registry.example.com --docker-username=user \
    --docker-password='password' --docker-email=user@example.com
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key

kubectl edit secret db-secret
kubectl delete secret db-secret
kubectl rollout restart deployment/<name>          # apply changes used as env vars
```

```yaml
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: app
      image: registry.example.com/team/app:1.0
```

Add `immutable: true` to a Secret to prevent accidental changes.

**Best practices:** never commit Secrets to Git, not even Base64-encoded (alternatives: Sealed Secrets, External Secrets Operator, SOPS, HashiCorp Vault); limit access with **RBAC**; enable **encryption at rest**; mount as **volume** rather than env variable where possible; rotate regularly; separate Secrets per application and namespace; never print them in logs.

| Problem | Cause / fix |
|---|---|
| `CreateContainerConfigError` / `secret "x" not found` | Secret missing or in another namespace |
| `couldn't find key password in Secret` | Wrong key in `secretKeyRef` |
| Password does not work | A newline was encoded: use `echo -n` or `stringData` |
| Change does not arrive | Env variable: restart the pod. Volume: wait briefly |
| `ErrImagePull` from a private registry | `imagePullSecrets` missing or wrong namespace |
| `invalid base64` | Value in `data` is not valid Base64 |
| `Forbidden` when reading | Missing RBAC permission |

### Day 63: Deploy the Iron Gallery App on Kubernetes

A typical **two-tier application** has a **frontend** (web app) and a **backend** (database). The exact images, names, namespaces and ports of the lab are not known to me. The names below (`iron-gallery`, `iron-db`, `iron-namespace`) and the placeholder image are examples: use the values from your task.

```text
Browser --> NodePort Service --> Frontend (Deployment) --> ClusterIP Service --> MariaDB (Deployment)
```

```bash
kubectl create namespace iron-namespace
kubectl config set-context --current --namespace=iron-namespace

kubectl create secret generic db-secret -n iron-namespace \
    --from-literal=MYSQL_ROOT_PASSWORD='RootPassword123' \
    --from-literal=MYSQL_DATABASE=gallerydb \
    --from-literal=MYSQL_USER=galleryuser \
    --from-literal=MYSQL_PASSWORD='UserPassword123'
```

Database:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-db-deployment
  namespace: iron-namespace
  labels:
    db: mariadb
spec:
  replicas: 1
  selector:
    matchLabels:
      db: mariadb
  template:
    metadata:
      labels:
        db: mariadb
    spec:
      containers:
        - name: iron-db
          image: mariadb:11                  # or the image from your task
          ports:
            - containerPort: 3306
          envFrom:
            - secretRef:
                name: db-secret
          volumeMounts:
            - name: db-data
              mountPath: /var/lib/mysql
      volumes:
        - name: db-data
          emptyDir: {}                       # lab only; use a PVC in production
---
apiVersion: v1
kind: Service
metadata:
  name: iron-db-service
  namespace: iron-namespace
spec:
  type: ClusterIP
  selector:
    db: mariadb
  ports:
    - port: 3306
      targetPort: 3306
```

The official `mariadb` image also understands `MARIADB_*` variables; `MYSQL_*` still work as aliases.

Frontend (with an init container that waits for the database):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-gallery-deployment
  namespace: iron-namespace
  labels:
    run: iron-gallery
spec:
  replicas: 1
  selector:
    matchLabels:
      run: iron-gallery
  template:
    metadata:
      labels:
        run: iron-gallery
    spec:
      initContainers:
        - name: wait-for-db
          image: busybox:1.36
          command: ["sh", "-c", "until nc -z iron-db-service 3306; do echo waiting for DB; sleep 2; done"]
      containers:
        - name: iron-gallery
          image: <FRONTEND-IMAGE>             # image from your task
          ports:
            - containerPort: 80
          resources:
            requests: { cpu: "100m", memory: "100Mi" }
            limits:   { cpu: "200m", memory: "200Mi" }
          env:
            - name: DB_HOST
              value: iron-db-service
            - name: DB_NAME
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: MYSQL_DATABASE
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: MYSQL_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: MYSQL_PASSWORD
---
apiVersion: v1
kind: Service
metadata:
  name: iron-gallery-service
  namespace: iron-namespace
spec:
  type: NodePort
  selector:
    run: iron-gallery
  ports:
    - port: 80
      targetPort: 80
      nodePort: 32678
```

```bash
kubectl apply -f db.yaml -f frontend.yaml
kubectl get all -n iron-namespace
kubectl rollout status deployment/iron-db-deployment -n iron-namespace
kubectl rollout status deployment/iron-gallery-deployment -n iron-namespace
kubectl get endpoints -n iron-namespace

kubectl get nodes -o wide && curl http://<NODE-IP>:32678
kubectl port-forward svc/iron-gallery-service 8080:80 -n iron-namespace

kubectl exec -it deploy/iron-db-deployment -n iron-namespace -- \
    mariadb -u galleryuser -p'UserPassword123' gallerydb -e "SHOW TABLES;"
kubectl exec deploy/iron-gallery-deployment -n iron-namespace -- sh -c "nc -zv iron-db-service 3306"
kubectl logs deploy/iron-gallery-deployment -n iron-namespace
```

| Rule | Implementation |
|---|---|
| Frontend reaches the database | Through the **service name** (`iron-db-service`), not pod IPs |
| Database not reachable from outside | Service type **ClusterIP** |
| Frontend reachable from outside | **NodePort** (or Ingress/LoadBalancer) |
| Credentials | In **Secrets**, not in YAML or images |
| Start order | **Init container** waits for the database |
| Persistence | **PVC** for the database (Day 60) |
| Structure | Separate **namespace** |
| Stability | **Requests/limits** and **probes** |

| Problem | Cause / fix |
|---|---|
| Frontend shows database errors | Host, port, user or password variables wrong |
| `Unknown database` | `MYSQL_DATABASE` was not set at the **first** start, or the volume held old data |
| DB variables have no effect | Initialization only runs on an **empty** data directory |
| Frontend stuck in `Init:0/1` | Database service unreachable: check service name, namespace, selector |
| `get endpoints` empty | Service selector does not match pod labels |
| Page unreachable | NodePort blocked by firewall or wrong node IP |
| Wrong namespace | `-n iron-namespace` forgotten: `kubectl get pods -A` |

**Part 9 cheat sheet**

| Topic | Key points |
|---|---|
| Env variables | `env`, `envFrom`, `valueFrom` (`configMapKeyRef`, `secretKeyRef`, `fieldRef`), `kubectl exec -- printenv` |
| Grafana | Image `grafana/grafana`, port **3000**, NodePort service, PVC on `/var/lib/grafana`, `fsGroup: 472` |
| Troubleshooting | `get pods` → `describe pod` (Events) → `logs [--previous]` → check YAML → `rollout undo` |
| Persistent volumes | PV + PVC + StorageClass, access modes, reclaim policy, `kubectl get pv,pvc` |
| Init containers | `initContainers:`, `logs -c <init>`, status `Init:0/1` |
| Secrets | `kubectl create secret generic`, `secretKeyRef`, `base64 -d`, `imagePullSecrets` |
| Multi-tier app | Namespace, Secret, DB (ClusterIP) + frontend (NodePort), init container, `get endpoints` |

---

## Part 10: Kubernetes Deep Dive and Jenkins Setup (Days 64-70)

Fixing a Python app, Redis, MySQL, the Guest Book app, and the start of Jenkins: server, plugins and user access.

Names, images, ports and passwords are examples. Where a lab prescribes fixed values, use those.

### Day 64: Fix a Python App Deployed on a Kubernetes Cluster

Use the same approach as on Day 59, from the outside in. Python web apps (Flask, Django) have a few typical pitfalls.

A working target state:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-deployment
  labels:
    app: python-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: python-app
  template:
    metadata:
      labels:
        app: python-app
    spec:
      containers:
        - name: python-container
          image: my-registry/python-app:v1
          ports:
            - containerPort: 5000
          readinessProbe:
            httpGet: { path: /, port: 5000 }
            initialDelaySeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: python-service
spec:
  type: NodePort
  selector:
    app: python-app
  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 32345
```

```bash
kubectl get deploy,rs,pods,svc,endpoints -o wide
kubectl describe pod <pod>              # read the Events at the end
kubectl logs <pod>; kubectl logs <pod> --previous
kubectl get deploy python-deployment -o yaml
kubectl exec -it <pod> -- sh
```

| Symptom | Cause | Fix |
|---|---|---|
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name or tag (typo, does not exist) | Check name and tag, `kubectl set image` |
| `CrashLoopBackOff` | Code error, missing module, wrong start command | `kubectl logs --previous`, check `command`/`args` |
| `ModuleNotFoundError` | Dependency missing in the image | Add to `requirements.txt`, rebuild |
| Pod `Running` but unreachable | App listens on `127.0.0.1` instead of `0.0.0.0` | `app.run(host="0.0.0.0")` |
| `Connection refused` through the service | `targetPort` differs from the app port | Align `targetPort` |
| `kubectl get endpoints` empty | Service selector does not match pod labels | Align labels and selector |
| NodePort unreachable | Port outside 30000-32767, firewall | Check port, open firewall |
| `READY 0/1` | Readiness probe fails (wrong path or port) | Fix the probe |
| `CreateContainerConfigError` | ConfigMap/Secret/key missing | Create the object, check names |
| `OOMKilled` | Memory limit too low | Raise `limits.memory` |
| App ends at once (`Completed`) | Wrong command, for example `python` without a file | Check the start command |
| Wrong version runs | Old tag or cache | `imagePullPolicy: Always`, use unique tags |

Fixing in practice:

```bash
kubectl set image deployment/python-deployment python-container=my-registry/python-app:v2
kubectl patch svc python-service -p '{"spec":{"ports":[{"port":5000,"targetPort":5000,"nodePort":32345}]}}'
kubectl edit deployment python-deployment
kubectl apply -f deployment.yaml
kubectl rollout restart deployment/python-deployment
kubectl rollout status deployment/python-deployment
kubectl rollout undo deployment/python-deployment

kubectl get nodes -o wide && curl http://<NODE-IP>:32345
kubectl port-forward deploy/python-deployment 8080:5000
kubectl run test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://python-service:5000
```

Checklist for Python in containers: listen on **`0.0.0.0`**; `containerPort`, `targetPort` and the app port must **match**; use **Gunicorn** in production; set `PYTHONUNBUFFERED=1` so logs appear at once; pin versions in `requirements.txt`; configure through **env/ConfigMap/Secret**, not in code.

### Day 65: Deploy a Redis Deployment on Kubernetes

**Redis** is an in-memory data store used as cache, session store and message broker. Default port: **6379**.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis-container
          image: redis:7.2-alpine
          ports:
            - containerPort: 6379
          resources:
            requests: { cpu: "100m", memory: "100Mi" }
            limits:   { cpu: "500m", memory: "256Mi" }
---
apiVersion: v1
kind: Service
metadata:
  name: redis-service
spec:
  type: ClusterIP
  selector:
    app: redis
  ports:
    - port: 6379
      targetPort: 6379
```

```bash
kubectl apply -f redis.yaml
kubectl get deploy,pods,svc
```

**With configuration (ConfigMap) and a volume:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-config
data:
  redis.conf: |
    maxmemory 100mb
    maxmemory-policy allkeys-lru
    appendonly yes
```

```yaml
containers:
  - name: redis-container
    image: redis:7.2-alpine
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    ports:
      - containerPort: 6379
    volumeMounts:
      - name: config
        mountPath: /usr/local/etc/redis
      - name: data
        mountPath: /data
volumes:
  - name: config
    configMap:
      name: redis-config
  - name: data
    emptyDir: {}                 # test; use a PVC in production
```

**With a password:**

```bash
kubectl create secret generic redis-secret --from-literal=password='RedisPassword123'
```

```yaml
containers:
  - name: redis-container
    image: redis:7.2-alpine
    command: ["sh", "-c", "redis-server --requirepass \"$REDIS_PASSWORD\""]
    env:
      - name: REDIS_PASSWORD
        valueFrom:
          secretKeyRef:
            name: redis-secret
            key: password
```

**Test:**

```bash
kubectl exec -it deploy/redis-deployment -- redis-cli ping            # PONG
kubectl exec -it deploy/redis-deployment -- redis-cli set name test
kubectl exec -it deploy/redis-deployment -- redis-cli get name
kubectl exec -it deploy/redis-deployment -- redis-cli info memory
kubectl exec -it deploy/redis-deployment -- redis-cli -a 'RedisPassword123' ping
kubectl logs deploy/redis-deployment
kubectl port-forward svc/redis-service 6379:6379 && redis-cli -h 127.0.0.1 ping
```

| Redis command | Meaning |
|---|---|
| `PING` | Connection test, answer `PONG` |
| `SET key value` / `GET key` | Write / read a value |
| `KEYS *` / `SCAN 0` | List keys (prefer `SCAN` in production) |
| `DEL key` | Delete a key |
| `EXPIRE key 60` / `TTL key` | Set / show expiry |
| `INFO`, `DBSIZE` | Server status, number of keys |
| `FLUSHALL` | **Delete everything** (careful) |

Persistence: **RDB** (snapshots, `save 900 1`) or **AOF** (`appendonly yes`, logs every write, safer). Without a volume data is lost when the pod restarts: mount a **PVC** on `/data` (see Day 60).

Redis is not meant to be scaled by simply raising `replicas` as a shared store because every pod would hold **its own data**. For replication use leader/follower (Day 67), a **StatefulSet**, Redis Sentinel or Redis Cluster. As a cache behind an app, one pod is often enough.

| Problem | Cause / fix |
|---|---|
| `CrashLoopBackOff` | Error in `redis.conf` or start command: `kubectl logs` |
| `NOAUTH Authentication required` | Password missing: `-a` or `AUTH` |
| App cannot reach Redis | Check service name/port, `kubectl get endpoints redis-service` |
| `Connection refused` from outside | Service is `ClusterIP`: use `NodePort` or `port-forward` |
| `OOM command not allowed` | `maxmemory` reached: adjust policy, limit or memory |
| Data lost after restart | No volume or persistence |
| `Can't open the append only file` | Permissions on `/data`: check `fsGroup`/`runAsUser` |

### Day 66: Deploy MySQL on Kubernetes

A database needs **durable storage**, **credentials** (Secret) and a **service**. Default port: **3306**.

```bash
kubectl create secret generic mysql-secret \
    --from-literal=MYSQL_ROOT_PASSWORD='RootPassword123' \
    --from-literal=MYSQL_DATABASE=kodedb \
    --from-literal=MYSQL_USER=kodeuser \
    --from-literal=MYSQL_PASSWORD='UserPassword123'
```

Persistent volume and claim (`hostPath` is for single-node labs only; on real clusters use a StorageClass and drop the PV):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data/mysql
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 3Gi
```

Deployment and service:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
  labels:
    app: mysql
spec:
  replicas: 1
  strategy:
    type: Recreate                 # important for an RWO volume and a single instance
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
          envFrom:
            - secretRef:
                name: mysql-secret
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
          resources:
            requests: { cpu: "250m", memory: "512Mi" }
            limits:   { memory: "1Gi" }
          readinessProbe:
            exec:
              command: ["sh", "-c", "mysqladmin ping -h 127.0.0.1 -p\"$MYSQL_ROOT_PASSWORD\""]
            initialDelaySeconds: 20
            periodSeconds: 10
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: mysql-service
spec:
  type: ClusterIP                  # NodePort only for tests from outside
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
```

`strategy: Recreate` stops the old pod **before** the new one starts. With `RollingUpdate`, two MySQL instances would try to use the same data directory and block each other.

```bash
kubectl apply -f mysql-secret.yaml -f mysql-pv-pvc.yaml -f mysql-deployment.yaml -f mysql-service.yaml
kubectl get pv,pvc,deploy,pods,svc
kubectl logs deploy/mysql-deployment
kubectl rollout status deployment/mysql-deployment

kubectl exec -it deploy/mysql-deployment -- mysql -u root -p
kubectl exec -it deploy/mysql-deployment -- mysql -u kodeuser -p'UserPassword123' kodedb -e "SHOW DATABASES; SELECT VERSION();"
kubectl run mysql-client --rm -it --image=mysql:8.0 --restart=Never -- \
    mysql -h mysql-service -u kodeuser -p'UserPassword123' kodedb
kubectl port-forward svc/mysql-service 3306:3306

# backup and restore
kubectl exec deploy/mysql-deployment -- sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" --all-databases' > backup.sql
kubectl exec -i deploy/mysql-deployment -- sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD"' < backup.sql
```

| Variable | Meaning |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Root password (**required**) |
| `MYSQL_DATABASE` | Database created at first start |
| `MYSQL_USER` / `MYSQL_PASSWORD` | Extra user with rights on `MYSQL_DATABASE` |
| `MYSQL_ALLOW_EMPTY_PASSWORD` | Allow an empty root password (tests only) |

These variables only take effect when initializing an **empty** data directory.

| Problem | Cause / fix |
|---|---|
| PVC `Pending` | No matching PV: align `storageClassName`, size, `accessModes` |
| `database is uninitialized and password option is not specified` | `MYSQL_ROOT_PASSWORD` missing: check Secret name and key |
| `--initialize specified but the data directory has files in it` | Data directory not empty (for example `lost+found` on its own filesystem): mount a subfolder with `subPath: mysql` |
| `CrashLoopBackOff` with permission errors | Volume permissions: `securityContext.fsGroup: 999` |
| App: `Access denied` | Wrong password/user, or Secret changed after first start (does not affect existing data) |
| App cannot reach DB | Check service name, namespace, selector, `kubectl get endpoints mysql-service` |
| Two pods block each other | Use `strategy: Recreate` |
| `Multi-Attach error` | RWO volume still bound to a pod on another node |
| Data gone after pod restart | No PVC or `emptyDir` used |

```yaml
volumeMounts:
  - name: mysql-storage
    mountPath: /var/lib/mysql
    subPath: mysql
```

A Deployment with `Recreate` is fine for **one** database instance. For several replicas with their own storage and stable names (replication, clusters) use a **StatefulSet** with `volumeClaimTemplates`.

### Day 67: Deploy the Guest Book App on Kubernetes

The **Guest Book** is a classic multi-tier example: a PHP frontend stores entries in Redis, which runs as **leader** (writes) and **followers** (reads). This follows the well-known example from the Kubernetes documentation. The images come from the Google samples registry: check that they are reachable in your environment. Lab names and ports may differ.

```text
Browser --> frontend (NodePort, 3 replicas)
              ├── writes --> redis-leader   (Service, 1 pod)
              └── reads  --> redis-follower (Service, 2 pods) <-- replicates from redis-leader
```

Redis leader:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-leader
  labels:
    app: redis
    role: leader
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
        role: leader
        tier: backend
    spec:
      containers:
        - name: leader
          image: redis:6.0.5
          resources:
            requests: { cpu: 100m, memory: 100Mi }
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis-leader
  labels:
    app: redis
    role: leader
    tier: backend
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
    role: leader
    tier: backend
```

Redis follower:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-follower
  labels:
    app: redis
    role: follower
    tier: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
        role: follower
        tier: backend
    spec:
      containers:
        - name: follower
          image: us-docker.pkg.dev/google-samples/containers/gke/gb-redis-follower:v2
          resources:
            requests: { cpu: 100m, memory: 100Mi }
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis-follower
  labels:
    app: redis
    role: follower
    tier: backend
spec:
  ports:
    - port: 6379
  selector:
    app: redis
    role: follower
    tier: backend
```

The follower connects to the leader via the DNS name `redis-leader`, so the **service name** must be exactly `redis-leader`.

> **Selectors:** the `matchLabels` of the two Redis deployments must not capture each other's pods. Check with `kubectl get pods --show-labels` that each deployment only manages its own pods. If in doubt, add `role` to the `matchLabels`.

Frontend:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
      tier: frontend
  template:
    metadata:
      labels:
        app: guestbook
        tier: frontend
    spec:
      containers:
        - name: php-redis
          image: us-docker.pkg.dev/google-samples/containers/gke/gb-frontend:v5
          env:
            - name: GET_HOSTS_FROM
              value: "dns"
          resources:
            requests: { cpu: 100m, memory: 100Mi }
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30009
  selector:
    app: guestbook
    tier: frontend
```

```bash
kubectl apply -f redis-leader.yaml -f redis-follower.yaml -f frontend.yaml
kubectl get deployments; kubectl get pods --show-labels; kubectl get svc; kubectl get endpoints
kubectl rollout status deployment/frontend

kubectl get nodes -o wide          # http://<NODE-IP>:30009
kubectl port-forward svc/frontend 8080:80

kubectl exec deploy/redis-leader -- redis-cli info replication
kubectl exec deploy/redis-leader -- redis-cli keys '*'
kubectl exec deploy/redis-follower -- redis-cli info replication
kubectl logs deploy/frontend

kubectl scale deployment/frontend --replicas=5
kubectl scale deployment/redis-follower --replicas=3
kubectl delete -f frontend.yaml -f redis-follower.yaml -f redis-leader.yaml
```

| Concept | Implementation |
|---|---|
| Multi-tier architecture | Frontend plus backend (Redis) |
| Service discovery via DNS | `redis-leader`, `redis-follower` as host names |
| Read/write split | Leader writes, followers read |
| Scaling | Frontend and followers scale independently |
| Labels and selectors | `app`, `role`, `tier` map pods to services |
| External access | NodePort service for the frontend only |

| Problem | Cause / fix |
|---|---|
| Frontend shows Redis errors | `redis-leader`/`redis-follower` service missing, wrong name, pods not `Ready` |
| `ImagePullBackOff` | Registry/tag not reachable: check image names |
| Entries lost after restart | Redis without a persistent volume (kept simple here) |
| Follower does not replicate | `redis-cli info replication`; can `redis-leader` be resolved? |
| Page unreachable | NodePort/firewall, `kubectl get endpoints frontend` |
| Deployments "steal" pods | Selectors overlap: make labels more specific |

### Day 68: Set Up a Jenkins Server

**Jenkins** is an open-source automation server for **CI/CD**: it builds, tests and delivers software automatically. It is written in Java and listens on port **8080** by default.

| Term | Meaning |
|---|---|
| Job / project | A configured task (freestyle, pipeline) |
| Pipeline | Build/deploy flow as code (`Jenkinsfile`) |
| Agent / node | Machine on which builds run |
| Plugin | Extension adding features (Git, Docker, Kubernetes, ...) |
| `JENKINS_HOME` | Data directory (`/var/lib/jenkins`) |
| Controller | The Jenkins server itself, which manages jobs |

Requirements: Java 17 or 21 (depends on the Jenkins version: check the docs), at least 2 GB RAM recommended, enough disk, port 8080 open.

**RHEL / Rocky / Alma:**

```bash
sudo dnf install -y fontconfig java-17-openjdk
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
sudo dnf install -y jenkins
sudo systemctl daemon-reload
sudo systemctl enable --now jenkins
```

**Debian / Ubuntu:**

```bash
sudo apt update && sudo apt install -y fontconfig openjdk-17-jre
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | \
    sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update && sudo apt install -y jenkins
sudo systemctl enable --now jenkins
```

Key file and repository URL change from time to time: check jenkins.io/doc/book/installing/linux before use.

**Docker:**

```bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 \
    -v jenkins_home:/var/jenkins_home --restart unless-stopped jenkins/jenkins:lts-jdk17
```

Status, firewall, logs:

```bash
systemctl status jenkins
sudo journalctl -u jenkins -f
ss -tulpn | grep 8080
sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload     # Ubuntu: sudo ufw allow 8080/tcp
```

**First-time setup in the browser:** open `http://<server-ip>:8080`, read the initial admin password, choose **Install suggested plugins**, create the first admin user, and confirm the Jenkins URL.

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
# Docker: docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

| Path | Content |
|---|---|
| `/var/lib/jenkins` | `JENKINS_HOME`: jobs, configuration, plugins, users |
| `/var/lib/jenkins/jobs/` | Job configurations and build history |
| `/var/lib/jenkins/plugins/` | Installed plugins |
| `/var/lib/jenkins/secrets/` | Secrets, initial password |
| `/var/log/jenkins/jenkins.log` | Log file |

Change the port or Java options with a systemd override:

```bash
sudo systemctl edit jenkins
```

```ini
[Service]
Environment="JENKINS_PORT=9090"
Environment="JAVA_OPTS=-Xms512m -Xmx1536m -Djava.awt.headless=true"
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart jenkins
```

First job (freestyle): **New Item** → name → **Freestyle project** → **Build Steps → Execute shell**: `echo "Hello from Jenkins"; hostname; date` → **Save** → **Build Now** → open build #1 → **Console Output**.

First pipeline:

```groovy
pipeline {
    agent any
    stages {
        stage('Build')  { steps { sh 'echo Building the application' } }
        stage('Test')   { steps { sh 'echo Testing the application' } }
        stage('Deploy') { steps { sh 'echo Deploying the application' } }
    }
}
```

In production run Jenkins behind Nginx/Apache with **HTTPS** and set the external URL under **Manage Jenkins → System → Jenkins URL**.

Backup: stop Jenkins, `sudo tar -czf jenkins-backup-$(date +%F).tar.gz /var/lib/jenkins`, start it again. The key parts are `config.xml`, `jobs/`, `users/`, `plugins/`, `secrets/` and `credentials.xml`.

| Problem | Cause / fix |
|---|---|
| Service does not start | `journalctl -u jenkins`: usually wrong Java version or port in use |
| `Job for jenkins.service failed` | Java missing or too old: `java -version` |
| Port 8080 in use | `ss -tulpn \| grep 8080`, set another port |
| Page unreachable | Firewall/security group, service not running |
| Initial password not found | `/var/lib/jenkins/secrets/initialAdminPassword`, Docker: container log |
| Low memory | Adjust `-Xmx`, add swap, enlarge the server |
| `No valid crumb` | The reverse proxy strips headers: check Jenkins URL and proxy config |
| Plugins cannot be loaded | No internet access/proxy: set the proxy under *Manage Jenkins → Plugins → Advanced* |

### Day 69: Install Jenkins Plugins

**Plugins** extend Jenkins (source control, build tools, notifications, cloud integration). Almost all Jenkins features come from plugins.

Via the web UI: **Manage Jenkins → Plugins → Available plugins** → search (`Git`, `Pipeline`, `Docker`) → tick → **Install** (or **Install after restart**) → optionally restart when no jobs are running.

| Tab | Content |
|---|---|
| Updates | Available updates for installed plugins |
| Available plugins | Plugins from the update center |
| Installed plugins | Installed plugins (enable, disable, uninstall) |
| Advanced settings | Proxy, manual upload (`.hpi`), update site |

| Plugin | Purpose |
|---|---|
| Git / GitHub / GitLab | Fetch code, webhooks |
| Pipeline | Pipelines as code (`Jenkinsfile`) |
| Credentials Binding | Use credentials safely in builds |
| SSH Agent | Use SSH keys in pipelines |
| Docker Pipeline | Docker in pipelines |
| Kubernetes | Build agents as pods in a cluster |
| Role-based Authorization Strategy | Role-based permissions (Day 70) |
| Matrix Authorization Strategy | Permission matrix |
| Email Extension / Slack Notification | Notifications |
| Timestamper | Timestamps in console output |
| Workspace Cleanup | Clean the workspace |
| Configuration as Code | Jenkins configuration in YAML |

**Command line (Jenkins CLI):**

```bash
wget http://localhost:8080/jnlpJars/jenkins-cli.jar
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN install-plugin git
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN install-plugin git workflow-aggregator -restart
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN list-plugins
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth admin:API_TOKEN safe-restart
```

Create an API token under your user (top right) → **Security** → **API Token** → **Add new Token**.

**Manually (`.hpi`/`.jpi`, also offline):** use *Plugins → Advanced settings → Deploy Plugin*, or copy the file:

```bash
sudo cp git.hpi /var/lib/jenkins/plugins/
sudo chown jenkins:jenkins /var/lib/jenkins/plugins/git.hpi
sudo systemctl restart jenkins
```

You must also install the dependencies yourself in that case.

**In a Docker image:**

```dockerfile
FROM jenkins/jenkins:lts-jdk17
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
```

`plugins.txt`:

```text
git:latest
workflow-aggregator:latest
credentials-binding:latest
role-strategy:latest
```

Restart: `http://<server>:8080/safeRestart` (waits for running builds), `http://<server>:8080/restart` (immediate), or `sudo systemctl restart jenkins`.

Update plugins from the *Updates* tab (back up `JENKINS_HOME` first). Disable or uninstall from *Installed plugins*; watch the dependencies, because other plugins may need the one you remove. If a plugin is not visible, check `ls /var/lib/jenkins/plugins/` and the log; new plugins often appear in job configuration only after a restart.

**Best practices:** install only what you need; watch security warnings; back up before updates; test in a separate instance; pin versions in `plugins.txt` for reproducible installs; replace unmaintained plugins.

| Problem | Cause / fix |
|---|---|
| List of available plugins is empty | No access to the update center: check internet/proxy, *Check now* |
| Installation fails | Missing dependencies or Jenkins too old: read the error |
| `Failed to load: ...` after restart | Incompatible plugin version: disable or update it |
| Jenkins will not start after an update | Remove the plugin from `plugins/` (`.jpi` and the folder of the same name), restart |
| `SSL` errors on loading | Proxy/certificate; check the server time (`timedatectl`) |
| Feature missing in a job | Restart needed, or plugin disabled |

### Day 70: Configure Jenkins User Access

Jenkins separates two things:

| Concept | Question | Setting |
|---|---|---|
| **Security realm** (authentication) | **Who** are you? | User database: Jenkins' own, LDAP, Active Directory, GitHub OAuth, ... |
| **Authorization** | **What** may you do? | Permission model: matrix, role-based, project-based, ... |

Configured under **Manage Jenkins → Security**.

**1. Security realm:** choose **Jenkins' own user database**. Enable **Allow users to sign up** only for tests. Create users under **Manage Jenkins → Users → Create User**.

**2. Authorization models**

| Model | Description |
|---|---|
| Anyone can do anything | No protection (tests only) |
| Logged-in users can do anything | Every logged-in user has full rights; optional: forbid anonymous read |
| Matrix-based security | Permissions per user/group in a table |
| Project-based Matrix Authorization Strategy | Global matrix **plus** extra permissions per job |
| Role-Based Strategy (plugin) | Roles with permissions, users assigned to roles |

**3. Matrix-based security:** *Manage Jenkins → Security → Authorization → Matrix-based security* → **Add user or group** (built-in groups include `authenticated` and `anonymous`) → tick permissions → **Save**.

> **First** add the admin user with **Administer**, or you lock yourself out.

| Area | Permission | Meaning |
|---|---|---|
| Overall | **Administer** | Full control |
| Overall | **Read** | View Jenkins and log in |
| Job | **Read** / **Build** / **Configure** | View / start / edit jobs |
| Job | **Create** / **Delete** / **Cancel** / **Workspace** | Create / delete jobs, cancel builds, read workspace |
| Run | **Delete** / **Update** | Manage build history |
| View | **Read** / **Configure** / **Create** | Views |
| Credentials | **View** / **Create** / **Update** | Manage credentials |
| Agent | **Connect** / **Configure** | Build agents |

Example: `admin` = Administer; `developer` = Overall/Read plus Job Read, Build, Cancel, Workspace; `viewer` = Overall/Read plus Job Read; `anonymous` = nothing.

**4. Role-Based Authorization Strategy:** install the **Role-based Authorization Strategy** plugin (Day 69) and choose **Role-Based Strategy** under *Authorization*. Then use **Manage Jenkins → Manage and Assign Roles**: define **global roles** (`admin`, `developer`, `viewer`) and **item roles** with **regex patterns** (`dev-.*`, `prod-.*`), and assign users to roles.

| Role | Type | Pattern | Permissions |
|---|---|---|---|
| `admin` | Global | n/a | all |
| `developer` | Global | n/a | Overall/Read |
| `dev-team` | Item | `dev-.*` | Build, Configure, Read, Workspace |
| `prod-readonly` | Item | `prod-.*` | Read |

**5. Per-project rights:** with **Project-based Matrix Authorization**, enable **Enable project-based security** in the job's *Configure* page and add rights per user.

**6. Further settings**

| Setting | Recommendation |
|---|---|
| Anonymous read access | Disable |
| CSRF protection (crumb issuer) | Keep enabled |
| Agent → controller security | Keep enabled |
| API token instead of password for scripts | Create one per user (user → Security) |
| HTTPS | Via a reverse proxy |
| Credentials | In the credentials store, never in job scripts |
| Controller | No builds on the controller (set built-in node executors to 0) |

External user management: **LDAP/Active Directory** (security realm → LDAP: server, base DN, bind user), **GitHub/GitLab OAuth** (plugin plus OAuth app), **SAML/OIDC** for single sign-on.

**Recover after a lockout:** temporarily switch security off.

```bash
sudo systemctl stop jenkins
sudo cp /var/lib/jenkins/config.xml /var/lib/jenkins/config.xml.bak
sudo vim /var/lib/jenkins/config.xml
# set <useSecurity>true</useSecurity> to false (and remove the authorizationStrategy/securityRealm blocks if needed)
sudo systemctl start jenkins
```

Then reconfigure security properly under **Manage Jenkins → Security** right away.

Test with a test user in a private window: do *Build Now*, *Configure* and the menus match the role? As an **anonymous** user, `http://<server>:8080` should demand a login.

| Problem | Cause / fix |
|---|---|
| User sees no jobs | **Overall: Read** and **Job: Read** missing |
| `Access Denied` / missing `Overall/Read` | User not listed in the matrix |
| User cannot build | **Job: Build** missing |
| No admin access after a change | Admin not given **Administer**: use the recovery above |
| Roles have no effect | Wrong authorization strategy selected, regex does not match |
| User missing from the list | Not created yet, or never logged in |
| Script access fails (`403`) | Use an API token instead of a password; mind CSRF |

**Part 10 cheat sheet**

| Topic | Key points |
|---|---|
| Fix a Python app | `get pods,svc,endpoints`, `describe`, `logs --previous`, `0.0.0.0`, align ports |
| Redis | `redis-cli ping`, port 6379, ConfigMap for `redis.conf`, volume on `/data` |
| MySQL | Secret + PV/PVC + Deployment (`Recreate`) + Service, port 3306, `subPath` for `lost+found` |
| Guest Book | Frontend (NodePort) + Redis leader/follower, DNS names as hosts |
| Jenkins server | Java, repo, `systemctl enable --now jenkins`, port 8080, `initialAdminPassword` |
| Jenkins plugins | *Manage Jenkins → Plugins*, `jenkins-cli.jar install-plugin`, `safeRestart` |
| Jenkins access | Security realm + authorization, matrix or role-based, add the admin first |

| | Redis (Day 65) | MySQL (Day 66) |
|---|---|---|
| Port | 6379 | 3306 |
| Purpose | Cache, sessions, queue | Relational data |
| Persistence | Optional (RDB/AOF) | **Required** (PVC) |
| Credentials | `requirepass` via Secret | Root/user password via Secret |
| Deployment strategy | Default | `Recreate` with an RWO volume |
| Test | `redis-cli ping` | `mysql -u ... -e "SHOW DATABASES;"` |

| Jenkins path / URL | Meaning |
|---|---|
| `/var/lib/jenkins` | Data directory `JENKINS_HOME` |
| `/var/lib/jenkins/secrets/initialAdminPassword` | First admin password |
| `/var/log/jenkins/jenkins.log` | Log file |
| `http://<server>:8080/safeRestart` | Safe restart |
| `http://<server>:8080/jnlpJars/jenkins-cli.jar` | CLI client |

---

## Part 11: Jenkins CI/CD (Days 71-77)

Package installation jobs, parameterized builds, scheduled jobs, a database backup job, agents, project security and a deploy pipeline.

Host names, users, paths and job names are examples. Passwords belong in the **Jenkins credentials store**, never in job scripts or Git.

### Day 71: Configure a Jenkins Job for Package Installation

A Jenkins job can install packages on the Jenkins server or on a **target server**. This is the classic first step with a **freestyle job**.

**Variant A: install on the Jenkins server itself.** The `jenkins` user needs `sudo` **without a password prompt**, but **only for the required commands**:

```bash
sudo visudo -f /etc/sudoers.d/jenkins
```

```text
jenkins ALL=(ALL) NOPASSWD: /usr/bin/dnf install -y *, /usr/bin/apt-get install -y *
```

Do not grant `NOPASSWD: ALL`: every job could then run arbitrary root commands. Test with `sudo -u jenkins sudo -n dnf install -y httpd`.

Job: **New Item** → `install-httpd` → **Freestyle project** → **Build Steps → Execute shell**:

```bash
#!/bin/bash
set -e
if rpm -q httpd >/dev/null 2>&1; then
    echo "httpd is already installed"
else
    sudo dnf install -y httpd
fi
sudo systemctl enable --now httpd
systemctl is-active httpd
```

Save, **Build Now**, check **Console Output** for `Finished: SUCCESS`.

**Variant B: install on a remote server over SSH.** Create a key for the `jenkins` user and copy it to the target:

```bash
sudo -u jenkins ssh-keygen -t ed25519 -f /var/lib/jenkins/.ssh/id_ed25519 -N ""
sudo -u jenkins ssh-copy-id deploy@app-server
sudo -u jenkins ssh deploy@app-server hostname        # test
```

Better: store the key in the credentials store (*Manage Jenkins → Credentials → Add Credentials → SSH Username with private key*) and use the **SSH Agent** plugin:

```bash
# Build step "Execute shell" with the build environment "SSH Agent" selected
ssh -o StrictHostKeyChecking=accept-new deploy@app-server \
    "sudo dnf install -y httpd && sudo systemctl enable --now httpd"
```

Alternative: the **Publish Over SSH** plugin (configure servers under *Manage Jenkins → System*, then use *Send files or execute commands over SSH* in the job).

**As a pipeline:**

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

| Problem | Cause / fix |
|---|---|
| `sudo: a terminal is required` / `a password is required` | `NOPASSWD` rule missing or does not match the command |
| `Permission denied (publickey)` | Key not on the target, wrong user |
| `Host key verification failed` | Connect once or use `StrictHostKeyChecking=accept-new` |
| Job `FAILURE` despite "success" | Last command returns non-zero: use `set -e` and check exit codes |
| `dnf: command not found` | Wrong package manager for the distribution |
| Job hangs | A command waits for input: use `-y` |

### Day 72: Jenkins Parameterized Builds

**Parameters** let you adapt a job at every start. One job can serve many cases (different packages, environments, versions).

Freestyle: job → **Configure** → **This project is parameterized** → **Add Parameter**.

| Type | Use |
|---|---|
| String | Free text (package name, version) |
| Choice | Drop-down list (`dev`, `staging`, `prod`) |
| Boolean | Yes/no switch |
| Text | Multi-line text |
| Password | Secret value (masked) |
| File | Upload a file at start |
| Run | Pick a build of another job |
| Credentials | Pick existing credentials |

Parameters are **environment variables** in shell steps:

```bash
echo "Environment: $ENVIRONMENT"
echo "Package:     $PACKAGE_NAME"

if [ "$RESTART_SERVICE" = "true" ]; then
    sudo systemctl restart "$PACKAGE_NAME"
fi
sudo dnf install -y "$PACKAGE_NAME"
```

Always quote parameters so spaces and special characters do not break the command.

**In a pipeline:**

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'PACKAGE_NAME', defaultValue: 'httpd', description: 'Package to install')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
        booleanParam(name: 'ENABLE_SERVICE', defaultValue: true, description: 'Enable the service')
        password(name: 'API_TOKEN', defaultValue: '', description: 'Token (optional)')
    }
    stages {
        stage('Install') {
            steps {
                echo "Installing ${params.PACKAGE_NAME} in ${params.ENVIRONMENT}"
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

On the **first run** of a pipeline with `parameters {}` Jenkins shows no form yet: the parameters are registered by that run. After it, **Build with Parameters** appears.

Start a job by URL or API:

```bash
curl -X POST http://jenkins:8080/job/install-package/build --user admin:API_TOKEN
curl -X POST "http://jenkins:8080/job/install-package/buildWithParameters?PACKAGE_NAME=nginx&ENVIRONMENT=dev" \
    --user admin:API_TOKEN
```

**Security:** validate values (free text can lead to **command injection** if it reaches a shell unchecked), prefer **Choice** over free text, pass secrets as **Password/Credentials** parameters, and never `echo` them.

| Problem | Cause / fix |
|---|---|
| Variable is empty | Parameter name misspelled (case) |
| Only "Build Now", no form | Job not marked parameterized, or the pipeline has not run once |
| Value with spaces breaks the command | Quote it: `"$PARAM"` |
| Boolean comparison fails | In shell the value is the **string** `"true"`/`"false"` |
| `buildWithParameters` returns 403 | Missing rights or wrong API token |

### Day 73: Jenkins Scheduled Jobs

Jenkins can start jobs **periodically** (like cron) or regularly **check source code** for changes. Configure it under **Build Triggers → Build periodically**.

```text
MINUTE  HOUR  DAY  MONTH  WEEKDAY
0-59    0-23  1-31 1-12   0-7 (0 and 7 = Sunday)
```

| Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/15 * * * *` | Every 15 minutes |
| `H/15 * * * *` | Every 15 minutes, start minute distributed by hash |
| `H * * * *` | Once per hour at a fixed pseudo-random minute |
| `0 2 * * *` | Daily at exactly 02:00 |
| `H 2 * * *` | Daily sometime between 02:00 and 02:59 |
| `H 9-17/2 * * 1-5` | Weekdays, every 2 hours between 9 and 17 |
| `H 0 1 * *` | Monthly on the 1st after midnight |
| `@daily`, `@hourly`, `@weekly`, `@monthly` | Shortcuts (also hash-distributed) |

**Why `H`?** With `0 2 * * *` many jobs start at the same moment and load the server. `H` spreads start times evenly based on the job name. When you save, Jenkins shows when the job would last and next run.

**Poll SCM** checks regularly for **new commits** and builds **only if** there are any (for example `H/5 * * * *`).

| | Build periodically | Poll SCM |
|---|---|---|
| Triggers | **Always** at the given time | Only on **changes** in the repository |
| Use | Backups, reports, cleanup | Simple CI without webhooks |

A **webhook** (GitHub/GitLab/Gitea calls Jenkins on push) is better than polling: faster and cheaper.

In a pipeline:

```groovy
pipeline {
    agent any
    triggers {
        cron('H 2 * * *')                 // nightly
        // pollSCM('H/5 * * * *')         // or check for changes
    }
    stages {
        stage('Job') {
            steps { sh 'date; echo "Scheduled run"' }
        }
    }
}
```

Time zones inside the schedule:

```text
TZ=Europe/Berlin
H 2 * * *
```

Other triggers: **Build after other projects are built**, **Trigger builds remotely** (URL with token), **GitHub hook trigger**, and `triggers {}` in a Jenkinsfile.

Verify: `timedatectl` and `date` on the server; the **Build History** shows `Started by timer`; the **Git Polling Log** shows SCM checks; *Manage Jenkins → System Log*.

| Problem | Cause / fix |
|---|---|
| Job does not run at the expected time | `H` shifts the time, server time zone (UTC?) |
| Syntax warning on save | Wrong number of fields or values |
| Poll SCM never builds | No new commits, wrong branch, missing credentials |
| Many jobs start together | Switch to `H` |
| Missed runs after a restart | Jenkins must be running; missed runs are not made up |

### Day 74: Jenkins Database Backup Job

A Jenkins job can create **regular database backups** and copy them to a **backup server**. It combines a schedule (Day 73), credentials and SSH.

```text
Schedule (daily) -> mysqldump -> compress -> copy to the backup server -> delete old backups
```

Credentials (*Manage Jenkins → Credentials*): **Username with password** (ID `db-backup`) for the database and **SSH Username with private key** (ID `backup-ssh`) for the backup server. Create a database user with **minimal rights**:

```sql
CREATE USER 'backup'@'%' IDENTIFIED BY 'BackupPassword123';
GRANT SELECT, SHOW VIEW, LOCK TABLES, TRIGGER, EVENT, PROCESS ON *.* TO 'backup'@'%';
FLUSH PRIVILEGES;
```

**Freestyle job:** Build environment **Use secret text(s) or file(s)** → *Username and password (separated)* with variables `DB_USER`, `DB_PASS`; **Build periodically** `H 1 * * *`; **Execute shell**:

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

# do not pass the password on the command line
export MYSQL_PWD="$DB_PASS"
mysqldump -h "$DB_HOST" -u "$DB_USER" --single-transaction --routines --triggers "$DB_NAME" \
    | gzip > "$BACKUP_DIR/$FILE"
unset MYSQL_PWD

test -s "$BACKUP_DIR/$FILE"                         # file must not be empty
scp "$BACKUP_DIR/$FILE" "$BACKUP_HOST:/backups/db/"
find "$BACKUP_DIR" -name "${DB_NAME}_*.sql.gz" -mtime +7 -delete

echo "Backup successful: $FILE"
```

`set -euo pipefail` makes a failed `mysqldump` mark the job as **FAILURE** instead of silently producing an empty file.

**As a pipeline:**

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
        success { echo 'Backup finished' }
        failure { echo 'Backup FAILED' }      // add e-mail/Slack notification here
    }
}
```

Other databases:

```bash
PGPASSWORD="$DB_PASS" pg_dump -h db-server -U "$DB_USER" appdb | gzip > backup.sql.gz      # PostgreSQL
mongodump --uri="mongodb://$DB_USER:$DB_PASS@db-server/appdb" --archive=backup.archive --gzip   # MongoDB
```

**A backup is only valid if a restore works:** `gunzip -c appdb_2026-12-01_01-00.sql.gz | mysql -u root -p appdb_test`.

Best practices: credentials only via the store; a backup user with read rights; copy backups to **another location**; define a **retention period** and delete old backups; **check success** (file size, exit code) and **notify** on failure; test restores regularly; limit old builds (*Discard old builds*); consider encrypting backups (`gpg`, `openssl`).

| Problem | Cause / fix |
|---|---|
| `mysqldump: command not found` | Client package missing on the executing node |
| `Access denied` | Wrong user, password or host permission |
| Empty file (0 bytes) | Pipe failure: `set -o pipefail`, `test -s` |
| `Permission denied (publickey)` on `scp` | Check the SSH credential and target user |
| Password visible in the console log | Never `echo` it; `withCredentials` masks only exact matches |
| Job does not start automatically | Check the trigger (Day 73) and Jenkins time zone |
| Disk fills up | Retention, `find ... -delete`, *Discard old builds* |

### Day 75: Jenkins Slave Nodes (Agents)

The Jenkins **controller** should not run builds itself. **Agents** (formerly "slave nodes") are other machines where builds run. This adds **scale, isolation and different environments** (Linux, Windows, special tools). Jenkins now says **node/agent**; course material uses both terms.

```text
Controller (Jenkins server) --connects--> Agent 1 (Linux, label: linux)
                            --connects--> Agent 2 (Docker, label: docker)
```

Agent requirements: **Java** (ideally the same major version as the controller), a user such as `jenkins` with a work directory, network access (SSH port 22 from the controller, or outbound to the controller for inbound agents), and the tools the jobs need (git, docker, mysql client, ...).

```bash
sudo dnf install -y java-17-openjdk git
sudo useradd -m -s /bin/bash jenkins
sudo mkdir -p /opt/jenkins-agent && sudo chown jenkins:jenkins /opt/jenkins-agent

# on the controller
sudo -u jenkins ssh-keygen -t ed25519 -f /var/lib/jenkins/.ssh/id_ed25519 -N ""
sudo -u jenkins ssh-copy-id jenkins@agent01
sudo -u jenkins ssh jenkins@agent01 "java -version"
```

Add the key as an **SSH Username with private key** credential (user `jenkins`).

**Create the node:** *Manage Jenkins → Nodes → New Node*.

| Field | Example | Meaning |
|---|---|---|
| Node name | `agent01` | Unique name |
| Type | Permanent Agent | Long-lived machine |
| Number of executors | `2` | Parallel builds (roughly CPU cores) |
| Remote root directory | `/opt/jenkins-agent` | Work directory on the agent |
| Labels | `linux docker` | Tags used to assign jobs |
| Usage | Only build jobs with label expressions matching this node | Only matching jobs |
| Launch method | Launch agents via SSH | Controller opens the connection |
| Host / Credentials | `agent01` / SSH credential | Target and login |
| Host Key Verification Strategy | Known hosts file / Manually trusted | Protects against man-in-the-middle |

After **Save**, the status should show *In sync*. Details and errors: node → **Log**.

**Inbound agent** (the agent connects to the controller; useful behind firewalls or on Windows): create the node with **Launch agent by connecting it to the controller**. The node page shows the command and **secret**:

```bash
curl -sO http://jenkins:8080/jnlpJars/agent.jar
java -jar agent.jar -url http://jenkins:8080/ -secret <SECRET> -name agent01 -webSocket -workDir /opt/jenkins-agent
```

Run it as a systemd service:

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

**Assign jobs to an agent.** Freestyle: **Configure → General → Restrict where this project can be run** → label (`linux && docker`). Pipeline:

```groovy
pipeline {
    agent { label 'linux && docker' }
    stages {
        stage('Info') { steps { sh 'hostname; whoami; pwd' } }
    }
}
```

```groovy
pipeline {
    agent none
    stages {
        stage('Build')  { agent { label 'linux' }  steps { sh 'make build' } }
        stage('Deploy') { agent { label 'deploy' } steps { sh './deploy.sh' } }
    }
}
```

The console log shows `Running on agent01 in /opt/jenkins-agent/workspace/...`.

Management: view or disconnect nodes under *Manage Jenkins → Nodes*; **Mark this node temporarily offline**; see executor load on the start page; set the **Built-In Node** executors to `0` to keep builds off the controller.

| Problem | Cause / fix |
|---|---|
| Node offline, `Connection refused` | SSH service/firewall on the agent, wrong host/port |
| `Permission denied (publickey)` | Wrong key or user in the credential |
| `Host key verification failed` | Adjust the strategy or add the host to `known_hosts` |
| `java: command not found` | Install Java on the agent |
| Remote root directory not writable | Make `jenkins` the owner |
| Job waits in the queue | No free node with a matching label: check labels and the *Usage* setting |
| Inbound agent disconnects | Wrong secret, network/WebSocket, service not permanent |
| Tool missing in a job | Install it on the agent (git, docker, mysql, ...) |

### Day 76: Jenkins Project Security

Besides global security (Day 70) you can set rights **per project**: who may see, build or change which job.

**Project-based matrix permissions:**

1. *Manage Jenkins → Security → Authorization → **Project-based Matrix Authorization Strategy***
2. Set global rights: admin with **Administer**, normal users only **Overall/Read**
3. In the job: **Configure → General → Enable project-based security**
4. **Add user or group** and tick job rights: **Read**, **Build**, **Configure**, **Cancel**, **Workspace**, **Delete**

| User | Global rights | Rights on job `deploy-prod` |
|---|---|---|
| `admin` | Administer | all |
| `alice` (developer) | Overall/Read | Job: Read, Build, Cancel, Workspace |
| `bob` (tester) | Overall/Read | Job: Read |
| `anonymous` | none | none |

The matrix checks the **sum** of global and project rights. **Inherit permissions from parent ACL** controls whether global rights also apply.

**Alternative: roles with patterns.** The **Role-based Authorization Strategy** plugin (Day 70) protects jobs by **name pattern** (for example `prod-.*` only for the release team). This scales better than configuring each job.

**Folders as a security boundary.** With the **Folders** plugin, group jobs and assign rights **per folder**. Credentials can also be defined **at folder level** and are then only usable by jobs in that folder.

**Using credentials safely:**

```groovy
withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) {
    sh 'curl -H "Authorization: Bearer $TOKEN" https://api.example.com/deploy'
}
```

Values are **masked** in the console log (`****`). Use **single quotes** in the `sh` block so the shell, not Groovy, expands the variable. Credential scopes: **Global**, **System**, **folder/project**. Give the *Credentials/View* and *Use* rights only to the groups that need them.

**Pipeline security**

| Topic | Recommendation |
|---|---|
| Script security / sandbox | Scripts run in a sandbox. Unapproved methods are blocked and must be reviewed by admins |
| Jenkinsfile in the repository | Review changes through pull requests |
| Pull-request builds | Provide no secrets to builds from forks |
| Agent → controller security | Keep enabled |
| Builds on the controller | Avoid (executors `0`) |
| Shell injection | Do not paste parameters unchecked into `sh "..."` |

More per-job hardening: **Discard old builds**, **Do not allow concurrent builds**, **Disable this project**, throttling, and the *Audit Trail* plugin.

Verify with a test user in a private window (compare *Build* and *Configure* menu entries); as an **anonymous** user no jobs should be visible. Jobs without matching rights do not appear in the list.

| Problem | Cause / fix |
|---|---|
| Job invisible to a user | **Overall/Read** or **Job/Read** missing |
| *Build Now* button missing | **Job/Build** not granted |
| Project rights have no effect | Wrong authorization strategy (not *Project-based Matrix*) |
| Credential not in the selection | Scope/folder does not match, **Use** right missing |
| Script blocked: `RejectedAccessException` | Sandbox blocks a method: an admin reviews it under *In-process Script Approval* |
| Admin locked out | Recovery via `config.xml` (see Day 70) |

### Day 77: Jenkins Deploy Pipeline

A **deploy pipeline** automates the path from source code to the running application: **Checkout → Build → Test → Deploy → Verify**. It lives as a **Jenkinsfile** in the repository.

| Type | Property |
|---|---|
| Declarative | Structured (`pipeline { ... }`), recommended |
| Scripted | Free-form Groovy (`node { ... }`), more flexible, more complex |

Example: deliver a static website from Git to a web server:

```groovy
pipeline {
    agent any

    parameters {
        choice(name: 'BRANCH', choices: ['main', 'develop'], description: 'Branch to deploy')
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
                sh 'test -f index.html'              // simple check
                sh 'echo "Tests passed"'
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
            steps { sh 'curl -fsS http://app-server | head -5' }
        }
    }

    post {
        success { echo "Deployment successful (${params.BRANCH})" }
        failure { echo 'Deployment failed' }
        always  { cleanWs() }
    }
}
```

**Set it up in Jenkins:** **New Item** → `deploy-website` → **Pipeline**. Under **Pipeline → Definition** choose **Pipeline script** (paste code, for testing) or **Pipeline script from SCM** (recommended): SCM `Git`, repository URL, credentials, branch, **Script Path** `Jenkinsfile`. **Save** → **Build with Parameters** and watch the **Stage View** or **Console Output**.

**Trigger automatically:** `triggers { pollSCM('H/5 * * * *') }`, or better a **webhook** from the Git server to Jenkins (the URL depends on your Git server and the plugin).

**Approval before production:**

```groovy
stage('Approval') {
    when { branch 'main' }
    steps {
        input message: 'Deploy to production?', ok: 'Yes, deploy', submitter: 'release-team'
    }
}
```

**Docker and Kubernetes (overview):**

```groovy
stage('Build image') {
    steps { sh 'docker build -t registry.example.com/team/app:${BUILD_NUMBER} .' }
}
stage('Push image') {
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
stage('Deploy to Kubernetes') {
    steps {
        sh '''
            kubectl set image deployment/app app=registry.example.com/team/app:${BUILD_NUMBER}
            kubectl rollout status deployment/app --timeout=120s
        '''
    }
}
```

Roll back automatically on failure: `post { failure { sh 'kubectl rollout undo deployment/app' } }`.

| Element | Purpose |
|---|---|
| `stages` / `stage` | Sections of the pipeline |
| `steps` | The actual commands |
| `agent` | Where it runs (`any`, `label`, `docker`, `none`) |
| `environment` | Environment variables |
| `parameters` | Input parameters |
| `when` | Conditional execution (branch, expression) |
| `parallel` | Run stages in parallel |
| `post` | Actions after the run (`always`, `success`, `failure`, `unstable`) |
| `options` | Timeout, retries, history limits |
| `input` | Manual approval |
| `tools` | Provided tools (JDK, Maven) |

```groovy
stage('Tests') {
    parallel {
        stage('Unit')        { steps { sh 'make unit-test' } }
        stage('Integration') { steps { sh 'make integration-test' } }
    }
}
```

Best practices: version the **Jenkinsfile**; make builds **idempotent**; always **verify** after deployment; prepare a **rollback**; credentials only via the store; builds on **agents**; set **timeouts** and `disableConcurrentBuilds()`; **notify** on failure; archive artifacts with `archiveArtifacts artifacts: 'dist/**', fingerprint: true`.

| Problem | Cause / fix |
|---|---|
| `WorkflowScript: ... unexpected token` | Groovy/syntax error: check brackets and quotes, use the *Pipeline Syntax* generator |
| Parameters do not appear | Run the pipeline once so `parameters {}` is registered |
| `git` checkout fails | URL, branch, credentials or network access |
| `Permission denied (publickey)` on deploy | `sshagent` credential or target user wrong |
| `rsync: command not found` | Install on the agent **and** the target server |
| `Host key verification failed` | `known_hosts` or `StrictHostKeyChecking=accept-new` |
| Variable not replaced in `sh` | Groovy vs. shell: `"..."` expands Groovy variables, `'''...'''` leaves it to the shell |
| `docker: command not found` / permissions | Install Docker on the agent, put `jenkins` in the `docker` group |
| Pipeline hangs at `input` | Waiting for approval: open the build and confirm, or add a timeout |
| Deployed but the site is old | Wrong target path or cache: add a *Verify* stage |

**Part 11 cheat sheet**

| Topic | Key points |
|---|---|
| Package job | `sudo` only for needed commands (`NOPASSWD`), SSH credential, `set -e`, idempotent |
| Parameters | `string`, `choice`, `booleanParam`, `password`; `$PARAM` / `params.PARAM`, `buildWithParameters` |
| Schedules | `H/15 * * * *`, `H 2 * * *`, `pollSCM`, `triggers { cron() }`, webhook preferred |
| DB backup | `mysqldump` + `gzip`, credentials, `scp`, `find -mtime -delete`, test the restore |
| Agents | Java + SSH, labels, `agent { label '...' }`, executors, built-in node = 0 |
| Project security | Project-based matrix, role strategy with patterns, folders, `withCredentials` |
| Deploy pipeline | `Jenkinsfile`, stages, `sshagent`, `input`, `post`, verify and roll back |

| Goal | Jenkins cron expression |
|---|---|
| Every 5 minutes (spread) | `H/5 * * * *` |
| Hourly | `H * * * *` |
| Nightly | `H 2 * * *` |
| Weekday mornings | `H 8 * * 1-5` |
| Weekly on Sunday | `H 3 * * 0` |
| Monthly | `H 4 1 * *` |

| | Freestyle | Pipeline |
|---|---|---|
| Configuration | Web UI | Code (`Jenkinsfile`) |
| Versioning | Hard | **Git** |
| Complex flows | Limited | **Strong** (stages, parallel, conditions) |
| Reuse | Low | Shared libraries |
| Use | Simple, quick tasks | **Standard** for CI/CD |

**Debug order in Jenkins:** read the **Console Output** (the first error, not the last) → check which **node** ran the build (`Running on ...`) and its tools and permissions → check **credentials** and scopes → reproduce the command by hand as the `jenkins` user (`sudo -u jenkins ...`) → read the **Jenkins log** (*Manage Jenkins → System Log*, `journalctl -u jenkins`) → use **Pipeline Syntax** and *Replay* to test changes quickly.

---

## Part 12: Jenkins Pipelines and Ansible (Days 78-84)

Conditional pipelines, deployment jobs, chained builds and multistage pipelines, followed by Ansible inventories, playbooks and copying data.

Host names, users, paths and job names are examples. Keep credentials in the Jenkins credentials store or in **Ansible Vault**, never in plain text in a repository.

### Day 78: Jenkins Conditional Pipeline

Not every stage should run on every build. **Conditions** control **when** a step runs, for example deploy only on `main` or only when a parameter is set.

```groovy
pipeline {
    agent any
    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run tests')
    }
    stages {
        stage('Test') {
            when { expression { params.RUN_TESTS } }
            steps { sh 'echo "Tests running"' }
        }
        stage('Deploy Dev') {
            when { expression { params.ENVIRONMENT == 'dev' } }
            steps { sh 'echo "Deploy to DEV"' }
        }
        stage('Deploy Prod') {
            when {
                allOf {
                    branch 'main'
                    expression { params.ENVIRONMENT == 'prod' }
                }
            }
            steps {
                input message: 'Deploy to production?'
                sh 'echo "Deploy to PROD"'
            }
        }
    }
}
```

| `when` condition | Meaning |
|---|---|
| `branch 'main'` | Only on this branch (multibranch pipelines) |
| `environment name: 'DEPLOY', value: 'yes'` | Environment variable has a value |
| `expression { ... }` | Any Groovy expression that returns `true` |
| `not { ... }` | Negation |
| `allOf { ... }` | **All** conditions must hold (AND) |
| `anyOf { ... }` | **At least one** must hold (OR) |
| `changeset 'src/**'` | Only if matching files changed |
| `tag 'release-*'` | Only for a matching Git tag |
| `triggeredBy 'TimerTrigger'` | Only when started by a timer/user/SCM |
| `buildingTag()` | The build runs for a tag |
| `equals expected: 'x', actual: y` | Equality check |

```groovy
when { anyOf { branch 'main'; branch 'release/*' } }
when { not { environment name: 'SKIP_DEPLOY', value: 'true' } }
when { beforeAgent true; branch 'main' }       // evaluate before allocating the agent
```

`beforeAgent true` saves resources: the agent is only reserved when the condition holds.

**if/else needs a `script {}` block** inside `steps`:

```groovy
stage('Deploy') {
    steps {
        script {
            if (params.ENVIRONMENT == 'prod') {
                echo 'Production: deploy carefully'
            } else if (params.ENVIRONMENT == 'staging') {
                echo 'Staging'
            } else {
                echo 'Dev'
            }
        }
    }
}
```

Shell conditions work as usual (`if [ -f ... ]; then ...; else exit 1; fi`).

**Control the build result:**

```groovy
script {
    def rc = sh(script: './run-checks.sh', returnStatus: true)
    if (rc == 0) {
        echo 'OK'
    } else if (rc == 2) {
        unstable('Warnings found')          // yellow build (UNSTABLE)
    } else {
        error('Checks failed')              // red build (FAILURE)
    }
}
```

| Status | Meaning |
|---|---|
| `SUCCESS` | All good |
| `UNSTABLE` | Build finished with problems (for example failed tests) |
| `FAILURE` | Build failed |
| `ABORTED` | Cancelled manually or by timeout |

**Error handling:**

```groovy
stage('Optional') {
    steps {
        catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
            sh './optional-step.sh'         // a failure must not fail the build
        }
    }
}

script {
    try {
        sh './deploy.sh'
    } catch (err) {
        echo "Error: ${err}"
        currentBuild.result = 'FAILURE'
        throw err
    }
}

retry(3) { sh './flaky-step.sh' }
timeout(time: 5, unit: 'MINUTES') { sh './long-step.sh' }
```

`post` conditions: `always`, `success`, `failure`, `unstable`, `changed` (status differs from the previous build), `fixed` (repaired again).

| Problem | Cause / fix |
|---|---|
| Stage skipped (grey) | The `when` condition is false: print the values with `echo` |
| `branch` has no effect | Only works in **multibranch** pipelines; otherwise use `env.BRANCH_NAME`/`expression` |
| `params.X` is `null` | The pipeline never ran with `parameters {}`, or the name is wrong |
| String comparison fails | Boolean vs. string: `params.FLAG == 'true'` for a string parameter, `params.FLAG` for `booleanParam` |
| `if` outside `script` | Syntax error: use `script { }` |
| `NotSerializableException` | Avoid non-serializable objects (for example matchers) in `script` blocks |

### Day 79: Jenkins Deployment Job

A **deployment job** brings a new version of an application to the **target server**. For a website: fetch code from Git, put it on the web server, verify.

```text
Git repository --> Jenkins job --> web server (/var/www/html) --> HTTP verification
```

**Variant A: `git pull` on the web server.** The webroot is a clone of the repository; the job updates it over SSH.

```bash
# preparation on the web server
sudo git clone https://git.example.com/team/website.git /var/www/html
sudo chown -R deploy:deploy /var/www/html
git config --global --add safe.directory /var/www/html
```

Freestyle job, build step **Execute shell** (with an *SSH Agent* credential):

```bash
#!/bin/bash
set -e
ssh -o StrictHostKeyChecking=accept-new deploy@app-server \
    "cd /var/www/html && git fetch --all && git checkout main && git pull origin main"
curl -fsS -o /dev/null -w "HTTP status: %{http_code}\n" http://app-server/
```

**Variant B: deliver files with `rsync`:**

```bash
rsync -avz --delete -e "ssh -o StrictHostKeyChecking=accept-new" \
    --exclude '.git' --exclude 'Jenkinsfile' \
    "$WORKSPACE/" deploy@app-server:/var/www/html/
```

**Variant C: the Publish Over SSH plugin.** Configure the server under *Manage Jenkins → System → Publish over SSH*. In the job use **Post-build Actions → Send build artifacts over SSH** with source files `**/*`, remote directory `/var/www/html` and exec command `sudo systemctl reload httpd`.

**As a pipeline:**

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Branch to deploy')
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
        failure { echo 'Deployment failed' }
    }
}
```

**Rollback:** `ssh deploy@app-server "cd /var/www/html && git checkout v1.4.2"`. Give the job a `VERSION` parameter (tag/commit) so earlier versions can be redeployed at any time.

**Versioned releases with a symlink (no downtime):**

```bash
RELEASE=/var/www/releases/$(date +%Y%m%d%H%M%S)
ssh deploy@app-server "mkdir -p $RELEASE"
rsync -az ./ deploy@app-server:$RELEASE/
ssh deploy@app-server "ln -sfn $RELEASE /var/www/current"
```

A rollback then simply points the symlink to the previous folder.

Best practices: a **dedicated deploy user** with minimal rights (no root); **idempotent** deployments; **verify** after deploying; prepare **rollback**; prevent **concurrent deployments** (`disableConcurrentBuilds()`); prefer `reload` over `restart`; **notify** on success or failure.

| Problem | Cause / fix |
|---|---|
| `Permission denied (publickey)` | SSH credential or target user wrong |
| `fatal: detected dubious ownership` | `git config --global --add safe.directory <path>` |
| `Permission denied` writing to the webroot | Ownership/permissions of the webroot for the deploy user |
| `sudo: a password is required` | Allow only `systemctl reload httpd` with `NOPASSWD` |
| Page shows old content | Wrong directory, browser/proxy cache, SELinux context (`restorecon -Rv /var/www/html`) |
| `403 Forbidden` after deployment | File permissions (`644`/`755`) or SELinux context |
| `rsync: command not found` | Install it on the Jenkins agent **and** the target server |

### Day 80: Jenkins Chained Builds

**Chained builds** link several jobs: after the **upstream** job finishes it starts a **downstream** job, for example *Build → Test → Deploy*.

```text
build-app --(on success)--> test-app --(on success)--> deploy-app
(upstream)                  (downstream/upstream)      (downstream)
```

**Variant 1: "Build other projects"** (post-build action in the upstream job). Job `build-app` → **Configure → Post-build Actions → Build other projects**: projects `test-app`, **Trigger only if build is stable**. Alternatives: *even if unstable* or *even if fails*.

**Variant 2: "Build after other projects are built"** (trigger in the downstream job). Job `test-app` → **Build Triggers → Build after other projects are built** → `build-app`. Both variants produce the same chain; the configuration just lives in a different place.

**Variant 3: pass parameters** (Parameterized Trigger plugin). In the upstream job: **Post-build Actions → Trigger parameterized build on other projects**: project `deploy-app`, trigger when **Stable**, predefined parameters `VERSION=${BUILD_NUMBER}` and `ENVIRONMENT=staging`, optionally the current build parameters.

**Variant 4: the `build` step in a pipeline:**

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { sh 'echo "Build the application"' }
        }
        stage('Test') {
            steps { build job: 'test-app', wait: true, propagate: true }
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

| Option | Meaning |
|---|---|
| `wait: true` | Wait until the downstream job finishes |
| `wait: false` | Start it and continue immediately (fire and forget) |
| `propagate: true` | A failed downstream job fails this job too |
| `propagate: false` | The result is ignored |

**Pass artifacts** between jobs:

```groovy
// upstream
archiveArtifacts artifacts: 'dist/**', fingerprint: true
// downstream (Copy Artifact plugin)
copyArtifacts projectName: 'build-app', selector: lastSuccessful()
```

| Upstream result | "Only if stable" | "Even if unstable" | "Even if fails" |
|---|---|---|---|
| SUCCESS | starts | starts | starts |
| UNSTABLE | **does not start** | starts | starts |
| FAILURE | does not start | does not start | starts |

The job page lists **Upstream Projects** and **Downstream Projects**; a build shows `Started by upstream project "build-app" build number 17`. The *Build Pipeline* or *Delivery Pipeline* plugins can draw the chain.

Watch out: avoid **endless loops** (A starts B, B starts A); long chains get confusing, so prefer **one pipeline with stages** (Day 81); parallel runs of the chain can overlap (`disableConcurrentBuilds()`).

| Problem | Cause / fix |
|---|---|
| Downstream job does not start | Upstream build was not stable, wrong job name, missing rights |
| `No such job: test-app` | Wrong job name or folder path (`folder/job`) |
| Parameters do not arrive | Not defined as parameters in the downstream job |
| Chain stops in the middle | Check `propagate` / "stable only"; read the downstream log |
| Several downstream builds at once | Limit concurrent builds in the downstream job |
| Build runs forever | `wait: true` waits for a queued job: check free executors/agents |

### Day 81: Jenkins Multistage Pipeline

A **multistage pipeline** splits the flow into **stages**: *Build → Test → Package → Deploy*. Each stage is visible in the **Stage View**, so failures are pinned to one phase.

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
        APP_NAME = 'my-app'
        VERSION  = "1.0.${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                stash name: 'source', includes: '**'       // keep the sources for later stages
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Building ${APP_NAME} ${VERSION}"'
                sh 'mkdir -p dist && echo "${VERSION}" > dist/version.txt'
                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }

        stage('Tests') {
            failFast true
            parallel {
                stage('Unit Tests')    { steps { sh 'echo "Unit tests running"' } }
                stage('Lint')          { steps { sh 'echo "Static analysis running"' } }
                stage('Security Scan') { steps { sh 'echo "Security scan running"' } }
            }
        }

        stage('Package') {
            steps { sh 'tar -czf ${APP_NAME}-${VERSION}.tar.gz dist/' }
        }

        stage('Deploy Staging') {
            steps { sh 'echo "Deploy to staging"' }
        }

        stage('Approval') {
            when { branch 'main' }
            steps { input message: "Release version ${VERSION} to production?", ok: 'Approve' }
        }

        stage('Deploy Production') {
            when { branch 'main' }
            steps { sh 'echo "Deploy to production"' }
        }
    }

    post {
        success { echo "Pipeline ${VERSION} successful" }
        failure { echo 'Pipeline failed' }
        always  { cleanWs() }
    }
}
```

| Building block | Purpose |
|---|---|
| `stage` | Own, visible section |
| `parallel` | Run stages **at the same time**, saves time |
| `failFast true` | Aborts the remaining parallel stages on the first failure |
| `stash` / `unstash` | Pass files between stages or **agents** |
| `archiveArtifacts` | Store results permanently and make them downloadable |
| `agent` per stage | Different environments per stage |
| `when` | Conditional stage (Day 78) |
| `input` | Manual approval |
| `environment` / `options` per stage | Variables or timeout/retry for one stage only |
| `matrix` | Combinations (for example several OS/versions) |

**Different agents per stage.** The workspace is **not shared** automatically, so use `stash`/`unstash`:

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

**Matrix** (test combinations):

```groovy
stage('Test Matrix') {
    matrix {
        axes {
            axis { name 'PYTHON'; values '3.10', '3.11', '3.12' }
            axis { name 'OS';     values 'linux', 'windows' }
        }
        stages {
            stage('Test') {
                steps { echo "Testing with Python ${PYTHON} on ${OS}" }
            }
        }
    }
}
```

Retry and timeout for one stage:

```groovy
stage('Flaky Integration') {
    options { retry(2); timeout(time: 10, unit: 'MINUTES') }
    steps { sh './integration-tests.sh' }
}
```

If a late stage (for example deployment) fails, use **Restart from Stage** in the Stage View to resume without repeating build and tests (declarative pipelines, Jenkins UI).

Pipeline from Git (recommended): *Pipeline → Definition: Pipeline script from SCM*, SCM Git, repository URL, Script Path `Jenkinsfile`. For several branches use a **Multibranch Pipeline**: Jenkins creates a job for each branch (and pull request) that contains a `Jenkinsfile`.

Helpers: the **Pipeline Syntax** snippet generator, the **Declarative Directive Generator**, **Replay** (rerun with changes without committing) and the linter: `curl -X POST -F "jenkinsfile=<Jenkinsfile" http://jenkins:8080/pipeline-model-converter/validate`.

| Problem | Cause / fix |
|---|---|
| File missing in a later stage | Different agent/workspace: use `stash`/`unstash` |
| `Expected a stage` / syntax error | Keep the structure `pipeline > stages > stage > steps` |
| Parallel stages block each other | Not enough executors, shared workspace directory |
| Pipeline hangs at `input` | Approval pending: add a `timeout` around `input` |
| Stage View shows nothing | Install *Pipeline: Stage View*; at least one run is needed |
| Old files disturb the build | `cleanWs()` or `deleteDir()` at the start/end |
| Variable in `environment` is empty | `env.BUILD_NUMBER` etc. only work inside Groovy strings (`"..."`) |

### Day 82: Create an Ansible Inventory for App Server Testing

The **inventory** tells Ansible **which servers** to manage and **how** to reach them (user, port, key). It is a plain INI file or YAML.

```ini
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony
stapp02 ansible_host=172.16.238.11 ansible_user=steve
stapp03 ansible_host=172.16.238.12 ansible_user=banner

[app_servers:vars]
ansible_ssh_private_key_file=~/.ssh/id_ed25519
ansible_python_interpreter=/usr/bin/python3
```

| Variable | Meaning |
|---|---|
| `ansible_host` | IP or DNS name if different from the inventory name |
| `ansible_user` | SSH user |
| `ansible_port` | SSH port (default 22) |
| `ansible_ssh_private_key_file` | Path to the private key |
| `ansible_ssh_pass` | SSH password (tests only; prefer keys or Vault) |
| `ansible_become` / `ansible_become_user` | Privilege escalation (sudo) and target user |
| `ansible_become_pass` | sudo password (only through Vault) |
| `ansible_python_interpreter` | Python on the target host |
| `ansible_connection` | `ssh` (default), `local`, `winrm`, `docker` |

Passwords in the inventory are acceptable for labs only. In practice use **SSH keys** or encrypt values with **Ansible Vault**.

**Groups, children and ranges:**

```ini
[web]
web[01:05].example.com          # web01 to web05

[db]
db-[a:c].example.com            # db-a to db-c

[app_servers:children]
web
db

[all:vars]
ansible_user=devops
```

`all` and `ungrouped` are built in; `[group:children]` combines groups; `[group:vars]` sets variables for all members.

**YAML inventory:**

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

**`group_vars` and `host_vars`:**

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

Precedence (simplified): `all` < group < host. Host variables override group variables.

`ansible.cfg` in the project:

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

**Check and test:**

```bash
ansible-inventory -i inventory --list
ansible-inventory -i inventory --graph
ansible-inventory -i inventory --host stapp01

ansible -i inventory app_servers --list-hosts
ansible -i inventory all -m ping
ansible -i inventory app_servers -m command -a "hostname"
ansible -i inventory app_servers -m setup -a "filter=ansible_distribution*"
```

Success looks like `stapp01 | SUCCESS => { "changed": false, "ping": "pong" }`.

**Host patterns:**

```bash
ansible 'web:db' -m ping              # web OR db
ansible 'web:&staging' -m ping        # web AND staging
ansible 'web:!web03' -m ping          # web without web03
ansible 'stapp*' -m ping              # wildcard
ansible app_servers -m ping --limit stapp01
```

| Message / problem | Cause / fix |
|---|---|
| `UNREACHABLE! ... Permission denied (publickey,password)` | User, key or password wrong |
| `Failed to connect to the host via ssh` | Host unreachable, port/firewall, wrong `ansible_host` |
| `Using a SSH password instead of a key is not possible ...` | Install `sshpass` or use keys |
| `Host key verification failed` | `host_key_checking = False` (lab) or add to `known_hosts` |
| `/usr/bin/python: not found` | Set `ansible_python_interpreter` or install Python |
| `Missing sudo password` | `ansible_become_pass`, `-K` or passwordless sudo |
| `Unable to parse inventory` | Syntax error: `ansible-inventory --list` shows where |
| `Could not match supplied host pattern` | Host/group does not exist: check the spelling |
| A variable is ignored | Precedence (`host_vars` vs `group_vars`), wrong file name |

### Day 83: Troubleshoot and Create an Ansible Playbook

A **playbook** is a YAML file describing **what to do on which hosts**: plays contain tasks, tasks call modules.

```yaml
---
- name: Set up the web server                # play
  hosts: app_servers                         # target group
  become: true                               # run with sudo
  vars:
    package_name: httpd
    web_root: /var/www/html

  tasks:
    - name: Install the package              # task
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present

    - name: Provide the start page
      ansible.builtin.copy:
        content: "Welcome to {{ inventory_hostname }}\n"
        dest: "{{ web_root }}/index.html"
        owner: root
        group: root
        mode: '0644'
      notify: Reload web server

    - name: Start and enable the service
      ansible.builtin.service:
        name: "{{ package_name }}"
        state: started
        enabled: true

  handlers:
    - name: Reload web server
      ansible.builtin.service:
        name: "{{ package_name }}"
        state: reloaded
```

```bash
ansible-playbook -i inventory playbook.yml
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml --check               # dry run
ansible-playbook playbook.yml --check --diff        # show changes
ansible-playbook playbook.yml -v                    # more detail (-vv, -vvv)
ansible-playbook playbook.yml --limit stapp01
ansible-playbook playbook.yml --tags install
ansible-playbook playbook.yml -e "package_name=nginx"
ansible-playbook playbook.yml --list-tasks
ansible-playbook playbook.yml --list-hosts
ansible-playbook playbook.yml --start-at-task "Start and enable the service"
ansible-playbook playbook.yml --step                # confirm task by task
```

**Read the PLAY RECAP:**

```text
stapp01 : ok=4  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

`ok` = succeeded (including unchanged), `changed` = something changed, `unreachable` = host not reachable, `failed` = task failed, `skipped` = `when` was false. A second run should show `changed=0`: that is **idempotence**.

**Common errors and fixes**

1. **YAML syntax:** `Syntax Error while loading YAML ... mapping values are not allowed in this context`. Use **spaces only**, consistent indentation (2 spaces), a space after `:`, and quote values starting with `{{ }}`: `"{{ var }}"`.
2. **Wrong module or parameter:** `couldn't resolve module/action 'copyy'` or `Unsupported parameters for (copy) module: destination`. Check `ansible-doc ansible.builtin.copy` and `ansible-doc -l | grep -i firewall`.
3. **Missing privileges:** `Permission denied` or `This command has to be run under the root user`: add `become: true`.
4. **Host unreachable:** check inventory, SSH key/user and network (Day 82), test `ansible all -m ping`.
5. **Undefined variable:** `'package_name' is undefined`. Define it under `vars`, in `group_vars`, with `-e` or via `register`, or default it: `name: "{{ package_name | default('httpd') }}"`.
6. **Wrong indentation** of `tasks`, `hosts` or module parameters: parameters belong **under** the module, `name`, `become` and `when` at the module's level.
7. **Handler does not run:** handlers only run on **`changed`** and **at the end of the play**; the name in `notify` must match **exactly**. Run them now with `meta: flush_handlers`.
8. **Package or service name differs per distribution:**

```yaml
- name: Install package
  ansible.builtin.package:
    name: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
    state: present
```

9. **`command`/`shell` instead of a module:** not idempotent. If needed add `creates`, `removes` or `changed_when`:

```yaml
- name: Run a setup script once
  ansible.builtin.command: /opt/setup.sh
  args:
    creates: /opt/.setup_done
```

10. **Python or modules missing on the target:** set `ansible_python_interpreter` or install Python (`raw` module).

**Debugging inside a playbook:**

```yaml
- name: Show variables
  ansible.builtin.debug:
    msg: "OS: {{ ansible_distribution }} {{ ansible_distribution_version }}"

- name: Store the result of a command
  ansible.builtin.command: systemctl is-active httpd
  register: httpd_status
  changed_when: false
  failed_when: false

- name: Inspect the result
  ansible.builtin.debug:
    var: httpd_status
```

```bash
ansible-lint playbook.yml         # pip install ansible-lint
yamllint playbook.yml
```

Useful constructs:

```yaml
- name: Install several packages
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - git
    - curl
    - vim
  when: ansible_os_family == "RedHat"

- block:
    - name: Risky task
      ansible.builtin.command: /bin/false
  rescue:
    - name: Clean up
      ansible.builtin.debug:
        msg: "Error handled"
  always:
    - name: Always run
      ansible.builtin.debug:
        msg: "Done"

- name: Optional step
  ansible.builtin.command: /opt/optional.sh
  ignore_errors: true

- name: Install package
  ansible.builtin.package: { name: httpd, state: present }
  tags: [install]
```

**Procedure for a broken playbook:** `--syntax-check` → read the error message precisely (**task name, host, module, message**) → more detail with `-v`/`-vvv` → verify module parameters with `ansible-doc` → try `--check --diff` and one host with `--limit` → run twice and confirm `changed=0`.

### Day 84: Copy Data to App Servers Using Ansible

Files and directories can be distributed to **many servers at once**. The main modules: `copy`, `template`, `synchronize`, `unarchive`, `fetch`.

**`copy`: files from the control node to hosts**

```bash
ansible app_servers -m ansible.builtin.copy \
    -a "src=/usr/src/data/index.html dest=/opt/data/index.html owner=root group=root mode=0644" -b
```

```yaml
---
- name: Copy data to the app servers
  hosts: app_servers
  become: true
  tasks:
    - name: Create the target directory
      ansible.builtin.file:
        path: /opt/data
        state: directory
        owner: root
        group: root
        mode: '0755'

    - name: Copy the file
      ansible.builtin.copy:
        src: /usr/src/data/index.html
        dest: /opt/data/index.html
        owner: root
        group: root
        mode: '0644'
        backup: true
```

| Parameter | Meaning |
|---|---|
| `src` | Source on the **control node** (or on the host with `remote_src`) |
| `dest` | Target on the host (**absolute path**) |
| `content` | Text written directly instead of `src` |
| `owner` / `group` / `mode` | Owner, group, permissions |
| `backup: true` | Back up an existing file before overwriting |
| `remote_src: true` | The source is **on the target host** (copy within the host) |
| `force: false` | Do not overwrite an existing file |
| `validate` | Validate the file before putting it in place (for example `nginx -t -c %s`) |
| `directory_mode` | Permissions for newly created subdirectories |

**Directories: mind the trailing slash**

```yaml
# trailing slash: the CONTENTS of the folder are copied
- ansible.builtin.copy:
    src: /usr/src/data/
    dest: /opt/data/

# no trailing slash: the folder itself is copied -> /opt/data/data/...
- ansible.builtin.copy:
    src: /usr/src/data
    dest: /opt/data
```

Copy within the target host:

```yaml
- name: Copy a file on the host
  ansible.builtin.copy:
    src: /opt/data/index.html
    dest: /var/www/html/index.html
    remote_src: true
```

**Unpack archives (`unarchive`)** (`.tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.zip`):

```yaml
- name: Transfer and unpack an archive
  ansible.builtin.unarchive:
    src: /usr/src/data/site.tar.gz        # on the control node
    dest: /var/www/html/
    owner: apache
    group: apache

- name: Unpack an archive already on the host
  ansible.builtin.unarchive:
    src: /tmp/site.tar.gz
    dest: /var/www/html/
    remote_src: true
```

**Large amounts of data: `synchronize` (rsync)**

```yaml
- name: Synchronize a directory with rsync
  ansible.posix.synchronize:
    src: /usr/src/data/
    dest: /opt/data/
    delete: true
    recursive: true
    rsync_opts:
      - "--exclude=.git"
```

Requirements: `rsync` on both sides and the collection `ansible.posix` (`ansible-galaxy collection install ansible.posix`). `synchronize` is much faster than `copy` for many files.

**Files with variables: `template`**

```yaml
- name: Create the configuration from a template
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
    owner: root
    mode: '0644'
  notify: Restart service
```

`app.conf.j2`:

```jinja
# Managed by Ansible
server_name = {{ inventory_hostname }}
port = {{ http_port | default(8080) }}
```

**Fetch files from hosts: `fetch`**

```yaml
- name: Back up a log file
  ansible.builtin.fetch:
    src: /var/log/httpd/access_log
    dest: ./logs/{{ inventory_hostname }}/
    flat: false
```

**Verify:**

```bash
ansible app_servers -m command -a "ls -l /opt/data/"
ansible app_servers -m command -a "cat /opt/data/index.html"
ansible app_servers -m stat -a "path=/opt/data/index.html"
ansible app_servers -m command -a "sha256sum /opt/data/index.html"
ansible-playbook copy.yml --check --diff
```

Different source per host:

```yaml
- name: Copy a host-specific file
  ansible.builtin.copy:
    src: "files/{{ inventory_hostname }}.conf"
    dest: /etc/app/app.conf
```

Relative paths in `copy` and `template` are searched in `files/` and `templates/` next to the playbook. SELinux after copying: use `setype: httpd_sys_content_t` on `copy`, or run `restorecon -Rv /var/www/html`.

Best practices: rely on **idempotence** (`copy` only copies if content or permissions differ); create target directories first with `file`; always set owner, group and mode; use `backup: true` for important configs; `template` when content varies per host; check with `--check --diff`; **no secrets in plain text** (`ansible-vault encrypt file`); for many or large files use `synchronize` or `unarchive`.

| Problem | Cause / fix |
|---|---|
| `Could not find or access '...'` | Source does not exist on the **control node** (or `remote_src: true` is missing) |
| `Destination directory ... does not exist` | Create the folder first with `file: state=directory` |
| `Permission denied` | `become: true`, permissions on the target directory |
| File arrives with wrong permissions | Set `owner`/`group`/`mode`, check `umask` on the host |
| Directory appears twice (`/opt/data/data`) | Add a trailing slash to the source path |
| `synchronize`: `rsync: command not found` | Install rsync on both sides |
| `synchronize` fails with `become` | Set `rsync_path: "sudo rsync"`, install `ansible.posix` |
| Web server returns 403 after copying | Check file permissions or the SELinux context |
| Always shows `changed` | Owner/mode differ, or `command`/`shell` was used instead of a module |

**Part 12 cheat sheet**

| Topic | Key points |
|---|---|
| Conditional pipeline | `when { branch / expression / allOf / anyOf / not }`, `script { if }`, `catchError`, `post` |
| Deployment job | `git pull` over SSH or `rsync`, credentials, verify stage, rollback via tag/symlink |
| Chained builds | *Build other projects*, `build job: '...', wait/propagate`, pass parameters |
| Multistage | `stages`, `parallel`, `stash/unstash`, `archiveArtifacts`, `input`, *Restart from Stage* |
| Ansible inventory | INI/YAML, groups, `ansible_host/user`, `ansible-inventory --graph`, `ansible all -m ping` |
| Playbook | `hosts`, `become`, `tasks`, `handlers`; `--syntax-check`, `--check --diff`, `-v` |
| Copy data | `copy`, `template`, `unarchive`, `synchronize`, `fetch`; trailing slash for directories |

| Task | Ansible module |
|---|---|
| Packages | `ansible.builtin.package`, `dnf`, `apt` |
| Services | `ansible.builtin.service` / `systemd` |
| Files and directories | `file`, `copy`, `template`, `lineinfile`, `blockinfile` |
| Archives | `unarchive` |
| Users | `user`, `group` |
| Commands | `command`, `shell` (only when no module exists) |
| Firewall | `ansible.posix.firewalld`, `ufw` |
| SELinux | `ansible.posix.seboolean`, `sefcontext` |
| Git / cron | `ansible.builtin.git`, `ansible.builtin.cron` |

| Goal | Jenkins construct |
|---|---|
| Stage only on `main` | `when { branch 'main' }` |
| Several checks at once | `parallel { ... }` |
| Pass files to another stage/agent | `stash` / `unstash` |
| Start another job | `build job: 'name'` |
| Manual approval | `input message: '...'` |
| Tolerate failures | `catchError`, `unstable()` |
| Clean up after the run | `post { always { cleanWs() } }` |

**Debug order.** Jenkins: Console Output (first error) → node/agent and tools → credentials → reproduce the command as the `jenkins` user → Replay with changes. Ansible: `--syntax-check` → `ansible all -m ping` → `-vvv` → `ansible-doc <module>` → `--check --diff` → test one host with `--limit` → second run (`changed=0`).

---

## Part 13: Ansible Automation (Days 85-91)

The everyday Ansible modules: `file`, `ping`, `package`, `blockinfile`, `service`/`systemd`, `acl` and `lineinfile`.

Group names (`app_servers`), users and paths are examples. All examples assume a working inventory (Day 82) and SSH access. Modules are written with their **fully qualified collection name (FQCN)**, for example `ansible.builtin.file`.

### Day 85: Create Files on App Servers Using Ansible

The **`ansible.builtin.file`** module creates files, directories and links, changes permissions and owners, and deletes objects.

| `state` | Effect |
|---|---|
| `touch` | Create an empty file or update its timestamp (**not idempotent**: changes the time every run) |
| `file` | Checks that the file **exists**; does **not** create it |
| `directory` | Create a directory (including missing parents) |
| `absent` | **Delete** a file, link or directory (recursively) |
| `link` | Create a symbolic link |
| `hard` | Create a hard link |

```bash
ansible app_servers -b -m ansible.builtin.file \
    -a "path=/opt/data/info.txt state=touch owner=root group=root mode=0644"
ansible app_servers -b -m ansible.builtin.file -a "path=/opt/data state=directory mode=0755"
ansible app_servers -b -m ansible.builtin.file -a "path=/opt/data/info.txt state=absent"
```

```yaml
---
- name: Create files and directories
  hosts: app_servers
  become: true
  tasks:
    - name: Create a directory
      ansible.builtin.file:
        path: /opt/data
        state: directory
        owner: root
        group: root
        mode: '0755'

    - name: Create an empty file
      ansible.builtin.file:
        path: /opt/data/info.txt
        state: touch
        owner: root
        group: root
        mode: '0644'
        modification_time: preserve        # keep the timestamp -> idempotent
        access_time: preserve

    - name: Create a symbolic link
      ansible.builtin.file:
        src: /opt/data/info.txt
        dest: /opt/data/current.txt
        state: link
```

Several files with a loop:

```yaml
- name: Create several files
  ansible.builtin.file:
    path: "/opt/data/{{ item }}"
    state: touch
    mode: '0644'
    modification_time: preserve
    access_time: preserve
  loop:
    - app.log
    - error.log
    - debug.log

- name: Files with an individual owner
  ansible.builtin.file:
    path: "/opt/data/{{ item.name }}"
    state: touch
    owner: "{{ item.owner }}"
  loop:
    - { name: 'tony.txt',  owner: 'tony' }
    - { name: 'steve.txt', owner: 'steve' }
```

`file` creates **empty** files. For files with content use `copy`:

```yaml
- name: Create a file with content
  ansible.builtin.copy:
    content: "Server: {{ inventory_hostname }}\n"
    dest: /opt/data/server.txt
    mode: '0644'
    force: false          # do not overwrite an existing file
```

Permissions recursively:

```yaml
- name: Set permissions recursively
  ansible.builtin.file:
    path: /opt/data
    state: directory
    recurse: true
    owner: apache
    group: apache
    mode: 'u=rwX,g=rX,o=rX'
```

The capital `X` sets execute only on directories and files that are already executable.

| Parameter | Meaning |
|---|---|
| `path` (alias `dest`) | Target path (**absolute**) |
| `state` | Desired state |
| `owner` / `group` | Owner and group (name or ID) |
| `mode` | Permissions as a **string** (`'0644'`) or symbolic (`u=rw,g=r,o=r`) |
| `recurse` | Recursive (only with `directory`) |
| `src` | Target of a link (with `link`/`hard`) |
| `force` | Replace a link even if the target does not exist |
| `follow` | Follow symbolic links |
| `modification_time` / `access_time` | `preserve`, `now` or a fixed date |
| `setype`, `seuser`, ... | SELinux attributes |

> Always put modes in **quotes** (`'0644'`). Without quotes YAML interprets the number as octal/decimal and the permissions come out wrong.

Verify: `ansible app_servers -m ansible.builtin.command -a "ls -l /opt/data"` and `ansible app_servers -m ansible.builtin.stat -a "path=/opt/data/info.txt"`.

| Problem | Cause / fix |
|---|---|
| `file (/opt/data/x) is absent, cannot continue` | `state: file` needs the file to exist: use `touch` or `copy` |
| `Permission denied` | `become: true` missing |
| `chown failed: failed to look up user` | The user or group does not exist on the host (use the `user` module first) |
| Task always reports `changed` | `touch` without `modification_time: preserve` |
| Wrong permissions (for example `0644` becomes `1204`) | `mode` without quotes |
| `Destination directory ... does not exist` | Create the parent directory (`state: directory`) |

### Day 86: Ansible Ping Module

`ansible.builtin.ping` is **not** an ICMP ping. It checks whether Ansible can connect over **SSH**, log in and run **Python**. It is the standard test for any new inventory.

```bash
ansible all -m ping
ansible app_servers -m ansible.builtin.ping
ansible -i inventory app_servers -m ping
ansible stapp01 -m ping
ansible 'web:!web03' -m ping                 # pattern selection
```

Success:

```text
stapp01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Failure:

```text
stapp02 | UNREACHABLE! => {
    "changed": false,
    "msg": "Failed to connect to the host via ssh: Permission denied (publickey,password).",
    "unreachable": true
}
```

Useful options:

```bash
ansible all -m ping -u devops                       # other SSH user
ansible all -m ping --private-key ~/.ssh/id_ed25519
ansible all -m ping -k                              # ask for the SSH password (needs sshpass)
ansible all -m ping -b -K                           # with sudo and sudo password
ansible all -m ping --limit stapp01
ansible all -m ping -f 20                           # 20 parallel connections (forks)
ansible all -m ping -vvv                            # verbose SSH debugging
ansible all -m ping -o                              # one line per host
ansible all -m ping --list-hosts                    # just show which hosts are meant
ansible all -m ping -a "data=hello"                 # the answer is "ping": "hello"
ansible all -m ping -a "data=crash"                 # deliberately raises an error
```

`data=crash` is handy for testing error handling (`ignore_errors`, `rescue`).

In a playbook:

```yaml
---
- name: Check reachability
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping test
      ansible.builtin.ping:
```

| | `ansible -m ping` | `ping` (ICMP) |
|---|---|---|
| Protocol | SSH | ICMP |
| Checks | Connection, login, Python on the host | Network reachability only |
| Privilege escalation testable | With `-b` | No |
| Windows | `ansible.windows.win_ping` | n/a |

**Step-by-step troubleshooting:**

```bash
ping -c 2 172.16.238.10                    # 1. network reachable?
nc -zv 172.16.238.10 22                    # 2. SSH port open?
ssh tony@172.16.238.10                     # 3. can you log in manually?
ansible stapp01 -m ping -vvv               # 4. Ansible connection with debug output
ansible-inventory --host stapp01           # 5. inspect the host variables
```

| Message | Cause / fix |
|---|---|
| `Permission denied (publickey,password)` | Key/password or user wrong (`ansible_user`) |
| `Failed to connect ... Connection timed out` | Host off, firewall, wrong IP |
| `Connection refused` | SSH not running or wrong port (`ansible_port`) |
| `Host key verification failed` | `host_key_checking = False` (lab) or `known_hosts` |
| `Using a SSH password instead of a key is not possible` | Install `sshpass` |
| `/bin/sh: /usr/bin/python: No such file or directory` | Set `ansible_python_interpreter=/usr/bin/python3` |
| `Missing sudo password` | With `-b`: `-K` or `ansible_become_pass` |
| `Could not match supplied host pattern` | Host/group is not in the inventory |

### Day 87: Ansible Install Package

Install packages with **`ansible.builtin.package`** (generic) or the specific modules **`dnf`**, **`yum`**, **`apt`**.

| Module | Use |
|---|---|
| `ansible.builtin.package` | Generic, picks the package manager automatically |
| `ansible.builtin.dnf` / `yum` | RHEL, Rocky, Alma, Fedora, CentOS |
| `ansible.builtin.apt` | Debian, Ubuntu |
| `ansible.builtin.pip` | Python packages |
| `rpm_key`, `yum_repository`, `apt_repository` | Repositories and keys |

| `state` | Effect |
|---|---|
| `present` / `installed` | Install if missing |
| `latest` | Install or **upgrade** to the newest version |
| `absent` / `removed` | Remove |

```bash
ansible app_servers -b -m ansible.builtin.package -a "name=httpd state=present"
ansible app_servers -b -m ansible.builtin.dnf -a "name=git state=latest"
ansible app_servers -b -m ansible.builtin.package -a "name=telnet state=absent"
```

```yaml
---
- name: Install packages
  hosts: app_servers
  become: true
  tasks:
    - name: Install one package
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Install several packages in one task
      ansible.builtin.package:
        name:
          - git
          - curl
          - vim
          - wget
        state: present

    - name: Install a specific version
      ansible.builtin.dnf:
        name: nginx-1.24.0
        state: present
```

Take the distribution into account:

```yaml
- name: Web server package per distribution
  ansible.builtin.package:
    name: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
    state: present

- name: Only on RedHat systems
  ansible.builtin.dnf:
    name: policycoreutils-python-utils
    state: present
  when: ansible_os_family == 'RedHat'

- name: Only on Debian systems
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: true
    cache_valid_time: 3600
  when: ansible_os_family == 'Debian'
```

| Parameter | Module | Meaning |
|---|---|---|
| `name` | all | Package name or list (also with version) |
| `state` | all | `present`, `latest`, `absent` |
| `update_cache` | `apt`, `dnf`, `yum` | Refresh the package index |
| `cache_valid_time` | `apt` | Only refresh if older than X seconds |
| `enablerepo` / `disablerepo` | `dnf`, `yum` | Enable/disable repositories |
| `disable_gpg_check` | `dnf`, `yum` | Disable signature checks (only if necessary) |
| `autoremove` | `apt`, `dnf` | Remove dependencies that are no longer needed |
| `update_only` | `dnf` | Only upgrade already installed packages |
| `lock_timeout` | `dnf`, `apt` | Wait for the package manager lock |

```yaml
- name: Update all packages
  ansible.builtin.dnf:
    name: "*"
    state: latest

- name: Security updates only
  ansible.builtin.dnf:
    name: "*"
    state: latest
    security: true

- name: Add a repository
  ansible.builtin.yum_repository:
    name: epel
    description: EPEL Repository
    baseurl: https://dl.fedoraproject.org/pub/epel/$releasever/Everything/$basearch/
    gpgcheck: true
    gpgkey: https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-$releasever
    enabled: true

- name: Install Python packages
  ansible.builtin.pip:
    name:
      - flask==3.0.3
      - requests
    virtualenv: /opt/app/venv
```

Check what is installed:

```yaml
- name: Gather package facts
  ansible.builtin.package_facts:
    manager: auto

- name: Is httpd installed?
  ansible.builtin.debug:
    msg: "httpd version: {{ ansible_facts.packages['httpd'][0].version }}"
  when: "'httpd' in ansible_facts.packages"
```

```bash
ansible app_servers -b -m ansible.builtin.command -a "rpm -q httpd"
```

Best practices: use `package`/`dnf` rather than `command: dnf install` (idempotence!); put **several packages in a list** in one task; `present` for reproducible state and `latest` only deliberately; **pin versions** when reproducibility matters; start the service afterwards (Day 89).

| Problem | Cause / fix |
|---|---|
| `No package httpd available` | Repository missing/disabled; check the package name per distribution |
| `Failed to lock apt/dpkg` | Another package manager is running: set `lock_timeout` |
| `Could not resolve host` | No internet/proxy on the target host |
| `GPG check FAILED` | Import the key (`rpm_key`) instead of disabling the check |
| `Permission denied` / `has to be run under the root user` | `become: true` missing |
| Task takes very long | Cache refresh, slow mirror |
| `changed` on every run (`latest`) | New versions available: intended, or switch to `present` |

### Day 88: Ansible blockinfile Module

**`ansible.builtin.blockinfile`** inserts a **multi-line block** into a file or removes it. The block is wrapped in **marker lines**, so it is found again on every run and **replaced** when it changes. That makes the module idempotent.

```yaml
- name: Insert a block into a file
  ansible.builtin.blockinfile:
    path: /opt/data/info.txt
    block: |
      Line 1: this server is managed by Ansible
      Line 2: please change it only through the playbook
    create: true
    owner: root
    group: root
    mode: '0644'
```

Result:

```text
# BEGIN ANSIBLE MANAGED BLOCK
Line 1: this server is managed by Ansible
Line 2: please change it only through the playbook
# END ANSIBLE MANAGED BLOCK
```

| Parameter | Meaning |
|---|---|
| `path` | Target file |
| `block` | Text to insert (use the `\|` block literal) |
| `state` | `present` (default) or `absent` (remove the block) |
| `marker` | Marker template, `{mark}` becomes `BEGIN`/`END` |
| `marker_begin` / `marker_end` | Texts for `{mark}` |
| `insertafter` / `insertbefore` | Insert **after/before** a line (`EOF`/`BOF` or a regex) |
| `create` | Create the file if it is missing |
| `backup` | Keep a backup before changing |
| `validate` | Check the file before saving (`%s` = temporary file) |
| `append_newline` / `prepend_newline` | Blank line around the block |
| `owner`, `group`, `mode` | File attributes |

Custom marker:

```yaml
- name: Manage hosts entries
  ansible.builtin.blockinfile:
    path: /etc/hosts
    marker: "# {mark} Ansible: app servers"
    block: |
      172.16.238.10 stapp01
      172.16.238.11 stapp02
      172.16.238.12 stapp03
```

For other comment syntaxes, adapt the marker: `marker: "<!-- {mark} ANSIBLE MANAGED BLOCK -->"`.

Positioning:

```yaml
- name: Insert before the closing body tag
  ansible.builtin.blockinfile:
    path: /var/www/html/index.html
    insertbefore: "</body>"
    marker: "<!-- {mark} ANSIBLE: note -->"
    block: |
      <p>This page is managed by Ansible.</p>

- name: Insert after a specific line
  ansible.builtin.blockinfile:
    path: /etc/httpd/conf/httpd.conf
    insertafter: '^Listen 80'
    block: |
      Listen 8080
```

With validation (protects against locking yourself out of SSH):

```yaml
- name: SSH hardening as a block
  ansible.builtin.blockinfile:
    path: /etc/ssh/sshd_config
    marker: "# {mark} ANSIBLE: hardening"
    block: |
      PermitRootLogin no
      MaxAuthTries 3
      X11Forwarding no
    validate: '/usr/sbin/sshd -t -f %s'
    backup: true
  notify: Restart sshd
```

Variables and loops inside the block:

```yaml
- name: Block with variables
  ansible.builtin.blockinfile:
    path: /opt/data/server.conf
    block: |
      server_name = {{ inventory_hostname }}
      environment = {{ env | default('dev') }}
      {% for pkg in packages %}
      package = {{ pkg }}
      {% endfor %}
```

Several independent blocks in one file need **unique markers**:

```yaml
- ansible.builtin.blockinfile:
    path: /opt/data/app.conf
    marker: "# {mark} database"
    block: |
      db_host = db01
- ansible.builtin.blockinfile:
    path: /opt/data/app.conf
    marker: "# {mark} cache"
    block: |
      cache_host = redis01
```

Remove a block:

```yaml
- name: Remove the block
  ansible.builtin.blockinfile:
    path: /opt/data/info.txt
    marker: "# {mark} ANSIBLE MANAGED BLOCK"
    state: absent
```

An empty `block: ""` also removes it.

| Task | Module |
|---|---|
| Set or replace a **single line** | `lineinfile` (Day 91) |
| Manage a **multi-line block** | `blockinfile` |
| Replace a pattern everywhere in the text | `replace` |
| Whole file from a template | `template` |
| Ship a finished file | `copy` |

| Problem | Cause / fix |
|---|---|
| Block inserted twice on every run | The **marker** was changed and the old block remains: remove the old marker with `state: absent` |
| Block lands in the wrong place | `insertafter`/`insertbefore` regex does not match or matches the wrong line first |
| `Destination ... does not exist` | Add `create: true` |
| Lines lose their indentation | Use the `\|` block literal and watch indentation (`\|-` drops the last newline) |
| Markers break the configuration | Use the file's own comment character in `marker` |
| Service fails to start after a change | Use `validate` and `backup: true` |
| Values with special characters change | Escape Jinja2 expressions with a Jinja2 raw block |

### Day 89: Ansible Manage Services

**`ansible.builtin.service`** (generic) and **`ansible.builtin.systemd`** (systemd-specific) start, stop, reload and enable services for boot.

| Parameter | Value | Effect |
|---|---|---|
| `state` | `started` | Start the service if it is not running |
| `state` | `stopped` | Stop the service |
| `state` | `restarted` | **Always** restart |
| `state` | `reloaded` | Reload configuration (without interruption) |
| `enabled` | `true` / `false` | Start automatically at boot |

```bash
ansible app_servers -b -m ansible.builtin.service -a "name=httpd state=started enabled=true"
ansible app_servers -b -m ansible.builtin.service -a "name=httpd state=restarted"
ansible app_servers -b -m ansible.builtin.service -a "name=httpd state=stopped enabled=false"
ansible app_servers -b -m ansible.builtin.systemd  -a "name=httpd state=reloaded"
```

Install, configure, start:

```yaml
---
- name: Deploy the web server
  hosts: app_servers
  become: true
  tasks:
    - name: Install the package
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Place the configuration
      ansible.builtin.template:
        src: httpd.conf.j2
        dest: /etc/httpd/conf/httpd.conf
        validate: 'httpd -t -f %s'
      notify: Reload web server

    - name: Start and enable the service
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

    - name: Check that port 80 answers
      ansible.builtin.wait_for:
        port: 80
        timeout: 30

  handlers:
    - name: Reload web server
      ansible.builtin.service:
        name: httpd
        state: reloaded
```

A **handler** only runs if a task with `notify` actually **changed** something, and **once at the end of the play**, so the service is not restarted needlessly. To run handlers immediately:

```yaml
- name: Run handlers now
  ansible.builtin.meta: flush_handlers
```

More with the `systemd` module:

```yaml
- name: Provide a new unit file
  ansible.builtin.copy:
    src: myapp.service
    dest: /etc/systemd/system/myapp.service
    mode: '0644'

- name: Reload systemd and start the service
  ansible.builtin.systemd:
    name: myapp
    daemon_reload: true
    state: started
    enabled: true

- name: Mask a service (prevent starting)
  ansible.builtin.systemd:
    name: bluetooth
    masked: true
```

| Module | Properties |
|---|---|
| `service` | Works across init systems, fewer options |
| `systemd` | `daemon_reload`, `masked`, `scope` (user/system), more control |

Several services and querying state:

```yaml
- name: Enable services
  ansible.builtin.service:
    name: "{{ item }}"
    state: started
    enabled: true
  loop:
    - httpd
    - firewalld
    - chronyd

- name: Gather service facts
  ansible.builtin.service_facts:

- name: Show the state of httpd
  ansible.builtin.debug:
    msg: "httpd is {{ ansible_facts.services['httpd.service'].state }}"
  when: "'httpd.service' in ansible_facts.services"
```

```bash
ansible app_servers -b -m ansible.builtin.command -a "systemctl is-active httpd"
ansible app_servers -b -m ansible.builtin.command -a "systemctl status httpd --no-pager"
```

Example: check the service after a port change:

```yaml
- name: Change the port in the configuration
  ansible.builtin.lineinfile:
    path: /etc/httpd/conf/httpd.conf
    regexp: '^Listen '
    line: 'Listen 8080'
  notify: Restart web server

- name: Run handlers now
  ansible.builtin.meta: flush_handlers

- name: Wait for the new port
  ansible.builtin.wait_for:
    port: 8080
    timeout: 30
```

Best practices: set **`started` + `enabled`** together (running now and after reboot); prefer **`reloaded`** if the service supports it; restart through a **handler**; verify with **`wait_for`** or **`uri`**; use **`daemon_reload: true`** after new unit files; validate configuration files with **`validate`** before restarting.

| Problem | Cause / fix |
|---|---|
| `Could not find the requested service httpd` | Package not installed or wrong name (`apache2` on Debian) |
| `Unit ... not found` | Unit file missing, `daemon_reload` needed |
| `Job for httpd.service failed` | Configuration error, port in use: `journalctl -u httpd`, `systemctl status httpd` |
| Service runs but the page is unreachable | Firewall (`firewalld`), SELinux, wrong port |
| Handler does not run | The task reported no `changed`, or the name in `notify` does not match |
| Container/lab without systemd | Use `service` with `use: sysvinit`, or start the process directly |
| `Permission denied` | `become: true` missing |

### Day 90: Managing ACLs Using Ansible

**ACLs (access control lists)** extend classic Unix permissions (owner/group/others) with **finer permissions** for individual users and groups. In Ansible use **`ansible.posix.acl`**.

Prerequisites:

```bash
ansible-galaxy collection install ansible.posix       # on the control node
sudo dnf install -y acl                               # on targets: provides getfacl/setfacl
mount | grep acl                                      # ext4 and xfs support ACLs by default
```

ACLs by hand:

```bash
getfacl /opt/data/report.txt
setfacl -m u:tom:rw /opt/data/report.txt        # user tom: read/write
setfacl -m g:devs:r-x /opt/data                 # group devs: read/execute
setfacl -x u:tom /opt/data/report.txt           # remove tom's entry
setfacl -b /opt/data/report.txt                 # remove all ACLs
setfacl -d -m g:devs:rwx /opt/data              # default ACL for new files in the folder
ls -l /opt/data/report.txt                      # a "+" at the end shows an ACL
```

| Parameter | Meaning |
|---|---|
| `path` | File or directory |
| `entity` | User or group name (with `etype` user/group) |
| `etype` | `user`, `group`, `mask` or `other` |
| `permissions` | For example `r`, `rw`, `rwx`, `r-x` |
| `state` | `present` (set), `absent` (remove), `query` (read) |
| `default` | `true` = **default ACL** (inherited by new files/subfolders, directories only) |
| `recursive` | Apply recursively |
| `follow` | Follow symbolic links |
| `recalculate_mask` | Recalculate the mask (`default`, `mask`, `no_mask`) |
| `entry` | Whole entry as text, for example `user:tom:rw-` |

```yaml
---
- name: Manage ACLs on the app servers
  hosts: app_servers
  become: true
  tasks:
    - name: Create the file
      ansible.builtin.file:
        path: /opt/data/report.txt
        state: touch
        modification_time: preserve
        access_time: preserve

    - name: Give user tom read and write access
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: tom
        etype: user
        permissions: rw
        state: present

    - name: Give group devs read-only access
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: devs
        etype: group
        permissions: r
        state: present

    - name: Deny user jerry any access
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: jerry
        etype: user
        permissions: '---'
        state: present

    - name: Remove jerry's ACL entry
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: jerry
        etype: user
        state: absent
```

Directories: recursive and default ACLs:

```yaml
- name: Group devs on the directory and its contents
  ansible.posix.acl:
    path: /opt/data
    entity: devs
    etype: group
    permissions: rwx
    recursive: true
    state: present

- name: Default ACL for future files
  ansible.posix.acl:
    path: /opt/data
    entity: devs
    etype: group
    permissions: rwx
    default: true
    state: present
```

A **default ACL** makes files and folders created later in `/opt/data` inherit the same permission. The short form with `entry`:

```yaml
- name: Set an ACL with an entry
  ansible.posix.acl:
    path: /opt/data/report.txt
    entry: "user:tom:rw-"
    state: present

- name: Default ACL with an entry
  ansible.posix.acl:
    path: /opt/data
    entry: "default:group:devs:rwx"
    state: present
```

Query and verify:

```yaml
- name: Query the ACL
  ansible.posix.acl:
    path: /opt/data/report.txt
  register: acl_info

- name: Show the result
  ansible.builtin.debug:
    var: acl_info.acl
```

```bash
ansible app_servers -b -m ansible.builtin.command -a "getfacl /opt/data/report.txt"
```

```text
# file: opt/data/report.txt
# owner: root
# group: root
user::rw-
user:tom:rw-
group::r--
group:devs:r--
mask::rw-
other::r--
```

**The mask** limits the **maximum effective permissions** of all named user and group entries and of the owning group. If the mask is `r--`, entries with `rw-` are effectively read-only (`#effective:r--`). When you set ACLs the module recalculates the mask by default. Set it explicitly:

```yaml
- name: Set the mask explicitly
  ansible.posix.acl:
    path: /opt/data/report.txt
    etype: mask
    permissions: rw
    state: present
```

| | `chmod`/`chown` | ACL |
|---|---|---|
| Who gets rights | Owner, **one** group, others | Any number of users and groups |
| Inheritance | `setgid` (group only) | **Default ACL** |
| Tools | `chmod`, `chown` | `setfacl`, `getfacl` |
| Visible in `ls -l` | Yes | A `+` at the end |
| Use | Standard cases | Fine-grained sharing for teams |

`cp -p`, `tar` and `rsync` do not always preserve ACLs (use `cp -a`, `tar --acls`, `rsync -A`).

| Problem | Cause / fix |
|---|---|
| `couldn't resolve module/action 'ansible.posix.acl'` | Install the collection: `ansible-galaxy collection install ansible.posix` |
| `setfacl: command not found` | Install the `acl` package on the target |
| `Operation not supported` | Filesystem without ACL support: add the `acl` mount option |
| `Invalid ... user 'tom'` | The user or group does not exist: create it first with `user`/`group` |
| Permissions do not behave as expected | The **mask** limits them: check `#effective` in `getfacl` |
| New files inherit nothing | The **default ACL** (`default: true`) is missing |
| `default` on a file fails | Default ACLs only work on **directories** |
| Task always reports `changed` | Permission value or `entity` spelling differs from the actual state |

### Day 91: Ansible lineinfile Module

**`ansible.builtin.lineinfile`** makes sure a **single line** is **present** in a file (or absent). With a regular expression (`regexp`) an existing line is **replaced**, otherwise a new line is **added**.

| Starting point | `regexp` set? | Result |
|---|---|---|
| A line matches `regexp` | Yes | The line is **replaced** by `line` |
| No line matches | Yes | `line` is **inserted** |
| The line already exists exactly | No | No change |
| The line is missing | No | `line` is **added** |

| Parameter | Meaning |
|---|---|
| `path` | Target file |
| `line` | Desired line |
| `regexp` | Regular expression that finds the line to replace |
| `state` | `present` (default) or `absent` (remove the line) |
| `insertafter` / `insertbefore` | Position for new lines (`EOF`, `BOF` or a regex) |
| `create` | Create the file if missing |
| `backup` | Create a backup |
| `backrefs` | Use back references (`\1`) from `regexp` in `line` |
| `firstmatch` | Use only the **first** match for `insertafter`/`insertbefore` |
| `validate` | Check the file before saving (`%s`) |
| `owner`, `group`, `mode` | File attributes |

```yaml
- name: Add an entry to /etc/hosts
  ansible.builtin.lineinfile:
    path: /etc/hosts
    line: "172.16.238.10 stapp01"
    state: present

- name: Set the Apache listen port
  ansible.builtin.lineinfile:
    path: /etc/httpd/conf/httpd.conf
    regexp: '^Listen\s+'
    line: 'Listen 8080'
  notify: Restart web server

- name: Disable root login over SSH (with validation)
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?\s*PermitRootLogin\s+'
    line: 'PermitRootLogin no'
    validate: '/usr/sbin/sshd -t -f %s'
    backup: true
  notify: Restart sshd
```

`^#?\s*` also finds the line when it is commented out.

```yaml
- name: Remove an entry
  ansible.builtin.lineinfile:
    path: /etc/hosts
    regexp: 'stapp01'
    state: absent

- name: Insert after a specific line
  ansible.builtin.lineinfile:
    path: /opt/data/app.conf
    insertafter: '^\[server\]'
    line: 'timeout = 30'

- name: Insert at the start of the file
  ansible.builtin.lineinfile:
    path: /opt/data/app.conf
    insertbefore: BOF
    line: '# Managed by Ansible'

- name: Comment out a line (with backrefs)
  ansible.builtin.lineinfile:
    path: /etc/fstab
    regexp: '^(/dev/sdb1.*)$'
    line: '# \1'
    backrefs: true

- name: Write a line into a new file
  ansible.builtin.lineinfile:
    path: /opt/data/info.txt
    line: "Server: {{ inventory_hostname }}"
    create: true
    owner: root
    group: root
    mode: '0644'

- name: Kernel parameters with a loop
  ansible.builtin.lineinfile:
    path: /etc/sysctl.conf
    regexp: "^{{ item.key }}\\s*="
    line: "{{ item.key }} = {{ item.value }}"
  loop:
    - { key: 'net.ipv4.ip_forward', value: '1' }
    - { key: 'vm.swappiness',      value: '10' }
```

With `backrefs: true` the line is **only replaced if the expression matches**: nothing is added.

**Important details**

- With **several matches** for `regexp` only the **last** matching line is changed; the others stay untouched.
- **Without `regexp`**, every change to `line` adds an **extra** line. Always give a `regexp` when you want to replace lines.
- `regexp` and `line` must fit together: on the second run `regexp` must find the already changed line, otherwise it is added a second time.
- Regular expressions are **Python regex**. Write backslashes in YAML strings in **single quotes** (`'\s'`) or double them in double quotes (`"\\s"`).

| Task | Suitable module |
|---|---|
| Set or replace **one line** | `lineinfile` |
| Manage a **multi-line block** | `blockinfile` (Day 88) |
| Replace a pattern **everywhere** | `replace` |
| Whole file from a template | `template` |
| Transfer a whole file | `copy` |
| INI files (`[section] key=value`) | `community.general.ini_file` |

```yaml
- name: Replace all occurrences
  ansible.builtin.replace:
    path: /var/www/html/index.html
    regexp: 'localhost'
    replace: 'www.example.com'
```

```bash
ansible app_servers -b -m ansible.builtin.command -a "grep -n '^Listen' /etc/httpd/conf/httpd.conf"
ansible-playbook playbook.yml --check --diff       # shows which lines would change
```

| Problem | Cause / fix |
|---|---|
| The line is added again on every run | `regexp` missing or does not match the changed line |
| The wrong line is replaced | `regexp` matches several lines (only the last changes): make it precise (`^...$`) |
| The line is not found | Consider leading spaces or comment characters (`^\s*#?\s*`) |
| `backrefs` changes nothing | The expression does not match; with `backrefs: true` nothing is inserted then |
| Regex error (`bad escape`) | Backslashes escaped wrongly in YAML |
| File missing | Add `create: true` |
| Service fails after the change | Use `validate` and `backup: true`; restart through a handler |
| Line with variables stays unchanged | Variable undefined or the Jinja expression is not in quotes |

**Part 13 cheat sheet**

| Topic | Module and key parameters |
|---|---|
| Files/directories | `ansible.builtin.file`: `path`, `state` (`touch`/`directory`/`absent`/`link`), `owner`, `group`, `mode` |
| Reachability | `ansible.builtin.ping`: tests SSH + Python, `-vvv` on errors |
| Packages | `package`/`dnf`/`apt`: `name`, `state` (`present`/`latest`/`absent`), `update_cache` |
| Text block | `blockinfile`: `block`, `marker`, `insertafter/before`, `validate`, `state: absent` |
| Services | `service`/`systemd`: `state` (`started`/`restarted`/`reloaded`), `enabled`, `daemon_reload` |
| ACLs | `ansible.posix.acl`: `entity`, `etype`, `permissions`, `default`, `recursive`, `state` |
| Single line | `lineinfile`: `path`, `line`, `regexp`, `state`, `backrefs`, `validate` |

| Goal | Module |
|---|---|
| Create a file or folder, set permissions | `file` |
| Distribute a finished file | `copy` |
| File with variables | `template` |
| Set/change **one** line | `lineinfile` |
| Manage **several** lines as a block | `blockinfile` |
| Replace text everywhere | `replace` |
| Fine-grained permissions | `ansible.posix.acl` |
| Unpack an archive | `unarchive` |

Typical playbook order for a service: 1) install the package (`package`), 2) create directories (`file`), 3) manage configuration (`template` / `lineinfile` / `blockinfile`), 4) set permissions (`file` / `acl`), 5) start and enable (`service`), 6) verify (`wait_for` / `uri`), 7) handlers: reload/restart only on changes.

Ad hoc at a glance:

```bash
ansible all -m ping
ansible app_servers -b -m file -a "path=/opt/data state=directory mode=0755"
ansible app_servers -b -m package -a "name=httpd state=present"
ansible app_servers -b -m service -a "name=httpd state=started enabled=true"
ansible app_servers -b -m lineinfile -a "path=/etc/hosts line='10.0.0.5 db01'"
ansible app_servers -b -m command -a "getfacl /opt/data"
```

Debugging modules: `ansible-doc ansible.builtin.lineinfile` → `ansible-playbook --syntax-check` → `--check --diff` → `-vvv` → verify the result on the host (`grep`, `getfacl`, `systemctl status`, `ls -l`) → run twice: `changed=0` confirms idempotence.

---

## Part 14: Terraform IaC (Days 92-100)

Two Ansible topics first, **Jinja2 templates** and **conditionals** (Days 92-93), then **Terraform** on **AWS** (Days 94-100).

Names, CIDR ranges, regions, e-mail addresses and IDs are examples. The Terraform examples use the **AWS provider 5.x**: check argument names against the Terraform Registry documentation when you use a newer version. A lab may use an emulator or custom endpoint instead of real AWS. **AWS resources can cost money**: run `terraform destroy` after experiments.

### Day 92: Managing Jinja2 Templates Using Ansible

The **`ansible.builtin.template`** module creates files from **templates**. A template is normal text plus **Jinja2 expressions** that Ansible fills in with variables and facts, so each host gets its own configuration.

| Syntax | Meaning |
|---|---|
| `{{ variable }}` | Print a value |
| `{% ... %}` | Statement (loop, condition) |
| `{# ... #}` | Comment (not in the output) |
| `{{ var \| filter }}` | Apply a filter |

`templates/index.html.j2`:

```jinja
<!-- {{ ansible_managed }} -->
<html>
  <body>
    <h1>Welcome to {{ inventory_hostname }}</h1>
    <p>Operating system: {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
    <p>IP address: {{ ansible_default_ipv4.address }}</p>
    <p>Environment: {{ app_env | default('dev') | upper }}</p>
  </body>
</html>
```

```yaml
---
- name: Create a web page from a template
  hosts: app_servers
  become: true
  vars:
    app_env: staging
  tasks:
    - name: Deploy index.html
      ansible.builtin.template:
        src: index.html.j2
        dest: /var/www/html/index.html
        owner: apache
        group: apache
        mode: '0644'
        backup: true
```

Relative paths are searched in the **`templates/`** folder next to the playbook or role.

Conditions and loops in a template:

```jinja
{# Configuration for {{ inventory_hostname }} #}
server_name = {{ inventory_hostname }}
port = {{ http_port | default(8080) }}

{% if app_env == 'prod' %}
log_level = warn
debug = false
{% else %}
log_level = debug
debug = true
{% endif %}

{% for pkg in packages %}
package = {{ pkg }}
{% endfor %}

{% for host in groups['app_servers'] %}
backend {{ host }} {{ hostvars[host]['ansible_default_ipv4']['address'] }}:8080
{% endfor %}
```

Access to `hostvars[...]['ansible_default_ipv4']` requires that the **facts** of the other hosts were gathered (`gather_facts` in the play).

| Filter | Example | Result |
|---|---|---|
| `default` | `{{ x \| default('n/a') }}` | Fallback if undefined |
| `upper` / `lower` / `title` | `{{ name \| upper }}` | Letter case |
| `join` | `{{ list \| join(', ') }}` | List to text |
| `length` | `{{ list \| length }}` | Count |
| `int` / `float` / `bool` | `{{ '8080' \| int }}` | Type conversion |
| `replace` / `regex_replace` | `{{ s \| regex_replace('^v','') }}` | Replace text |
| `to_json` / `to_nice_json` / `to_nice_yaml` | `{{ dict \| to_nice_json }}` | Output as JSON/YAML |
| `sort` / `unique` | `{{ list \| sort }}` | Sort, remove duplicates |
| `b64encode` | `{{ s \| b64encode }}` | Base64 |
| `password_hash` | `{{ pw \| password_hash('sha512') }}` | Password hash |

| Variable | Content |
|---|---|
| `inventory_hostname` | Host name in the inventory |
| `ansible_hostname`, `ansible_fqdn` | Host name per facts |
| `ansible_default_ipv4.address` | Main IP |
| `ansible_os_family`, `ansible_distribution` | Operating system |
| `ansible_memtotal_mb`, `ansible_processor_vcpus` | Resources |
| `groups`, `hostvars` | All groups and their hosts, variables of all hosts |
| `ansible_managed` | "Managed by Ansible" notice |
| `ansible_date_time` | Date/time from the facts |

Show all facts with `ansible stapp01 -m setup`.

**Whitespace.** Ansible enables `trim_blocks` (the newline after a block tag is removed). Additionally `{%- if x -%}` removes whitespace before/after the tag.

Validate the generated file before it goes live:

```yaml
- name: Deploy the nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    validate: 'nginx -t -c %s'
  notify: Reload nginx
```

```bash
ansible-playbook template.yml --check --diff
ansible app_servers -m command -a "cat /var/www/html/index.html"
```

| Module | Use |
|---|---|
| `template` | File **with variables/logic**, full control of the content |
| `copy` | A **fixed** file without variables |
| `lineinfile` / `blockinfile` | Change only **parts** of an existing file |

| Problem | Cause / fix |
|---|---|
| `Could not find or access 'x.j2'` | File not in `templates/` or wrong path |
| `'var' is undefined` | Define the variable, or use `default()` |
| `TemplateSyntaxError: unexpected '}'` | Check braces and `endif`/`endfor` |
| `ansible_default_ipv4` missing | `gather_facts: false` in the play |
| Output has empty lines | Use `{%- ... -%}` |
| Braces should appear literally | Use a Jinja2 raw block |
| Task always reports `changed` | An expression changes on each run (for example a timestamp) |

### Day 93: Using Ansible Conditionals

**`when`** runs a task only if a condition holds. It is the basis for playbooks that react correctly on **different systems** and in **different situations**.

```yaml
- name: Install only on RedHat systems
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_os_family == "RedHat"
```

`when` contains a Jinja2 expression **without** `{{ }}`.

| Operator | Example |
|---|---|
| `==`, `!=` | `ansible_distribution == "Ubuntu"` |
| `>`, `>=`, `<`, `<=` | `ansible_memtotal_mb >= 2048` |
| `and`, `or`, `not` | `a and (b or not c)` |
| `in`, `not in` | `"httpd" in packages` |
| `is defined` / `is not defined` | `app_port is defined` |
| `is none` | `value is none` |
| `\| bool` | `enable_feature \| bool` |

A **list** of conditions is combined with **AND**:

```yaml
- name: Only on Ubuntu 22.04 or newer
  ansible.builtin.apt:
    name: apache2
    state: present
  when:
    - ansible_distribution == "Ubuntu"
    - ansible_distribution_major_version | int >= 22
```

OR: `when: ansible_distribution == "Ubuntu" or ansible_distribution == "Debian"` or `when: ansible_os_family in ["RedHat", "Rocky", "AlmaLinux"]`.

| Fact | Example values |
|---|---|
| `ansible_os_family` | `RedHat`, `Debian`, `Suse` |
| `ansible_distribution` | `CentOS`, `Ubuntu`, `Rocky` |
| `ansible_distribution_major_version` | `"8"`, `"22"` (a string: compare with `\| int`) |
| `ansible_architecture` | `x86_64`, `aarch64` |
| `ansible_memtotal_mb`, `ansible_processor_vcpus` | RAM in MB, number of vCPUs |
| `inventory_hostname`, `group_names` | Inventory name, groups of the host |

**Use results of earlier tasks (`register`):**

```yaml
- name: Check whether the configuration file exists
  ansible.builtin.stat:
    path: /etc/app/app.conf
  register: conf_file

- name: Create a default configuration
  ansible.builtin.copy:
    src: app.conf
    dest: /etc/app/app.conf
  when: not conf_file.stat.exists

- name: Check the service
  ansible.builtin.command: systemctl is-active httpd
  register: httpd_status
  changed_when: false
  failed_when: false

- name: Start the service if it is not active
  ansible.builtin.service:
    name: httpd
    state: started
  when: httpd_status.stdout != "active"
```

Useful properties of a registered result: `.rc`, `.stdout`, `.stderr`, `.changed`, `.failed`, `.skipped`, `.stdout_lines`. Tests: `result is failed`, `is succeeded`, `is changed`, `is skipped`.

With a loop, `when` is evaluated **per item**:

```yaml
- name: Install only selected packages
  ansible.builtin.package:
    name: "{{ item.name }}"
    state: present
  loop:
    - { name: httpd,  install: true }
    - { name: telnet, install: false }
  when: item.install
```

For several tasks use a `block`:

```yaml
- block:
    - name: Install the package
      ansible.builtin.dnf:
        name: httpd
        state: present
    - name: Start the service
      ansible.builtin.service:
        name: httpd
        state: started
  when: ansible_os_family == "RedHat"
```

Custom success and change criteria:

```yaml
- name: Run a script
  ansible.builtin.command: /opt/check.sh
  register: check
  changed_when: "'UPDATED' in check.stdout"
  failed_when: check.rc not in [0, 2]
```

With `import_tasks` the condition is applied to **every task** of the file; with `include_tasks` it applies to the **include** itself.

Retry until a condition is met:

```yaml
- name: Wait until the application answers
  ansible.builtin.uri:
    url: http://localhost:8080/health
    status_code: 200
  register: health
  until: health.status == 200
  retries: 10
  delay: 5
```

Check prerequisites with `assert`:

```yaml
- name: Check prerequisites
  ansible.builtin.assert:
    that:
      - ansible_memtotal_mb >= 1024
      - ansible_distribution in ["Rocky", "AlmaLinux", "CentOS"]
    fail_msg: "The server does not meet the minimum requirements"
    success_msg: "Prerequisites met"
```

More tests: `path is exists` (on the control node), `name is match("^web")` (regex at the start), `name is search("prod")`, `version is version('2.0', '>=')`, `value is string`, `value is number`.

| Pitfall | Fix |
|---|---|
| `when: "{{ var }} == 1"` | **Without** `{{ }}`: `when: var == 1` |
| A number compared as a string (`"22" >= 20`) | Convert with `\| int` |
| A boolean as a string (`"false"` is truthy) | Use `\| bool` |
| Undefined variable | Check `is defined` or use `default()` |
| Tasks skipped for no apparent reason | Print the variable with `debug` |
| YAML reads `yes`/`no`/`on` as booleans | Quote strings |

```yaml
- ansible.builtin.debug:
    msg: "OS: {{ ansible_os_family }}, version: {{ ansible_distribution_major_version }}"
```

### Terraform: Basics

**Terraform** (HashiCorp) describes infrastructure **declaratively** in configuration files (HCL, extension `.tf`). It works out **what has to change** and applies it through the provider APIs (AWS, Azure, Google Cloud, Kubernetes, ...). This is **Infrastructure as Code (IaC)**.

| Term | Meaning |
|---|---|
| Provider | Plugin for a vendor (for example `hashicorp/aws`) |
| Resource | An object to manage (VPC, EC2 instance, ...) |
| Data source | Reads existing information (for example the latest AMI) |
| Variable | Input parameter |
| Output | Value printed after apply (for example an IP address) |
| State | Record of the objects Terraform manages (`terraform.tfstate`) |
| Module | Reusable package of resources |
| Plan | Preview of the changes |

```text
project/
├── main.tf            # resources
├── providers.tf       # provider configuration
├── variables.tf       # variables
├── outputs.tf         # outputs
├── terraform.tfvars   # variable values (do not commit secrets!)
└── .gitignore         # .terraform/, *.tfstate, secret *.tfvars
```

`providers.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.region
}
```

Never put credentials in code. Use environment variables, a profile or an instance role:

```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="us-east-1"
```

`variables.tf` and `outputs.tf`:

```hcl
variable "region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "tags" {
  type    = map(string)
  default = { Project = "devops-lab" }
}

output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}
```

```bash
terraform apply -var="region=eu-central-1"
terraform apply -var-file="prod.tfvars"
export TF_VAR_region="eu-central-1"
```

Workflow:

```bash
terraform init            # download providers, initialize the backend
terraform fmt             # format the code
terraform validate        # check syntax and structure
terraform plan            # preview the changes
terraform plan -out=tfplan
terraform apply           # apply (asks for confirmation)
terraform apply tfplan
terraform apply -auto-approve
terraform output
terraform show
terraform state list
terraform destroy
terraform destroy -target=aws_instance.web
```

Plan symbols: `+` create, `-` delete, `~` change, `-/+` replace (delete and recreate).

Referencing resources creates dependencies automatically (`vpc_id = aws_vpc.main.id`). Use `depends_on = [aws_internet_gateway.igw]` for explicit dependencies.

```hcl
resource "aws_subnet" "private" {
  count      = 2
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.${count.index + 10}.0/24"
}

resource "aws_s3_bucket" "b" {
  for_each = toset(["logs", "assets"])        # preferred over count: stable keys
  bucket   = "devops-lab-${each.key}"
}

locals {
  name_prefix = "devops-lab"
}

data "aws_availability_zones" "available" {
  state = "available"
}
```

**State** links your code to real resources. It often contains **sensitive data** (passwords, keys): do not commit it. Teams use a **remote backend** with locking:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "lab/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

```bash
terraform state show aws_vpc.main
terraform import aws_vpc.main vpc-0abc123       # adopt an existing resource
terraform state rm aws_instance.web             # remove from state, do not delete
```

Best practices: pin Terraform and provider **versions**; run `fmt` and `validate` before each commit; **always read the plan** before `apply`; no secrets in code (`sensitive = true` for variables and outputs); **remote state with locking** for teams; meaningful **tags** (`Name`, `Project`, `Environment`); reuse through **modules**; small, self-contained changes.

| Error | Cause / fix |
|---|---|
| `No valid credential sources found` | AWS credentials missing (environment variables/profile) |
| `Missing required argument` | A required argument is missing: check the docs |
| `Reference to undeclared resource` | Typo in a resource name |
| `Error acquiring the state lock` | Another run is active or aborted: `terraform force-unlock <ID>` |
| `Provider requires a newer Terraform` | Align `required_version` and provider version |
| `... already exists` | Resource exists: `terraform import` or change the name |
| `UnauthorizedOperation` | IAM rights of the user are not sufficient |
| `Cycle` | Circular dependency between resources |

### Day 94: Create a VPC Using Terraform

A **VPC (Virtual Private Cloud)** is an **isolated virtual network** in AWS. It holds subnets, routing and resources such as EC2 instances.

```text
VPC 10.0.0.0/16
├── Public subnet  10.0.1.0/24  --> route 0.0.0.0/0 --> Internet Gateway
└── Private subnet 10.0.2.0/24  --> no direct internet access
```

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "devops-vpc"
  }
}

output "vpc_id" {
  value = aws_vpc.main.id
}
```

```bash
terraform init && terraform plan && terraform apply
terraform output vpc_id
```

| Argument | Meaning |
|---|---|
| `cidr_block` | IP range of the VPC (for example `10.0.0.0/16`) |
| `enable_dns_support` | DNS resolution inside the VPC |
| `enable_dns_hostnames` | DNS names for instances with a public IP |
| `instance_tenancy` | `default` or `dedicated` |
| `tags` | Metadata (`Name` shows in the console) |

**VPC with a public subnet and internet access:**

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = true

  tags = { Name = "devops-public-subnet" }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "devops-igw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = { Name = "devops-public-rt" }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

With variables: define `variable "vpc_cidr"` and `variable "vpc_name"`, then `cidr_block = var.vpc_cidr` and `tags = { Name = var.vpc_name }`.

| Plan | Example |
|---|---|
| VPC | `10.0.0.0/16` (65,536 addresses) |
| Public subnet AZ-a / AZ-b | `10.0.1.0/24` / `10.0.2.0/24` |
| Private subnet AZ-a / AZ-b | `10.0.11.0/24` / `10.0.12.0/24` |

AWS reserves **5 addresses** per subnet. Ranges must not overlap. Private ranges per RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

Verify with `terraform show`, `terraform state list`, `aws ec2 describe-vpcs --filters "Name=tag:Name,Values=devops-vpc"`. Clean up with `terraform destroy`.

| Problem | Cause / fix |
|---|---|
| `VpcLimitExceeded` | Limit of 5 VPCs per region: delete unused ones or raise the limit |
| `InvalidVpc.Range` | Invalid CIDR block (prefix between `/16` and `/28`) |
| `InvalidSubnet.Conflict` | Subnet overlaps another |
| `DependencyViolation` on delete | Dependent resources (subnets, IGW, network interfaces) still exist |
| No internet connectivity | Route to the IGW or the route table association is missing |

### Day 95: Create a Security Group Using Terraform

A **security group (SG)** is a **stateful virtual firewall** for resources such as EC2 instances. It has **allow rules only**; everything else is denied.

| Property | Meaning |
|---|---|
| Stateful | Replies to allowed requests are allowed automatically |
| Allow rules only | There are no deny rules |
| Default | Inbound: everything denied. Outbound: everything allowed |
| VPC-bound | Each SG belongs to exactly one VPC |

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allows SSH, HTTP and HTTPS"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "SSH from the office network"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["203.0.113.0/24"]
  }

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "All outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "web-sg" }
}

output "web_sg_id" {
  value = aws_security_group.web.id
}
```

> **Security:** do **not** open SSH (port 22) to `0.0.0.0/0`. Limit it to known ranges or, better, use **AWS Systems Manager Session Manager** (no open port needed).

| Rule field | Meaning |
|---|---|
| `from_port` / `to_port` | Port range (the same value for a single port) |
| `protocol` | `tcp`, `udp`, `icmp` or `-1` (all) |
| `cidr_blocks` / `ipv6_cidr_blocks` | Allowed IPv4 / IPv6 ranges |
| `security_groups` | Allow traffic from **other security groups** |
| `self` | Allow traffic from members of the same SG |
| `prefix_list_ids` | Managed prefix lists |
| `description` | Description of the rule |

Access between groups (multi-tier):

```hcl
resource "aws_security_group" "db" {
  name        = "db-sg"
  description = "Database reachable only from the web server"
  vpc_id      = aws_vpc.main.id

  ingress {
    description     = "MySQL from the web server"
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.web.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "db-sg" }
}
```

Rules from a variable with `dynamic`:

```hcl
variable "allowed_ports" {
  type    = list(number)
  default = [80, 443]
}

resource "aws_security_group" "web" {
  name   = "web-sg"
  vpc_id = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.allowed_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

Rules as separate resources (recommended with a recent provider):

```hcl
resource "aws_security_group" "app" {
  name   = "app-sg"
  vpc_id = aws_vpc.main.id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.app.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.app.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}
```

If you mix **inline rules** and **separate rule resources** for the same SG, they overwrite each other. Choose one way.

| | Security group | Network ACL |
|---|---|---|
| Level | Instance / network interface | Subnet |
| State | **Stateful** | **Stateless** (rules for both directions) |
| Rules | Allow only | Allow and deny |
| Evaluation | All rules | In rule-number order |

| Problem | Cause / fix |
|---|---|
| `InvalidGroup.Duplicate` | Name already used in the VPC |
| `DependencyViolation` on delete | SG still used by an instance or another SG |
| Connection refused/timeout | Rule missing, wrong port/protocol, source IP does not match |
| Change replaces the SG (`-/+`) | Changing `name`/`vpc_id` forces a new SG: use `name_prefix` and `lifecycle { create_before_destroy = true }` |
| Rules keep being overwritten | Inline and separate rules mixed |
| SSH fails despite an open port | Check route/IGW, public IP, NACL, OS firewall |

### Day 96: Create an EC2 Instance Using Terraform

An **EC2 instance** is a virtual server in AWS, created with **`aws_instance`**.

AMI IDs differ per region, so look the image up with a filter:

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}
```

SSH key pair:

```hcl
resource "tls_private_key" "ssh" {
  algorithm = "ED25519"
}

resource "aws_key_pair" "devops" {
  key_name   = "devops-key"
  public_key = tls_private_key.ssh.public_key_openssh
}

resource "local_file" "private_key" {
  content         = tls_private_key.ssh.private_key_openssh
  filename        = "${path.module}/devops-key.pem"
  file_permission = "0400"
}
```

> The private key ends up in the **state**. For production use an existing key pair (`key_name = "existing-key"`) or SSM Session Manager.

```hcl
resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.devops.key_name
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]

  user_data = <<-EOF
    #!/bin/bash
    dnf install -y httpd
    systemctl enable --now httpd
    echo "Hello from $(hostname -f)" > /var/www/html/index.html
  EOF

  root_block_device {
    volume_size = 10
    volume_type = "gp3"
    encrypted   = true
  }

  metadata_options {
    http_tokens = "required"        # enforce IMDSv2
  }

  tags = {
    Name        = "devops-web"
    Environment = "dev"
  }
}

output "instance_id" {
  value = aws_instance.web.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

| Argument | Meaning |
|---|---|
| `ami` | Image for the operating system |
| `instance_type` | Size (`t3.micro`, `t3.small`, `m5.large`, ...) |
| `key_name` | SSH key pair |
| `subnet_id` | Subnet of the instance |
| `vpc_security_group_ids` | Security groups |
| `associate_public_ip_address` | Assign a public IP or not |
| `iam_instance_profile` | IAM role for the instance (Day 97) |
| `user_data` | Startup script on first boot |
| `root_block_device` / `ebs_block_device` | Root volume (size, type, encryption) / extra volumes |
| `monitoring` | Detailed CloudWatch monitoring (1-minute) |
| `tags` | Metadata (`Name`!) |

```bash
terraform init && terraform plan && terraform apply
terraform output public_ip

curl http://$(terraform output -raw public_ip)
ssh -i devops-key.pem ec2-user@$(terraform output -raw public_ip)
sudo cat /var/log/cloud-init-output.log        # user_data problems
```

Default users: **`ec2-user`** (Amazon Linux), `ubuntu` (Ubuntu), `admin` (Debian), `rocky` (Rocky Linux).

Several instances:

```hcl
resource "aws_instance" "web" {
  count         = 2
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.public.id
  tags          = { Name = "web-${count.index + 1}" }
}

output "public_ips" {
  value = aws_instance.web[*].public_ip
}
```

Lifecycle:

```hcl
lifecycle {
  create_before_destroy = true
  ignore_changes        = [ami]          # a new AMI does not replace the instance automatically
}
```

Changes to `ami` or `user_data` force a **new instance** (`-/+`). Watch the plan.

| Problem | Cause / fix |
|---|---|
| `InvalidAMIID.NotFound` | AMI does not exist in this region: use the data source |
| `UnauthorizedOperation` | IAM rights missing |
| `InvalidKeyPair.NotFound` | Key pair does not exist in the region |
| `VPCIdNotSpecified` | Subnet/SG without a VPC reference |
| `InstanceLimitExceeded` / `Unsupported` | Quota, or instance type not available in the AZ |
| SSH timeout | No public IP, route/IGW, SG, wrong user |
| `user_data` did not run | Shebang missing or script error: read `cloud-init-output.log` |
| Plan wants to replace the instance | An argument forces replacement (`ami`, `subnet_id`, `user_data`) |

### Day 97: Create an IAM Policy Using Terraform

**IAM (Identity and Access Management)** controls **who** (user, role) may do **what** (actions) on **which resources**. A **policy** is a JSON document with those permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `Effect` | `Allow` or `Deny` (an explicit Deny always wins) |
| `Action` | Allowed/denied API actions (`service:Action`) |
| `Resource` | Affected resources (ARN) |
| `Condition` | Optional conditions (IP, tags, MFA, ...) |
| `Principal` | **Only in trust policies/resource policies**: who may assume the role |

**Variant 1: JSON with `jsonencode`**

```hcl
resource "aws_iam_policy" "s3_read" {
  name        = "s3-read-policy"
  description = "Read access to an S3 bucket"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:ListBucket"]
        Resource = [
          "arn:aws:s3:::my-bucket",
          "arn:aws:s3:::my-bucket/*"
        ]
      }
    ]
  })
}
```

**Variant 2: data source `aws_iam_policy_document` (recommended)**

```hcl
data "aws_iam_policy_document" "s3_read" {
  statement {
    sid       = "ListBucket"
    effect    = "Allow"
    actions   = ["s3:ListBucket"]
    resources = ["arn:aws:s3:::my-bucket"]
  }

  statement {
    sid       = "ReadObjects"
    effect    = "Allow"
    actions   = ["s3:GetObject"]
    resources = ["arn:aws:s3:::my-bucket/*"]
  }
}

resource "aws_iam_policy" "s3_read" {
  name   = "s3-read-policy"
  policy = data.aws_iam_policy_document.s3_read.json
}
```

Attach the policy to a user:

```hcl
resource "aws_iam_user" "dev" {
  name = "dev-user"
}

resource "aws_iam_user_policy_attachment" "dev_s3" {
  user       = aws_iam_user.dev.name
  policy_arn = aws_iam_policy.s3_read.arn
}
```

**Role for EC2 (instance profile).** A **role** has a **trust policy** (who may assume it) and **permission policies**:

```hcl
data "aws_iam_policy_document" "ec2_assume" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "ec2_role" {
  name               = "ec2-s3-read-role"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume.json
}

resource "aws_iam_role_policy_attachment" "ec2_s3" {
  role       = aws_iam_role.ec2_role.name
  policy_arn = aws_iam_policy.s3_read.arn
}

resource "aws_iam_instance_profile" "ec2_profile" {
  name = "ec2-s3-read-profile"
  role = aws_iam_role.ec2_role.name
}

resource "aws_instance" "web" {
  ami                  = data.aws_ami.amazon_linux.id
  instance_type        = "t3.micro"
  iam_instance_profile = aws_iam_instance_profile.ec2_profile.name
}
```

The instance receives **temporary credentials** automatically through the metadata service. Do **not** store access keys on the server.

| Policy type | Description |
|---|---|
| AWS managed | Provided by AWS, for example `arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess` |
| Customer managed | Created by you (`aws_iam_policy`), reusable |
| Inline | Bound directly to a user/role (`aws_iam_role_policy`) |
| Resource-based | Attached to a resource (S3 bucket policy, SQS, ...) |

```hcl
resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.ec2_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}
```

**Least privilege:** allow only the **actions** needed (not `"Action": "*"`), use **specific resources** instead of `"Resource": "*"`, prefer **roles** over long-lived access keys, use **conditions** (for example source IP), and review regularly with **IAM Access Analyzer**.

```bash
terraform plan
aws iam get-policy --policy-arn <arn>
aws iam list-attached-role-policies --role-name ec2-s3-read-role
aws sts get-caller-identity                 # which identity am I?
# on the instance:
aws sts get-caller-identity && aws s3 ls s3://my-bucket
```

| Problem | Cause / fix |
|---|---|
| `MalformedPolicyDocument` | Faulty JSON/HCL, invalid action, wrong ARN |
| `EntityAlreadyExists` | Name already used (IAM names are unique per account) |
| `AccessDenied` at use | Action/resource missing in the policy, another `Deny` or an SCP |
| Instance gets no permissions | Instance profile not attached or role missing |
| `NoSuchEntity` | Role/policy does not exist yet: create the dependency by reference |
| Changes take effect late | IAM is **eventually consistent**: wait a few seconds |
| Role cannot be assumed | The trust policy (`Principal`) does not match the service |

### Day 98: Launch EC2 in a Private VPC Subnet Using Terraform

A **private subnet** has **no direct route to the internet gateway**. Instances inside are not publicly reachable: the standard place for application and database servers.

```text
Internet
   │
Internet Gateway
   │
Public subnet (NAT gateway, bastion/load balancer)
   │
Private subnet --> EC2 (private IP only), outbound through NAT
```

```hcl
resource "aws_subnet" "private" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.11.0/24"
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = false

  tags = { Name = "devops-private-subnet" }
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "devops-private-rt" }
}

resource "aws_route_table_association" "private" {
  subnet_id      = aws_subnet.private.id
  route_table_id = aws_route_table.private.id
}
```

Without a `0.0.0.0/0` route the subnet has **no** internet access.

**Outbound access through a NAT gateway (optional)**, for example for package updates:

```hcl
resource "aws_eip" "nat" {
  domain = "vpc"
}

resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id           # the NAT gateway lives in the PUBLIC subnet
  tags          = { Name = "devops-nat" }

  depends_on = [aws_internet_gateway.igw]
}

resource "aws_route" "private_nat" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.nat.id
}
```

> **Cost:** a NAT gateway is billed per hour and per GB processed. Delete it after lab tests.

Security group for internal access only:

```hcl
resource "aws_security_group" "private_app" {
  name        = "private-app-sg"
  description = "Access only from inside the VPC"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "SSH from the VPC"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]
  }

  ingress {
    description     = "App port from the web server"
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.web.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "private-app-sg" }
}
```

The instance:

```hcl
resource "aws_instance" "private_app" {
  ami                         = data.aws_ami.amazon_linux.id
  instance_type               = "t3.micro"
  subnet_id                   = aws_subnet.private.id
  vpc_security_group_ids      = [aws_security_group.private_app.id]
  associate_public_ip_address = false
  key_name                    = aws_key_pair.devops.key_name
  iam_instance_profile        = aws_iam_instance_profile.ec2_profile.name

  metadata_options {
    http_tokens = "required"
  }

  tags = { Name = "devops-private-app" }
}

output "private_ip" {
  value = aws_instance.private_app.private_ip
}
```

There is **no** `public_ip` output.

| Way in | Description |
|---|---|
| **SSM Session Manager** (recommended) | Shell without open ports or bastion; role with `AmazonSSMManagedInstanceCore` |
| Bastion host | Small instance in the public subnet, SSH onward |
| VPN / Direct Connect | Connection from the company network into the VPC |
| Load balancer | Public access to the application, not to the server |

```bash
ssh -J ec2-user@<bastion-public-ip> ec2-user@<private-ip> -i devops-key.pem
aws ssm start-session --target <instance-id>
```

Without a NAT gateway, SSM needs **VPC endpoints** in the private subnet:

```hcl
locals {
  ssm_services = ["ssm", "ssmmessages", "ec2messages"]
}

resource "aws_vpc_endpoint" "ssm" {
  for_each            = toset(local.ssm_services)
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.${var.region}.${each.key}"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = [aws_subnet.private.id]
  security_group_ids  = [aws_security_group.private_app.id]
  private_dns_enabled = true
}
```

The endpoint security group must allow **HTTPS (443) from the VPC**. Verify with `terraform output private_ip`, `aws ec2 describe-instances --instance-ids <id> --query "Reservations[].Instances[].[PrivateIpAddress,PublicIpAddress]"` and, from the bastion, `curl http://<private-ip>:8080`.

| Problem | Cause / fix |
|---|---|
| Instance has no internet access | Route to the NAT gateway missing, or NAT is in the wrong (private) subnet |
| SSH from outside impossible | Intended: no public IP. Use a bastion or SSM |
| SSM connection fails | Role lacks the SSM policy, no NAT/endpoints, agent not running |
| Timeout between subnets | Security group does not allow the source, NACL blocks |
| NAT gateway stays `pending`/fails | Elastic IP missing, subnet without an IGW route |
| `terraform destroy` hangs | NAT gateway/endpoints/network interfaces still exist: let dependencies finish |
| Unexpectedly high cost | Delete NAT gateways and Elastic IPs after testing |

### Day 99: Attach an IAM Policy for DynamoDB Access Using Terraform

**Amazon DynamoDB** is a managed NoSQL database. Applications on EC2 should use it **without access keys**, through an **IAM role** with **least privilege**.

```hcl
resource "aws_dynamodb_table" "orders" {
  name         = "orders"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "order_id"
  range_key    = "created_at"

  attribute {
    name = "order_id"
    type = "S"
  }

  attribute {
    name = "created_at"
    type = "N"
  }

  point_in_time_recovery {
    enabled = true
  }

  server_side_encryption {
    enabled = true
  }

  tags = { Name = "orders" }
}
```

| Argument | Meaning |
|---|---|
| `billing_mode` | `PAY_PER_REQUEST` (pay per use) or `PROVISIONED` (fixed capacity, then `read_capacity`/`write_capacity`) |
| `hash_key` | Partition key |
| `range_key` | Sort key (optional) |
| `attribute` | Declare **key attributes only**; types `S`, `N`, `B` |

Policy with minimal permissions:

```hcl
data "aws_iam_policy_document" "dynamodb_access" {
  statement {
    sid    = "TableReadWrite"
    effect = "Allow"

    actions = [
      "dynamodb:GetItem",
      "dynamodb:PutItem",
      "dynamodb:UpdateItem",
      "dynamodb:DeleteItem",
      "dynamodb:Query",
      "dynamodb:Scan",
      "dynamodb:BatchGetItem",
      "dynamodb:BatchWriteItem"
    ]

    resources = [
      aws_dynamodb_table.orders.arn,
      "${aws_dynamodb_table.orders.arn}/index/*"
    ]
  }
}

resource "aws_iam_policy" "dynamodb_access" {
  name        = "dynamodb-orders-access"
  description = "Read and write access to the orders table"
  policy      = data.aws_iam_policy_document.dynamodb_access.json
}
```

A **read-only** variant uses `dynamodb:GetItem`, `dynamodb:Query`, `dynamodb:Scan`, `dynamodb:BatchGetItem` and `dynamodb:DescribeTable`.

Role, attachment and instance profile:

```hcl
data "aws_iam_policy_document" "ec2_assume" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "app" {
  name               = "app-dynamodb-role"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume.json
}

resource "aws_iam_role_policy_attachment" "app_dynamodb" {
  role       = aws_iam_role.app.name
  policy_arn = aws_iam_policy.dynamodb_access.arn
}

resource "aws_iam_instance_profile" "app" {
  name = "app-dynamodb-profile"
  role = aws_iam_role.app.name
}

resource "aws_instance" "app" {
  ami                  = data.aws_ami.amazon_linux.id
  instance_type        = "t3.micro"
  subnet_id            = aws_subnet.private.id
  iam_instance_profile = aws_iam_instance_profile.app.name
  tags                 = { Name = "app-with-dynamodb" }
}
```

Alternatives: `aws_iam_user_policy_attachment` (user) or `aws_iam_group_policy_attachment` (group).

Finer limits with conditions (note `$$` to escape the dollar sign in Terraform):

```hcl
statement {
  effect    = "Allow"
  actions   = ["dynamodb:GetItem", "dynamodb:Query"]
  resources = [aws_dynamodb_table.orders.arn]

  condition {
    test     = "ForAllValues:StringEquals"
    variable = "dynamodb:LeadingKeys"          # only rows with a specific partition key
    values   = ["$${aws:userid}"]
  }
}
```

Other condition keys: `dynamodb:Attributes`, `dynamodb:Select`.

Test the access on the instance (with the role):

```bash
aws sts get-caller-identity
aws dynamodb put-item --table-name orders \
    --item '{"order_id":{"S":"A-1"},"created_at":{"N":"1700000000"}}' --region us-east-1
aws dynamodb get-item --table-name orders \
    --key '{"order_id":{"S":"A-1"},"created_at":{"N":"1700000000"}}' --region us-east-1
aws dynamodb scan --table-name orders --region us-east-1

aws iam simulate-principal-policy --policy-source-arn <role-arn> \
    --action-names dynamodb:PutItem dynamodb:DeleteTable --resource-arns <table-arn>
```

An instance in a **private subnet without NAT** reaches DynamoDB through a free **gateway endpoint**:

```hcl
resource "aws_vpc_endpoint" "dynamodb" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.${var.region}.dynamodb"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [aws_route_table.private.id]
}
```

| Problem | Cause / fix |
|---|---|
| `AccessDeniedException` | Action missing in the policy, wrong table ARN, wrong region |
| `ResourceNotFoundException` | Table does not exist in this region/account |
| `ValidationException` on `put-item` | Key attribute missing or wrong type |
| `Unable to locate credentials` | Instance profile not attached, IMDS blocked |
| Connection hangs in a private subnet | Neither NAT nor a gateway endpoint exists |
| Index access fails | `"${table_arn}/index/*"` is missing in `resources` |
| `terraform destroy` does not delete the table | `deletion_protection_enabled` is on: turn it off first |

### Day 100: Create and Configure an Alarm Using CloudWatch Using Terraform

**Amazon CloudWatch** collects **metrics** (CPU, network, disk, ...). An **alarm** watches a metric and triggers an **action** when a threshold is crossed, for example a notification through **SNS**.

```text
EC2 instance --> metric CPUUtilization --> CloudWatch alarm --> SNS topic --> e-mail / Lambda / ...
```

```hcl
resource "aws_sns_topic" "alerts" {
  name = "devops-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = "admin@example.com"
}
```

The recipient must confirm the AWS **confirmation e-mail**, otherwise no messages arrive.

```hcl
resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "ec2-cpu-high"
  alarm_description   = "CPU utilization of the instance above 80 percent"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  treat_missing_data  = "notBreaching"

  dimensions = {
    InstanceId = aws_instance.web.id
  }

  alarm_actions = [aws_sns_topic.alerts.arn]
  ok_actions    = [aws_sns_topic.alerts.arn]

  tags = { Name = "ec2-cpu-high" }
}
```

| Argument | Meaning |
|---|---|
| `alarm_name` | Unique name |
| `metric_name` / `namespace` | Metric and service (for example `CPUUtilization` in `AWS/EC2`) |
| `dimensions` | Narrow to one resource (`InstanceId`) |
| `statistic` | `Average`, `Sum`, `Minimum`, `Maximum`, `SampleCount` |
| `period` | Evaluation interval in seconds (60, 300, ...) |
| `evaluation_periods` | Number of intervals considered |
| `datapoints_to_alarm` | How many of them must breach ("M out of N") |
| `threshold` / `comparison_operator` | Threshold and comparison (`GreaterThanThreshold`, `GreaterThanOrEqualToThreshold`, `LessThanThreshold`, `LessThanOrEqualToThreshold`) |
| `treat_missing_data` | `missing`, `notBreaching`, `breaching`, `ignore` |
| `alarm_actions` / `ok_actions` / `insufficient_data_actions` | Actions on entering **ALARM** / **OK** / **INSUFFICIENT_DATA** |

| State | Meaning |
|---|---|
| `OK` | Threshold not breached |
| `ALARM` | Threshold breached |
| `INSUFFICIENT_DATA` | Not enough data (for example a new or stopped instance) |

More useful alarms:

```hcl
# failed system status check, with automatic recovery
resource "aws_cloudwatch_metric_alarm" "status_check" {
  alarm_name          = "ec2-status-check-failed"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "StatusCheckFailed_System"
  namespace           = "AWS/EC2"
  period              = 60
  statistic           = "Maximum"
  threshold           = 0

  dimensions = {
    InstanceId = aws_instance.web.id
  }

  alarm_actions = [
    aws_sns_topic.alerts.arn,
    "arn:aws:automate:${var.region}:ec2:recover"
  ]
}
```

Low CPU (cost hint): `comparison_operator = "LessThanThreshold"`, `threshold = 5`, `evaluation_periods = 12`, `period = 300`. DynamoDB throttling: `metric_name = "ThrottledRequests"`, `namespace = "AWS/DynamoDB"`, `dimensions = { TableName = aws_dynamodb_table.orders.name }`, `statistic = "Sum"`, `threshold = 1`.

Memory and disk usage are **not** standard metrics: install the **CloudWatch Agent** on the instance (namespace `CWAgent`).

With variables:

```hcl
variable "cpu_threshold" {
  type    = number
  default = 80
}

variable "alert_email" {
  type = string
}
```

```bash
terraform apply -var="alert_email=admin@example.com" -var="cpu_threshold=70"

# test: create CPU load on the instance
sudo dnf install -y stress-ng && stress-ng --cpu 2 --timeout 600s

aws cloudwatch describe-alarms --alarm-names ec2-cpu-high \
    --query "MetricAlarms[].[AlarmName,StateValue,StateReason]"
aws cloudwatch set-alarm-state --alarm-name ec2-cpu-high --state-value ALARM --state-reason "Test"
```

| Monitoring | Interval | Cost |
|---|---|---|
| Standard | 5 minutes | Free |
| Detailed (`monitoring = true`) | 1 minute | Extra cost |

A period of 60 seconds needs detailed monitoring.

Best practices: sensible thresholds and several evaluation periods to avoid false alarms; choose `treat_missing_data` consciously (`notBreaching` for stopped instances); always set **`ok_actions`** so you learn when it recovered; tag alarms and name them clearly; route notifications to **Teams/Slack/PagerDuty** (through SNS/Lambda); manage alarms **as code**, not in the console.

| Problem | Cause / fix |
|---|---|
| Alarm stays `INSUFFICIENT_DATA` | Wrong namespace/dimension, instance stopped, metric not there yet |
| No e-mail despite an alarm | SNS subscription not confirmed, spam folder |
| Alarm never triggers | Threshold/operator wrong, `period × evaluation_periods` too long |
| `Invalid ... dimensions` | Wrong dimension name (`InstanceId`, `TableName`, ...) |
| Alarm flaps | Period too short: raise `datapoints_to_alarm`/`evaluation_periods` |
| `ec2:recover` action fails | Only for supported instance types; check the region in the ARN |
| Alarm still visible after `destroy` | Created manually or state drift: `terraform import` or delete in the console |

**Part 14 cheat sheet**

| Topic | Key points |
|---|---|
| Jinja2 templates (Day 92) | `template` module, `{{ }}`, `{% %}`, filters (`default`, `join`, `to_nice_json`), `validate` |
| Ansible conditionals (Day 93) | `when` without `{{ }}`, facts, `register`, `is defined`, `failed_when`, `assert`, `until` |
| Terraform workflow | `init` → `fmt` → `validate` → `plan` → `apply` → `destroy` |
| VPC (Day 94) | `aws_vpc`, `aws_subnet`, `aws_internet_gateway`, `aws_route_table` + association |
| Security group (Day 95) | `aws_security_group`, `ingress`/`egress`, stateful, `security_groups` for multi-tier |
| EC2 (Day 96) | `aws_instance`, AMI via `data "aws_ami"`, key pair, `user_data`, tags |
| IAM policy (Day 97) | `aws_iam_policy_document`, `aws_iam_role`, attachment, `aws_iam_instance_profile` |
| Private subnet (Day 98) | No IGW route, `associate_public_ip_address = false`, NAT/SSM/bastion |
| DynamoDB access (Day 99) | `aws_dynamodb_table`, policy on the table ARN (+ `/index/*`), role via instance profile |
| CloudWatch alarm (Day 100) | `aws_cloudwatch_metric_alarm`, SNS topic, `alarm_actions`, `treat_missing_data` |

| Command | Purpose |
|---|---|
| `terraform init` | Load providers, set up the backend |
| `terraform fmt` / `validate` | Format / check |
| `terraform plan [-out=f]` | Preview the changes |
| `terraform apply [f]` | Apply the changes |
| `terraform destroy` | Delete everything |
| `terraform output [-raw] name` | Show outputs |
| `terraform state list/show/rm` | Inspect state |
| `terraform import addr id` | Adopt an existing resource |
| `terraform apply -replace=addr` | Force a resource to be recreated |
| `terraform providers` | Show the providers in use |

How the AWS resources fit together:

```text
VPC
├── Internet Gateway ── route table (public) ── public subnet ── NAT gateway
│                                                  └── web server (EC2 + security group)
└── route table (private, route to NAT) ── private subnet
                                              └── app server (EC2) ── IAM role ── DynamoDB
                                                       └── CloudWatch alarm ── SNS ── e-mail
```

**Terraform debugging order:** `terraform validate` and `fmt` → read the `plan` carefully (`+`, `~`, `-`, `-/+`) → read the **provider's** AWS API error (usually names the cause and parameter) → check credentials and region (`aws sts get-caller-identity`) → `TF_LOG=DEBUG terraform apply` for detailed logs → express dependencies by reference, `depends_on` only when necessary → run **`terraform destroy`** after tests to avoid cost.

---

## Conclusion

This handbook runs from a single Linux command to automated cloud infrastructure: **Linux administration** (Parts 1-3), **Git** (Parts 4-5), **containers** with Docker (Parts 5-7), **orchestration** with Kubernetes (Parts 7-10), **CI/CD** with Jenkins (Parts 10-12), **configuration management** with Ansible (Parts 12-14) and **Infrastructure as Code** with Terraform (Part 14).

One thread runs through all 100 days: **automation, repeatability and traceability**. Everything lives as **code in Git**, is **checked and rolled out automatically**, is **secured** (secrets, least privilege) and **monitored**. When something goes wrong, work through the same questions every time: what is the **status**, what do the **logs** say, how does the **configuration** look, and which **dependencies** (network, permissions, storage, credentials) are involved? Change one thing at a time and verify the result.


{% endraw %}
