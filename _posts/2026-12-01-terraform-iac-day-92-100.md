---
title: "Terraform IaC – Tag 92 bis 100: Jinja2, Bedingungen, VPC, Security Group, EC2, IAM, DynamoDB, CloudWatch"
date: 2026-12-01
tags: [terraform, aws, iac, ansible, jinja2, vpc, ec2, iam, dynamodb, cloudwatch, devops]
---

{% raw %}
# Terraform IaC – Tag 92 bis 100

Dieser Artikel fasst den letzten Kursabschnitt **Terraform IaC** zusammen und dient als Nachschlagewerk. Er beginnt mit zwei Ansible-Themen (**Jinja2-Templates** und **Bedingungen**, Tag 92–93) und führt dann in **Terraform** auf **AWS** ein (Tag 94–100). Er baut auf **Ansible Automation (Tag 85–91)** auf.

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
13. Tag 85–91: Ansible Automation
14. **Tag 92–100: Terraform IaC (dieser Artikel)**

> **Hinweis:** Namen, CIDR-Bereiche, Regionen, E-Mail-Adressen und IDs sind Beispiele. Terraform-Beispiele nutzen den **AWS-Provider 5.x**. Aufgaben im Kurs-Lab können eine abweichende Umgebung nutzen (z. B. einen AWS-Emulator mit eigenem Endpunkt). Prüfe Ressourcenargumente bei neueren Provider-Versionen in der Terraform-Registry-Dokumentation. **Terraform-Ressourcen in AWS können Kosten verursachen**: Nach Tests mit `terraform destroy` aufräumen.

## Inhaltsverzeichnis

