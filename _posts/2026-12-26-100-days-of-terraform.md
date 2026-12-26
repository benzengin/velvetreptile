---
title: "100 Days of Terraform: From Project Structure to Enterprise Infrastructure"
date: 2026-12-26 07:30:00 +0100
categories: [DevOps, Infrastructure as Code]
tags: [terraform, iac, devops, aws, azure, cloud, automation, terraform-modules]
description: "A practical 100-day Terraform learning journey covering project structure, modules, state management, cloud provisioning, automation, security, and enterprise infrastructure."
---

# 100 Days of Terraform: From Project Structure to Enterprise Infrastructure 🚀

Terraform is more than a tool for creating cloud resources. It is a way to design, manage, automate, and evolve infrastructure through code.

Understanding the structure of a Terraform project is one of the first steps toward becoming proficient with Infrastructure as Code (IaC).

A well-organized Terraform project makes infrastructure easier to understand, reuse, maintain, test, and scale. A poorly structured project can quickly become difficult to manage, especially when multiple environments, teams, and cloud platforms are involved.

This handbook provides a practical 100-day learning journey, starting with Terraform fundamentals and progressing toward enterprise-grade infrastructure automation.

By the end of this journey, you will understand:

- How Terraform works internally.
- What each Terraform configuration file does.
- How providers interact with cloud platforms.
- How Terraform plans and applies infrastructure changes.
- How state files track real infrastructure.
- How to build reusable Terraform modules.
- How to manage development, staging, and production environments.
- How to secure Terraform configurations and state.
- How to integrate Terraform with GitLab CI/CD.
- How to design scalable infrastructure repositories.

The goal is not simply to memorize Terraform commands. It is to understand why infrastructure is designed in a particular way, how Terraform manages it, and how to solve real-world infrastructure problems.

---

## Table of Contents

