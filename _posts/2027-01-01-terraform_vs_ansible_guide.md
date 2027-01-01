---
title: "Terraform vs Ansible: One Builds It, The Other Configures It"
date: 2027-01-01 07:15:00 +0100
categories: [DevOps, Automation]
tags: [terraform, ansible, iac, configuration-management, devops, automation]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: Understanding the Core Difference](#section-1-understanding-the-core-difference)
  - [1.1 Why They Are Complements, Not Competitors](#11-why-they-are-complements-not-competitors)
    - [Example](#example)
- [Section 2: Terraform — Provisioning Infrastructure](#section-2-terraform--provisioning-infrastructure)
  - [2.1 Declarative HCL, Plans & State Files](#21-declarative-hcl-plans--state-files)
    - [Example](#example-1)
- [Section 3: Ansible — Configuring Servers](#section-3-ansible--configuring-servers)
  - [3.1 Agentless Playbooks & Idempotent Tasks](#31-agentless-playbooks--idempotent-tasks)
    - [Example](#example-2)
- [Section 4: Using Terraform and Ansible Together](#section-4-using-terraform-and-ansible-together)
  - [4.1 Where to Draw the Line in Your Stack](#41-where-to-draw-the-line-in-your-stack)
    - [Example](#example-3)

## Section 1: Understanding the Core Difference

*Knowing which problem each tool solves so your automation stays clean, predictable, and easy to maintain.*

### 1.1 Why They Are Complements, Not Competitors

A common DevOps mistake is trying to force one tool to do everything—running bash scripts inside Terraform to install packages, or writing massive Ansible playbooks to build cloud VPCs.

In reality, **Terraform** and **Ansible** solve two distinct problems: Terraform builds the underlying cloud infrastructure, while Ansible configures the software and services running inside those servers.

- **Clear separation of concerns:** Keeps infrastructure lifecycle separate from OS and application configuration.
- **Better tooling fit:** Uses Terraform's state graph for cloud resources and Ansible's sequential tasks for server setup.
- **Easier debugging:** Quickly isolates whether a failure happened during cloud provisioning or app configuration.

#### Example

Split a new web server deployment cleanly between both tools:

1. **Provision with Terraform:** Create the AWS VPC, subnets, Security Group, and an empty Ubuntu EC2 instance.
2. **Export Connection Info:** Output the newly created EC2 public IP address from Terraform.
3. **Configure with Ansible:** Connect over SSH to install Nginx, copy your app config, and start the service.
4. **Maintain Independently:** Update your app configuration later with Ansible without recreating the EC2 instance in Terraform.

## Section 2: Terraform — Provisioning Infrastructure

*Declaring your desired cloud architecture in HCL and tracking every resource with a state file.*

### 2.1 Declarative HCL, Plans & State Files

Terraform uses **declarative** HashiCorp Configuration Language (HCL). Instead of writing step-by-step instructions, you describe the end state you want—VPCs, servers, databases—and Terraform calculates the exact API calls needed.

It tracks every managed resource in a **state file** (`terraform.tfstate`), so it always knows what to create, update, or destroy.

- **Safe previews:** `terraform plan` shows every proposed change before touching live cloud resources.
- **Drift awareness:** State tracking highlights manual console changes and keeps environments aligned.
- **Clean teardown:** Destroys entire lab or staging environments reliably with one command.

#### Example

Provision a cloud network and server tier with Terraform:

1. **Write HCL:** Define an `aws_vpc` and `aws_instance` inside `main.tf`.
2. **Initialize:** Run `terraform init` to download the required cloud provider plugin.
3. **Preview Changes:** Run `terraform plan` and verify Terraform plans to create both the network and server.
4. **Apply & Track:** Run `terraform apply` to build the infrastructure and record the resulting resource IDs in the state file.

## Section 3: Ansible — Configuring Servers

*Automating package installation, app configuration, and service restarts safely over SSH.*

### 3.1 Agentless Playbooks & Idempotent Tasks

Once servers exist, **Ansible** handles what runs on them. You write YAML **playbooks** that execute tasks in order over standard SSH—with **no agent** required on target machines.

Ansible tasks are designed to be **idempotent**: running the same playbook once or ten times leaves the server in the exact same desired state without breaking anything.

- **Zero agent overhead:** Works out of the box on fresh Linux servers over SSH.
- **Safe re-runs:** Only applies changes when a server drifts from the desired playbook state.
- **Readable automation:** YAML tasks read like clear documentation of your server setup.

#### Example

Configure Nginx on a freshly provisioned EC2 server using an Ansible playbook:

1. **Define Inventory:** Add the server IP address to `inventory.ini` under a `[web]` group.
2. **Write Playbook:** Create `site.yml` with three tasks: install `nginx`, copy `nginx.conf` to `/etc/nginx/`, and ensure the `nginx` service is `started` and `enabled`.
3. **Run Playbook:** Execute `ansible-playbook -i inventory.ini site.yml`.
4. **Verify Idempotency:** Run the exact same command a second time and confirm every task reports `ok` instead of `changed`.

## Section 4: Using Terraform and Ansible Together

*Combining both tools into a seamless end-to-end infrastructure and configuration pipeline.*

### 4.1 Where to Draw the Line in Your Stack

The golden rule is simple: **Terraform builds it; Ansible configures it.** Draw the boundary right at the moment your compute instance boots with SSH connectivity.

Whenever you need to manage immutable cloud primitives (VPCs, RDS databases, load balancers, IAM), reach for Terraform. Whenever you need to manage files, packages, users, or systemd services inside a running host, reach for Ansible.

- **Best of both worlds:** Leverages state management for cloud APIs and idempotent SSH orchestration for OS setup.
- **Cleaner team handoffs:** Platform engineers maintain Terraform modules while app teams tweak Ansible playbooks.
- **Scalable CI/CD:** Pipelines run `terraform apply` first, then pass outputs straight into `ansible-playbook`.

#### Example

Chain Terraform and Ansible together in a single automated workflow:

1. **Run Terraform:** Execute `terraform apply -auto-approve` to create the VPC, security group, and EC2 instance.
2. **Generate Inventory:** Use Terraform's `output` (or `local_file` resource) to write the new EC2 IP directly into `inventory.ini`.
3. **Trigger Ansible:** Run `ansible-playbook -i inventory.ini site.yml` immediately after SSH becomes reachable.
4. **Verify Live App:** Run a quick `curl http://<ec2-public-ip>` check to confirm the provisioned server is configured and serving traffic.
{% endraw %}
