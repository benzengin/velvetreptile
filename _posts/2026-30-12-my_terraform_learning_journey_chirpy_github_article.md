---
title: "My Terraform Learning Journey: Infrastructure as Code (IaC) with AWS"
date: 2026-12-30 08:50:00 +0100
categories: [DevOps, Cloud Infrastructure]
tags: [terraform, aws, iac, ec2, s3, devops, automation]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: Foundations & Environment Setup](#section-1-foundations--environment-setup)
  - [1.1 Terraform Installation & AWS Configuration](#11-terraform-installation--aws-configuration)
    - [Example](#example)
  - [1.2 Understanding Terraform Providers & Resources](#12-understanding-terraform-providers--resources)
    - [Example](#example-1)
- [Section 2: Provisioning Compute & Network Security](#section-2-provisioning-compute--network-security)
  - [2.1 Creating & Managing EC2 Instances](#21-creating--managing-ec2-instances)
    - [Example](#example-2)
  - [2.2 Managing AWS Security Groups & Key Pairs](#22-managing-aws-security-groups--key-pairs)
    - [Example](#example-3)
- [Section 3: Making Configurations Dynamic & Reusable](#section-3-making-configurations-dynamic--reusable)
  - [3.1 Working with Variables, `.tfvars` Files & Outputs](#31-working-with-variables-tfvars-files--outputs)
    - [Example](#example-4)
  - [3.2 Using Lists, Maps & Built-in Functions](#32-using-lists-maps--built-in-functions)
    - [Example](#example-5)
- [Section 4: State Management & Team Collaboration](#section-4-state-management--team-collaboration)
  - [4.1 Understanding Terraform State Files](#41-understanding-terraform-state-files)
    - [Example](#example-6)
  - [4.2 Exploring S3 Backend for Remote State Management](#42-exploring-s3-backend-for-remote-state-management)
    - [Example](#example-7)
- [Section 5: Scaling Infrastructure with Modularity](#section-5-scaling-infrastructure-with-modularity)
  - [5.1 Working with Terraform Modules](#51-working-with-terraform-modules)
    - [Example](#example-8)
  - [5.2 Integrating Terraform into Broader DevOps Workflows](#52-integrating-terraform-into-broader-devops-workflows)
    - [Example](#example-9)

## Section 1: Foundations & Environment Setup

*Moving away from manual console clicks toward predictable, version-controlled cloud infrastructure.*

### 1.1 Terraform Installation & AWS Configuration

Clicking through the AWS Management Console works for a quick test, but it fails when you need to reproduce an environment cleanly. Terraform solves this by letting you define infrastructure in declarative HCL (HashiCorp Configuration Language) files.

Before provisioning resources, Terraform needs CLI access and authenticated AWS credentials scoped to an IAM user with least-privilege permissions.

- **Repeatable setup:** Replaces manual console clicks with auditable code.
- **Fast local iteration:** Verifies syntax and execution plans locally before touching AWS.
- **Secure authentication:** Reads credentials cleanly via AWS CLI profiles or environment variables.

#### Example

Prepare your local workstation to deploy resources to AWS safely:

1. **Install Terraform & AWS CLI:** Verify both binaries by running `terraform -version` and `aws --version`.
2. **Configure IAM Credentials:** Run `aws configure` and enter your IAM Access Key, Secret Key, default region (e.g., `eu-central-1`), and output format (`json`).
3. **Create Project Folder:** Initialize a clean directory with `mkdir terraform-aws-lab && cd terraform-aws-lab`.
4. **Verify Access:** Run `aws sts get-caller-identity` to confirm Terraform will authenticate as the intended IAM identity.

### 1.2 Understanding Terraform Providers & Resources

Terraform itself does not know how to talk to AWS, Azure, or GitHub. **Providers** act as the plugins that translate your HCL configuration into real cloud API calls.

Inside a provider block, you declare **resources**—the actual infrastructure objects (like servers, networks, or buckets) that Terraform creates, updates, and destroys.

- **Declarative control:** You describe the desired end state, and Terraform calculates the API steps required.
- **Version pinning:** Locks provider versions so builds do not break unexpectedly when vendors release updates.
- **Unified workflow:** Learn one syntax (`init`, `plan`, `apply`) to manage multiple cloud platforms.

#### Example

Bootstrap a minimal `providers.tf` file targeting AWS:

1. **Declare Required Provider:** Add a `terraform { required_providers { aws = { source = "hashicorp/aws", version = "~> 5.0" } } }` block.
2. **Configure Region:** Add `provider "aws" { region = "eu-central-1" }`.
3. **Initialize Workspace:** Run `terraform init` to download the AWS provider plugin into `.terraform/`.
4. **Preview Changes:** Run `terraform plan` to confirm Terraform initializes cleanly with zero syntax errors.

## Section 2: Provisioning Compute & Network Security

*Launching virtual servers on AWS and locking down network access as code.*

### 2.1 Creating & Managing EC2 Instances

Amazon EC2 provides resizable virtual servers in the cloud. Managing EC2 instances with Terraform ensures every server shares the exact same AMI, instance type, and tags.

When you later change an instance attribute—such as upgrading from `t3.micro` to `t3.small`—Terraform shows you whether the update happens in-place or requires replacing the server.

- **Eliminates configuration drift:** Prevents forgotten test instances and mismatched server sizes.
- **Clear lifecycle preview:** `terraform plan` highlights destructive replacements before they happen.
- **Easy teardown:** A single `terraform destroy` cleans up lab resources so you stop paying for idle compute.

#### Example

Launch a tagged Ubuntu web server on EC2:

1. **Define Resource:** Create `main.tf` with an `aws_instance "web"` block specifying `ami`, `instance_type = "t3.micro"`, and `tags = { Name = "devops-lab-web" }`.
2. **Plan Deployment:** Run `terraform plan` and inspect the `+ create` action preview.
3. **Apply Infrastructure:** Run `terraform apply` and type `yes` to provision the server in AWS.
4. **Verify in Cloud:** Confirm the running instance and tag appear in the EC2 Console or via `aws ec2 describe-instances`.

### 2.2 Managing AWS Security Groups & Key Pairs

A newly launched EC2 instance is unreachable—or dangerously exposed—without proper firewall rules and SSH authentication.

Defining **Security Groups** and **Key Pairs** in Terraform guarantees that ports and SSH keys are versioned alongside your compute resources.

- **Defense in depth:** Explicitly restricts inbound ports (e.g., SSH port `22`, HTTP port `80`) instead of leaving everything open.
- **Automated dependency graph:** Terraform creates the security group *before* attaching it to the EC2 instance.
- **Repeatable access:** Removes the manual step of downloading and sharing `.pem` files across consoles.

#### Example

Attach a restricted firewall and SSH key pair to your EC2 instance:

1. **Create Key Pair Resource:** Add `aws_key_pair "deployer"` pointing to your local public key with `public_key = file("~/.ssh/id_ed25519.pub")`.
2. **Define Security Group:** Add `aws_security_group "web_sg"` allowing inbound TCP port `80` from `0.0.0.0/0` and port `22` strictly from your own IP (`/32`).
3. **Attach to EC2:** Reference `key_name = aws_key_pair.deployer.key_name` and `vpc_security_group_ids = [aws_security_group.web_sg.id]` inside `aws_instance "web"`.
4. **Apply & Test:** Run `terraform apply` and verify you can SSH into the instance using its assigned public IP.

## Section 3: Making Configurations Dynamic & Reusable

*Replacing hardcoded values with flexible variables, structured collections, and clean outputs.*

### 3.1 Working with Variables, `.tfvars` Files & Outputs

Hardcoding AMIs, regions, or instance sizes forces you to edit `.tf` files every time you deploy a new environment.

Input **variables** parameterize your code, **`.tfvars` files** hold environment-specific values (`dev.tfvars`, `prod.tfvars`), and **outputs** print key results like public IPs once provisioning finishes.

- **DRY configurations:** Reuse the same codebase across dev, staging, and production.
- **Cleaner handoffs:** Outputs expose IPs, ARNs, and DNS names directly in the terminal or to CI/CD pipelines.
- **Built-in validation:** Variable types and validation blocks catch bad inputs before `apply` runs.

#### Example

Separate environment settings from your core EC2 definition:

1. **Declare Variables:** Create `variables.tf` defining `instance_type` (default `"t3.micro"`) and `environment` (`type = string`).
2. **Create Environment File:** Add `prod.tfvars` containing `instance_type = "t3.small"` and `environment = "production"`.
3. **Expose Public IP:** Add `output "web_public_ip" { value = aws_instance.web.public_ip }` in `outputs.tf`.
4. **Deploy with Override:** Run `terraform apply -var-file="prod.tfvars"` and copy the printed public IP from the terminal output.

### 3.2 Using Lists, Maps & Built-in Functions

Real cloud environments rarely contain just one server or one port. Terraform supports collection types (`list`, `map`) and built-in functions (`merge`, `lookup`, `cidrsubnet`) to generate resources dynamically without copy-pasting blocks.

- **Compact code:** Replaces dozens of repetitive blocks with concise loops like `for_each`.
- **Consistent tagging:** Uses `merge()` to combine global tags with resource-specific metadata automatically.
- **Fewer typos:** Centralizes allowed ports and region-to-AMI mappings in one place.

#### Example

Dynamically assign common tags and open multiple firewall ports:

1. **Define Map & List Variables:** Create `common_tags` as a `map(string)` (`{ Project = "IaC-Lab", ManagedBy = "Terraform" }`) and `allowed_ports` as a `list(number)` (`[80, 443]`).
2. **Generate Ingress Rules:** Use a `dynamic "ingress"` block inside `aws_security_group` iterating over `var.allowed_ports`.
3. **Merge Tags:** Set `tags = merge(var.common_tags, { Name = "${var.environment}-web" })` on your EC2 instance.
4. **Inspect Plan:** Run `terraform plan` to confirm both ports and merged tags are generated cleanly.

## Section 4: State Management & Team Collaboration

*Understanding how Terraform tracks real-world infrastructure and moving state safely into the cloud.*

### 4.1 Understanding Terraform State Files

The `terraform.tfstate` file is Terraform's single source of truth. It maps every resource block in your HCL code to its real AWS resource ID.

When you run `terraform plan`, Terraform refreshes this state against AWS to detect drift and decide what needs to be created, modified, or destroyed.

- **Accurate tracking:** Prevents duplicate resource creation on subsequent runs.
- **Drift detection:** Flags manual console edits made outside Terraform.
- **Security awareness:** State files can contain sensitive values, so they must never be committed to Git.

#### Example

Inspect how Terraform tracks a live EC2 resource:

1. **Protect State in Git:** Add `*.tfstate` and `*.tfstate.backup` to `.gitignore` immediately.
2. **List Managed Resources:** Run `terraform state list` to see every tracked resource address.
3. **Inspect Resource Metadata:** Run `terraform state show aws_instance.web` to view the AWS instance ID, ARN, and IP stored in state.
4. **Check Drift:** Run `terraform plan -refresh-only` to verify your local state matches AWS reality.

### 4.2 Exploring S3 Backend for Remote State Management

Keeping `terraform.tfstate` on your local laptop breaks down the moment a teammate—or a CI/CD runner—needs to deploy the same infrastructure.

Configuring an **Amazon S3 remote backend** stores state centrally with encryption and versioning, allowing teams to collaborate safely without overwriting each other's changes.

- **Shared source of truth:** Every engineer and pipeline reads the exact same state file.
- **Rollback safety:** S3 versioning preserves previous state snapshots if a run goes wrong.
- **Encrypted at rest:** Protects sensitive infrastructure metadata using AWS KMS or SSE-S3.

#### Example

Migrate your local state file into an encrypted S3 bucket:

1. **Create State Bucket:** Provision a private S3 bucket with versioning and server-side encryption enabled.
2. **Configure Backend Block:** Add `backend "s3" { bucket = "my-tf-state-bucket", key = "dev/terraform.tfstate", region = "eu-central-1", encrypt = true }` inside your `terraform {}` block.
3. **Migrate State:** Run `terraform init` and answer `yes` when prompted to copy your existing local state to S3.
4. **Verify Remote File:** Confirm `dev/terraform.tfstate` appears inside your S3 bucket and remove any stale local copy.

## Section 5: Scaling Infrastructure with Modularity

*Packaging proven patterns into reusable modules and connecting Terraform to real DevOps pipelines.*

### 5.1 Working with Terraform Modules

As projects grow, putting every resource in a single root folder becomes unmanageable. **Modules** bundle related resources—such as an EC2 instance, its security group, and its tags—into a reusable building block with clear inputs and outputs.

- **Standardized best practices:** Encodes security defaults once and reuses them everywhere.
- **Cleaner architecture:** Separates high-level environment composition from low-level resource details.
- **Faster delivery:** Spin up a new web stack by passing 3 variables instead of writing 100 lines of HCL.

#### Example

Refactor your EC2 setup into a local reusable module:

1. **Create Module Folder:** Make `modules/ec2-web/` containing `main.tf`, `variables.tf`, and `outputs.tf`.
2. **Move Resources:** Place the `aws_instance` and `aws_security_group` blocks inside `modules/ec2-web/main.tf`.
3. **Call the Module:** In your root `main.tf`, add `module "web_server" { source = "./modules/ec2-web", instance_type = var.instance_type, environment = var.environment }`.
4. **Re-initialize & Apply:** Run `terraform init` (so Terraform registers the local module) followed by `terraform plan`.

### 5.2 Integrating Terraform into Broader DevOps Workflows

Terraform shines brightest when automated inside CI/CD pipelines (such as GitHub Actions) alongside tools like Ansible, Docker, or Kubernetes.

Automating `terraform fmt`, `validate`, and `plan` on every pull request catches errors early and turns infrastructure changes into peer-reviewed Git workflows.

- **Automated governance:** Every infrastructure change passes through code review before deployment.
- **Zero manual runs:** Eliminates human error from running `terraform apply` on a laptop.
- **End-to-end automation:** Passes Terraform outputs (like server IPs) directly to configuration tools or deployment scripts.

#### Example

Outline a pull-request workflow for automated Terraform checks:

1. **Format & Validate:** Trigger `terraform fmt -check` and `terraform validate` on every push to a feature branch.
2. **Run Plan in PR:** Execute `terraform plan -no-color` in GitHub Actions and post the diff as a pull request comment for peer review.
3. **Merge to Apply:** Once approved and merged into `main`, run `terraform apply -auto-approve` using short-lived AWS OIDC credentials.
4. **Trigger Next Stage:** Export the output IPs to Ansible or a smoke-test script to verify the running application.
{% endraw %}
