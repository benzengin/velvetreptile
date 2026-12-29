---
title: "Project Blueprint: Ansible Two-Tier Architecture Deployment on AWS"
date: 2026-12-13 10:50:00 +0100
categories: [DevOps, Configuration Management]
tags: [ansible, aws, vpc, ec2, apache, mysql, automation, iac, devops]
mermaid: true
---
{% raw %}

> **TL;DR:** A hands-on infrastructure automation blueprint demonstrating how to configure and deploy a **Two-Tier Web & Database Architecture on AWS** using **Ansible**—covering VPC public/private subnet segmentation, SSH connectivity (including Bastion `ProxyJump` and AWS SSM), idempotent YAML playbooks for **Apache** and **MySQL**, **Ansible Vault** secret encryption, and dynamic EC2 inventories.
> {: .prompt-info }

## 1. Architecture Overview

In a classic **Two-Tier Architecture**, the presentation layer (Web Server) and the data layer (Database Server) are separated into distinct network tiers inside a custom **Amazon VPC**. **Ansible** acts as an agentless configuration management engine from a central **Control Node**, connecting over SSH (or AWS Systems Manager) to enforce a consistent, idempotent server state.

```mermaid
flowchart TB
    USER["Internet Users"] --> IGW["Internet Gateway (IGW)"]
    IGW --> WEB["Public Subnet (VPC)<br/>EC2 Web Server: Apache + HTML"]
    WEB -->|"MySQL Port 3306<br/>(Web SG Only)"| DB["Private Subnet (VPC)<br/>EC2 Database Server: MySQL"]

    CTRL["Ansible Control Node<br/>(YAML Playbooks + Inventory)"] -->|"SSH (Port 22)"| WEB
    CTRL -.->|"SSH ProxyJump / Bastion<br/>or AWS SSM Plugin"| DB
```

## 2. Key Components & Roles

| Component | Layer / Role | Responsibility |
| :--- | :--- | :--- |
| **Ansible Control Node** | Automation Engine | Central management host executing YAML playbooks via Python and SSH without requiring agents on target nodes. |
| **Inventory (Static & Dynamic)** | Host Targeting | Defines managed EC2 instances and groups (`webservers`, `dbservers`) along with connection variables. |
| **YAML Playbooks & Modules** | Desired State Configuration | Declaratively installs packages, configures services, deploys templates, and enforces idempotency. |
| **AWS VPC & Subnets** | Network Isolation | Separates internet-facing web instances (**Public Subnet**) from isolated backend databases (**Private Subnet**). |
| **Internet Gateway (IGW)** | Public Ingress/Egress | Enables external HTTP/HTTPS traffic to reach the Apache web server in the public subnet. |
| **EC2 Web Server (Apache)** | Tier 1 — Presentation | Serves the web application (`HTML/CSS/JS`) on port `80` and communicates with the backend database. |
| **EC2 Database Server (MySQL)** | Tier 2 — Data | Runs MySQL in the private subnet, accepting traffic exclusively from the Web Server Security Group on port `3306`. |

## 3. Recommended Project Directory Structure

Organizing playbooks, inventories, and encrypted secrets cleanly makes the project maintainable and production-ready:

```text
ansible-aws-two-tier/
├── ansible.cfg
├── inventory/
│   ├── hosts.ini              # Static inventory (with ProxyJump for private DB)
│   └── aws_ec2.yml            # Dynamic AWS EC2 inventory plugin
├── group_vars/
│   ├── all.yml
│   └── dbservers/
│       └── vault.yml          # Encrypted MySQL credentials (Ansible Vault)
├── playbooks/
│   ├── site.yml               # Master playbook orchestrating both tiers
│   ├── webserver.yml          # Apache + HTML deployment
│   └── database.yml           # MySQL installation & hardening
└── files/
    └── index.html             # Static web application page
```

## 4. Configuration & Playbook Implementation

### 1. `ansible.cfg`

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = ubuntu
private_key_file = ~/.ssh/aws-devops-key.pem
host_key_checking = False
retry_files_enabled = False
interpreter_python = auto_silent

[ssh_connection]
pipelining = True
```

### 2. Static Inventory with SSH `ProxyJump` (`inventory/hosts.ini`)

Because the MySQL instance resides in a **Private Subnet** without a public IP address, Ansible routes its SSH connection seamlessly through the public web/bastion host using `ProxyJump`:

```ini
[webservers]
web-01 ansible_host=<WEB_PUBLIC_IP>

[dbservers]
db-01 ansible_host=<DB_PRIVATE_IP> ansible_ssh_common_args='-o ProxyJump=ubuntu@<WEB_PUBLIC_IP>'

