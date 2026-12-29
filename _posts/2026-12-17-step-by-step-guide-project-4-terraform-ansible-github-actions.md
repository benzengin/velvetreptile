## title: "Project 4 Step-by-Step Guide: Terraform + Ansible via GitHub Actions (Secretless OIDC)"
date: 2026-12-17 08:00:00 +0100
categories: \[DevOps, IaC & Automation\]
tags: \[terraform, ansible, github-actions, aws, oidc, iac, configuration-management, ec2, ssm, portfolio-blueprint\]
mermaid: true

> **TL;DR:** This hands-on guide walks you through **Project 4** of the 2027 DevOps Portfolio Series: combining **Terraform** (immutable cloud infrastructure provisioning) with **Ansible** (idempotent OS hardening & application configuration) inside a **secretless GitHub Actions CI/CD pipeline** powered by **AWS OIDC**. No hardcoded AWS access keys, no manual SSH inventory lists—just clean, repeatable, tag-driven automation.
> {: .prompt-info }

## 1. Architecture & Separation of Concerns

A classic DevOps mistake is using Terraform `remote-exec` provisioners to install packages or using Ansible to manage VPC route tables. Instead, this blueprint enforces a strict separation of concerns:

* **Terraform** owns the **Infrastructure Layer** (VPC, subnets, Security Groups, EC2 instances, IAM Instance Profiles).

* **Ansible** owns the **Configuration Layer** (OS security updates, Nginx reverse proxy, firewall hardening, systemd service deployment, and rolling restarts).

* **GitHub Actions (OIDC)** orchestrates both tools automatically without storing static AWS credentials.

```
flowchart LR
    GIT["1. Git Push / PR<br/>(main branch)"] --> OIDC["2. GitHub Actions<br/>(AWS OIDC Token Exchange)"]
    OIDC --> TF["3. Terraform Apply<br/>(VPC + SG + EC2 + SSM Profile)"]
    TF -->|"S3 Native State Lock"| STATE["Amazon S3 Backend<br/>(use_lockfile = true)"]
    TF --> INV["4. Ansible Dynamic Inventory<br/>(amazon.aws.aws_ec2 via Tags)"]
    INV --> ANS["5. Ansible Playbook<br/>(OS Hardening + Nginx + App)"]
    ANS -->|"serial: 25% Rolling Update"| EC2["AWS EC2 Fleet<br/>(Tagged Environment: prod)"]

```

### Repository Structure

```
terraform-ansible-gha-blueprint/
├── terraform/
│   ├── backend.tf
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   └── aws_ec2.yml
│   ├── playbooks/
│   │   └── site.yml
│   └── roles/
│       └── webserver/
│           ├── tasks/
│           │   └── main.yml
│           ├── templates/
│           │   └── nginx.conf.j2
│           └── handlers/
│               └── main.yml
├── .github/
│   └── workflows/
│       └── infra-and-config.yml
└── README.md

```

## 2. Step-by-Step Implementation

### Step 1: Configure AWS OIDC Provider & IAM Role

1. In the **AWS IAM Console**, add an **Identity Provider** (`OpenID Connect`) with Provider URL `https://token.actions.githubusercontent.com` and Audience `sts.amazonaws.com`.

2. Create an IAM Role named `github-actions-tf-ansible` with a trust policy scoped strictly to your repository and `main` branch:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:your-org/terraform-ansible-gha-blueprint:ref:refs/heads/main"
        }
      }
    }
  ]
}

