---
title: "Configuration Management mit Ansible"
date: 2026-12-03 12:15:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [ansible, configuration-management, automation, yaml, playbooks, devops]
mermaid: true
---
{% raw %}

> **TL;DR:** Während **Terraform** die Infrastruktur bereitstellt (*Provisioning*), richtet **Ansible** Betriebssysteme, Pakete, Dienste und Konfigurationsdateien auf bestehenden Servern ein (*Configuration Management*). Ansible arbeitet **agentenlos** über SSH, beschreibt den Soll-Zustand in **YAML-Playbooks** und ist **idempotent** – mehrfaches Ausführen führt immer zum gleichen Ergebnis.

## 1. Wie Ansible funktioniert

```mermaid
flowchart LR
    CTRL["Control Node<br/>(Ansible CLI + Playbooks)"] -->|"SSH (agentenlos)"| INV["Inventory<br/>(hosts.ini / hosts.yml)"]
    INV --> WEB1["Managed Node 1<br/>(Webserver)"]
    INV --> WEB2["Managed Node 2<br/>(Webserver)"]
    INV --> DB1["Managed Node 3<br/>(Datenbank)"]
```

### Terraform vs. Ansible im Zusammenspiel

| Aspekt | Terraform | Ansible |
| :--- | :--- | :--- |
| **Hauptfokus** | Cloud-Infrastruktur erstellen & verwalten (VPC, EC2, EKS, RDS). | Software, Pakete, Benutzer und Konfiguration auf Servern verwalten. |
| **Architektur** | Nutzt Cloud-APIs und speichert den Zustand in einer State-Datei. | Arbeitet agentenlos per SSH (Linux) oder WinRM (Windows) ohne eigene State-Datei. |
| **Typischer Einsatz** | „Erstelle 3 Ubuntu-EC2-Instanzen und eine Security Group.“ | „Installiere Docker & Nginx auf allen 3 Instanzen und starte den Dienst.“ |

## 2. Zentrale Bausteine in Ansible

* **Control Node:** Der Rechner (oder CI-Runner), auf dem Ansible installiert ist und von dem aus die Befehle gestartet werden.
* **Managed Nodes:** Die Zielserver, die konfiguriert werden (benötigen nur SSH-Zugang und Python).
* **Inventory:** Liste und Gruppierung der Zielserver (z. B. `[webservers]`, `[databases]`) inklusive Verbindungsvariablen.
* **Modules:** Vorgefertigte Bausteine für Aufgaben wie Paketinstallation (`ansible.builtin.apt`), Dateien kopieren (`copy`), Templates rendern (`template`) oder Dienste steuern (`service`).
* **Playbooks & Tasks:** YAML-Dateien, die festlegen, welche **Tasks** auf welcher Servergruppe ausgeführt werden.
* **Roles:** Strukturierte, wiederverwendbare Pakete aus Tasks, Variablen, Templates und Handlern (z. B. eine Rolle `nginx` oder `docker`).

## 3. Praxisbeispiel: Inventory & Webserver-Playbook

### Inventory (`inventory.ini`)

```ini
[webservers]
web-01 ansible_host=10.0.1.10 ansible_user=ubuntu
web-02 ansible_host=10.0.1.11 ansible_user=ubuntu
```

### Playbook (`setup-web.yml`)

```yaml
---
- name: Nginx Webserver einrichten und starten
  hosts: webservers
  become: true

  vars:
    app_port: 80

  tasks:
    - name: Paket-Cache aktualisieren und Nginx installieren
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Eigene Startseite ausrollen
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "<h1>Deployed with Ansible on {{ inventory_hostname }}</h1>\n"
        mode: "0644"
      notify: Nginx neu laden

    - name: Sicherstellen, dass Nginx läuft und beim Booten startet
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Nginx neu laden
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

### Wichtige Ansible-Befehle

```bash
ansible all -i inventory.ini -m ping                 # SSH-Verbindung & Python auf allen Hosts testen
ansible-playbook -i inventory.ini setup-web.yml --check   # Dry-Run ohne echte Änderungen
ansible-playbook -i inventory.ini setup-web.yml           # Playbook ausführen
ansible-vault encrypt secrets.yml                         # Sensible Variablen-Datei verschlüsseln
```

## 4. Typische Stolperfallen & Best Practices

* **Fehlende Idempotenz bei `shell`- oder `command`-Tasks:**
  Wer statt spezialisierter Module (`apt`, `copy`, `lineinfile`) pauschal `ansible.builtin.shell` verwendet, führt Befehle bei jedem Lauf erneut aus. Lösung: Immer zuerst prüfen, ob ein passendes Ansible-Modul existiert, oder `creates:` / `changed_when:` nutzen.
* **Klartext-Passwörter im Playbook:**
  API-Keys oder Datenbankpasswörter gehören nicht unverschlüsselt ins Git-Repo. Lösung: Sensible Variablen mit **Ansible Vault** (`ansible-vault`) verschlüsseln.
* **SSH-Host-Key-Checking blockiert CI/CD-Pipelines:**
  Bei neu erstellten Cloud-Instanzen fragt SSH interaktiv nach dem Fingerprint. Lösung: Sauberes Key-Management oder gezielt `ANSIBLE_HOST_KEY_CHECKING=False` in der Pipeline setzen.

**Vorheriger Teil:** *Teil 8 – Infrastructure as Code (IaC) mit Terraform*{% endraw %}