- [1. Understanding Infrastructure as Code](#1-understanding-infrastructure-as-code)
  - [1.1 What Is Infrastructure as Code?](#11-what-is-infrastructure-as-code)
  - [1.2 Why Terraform?](#12-why-terraform)
  - [1.3 Declarative Infrastructure Management](#13-declarative-infrastructure-management)
- [2. Terraform Architecture and Workflow](#2-terraform-architecture-and-workflow)
  - [2.1 How Terraform Works](#21-how-terraform-works)
  - [2.2 Terraform Providers](#22-terraform-providers)
  - [2.3 The Terraform Execution Lifecycle](#23-the-terraform-execution-lifecycle)
- [3. Anatomy of a Terraform Project](#3-anatomy-of-a-terraform-project)
  - [3.1 Understanding the Core Terraform Files](#31-understanding-the-core-terraform-files)
  - [3.2 Variables, Outputs, and Locals](#32-variables-outputs-and-locals)
  - [3.3 Terraform State and Lock Files](#33-terraform-state-and-lock-files)
- [4. Terraform Language Fundamentals](#4-terraform-language-fundamentals)
  - [4.1 Resources and Data Sources](#41-resources-and-data-sources)
  - [4.2 Expressions, Functions, and Conditions](#42-expressions-functions-and-conditions)
  - [4.3 Loops and Dynamic Blocks](#43-loops-and-dynamic-blocks)
- [5. Terraform Providers and Cloud Infrastructure](#5-terraform-providers-and-cloud-infrastructure)
  - [5.1 Configuring Cloud Providers](#51-configuring-cloud-providers)
  - [5.2 Provider Versions and Requirements](#52-provider-versions-and-requirements)
  - [5.3 Provisioning Your First Cloud Resources](#53-provisioning-your-first-cloud-resources)
- [6. Terraform Modules](#6-terraform-modules)
  - [6.1 Understanding Module Architecture](#61-understanding-module-architecture)
  - [6.2 Building Reusable Modules](#62-building-reusable-modules)
  - [6.3 Module Composition and Versioning](#63-module-composition-and-versioning)
- [7. Terraform State Management](#7-terraform-state-management)
  - [7.1 Understanding Terraform State](#71-understanding-terraform-state)
  - [7.2 Remote State and State Locking](#72-remote-state-and-state-locking)
  - [7.3 State Operations and Recovery](#73-state-operations-and-recovery)
- [8. Multi-Environment Infrastructure](#8-multi-environment-infrastructure)
  - [8.1 Designing Environment Structures](#81-designing-environment-structures)
  - [8.2 Managing Environment-Specific Configuration](#82-managing-environment-specific-configuration)
  - [8.3 Reusing Infrastructure Across Environments](#83-reusing-infrastructure-across-environments)
- [9. Terraform Security and Governance](#9-terraform-security-and-governance)
  - [9.1 Secrets and Sensitive Data](#91-secrets-and-sensitive-data)
  - [9.2 IAM and Least Privilege](#92-iam-and-least-privilege)
  - [9.3 Policy as Code and Compliance](#93-policy-as-code-and-compliance)
- [10. Terraform Automation and CI/CD](#10-terraform-automation-and-cicd)
  - [10.1 Terraform with Git](#101-terraform-with-git)
  - [10.2 Building Terraform Pipelines](#102-building-terraform-pipelines)
  - [10.3 Automated Validation and Deployment](#103-automated-validation-and-deployment)
- [11. Advanced Terraform Techniques](#11-advanced-terraform-techniques)
  - [11.1 Workspaces and Alternative Environment Strategies](#111-workspaces-and-alternative-environment-strategies)
  - [11.2 Importing and Refactoring Infrastructure](#112-importing-and-refactoring-infrastructure)
  - [11.3 Testing and Troubleshooting](#113-testing-and-troubleshooting)
- [12. Enterprise Terraform Architecture](#12-enterprise-terraform-architecture)
  - [12.1 Designing Enterprise Repository Structures](#121-designing-enterprise-repository-structures)
  - [12.2 Collaboration and Infrastructure Governance](#122-collaboration-and-infrastructure-governance)
  - [12.3 Scaling Terraform Across Teams](#123-scaling-terraform-across-teams)
- [13. 100-Day Terraform Learning Roadmap](#13-100-day-terraform-learning-roadmap)
- [14. Ten Real-World Terraform Projects](#14-ten-real-world-terraform-projects)
- [15. Terraform Troubleshooting Handbook](#15-terraform-troubleshooting-handbook)
- [16. 100 Terraform Questions and Answers](#16-100-terraform-questions-and-answers)
- [17. Final Knowledge Assessment](#17-final-knowledge-assessment)
- [18. Conclusion](#18-conclusion)

---

## 1. Understanding Infrastructure as Code

### 1.1 What Is Infrastructure as Code?

Infrastructure as Code is the practice of defining infrastructure through configuration files instead of creating and maintaining resources manually.

Traditionally, an engineer might log into a cloud portal, create a virtual network, configure subnets, deploy virtual machines, and assign permissions.

With IaC, these instructions are written as code and executed through automation tools.

Terraform allows engineers to describe the desired infrastructure and then calculates the actions required to create or modify it.

**Why this matters:**

- Infrastructure becomes repeatable and predictable.
- Configuration changes can be reviewed through Git.
- Environments can be recreated consistently.
- Manual configuration errors are reduced.
- Infrastructure changes become part of the software delivery lifecycle.

#### Example: Creating infrastructure through code

Imagine a development team needs a virtual network and two virtual machines in Azure.

Instead of creating everything manually:

1. Create a Terraform project.
2. Configure the Azure provider.
3. Define the resource group.
4. Define the virtual network.
5. Define the virtual machines.
6. Run `terraform plan`.
7. Review the proposed changes.
8. Run `terraform apply`.
9. Verify the deployed resources in Azure.

The result is infrastructure that can be reviewed, repeated, and maintained through code.

### 1.2 Why Terraform?

Terraform is an Infrastructure as Code tool developed by HashiCorp. It allows engineers to manage infrastructure through declarative configuration.

It supports many infrastructure providers, including AWS, Microsoft Azure, Google Cloud, Kubernetes, and numerous third-party platforms.

Terraform is particularly useful when infrastructure spans multiple services or environments.

**Important benefits:**

- Multi-cloud and multi-provider support.
- Declarative configuration using HCL.
- Dependency management between resources.
- Infrastructure state tracking.
- Reusable module architecture.
- Integration with CI/CD platforms.

#### Example: Managing infrastructure across providers

A company uses AWS for application hosting and Azure for identity-related services.

An engineer can define both providers in Terraform:

1. Configure the AWS provider.
2. Configure the AzureRM provider.
3. Define the required resources for each platform.
4. Connect resources through appropriate configuration.
5. Review the execution plan.
6. Apply the configuration.

Terraform coordinates the infrastructure operations through the respective providers.

Remember that multi-provider support does not automatically make different cloud services identical. Each provider has its own resource types, capabilities, and limitations.

### 1.3 Declarative Infrastructure Management

Terraform uses a declarative approach.

Instead of specifying every individual operation, you describe the infrastructure you want Terraform to manage.

For example, you define that three virtual machines should exist. Terraform compares that desired configuration with its state and the actual infrastructure information available through the provider.

It then proposes the required changes.

**Key concepts:**

- Desired state: What your configuration describes.
- Actual infrastructure: What exists in the cloud platform.
- Terraform state: Terraform's record of managed resources.
- Execution plan: The proposed infrastructure changes.

#### Example: Increasing virtual machine capacity

A development environment currently contains two virtual machines.

The team needs three.

Workflow:

1. Open the Terraform configuration.
2. Change the virtual machine count from two to three.
3. Execute `terraform plan`.
4. Review the additional resource Terraform proposes.
5. Apply the change.
6. Verify that the third virtual machine exists.

You describe the desired result. Terraform calculates the required operation.

---

## 2. Terraform Architecture and Workflow

### 2.1 How Terraform Works

Terraform follows a workflow that translates configuration files into infrastructure operations.

At a high level, Terraform reads configuration, loads providers and modules, evaluates dependencies, compares configuration with state, and produces an execution plan.

The provider then communicates with the relevant infrastructure platform.

**Core components:**

- Terraform CLI: Executes Terraform commands.
- Configuration files: Describe desired infrastructure.
- Providers: Communicate with external platforms.
- State: Records Terraform-managed resource information.
- Dependency graph: Determines resource operation order.
- Backend: Stores Terraform state.

#### Example: Understanding a Terraform execution

You need to create an AWS S3 bucket.

1. Write the provider configuration.
2. Define the S3 bucket resource.
3. Run `terraform init` to initialize the project.
4. Run `terraform validate` to check configuration validity.
5. Run `terraform plan` to preview changes.
6. Run `terraform apply` to create the bucket.
7. Terraform communicates with AWS through the AWS provider.

The provider translates Terraform operations into API requests understood by AWS.

### 2.2 Terraform Providers

Providers are plugins that allow Terraform to communicate with external systems.

A provider defines the resource types and data sources available for a particular platform.

For example:

- AWS provider: Manages AWS infrastructure.
- AzureRM provider: Manages Azure resources.
- Google provider: Manages Google Cloud resources.
- Kubernetes provider: Manages Kubernetes objects.

Providers are not the infrastructure itself. They are the integration layer between Terraform and the platform.

**Important considerations:**

- Configure authentication securely.
- Define acceptable provider versions.
- Understand provider-specific resource behavior.
- Avoid unnecessary provider upgrades in production.

#### Example: Configuring the AWS provider

1. Install the Terraform CLI.
2. Configure AWS credentials using an appropriate authentication mechanism.
3. Create a Terraform configuration file.
4. Declare the AWS provider.
5. Define the AWS region.
6. Execute `terraform init`.
7. Confirm that the provider plugin is installed.

Example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "eu-central-1"
}
```

The version constraint is illustrative. Select a provider version that is compatible with your project and validate it before adopting it in production.

### 2.3 The Terraform Execution Lifecycle

Terraform provides a consistent command workflow.

Understanding the lifecycle is essential because each command serves a different purpose.

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the working directory |
| `terraform fmt` | Formats configuration files |
| `terraform validate` | Checks configuration validity |
| `terraform plan` | Previews proposed changes |
| `terraform apply` | Applies infrastructure changes |
| `terraform destroy` | Destroys managed resources |

#### Example: Deploying your first Terraform resource

1. Create a project directory.
2. Add a provider configuration.
3. Define a simple cloud resource.
4. Execute `terraform init`.
5. Run `terraform fmt`.
6. Run `terraform validate`.
7. Execute `terraform plan`.
8. Review the planned operations.
9. Execute `terraform apply`.
10. Verify the resource.

Never treat `terraform apply` as a command to execute blindly. Reviewing the plan is an important operational control.

---

## 3. Anatomy of a Terraform Project

### 3.1 Understanding the Core Terraform Files

A Terraform project is typically composed of multiple configuration files.

Terraform automatically loads applicable `.tf` files from the current working directory. The filenames are primarily an organizational choice; Terraform evaluates the configuration as a whole.

A common project structure looks like this:

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
├── versions.tf
├── terraform.tfvars
├── backend.tf
├── .gitignore
│
├── modules/
│   ├── network/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── compute/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
└── environments/
    ├── dev/
    ├── staging/
    └── prod/
```

The exact structure depends on project complexity and organizational requirements.

**Important files:**

- `main.tf`: Usually contains primary resource and module declarations.
- `variables.tf`: Declares input variables.
- `outputs.tf`: Defines values exposed after execution.
- `provider.tf`: Configures provider instances.
- `versions.tf`: Defines Terraform and provider version constraints.
- `terraform.tfvars`: Supplies variable values.
- `backend.tf`: Configures the state backend.
- `terraform.lock.hcl`: Records selected provider versions and checksums.
- `terraform.tfstate`: Stores Terraform state when using the local backend.

Not every project needs every file. Small projects may combine configuration into fewer files.

#### Example: Building your first organized Terraform project

Create a project directory:

```bash
mkdir terraform-project
cd terraform-project

touch main.tf
touch variables.tf
touch outputs.tf
touch provider.tf
touch versions.tf
```

Add a Terraform version requirement:

```hcl
# versions.tf

terraform {
  required_version = ">= 1.6.0"
}
```

Add a variable:

```hcl
# variables.tf

variable "project_name" {
  description = "Name of the project"
  type        = string
  default     = "devops-lab"
}
```

Add an output:

```hcl
# outputs.tf

output "project_name" {
  description = "Configured project name"
  value       = var.project_name
}
```

Run:

```bash
terraform init
terraform validate
terraform plan
```

You now have a small but organized Terraform project.

### 3.2 Variables, Outputs, and Locals

Terraform variables allow configuration to be reused without hardcoding every value.

Outputs expose selected information from the configuration.

Locals provide convenient names for expressions that are reused inside a module.

**How they differ:**

- Variables: Receive values from outside the module.
- Outputs: Expose selected values to users or calling modules.
- Locals: Simplify and organize internal expressions.

#### Example: Making a project configurable

Define variables:

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
}

variable "instance_type" {
  description = "Compute instance type"
  type        = string
  default     = "t3.micro"
}
```

Define locals:

```hcl
locals {
  project_name = "web-platform"
  common_tags = {
    Project     = local.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

Define an output:

```hcl
output "environment_name" {
  value = var.environment
}
```

Provide values through a variable file:

```hcl
environment   = "dev"
instance_type = "t3.micro"
```

Run:

```bash
terraform plan -var-file="terraform.tfvars"
```

The same configuration can now be reused with different environment values.

### 3.3 Terraform State and Lock Files

Two important files are often misunderstood by Terraform beginners.

**Terraform state** records Terraform's understanding of the infrastructure it manages.

**The dependency lock file**, `terraform.lock.hcl`, records the selected provider versions and checksums.

They serve different purposes.

The state file can contain sensitive information and must be protected. The lock file should normally be committed to Git so team members use consistent provider selections.

#### Example: Understanding local Terraform state

1. Create a simple Terraform resource.
2. Run `terraform init`.
3. Run `terraform plan`.
4. Apply the configuration.
5. Inspect the generated `terraform.tfstate` file.
6. Observe how Terraform records managed resources.
7. Inspect `terraform.lock.hcl` to understand provider version selection.

Important practices:

- Do not manually edit state files.
- Do not commit sensitive state files to public repositories.
- Use remote state for collaborative environments.
- Protect state through access controls and encryption.
- Commit the provider lock file.

---

## 4. Terraform Language Fundamentals

### 4.1 Resources and Data Sources

Resources define infrastructure that Terraform creates or manages.

Data sources retrieve information about existing infrastructure without necessarily managing its lifecycle.

For example, Terraform can create a virtual network or retrieve the identifier of an existing network.

**Use resources when:**

- You need Terraform to manage infrastructure lifecycle.
- You want to create or modify a resource.
- You need a resource represented in Terraform state.

**Use data sources when:**

- You need information about existing infrastructure.
- Another team manages the resource.
- You need to reference existing networks, images, or identities.

#### Example: Using an existing AWS VPC

```hcl
data "aws_vpc" "default" {
  default = true
}

output "vpc_id" {
  value = data.aws_vpc.default.id
}
```

Workflow:

1. Configure the AWS provider.
2. Declare the VPC data source.
3. Run `terraform init`.
4. Execute `terraform plan`.
5. Inspect the retrieved VPC information.
6. Reference `data.aws_vpc.default.id` in other resources.

Terraform reads the existing VPC rather than creating a new one.

### 4.2 Expressions, Functions, and Conditions

Terraform expressions help create dynamic configuration.

Functions can transform strings, manipulate collections, calculate values, and work with files.

Conditional expressions allow configuration to adapt to different requirements.

**Common functions:**

- `length()`: Returns the number of elements.
- `lower()`: Converts text to lowercase.
- `upper()`: Converts text to uppercase.
- `join()`: Combines strings.
- `lookup()`: Retrieves a value from a map.
- `file()`: Reads file content.
- `cidrsubnet()`: Calculates subnet addresses.

#### Example: Generating environment-specific names

```hcl
variable "environment" {
  type = string
}

locals {
  project_name = "platform"
  resource_name = lower(
    "${local.project_name}-${var.environment}"
  )
}

output "resource_name" {
  value = local.resource_name
}
```

Workflow:

1. Provide the environment name.
2. Terraform evaluates the local expression.
3. The function converts the result to lowercase.
4. The output exposes the generated name.

For a production environment, the resulting name becomes `platform-prod`.

### 4.3 Loops and Dynamic Blocks

Terraform supports `count` and `for_each` for managing multiple resource instances.

Use `count` when resources are largely identical and a numeric quantity is sufficient.

Use `for_each` when resources have meaningful identifiers or individual configuration values.

Dynamic blocks generate repeated nested configuration blocks.

#### Example: Creating multiple AWS S3 buckets

```hcl
variable "bucket_names" {
  type = set(string)

  default = [
    "devops-lab-logs-example",
    "devops-lab-backups-example"
  ]
}

resource "aws_s3_bucket" "storage" {
  for_each = var.bucket_names

  bucket = each.value
}
```

Workflow:

1. Define a collection of bucket names.
2. Use `for_each` to iterate over the collection.
3. Run `terraform plan`.
4. Review the proposed bucket resources.
5. Apply the configuration.
6. Verify both buckets in AWS.

Choose globally unique bucket names that comply with AWS naming requirements.

---

## 5. Terraform Providers and Cloud Infrastructure

### 5.1 Configuring Cloud Providers

Provider configuration defines how Terraform connects to an external platform.

For cloud providers, this includes details such as region, subscription, project, and authentication.

Credentials should normally be supplied through environment variables, workload identity, managed identities, or another approved authentication mechanism.

#### Example: Configuring Microsoft Azure

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

Workflow:

1. Install Terraform.
2. Install and configure the Azure CLI.
3. Authenticate using `az login` or an approved workload identity.
4. Create the provider configuration.
5. Run `terraform init`.
6. Verify that Terraform can access the subscription.

The Azure provider version shown is illustrative. Use a tested version compatible with your Terraform configuration.

### 5.2 Provider Versions and Requirements

Provider version constraints prevent unexpected upgrades from changing infrastructure behavior.

The dependency lock file records the selected provider versions.

**Best practices:**

- Define provider version constraints.
- Commit `terraform.lock.hcl`.
- Review provider release notes.
- Test upgrades in development first.
- Avoid unplanned production provider upgrades.

#### Example: Controlling provider versions

```hcl
terraform {
  required_version = ">= 1.6.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

Workflow:

1. Define supported Terraform versions.
2. Define provider constraints.
3. Run `terraform init`.
4. Review the generated lock file.
5. Commit the lock file.
6. Upgrade deliberately using `terraform init -upgrade`.
7. Test the updated configuration before production deployment.

### 5.3 Provisioning Your First Cloud Resources

Once providers are configured, you can start creating real infrastructure.

Start with resources that have limited dependencies and low operational risk.

For example:

- Resource groups.
- Object storage.
- Virtual networks.
- Subnets.
- Security groups.
- Virtual machines.

#### Example: Creating an Azure resource group

```hcl
resource "azurerm_resource_group" "main" {
  name     = "rg-terraform-dev"
  location = "Germany West Central"

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}

output "resource_group_id" {
  value = azurerm_resource_group.main.id
}
```

Workflow:

1. Configure the Azure provider.
2. Define the resource group.
3. Run `terraform fmt`.
4. Run `terraform validate`.
5. Run `terraform plan`.
6. Review the proposed resource.
7. Apply the configuration.
8. Verify the resource in Azure.
9. Destroy the lab resource when it is no longer needed.

---

## 6. Terraform Modules

### 6.1 Understanding Module Architecture

A Terraform module is a collection of Terraform configuration files managed together as a logical unit.

The root module is the directory where you execute Terraform commands.

Child modules are called by the root module or by other modules.

Modules help engineers avoid repeating infrastructure configuration.

A typical module structure:

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── compute/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

**Why modules matter:**

- Standardize infrastructure deployment.
- Reduce duplicated code.
- Separate infrastructure responsibilities.
- Make complex projects easier to understand.
- Allow teams to share tested infrastructure patterns.

#### Example: Creating a reusable network module

1. Create a `modules/network` directory.
2. Add `main.tf`.
3. Define the network resource.
4. Add `variables.tf`.
5. Define configurable network parameters.
6. Add `outputs.tf`.
7. Expose the network identifier.
8. Call the module from the root configuration.

The network module becomes a reusable building block.

### 6.2 Building Reusable Modules

A reusable module should have clearly defined inputs and outputs.

It should not depend on unnecessary hardcoded environment values.

A good module allows different teams to deploy infrastructure using consistent patterns.

#### Example: Reusable AWS security group module

Module structure:

```text
modules/security-group/
├── main.tf
├── variables.tf
└── outputs.tf
```

`variables.tf`:

```hcl
variable "name" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "allowed_ports" {
  type = set(number)
}
```

`main.tf`:

```hcl
resource "aws_security_group" "this" {
  name   = var.name
  vpc_id = var.vpc_id

  dynamic "ingress" {
    for_each = var.allowed_ports

    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/16"]
    }
  }
}
```

`outputs.tf`:

```hcl
output "security_group_id" {
  value = aws_security_group.this.id
}
```

Root module:

```hcl
module "application_security_group" {
  source = "./modules/security-group"

  name          = "application-sg"
  vpc_id        = "vpc-example"
  allowed_ports = [443, 8080]
}
```

Workflow:

1. Create the module directory.
2. Define input variables.
3. Implement the security group.
4. Expose the resource identifier.
5. Call the module from the root module.
6. Run validation and planning.
7. Review the network access rules carefully.
8. Deploy the module.

The CIDR range and ports are examples. Production security rules should be based on actual application communication requirements.

### 6.3 Module Composition and Versioning

Large infrastructure projects rarely rely on a single module.

Instead, they combine multiple modules into a larger architecture.

For example, an application platform might consist of:

- Network module.
- Security module.
- Compute module.
- Database module.
- Monitoring module.

Modules can be sourced from local paths, Git repositories, or registries.

#### Example: Composing a cloud application platform

```hcl
module "network" {
  source = "./modules/network"

  environment = var.environment
}

module "application" {
  source = "./modules/compute"

  subnet_id = module.network.application_subnet_id
}

module "database" {
  source = "./modules/database"

  subnet_id = module.network.database_subnet_id
}
```

Workflow:

1. Build and test the network module.
2. Build the compute module.
3. Build the database module.
4. Expose the necessary outputs.
5. Connect module outputs to other module inputs.
6. Run `terraform plan`.
7. Review the dependency graph.
8. Apply the complete infrastructure.

Version shared modules deliberately. Pin Git module references to a release tag or immutable commit when reproducibility matters.

---

## 7. Terraform State Management

### 7.1 Understanding Terraform State

Terraform state connects configuration with the infrastructure Terraform manages.

It records resource identifiers, attributes, and dependency information.

Terraform uses state to understand which resources belong to a configuration and to calculate changes.

State is not simply a backup of your configuration. It is an important part of Terraform's operational model.

**Key responsibilities:**

- Tracking managed resources.
- Mapping configuration resources to real infrastructure.
- Storing resource attributes.
- Supporting dependency calculations.
- Helping Terraform identify required changes.

#### Example: Understanding resource tracking

1. Define an AWS S3 bucket.
2. Run `terraform apply`.
3. Terraform creates the bucket.
4. Terraform records the resource in state.
5. Inspect the state using `terraform state list`.
6. Review resource details using `terraform state show`.

Do not manually modify the state file to change infrastructure.

### 7.2 Remote State and State Locking

Local state is useful for learning, but it is usually unsuitable for teams working together.

Remote state allows multiple authorized engineers and automation systems to access a shared state backend.

State locking prevents conflicting operations from modifying the same state simultaneously when supported by the selected backend.

Common backend options include:

- AWS S3 with appropriate locking support.
- Azure Blob Storage.
- Google Cloud Storage.
- HCP Terraform.
- Other supported remote backends.

#### Example: Configuring an Azure remote backend

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "tfstateexample"
    container_name       = "tfstate"
    key                  = "platform/dev.tfstate"
  }
}
```

Workflow:

1. Create a dedicated storage account.
2. Create a storage container.
3. Configure the required access permissions.
4. Add the backend configuration.
5. Run `terraform init`.
6. Migrate existing state if prompted and appropriate.
7. Verify that the state is stored remotely.
8. Test locking and access controls.

The storage account name must be globally unique and comply with Azure naming rules. The backend configuration shown is an example; configure authentication and locking according to the current AzureRM backend documentation.

### 7.3 State Operations and Recovery

Terraform provides state commands for inspecting and managing state.

Examples include:

```bash
terraform state list
terraform state show RESOURCE_ADDRESS
terraform state mv OLD_ADDRESS NEW_ADDRESS
terraform state rm RESOURCE_ADDRESS
terraform state pull
```

These operations can affect how Terraform manages infrastructure. They should be performed carefully.

#### Example: Renaming a resource without recreating it

Suppose a resource is renamed in the Terraform configuration.

Without a corresponding state migration, Terraform may interpret the old resource as being removed and a new one as being created.

Workflow:

1. Back up the state using an approved method.
2. Identify the old resource address.
3. Identify the new resource address.
4. Use `terraform state mv` or a declarative `moved` block.
5. Run `terraform plan`.
6. Confirm that Terraform does not propose unnecessary resource replacement.
7. Apply only after reviewing the plan.

State manipulation should be part of a controlled change process.

---

## 8. Multi-Environment Infrastructure

### 8.1 Designing Environment Structures

Most organizations operate multiple environments.

Typical environments include:

- Development.
- Testing.
- Staging.
- Production.

Each environment may require different resource sizes, network ranges, permissions, and availability requirements.

A common design separates environment-specific root configurations while reusing shared modules.

Example:

```text
infrastructure/
│
├── modules/
│   ├── network/
│   ├── compute/
│   └── database/
│
└── environments/
    ├── dev/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── terraform.tfvars
    │
    ├── staging/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── terraform.tfvars
    │
    └── prod/
        ├── main.tf
        ├── variables.tf
        └── terraform.tfvars
```

#### Example: Deploying development and production environments

1. Create shared network and compute modules.
2. Create the development root configuration.
3. Create the production root configuration.
4. Reference the shared modules.
5. Define different resource sizes and configuration values.
6. Configure separate state locations.
7. Deploy development first.
8. Validate the design.
9. Deploy production through an approved release process.

This approach provides reuse while keeping environments logically separated.

### 8.2 Managing Environment-Specific Configuration

Environment-specific values should be separated from reusable infrastructure logic.

For example, development might use a small virtual machine, while production requires larger instances and stricter availability settings.

#### Example: Using separate variable files

`dev.tfvars`:

```hcl
environment   = "dev"
instance_type = "t3.micro"
instance_count = 1
```

`prod.tfvars`:

```hcl
environment    = "prod"
instance_type  = "t3.large"
instance_count = 3
```

Execution:

```bash
terraform plan -var-file="dev.tfvars"
```

Production:

```bash
terraform plan -var-file="prod.tfvars"
```

Workflow:

1. Define common variables.
2. Create separate environment variable files.
3. Configure independent state.
4. Plan the development environment.
5. Review and apply.
6. Plan production separately.
7. Require additional review and approval before production changes.

Never assume that different variable files alone provide complete environment isolation. State, credentials, permissions, and deployment controls must also be separated appropriately.

### 8.3 Reusing Infrastructure Across Environments

The goal is to reuse infrastructure logic without making every environment identical.

Modules provide reusable building blocks, while environment configurations supply different values.

#### Example: Shared Kubernetes cluster module

Imagine an organization needs Kubernetes clusters for development and production.

1. Create a reusable cluster module.
2. Define node count as an input variable.
3. Define network configuration as inputs.
4. Define availability settings.
5. Call the module from development.
6. Call the same module from production.
7. Provide environment-specific values.
8. Validate both deployments independently.

This provides standardization without sacrificing environment-specific requirements.

---

## 9. Terraform Security and Governance

### 9.1 Secrets and Sensitive Data

Terraform configurations may interact with sensitive information, including passwords, API keys, certificates, and database credentials.

Marking a variable as `sensitive` hides it from many normal CLI displays, but it does not automatically prevent the value from being stored in state.

**Security practices:**

- Avoid hardcoding credentials.
- Use approved secret-management systems.
- Prefer short-lived credentials.
- Restrict state access.
- Encrypt state at rest and in transit.
- Avoid exposing secrets in logs and pipeline output.

#### Example: Declaring a sensitive variable

```hcl
variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

Workflow:

1. Define the sensitive variable.
2. Retrieve its value through an approved secret-management process.
3. Pass the value securely to Terraform.
4. Avoid placing the secret in source control.
5. Protect state and plan files.
6. Review pipeline logs for accidental disclosure.

The `sensitive` setting controls display behavior; it is not a substitute for secure storage.

### 9.2 IAM and Least Privilege

Terraform needs permission to create, read, modify, and sometimes delete infrastructure.

Using an administrator account for every Terraform deployment creates unnecessary risk.

The principle of least privilege means providing only the permissions required for a particular task.

#### Example: Creating a dedicated Terraform deployment identity

1. Identify the resources Terraform must manage.
2. Determine the required API permissions.
3. Create a dedicated identity for automation.
4. Assign the minimum necessary permissions.
5. Configure authentication using an approved mechanism.
6. Test deployment in a non-production environment.
7. Review and audit permissions regularly.

For example, a pipeline that only manages a development resource group should not automatically receive unrestricted permissions across an entire cloud subscription.

### 9.3 Policy as Code and Compliance

Infrastructure governance can be automated through policy checks.

Policies can enforce organizational requirements before infrastructure is deployed.

Examples:

- Resources must have ownership tags.
- Public storage access is prohibited.
- Production resources must use approved regions.
- Encryption must be enabled.
- Network access must follow approved rules.

#### Example: Enforcing mandatory resource tags

1. Define an organizational tagging standard.
2. Add common tags through reusable modules.
3. Validate required tags in Terraform configuration.
4. Add policy checks to CI/CD.
5. Reject configurations that violate the standard.
6. Review policy exceptions through an approval process.

Policy enforcement can use tools such as Sentinel, OPA, or cloud-native policy services, depending on the organization's architecture.

---

## 10. Terraform Automation and CI/CD

### 10.1 Terraform with Git

Infrastructure code should be managed through version control.

Git provides change history, collaboration, review workflows, and a way to trace infrastructure modifications back to source changes.

A typical workflow includes:

1. Create a feature branch.
2. Modify Terraform configuration.
3. Run formatting and validation.
4. Commit the changes.
5. Open a merge request.
6. Review the Terraform plan.
7. Obtain approval.
8. Merge and deploy through the approved pipeline.

#### Example: Managing a Terraform change through Git

```bash
git checkout -b feature/add-network
terraform fmt -recursive
terraform validate

git add .
git commit -m "Add application network"
git push origin feature/add-network
```

The merge request should include a review of the proposed infrastructure changes, not merely the code differences.

### 10.2 Building Terraform Pipelines

CI/CD pipelines automate Terraform validation and deployment.

A pipeline typically includes:

- Formatting.
- Initialization.
- Validation.
- Security checks.
- Planning.
- Approval.
- Applying.

#### Example: Basic GitLab CI pipeline

```yaml
stages:
  - validate
  - plan
  - deploy

variables:
  TF_ROOT: "."

terraform_validate:
  stage: validate
  image:
    name: hashicorp/terraform:1.9
    entrypoint: [""]
  script:
    - cd "$TF_ROOT"
    - terraform init -backend=false
    - terraform fmt -check -recursive
    - terraform validate

terraform_plan:
  stage: plan
  image:
    name: hashicorp/terraform:1.9
    entrypoint: [""]
  script:
    - cd "$TF_ROOT"
    - terraform init
    - terraform plan -out=tfplan
  artifacts:
    paths:
      - tfplan
    expire_in: 1 day

terraform_apply:
  stage: deploy
  image:
    name: hashicorp/terraform:1.9
    entrypoint: [""]
  script:
    - cd "$TF_ROOT"
    - terraform init
    - terraform apply -auto-approve tfplan
  when: manual
  only:
    - main
```

This is a learning example, not a production-ready pipeline.

A production pipeline should also address:

- Secure cloud authentication.
- Protected state and plan artifacts.
- Consistent Terraform and provider versions.
- Protected branches and environments.
- Approval controls.
- Plan/apply consistency.
- Artifact integrity and expiration.
- Concurrency and state locking.
- Runner security.

### 10.3 Automated Validation and Deployment

Automation should not mean removing human oversight from infrastructure changes.

The objective is to automate repetitive checks while preserving approval for risky operations.

#### Example: Production infrastructure deployment

1. A developer creates a merge request.
2. The pipeline checks formatting.
3. Terraform validates the configuration.
4. Security scanners inspect the changes.
5. Terraform creates a plan.
6. Reviewers inspect the plan.
7. An authorized person approves deployment.
8. The pipeline applies the reviewed plan.
9. Monitoring verifies the resulting infrastructure.

The plan applied should be the reviewed plan. If the infrastructure changes between planning and applying, regenerate and review the plan.

---

## 11. Advanced Terraform Techniques

### 11.1 Workspaces and Alternative Environment Strategies

Terraform workspaces allow multiple state instances to be associated with one configuration directory.

They can be useful when environments share the same configuration structure and require relatively simple state separation.

However, workspaces are not automatically a complete environment isolation strategy.

Separate root configurations and backends may be more appropriate when production and non-production environments require different permissions, credentials, or deployment controls.

#### Example: Creating a development workspace

```bash
terraform workspace new dev
terraform workspace list
terraform workspace select dev
terraform workspace show
```

Workflow:

1. Initialize the Terraform project.
2. Create a development workspace.
3. Select the workspace.
4. Run a plan.
5. Apply the configuration.
6. Create another workspace for a separate state instance.
7. Review the operational implications before using workspaces for production.

### 11.2 Importing and Refactoring Infrastructure

Organizations often have infrastructure that was created manually or through another automation system.

Terraform import allows existing resources to be brought under Terraform management.

Modern Terraform also supports declarative import blocks.

#### Example: Importing an existing resource

```hcl
import {
  to = aws_s3_bucket.logs
  id = "existing-company-logs-bucket"
}
```

Workflow:

1. Identify an existing resource.
2. Write a matching Terraform resource configuration.
3. Add an import block.
4. Run `terraform plan`.
5. Review the import operation.
6. Apply the import.
7. Inspect the resulting state.
8. Continue managing the resource through Terraform.

Importing a resource does not automatically produce a complete or correct configuration. Review the imported resource attributes and configuration carefully.

### 11.3 Testing and Troubleshooting

Terraform configurations should be tested before they are used in critical environments.

Testing can range from basic validation to automated integration tests.

Useful tools and techniques include:

- `terraform fmt`
- `terraform validate`
- `terraform test`
- Provider-specific validation.
- Static security scanning.
- Integration testing.
- Controlled deployment in disposable environments.

#### Example: Troubleshooting a failed deployment

Imagine Terraform cannot create a virtual network.

Workflow:

1. Read the complete Terraform error.
2. Identify the resource that failed.
3. Check provider authentication.
4. Verify the target subscription or account.
5. Check resource naming requirements.
6. Inspect required permissions.
7. Review network address conflicts.
8. Run `terraform plan` again.
9. Apply only after resolving the underlying issue.

Avoid immediately deleting state or destroying infrastructure to resolve an error. First understand the failure and its effect on existing resources.

---

## 12. Enterprise Terraform Architecture

### 12.1 Designing Enterprise Repository Structures

A large organization may manage hundreds of infrastructure components across multiple teams and environments.

A single directory containing every resource quickly becomes difficult to maintain.

A modular repository structure creates logical boundaries.

Example:

```text
enterprise-infrastructure/
│
├── modules/
│   ├── networking/
│   ├── compute/
│   ├── kubernetes/
│   ├── database/
│   └── monitoring/
│
├── platforms/
│   ├── aws/
│   │   ├── development/
│   │   └── production/
│   │
│   └── azure/
│       ├── development/
│       └── production/
│
├── policies/
├── scripts/
├── documentation/
└── .gitlab-ci.yml
```

#### Example: Designing an enterprise infrastructure repository

1. Identify the infrastructure domains.
2. Group reusable components into modules.
3. Separate root configurations by platform and responsibility.
4. Define state boundaries.
5. Establish module ownership.
6. Define naming conventions.
7. Add automated validation.
8. Document deployment procedures.
9. Introduce code review and approval requirements.

A good repository structure reflects operational ownership and deployment boundaries, not simply the number of Terraform files.

### 12.2 Collaboration and Infrastructure Governance

Terraform projects are often maintained by multiple engineers.

Without standards, teams may introduce inconsistent naming, duplicated resources, conflicting permissions, and unsafe deployment procedures.

Governance provides a consistent way to manage these risks.

**Recommended standards:**

- Naming conventions.
- Resource tagging.
- Module interfaces.
- Provider version policies.
- State ownership.
- Access controls.
- Code review.
- Deployment approvals.
- Documentation requirements.

#### Example: Establishing a Terraform standard

1. Define the approved Terraform version.
2. Define supported provider versions.
3. Create standard module templates.
4. Establish mandatory resource tags.
5. Define remote state requirements.
6. Establish merge request rules.
7. Define production deployment approvals.
8. Audit compliance regularly.

These standards make infrastructure easier to maintain across teams.

### 12.3 Scaling Terraform Across Teams

At enterprise scale, Terraform is not only an engineering tool. It becomes part of the organization's infrastructure operating model.

Teams need to share modules, control access, coordinate deployments, and understand who owns each resource.

#### Example: Building a shared infrastructure platform

Imagine a platform engineering team provides standardized networking, compute, and Kubernetes modules.

Workflow:

1. The platform team develops reusable modules.
2. Modules are tested and documented.
3. Approved versions are published to an internal registry or Git repository.
4. Application teams consume the modules.
5. Teams supply environment-specific configuration.
6. CI/CD validates and plans changes.
7. Authorized reviewers approve deployments.
8. Platform teams maintain module versions and governance policies.

This creates a self-service infrastructure model while preserving central standards.

---

## 13. 100-Day Terraform Learning Roadmap

The following roadmap turns the concepts into a structured learning program.

Each day should produce a practical result. Keep your configuration files, notes, diagrams, and command history in a Git repository.

### Phase 1: Foundations — Days 1–10

**Goal:** Understand Infrastructure as Code and the Terraform workflow.

| Day | Learning activity | Practical result |
|---|---|---|
| 1 | Understand Infrastructure as Code | Explain IaC and its benefits |
| 2 | Explore Terraform architecture | Draw the Terraform workflow |
| 3 | Install Terraform | Execute `terraform version` |
| 4 | Explore HCL syntax | Write basic configuration |
| 5 | Understand providers | Configure a provider |
| 6 | Learn resources | Define a simple resource |
| 7 | Learn data sources | Retrieve existing infrastructure |
| 8 | Learn Terraform variables | Parameterize configuration |
| 9 | Learn outputs and locals | Expose useful values |
| 10 | Practice the complete workflow | Deploy a simple resource |

### Phase 2: Project Structure — Days 11–20

**Goal:** Understand Terraform files and project organization.

| Day | Learning activity | Practical result |
|---|---|---|
| 11 | Understand `main.tf` | Organize resource definitions |
| 12 | Understand `variables.tf` | Define input variables |
| 13 | Understand `outputs.tf` | Create useful outputs |
| 14 | Understand provider configuration | Separate provider settings |
| 15 | Understand `versions.tf` | Pin Terraform and provider constraints |
| 16 | Explore `terraform.tfvars` | Supply environment values |
| 17 | Explore `terraform.lock.hcl` | Track provider selections |
| 18 | Understand `.gitignore` | Protect local generated files |
| 19 | Learn project documentation | Write a useful README |
| 20 | Build a complete project structure | Publish an organized Terraform repository |

### Phase 3: Terraform Language — Days 21–30

**Goal:** Write dynamic and reusable configurations.

| Day | Learning activity | Practical result |
|---|---|---|
| 21 | Explore strings and numbers | Build basic expressions |
| 22 | Explore lists and maps | Model configuration data |
| 23 | Learn Terraform functions | Generate dynamic values |
| 24 | Learn conditional expressions | Implement conditional resources |
| 25 | Learn `count` | Create multiple resources |
| 26 | Learn `for_each` | Create resources from collections |
| 27 | Learn dynamic blocks | Generate nested configuration |
| 28 | Learn validation rules | Validate input variables |
| 29 | Learn lifecycle meta-arguments | Control resource lifecycle behavior |
| 30 | Build a dynamic configuration | Deploy resources from input data |

### Phase 4: Cloud Infrastructure — Days 31–40

**Goal:** Provision practical infrastructure.

| Day | Learning activity | Practical result |
|---|---|---|
| 31 | Configure AWS or Azure | Establish provider connectivity |
| 32 | Understand cloud identities | Configure secure authentication |
| 33 | Create resource groups or cloud projects | Deploy organizational boundaries |
| 34 | Create virtual networks | Build network infrastructure |
| 35 | Create subnets | Segment network resources |
| 36 | Configure security groups or NSGs | Control traffic |
| 37 | Create virtual machines | Deploy compute resources |
| 38 | Configure storage | Deploy persistent storage |
| 39 | Add tags and naming conventions | Standardize resources |
| 40 | Deploy a complete cloud environment | Produce a working infrastructure lab |

### Phase 5: Terraform Modules — Days 41–50

**Goal:** Develop reusable infrastructure components.

| Day | Learning activity | Practical result |
|---|---|---|
| 41 | Understand root modules | Organize the root project |
| 42 | Understand child modules | Create a module directory |
| 43 | Build a network module | Deploy reusable networking |
| 44 | Build a compute module | Deploy reusable compute |
| 45 | Build a security module | Standardize access rules |
| 46 | Connect module inputs and outputs | Compose infrastructure |
| 47 | Learn module sources | Consume external modules |
| 48 | Learn module versioning | Pin module releases |
| 49 | Document module interfaces | Create module documentation |
| 50 | Build a reusable infrastructure platform | Deploy infrastructure through modules |

### Phase 6: State Management — Days 51–60

**Goal:** Understand how Terraform tracks infrastructure.

| Day | Learning activity | Practical result |
|---|---|---|
| 51 | Understand state architecture | Explain state behavior |
| 52 | Inspect local state | Use state commands |
| 53 | Understand state sensitivity | Identify security risks |
| 54 | Configure remote state | Store state remotely |
| 55 | Understand state locking | Prevent conflicting operations |
| 56 | Separate state by environment | Establish state boundaries |
| 57 | Learn state backups | Prepare recovery procedures |
| 58 | Learn state movement | Refactor resource addresses |
| 59 | Import existing infrastructure | Bring a resource under management |
| 60 | Perform a state recovery exercise | Practice controlled recovery |

### Phase 7: Multi-Environment Design — Days 61–70

**Goal:** Build infrastructure for multiple environments.

| Day | Learning activity | Practical result |
|---|---|---|
| 61 | Understand environment isolation | Design environment boundaries |
| 62 | Create development configuration | Deploy development infrastructure |
| 63 | Create staging configuration | Deploy staging infrastructure |
| 64 | Create production configuration | Design production configuration |
| 65 | Reuse shared modules | Reduce duplication |
| 66 | Manage environment variables | Separate configuration values |
| 67 | Separate backend state | Isolate environment state |
| 68 | Configure environment permissions | Restrict access |
| 69 | Compare environment plans | Detect configuration differences |
| 70 | Deploy a multi-environment platform | Complete an environment architecture |

### Phase 8: Security and Governance — Days 71–80

**Goal:** Apply secure infrastructure practices.

| Day | Learning activity | Practical result |
|---|---|---|
| 71 | Understand Terraform secrets | Identify sensitive values |
| 72 | Integrate a secret manager | Retrieve secrets securely |
| 73 | Configure least-privilege IAM | Restrict deployment permissions |
| 74 | Secure remote state | Protect state access |
| 75 | Learn resource tagging policies | Enforce ownership metadata |
| 76 | Explore static security scanning | Detect configuration risks |
| 77 | Understand policy as code | Define infrastructure rules |
| 78 | Configure compliance checks | Validate policy requirements |
| 79 | Audit Terraform changes | Review infrastructure modifications |
| 80 | Build a secure deployment workflow | Apply security controls |

### Phase 9: Automation and Advanced Operations — Days 81–90

**Goal:** Automate infrastructure delivery.

| Day | Learning activity | Practical result |
|---|---|---|
| 81 | Integrate Terraform with Git | Track infrastructure changes |
| 82 | Create GitLab CI validation | Automate formatting and validation |
| 83 | Automate Terraform planning | Publish plan artifacts |
| 84 | Implement approval workflows | Control infrastructure deployment |
| 85 | Automate Terraform apply | Deploy approved changes |
| 86 | Explore Terraform testing | Write configuration tests |
| 87 | Import existing infrastructure | Manage pre-existing resources |
| 88 | Refactor Terraform configuration | Improve resource organization |
| 89 | Troubleshoot failed deployments | Diagnose real errors |
| 90 | Build an end-to-end pipeline | Automate infrastructure delivery |

### Phase 10: Enterprise Architecture and Capstone — Days 91–100

**Goal:** Apply Terraform knowledge to realistic enterprise environments.

| Day | Learning activity | Practical result |
|---|---|---|
| 91 | Design an enterprise repository | Create a scalable repository |
| 92 | Define module ownership | Establish responsibility boundaries |
| 93 | Build shared infrastructure templates | Standardize deployments |
| 94 | Implement infrastructure governance | Enforce organizational standards |
| 95 | Design multi-account or multi-subscription infrastructure | Separate organizational boundaries |
| 96 | Implement monitoring and auditability | Improve operational visibility |
| 97 | Design disaster recovery procedures | Document recovery operations |
| 98 | Review infrastructure security | Perform a security assessment |
| 99 | Deploy the final capstone | Deliver a complete infrastructure platform |
| 100 | Document and present the project | Demonstrate enterprise-level understanding |

---

## 14. Ten Real-World Terraform Projects

The following projects transform the learning roadmap into practical engineering experience.

Use a separate Git repository for each project or organize them under a single learning repository.

### Project 1: AWS Network Infrastructure

**Objective:** Build a reusable AWS network foundation.

**Technology stack:**

- Terraform.
- AWS.
- VPC.
- Public and private subnets.
- Internet Gateway.
- Route Tables.
- Security Groups.

**Implementation workflow:**

1. Configure the AWS provider.
2. Create a VPC.
3. Define public and private subnets.
4. Create route tables.
5. Configure an Internet Gateway.
6. Associate public subnets with the appropriate routes.
7. Create security groups.
8. Expose VPC and subnet identifiers through outputs.
9. Validate the network architecture.
10. Deploy and test connectivity.

**Expected outcome:** A reusable network foundation for future workloads.

### Project 2: Multi-Environment Infrastructure

**Objective:** Deploy development, staging, and production infrastructure using shared Terraform modules.

**Technology stack:**

- Terraform.
- AWS or Azure.
- Terraform modules.
- Remote state.
- Git.

**Implementation workflow:**

1. Create shared network and compute modules.
2. Create separate environment root directories.
3. Define environment-specific variables.
4. Configure independent state locations.
5. Deploy development infrastructure.
6. Deploy staging infrastructure.
7. Configure production with stronger availability requirements.
8. Compare execution plans.
9. Implement environment-specific access controls.
10. Document the deployment process.

**Expected outcome:** A maintainable multi-environment infrastructure design.

### Project 3: Reusable Terraform Module Library

**Objective:** Build a collection of reusable infrastructure modules.

**Technology stack:**

- Terraform.
- AWS or Azure.
- Git.
- Terraform Registry or internal Git repository.

**Implementation workflow:**

1. Create a module repository.
2. Build a networking module.
3. Build a compute module.
4. Build a storage module.
5. Build a security module.
6. Define clear input variables.
7. Expose useful outputs.
8. Add variable validation.
9. Write module documentation.
10. Publish a versioned release.

**Expected outcome:** A reusable module library that other engineers can consume.

### Project 4: Terraform Remote State Architecture

**Objective:** Implement secure and collaborative Terraform state management.

**Technology stack:**

- Terraform.
- AWS S3 or Azure Blob Storage.
- IAM or cloud identity.
- Git.

**Implementation workflow:**

1. Create a dedicated state storage location.
2. Configure encryption.
3. Define appropriate access policies.
4. Configure the Terraform backend.
5. Initialize the project.
6. Migrate existing local state when appropriate.
7. Verify remote state access.
8. Test locking behavior.
9. Test recovery procedures.
10. Document state ownership and access.

**Expected outcome:** A shared state architecture suitable for team-based infrastructure management.

### Project 5: Automated Virtual Machine Deployment

**Objective:** Deploy virtual machines using reusable Terraform configuration.

**Technology stack:**

- Terraform.
- AWS EC2 or Azure Virtual Machines.
- Virtual networking.
- Security Groups or NSGs.
- Cloud-init.

**Implementation workflow:**

1. Configure the cloud provider.
2. Create or reference a virtual network.
3. Define subnet configuration.
4. Create security rules.
5. Define the virtual machine configuration.
6. Parameterize machine size and operating system.
7. Configure initialization using cloud-init where appropriate.
8. Deploy the virtual machine.
9. Verify connectivity and service availability.
10. Destroy the lab infrastructure when finished.

**Expected outcome:** Repeatable virtual machine provisioning.

### Project 6: Kubernetes Infrastructure on AWS or Azure

**Objective:** Provision a managed Kubernetes environment through Terraform.

**Technology stack:**

- Terraform.
- Amazon EKS or Azure Kubernetes Service.
- Cloud networking.
- IAM or cloud identity.
- Kubernetes provider.

**Implementation workflow:**

1. Understand the managed Kubernetes architecture.
2. Create the required networking infrastructure.
3. Configure cluster identity and permissions.
4. Define the Kubernetes control plane.
5. Configure worker node infrastructure.
6. Define cluster access.
7. Deploy the cluster.
8. Configure Kubernetes provider access.
9. Deploy a sample workload.
10. Verify node health and application connectivity.

**Expected outcome:** A reproducible Kubernetes infrastructure deployment.

### Project 7: Terraform and GitLab CI/CD

**Objective:** Automate Terraform validation, planning, and deployment.

**Technology stack:**

- Terraform.
- GitLab.
- GitLab CI/CD.
- AWS or Azure.
- Security scanning.

**Implementation workflow:**

1. Create a Terraform Git repository.
2. Define the CI/CD stages.
3. Configure secure authentication.
4. Add formatting checks.
5. Add Terraform validation.
6. Add security scanning.
7. Generate a Terraform plan.
8. Publish the plan as a protected artifact.
9. Implement manual approval for deployment.
10. Apply the reviewed plan.
11. Record deployment results.

**Expected outcome:** An automated infrastructure delivery pipeline.

### Project 8: Secure Cloud Storage Platform

**Objective:** Deploy cloud storage with security and governance controls.

**Technology stack:**

- Terraform.
- AWS S3 or Azure Storage.
- IAM.
- Encryption.
- Cloud-native policy services.

**Implementation workflow:**

1. Create the storage resource.
2. Enable encryption.
3. Restrict public access.
4. Configure identity permissions.
5. Enable versioning where appropriate.
6. Configure logging and monitoring.
7. Apply resource tags.
8. Validate security settings.
9. Add automated policy checks.
10. Document access and recovery procedures.

**Expected outcome:** A secure and governed storage deployment.

### Project 9: Enterprise Infrastructure Repository

**Objective:** Design an infrastructure repository for multiple teams and environments.

**Technology stack:**

- Terraform.
- GitLab.
- Remote state.
- Shared modules.
- CI/CD.
- Policy as Code.

**Implementation workflow:**

1. Define organizational infrastructure domains.
2. Establish repository structure.
3. Create reusable module repositories.
4. Define environment root configurations.
5. Establish state boundaries.
6. Define provider and module versioning.
7. Implement CI/CD standards.
8. Configure approval workflows.
9. Document ownership and governance.
10. Demonstrate a complete infrastructure deployment.

**Expected outcome:** A scalable Terraform repository architecture.

### Project 10: Complete Cloud-Native Application Platform

**Objective:** Deploy the infrastructure required by a distributed application.

**Technology stack:**

- Terraform.
- AWS or Azure.
- Kubernetes.
- Container Registry.
- Managed Database.
- Load Balancer.
- Networking.
- Monitoring.

**Implementation workflow:**

1. Design the application architecture.
2. Create the network foundation.
3. Provision a managed Kubernetes cluster.
4. Configure worker node infrastructure.
5. Deploy the container registry.
6. Provision a managed database.
7. Configure network access and identity.
8. Deploy monitoring infrastructure.
9. Integrate the infrastructure with CI/CD.
10. Deploy a sample application.
11. Test connectivity and resilience.
12. Document operational procedures.

**Expected outcome:** A complete infrastructure platform that demonstrates Terraform, cloud architecture, Kubernetes, automation, and operational engineering skills.

---

## 15. Terraform Troubleshooting Handbook

Understanding Terraform errors is an essential engineering skill.

The objective is not to memorize every error message. It is to develop a repeatable troubleshooting process.

### Common problems and solutions

| Problem | Possible cause | Investigation |
|---|---|---|
| Provider initialization fails | Invalid source or network issue | Inspect provider configuration |
| Authentication fails | Missing or expired credentials | Verify cloud identity |
| Resource already exists | Existing infrastructure conflicts | Inspect the resource and consider import |
| Permission denied | Insufficient IAM permissions | Review identity policies |
| State lock error | Another operation holds the lock | Verify active operations |
| Invalid configuration | Syntax or type errors | Run `terraform validate` |
| Resource replacement | Immutable attribute changed | Inspect the plan |
| State mismatch | Infrastructure changed outside Terraform | Investigate drift |
| Module source failure | Invalid source or inaccessible repository | Verify source and access |
| API rate limit | Too many API requests | Review provider operations and retry behavior |

### A practical troubleshooting workflow

When a Terraform deployment fails:

1. Read the complete error message.
2. Identify the affected resource or module.
3. Determine whether the failure occurred during initialization, planning, or applying.
4. Check provider authentication.
5. Verify cloud permissions.
6. Check resource dependencies.
7. Inspect the execution plan.
8. Review recent infrastructure changes.
9. Resolve the underlying problem.
10. Run validation and planning again.
11. Apply only after reviewing the new plan.
12. Document the root cause and resolution.

### Understanding infrastructure drift

Infrastructure drift occurs when actual infrastructure differs from the configuration and state Terraform expects to manage.

For example, an engineer manually changes a security group in the cloud portal.

Terraform may detect the difference during a subsequent plan.

**Drift investigation workflow:**

1. Run `terraform plan`.
2. Identify the changed resource.
3. Inspect the relevant attributes.
4. Determine whether the manual change was intentional.
5. Discuss the change with the resource owner.
6. Decide whether to update Terraform configuration or restore the expected infrastructure.
7. Review the resulting plan.
8. Apply the approved correction.

Never automatically overwrite an unexpected infrastructure change without understanding its purpose.

---

## 16. 100 Terraform Questions and Answers

Use these questions to test your understanding, prepare for technical interviews, and identify knowledge gaps.

### Section A: Terraform Fundamentals

**1. What is Terraform?**

Terraform is an Infrastructure as Code tool that allows engineers to define, provision, and manage infrastructure through declarative configuration.

**2. What is Infrastructure as Code?**

Infrastructure as Code is the practice of managing infrastructure through machine-readable configuration files instead of relying exclusively on manual operations.

**3. Why is Terraform used?**

Terraform provides repeatable infrastructure provisioning, version-controlled configuration, dependency management, and automation across multiple infrastructure platforms.

**4. What is HCL?**

HCL stands for HashiCorp Configuration Language. It is the primary language used to write Terraform configuration.

**5. Is Terraform declarative or imperative?**

Terraform is primarily declarative. Engineers describe the desired infrastructure, and Terraform calculates the operations required to reach that configuration.

**6. What is a Terraform configuration?**

A Terraform configuration is a collection of files that describe infrastructure, providers, variables, modules, and other settings.

**7. What is the Terraform CLI?**

The Terraform CLI is the command-line interface used to initialize, validate, plan, apply, and manage Terraform configurations.

**8. What is a Terraform provider?**

A provider is a plugin that allows Terraform to interact with an external platform or service.

**9. What is a Terraform resource?**

A resource represents an infrastructure object that Terraform can create, manage, update, or destroy.

**10. What is a Terraform data source?**

A data source retrieves information about existing infrastructure or external systems without managing the retrieved object as a newly created resource.

### Section B: Terraform Commands and Workflow

**11. What does `terraform init` do?**

It initializes the working directory, installs required providers and modules, and configures the backend.

**12. What does `terraform plan` do?**

It evaluates the configuration and produces a proposed set of infrastructure changes.

**13. What does `terraform apply` do?**

It executes the approved infrastructure operations.

**14. What does `terraform destroy` do?**

It destroys resources managed by the current Terraform configuration and state, subject to the resulting plan and lifecycle rules.

**15. What does `terraform fmt` do?**

It formats Terraform configuration files according to standard formatting rules.

**16. What does `terraform validate` do?**

It checks whether the configuration is syntactically valid and internally consistent.

**17. What does `terraform output` do?**

It displays the output values defined by the Terraform configuration.

**18. What does `terraform providers` do?**

It displays provider requirements and related dependency information.

**19. What does `terraform graph` do?**

It produces a representation of Terraform's dependency graph.

**20. Why should engineers review a Terraform plan?**

The plan reveals proposed creations, modifications, and deletions before they are executed, helping prevent unintended infrastructure changes.

### Section C: Terraform Project Structure

**21. What is `main.tf` used for?**

It commonly contains the main resource and module declarations. The filename is a convention, not a special requirement.

**22. What is `variables.tf` used for?**

It commonly contains input variable declarations.

**23. What is `outputs.tf` used for?**

It commonly contains output declarations that expose selected configuration values.

**24. What is `terraform.tfvars`?**

It is a conventional variable definition file used to provide input values to Terraform.

**25. What is `provider.tf`?**

It is a common organizational filename for provider configuration.

**26. What is `versions.tf`?**

It commonly contains Terraform and provider version requirements.

**27. What is `backend.tf`?**

It is a conventional filename for backend configuration. The backend block can technically be placed in any applicable `.tf` file.

**28. What is `terraform.lock.hcl`?**

It records selected provider versions and checksums to improve dependency consistency.

**29. Should `terraform.tfstate` be committed to Git?**

Generally, no. State can contain sensitive data and should be stored in a properly secured backend.

**30. Why use `.gitignore` in Terraform projects?**

It helps prevent generated files, local state, temporary plans, and sensitive local configuration from being committed accidentally.

### Section D: Variables, Outputs, and Expressions

**31. What is an input variable?**

An input variable allows a Terraform module to receive configurable values from its caller or execution environment.

**32. What is an output variable?**

An output exposes a selected value from a Terraform module.

**33. What is a local value?**

A local value assigns a name to an expression that can be reused inside a module.

**34. What is a variable type constraint?**

It defines the expected data type of a variable, such as `string`, `number`, `bool`, `list`, `map`, or `object`.

**35. What does `sensitive = true` mean?**

It marks a value as sensitive so Terraform can suppress it in certain normal CLI displays. It does not guarantee that the value is absent from state.

**36. What is a conditional expression?**

It selects a value based on a Boolean condition.

**37. What is `for_each`?**

It creates multiple resource or module instances from a map or set of values.

**38. What is `count`?**

It creates a specified number of instances of a resource or module.

**39. What is a dynamic block?**

It generates repeated nested configuration blocks from a collection.

**40. What is variable validation?**

It allows configuration authors to define rules that input values must satisfy.

### Section E: Terraform Modules

**41. What is a Terraform module?**

A module is a collection of Terraform configuration files managed together as a logical unit.

**42. What is the root module?**

The root module is the module in the working directory where Terraform commands are executed.

**43. What is a child module?**

A child module is a module called by another module through a module block.

**44. Why use modules?**

Modules improve reuse, standardization, maintainability, and separation of infrastructure responsibilities.

**45. What is a module source?**

The source identifies where Terraform should retrieve a module, such as a local directory, Git repository, or registry.

**46. Can a module have variables?**

Yes. Input variables allow a module to receive configuration values from its caller.

**47. Can a module have outputs?**

Yes. Outputs expose selected information to the calling module.

**48. What is module composition?**

Module composition means combining multiple modules to build a larger infrastructure architecture.

**49. How should shared modules be versioned?**

Use controlled releases and pin consumers to known versions or immutable Git references where reproducibility is important.

**50. What makes a good reusable module?**

A good module has a clear purpose, sensible defaults, validated inputs, useful outputs, documentation, and limited unnecessary assumptions.

### Section F: State Management

**51. What is Terraform state?**

Terraform state records the relationship between Terraform configuration and the infrastructure Terraform manages.

**52. Why does Terraform need state?**

It uses state to track managed resources, their attributes, and relationships needed to calculate infrastructure changes.

**53. What is remote state?**

Remote state is Terraform state stored in a backend outside the local working directory.

**54. Why use remote state?**

It enables collaboration, centralized storage, controlled access, and backend-supported state locking.

**55. What is state locking?**

State locking prevents conflicting Terraform operations from modifying the same state simultaneously when supported by the backend.

**56. What is state drift?**

Drift describes differences between the infrastructure Terraform expects and the infrastructure that actually exists.

**57. What does `terraform state list` do?**

It lists resource addresses recorded in the current state.

**58. What does `terraform state show` do?**

It displays detailed information about a particular resource recorded in state.

**59. What does `terraform state mv` do?**

It moves a resource address within Terraform state without directly recreating the underlying infrastructure.

**60. What is the purpose of state backups?**

Backups support recovery from accidental or incorrect state operations.

### Section G: Cloud Providers and Infrastructure

**61. Can Terraform manage AWS?**

Yes. The AWS provider supports managing many AWS services and resources.

**62. Can Terraform manage Azure?**

Yes. The AzureRM provider supports managing many Microsoft Azure resources.

**63. Can Terraform manage Kubernetes?**

Yes. Terraform provides Kubernetes-related providers that can manage supported Kubernetes resources.

**64. What is provider authentication?**

It is the process through which a provider obtains permission to communicate with an external platform.

**65. Why avoid hardcoded credentials?**

Hardcoded credentials can leak through source control, logs, configuration files, and other systems.

**66. What is a data source useful for in cloud infrastructure?**

It can retrieve information about existing resources, such as a VPC, subnet, image, or resource group.

**67. What is an infrastructure dependency?**

It is a relationship in which one resource requires another resource to exist or provide information before it can be configured.

**68. How does Terraform determine resource creation order?**

It uses dependencies expressed through references and explicit dependency declarations to build an execution graph.

**69. What is an implicit dependency?**

It is a dependency Terraform identifies automatically through references between resources.

**70. What is an explicit dependency?**

It is a dependency declared using `depends_on` when Terraform cannot infer the required relationship from references.

### Section H: Security and Governance

**71. What is least privilege?**

Least privilege means granting an identity only the permissions required to perform its tasks.

**72. Why is Terraform state sensitive?**

State may contain resource attributes and sensitive values, depending on the provider and configuration.

**73. What is secret management?**

Secret management is the controlled storage, retrieval, rotation, and protection of credentials and other sensitive values.

**74. Does marking a variable sensitive encrypt it?**

No. The sensitive flag primarily controls how Terraform displays the value. Storage protection must be handled separately.

**75. What is Policy as Code?**

Policy as Code expresses governance and compliance requirements as machine-readable rules that can be evaluated automatically.

**76. What is infrastructure compliance?**

It is the process of ensuring infrastructure follows organizational, regulatory, and security requirements.

**77. Why use resource tags?**

Tags provide metadata for ownership, cost allocation, environment identification, automation, and governance.

**78. What is a Terraform security scan?**

It is an automated analysis of Terraform configuration for potentially insecure or non-compliant patterns.

**79. Why separate production credentials?**

Separate credentials help reduce accidental access to production and limit the impact of compromised development automation.

**80. What should be protected in a Terraform CI/CD pipeline?**

Credentials, state, plan artifacts, deployment permissions, runner access, and approval mechanisms should all be protected.

### Section I: CI/CD and Advanced Operations

**81. Why integrate Terraform with Git?**

Git provides version history, collaboration, change review, and traceability for infrastructure configuration.

**82. What is Terraform CI/CD?**

It is the automated process of validating, planning, reviewing, and applying infrastructure changes through a delivery pipeline.

**83. What should a Terraform pipeline validate?**

It should typically check formatting, configuration validity, provider dependencies, security requirements, and deployment plans.

**84. Why use manual approval for production?**

Approval adds a human control before potentially disruptive infrastructure changes are executed.

**85. What is a Terraform workspace?**

A workspace is a named state instance associated with a Terraform configuration directory.

**86. Are workspaces always the best way to manage environments?**

No. Separate root configurations and backends may be better when environments need independent permissions, credentials, or operational controls.

**87. What is infrastructure import?**

Import associates an existing infrastructure resource with a Terraform resource address so Terraform can manage it.

**88. What is a `moved` block?**

A `moved` block declares a resource address change, helping Terraform preserve the relationship with an existing managed resource during refactoring.

**89. What is infrastructure refactoring?**

It is the process of reorganizing Terraform configuration, modules, or resource addresses while preserving the intended infrastructure.

**90. Why should Terraform upgrades be tested?**

Terraform and provider upgrades can introduce behavior changes, deprecations, or compatibility issues.

### Section J: Enterprise and Interview Questions

**91. How would you structure a large Terraform repository?**

Separate reusable modules from environment-specific root configurations, define clear state boundaries, and organize code around infrastructure ownership.

**92. How would you manage development, staging, and production?**

Use reusable modules, separate environment configurations, independent state, appropriate credentials, and controlled deployment workflows.

**93. How would you prevent accidental production destruction?**

Use review and approval controls, protected environments, carefully designed lifecycle rules, restricted permissions, and explicit plan inspection.

**94. How would you manage shared Terraform modules across teams?**

Publish documented, versioned modules and establish ownership, testing, release, and compatibility policies.

**95. How would you investigate an unexpected resource replacement?**

Inspect the Terraform plan, identify the attribute causing replacement, review provider behavior, and determine whether the change is intentional.

**96. How would you bring manually created infrastructure under Terraform?**

Write matching resource configuration, import the existing resource, inspect state, reconcile configuration, and verify that subsequent plans are safe.

**97. How would you handle infrastructure drift?**

Investigate the difference, determine whether the external change was intentional, update configuration or restore the expected state, and review the resulting plan.

**98. How would you design a secure Terraform pipeline?**

Use short-lived credentials, protected state, isolated deployment permissions, automated checks, reviewed plans, approval controls, and auditable execution.

**99. What is the biggest risk of poorly designed Terraform architecture?**

It can create duplicated infrastructure logic, unclear ownership, unsafe state management, excessive permissions, and unpredictable deployments.

**100. What distinguishes a beginner Terraform engineer from an experienced one?**

An experienced engineer understands not only Terraform syntax, but also state management, cloud architecture, module design, security, operational risk, automation, and the long-term maintenance of infrastructure.

---

## 17. Final Knowledge Assessment

After completing the 100-day program, use this assessment to evaluate your practical knowledge.

### Practical assessment checklist

- [ ] I can explain Infrastructure as Code.
- [ ] I understand how Terraform communicates with providers.
- [ ] I can create a complete Terraform project.
- [ ] I understand the purpose of the core Terraform files.
- [ ] I can define variables, outputs, and locals.
- [ ] I can use resources and data sources.
- [ ] I understand Terraform dependency management.
- [ ] I can use `count` and `for_each`.
- [ ] I can build reusable modules.
- [ ] I understand local and remote state.
- [ ] I can configure state locking where supported.
- [ ] I can manage multiple environments.
- [ ] I understand Terraform security considerations.
- [ ] I can integrate Terraform with GitLab CI/CD.
- [ ] I can review and troubleshoot Terraform plans.
- [ ] I can import existing infrastructure.
- [ ] I can design a scalable Terraform repository.
- [ ] I can explain infrastructure governance.
- [ ] I can deploy a complete cloud infrastructure project.
- [ ] I can document and present my architecture.

### Suggested final capstone

Build an enterprise-style infrastructure platform that includes:

- A reusable network module.
- A compute or Kubernetes module.
- A storage or database module.
- Separate development and production configurations.
- Remote state.
- Secure cloud authentication.
- Git-based collaboration.
- Automated Terraform validation.
- Terraform planning and approval.
- A controlled deployment pipeline.
- Documentation and troubleshooting procedures.

The final deliverable should include the source code, architecture diagram, deployment instructions, security considerations, and operational documentation.

---

## 18. Conclusion

Terraform proficiency is not about memorizing commands. It is about understanding how infrastructure is designed, represented, deployed, and maintained over time.

The anatomy of a Terraform project provides the foundation.

Once you understand the responsibilities of files such as `main.tf`, `variables.tf`, `outputs.tf`, `provider.tf`, and `terraform.tfvars`, you can begin organizing larger configurations.

From there, modules introduce reuse, remote state enables collaboration, and CI/CD pipelines make infrastructure delivery repeatable.

The most important lesson is to think beyond individual resources.

A production-ready Terraform solution must consider:

- Architecture.
- Reusability.
- Security.
- State management.
- Environment isolation.
- Automation.
- Governance.
- Operational maintainability.

The 100-day roadmap is designed to help you move from writing your first Terraform resource to designing infrastructure that can be maintained by real engineering teams.

**Learn the fundamentals. Build practical solutions. Understand the architecture. Automate responsibly.**

Keep learning, keep building, and keep improving. 🚀

---

## Recommended Official Learning Resources

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform Language Documentation](https://developer.hashicorp.com/terraform/language)
- [Terraform CLI Documentation](https://developer.hashicorp.com/terraform/cli)
- [Terraform Module Documentation](https://developer.hashicorp.com/terraform/language/modules)
- [Terraform State Documentation](https://developer.hashicorp.com/terraform/language/state)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform AzureRM Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Terraform Kubernetes Provider](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs)
- [Terraform GitLab Integration](https://docs.gitlab.com/user/infrastructure/iac/)

*Always consult the official documentation for the Terraform and provider versions used in your environment. Provider capabilities, backend behavior, and recommended security practices can change over time.*