[two_tier:children]
webservers
dbservers
```

### 3. Encrypting Database Credentials with Ansible Vault

Never store database passwords in plain text inside YAML playbooks:

```bash
ansible-vault create group_vars/dbservers/vault.yml
```

Inside `vault.yml`:

```yaml
vault_mysql_root_password: "Str0ngRootPassw0rd!2026"
vault_mysql_app_db: "app_production"
vault_mysql_app_user: "app_user"
vault_mysql_app_password: "S3cureAppUserPass!2026"
```

### 4. Web Tier Playbook (`playbooks/webserver.yml`)

```yaml
---
- name: Configure Tier 1 - Apache Web Server
  hosts: webservers
  become: true

  tasks:
    - name: Update apt cache and install Apache
      ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true

    - name: Deploy application index.html
      ansible.builtin.copy:
        src: ../files/index.html
        dest: /var/www/html/index.html
        owner: www-data
        group: www-data
        mode: "0644"
      notify: Restart Apache

    - name: Ensure Apache service is enabled and running
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true

  handlers:
    - name: Restart Apache
      ansible.builtin.service:
        name: apache2
        state: restarted
```

### 5. Database Tier Playbook (`playbooks/database.yml`)

```yaml
---
- name: Configure Tier 2 - MySQL Database Server
  hosts: dbservers
  become: true
  vars_files:
    - ../group_vars/dbservers/vault.yml

  tasks:
    - name: Install MySQL Server and Python MySQL driver
      ansible.builtin.apt:
        name:
          - mysql-server
          - python3-pymysql
        state: present
        update_cache: true

    - name: Bind MySQL to private VPC network interface
      ansible.builtin.lineinfile:
        path: /etc/mysql/mysql.conf.d/mysqld.cnf
        regexp: "^bind-address"
        line: "bind-address = 0.0.0.0"
      notify: Restart MySQL

    - name: Ensure MySQL service is started and enabled
      ansible.builtin.service:
        name: mysql
        state: started
        enabled: true

    - name: Create application database
      community.mysql.mysql_db:
        name: "{{ vault_mysql_app_db }}"
        state: present
        login_unix_socket: /var/run/mysqld/mysqld.sock

    - name: Create application database user restricted to VPC subnet
      community.mysql.mysql_user:
        name: "{{ vault_mysql_app_user }}"
        password: "{{ vault_mysql_app_password }}"
        priv: "{{ vault_mysql_app_db }}.*:ALL"
        host: "10.0.%.%"
        state: present
        login_unix_socket: /var/run/mysqld/mysqld.sock

  handlers:
    - name: Restart MySQL
      ansible.builtin.service:
        name: mysql
        state: restarted
```

### 6. Master Playbook (`playbooks/site.yml`) & Execution

```yaml
---
- import_playbook: database.yml
- import_playbook: webserver.yml
```

Run connectivity verification and execute the full deployment:

```bash
# 1. Verify SSH connectivity to both public and private tiers
ansible all -m ping

# 2. Dry-run with diff output
ansible-playbook playbooks/site.yml --ask-vault-pass --check --diff

# 3. Execute idempotent deployment
ansible-playbook playbooks/site.yml --ask-vault-pass
```

> **Idempotency Verification:** Run `ansible-playbook playbooks/site.yml --ask-vault-pass` a second time immediately afterward. Every task should report `ok` with `changed=0`—proving your automation is truly idempotent.
> {: .prompt-tip }

## 5. Production Upgrades Beyond the Basic Lab

When moving this two-tier architecture from a learning lab to a hardened production environment, apply these three upgrades:

1. **Dynamic EC2 Inventory (`amazon.aws.aws_ec2`):** Replace static IP addresses in `hosts.ini` with the `aws_ec2` inventory plugin so Ansible automatically discovers EC2 instances by AWS tags (`Tier=web`, `Tier=db`).
2. **Zero-SSH Access via AWS Systems Manager (`aws_ssm`):** Instead of opening port `22` on Security Groups and managing `.pem` SSH keys, attach an IAM Instance Profile (`AmazonSSMManagedInstanceCore`) to your EC2 instances and set `ansible_connection: community.aws.aws_ssm`.
3. **Managed Database & Load Balancing:** For high availability across multiple Availability Zones, place an **Application Load Balancer (ALB)** in front of an Auto Scaling Group of web servers and migrate MySQL to **Amazon RDS Multi-AZ**.

> **Security Reminder:** Ensure the MySQL EC2 instance's Security Group allows inbound TCP traffic on port `3306` **only** from the Web Server's Security Group ID—never from `0.0.0.0/0`.
> {: .prompt-warning }
{% endraw %}
