---
title: "Ansible Automation – Tag 85 bis 91: file, ping, Pakete, blockinfile, Dienste, ACLs, lineinfile"
date: 2026-12-01
tags: [ansible, automation, modules, file, ping, package, blockinfile, lineinfile, service, acl, devops]
---

# Ansible Automation – Tag 85 bis 91

Dieser Artikel fasst den Kursabschnitt **Ansible Automation** zusammen und dient als Nachschlagewerk. Er baut auf **Jenkins Pipelines & Ansible (Tag 78–84)** auf. Dort wurden Inventory, Playbooks und das Kopieren von Dateien behandelt. Hier geht es um die wichtigsten **Module** für den Alltag.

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
12. Tag 78–84: Jenkins Pipelines & Ansible
13. **Tag 85–91: Ansible Automation (dieser Artikel)**

> **Hinweis:** Gruppennamen (`app_servers`), Benutzer und Pfade sind Beispiele. Alle Beispiele setzen ein funktionierendes Inventory (Tag 82) und SSH-Zugriff voraus. Module werden mit **vollem Namen (FQCN)** geschrieben, z. B. `ansible.builtin.file`.

## Inhaltsverzeichnis

1. [Tag 85 – Dateien auf App-Servern erstellen](#tag-85--dateien-auf-app-servern-erstellen)
2. [Tag 86 – Das Ping-Modul](#tag-86--das-ping-modul)
3. [Tag 87 – Pakete installieren](#tag-87--pakete-installieren)
4. [Tag 88 – Das blockinfile-Modul](#tag-88--das-blockinfile-modul)
5. [Tag 89 – Dienste verwalten](#tag-89--dienste-verwalten)
6. [Tag 90 – ACLs mit Ansible verwalten](#tag-90--acls-mit-ansible-verwalten)
7. [Tag 91 – Das lineinfile-Modul](#tag-91--das-lineinfile-modul)
8. [Cheat Sheet](#cheat-sheet)

---

## Tag 85 – Dateien auf App-Servern erstellen

Das Modul **`ansible.builtin.file`** legt Dateien, Verzeichnisse und Links an, ändert Rechte und Besitzer oder löscht Objekte.

### Zustände (`state`)

| `state` | Wirkung |
|---|---|
| `touch` | Leere Datei anlegen bzw. Zeitstempel aktualisieren (**nicht idempotent**: ändert die Zeit jedes Mal) |
| `file` | Prüft, dass die Datei **existiert**; legt sie **nicht** an |
| `directory` | Verzeichnis anlegen (inkl. fehlender Elternverzeichnisse) |
| `absent` | Datei, Link oder Verzeichnis (rekursiv) **löschen** |
| `link` | Symbolischen Link anlegen |
| `hard` | Hardlink anlegen |

### Ad-hoc

```bash
ansible app_servers -b -m ansible.builtin.file \
    -a "path=/opt/data/info.txt state=touch owner=root group=root mode=0644"

ansible app_servers -b -m ansible.builtin.file -a "path=/opt/data state=directory mode=0755"
ansible app_servers -b -m ansible.builtin.file -a "path=/opt/data/info.txt state=absent"
```

### Im Playbook

```yaml
---
- name: Dateien und Verzeichnisse anlegen
  hosts: app_servers
  become: true
  tasks:
    - name: Verzeichnis anlegen
      ansible.builtin.file:
        path: /opt/data
        state: directory
        owner: root
        group: root
        mode: '0755'

    - name: Leere Datei anlegen
      ansible.builtin.file:
        path: /opt/data/info.txt
        state: touch
        owner: root
        group: root
        mode: '0644'
        modification_time: preserve        # Zeitstempel nicht ändern -> idempotent
        access_time: preserve

    - name: Symbolischen Link setzen
      ansible.builtin.file:
        src: /opt/data/info.txt
        dest: /opt/data/current.txt
        state: link
```

### Mehrere Dateien mit Schleife

```yaml
- name: Mehrere Dateien anlegen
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
```

Mit Besitzer je Datei:

```yaml
loop:
  - { name: 'tony.txt',   owner: 'tony' }
  - { name: 'steve.txt',  owner: 'steve' }
- ansible.builtin.file:
    path: "/opt/data/{{ item.name }}"
    state: touch
    owner: "{{ item.owner }}"
```

### Inhalt mitschreiben: `copy` mit `content`

`file` legt **leere** Dateien an. Für Dateien mit Inhalt:

```yaml
- name: Datei mit Inhalt erstellen
  ansible.builtin.copy:
    content: "Server: {{ inventory_hostname }}\n"
    dest: /opt/data/server.txt
    mode: '0644'
    force: false          # vorhandene Datei nicht überschreiben
```

### Rekursiv Rechte setzen

```yaml
- name: Rechte rekursiv setzen
  ansible.builtin.file:
    path: /opt/data
    state: directory
    recurse: true
    owner: apache
    group: apache
    mode: 'u=rwX,g=rX,o=rX'
```

Das große `X` setzt das Ausführungsrecht nur auf Verzeichnisse und bereits ausführbare Dateien.

### Wichtige Parameter

| Parameter | Bedeutung |
|---|---|
| `path` (alias `dest`) | Zielpfad (**absolut**) |
| `state` | Gewünschter Zustand (siehe oben) |
| `owner` / `group` | Besitzer und Gruppe (Name oder ID) |
| `mode` | Rechte als **String** (`'0644'`) oder symbolisch (`u=rw,g=r,o=r`) |
| `recurse` | Rekursiv (nur bei `directory`) |
| `src` | Ziel eines Links (bei `link`/`hard`) |
| `force` | Link auch ersetzen, wenn das Ziel nicht existiert |
| `follow` | Symbolischen Links folgen |
| `modification_time` / `access_time` | `preserve`, `now` oder festes Datum |
| `setype`, `seuser` ... | SELinux-Attribute |

> **Rechte immer in Anführungszeichen** setzen (`'0644'`). Ohne Anführungszeichen interpretiert YAML die Zahl als Oktal/Dezimal und liefert falsche Rechte.

### Prüfen

```bash
ansible app_servers -m ansible.builtin.command -a "ls -l /opt/data"
ansible app_servers -m ansible.builtin.stat -a "path=/opt/data/info.txt"
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `file (/opt/data/x) is absent, cannot continue` | `state: file` setzt Existenz voraus: `touch`/`copy` nutzen |
| `Permission denied` | `become: true` fehlt |
| `chown failed: failed to look up user` | Benutzer/Gruppe existiert auf dem Host nicht (`user`-Modul vorher) |
| Task meldet immer `changed` | `touch` ohne `modification_time: preserve` |
| Rechte falsch (z. B. `0644` wird `1204`) | `mode` ohne Anführungszeichen |
| `Destination directory ... does not exist` | Elternverzeichnis anlegen (`state: directory`) |

---

## Tag 86 – Das Ping-Modul

`ansible.builtin.ping` ist **kein** ICMP-Ping. Es prüft, ob Ansible sich per **SSH** verbinden, sich **anmelden** und **Python** ausführen kann. Es ist der Standardtest für jedes neue Inventory.

### Verwendung

```bash
ansible all -m ping
ansible app_servers -m ansible.builtin.ping
ansible -i inventory app_servers -m ping
ansible stapp01 -m ping
ansible 'web:!web03' -m ping                 # Auswahl per Muster
```

Erfolgreiche Antwort:

```text
stapp01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Fehlerhafte Antwort:

```text
stapp02 | UNREACHABLE! => {
    "changed": false,
    "msg": "Failed to connect to the host via ssh: Permission denied (publickey,password).",
    "unreachable": true
}
```

### Nützliche Optionen

```bash
ansible all -m ping -u devops                       # anderer SSH-Benutzer
ansible all -m ping --private-key ~/.ssh/id_ed25519
ansible all -m ping -k                              # SSH-Passwort abfragen (sshpass nötig)
ansible all -m ping -b -K                           # mit sudo und sudo-Passwort
ansible all -m ping --limit stapp01
ansible all -m ping -f 20                           # 20 parallele Verbindungen (forks)
ansible all -m ping -vvv                            # ausführliche SSH-Debug-Ausgabe
ansible all -m ping -o                              # einzeilige Ausgabe
ansible all -m ping --list-hosts                    # nur zeigen, welche Hosts gemeint sind
```

### Parameter `data`

```bash
ansible all -m ping -a "data=hallo"                 # Antwort: "ping": "hallo"
ansible all -m ping -a "data=crash"                 # löst absichtlich einen Fehler aus
```

`data=crash` eignet sich zum Testen der Fehlerbehandlung (`ignore_errors`, `rescue`).

### Im Playbook

```yaml
---
- name: Erreichbarkeit prüfen
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping-Test
      ansible.builtin.ping:
```

### Ping vs. Netzwerk-Ping

| | `ansible -m ping` | `ping` (ICMP) |
|---|---|---|
| Protokoll | SSH | ICMP |
| Prüft | Verbindung, Anmeldung, Python auf dem Host | Nur Netzwerkerreichbarkeit |
| Rechteerhöhung testbar | Mit `-b` | Nein |
| Windows | `ansible.windows.win_ping` | – |

### Stufenweise Fehlersuche

```bash
ping -c 2 172.16.238.10                    # 1. Netzwerk erreichbar?
nc -zv 172.16.238.10 22                    # 2. SSH-Port offen?
ssh tony@172.16.238.10                     # 3. Manuelle Anmeldung möglich?
ansible stapp01 -m ping -vvv               # 4. Ansible-Verbindung mit Debug
ansible-inventory --host stapp01           # 5. Variablen des Hosts prüfen
```

### Häufige Meldungen

| Meldung | Ursache / Lösung |
|---|---|
| `Permission denied (publickey,password)` | Schlüssel/Passwort oder Benutzer falsch (`ansible_user`) |
| `Failed to connect to the host via ssh: ... Connection timed out` | Host aus, Firewall, falsche IP |
| `Connection refused` | SSH-Dienst läuft nicht oder falscher Port (`ansible_port`) |
| `Host key verification failed` | `host_key_checking = False` (Lab) oder `known_hosts` |
| `Using a SSH password instead of a key is not possible` | `sshpass` installieren |
| `/bin/sh: /usr/bin/python: No such file or directory` | `ansible_python_interpreter=/usr/bin/python3` |
| `Missing sudo password` | Bei `-b`: `-K` oder `ansible_become_pass` |
| `Could not match supplied host pattern` | Host/Gruppe nicht im Inventory |

---

## Tag 87 – Pakete installieren

Pakete lassen sich plattformunabhängig mit **`ansible.builtin.package`** oder mit den Spezialmodulen **`dnf`**, **`yum`**, **`apt`** installieren.

### Modul-Auswahl

| Modul | Einsatz |
|---|---|
| `ansible.builtin.package` | Generisch, wählt den Paketmanager automatisch |
| `ansible.builtin.dnf` / `yum` | RHEL, Rocky, Alma, Fedora, CentOS |
| `ansible.builtin.apt` | Debian, Ubuntu |
| `ansible.builtin.pip` | Python-Pakete |
| `ansible.builtin.rpm_key`, `yum_repository`, `apt_repository` | Repositories und Schlüssel |

### Zustände (`state`)

| `state` | Wirkung |
|---|---|
| `present` / `installed` | Installiert, wenn nicht vorhanden |
| `latest` | Installiert oder **aktualisiert** auf die neueste Version |
| `absent` / `removed` | Entfernt |

### Ad-hoc

```bash
ansible app_servers -b -m ansible.builtin.package -a "name=httpd state=present"
ansible app_servers -b -m ansible.builtin.dnf -a "name=git state=latest"
ansible app_servers -b -m ansible.builtin.package -a "name=telnet state=absent"
```

### Im Playbook

```yaml
---
- name: Pakete installieren
  hosts: app_servers
  become: true
  tasks:
    - name: Ein Paket installieren
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Mehrere Pakete in einem Task
      ansible.builtin.package:
        name:
          - git
          - curl
          - vim
          - wget
        state: present

    - name: Bestimmte Version installieren
      ansible.builtin.dnf:
        name: nginx-1.24.0
        state: present
```

### Distribution berücksichtigen

```yaml
- name: Webserver-Paket je nach Distribution
  ansible.builtin.package:
    name: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
    state: present

- name: Nur auf RedHat-Systemen
  ansible.builtin.dnf:
    name: policycoreutils-python-utils
    state: present
  when: ansible_os_family == 'RedHat'

- name: Nur auf Debian-Systemen
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: true
    cache_valid_time: 3600
  when: ansible_os_family == 'Debian'
```

### Wichtige Parameter

| Parameter | Modul | Bedeutung |
|---|---|---|
| `name` | alle | Paketname oder Liste (auch mit Version) |
| `state` | alle | `present`, `latest`, `absent` |
| `update_cache` | `apt`, `dnf`, `yum` | Paketindex aktualisieren |
| `cache_valid_time` | `apt` | Index nur neu laden, wenn älter als X Sekunden |
| `enablerepo` / `disablerepo` | `dnf`, `yum` | Repositories gezielt (de)aktivieren |
| `disable_gpg_check` | `dnf`, `yum` | Signaturprüfung abschalten (nur wenn nötig) |
| `autoremove` | `apt`, `dnf` | Nicht mehr benötigte Abhängigkeiten entfernen |
| `install_weak_deps` | `dnf` | Optionale Abhängigkeiten |
| `update_only` | `dnf` | Nur bereits installierte Pakete aktualisieren |
| `lock_timeout` | `dnf`, `apt` | Auf Paketmanager-Sperre warten |

### Alle Pakete aktualisieren

```yaml
- name: Alle Pakete aktualisieren
  ansible.builtin.dnf:
    name: "*"
    state: latest

- name: Nur Sicherheitsupdates
  ansible.builtin.dnf:
    name: "*"
    state: latest
    security: true
```

### Repository und Paket

```yaml
- name: Repository hinzufügen
  ansible.builtin.yum_repository:
    name: epel
    description: EPEL Repository
    baseurl: https://dl.fedoraproject.org/pub/epel/$releasever/Everything/$basearch/
    gpgcheck: true
    gpgkey: https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-$releasever
    enabled: true
```

### Python-Pakete

```yaml
- name: Python-Paket installieren
  ansible.builtin.pip:
    name:
      - flask==3.0.3
      - requests
    virtualenv: /opt/app/venv
```

### Installierte Pakete prüfen

```yaml
- name: Paketinformationen sammeln
  ansible.builtin.package_facts:
    manager: auto

- name: Prüfen, ob httpd installiert ist
  ansible.builtin.debug:
    msg: "httpd Version: {{ ansible_facts.packages['httpd'][0].version }}"
  when: "'httpd' in ansible_facts.packages"
```

```bash
ansible app_servers -b -m ansible.builtin.command -a "rpm -q httpd"
ansible app_servers -b -m ansible.builtin.shell -a "dnf list installed | grep httpd"
```

### Best Practices

- `package`/`dnf` statt `command: dnf install` (Idempotenz!)
- **Mehrere Pakete als Liste** in einem Task (schneller als mehrere Tasks)
- `state: present` für reproduzierbare Zustände, `latest` nur bewusst einsetzen
- Versionen **festlegen**, wenn Reproduzierbarkeit wichtig ist
- Nach der Installation **Dienst starten** (Tag 89)

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `No package httpd available` | Repository fehlt oder deaktiviert, Paketname je Distribution prüfen |
| `Failed to lock apt/dpkg` | Anderer Paketmanager läuft: `lock_timeout` setzen |
| `Could not resolve host` | Kein Internet/Proxy auf dem Zielhost |
| `GPG check FAILED` | Schlüssel importieren (`rpm_key`) statt GPG-Prüfung abschalten |
| `Permission denied` / `This command has to be run under the root user` | `become: true` fehlt |
| Task läuft sehr lange | Paketmanager-Cache aktualisiert, Spiegelserver langsam |
| `changed` bei jedem Lauf (`latest`) | Neue Versionen verfügbar: gewünscht oder auf `present` umstellen |

---

## Tag 88 – Das blockinfile-Modul

**`ansible.builtin.blockinfile`** fügt einen **mehrzeiligen Textblock** in eine Datei ein oder entfernt ihn. Der Block wird durch **Marker-Zeilen** eingerahmt, sodass er bei jedem Lauf wiedergefunden und bei Änderungen **ersetzt** wird. Das macht das Modul idempotent.

### Grundbeispiel

```yaml
- name: Block in Datei einfügen
  ansible.builtin.blockinfile:
    path: /opt/data/info.txt
    block: |
      Zeile 1: Server wird von Ansible verwaltet
      Zeile 2: Änderungen bitte nur über das Playbook
    create: true
    owner: root
    group: root
    mode: '0644'
```

Ergebnis in der Datei:

```text
# BEGIN ANSIBLE MANAGED BLOCK
Zeile 1: Server wird von Ansible verwaltet
Zeile 2: Änderungen bitte nur über das Playbook
# END ANSIBLE MANAGED BLOCK
```

### Wichtige Parameter

| Parameter | Bedeutung |
|---|---|
| `path` | Zieldatei |
| `block` | Einzufügender Text (mit `\|` als Block-Literal) |
| `state` | `present` (Standard) oder `absent` (Block entfernen) |
| `marker` | Markierungsvorlage, `{mark}` wird zu `BEGIN`/`END` |
| `marker_begin` / `marker_end` | Texte für `{mark}` (Standard `BEGIN` / `END`) |
| `insertafter` | Block **nach** einer Zeile einfügen (`EOF` oder Regex) |
| `insertbefore` | Block **vor** einer Zeile einfügen (`BOF` oder Regex) |
| `create` | Datei anlegen, wenn sie fehlt |
| `backup` | Sicherungskopie vor Änderung |
| `validate` | Datei vor dem Speichern prüfen (`%s` = temporäre Datei) |
| `append_newline` / `prepend_newline` | Leerzeile um den Block |
| `owner`, `group`, `mode` | Datei-Attribute |

### Eigene Marker

```yaml
- name: Hosts-Einträge verwalten
  ansible.builtin.blockinfile:
    path: /etc/hosts
    marker: "# {mark} Ansible: App-Server"
    block: |
      172.16.238.10 stapp01
      172.16.238.11 stapp02
      172.16.238.12 stapp03
```

```text
# BEGIN Ansible: App-Server
172.16.238.10 stapp01
...
# END Ansible: App-Server
```

Bei **Kommentarzeichen anderer Sprachen** (z. B. HTML, Apache) den Marker anpassen:

```yaml
marker: "<!-- {mark} ANSIBLE MANAGED BLOCK -->"
```

### Position bestimmen

```yaml
- name: Block vor dem schließenden body-Tag einfügen
  ansible.builtin.blockinfile:
    path: /var/www/html/index.html
    insertbefore: "</body>"
    marker: "<!-- {mark} ANSIBLE: Hinweis -->"
    block: |
      <p>Diese Seite wird von Ansible verwaltet.</p>

- name: Block nach bestimmter Zeile einfügen
  ansible.builtin.blockinfile:
    path: /etc/httpd/conf/httpd.conf
    insertafter: '^Listen 80'
    block: |
      Listen 8080
```

### Konfigurationsdatei mit Prüfung

```yaml
- name: SSH-Härtung als Block
  ansible.builtin.blockinfile:
    path: /etc/ssh/sshd_config
    marker: "# {mark} ANSIBLE: Hardening"
    block: |
      PermitRootLogin no
      MaxAuthTries 3
      X11Forwarding no
    validate: '/usr/sbin/sshd -t -f %s'
    backup: true
  notify: Restart sshd
```

Mit `validate` wird eine fehlerhafte Datei **gar nicht erst** übernommen. Das schützt vor einem ausgesperrten SSH-Zugang.

### Block mit Variablen und Schleife

```yaml
- name: Block mit Variablen
  ansible.builtin.blockinfile:
    path: /opt/data/server.conf
    block: |
      server_name = {{ inventory_hostname }}
      environment = {{ env | default('dev') }}
      {% for pkg in packages %}
      package = {{ pkg }}
      {% endfor %}
```

### Mehrere unabhängige Blöcke in einer Datei

Jeder Block braucht einen **eigenen, eindeutigen Marker**:

```yaml
- ansible.builtin.blockinfile:
    path: /opt/data/app.conf
    marker: "# {mark} Datenbank"
    block: |
      db_host = db01
- ansible.builtin.blockinfile:
    path: /opt/data/app.conf
    marker: "# {mark} Cache"
    block: |
      cache_host = redis01
```

### Block entfernen

```yaml
- name: Block entfernen
  ansible.builtin.blockinfile:
    path: /opt/data/info.txt
    marker: "# {mark} ANSIBLE MANAGED BLOCK"
    state: absent
```

Ein leerer `block: ""` entfernt den Block ebenfalls.

### Auswahl des richtigen Moduls

| Aufgabe | Modul |
|---|---|
| Eine einzelne Zeile setzen/ersetzen | `lineinfile` (Tag 91) |
| **Mehrzeiligen Block** verwalten | `blockinfile` |
| Muster überall im Text ersetzen | `replace` |
| Ganze Datei aus Vorlage erzeugen | `template` |
| Fertige Datei kopieren | `copy` |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Block wird bei jedem Lauf doppelt eingefügt | **Marker** wurde geändert, alter Block bleibt: alten Marker mit `state: absent` entfernen |
| Block landet an falscher Stelle | `insertafter`/`insertbefore`-Regex trifft nicht oder trifft zuerst die falsche Zeile |
| Datei fehlt: `Destination ... does not exist` | `create: true` ergänzen |
| Zeilen verlieren Einrückung | Block-Literal `\|` verwenden, Einrückung beachten (`\|-` entfernt letzten Zeilenumbruch) |
| Marker stören die Konfiguration | Kommentarzeichen der Datei im `marker` verwenden |
| Dienst startet nach Änderung nicht | `validate` verwenden, `backup: true` für Rückkehr |
| Werte mit Sonderzeichen werden verändert | Jinja2-Ausdrücke maskieren (`{% raw %}...{% endraw %}`) |

---

## Tag 89 – Dienste verwalten

Mit **`ansible.builtin.service`** (generisch) oder **`ansible.builtin.systemd`** (systemd-spezifisch) werden Dienste gestartet, gestoppt, neu geladen und für den Systemstart aktiviert.

### Zustände

| Parameter | Wert | Wirkung |
|---|---|---|
| `state` | `started` | Dienst starten, falls nicht aktiv |
| `state` | `stopped` | Dienst stoppen |
| `state` | `restarted` | **Immer** neu starten |
| `state` | `reloaded` | Konfiguration neu laden (ohne Unterbrechung) |
| `enabled` | `true` / `false` | Beim Systemstart automatisch starten |

### Ad-hoc

```bash
ansible app_servers -b -m ansible.builtin.service -a "name=httpd state=started enabled=true"
ansible app_servers -b -m ansible.builtin.service -a "name=httpd state=restarted"
ansible app_servers -b -m ansible.builtin.service -a "name=httpd state=stopped enabled=false"
ansible app_servers -b -m ansible.builtin.systemd  -a "name=httpd state=reloaded"
```

### Im Playbook: installieren, konfigurieren, starten

```yaml
---
- name: Webserver bereitstellen
  hosts: app_servers
  become: true
  tasks:
    - name: Paket installieren
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Konfiguration ablegen
      ansible.builtin.template:
        src: httpd.conf.j2
        dest: /etc/httpd/conf/httpd.conf
        validate: 'httpd -t -f %s'
      notify: Webserver neu laden

    - name: Dienst starten und aktivieren
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

    - name: Prüfen, ob Port 80 antwortet
      ansible.builtin.wait_for:
        port: 80
        timeout: 30

  handlers:
    - name: Webserver neu laden
      ansible.builtin.service:
        name: httpd
        state: reloaded
```

### Handler: nur bei Änderungen neu laden

Ein **Handler** läuft nur, wenn ein Task mit `notify` etwas **geändert** hat, und **einmalig am Ende des Plays**. So wird der Dienst nicht unnötig neu gestartet. Sofort ausführen:

```yaml
- name: Handler jetzt ausführen
  ansible.builtin.meta: flush_handlers
```

### `systemd`-Modul: zusätzliche Möglichkeiten

```yaml
- name: Neue Unit-Datei bereitstellen
  ansible.builtin.copy:
    src: myapp.service
    dest: /etc/systemd/system/myapp.service
    mode: '0644'

- name: systemd neu einlesen und Dienst starten
  ansible.builtin.systemd:
    name: myapp
    daemon_reload: true
    state: started
    enabled: true

- name: Dienst maskieren (Start verhindern)
  ansible.builtin.systemd:
    name: bluetooth
    masked: true
```

| Modul | Eigenschaften |
|---|---|
| `service` | Funktioniert über verschiedene Init-Systeme hinweg, weniger Optionen |
| `systemd` | `daemon_reload`, `masked`, `scope` (user/system), mehr Kontrolle |

### Mehrere Dienste

```yaml
- name: Dienste aktivieren
  ansible.builtin.service:
    name: "{{ item }}"
    state: started
    enabled: true
  loop:
    - httpd
    - firewalld
    - chronyd
```

### Dienstzustand abfragen

```yaml
- name: Dienstinformationen sammeln
  ansible.builtin.service_facts:

- name: Zustand von httpd anzeigen
  ansible.builtin.debug:
    msg: "httpd ist {{ ansible_facts.services['httpd.service'].state }}"
  when: "'httpd.service' in ansible_facts.services"
```

```bash
ansible app_servers -b -m ansible.builtin.command -a "systemctl is-active httpd"
ansible app_servers -b -m ansible.builtin.command -a "systemctl status httpd --no-pager"
```

### Beispiel: Dienst nach Port-Änderung prüfen

```yaml
- name: Port in Konfiguration ändern
  ansible.builtin.lineinfile:
    path: /etc/httpd/conf/httpd.conf
    regexp: '^Listen '
    line: 'Listen 8080'
  notify: Webserver neu starten

- name: Handler jetzt ausführen
  ansible.builtin.meta: flush_handlers

- name: Auf neuen Port warten
  ansible.builtin.wait_for:
    port: 8080
    timeout: 30
```

### Best Practices

- **`started` + `enabled`** gemeinsam setzen (läuft jetzt **und** nach Neustart)
- **`reloaded`** bevorzugen, wenn der Dienst es unterstützt
- Neustart per **Handler** statt fest im Ablauf
- Nach Änderungen mit **`wait_for`** oder **`uri`** prüfen, ob der Dienst antwortet
- Nach neuen Unit-Dateien **`daemon_reload: true`**
- Konfigurationsdateien vor dem Neustart mit **`validate`** prüfen

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `Could not find the requested service httpd` | Paket nicht installiert oder falscher Dienstname (`apache2` auf Debian) |
| `Unit ... not found` | Unit-Datei fehlt, `daemon_reload` nötig |
| `Job for httpd.service failed` | Konfigurationsfehler, Port belegt: `journalctl -u httpd`, `systemctl status httpd` |
| Dienst läuft, aber Seite nicht erreichbar | Firewall (`firewalld`), SELinux, falscher Port |
| Handler läuft nicht | Task meldete kein `changed`, Name in `notify` stimmt nicht überein |
| Container/Lab ohne systemd | `service`-Modul mit `use: sysvinit` oder direkt starten |
| `Permission denied` | `become: true` fehlt |

---

## Tag 90 – ACLs mit Ansible verwalten

**ACLs (Access Control Lists)** erweitern die klassischen Unix-Rechte (Besitzer/Gruppe/Andere) um **feinere Berechtigungen** für einzelne Benutzer und Gruppen. Mit Ansible verwaltet man sie über das Modul **`ansible.posix.acl`**.

### Voraussetzungen

```bash
# Collection auf dem Control Node
ansible-galaxy collection install ansible.posix

# Pakete und Dateisystem auf den Zielhosts
sudo dnf install -y acl            # liefert getfacl/setfacl
mount | grep acl                   # moderne Dateisysteme (ext4, xfs) unterstützen ACLs standardmäßig
```

### Grundlagen: ACL von Hand

```bash
getfacl /opt/data/report.txt                    # ACL anzeigen
setfacl -m u:tom:rw /opt/data/report.txt        # Benutzer tom: lesen/schreiben
setfacl -m g:devs:r-x /opt/data                 # Gruppe devs: lesen/ausführen
setfacl -x u:tom /opt/data/report.txt           # Eintrag für tom entfernen
setfacl -b /opt/data/report.txt                 # alle ACLs entfernen
setfacl -d -m g:devs:rwx /opt/data              # Default-ACL für neue Dateien im Ordner
ls -l /opt/data/report.txt                      # "+" am Ende zeigt vorhandene ACL
```

### Modul `acl`: Parameter

| Parameter | Bedeutung |
|---|---|
| `path` | Datei oder Verzeichnis |
| `entity` | Benutzer- oder Gruppenname (bei `etype` user/group) |
| `etype` | `user`, `group`, `mask` oder `other` |
| `permissions` | Rechte, z. B. `r`, `rw`, `rwx`, `r-x` |
| `state` | `present` (setzen), `absent` (entfernen), `query` (abfragen) |
| `default` | `true` = **Default-ACL** (wird an neue Dateien/Unterordner vererbt, nur bei Verzeichnissen) |
| `recursive` | Rekursiv anwenden |
| `follow` | Symbolischen Links folgen |
| `recalculate_mask` | Maske neu berechnen (`default`, `mask`, `no_mask`) |
| `entry` | Gesamter Eintrag als Text, z. B. `user:tom:rw-` |

### Playbook-Beispiele

```yaml
---
- name: ACLs auf App-Servern verwalten
  hosts: app_servers
  become: true
  tasks:
    - name: Datei anlegen
      ansible.builtin.file:
        path: /opt/data/report.txt
        state: touch
        modification_time: preserve
        access_time: preserve

    - name: Benutzer tom Lese- und Schreibrechte geben
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: tom
        etype: user
        permissions: rw
        state: present

    - name: Gruppe devs nur Lesen erlauben
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: devs
        etype: group
        permissions: r
        state: present

    - name: Benutzer jerry den Zugriff entziehen
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: jerry
        etype: user
        permissions: '---'
        state: present

    - name: ACL von Benutzer jerry entfernen
      ansible.posix.acl:
        path: /opt/data/report.txt
        entity: jerry
        etype: user
        state: absent
```

### Verzeichnisse: rekursiv und mit Default-ACL

```yaml
- name: Gruppe devs auf Verzeichnis und Inhalt
  ansible.posix.acl:
    path: /opt/data
    entity: devs
    etype: group
    permissions: rwx
    recursive: true
    state: present

- name: Default-ACL für zukünftige Dateien
  ansible.posix.acl:
    path: /opt/data
    entity: devs
    etype: group
    permissions: rwx
    default: true
    state: present
```

Die **Default-ACL** sorgt dafür, dass später in `/opt/data` angelegte Dateien und Ordner dieselbe Berechtigung erben.

### Mit `entry` in Kurzschreibweise

```yaml
- name: ACL per Eintrag setzen
  ansible.posix.acl:
    path: /opt/data/report.txt
    entry: "user:tom:rw-"
    state: present

- name: Default-ACL per Eintrag
  ansible.posix.acl:
    path: /opt/data
    entry: "default:group:devs:rwx"
    state: present
```

### ACL abfragen und prüfen

```yaml
- name: ACL abfragen
  ansible.posix.acl:
    path: /opt/data/report.txt
  register: acl_info

- name: Ausgabe
  ansible.builtin.debug:
    var: acl_info.acl
```

```bash
ansible app_servers -b -m ansible.builtin.command -a "getfacl /opt/data/report.txt"
```

Beispielausgabe von `getfacl`:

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

### Die Maske (`mask`)

Die **Maske** begrenzt die **maximalen effektiven Rechte** aller benannten Benutzer- und Gruppeneinträge sowie der Besitzergruppe. Steht die Maske auf `r--`, sind auch Einträge mit `rw-` nur lesend wirksam (`#effective:r--`). Beim Setzen von ACLs berechnet das Modul die Maske standardmäßig neu.

```yaml
- name: Maske explizit setzen
  ansible.posix.acl:
    path: /opt/data/report.txt
    etype: mask
    permissions: rw
    state: present
```

### ACL vs. klassische Rechte

| | `chmod`/`chown` | ACL |
|---|---|---|
| Berechtigte | Besitzer, **eine** Gruppe, Andere | Beliebig viele Benutzer und Gruppen |
| Vererbung | `setgid` (nur Gruppe) | **Default-ACL** |
| Werkzeuge | `chmod`, `chown` | `setfacl`, `getfacl` |
| Sichtbar in `ls -l` | Ja | `+` am Ende |
| Einsatz | Standardfälle | Feingranulare Freigaben für Teams |

> **Hinweis:** `cp -p`, `tar` und `rsync` übernehmen ACLs nicht immer automatisch (`cp -a`, `tar --acls`, `rsync -A`).

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `couldn't resolve module/action 'ansible.posix.acl'` | Collection fehlt: `ansible-galaxy collection install ansible.posix` |
| `setfacl: command not found` | Paket `acl` auf dem Zielhost installieren |
| `Operation not supported` | Dateisystem ohne ACL-Unterstützung, Mount-Option `acl` ergänzen |
| `Invalid ... user 'tom'` | Benutzer/Gruppe existiert nicht: vorher mit `user`/`group` anlegen |
| Rechte wirken nicht wie erwartet | **Maske** begrenzt, `getfacl` auf `#effective` prüfen |
| Neue Dateien erben nichts | **Default-ACL** (`default: true`) fehlt |
| `default` bei Datei: Fehler | Default-ACLs sind nur für **Verzeichnisse** möglich |
| Task meldet immer `changed` | Berechtigungswert/`entity` weicht von der tatsächlichen Schreibweise ab |

---

## Tag 91 – Das lineinfile-Modul

**`ansible.builtin.lineinfile`** stellt sicher, dass eine **einzelne Zeile** in einer Datei **vorhanden** ist (oder fehlt). Mit einem regulären Ausdruck (`regexp`) wird eine vorhandene Zeile **ersetzt**, sonst eine neue **hinzugefügt**.

### Grundlogik

| Ausgangslage | `regexp` gesetzt? | Ergebnis |
|---|---|---|
| Zeile passt auf `regexp` | Ja | Zeile wird durch `line` **ersetzt** |
| Keine Zeile passt | Ja | `line` wird **neu eingefügt** |
| Zeile schon exakt vorhanden | Nein | Keine Änderung |
| Zeile fehlt | Nein | `line` wird **ergänzt** |

### Wichtige Parameter

| Parameter | Bedeutung |
|---|---|
| `path` | Zieldatei |
| `line` | Gewünschte Zeile |
| `regexp` | Regulärer Ausdruck, der die zu ersetzende Zeile findet |
| `state` | `present` (Standard) oder `absent` (Zeile entfernen) |
| `insertafter` / `insertbefore` | Position für neue Zeilen (`EOF`, `BOF` oder Regex) |
| `create` | Datei anlegen, wenn sie fehlt |
| `backup` | Sicherungskopie anlegen |
| `backrefs` | Rückverweise (`\1`) aus `regexp` in `line` verwenden |
| `firstmatch` | Nur den **ersten** Treffer für `insertafter`/`insertbefore` nutzen |
| `validate` | Datei vor dem Speichern prüfen (`%s`) |
| `owner`, `group`, `mode` | Datei-Attribute |

### Beispiele

**Zeile ergänzen:**

```yaml
- name: Eintrag in /etc/hosts
  ansible.builtin.lineinfile:
    path: /etc/hosts
    line: "172.16.238.10 stapp01"
    state: present
```

**Zeile ersetzen (Port in Apache ändern):**

```yaml
- name: Listen-Port setzen
  ansible.builtin.lineinfile:
    path: /etc/httpd/conf/httpd.conf
    regexp: '^Listen\s+'
    line: 'Listen 8080'
  notify: Webserver neu starten
```

**Root-Login per SSH abschalten (mit Prüfung):**

```yaml
- name: PermitRootLogin deaktivieren
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?\s*PermitRootLogin\s+'
    line: 'PermitRootLogin no'
    validate: '/usr/sbin/sshd -t -f %s'
    backup: true
  notify: Restart sshd
```

`^#?\s*` findet die Zeile auch dann, wenn sie auskommentiert ist.

**Zeile entfernen:**

```yaml
- name: Eintrag entfernen
  ansible.builtin.lineinfile:
    path: /etc/hosts
    regexp: 'stapp01'
    state: absent
```

**Zeile an bestimmter Stelle einfügen:**

```yaml
- name: Zeile nach einer bestimmten Zeile einfügen
  ansible.builtin.lineinfile:
    path: /opt/data/app.conf
    insertafter: '^\[server\]'
    line: 'timeout = 30'

- name: Zeile am Dateianfang einfügen
  ansible.builtin.lineinfile:
    path: /opt/data/app.conf
    insertbefore: BOF
    line: '# Verwaltet durch Ansible'
```

**Zeile auskommentieren (mit `backrefs`):**

```yaml
- name: Zeile auskommentieren
  ansible.builtin.lineinfile:
    path: /etc/fstab
    regexp: '^(/dev/sdb1.*)$'
    line: '# \1'
    backrefs: true
```

Mit `backrefs: true` wird **nur ersetzt, wenn der Ausdruck passt**. Es wird nichts hinzugefügt.

**Datei anlegen, falls sie fehlt:**

```yaml
- name: Zeile in neue Datei schreiben
  ansible.builtin.lineinfile:
    path: /opt/data/info.txt
    line: "Server: {{ inventory_hostname }}"
    create: true
    owner: root
    group: root
    mode: '0644'
```

**Mehrere Zeilen mit Schleife:**

```yaml
- name: Kernel-Parameter setzen
  ansible.builtin.lineinfile:
    path: /etc/sysctl.conf
    regexp: "^{{ item.key }}\\s*="
    line: "{{ item.key }} = {{ item.value }}"
  loop:
    - { key: 'net.ipv4.ip_forward', value: '1' }
    - { key: 'vm.swappiness',      value: '10' }
```

### Wichtige Besonderheiten

- **Mehrere Treffer bei `regexp`:** Nur die **letzte** passende Zeile wird verändert. Alle anderen bleiben unberührt
- **Ohne `regexp`:** Jede Änderung der Zeile erzeugt eine **zusätzliche** neue Zeile. Immer ein `regexp` angeben, wenn Zeilen ersetzt werden sollen
- **`regexp` und `line` müssen zusammenpassen:** Beim zweiten Lauf soll `regexp` die bereits geänderte Zeile erneut finden (sonst wird sie ein zweites Mal hinzugefügt)
- Reguläre Ausdrücke sind **Python-Regex**. Backslashes in YAML-Strings in **einfachen Anführungszeichen** schreiben (`'\s'`) oder bei doppelten verdoppeln (`"\\s"`)

### lineinfile vs. andere Module

| Aufgabe | Geeignetes Modul |
|---|---|
| **Eine Zeile** setzen oder ersetzen | `lineinfile` |
| **Mehrzeiligen Block** verwalten | `blockinfile` (Tag 88) |
| Muster **überall** in der Datei ersetzen | `replace` |
| Komplette Datei aus Vorlage | `template` |
| Komplette Datei übertragen | `copy` |
| INI-Dateien (`[section] key=value`) | `community.general.ini_file` |

**`replace`-Beispiel (alle Vorkommen ersetzen):**

```yaml
- name: Alle Vorkommen ersetzen
  ansible.builtin.replace:
    path: /var/www/html/index.html
    regexp: 'localhost'
    replace: 'www.example.com'
```

### Prüfen

```bash
ansible app_servers -b -m ansible.builtin.command -a "grep -n '^Listen' /etc/httpd/conf/httpd.conf"
ansible-playbook playbook.yml --check --diff       # zeigt, welche Zeilen sich ändern würden
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Zeile wird bei jedem Lauf erneut hinzugefügt | `regexp` fehlt oder passt nicht auf die geänderte Zeile |
| Falsche Zeile wird ersetzt | `regexp` trifft mehrere Zeilen (nur die letzte wird geändert): Ausdruck präzisieren (`^...$`) |
| Zeile wird nicht gefunden | Führende Leerzeichen/Kommentarzeichen im Regex berücksichtigen (`^\s*#?\s*`) |
| `backrefs` ändert nichts | Ausdruck passt nicht, bei `backrefs: true` wird dann **nichts** eingefügt |
| Regex-Fehler (`bad escape`) | Backslashes in YAML falsch maskiert |
| Datei fehlt | `create: true` ergänzen |
| Dienst startet nach Änderung nicht | `validate` und `backup: true` verwenden, Handler nach Prüfung |
| Zeile mit Variablen bleibt unverändert | Variable undefiniert oder Jinja-Ausdruck nicht in Anführungszeichen |

---

## Cheat Sheet

| Thema | Modul und wichtigste Parameter |
|---|---|
| Dateien/Verzeichnisse | `ansible.builtin.file`: `path`, `state` (`touch`/`directory`/`absent`/`link`), `owner`, `group`, `mode` |
| Erreichbarkeit | `ansible.builtin.ping`: Test für SSH + Python, `-vvv` bei Fehlern |
| Pakete | `package`/`dnf`/`apt`: `name`, `state` (`present`/`latest`/`absent`), `update_cache` |
| Textblock | `blockinfile`: `block`, `marker`, `insertafter/before`, `validate`, `state: absent` |
| Dienste | `service`/`systemd`: `state` (`started`/`restarted`/`reloaded`), `enabled`, `daemon_reload` |
| ACLs | `ansible.posix.acl`: `entity`, `etype`, `permissions`, `default`, `recursive`, `state` |
| Einzelne Zeile | `lineinfile`: `path`, `line`, `regexp`, `state`, `backrefs`, `validate` |

### Welches Datei-Modul wofür?

| Ziel | Modul |
|---|---|
| Datei oder Ordner anlegen, Rechte setzen | `file` |
| Fertige Datei verteilen | `copy` |
| Datei mit Variablen erzeugen | `template` |
| **Eine** Zeile setzen/ändern | `lineinfile` |
| **Mehrere** Zeilen als Block verwalten | `blockinfile` |
| Text überall ersetzen | `replace` |
| Feingranulare Rechte | `ansible.posix.acl` |
| Archiv entpacken | `unarchive` |

### Typische Playbook-Reihenfolge für einen Dienst

```text
1. Paket installieren        (package)
2. Verzeichnisse anlegen     (file)
3. Konfiguration verwalten   (template / lineinfile / blockinfile)
4. Rechte setzen             (file / acl)
5. Dienst starten+aktivieren (service)
6. Prüfen                    (wait_for / uri)
7. Handler: reload/restart   (nur bei Änderungen)
```

### Ad-hoc-Befehle auf einen Blick

```bash
ansible all -m ping
ansible app_servers -b -m file -a "path=/opt/data state=directory mode=0755"
ansible app_servers -b -m package -a "name=httpd state=present"
ansible app_servers -b -m service -a "name=httpd state=started enabled=true"
ansible app_servers -b -m lineinfile -a "path=/etc/hosts line='10.0.0.5 db01'"
ansible app_servers -b -m command -a "getfacl /opt/data"
```

### Fehlersuche bei Ansible-Modulen

1. Modul-Dokumentation: `ansible-doc ansible.builtin.lineinfile`
2. Syntax: `ansible-playbook --syntax-check`
3. Trockenlauf mit Unterschieden: `--check --diff`
4. Details: `-vvv`
5. Ergebnis auf dem Host prüfen (`grep`, `getfacl`, `systemctl status`, `ls -l`)
6. Zweiter Lauf: `changed=0` bestätigt Idempotenz

---

## Fazit

Dieser Abschnitt liefert die **Alltagsmodule** von Ansible: **`file`** legt Dateien und Verzeichnisse an (Tag 85), **`ping`** prüft die Verbindung (Tag 86), **`package`** installiert Software (Tag 87), **`blockinfile`** und **`lineinfile`** pflegen Konfigurationsdateien (Tag 88, 91), **`service`** und **`systemd`** steuern Dienste (Tag 89) und **`acl`** vergibt feingranulare Rechte (Tag 90). Mit diesen Bausteinen entstehen vollständige, **idempotente** Playbooks, die Server reproduzierbar von der Paketinstallation bis zur laufenden, abgesicherten Anwendung bringen. Wichtig bleibt: das **passende Modul** statt `command`/`shell` wählen, Änderungen mit **`--check --diff`** vorab prüfen, Konfigurationen per **`validate`** absichern und Dienste per **Handler** nur bei Bedarf neu laden.