1. [Tag 92 – Jinja2-Templates mit Ansible](#tag-92--jinja2-templates-mit-ansible)
2. [Tag 93 – Ansible-Bedingungen](#tag-93--ansible-bedingungen)
3. [Terraform: Grundlagen](#terraform-grundlagen)
4. [Tag 94 – VPC erstellen](#tag-94--vpc-erstellen)
5. [Tag 95 – Security Group erstellen](#tag-95--security-group-erstellen)
6. [Tag 96 – EC2-Instanz erstellen](#tag-96--ec2-instanz-erstellen)
7. [Tag 97 – IAM-Policy erstellen](#tag-97--iam-policy-erstellen)
8. [Tag 98 – EC2 in privatem VPC-Subnetz](#tag-98--ec2-in-privatem-vpc-subnetz)
9. [Tag 99 – IAM-Policy für DynamoDB-Zugriff](#tag-99--iam-policy-für-dynamodb-zugriff)
10. [Tag 100 – CloudWatch-Alarm](#tag-100--cloudwatch-alarm)
11. [Cheat Sheet](#cheat-sheet)

---

## Tag 92 – Jinja2-Templates mit Ansible

Mit dem Modul **`ansible.builtin.template`** werden Dateien aus **Vorlagen** erzeugt. Vorlagen bestehen aus normalem Text und **Jinja2-Ausdrücken**, die Ansible beim Ausführen mit Variablen und Facts ersetzt. So erhält jeder Host seine eigene Konfiguration.

### Syntax

| Syntax | Bedeutung |
|---|---|
| `{{ variable }}` | Wert ausgeben |
| `{% ... %}` | Anweisung (Schleife, Bedingung) |
| `{# ... #}` | Kommentar (erscheint nicht im Ergebnis) |
| `{{ var \| filter }}` | Filter anwenden |

### Einfaches Beispiel

`templates/index.html.j2`:

```jinja
<!-- {{ ansible_managed }} -->
<html>
  <body>
    <h1>Willkommen auf {{ inventory_hostname }}</h1>
    <p>Betriebssystem: {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
    <p>IP-Adresse: {{ ansible_default_ipv4.address }}</p>
    <p>Umgebung: {{ app_env | default('dev') | upper }}</p>
  </body>
</html>
```

Playbook:

```yaml
---
- name: Webseite aus Template erzeugen
  hosts: app_servers
  become: true
  vars:
    app_env: staging
  tasks:
    - name: index.html bereitstellen
      ansible.builtin.template:
        src: index.html.j2
        dest: /var/www/html/index.html
        owner: apache
        group: apache
        mode: '0644'
        backup: true
```

Ansible sucht relative Pfade im Ordner **`templates/`** neben dem Playbook bzw. der Rolle.

### Bedingungen und Schleifen im Template

```jinja
{# Konfiguration für {{ inventory_hostname }} #}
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

Der Zugriff auf `hostvars[...]['ansible_default_ipv4']` setzt voraus, dass die **Facts** der anderen Hosts gesammelt wurden (`gather_facts` im Play).

### Nützliche Filter

| Filter | Beispiel | Ergebnis |
|---|---|---|
| `default` | `{{ x \| default('n/a') }}` | Ersatzwert, wenn undefiniert |
| `upper` / `lower` / `title` | `{{ name \| upper }}` | Groß-/Kleinschreibung |
| `join` | `{{ list \| join(', ') }}` | Liste zu Text |
| `length` | `{{ list \| length }}` | Anzahl |
| `int` / `float` / `bool` | `{{ '8080' \| int }}` | Typumwandlung |
| `replace` | `{{ s \| replace('a','b') }}` | Text ersetzen |
| `regex_replace` | `{{ s \| regex_replace('^v','') }}` | Regex ersetzen |
| `to_json` / `to_nice_json` | `{{ dict \| to_nice_json }}` | Als JSON ausgeben |
| `to_nice_yaml` | `{{ dict \| to_nice_yaml }}` | Als YAML ausgeben |
| `sort` / `unique` | `{{ list \| sort }}` | Sortieren, Duplikate entfernen |
| `b64encode` | `{{ s \| b64encode }}` | Base64 |
| `password_hash` | `{{ pw \| password_hash('sha512') }}` | Passwort-Hash |

### Verfügbare Variablen im Template

| Variable | Inhalt |
|---|---|
| `inventory_hostname` | Name des Hosts im Inventory |
| `ansible_hostname`, `ansible_fqdn` | Hostname laut Fakten |
| `ansible_default_ipv4.address` | Haupt-IP |
| `ansible_os_family`, `ansible_distribution` | Betriebssystem |
| `ansible_memtotal_mb`, `ansible_processor_vcpus` | Ressourcen |
| `groups` | Alle Gruppen und ihre Hosts |
| `hostvars` | Variablen aller Hosts |
| `ansible_managed` | Hinweis „Verwaltet durch Ansible" |
| `ansible_date_time` | Datum/Zeit der Fakten |

Alle Fakten anzeigen: `ansible stapp01 -m setup`.

### Whitespace steuern

Ansible aktiviert `trim_blocks` (Zeilenumbruch nach einem Block-Tag wird entfernt). Zusätzlich:

```jinja
{%- if x -%}   {# '-' entfernt Leerraum vor bzw. nach dem Tag #}
```

### Datei per Template prüfen

```yaml
- name: nginx-Konfiguration bereitstellen
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    validate: 'nginx -t -c %s'
  notify: Nginx neu laden
```

### Trockenlauf und Ergebnis ansehen

```bash
ansible-playbook template.yml --check --diff
ansible app_servers -m command -a "cat /var/www/html/index.html"
```

### `template` vs. `copy` vs. `lineinfile`

| Modul | Einsatz |
|---|---|
| `template` | Datei **mit Variablen/Logik**, komplette Kontrolle über den Inhalt |
| `copy` | **Feste** Datei ohne Variablen |
| `lineinfile`/`blockinfile` | Nur **Teile** einer bestehenden Datei ändern |

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `Could not find or access 'x.j2'` | Datei nicht in `templates/` bzw. falscher Pfad |
| `'var' is undefined` | Variable nicht definiert: `default()` nutzen oder `vars` ergänzen |
| `TemplateSyntaxError: unexpected '}'` | Klammern/`endif`/`endfor` prüfen |
| `ansible_default_ipv4` fehlt | `gather_facts: false` im Play |
| Ausgabe enthält leere Zeilen | `{%- ... -%}` verwenden |
| Geschweifte Klammern sollen wörtlich erscheinen | einen `raw`/`endraw`-Block von Jinja2 verwenden |
| Task meldet immer `changed` | Ausdruck im Template ändert sich bei jedem Lauf (z. B. Zeitstempel) |

---

## Tag 93 – Ansible-Bedingungen

Mit **`when`** wird ein Task nur ausgeführt, wenn eine Bedingung zutrifft. Das ist die Grundlage für Playbooks, die auf **verschiedenen Systemen** und in **verschiedenen Situationen** richtig reagieren.

### Grundsyntax

```yaml
- name: Nur auf RedHat-Systemen installieren
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_os_family == "RedHat"
```

`when` enthält einen **Jinja2-Ausdruck ohne** `{{ }}`.

### Vergleiche und Operatoren

| Operator | Beispiel |
|---|---|
| `==`, `!=` | `ansible_distribution == "Ubuntu"` |
| `>`, `>=`, `<`, `<=` | `ansible_memtotal_mb >= 2048` |
| `and`, `or`, `not` | `a and (b or not c)` |
| `in`, `not in` | `"httpd" in packages` |
| `is defined` / `is not defined` | `app_port is defined` |
| `is none` | `value is none` |
| `\| bool` | `enable_feature \| bool` |

### Mehrere Bedingungen

```yaml
- name: Nur auf Ubuntu 22.04 oder neuer
  ansible.builtin.apt:
    name: apache2
    state: present
  when:
    - ansible_distribution == "Ubuntu"
    - ansible_distribution_major_version | int >= 22
```

Eine **Liste** wird mit **UND** verknüpft. Für ODER:

```yaml
when: ansible_distribution == "Ubuntu" or ansible_distribution == "Debian"
when: ansible_os_family in ["RedHat", "Rocky", "AlmaLinux"]
```

### Beliebte Fakten für Bedingungen

| Fakt | Beispielwerte |
|---|---|
| `ansible_os_family` | `RedHat`, `Debian`, `Suse` |
| `ansible_distribution` | `CentOS`, `Ubuntu`, `Rocky` |
| `ansible_distribution_major_version` | `"8"`, `"22"` (als String, mit `\| int` vergleichen) |
| `ansible_architecture` | `x86_64`, `aarch64` |
| `ansible_memtotal_mb` | RAM in MB |
| `ansible_processor_vcpus` | Anzahl vCPUs |
| `inventory_hostname` | Name im Inventory |
| `group_names` | Gruppen, in denen der Host ist |

### Bedingungen mit Ergebnissen früherer Tasks (`register`)

```yaml
- name: Prüfen, ob die Konfigurationsdatei existiert
  ansible.builtin.stat:
    path: /etc/app/app.conf
  register: conf_file

- name: Standardkonfiguration anlegen
  ansible.builtin.copy:
    src: app.conf
    dest: /etc/app/app.conf
  when: not conf_file.stat.exists
```

```yaml
- name: Dienst prüfen
  ansible.builtin.command: systemctl is-active httpd
  register: httpd_status
  changed_when: false
  failed_when: false

- name: Dienst starten, falls nicht aktiv
  ansible.builtin.service:
    name: httpd
    state: started
  when: httpd_status.stdout != "active"
```

Nützliche Eigenschaften eines registrierten Ergebnisses: `.rc`, `.stdout`, `.stderr`, `.changed`, `.failed`, `.skipped`, `.stdout_lines`.

Tests auf das Ergebnis:

```yaml
when: result is failed
when: result is succeeded
when: result is changed
when: result is skipped
```

### Bedingung zusammen mit einer Schleife

`when` wird **für jedes Element einzeln** ausgewertet:

```yaml
- name: Nur bestimmte Pakete installieren
  ansible.builtin.package:
    name: "{{ item.name }}"
    state: present
  loop:
    - { name: httpd,  install: true }
    - { name: telnet, install: false }
  when: item.install
```

### Bedingung für mehrere Tasks (`block`)

```yaml
- block:
    - name: Paket installieren
      ansible.builtin.dnf:
        name: httpd
        state: present
    - name: Dienst starten
      ansible.builtin.service:
        name: httpd
        state: started
  when: ansible_os_family == "RedHat"

- block:
    - name: Paket installieren
      ansible.builtin.apt:
        name: apache2
        state: present
  when: ansible_os_family == "Debian"
```

### Eigene Erfolgs- und Änderungskriterien

```yaml
- name: Skript ausführen
  ansible.builtin.command: /opt/check.sh
  register: check
  changed_when: "'UPDATED' in check.stdout"
  failed_when: check.rc not in [0, 2]
```

### Bedingungen für Handler und Importe

```yaml
- ansible.builtin.import_tasks: redhat.yml
  when: ansible_os_family == "RedHat"
```

> Bei `import_*` wird die Bedingung auf **jeden Task** der Datei angewendet. Bei `include_*` wird die **Einbindung** selbst bedingt.

### Wiederholen bis eine Bedingung erfüllt ist

```yaml
- name: Warten, bis die Anwendung antwortet
  ansible.builtin.uri:
    url: http://localhost:8080/health
    status_code: 200
  register: health
  until: health.status == 200
  retries: 10
  delay: 5
```

### Voraussetzungen prüfen (`assert`)

```yaml
- name: Voraussetzungen prüfen
  ansible.builtin.assert:
    that:
      - ansible_memtotal_mb >= 1024
      - ansible_distribution in ["Rocky", "AlmaLinux", "CentOS"]
    fail_msg: "Server erfüllt die Mindestanforderungen nicht"
    success_msg: "Voraussetzungen erfüllt"
```

### Weitere Tests (`is`)

```yaml
when: path is exists               # Datei existiert (auf dem Control Node)
when: name is match("^web")        # Regex am Anfang
when: name is search("prod")       # Regex irgendwo
when: version is version('2.0', '>=')
when: value is string
when: value is number
when: mylist is iterable
```

### Häufige Fallstricke

| Falle | Lösung |
|---|---|
| `when: "{{ var }} == 1"` | **Ohne** `{{ }}`: `when: var == 1` |
| Zahl als String verglichen (`"22" >= 20`) | In Zahl umwandeln: `\| int` |
| Boolean als String (`"false"` ist wahr) | `\| bool` verwenden |
| Undefinierte Variable | `is defined` prüfen oder `default()` |
| Tasks werden ohne Grund übersprungen (`skipping`) | Wert der Variable mit `debug` ausgeben |
| YAML interpretiert `yes`/`no`/`on` als Boolean | Strings in Anführungszeichen setzen |

### Debuggen

```yaml
- ansible.builtin.debug:
    msg: "OS: {{ ansible_os_family }}, Version: {{ ansible_distribution_major_version }}"
```

```bash
ansible-playbook playbook.yml -v
ansible-playbook playbook.yml --check --diff
```

---

## Terraform: Grundlagen

**Terraform** (HashiCorp) beschreibt Infrastruktur **deklarativ** in Konfigurationsdateien (HCL, Endung `.tf`). Es ermittelt, **was sich ändern muss**, und setzt das über die APIs der Anbieter (AWS, Azure, Google Cloud, Kubernetes ...) um. Das nennt man **Infrastructure as Code (IaC)**.

### Wichtige Begriffe

| Begriff | Bedeutung |
|---|---|
| **Provider** | Plugin für einen Anbieter (z. B. `hashicorp/aws`) |
| **Resource** | Zu verwaltendes Objekt (VPC, EC2-Instanz ...) |
| **Data Source** | Liest vorhandene Informationen (z. B. neueste AMI) |
| **Variable** | Eingabeparameter |
| **Output** | Ausgabe nach dem Apply (z. B. IP-Adresse) |
| **State** | Aufzeichnung, welche Objekte Terraform verwaltet (`terraform.tfstate`) |
| **Module** | Wiederverwendbares Paket von Ressourcen |
| **Plan** | Vorschau der Änderungen |

### Dateistruktur

```text
projekt/
├── main.tf            # Ressourcen
├── providers.tf       # Provider-Konfiguration
├── variables.tf       # Variablen
├── outputs.tf         # Ausgaben
├── terraform.tfvars   # Variablenwerte (keine Geheimnisse einchecken!)
└── .gitignore         # .terraform/, *.tfstate, *.tfvars mit Geheimnissen
```

### Provider-Konfiguration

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

Zugangsdaten **nie** im Code. Stattdessen:

```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="us-east-1"
# oder: aws configure / AWS_PROFILE / IAM-Rolle der Instanz
```

### Variablen und Ausgaben

`variables.tf`:

```hcl
variable "region" {
  description = "AWS-Region"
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
```

`outputs.tf`:

```hcl
output "vpc_id" {
  description = "ID der VPC"
  value       = aws_vpc.main.id
}
```

Werte übergeben:

```bash
terraform apply -var="region=eu-central-1"
terraform apply -var-file="prod.tfvars"
export TF_VAR_region="eu-central-1"
```

### Arbeitsablauf

```bash
terraform init            # Provider herunterladen, Backend initialisieren
terraform fmt             # Code formatieren
terraform validate        # Syntax und Struktur prüfen
terraform plan            # Vorschau der Änderungen
terraform plan -out=tfplan
terraform apply           # Änderungen anwenden (fragt nach Bestätigung)
terraform apply tfplan
terraform apply -auto-approve
terraform output          # Ausgaben anzeigen
terraform show            # Aktuellen Zustand anzeigen
terraform state list      # Verwaltete Ressourcen
terraform destroy         # Alles löschen
terraform destroy -target=aws_instance.web
```

Symbole im Plan: `+` anlegen, `-` löschen, `~` ändern, `-/+` ersetzen (löschen und neu anlegen).

### Ressourcen verknüpfen

```hcl
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id        # Verweis: Terraform erkennt die Abhängigkeit automatisch
  cidr_block = "10.0.1.0/24"
}
```

Explizite Abhängigkeit: `depends_on = [aws_internet_gateway.igw]`.

### Nützliche Konstrukte

```hcl
# Mehrere Ressourcen
resource "aws_subnet" "private" {
  count      = 2
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.${count.index + 10}.0/24"
}

# Mit Schlüsseln (bevorzugt, stabiler als count)
resource "aws_s3_bucket" "b" {
  for_each = toset(["logs", "assets"])
  bucket   = "devops-lab-${each.key}"
}

# Lokale Werte
locals {
  name_prefix = "devops-lab"
}

# Verweis auf ein Objekt, das schon existiert
data "aws_availability_zones" "available" {
  state = "available"
}
```

### State

Der **State** ist die Verbindung zwischen Code und realen Ressourcen.

- Enthält oft **sensible Daten** (Passwörter, Schlüssel): nicht in Git einchecken
- Für Teams: **Remote-Backend** (S3 + DynamoDB-Lock oder Terraform Cloud)

```hcl
terraform {
  backend "s3" {
    bucket         = "mein-terraform-state"
    key            = "lab/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

```bash
terraform state list
terraform state show aws_vpc.main
terraform import aws_vpc.main vpc-0abc123       # bestehende Ressource übernehmen
terraform state rm aws_instance.web             # aus dem State entfernen, nicht löschen
```

### Best Practices

- **Versionen** von Terraform und Providern festlegen
- `terraform fmt` und `validate` vor jedem Commit
- **Immer `plan` lesen**, bevor `apply` ausgeführt wird
- **Keine Geheimnisse** im Code, `sensitive = true` für Variablen und Ausgaben
- **Remote State** mit Sperre für Teams
- Aussagekräftige **Tags** (`Name`, `Project`, `Environment`)
- Wiederverwendung über **Module**
- **Kleine, abgeschlossene Änderungen**

### Typische Fehler

| Meldung | Ursache / Lösung |
|---|---|
| `Error: No valid credential sources found` | AWS-Zugangsdaten fehlen (Umgebungsvariablen/Profil) |
| `Error: Missing required argument` | Pflichtargument der Ressource fehlt, Doku prüfen |
| `Error: Reference to undeclared resource` | Tippfehler im Ressourcennamen |
| `Error acquiring the state lock` | Anderer Lauf aktiv oder abgebrochen: `terraform force-unlock <ID>` |
| `Provider requires a newer Terraform` | `required_version`/Provider-Version abgleichen |
| `Error: ... already exists` | Ressource existiert schon: `terraform import` oder Namen ändern |
| `UnauthorizedOperation` | IAM-Rechte des Benutzers reichen nicht |
| `Cycle` | Zirkuläre Abhängigkeit zwischen Ressourcen |

---

## Tag 94 – VPC erstellen

Eine **VPC (Virtual Private Cloud)** ist ein **isoliertes virtuelles Netzwerk** in AWS. Darin liegen Subnetze, Routing und Ressourcen wie EC2-Instanzen.

### Architektur

```text
VPC 10.0.0.0/16
├── Öffentliches Subnetz 10.0.1.0/24  --> Route 0.0.0.0/0 --> Internet Gateway
└── Privates Subnetz     10.0.2.0/24  --> kein direkter Internet-Zugang
```

### Minimale VPC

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
terraform init
terraform plan
terraform apply
terraform output vpc_id
```

### Wichtige Argumente

| Argument | Bedeutung |
|---|---|
| `cidr_block` | IP-Bereich der VPC (z. B. `10.0.0.0/16`) |
| `enable_dns_support` | DNS-Auflösung in der VPC |
| `enable_dns_hostnames` | DNS-Namen für Instanzen mit öffentlicher IP |
| `instance_tenancy` | `default` oder `dedicated` |
| `tags` | Metadaten (`Name` erscheint in der Konsole) |

### VPC mit öffentlichem Subnetz und Internetzugang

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

### Mit Variablen

```hcl
variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "vpc_name" {
  type    = string
  default = "devops-vpc"
}

resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr
  tags       = { Name = var.vpc_name }
}
```

### Planung der IP-Bereiche

| Ziel | Beispiel |
|---|---|
| VPC | `10.0.0.0/16` (65.536 Adressen) |
| Subnetz öffentlich AZ-a | `10.0.1.0/24` |
| Subnetz privat AZ-a | `10.0.11.0/24` |
| Subnetz öffentlich AZ-b | `10.0.2.0/24` |
| Subnetz privat AZ-b | `10.0.12.0/24` |

AWS reserviert in jedem Subnetz **5 Adressen**. Bereiche dürfen sich nicht überschneiden. Private Adressbereiche nach RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

### Prüfen

```bash
terraform show
terraform state list
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=devops-vpc"
```

### Aufräumen

```bash
terraform destroy
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `VpcLimitExceeded` | Limit von 5 VPCs pro Region erreicht: nicht benötigte löschen oder Limit erhöhen |
| `InvalidVpc.Range` | Ungültiger CIDR-Block (Präfix zwischen `/16` und `/28`) |
| `InvalidSubnet.Conflict` | Subnetz überschneidet sich mit einem anderen |
| `DependencyViolation` beim Löschen | Abhängige Ressourcen (Subnetze, IGW, ENIs) noch vorhanden: `terraform destroy` in der richtigen Reihenfolge |
| Keine Internetverbindung | Route zum IGW fehlt oder Route-Table-Association fehlt |

---

## Tag 95 – Security Group erstellen

Eine **Security Group (SG)** ist eine **zustandsbehaftete virtuelle Firewall** für Ressourcen wie EC2-Instanzen. Sie erlaubt Datenverkehr nur über **Allow-Regeln**. Alles andere ist verboten.

| Eigenschaft | Bedeutung |
|---|---|
| **Stateful** | Antworten auf erlaubte Anfragen sind automatisch erlaubt |
| **Nur Allow-Regeln** | Es gibt keine Deny-Regeln |
| **Standard** | Eingehend: alles verboten, Ausgehend: alles erlaubt |
| **VPC-gebunden** | Jede SG gehört zu genau einer VPC |

### Beispiel: Webserver-SG

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Erlaubt SSH, HTTP und HTTPS"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "SSH von Büro-Netz"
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
    description = "Alle ausgehenden Verbindungen"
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

> **Sicherheit:** SSH (Port 22) **nicht** für `0.0.0.0/0` öffnen. Auf bekannte IP-Bereiche beschränken oder besser **AWS Systems Manager Session Manager** nutzen (kein offener Port nötig).

### Regelfelder

| Feld | Bedeutung |
|---|---|
| `from_port` / `to_port` | Portbereich (bei einem einzelnen Port beide gleich) |
| `protocol` | `tcp`, `udp`, `icmp` oder `-1` (alle) |
| `cidr_blocks` | Erlaubte IPv4-Bereiche |
| `ipv6_cidr_blocks` | Erlaubte IPv6-Bereiche |
| `security_groups` | Zugriff von **anderen Security Groups** erlauben |
| `self` | Zugriff von Mitgliedern derselben SG |
| `prefix_list_ids` | Verwaltete Präfixlisten |
| `description` | Beschreibung der Regel |

### Zugriff zwischen Security Groups (Mehrschicht)

```hcl
resource "aws_security_group" "db" {
  name        = "db-sg"
  description = "Datenbank nur vom Webserver erreichbar"
  vpc_id      = aws_vpc.main.id

  ingress {
    description     = "MySQL vom Webserver"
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

### Regeln mit Variablen und `dynamic`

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

### Einzelne Regeln als eigene Ressourcen (empfohlen bei neuem Provider)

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

Vermischt man **Inline-Regeln** und **separate Regelressourcen** für dieselbe SG, überschreiben sie sich gegenseitig. Einen Weg wählen.

### Security Group vs. Network ACL

| | Security Group | Network ACL |
|---|---|---|
| Ebene | Instanz/Netzwerkschnittstelle | Subnetz |
| Zustand | **Stateful** | **Stateless** (Hin- und Rückweg regeln) |
| Regeln | Nur Allow | Allow und Deny |
| Auswertung | Alle Regeln | Nach Reihenfolge (Nummer) |

### Prüfen

```bash
terraform plan
aws ec2 describe-security-groups --group-ids <sg-id>
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `InvalidGroup.Duplicate` | Name in der VPC schon vergeben |
| `DependencyViolation` beim Löschen | SG wird noch von einer Instanz/anderen SG verwendet |
| Verbindung wird abgelehnt/timeout | Regel fehlt, falscher Port/Protokoll, Quell-IP passt nicht |
| Änderung ersetzt die SG (`-/+`) | Änderung von `name`/`vpc_id` erzwingt Neuanlage: `name_prefix` und `lifecycle { create_before_destroy = true }` |
| Regeln werden ständig überschrieben | Inline- und separate Regeln gemischt |
| SSH geht trotz offenem Port nicht | Route/IGW, Public IP, NACL oder Betriebssystem-Firewall prüfen |

---

## Tag 96 – EC2-Instanz erstellen

Eine **EC2-Instanz** ist ein virtueller Server in AWS. Terraform legt sie mit der Ressource **`aws_instance`** an.

### Aktuelles AMI per Data Source finden

AMI-IDs sind pro Region unterschiedlich. Daher per Filter suchen:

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

### SSH-Schlüsselpaar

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

> Der private Schlüssel landet dabei im **State**. Für Produktion besser ein vorhandenes Schlüsselpaar nutzen (`key_name = "bestehender-key"`) oder SSM Session Manager verwenden.

### Instanz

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
    echo "Hallo von $(hostname -f)" > /var/www/html/index.html
  EOF

  root_block_device {
    volume_size = 10
    volume_type = "gp3"
    encrypted   = true
  }

  metadata_options {
    http_tokens = "required"        # IMDSv2 erzwingen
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

### Wichtige Argumente

| Argument | Bedeutung |
|---|---|
| `ami` | Abbild für das Betriebssystem |
| `instance_type` | Größe (`t3.micro`, `t3.small`, `m5.large` ...) |
| `key_name` | SSH-Schlüsselpaar |
| `subnet_id` | Subnetz der Instanz |
| `vpc_security_group_ids` | Security Groups (bei Subnetz in VPC) |
| `associate_public_ip_address` | Öffentliche IP zuweisen oder nicht |
| `iam_instance_profile` | IAM-Rolle für die Instanz (Tag 97) |
| `user_data` | Startskript beim ersten Boot |
| `root_block_device` | Root-Volume (Größe, Typ, Verschlüsselung) |
| `ebs_block_device` | Zusätzliche Volumes |
| `monitoring` | Detailliertes CloudWatch-Monitoring (1-Minuten-Intervall) |
| `tags` | Metadaten (`Name`!) |

### Ablauf und Prüfung

```bash
terraform init
terraform plan
terraform apply
terraform output public_ip

curl http://$(terraform output -raw public_ip)
ssh -i devops-key.pem ec2-user@$(terraform output -raw public_ip)
```

Standardbenutzer je Image: **`ec2-user`** (Amazon Linux), `ubuntu` (Ubuntu), `admin` (Debian), `rocky` (Rocky Linux).

Bei Boot-Problemen: Logs der `user_data`:

```bash
sudo cat /var/log/cloud-init-output.log
```

### Mehrere Instanzen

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

### Lebenszyklus

```hcl
lifecycle {
  create_before_destroy = true
  ignore_changes        = [ami]          # neue AMI ersetzt nicht automatisch die Instanz
  prevent_destroy       = false
}
```

> Änderungen an `ami` oder `user_data` erzwingen standardmäßig eine **Neuanlage** (`-/+`). Im Plan beachten.

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `InvalidAMIID.NotFound` | AMI existiert in dieser Region nicht: Data Source nutzen |
| `UnauthorizedOperation` | IAM-Rechte fehlen |
| `InvalidKeyPair.NotFound` | Schlüsselpaar existiert nicht in der Region |
| `VPCIdNotSpecified` | Subnetz/SG ohne VPC-Bezug |
| `InstanceLimitExceeded` / `Unsupported` | Kontingent oder Instanztyp in der AZ nicht verfügbar |
| SSH-Timeout | Keine Public IP, Route/IGW, SG, falscher Benutzer |
| `user_data` lief nicht | Shebang fehlt, Skriptfehler: `cloud-init-output.log` lesen |
| Plan will Instanz ersetzen | Argument erzwingt Neuanlage (`ami`, `subnet_id`, `user_data`) |

---

## Tag 97 – IAM-Policy erstellen

**IAM (Identity and Access Management)** steuert, **wer** (Benutzer, Rolle) **was** (Aktionen) auf **welchen Ressourcen** darf. Eine **Policy** ist ein JSON-Dokument mit diesen Berechtigungen.

### Aufbau einer Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::mein-bucket", "arn:aws:s3:::mein-bucket/*"]
    }
  ]
}
```

| Feld | Bedeutung |
|---|---|
| `Effect` | `Allow` oder `Deny` (Deny hat immer Vorrang) |
| `Action` | Erlaubte/verbotene API-Aktionen (`service:Action`) |
| `Resource` | Betroffene Ressourcen (ARN) |
| `Condition` | Optionale Bedingungen (IP, Tags, MFA ...) |
| `Principal` | **Nur in Vertrauensrichtlinien/Resource Policies**: wer die Rolle übernehmen darf |

### Policy mit Terraform

**Variante 1: JSON mit `jsonencode`**

```hcl
resource "aws_iam_policy" "s3_read" {
  name        = "s3-read-policy"
  description = "Lesezugriff auf einen S3-Bucket"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:ListBucket"]
        Resource = [
          "arn:aws:s3:::mein-bucket",
          "arn:aws:s3:::mein-bucket/*"
        ]
      }
    ]
  })
}
```

**Variante 2: Data Source `aws_iam_policy_document` (empfohlen)**

```hcl
data "aws_iam_policy_document" "s3_read" {
  statement {
    sid       = "ListBucket"
    effect    = "Allow"
    actions   = ["s3:ListBucket"]
    resources = ["arn:aws:s3:::mein-bucket"]
  }

  statement {
    sid       = "ReadObjects"
    effect    = "Allow"
    actions   = ["s3:GetObject"]
    resources = ["arn:aws:s3:::mein-bucket/*"]
  }
}

resource "aws_iam_policy" "s3_read" {
  name   = "s3-read-policy"
  policy = data.aws_iam_policy_document.s3_read.json
}
```

### Policy einem Benutzer zuweisen

```hcl
resource "aws_iam_user" "dev" {
  name = "dev-user"
}

resource "aws_iam_user_policy_attachment" "dev_s3" {
  user       = aws_iam_user.dev.name
  policy_arn = aws_iam_policy.s3_read.arn
}
```

### Rolle für EC2 (Instanzprofil)

Eine **Rolle** hat eine **Vertrauensrichtlinie** (wer sie übernehmen darf) und **Berechtigungsrichtlinien**:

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

Die Instanz erhält damit **temporäre Zugangsdaten** automatisch über den Metadatendienst. **Keine** Access Keys auf dem Server speichern.

### Policy-Typen

| Typ | Beschreibung |
|---|---|
| **AWS-verwaltete Policy** | Von AWS bereitgestellt, z. B. `arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess` |
| **Kundenverwaltete Policy** | Selbst erstellt (`aws_iam_policy`), wiederverwendbar |
| **Inline-Policy** | Direkt an Benutzer/Rolle gebunden (`aws_iam_role_policy`) |
| **Resource-based Policy** | Direkt an Ressource (S3-Bucket-Policy, SQS ...) |

```hcl
resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.ec2_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}
```

### Prinzip der minimalen Rechte (Least Privilege)

- **Nur nötige Aktionen** erlauben (nicht `"Action": "*"`)
- **Konkrete Ressourcen** statt `"Resource": "*"`
- **Rollen** statt dauerhafter Access Keys
- **Bedingungen** nutzen (z. B. nur aus bestimmten IP-Bereichen)
- Regelmäßig mit **IAM Access Analyzer** prüfen

### Prüfen

```bash
terraform plan
aws iam get-policy --policy-arn <arn>
aws iam list-attached-role-policies --role-name ec2-s3-read-role
aws sts get-caller-identity                               # unter welcher Identität läuft ein Befehl?
```

Auf der Instanz:

```bash
aws sts get-caller-identity
aws s3 ls s3://mein-bucket
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `MalformedPolicyDocument` | JSON/HCL fehlerhaft, ungültige Aktion, falscher ARN |
| `EntityAlreadyExists` | Name existiert bereits (IAM-Namen sind kontoweit eindeutig) |
| `AccessDenied` bei der Nutzung | Aktion/Ressource fehlt in der Policy, anderes `Deny` oder SCP |
| Instanz erhält keine Berechtigungen | Instanzprofil nicht zugewiesen oder Rolle fehlt |
| `NoSuchEntity` | Rolle/Policy existiert noch nicht: Abhängigkeit per Referenz herstellen |
| Änderung wirkt verzögert | IAM ist **eventually consistent**, wenige Sekunden warten |
| Rolle lässt sich nicht übernehmen | Vertrauensrichtlinie (`Principal`) passt nicht zum Dienst |

---

## Tag 98 – EC2 in privatem VPC-Subnetz

Ein **privates Subnetz** hat **keine direkte Route zum Internet-Gateway**. Instanzen darin sind nicht öffentlich erreichbar. Das ist die Standardplatzierung für Anwendungs- und Datenbankserver.

### Architektur

```text
Internet
   │
Internet Gateway
   │
Öffentliches Subnetz (NAT Gateway, Bastion/Load Balancer)
   │
Privates Subnetz  --> EC2 (nur private IP), Ausgehend über NAT
```

### Privates Subnetz mit Routing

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

Ohne `route`-Block mit `0.0.0.0/0` hat das Subnetz **keinen** Internetzugang.

### Ausgehenden Internetzugang über NAT Gateway (optional)

Für Paket-Updates o. Ä. braucht die private Instanz einen **ausgehenden** Weg:

```hcl
resource "aws_eip" "nat" {
  domain = "vpc"
}

resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id           # NAT Gateway liegt im ÖFFENTLICHEN Subnetz
  tags          = { Name = "devops-nat" }

  depends_on = [aws_internet_gateway.igw]
}

resource "aws_route" "private_nat" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.nat.id
}
```

> **Kosten:** Ein NAT Gateway kostet stündlich und pro verarbeitetem GB. Im Lab nach dem Test löschen.

### Security Group nur für internen Zugriff

```hcl
resource "aws_security_group" "private_app" {
  name        = "private-app-sg"
  description = "Zugriff nur aus dem VPC"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "SSH aus dem VPC"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]
  }

  ingress {
    description     = "App-Port vom Webserver"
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

### EC2-Instanz im privaten Subnetz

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

Es gibt **keine** `public_ip`-Ausgabe.

### Wie greift man auf die Instanz zu?

| Weg | Beschreibung |
|---|---|
| **SSM Session Manager** (empfohlen) | Shell ohne offene Ports und ohne Bastion; Rolle mit `AmazonSSMManagedInstanceCore` |
| **Bastion Host** | Kleine Instanz im öffentlichen Subnetz, dann per SSH weiter |
| **VPN / Direct Connect** | Verbindung vom Firmennetz in die VPC |
| **Load Balancer** | Öffentlicher Zugang zur Anwendung, nicht zum Server |

**Bastion per SSH-Jump:**

```bash
ssh -J ec2-user@<bastion-public-ip> ec2-user@<private-ip> -i devops-key.pem
```

**SSM:**

```bash
aws ssm start-session --target <instance-id>
```

Ohne NAT Gateway braucht SSM **VPC-Endpunkte** im privaten Subnetz:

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

Die SG der Endpunkte muss **HTTPS (443) aus dem VPC** erlauben.

### Prüfen

```bash
terraform output private_ip
aws ec2 describe-instances --instance-ids <id> --query "Reservations[].Instances[].[PrivateIpAddress,PublicIpAddress]"
# von der Bastion aus:
ping -c 2 <private-ip>
curl http://<private-ip>:8080
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Instanz hat keinen Internetzugang | Route auf NAT Gateway fehlt, NAT liegt im falschen (privaten) Subnetz |
| SSH von außen nicht möglich | Gewollt: keine öffentliche IP. Bastion oder SSM nutzen |
| SSM-Verbindung schlägt fehl | Rolle ohne SSM-Policy, kein NAT/Endpunkte, Agent läuft nicht |
| `Timeout` zwischen Subnetzen | Security Group erlaubt Quelle nicht, NACL blockiert |
| NAT Gateway bleibt `pending`/schlägt fehl | Elastic IP fehlt, Subnetz ohne IGW-Route |
| `terraform destroy` hängt | NAT Gateway/Endpunkte/ENIs noch vorhanden: Abhängigkeiten warten lassen |
| Unerwartet hohe Kosten | NAT Gateway und Elastic IPs nach dem Test löschen |

---

## Tag 99 – IAM-Policy für DynamoDB-Zugriff

**Amazon DynamoDB** ist eine verwaltete NoSQL-Datenbank. Anwendungen auf EC2 sollen darauf zugreifen, **ohne Access Keys**, über eine **IAM-Rolle** mit **minimalen Rechten**.

### 1. DynamoDB-Tabelle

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

| Argument | Bedeutung |
|---|---|
| `billing_mode` | `PAY_PER_REQUEST` (nach Nutzung) oder `PROVISIONED` (feste Kapazität, dann `read_capacity`/`write_capacity`) |
| `hash_key` | Partitionsschlüssel |
| `range_key` | Sortierschlüssel (optional) |
| `attribute` | Nur **Schlüsselattribute** deklarieren, Typen `S`, `N`, `B` |

### 2. Policy mit minimalen Rechten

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
  description = "Lese- und Schreibzugriff auf die Tabelle orders"
  policy      = data.aws_iam_policy_document.dynamodb_access.json
}
```

**Nur-Lese-Variante:** `dynamodb:GetItem`, `dynamodb:Query`, `dynamodb:Scan`, `dynamodb:BatchGetItem`, `dynamodb:DescribeTable`.

### 3. Rolle, Zuweisung und Instanzprofil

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

### Alternativen zur Zuweisung

```hcl
# An einen IAM-Benutzer
resource "aws_iam_user_policy_attachment" "user_dynamodb" {
  user       = aws_iam_user.dev.name
  policy_arn = aws_iam_policy.dynamodb_access.arn
}

# An eine Gruppe
resource "aws_iam_group_policy_attachment" "group_dynamodb" {
  group      = aws_iam_group.developers.name
  policy_arn = aws_iam_policy.dynamodb_access.arn
}
```

### Feinere Einschränkungen mit Bedingungen

```hcl
statement {
  effect    = "Allow"
  actions   = ["dynamodb:GetItem", "dynamodb:Query"]
  resources = [aws_dynamodb_table.orders.arn]

  condition {
    test     = "ForAllValues:StringEquals"
    variable = "dynamodb:LeadingKeys"          # nur Zeilen mit bestimmtem Partitionsschlüssel
    values   = ["$${aws:userid}"]            # $$ maskiert das Dollarzeichen in Terraform
  }
}
```

Weitere nützliche Bedingungsschlüssel: `dynamodb:Attributes`, `dynamodb:Select`.

### Zugriff in der Praxis prüfen

Auf der Instanz (mit Rolle):

```bash
aws sts get-caller-identity
aws dynamodb put-item --table-name orders \
    --item '{"order_id":{"S":"A-1"},"created_at":{"N":"1700000000"}}' --region us-east-1
aws dynamodb get-item --table-name orders \
    --key '{"order_id":{"S":"A-1"},"created_at":{"N":"1700000000"}}' --region us-east-1
aws dynamodb scan --table-name orders --region us-east-1
```

Berechtigungen simulieren:

```bash
aws iam simulate-principal-policy \
    --policy-source-arn <role-arn> \
    --action-names dynamodb:PutItem dynamodb:DeleteTable \
    --resource-arns <table-arn>
```

### Netzwerk: DynamoDB aus privaten Subnetzen

Eine Instanz im **privaten Subnetz ohne NAT** erreicht DynamoDB über einen **Gateway-Endpunkt** (kostenlos):

```hcl
resource "aws_vpc_endpoint" "dynamodb" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.${var.region}.dynamodb"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [aws_route_table.private.id]
}
```

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `AccessDeniedException` | Aktion fehlt in Policy, falscher Tabellen-ARN, falsche Region |
| `ResourceNotFoundException` | Tabelle existiert nicht in dieser Region/diesem Konto |
| `ValidationException` bei `put-item` | Schlüsselattribut fehlt oder falscher Typ |
| `Unable to locate credentials` | Instanzprofil nicht zugewiesen, IMDS blockiert |
| Verbindung hängt im privaten Subnetz | Weder NAT noch Gateway-Endpunkt vorhanden |
| Zugriff auf Index schlägt fehl | `"${table_arn}/index/*"` in `resources` fehlt |
| `terraform destroy` löscht Tabelle nicht | `deletion_protection_enabled` aktiv, vorher abschalten |

---

## Tag 100 – CloudWatch-Alarm

**Amazon CloudWatch** sammelt **Metriken** (CPU, Netzwerk, Festplatte ...). Ein **Alarm** beobachtet eine Metrik und löst eine **Aktion** aus, wenn ein Schwellenwert überschritten wird, z. B. eine Benachrichtigung per **SNS**.

```text
EC2-Instanz --> Metrik CPUUtilization --> CloudWatch-Alarm --> SNS-Topic --> E-Mail / Lambda / ...
```

### 1. SNS-Topic für Benachrichtigungen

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

Der Empfänger muss die **Bestätigungs-E-Mail** von AWS freigeben, sonst erhält er keine Meldungen.

### 2. Alarm für hohe CPU-Auslastung

```hcl
resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "ec2-cpu-high"
  alarm_description   = "CPU-Auslastung der Instanz ueber 80 Prozent"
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

### Wichtige Argumente

| Argument | Bedeutung |
|---|---|
| `alarm_name` | Eindeutiger Name |
| `metric_name` / `namespace` | Metrik und Dienst (z. B. `CPUUtilization` in `AWS/EC2`) |
| `dimensions` | Eingrenzung auf eine Ressource (`InstanceId`) |
| `statistic` | `Average`, `Sum`, `Minimum`, `Maximum`, `SampleCount` |
| `period` | Auswertungsintervall in Sekunden (60, 300 ...) |
| `evaluation_periods` | Anzahl der Intervalle, die betrachtet werden |
| `datapoints_to_alarm` | Wie viele davon den Schwellenwert verletzen müssen („M von N") |
| `threshold` | Schwellenwert |
| `comparison_operator` | `GreaterThanThreshold`, `GreaterThanOrEqualToThreshold`, `LessThanThreshold`, `LessThanOrEqualToThreshold` |
| `treat_missing_data` | `missing`, `notBreaching`, `breaching`, `ignore` |
| `alarm_actions` | Aktionen beim Wechsel in den Zustand **ALARM** |
| `ok_actions` | Aktionen beim Wechsel zu **OK** |
| `insufficient_data_actions` | Aktionen bei **INSUFFICIENT_DATA** |

### Alarmzustände

| Zustand | Bedeutung |
|---|---|
| `OK` | Schwellenwert nicht verletzt |
| `ALARM` | Schwellenwert verletzt |
| `INSUFFICIENT_DATA` | Zu wenig Daten (z. B. Instanz neu oder gestoppt) |

### Weitere nützliche Alarme

**Statusprüfung der Instanz fehlgeschlagen (mit automatischer Wiederherstellung):**

```hcl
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

**Niedrige CPU (Kostenhinweis):**

```hcl
comparison_operator = "LessThanThreshold"
threshold           = 5
evaluation_periods  = 12
period              = 300
```

**DynamoDB: Drosselung:**

```hcl
metric_name = "ThrottledRequests"
namespace   = "AWS/DynamoDB"
dimensions  = { TableName = aws_dynamodb_table.orders.name }
statistic   = "Sum"
threshold   = 1
```

**Hinweis zu Speicher/Festplatte:** RAM- und Festplattenauslastung gibt es nicht als Standardmetrik. Dafür den **CloudWatch Agent** auf der Instanz installieren (Namespace `CWAgent`).

### Mit Variablen

```hcl
variable "cpu_threshold" {
  type    = number
  default = 80
}

variable "alert_email" {
  type = string
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}
```

```bash
terraform apply -var="alert_email=admin@example.com" -var="cpu_threshold=70"
```

### Alarm testen

```bash
# CPU-Last auf der Instanz erzeugen
sudo dnf install -y stress-ng
stress-ng --cpu 2 --timeout 600s

# Alarmzustand abfragen
aws cloudwatch describe-alarms --alarm-names ec2-cpu-high \
    --query "MetricAlarms[].[AlarmName,StateValue,StateReason]"

# Zustand künstlich setzen (Test der Benachrichtigung)
aws cloudwatch set-alarm-state --alarm-name ec2-cpu-high \
    --state-value ALARM --state-reason "Test"
```

### Monitoring-Intervall

| Variante | Intervall | Kosten |
|---|---|---|
| Standard-Monitoring | 5 Minuten | Kostenlos |
| Detailliertes Monitoring (`monitoring = true`) | 1 Minute | Zusatzkosten |

Für eine Periode von 60 Sekunden ist detailliertes Monitoring nötig.

### Best Practices

- **Sinnvolle Schwellenwerte** und mehrere Auswertungsperioden, um Fehlalarme zu vermeiden
- `treat_missing_data` bewusst wählen (`notBreaching` bei gestoppten Instanzen)
- Immer auch **`ok_actions`** setzen, damit man erfährt, wenn das Problem behoben ist
- Alarme **mit Tags** und **aussagekräftigen Namen** versehen
- Benachrichtigungen an **Teams-/Slack-/PagerDuty**-Integrationen leiten (über SNS/Lambda)
- Alarme im **Code** verwalten, nicht in der Konsole

### Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| Alarm bleibt `INSUFFICIENT_DATA` | Falscher Namespace/Dimension, Instanz gestoppt, Metrik noch nicht vorhanden |
| Keine E-Mail trotz Alarm | SNS-Abonnement nicht bestätigt, Spam-Ordner |
| Alarm löst nicht aus | Schwellenwert/Operator falsch, `period × evaluation_periods` zu lang |
| `Invalid ... dimensions` | Dimensionsname falsch (`InstanceId`, `TableName` ...) |
| Alarm wechselt ständig | Zu kurze Periode, `datapoints_to_alarm`/`evaluation_periods` erhöhen |
| Aktion `ec2:recover` schlägt fehl | Nur für unterstützte Instanztypen, Region im ARN prüfen |
| Alarm nach `destroy` noch sichtbar | Manuell erstellt oder State-Drift: `terraform import` bzw. in der Konsole löschen |

---

## Cheat Sheet

| Thema | Wichtigste Punkte |
|---|---|
| Jinja2-Templates (Tag 92) | `template`-Modul, `{{ }}`, `{% %}`, Filter (`default`, `join`, `to_nice_json`), `validate` |
| Ansible-Bedingungen (Tag 93) | `when` ohne `{{ }}`, Fakten, `register`, `is defined`, `failed_when`, `assert`, `until` |
| Terraform-Ablauf | `init` → `fmt` → `validate` → `plan` → `apply` → `destroy` |
| VPC (Tag 94) | `aws_vpc`, `aws_subnet`, `aws_internet_gateway`, `aws_route_table` + Association |
| Security Group (Tag 95) | `aws_security_group`, `ingress`/`egress`, stateful, `security_groups` für Mehrschicht |
| EC2 (Tag 96) | `aws_instance`, AMI per `data "aws_ami"`, Key Pair, `user_data`, Tags |
| IAM-Policy (Tag 97) | `aws_iam_policy_document`, `aws_iam_role`, Attachment, `aws_iam_instance_profile` |
| Privates Subnetz (Tag 98) | Keine IGW-Route, `associate_public_ip_address = false`, NAT/SSM/Bastion |
| DynamoDB-Zugriff (Tag 99) | `aws_dynamodb_table`, Policy auf Tabellen-ARN (+ `/index/*`), Rolle am Instanzprofil |
| CloudWatch-Alarm (Tag 100) | `aws_cloudwatch_metric_alarm`, SNS-Topic, `alarm_actions`, `treat_missing_data` |

### Terraform-Befehle

| Befehl | Zweck |
|---|---|
| `terraform init` | Provider laden, Backend einrichten |
| `terraform fmt` / `validate` | Formatieren / prüfen |
| `terraform plan [-out=f]` | Vorschau der Änderungen |
| `terraform apply [f]` | Änderungen anwenden |
| `terraform destroy` | Alles löschen |
| `terraform output [-raw] name` | Ausgaben anzeigen |
| `terraform state list/show/rm` | State untersuchen |
| `terraform import adr id` | Bestehende Ressource übernehmen |
| `terraform taint`/`apply -replace=adr` | Ressource neu erzwingen |
| `terraform providers` | Verwendete Provider anzeigen |

### AWS-Ressourcen im Zusammenspiel

```text
VPC
├── Internet Gateway ── Route Table (öffentlich) ── Öffentliches Subnetz ── NAT Gateway
│                                                          └── Webserver (EC2 + Security Group)
└── Route Table (privat, Route auf NAT) ── Privates Subnetz
                                                └── App-Server (EC2) ── IAM-Rolle ── DynamoDB
                                                         └── CloudWatch-Alarm ── SNS ── E-Mail
```

### Terraform: Typische Fehlersuche

1. `terraform validate` und `fmt` → Syntaxfehler
2. `terraform plan` genau lesen: `+`, `~`, `-`, `-/+`
3. Fehlermeldung des **Providers** (AWS-API) beachten, enthält meist Ursache und Parameter
4. Zugangsdaten und Region prüfen: `aws sts get-caller-identity`
5. `TF_LOG=DEBUG terraform apply` für detaillierte Protokolle
6. Abhängigkeiten per Referenz abbilden, nur im Notfall `depends_on`
7. Nach Tests **`terraform destroy`**, um Kosten zu vermeiden

---

## Fazit

Der letzte Abschnitt schließt den Bogen von **Konfigurationsmanagement** zu **Infrastruktur als Code**. In Ansible machen **Jinja2-Templates** (Tag 92) und **Bedingungen** (Tag 93) Playbooks flexibel und systemübergreifend nutzbar. Mit **Terraform** wird die gesamte Cloud-Umgebung beschreibbar und reproduzierbar: **VPC** (Tag 94) und **Security Groups** (Tag 95) bilden das Netzwerk, **EC2** (Tag 96) liefert die Server, **IAM** (Tag 97, 99) regelt Zugriffe nach dem Prinzip der minimalen Rechte, **private Subnetze** (Tag 98) schützen Anwendungen, und **CloudWatch** (Tag 100) überwacht das Ergebnis.

Über alle 100 Tage zieht sich ein gemeinsamer Faden: vom einzelnen Linux-Befehl über Git, Docker, Kubernetes und Jenkins bis zu Ansible und Terraform. Das Ziel ist stets **Automatisierung, Wiederholbarkeit und Nachvollziehbarkeit**. Alles liegt als **Code in Git**, wird **automatisch geprüft und ausgerollt**, **abgesichert** (Secrets, minimale Rechte) und **überwacht**. Wer diesen Grundsätzen folgt, kann Systeme zuverlässig betreiben und bei Problemen **systematisch** nach Status, Logs, Konfiguration und Abhängigkeiten suchen.
{% endraw %}