```

### Step 2: Write the Terraform Configuration (Remote State & EC2 Fleet)

Create `terraform/backend.tf` using encrypted S3 state with Terraform's native lockfile (`use_lockfile = true`, Terraform 1.10+):

```
terraform {
  required_version = ">= 1.10.0"
  backend "s3" {
    bucket       = "myorg-tf-state-bucket"
    key          = "portfolio-p4/prod/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}

```

Create `terraform/main.tf` to provision a Security Group and tagged EC2 instances ready for Ansible discovery via `aws_ec2` dynamic inventory:

```
provider "aws" {
  region = var.aws_region
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_security_group" "web_sg" {
  name        = "portfolio-web-sg"
  description = "Allow HTTP/HTTPS and restricted SSH"
  vpc_id      = var.vpc_id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from Runner/Admin"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.admin_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  count                  = 2
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.micro"
  subnet_id              = var.public_subnet_id
  vpc_security_group_ids = [aws_security_group.web_sg.id]
  key_name               = var.ssh_key_name

  metadata_options {
    http_tokens = "required" # Enforce IMDSv2
  }

  tags = {
    Name        = "portfolio-web-${count.index + 1}"
    Environment = "prod"
    Role        = "webserver"
    ManagedBy   = "terraform"
  }
}

```

### Step 3: Configure Ansible Dynamic Inventory (`amazon.aws.aws_ec2`)

Instead of maintaining fragile static IP lists, Ansible queries the AWS API dynamically using resource tags. Create `ansible/inventory/aws_ec2.yml`:

```
plugin: amazon.aws.aws_ec2
regions:
  - eu-central-1
filters:
  instance-state-name: running
  tag:Role: webserver
keyed_groups:
  - key: tags.Environment
    prefix: env
  - key: tags.Role
    prefix: role
compose:
  ansible_host: public_ip_address
  ansible_user: "'ubuntu'"

```

Create `ansible/ansible.cfg`:

```
[defaults]
inventory = inventory/aws_ec2.yml
host_key_checking = False
retry_files_enabled = False
roles_path = roles

[privilege_escalation]
become = True
become_method = sudo

```

### Step 4: Write the Idempotent Ansible Playbook & Hardening Role

Create `ansible/playbooks/site.yml` using `serial: "50%"` so rolling updates never take the entire fleet offline at once:

```
---
- name: Harden & Configure Webservers
  hosts: role_webserver
  serial: "50%"
  max_fail_percentage: 0
  roles:
    - webserver

```

Create `ansible/roles/webserver/tasks/main.yml`:

```
---
{% raw %}
- name: Update apt cache and apply security upgrades
  ansible.builtin.apt:
    update_cache: true
    upgrade: safe

- name: Install Nginx and UFW
  ansible.builtin.apt:
    name:
      - nginx
      - ufw
    state: present

- name: Deploy hardened Nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/sites-available/default
    mode: "0644"
    validate: "nginx -t -c %s"
  notify: Reload Nginx

- name: Ensure Nginx is enabled and running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true

```

Create `ansible/roles/webserver/handlers/main.yml`:

```
---
- name: Reload Nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded

```

### Step 5: Create the Orchestrating GitHub Actions Workflow

Create `.github/workflows/infra-and-config.yml` so Pull Requests run `terraform plan` + `ansible-lint`, while merges to `main` run `terraform apply` followed automatically by `ansible-playbook`:

```
name: Terraform + Ansible CI/CD (OIDC)

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}

env:
  AWS_REGION: eu-central-1
  TF_DIR: terraform
  ANSIBLE_DIR: ansible

jobs:
  terraform:
    name: Provision AWS Infrastructure
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_OIDC_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.10.3

      - name: Terraform Format, Init & Validate
        working-directory: ${{ env.TF_DIR }}
        run: |
          terraform fmt -check
          terraform init
          terraform validate

      - name: Terraform Plan (PR Preview)
        if: github.event_name == 'pull_request'
        working-directory: ${{ env.TF_DIR }}
        run: terraform plan -no-color

      - name: Terraform Apply (Main Branch)
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        working-directory: ${{ env.TF_DIR }}
        run: terraform apply -auto-approve

  ansible:
    name: Configure & Harden EC2 Fleet
    needs: terraform
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_OIDC_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Install Ansible & AWS Collection
        run: |
          python3 -m pip install --upgrade pip ansible boto3 botocore
          ansible-galaxy collection install amazon.aws

      - name: Write Temporary SSH Key & Run Playbook
        working-directory: ${{ env.ANSIBLE_DIR }}
        env:
          SSH_PRIVATE_KEY: ${{ secrets.EC2_SSH_PRIVATE_KEY }}
        run: |
          mkdir -p ~/.ssh
          echo "$SSH_PRIVATE_KEY" > ~/.ssh/deploy_key.pem
          chmod 600 ~/.ssh/deploy_key.pem
          ansible-playbook playbooks/site.yml --private-key ~/.ssh/deploy_key.pem
          rm -f ~/.ssh/deploy_key.pem

```

> **Production Enhancement — Zero SSH Ports:** In production AWS environments, replace SSH (`port 22`) entirely by using the `community.aws.aws_ssm` Ansible connection plugin over **AWS Systems Manager (SSM) Session Manager**, allowing you to remove inbound port `22` from your Security Group completely.
> {: .prompt-warning }

## 3. Verifying Your Automation (Portfolio Demo Proof)

1. **Dynamic Inventory Check:** Run `ansible-inventory -i ansible/inventory/aws_ec2.yml --graph` locally to verify Ansible automatically discovers both `portfolio-web-1` and `portfolio-web-2` by tag.

2. **Idempotency Proof:** Re-run the `ansible-playbook` step a second time with zero changes and capture the summary showing `changed=0` across all tasks.

3. **Drift Detection Proof:** Manually add an unauthorized ingress rule in the AWS Console, then run `terraform plan -detailed-exitcode` and confirm it returns exit code `2` (drift detected).

## 4. Common Troubleshooting Issues

* **Ansible finds 0 hosts (`[WARNING]: Could not match supplied host pattern`):** Verify that `boto3` and `botocore` are installed, the region in `aws_ec2.yml` matches `terraform/main.tf`, and the IAM role has `ec2:DescribeInstances` permission.

* **Connection timed out immediately after `terraform apply`:** Newly created EC2 instances need 20–40 seconds before `sshd` becomes reachable. Add a `wait_for_connection` pre-task in `site.yml` to wait cleanly before applying packages.

* **Clean Teardown:** Destroy all provisioned EC2 instances and security groups when finished:

  ```
  cd terraform && terraform destroy -auto-approve
  
  ```

> **Next in the Series:** **Project 5 Step-by-Step Guide: Full-Stack Observability with the LGTM Stack (Prometheus, Loki, Tempo, Grafana & OpenTelemetry)** — where we correlate metrics, logs, and distributed traces end-to-end.
> {: .prompt-tip }
{% endraw %}
