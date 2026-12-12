---
title: "AI-Assisted Terraform and Cloud Infrastructure: A Practical Guide"
date: 2026-12-11
tags: [terraform, iac, ai, github-copilot, prompt-engineering, aws, vibe-coding, devops, guardrails]
---

{% raw %}
# AI-Assisted Terraform and Cloud Infrastructure: A Practical Guide

These are my study notes for the course **AI-Assisted Terraform and Cloud Infrastructure**, combined into one article. They follow the course chapters: AI foundations for DevOps engineers, prompt engineering for infrastructure, an introduction to Infrastructure as Code (IaC) with Terraform on Windows, an AI-driven IaC workflow, and advanced "vibe coding" with guardrails.

The central idea of the whole guide fits in one sentence:

> **AI can write infrastructure code very fast, but it cannot be responsible for it. You are. Treat everything the AI produces as an untrusted draft that must pass validation, review and a plan before it touches a real environment.**

## How to Use This Guide

- Each section matches one video or lesson of the course. I add the key concepts, commands and examples, and where the lesson is a hands-on lab, the typical steps.
- **Prompts are shown as quoted text blocks.** Replace names, Regions and values with your own.
- Terraform and AWS examples use the AWS provider (check the provider documentation for the current major version). Cloud resources can cost money, so run `terraform destroy` after each experiment.
- AI tools change quickly. Model names, plans and menus in GitHub Copilot move all the time. Where I know of limits, I say so, and I point to the official documentation instead of listing models that will be outdated soon.
- **Never paste secrets, access keys, customer data or personal data into an AI prompt.** Check your employer's policy before you use AI tools with company code.

## Table of Contents

1. [Chapter 1: Introduction](#chapter-1-introduction)
2. [Chapter 2: AI Foundations for DevOps Engineers](#chapter-2-ai-foundations-for-devops-engineers)
3. [Chapter 3: Prompt Engineering for Infrastructure](#chapter-3-prompt-engineering-for-infrastructure)
4. [Chapter 4: Introduction to Infrastructure as Code (IaC)](#chapter-4-introduction-to-infrastructure-as-code-iac)
5. [Chapter 5: AI-Driven IaC Workflow](#chapter-5-ai-driven-iac-workflow)
6. [Chapter 6: Advanced Vibe Coding for DevOps](#chapter-6-advanced-vibe-coding-for-devops)
7. [Chapter 7: Summary, Prompt Library and Checklists](#chapter-7-summary-prompt-library-and-checklists)

---

## Chapter 1: Introduction

### 1.1 What "AI-Assisted IaC" Means

**Infrastructure as Code (IaC)** describes servers, networks, databases and permissions in files that are versioned, reviewed and applied automatically. **Terraform** is the best-known tool for this.

**AI-assisted IaC** adds a **large language model (LLM)** to that workflow. You describe what you want in plain language, and the assistant drafts the code, explains plans, finds errors and suggests refactorings. The assistant lives in your editor (for example **GitHub Copilot in VS Code**) and in some setups it can also **run commands** and **read documentation** through tools.

| Without AI | With AI assistance |
|---|---|
| You search provider documentation for argument names | The assistant drafts the resource, you verify it against the docs |
| You write boilerplate (variables, outputs, tags) by hand | The assistant generates it from a short description |
| You read a long plan alone | The assistant summarizes risk and explains unfamiliar changes |
| Refactoring is slow and error-prone | The assistant proposes the change and the `moved` blocks, **you prove** that the plan shows no unintended difference |

### 1.2 The Workflow in One Picture

```text
Intent (what and why)  ->  Prompt with constraints  ->  AI draft (HCL)
        ^                                                    |
        |                                                    v
   Lessons learned  <-  Review + merge  <-  Validate (fmt, validate, lint, security scan)
                                                             |
                                                             v
                                                  terraform plan (read it!)
                                                             |
                                                             v
                                            Human approval  ->  apply (non-production first)
```

The AI helps with the **first box to the second** and with **explaining** the later steps. It never replaces **validation, the plan and the human approval**.

### 1.3 What You Need

| Requirement | Purpose |
|---|---|
| A computer (the course uses **Windows**) | Runs the tools |
| **Terraform** | Applies infrastructure code |
| **Visual Studio Code** | Editor with Terraform support and Copilot |
| **GitHub account and Copilot access** | The AI assistant (a free plan exists, see Chapter 4) |
| **AWS account** and **AWS CLI** | A cloud to deploy to |
| **Git** | Version control for every change |

### 1.4 Safety Rules for Your Lab

1. Use a **separate AWS account** for learning. Never experiment in a production account.
2. Create a **budget alert** first (Chapter 4).
3. Use **least-privilege credentials** and never put access keys into code, prompts or Git.
4. **Read every plan**. Never use `terraform apply -auto-approve` on something you have not reviewed.
5. Destroy the lab when you are done.

---

## Chapter 2: AI Foundations for DevOps Engineers

### 2.1 Natural Language to Infrastructure Code Generation

You describe the infrastructure, and the model produces Terraform. Quality depends heavily on **how precisely you describe it**.

A weak request:

> "Create an AWS network."

A strong request states **what, where, how and under which rules**:

> "Write Terraform for AWS (provider version 6.x, Region eu-central-1). Create a VPC `10.0.0.0/16` with two public and two private subnets in two Availability Zones, an internet gateway and one NAT gateway. Use variables for CIDR blocks and a common `tags` map. Do not hard-code account IDs. Output the VPC ID and subnet IDs. Return only HCL split into `main.tf`, `variables.tf` and `outputs.tf`."

What a good request contains:

| Element | Example |
|---|---|
| **Target** | Cloud, Region, provider and Terraform version |
| **Resources** | VPC, subnets, gateways, instance size |
| **Non-functional needs** | Availability, cost limit, security, compliance |
| **Conventions** | Naming, tags, file layout, variables instead of constants |
| **Output format** | "Only HCL", "explain in three bullet points", "separate files" |

**Typical flow:** generate → read it → run `terraform fmt` and `terraform validate` → run `terraform plan` → fix → repeat. The AI result is a **draft**.

### 2.2 What Large Language Models Are (from an Infrastructure Perspective)

An **LLM** is a statistical model trained on huge amounts of text and code. It predicts **the most likely next token** given the text so far. It does **not run Terraform**, does **not know your account** and does **not "understand" cost or risk** in the way an engineer does.

What that means in practice:

| Property of LLMs | Consequence for IaC |
|---|---|
| Learns from **training data with a cutoff date** | It may use **old argument names**, deprecated resources or old provider syntax |
| Predicts **plausible** text | It can **invent** resource types or arguments that look correct but do not exist (**hallucination**) |
| Has **no access to your environment** (unless you give it tools) | It does not know your VPC IDs, naming rules or policies unless you tell it |
| Is **probabilistic** | The same prompt can give different code on different runs |
| Is good at **patterns** | Excellent for boilerplate, standard architectures and explaining errors |
| Is weak at **global consistency** in large systems | Cross-file dependencies and blast radius need your review |

**How to reduce errors:** give it the **current provider documentation** or let it fetch it. HashiCorp offers a **Terraform MCP server** (generally available) that lets AI assistants such as GitHub Copilot read live provider documentation, module information and policies from the Terraform Registry, and, if you use HCP Terraform or Terraform Enterprise, workspace data. This "grounds" the model in current facts instead of its memory.

### 2.3 Tokens, Context Windows and Output Control

| Term | Meaning |
|---|---|
| **Token** | A piece of text (a word or part of a word). Models read and write tokens. Code and HCL use many tokens because of symbols and long names |
| **Context window** | The maximum number of tokens the model can consider at once: your prompt, the files you attach, the conversation history **and** the answer |
| **Output limit** | The maximum length of one answer. Long answers can be **cut off** |
| **System prompt / instructions** | Standing rules (for example "always add tags") sent with every request |
| **Temperature / top-p** | Settings that control randomness. Low values give more predictable output. In Copilot you usually **cannot** change them, but some APIs allow it |

**Why this matters for Terraform**

- A large repository does **not** fit in the context. The assistant sees only what you attach or what it searches. **Point it to the relevant files** (for example with `#file` in Copilot Chat) instead of hoping it finds everything.
- **Long conversations degrade.** Old, irrelevant messages use up context and can confuse the model. Start a **new chat per task**.
- **Split big requests** (network first, then compute, then database) so each answer is complete and reviewable.
- If an answer is cut off, ask: "Continue from the last resource" or request **one file at a time**.
- Put **standing rules** into an instructions file (Chapter 4) instead of repeating them in every prompt.

### 2.4 Deterministic vs. Creative Outputs in Infrastructure Generation

| | **Terraform / the cloud** | **LLM** |
|---|---|---|
| Nature | **Deterministic**: the same code and state produce the same plan | **Probabilistic**: the same prompt can give different code |
| Failure | Clear errors and a plan | Plausible but wrong output |

This mismatch is why **validation layers** matter. Where you want **creativity** and where you want **determinism**:

| Task | Style |
|---|---|
| Brainstorm architecture options, compare trade-offs | **Creative** is fine: ask for alternatives |
| Write a resource block, a policy, a CIDR plan | **Deterministic**: low variance, strict constraints, validate |
| Explain a plan or an error | Mostly deterministic, then you verify |
| Write documentation or an ADR | Creative with a review |

**Make output more deterministic:** state exact versions and values, give a **template or example**, say "Do not add resources I did not ask for", ask for **only** the code, and **run the same checks every time** (`fmt`, `validate`, linter, scanner, `plan`). Two runs that give **different code** should both pass the same checks, otherwise do not trust either.

### 2.5 Risks and Limitations of AI-Generated IaC

| Risk | Example | Mitigation |
|---|---|---|
| **Hallucinated resources or arguments** | An argument that does not exist or is deprecated | `terraform validate`, provider docs, Terraform MCP server |
| **Outdated syntax** | Old S3 bucket arguments (`acl`, inline `versioning`) | Pin provider versions, read the upgrade guide, validate |
| **Insecure defaults** | Security group open to `0.0.0.0/0`, public S3 bucket, unencrypted storage | Constraint prompts, **security scanners** (Trivy, Checkov), policy as code |
| **Over-privileged IAM** | `"Action": "*", "Resource": "*"` | Review every policy, least-privilege rules, IAM Access Analyzer |
| **Destructive changes** | A refactor that **replaces** a database | Read the plan, use `prevent_destroy`, deletion protection, backups |
| **Cost surprises** | NAT gateways in every AZ, large instances | Cost estimation (Infracost), budgets, explicit size limits in the prompt |
| **Secret leakage** | Hard-coded passwords in HCL, secrets pasted into prompts | Secrets managers, `sensitive` variables, secret scanning, never paste secrets |
| **State and drift issues** | Advice that edits state by hand | Only suggest `state` commands you understand, back up state |
| **Prompt injection** | A README, issue text or module doc contains hidden instructions for the AI | Review external content, limit agent permissions, use trusted tools only |
| **Over-trusting agents** | An agent that runs `apply` or `destroy` on its own | **Read-only** credentials for AI, human approval for apply |
| **Licensing, privacy and compliance** | Code from unknown sources, personal data in prompts | Follow company policy, enterprise plans with data protection, no personal data |

**Golden rule:** the model is **fast and fluent, not accountable**. You must understand and verify every line you apply.

---

## Chapter 3: Prompt Engineering for Infrastructure

### 3.1 Fundamentals of Prompt Engineering

A good infrastructure prompt has six parts:

| Part | Question | Example |
|---|---|---|
| **Role** | Who should the AI act as? | "Act as a senior AWS cloud architect." |
| **Context** | What already exists? | "We use Terraform 1.x, AWS provider 6.x, Region eu-central-1, a module per component." |
| **Task** | What exactly should it do? | "Create a private RDS PostgreSQL instance for a web app." |
| **Constraints** | What must be true? | "Encrypted storage, no public access, backups for 7 days, no hard-coded passwords." |
| **Output format** | How should the answer look? | "Return HCL in separate files and a short list of assumptions." |
| **Acceptance criteria** | How do we know it is done? | "`terraform validate` passes and the plan shows only creations." |

**Weak vs. strong**

| Weak | Strong |
|---|---|
| "Make me a server." | "Create one `t3.micro` EC2 instance in a private subnet, with an instance profile for SSM, IMDSv2 required, encrypted root volume, and tags `Project` and `Owner`." |
| "Fix this." | "Here is the error and the resource block. Explain the cause, give a minimal fix, and do not change anything else." |
| "Improve my Terraform." | "Review this module for security, cost and maintainability. List findings by severity with the line and a suggested change. Do not rewrite the whole file." |

**Useful habits:** ask the AI to **list its assumptions** and **open questions** before writing code, ask for **explanations of choices**, and prefer **small, checkable steps** over one giant request.

### 3.2 Role-Based Prompting for DevOps and Cloud Architects

Telling the model **who it should be** changes the style and focus of the answer.

| Role | Focus | Example prompt |
|---|---|---|
| **Cloud architect** | Design, trade-offs, resilience, cost | "As a senior AWS architect, propose two designs for a highly available web app and compare cost, complexity and failure modes." |
| **DevOps engineer** | Practical code, automation, pipelines | "As a DevOps engineer, write the Terraform for design A with variables, outputs and a remote backend." |
| **Security reviewer** | Threats, least privilege, compliance | "As a cloud security engineer, review this configuration against CIS AWS benchmarks and list issues by severity." |
| **Cost analyst (FinOps)** | Spending and optimization | "As a FinOps engineer, estimate monthly cost drivers of this plan and suggest cheaper options without losing availability." |
| **SRE** | Reliability, monitoring, SLOs | "As an SRE, add CloudWatch alarms and a dashboard for this service and explain the thresholds." |
| **Reviewer / auditor** | Find mistakes in existing code | "As a strict code reviewer, find bugs, risky defaults and missing tags. Do not fix anything yet." |

A useful pattern is a **chain of roles**: architect proposes → engineer implements → security reviewer critiques → engineer fixes. Each role is a separate step (or a separate chat) so the critique is **independent**.

### 3.3 Few-Shot Prompting for IaC

**Few-shot prompting** means giving the model **one to three examples** of the pattern you want. It is the best way to make output follow **your** conventions (names, tags, structure).

> "Here is how we write an S3 bucket in our company (example below). Follow the **same structure, naming pattern, tags and security settings** and write a similar module for an SQS queue."

Example (the "shot"):

```hcl
resource "aws_s3_bucket" "this" {
  bucket = "${var.project}-${var.environment}-${var.name}"
  tags   = merge(var.tags, { Name = "${var.project}-${var.environment}-${var.name}" })
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket                  = aws_s3_bucket.this.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Tips for few-shot prompts:

- Use **real, reviewed code** from your repository, not invented samples.
- Show **good** examples. Optionally show a **bad example** labelled "do not do this".
- Keep examples **short**. They use up the context window.
- State what may change ("only names and resource type") and what must stay the same.

### 3.4 Constraint Injection Techniques

**Constraint injection** means adding **hard rules** to the prompt (or to an instructions file) so the AI cannot silently choose insecure or expensive defaults.

| Category | Constraint examples |
|---|---|
| **Versions** | "Terraform `>= 1.9`, AWS provider `~> 6.0`" |
| **Naming and tags** | "Names: `<project>-<env>-<component>`. Required tags: `Project`, `Environment`, `Owner`, `CostCenter`" |
| **Security** | "Encryption at rest and in transit, no `0.0.0.0/0` except HTTP/HTTPS on the load balancer, no public databases, IMDSv2 required, least-privilege IAM, no wildcard actions" |
| **Reliability** | "Resources in at least two AZs, backups enabled, `deletion_protection` for databases" |
| **Cost** | "Instance type no larger than `t3.small`, one NAT gateway, no provisioned IOPS" |
| **Code quality** | "Use variables with types and descriptions, no hard-coded IDs or secrets, outputs for IDs, `for_each` instead of `count` for named resources" |
| **Scope** | "Change only the files I name. Do not add resources I did not ask for. Do not touch state or backend settings" |
| **Safety** | "Never output real secrets. Mark sensitive values `sensitive = true`. Do not run `apply` or `destroy`" |
| **Output** | "Return only HCL in code blocks, one block per file, then a short list of assumptions" |

**Put standing constraints in a file.** In Copilot you can keep a repository instructions file (Chapter 4) so every request includes them. A good constraint block is **short, specific and testable**: you should be able to check each rule with a tool (linter, scanner, policy).

**Constraints and the tools that enforce them**

| Constraint | Enforced by |
|---|---|
| Formatting | `terraform fmt -check` |
| Valid syntax and references | `terraform validate` |
| Naming, deprecated syntax, provider rules | TFLint |
| Security rules | Trivy (`trivy config`), Checkov |
| Organization policies | OPA/Conftest or Sentinel |
| Cost limits | Infracost |

Prompt constraints **guide** the AI. Tools **enforce** the rules. You need both.

### 3.5 Iterative Refinement Techniques

You rarely get perfect code on the first try. The efficient approach is a **tight loop**:

```text
1. Ask for a small, well-defined piece of code
2. Run terraform fmt, validate (and your linters)
3. If it fails: paste the exact error and the relevant block back to the AI
4. Run terraform plan and read it
5. Refine: "change only X", "add Y", "explain why Z"
6. Commit the working step. Then ask for the next piece
```

**Techniques**

| Technique | How |
|---|---|
| **Feed back real errors** | Paste the exact error message and the code that caused it. Ask for the **smallest fix** |
| **Ask for a diff, not a rewrite** | "Show only the changed lines." This keeps the review small |
| **Ask for reasoning** | "Explain why you chose this CIDR layout and list assumptions" |
| **Self-review** | "Now review your own code for security issues and cost" |
| **Narrow the scope** | "Change only the `aws_db_instance` block" |
| **Compare alternatives** | "Give me two options and the trade-offs, then I will choose" |
| **Checkpoint with Git** | Commit after each working step so you can undo a bad turn |
| **Reset when lost** | If the conversation drifts, start a **new chat**, attach the current files and restate the goal |

**Example refinement chain**

```text
Prompt 1: "Create a VPC with two public and two private subnets across two AZs. Variables for CIDRs. Return HCL only."
Prompt 2: "Add one NAT gateway in the first public subnet and route the private subnets through it. Do not change existing resources."
Prompt 3: "terraform validate says: <error>. Fix with the smallest change."
Prompt 4: "Review the code for security and cost issues. List findings only. Do not change code."
Prompt 5: "Apply findings 1 and 3. Show a diff."
```

---

## Chapter 4: Introduction to Infrastructure as Code (IaC)

### 4.1 What Is Terraform?

**Terraform** (HashiCorp, now part of IBM) is a tool for **Infrastructure as Code**. You describe the **desired state** of your infrastructure in **HCL (HashiCorp Configuration Language)** files, and Terraform works out **what must change** and applies it through the APIs of cloud and service providers (AWS, Azure, Google Cloud, Kubernetes and many more).

| Concept | Meaning |
|---|---|
| **Declarative** | You say **what** you want, not the steps to get there |
| **Provider** | A plugin that talks to a platform (for example `hashicorp/aws`) |
| **Resource** | An object Terraform manages (a VPC, an S3 bucket, an EC2 instance) |
| **Data source** | Reads existing information (for example the latest AMI) |
| **Variable / output** | Inputs and results of a configuration |
| **Module** | A reusable package of resources |
| **State** | Terraform's record of the real objects it manages. Treat it as **sensitive** |
| **Plan** | A preview of the changes before anything happens |
| **Registry** | The public catalog of providers and modules (registry.terraform.io) |

```text
write code  ->  terraform init  ->  terraform plan  ->  terraform apply  ->  terraform destroy
```

| Command | Purpose |
|---|---|
| `terraform init` | Download providers and modules, set up the backend |
| `terraform fmt` | Format code |
| `terraform validate` | Check syntax and internal consistency (no cloud access needed) |
| `terraform plan` | Show what would change |
| `terraform apply` | Apply the changes (asks for confirmation) |
| `terraform destroy` | Remove everything the configuration manages |
| `terraform output` / `show` / `state list` | Inspect results and state |

**Alternatives and relatives:** AWS **CloudFormation** (AWS only, JSON/YAML), **Pulumi** and the AWS **CDK** (real programming languages), **Ansible** (configuration management), and **OpenTofu**, an open-source fork of Terraform created after HashiCorp changed its license in 2023. The AI workflow in this guide applies to all of them, but the examples use Terraform.

### 4.2 Install Terraform on Windows

Three options. **winget** is the simplest on a current Windows 10 or 11 system.

**Option 1: winget (PowerShell)**

```powershell
winget install --id HashiCorp.Terraform
# close and reopen the terminal so the PATH is updated
terraform version
```

**Option 2: Chocolatey (PowerShell as Administrator)**

```powershell
choco install terraform -y
terraform version
```

**Option 3: manual download (also lets you pin a version or work offline)**

1. Open `developer.hashicorp.com/terraform/install` and download the **Windows AMD64** ZIP file (use ARM64 on ARM devices).
2. Extract `terraform.exe` to a folder such as `C:\terraform`.
3. Add that folder to your **PATH** (*Settings → System → About → Advanced system settings → Environment Variables → Path → New*), or in PowerShell:

```powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\terraform", "User")
```

4. Open a **new** terminal and run `terraform version`. The output shows the version and `on windows_amd64`. It also tells you when a newer version exists.

| Problem | Cause / fix |
|---|---|
| `'terraform' is not recognized` | The folder is not in the PATH, or the terminal was not restarted |
| Wrong architecture | Download AMD64 for most PCs, ARM64 for ARM devices |
| winget not found | Update "App Installer" from the Microsoft Store, or use Chocolatey or the manual method |
| Blocked by antivirus or company policy | Ask IT, or use an approved installation method |

For several projects with different Terraform versions you can use a version manager such as `tfswitch`.

### 4.3 Install VS Code

1. Download **Visual Studio Code** from `code.visualstudio.com` and install it (tick "Add to PATH" and the context-menu options).
2. Install these **extensions** (Extensions view, `Ctrl+Shift+X`), or from a terminal:

```powershell
code --install-extension hashicorp.terraform
code --install-extension GitHub.copilot
```

| Extension | Purpose |
|---|---|
| **HashiCorp Terraform** | Syntax highlighting, completion, validation and formatting through the Terraform language server |
| **GitHub Copilot** | AI completions and chat (current versions include chat; older setups also need "GitHub Copilot Chat") |
| AWS Toolkit (optional) | Browse AWS resources from VS Code |

3. Turn on **format on save** for Terraform files in `settings.json`:

```json
{
  "[terraform]": {
    "editor.defaultFormatter": "hashicorp.terraform",
    "editor.formatOnSave": true,
    "editor.formatOnSaveMode": "file"
  },
  "[terraform-vars]": {
    "editor.defaultFormatter": "hashicorp.terraform",
    "editor.formatOnSave": true
  }
}
```

4. Open a project **folder** (not single files), and use the integrated terminal (`` Ctrl+` ``).

### 4.4 Validate Terraform

First check the installation **without any cloud account**, using providers that only touch your computer.

Create a folder `tf-hello` with a file `main.tf`:

```hcl
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    random = { source = "hashicorp/random", version = "~> 3.6" }
    local  = { source = "hashicorp/local",  version = "~> 2.5" }
  }
}

resource "random_pet" "name" {
  length = 2
}

resource "local_file" "hello" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from ${random_pet.name.id}\n"
}

output "pet" {
  value = random_pet.name.id
}
```

```powershell
terraform init          # downloads the providers and creates .terraform.lock.hcl
terraform fmt           # formats the files
terraform validate      # expected: Success! The configuration is valid.
terraform plan
terraform apply         # type yes
type hello.txt
terraform destroy
```

If this works, Terraform is installed correctly. Commit `.terraform.lock.hcl` to Git (it pins provider versions). A `.gitignore` for Terraform projects:

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log
# do not commit variable files that contain secrets
*.auto.tfvars
secrets.tfvars
```

| Message | Meaning |
|---|---|
| `Error: Unsupported argument` | An argument that the resource does not have (often an AI hallucination) |
| `Error: Missing required argument` | A required argument is missing |
| `Error: Reference to undeclared resource` | A typo in a resource name |
| `Provider produced inconsistent result` | Provider bug or version problem: update or pin the provider |

### 4.5 Configure GitHub Copilot

**GitHub Copilot** is the AI assistant used in the course.

**Plans.** At the time of writing GitHub offers **Copilot Free** and **Copilot Student** (free, limited, models through **Auto** selection only), paid individual plans (**Pro**, **Pro+**, **Max**) and organization plans (**Business**, **Enterprise**). Prices, allowances and features change, so read the official **Plans for GitHub Copilot** page before you choose.

**Setup in VS Code**

1. Install the **GitHub Copilot** extension and **sign in with GitHub** when prompted.
2. Check the **Copilot icon** in the status bar. It shows whether Copilot is active.
3. Open **Copilot Chat** (the chat view, `Ctrl+Alt+I`) and try a prompt such as "Explain this Terraform file".
4. Learn the **chat modes** (names may change between versions): **Ask** (questions, no edits), **Edit** (changes to files you choose) and **Agent** (plans and acts across the project, may run tools and terminal commands after you approve).
5. Give context explicitly: `#file:main.tf`, `#selection`, or attach files. `@workspace` asks about the whole project.
6. Review the **privacy settings** in your GitHub account (data use, matching public code). Organization admins can exclude content from Copilot.

**Standing instructions for the whole repository** go into `.github/copilot-instructions.md`. Copilot includes it in every request:

```markdown
# Terraform rules for this repository

- Terraform >= 1.9, AWS provider ~> 6.0, Region eu-central-1.
- Every resource gets tags from `var.tags` (Project, Environment, Owner, CostCenter).
- Names follow `<project>-<environment>-<component>`.
- Use variables with type and description. No hard-coded account IDs, secrets or AMI IDs.
- Security: encryption at rest, no public databases or buckets, no 0.0.0.0/0 except HTTP/HTTPS on a load balancer, IMDSv2 required, least-privilege IAM (no wildcard actions).
- Use `for_each` instead of `count` for named resources.
- Return only the files that change. Do not add resources that were not requested.
- Never run `terraform apply` or `destroy`. Never print secrets.
```

You can also add **path-specific instructions** (`.github/instructions/*.instructions.md` with an `applyTo` pattern such as `**/*.tf`) and reusable **prompt files** (`.github/prompts/*.prompt.md`) for tasks like "new module".

**Give the assistant current documentation (MCP).** The **Terraform MCP server** from HashiCorp (generally available) lets assistants read live provider documentation, modules and policies, which reduces hallucinated arguments. It needs Docker. A minimal VS Code `.vscode/mcp.json`:

```json
{
  "servers": {
    "terraform": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "hashicorp/terraform-mcp-server"]
    }
  }
}
```

If you connect it to HCP Terraform or Terraform Enterprise with a token, use a token with **minimal (read-only) rights** and never commit it. Only add MCP servers from **sources you trust**, because tools can be abused through prompt injection.

**Agent safety.** Keep **manual approval** for terminal commands. Do **not** auto-approve tools that can run `terraform apply`, delete resources or read secrets.

### 4.6 Selecting Additional GenAI Models in GitHub Copilot

Copilot offers several AI models from different providers. **Which models you see depends on your plan, your client (VS Code, GitHub.com, CLI, other IDEs) and the current date**, because providers add and retire models regularly. Check **Supported AI models in GitHub Copilot** in the GitHub documentation for the current list. I do not list model names here on purpose.

**How to choose a model**

1. Open **Copilot Chat** and use the **model picker** in the chat box.
2. **Auto** lets Copilot choose a suitable model based on the task and availability. On **Free** and **Student** plans, models are available through **Auto only**.
3. On paid plans you can pick a specific model. Some models are premium and consume **premium requests** with a **multiplier** (more capable models count more). Auto can use fewer premium requests than a manual choice.
4. In VS Code you can also **add models beyond those included in your subscription**, for example by bringing your own API key. Use the model management entry in the picker (the label may change) and follow the documentation.
5. Update VS Code and the Copilot extension. Some newer models need a **minimum version**.

**Which model for which task**

| Task | What to prefer |
|---|---|
| Inline completion, boilerplate, formatting | A **fast, low-cost** model |
| Architecture options, trade-offs | A **strong reasoning** model |
| Debugging a long plan or a large module | A model with a **large context window** |
| Security or cost review | A **different model** than the one that wrote the code, so the review is independent |

**Cross-check tip:** generate with one model, then ask another model to review the result against your constraints. Disagreement between models is a signal to look closer. It is not proof that either is right.

### 4.7 How to Create an AWS Free Tier Account

1. Go to the AWS sign-up page and create an account with an **e-mail address** and **account name**. This creates the **root user**.
2. Add contact details and a **payment method** (required even for the free plan) and verify your identity.
3. Choose the **plan**. For **new accounts created since July 2025** you choose between a **free plan** (up to about 200 USD in credits for up to 6 months, no charges beyond the plan, some services limited) and a **paid plan** (the same credits, then pay as you go). If a service is blocked, upgrade to the paid plan. The **always-free** offers continue under both. Read the Free Tier page because the rules change.
4. Sign in to the console and pick a **Region** close to you (for example `eu-central-1`).

**Do these right away**

- Turn on **MFA for the root user**, then stop using root for daily work.
- Create a **budget** with alerts (*Billing and Cost Management → Budgets*), for example 10 USD per month with alerts at 80 % and 100 %.
- Set up **IAM Identity Center** (or an IAM user with limited rights) for your daily work.
- Remember that public IPv4 addresses and NAT gateways cost money.

### 4.8 Install the AWS CLI

```powershell
winget install --id Amazon.AWSCLI
# or the official MSI installer:
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi

aws --version          # open a NEW terminal first
```

The result looks like `aws-cli/2.x.x Python/3.x Windows/...`. The AWS CLI v2 is the current version. Terraform does not need the CLI to run, but the CLI is the easiest way to **configure credentials and check what Terraform created**.

### 4.9 Configure AWS Access for Terraform

Terraform's AWS provider uses the **same credentials as the AWS CLI** (shared config files, environment variables or SSO).

| Method | When | Notes |
|---|---|---|
| **IAM Identity Center (SSO)** | **Recommended** for people | Short-lived credentials, no long-term keys on disk |
| **IAM user with access keys** | Quick labs only | Long-term keys: create with minimal rights, rotate, delete after the lab, never commit |
| **Environment variables** | CI systems, temporary use | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| **Roles and OIDC** | Pipelines | No stored keys at all |

**SSO setup (recommended)**

```powershell
aws configure sso                       # prompts: SSO start URL, Region, account, role, profile name (e.g. lab)
aws sso login --profile lab
aws sts get-caller-identity --profile lab
$env:AWS_PROFILE = "lab"                # use the profile for this terminal session
```

**Access keys for a lab (if you cannot use SSO)**

```powershell
aws configure --profile lab             # access key ID, secret, default Region, output format
aws sts get-caller-identity --profile lab
```

Credentials are stored in `%USERPROFILE%\.aws\credentials` and settings in `%USERPROFILE%\.aws\config`. **Never copy them into Terraform files, prompts or Git.**

**Provider block**

```hcl
provider "aws" {
  region  = var.region
  profile = var.aws_profile        # for example "lab"

  default_tags {
    tags = var.tags                # applied to all supported resources
  }
}
```

**Permissions.** For a throw-away lab account you can start with broad rights, but a good habit is a permission set that covers **only the services you use** (for example S3, EC2, VPC, IAM for roles). Every AI-generated IAM policy should be reviewed for wildcards.

| Problem | Cause / fix |
|---|---|
| `No valid credential sources found` | No profile or keys: set `AWS_PROFILE` or `profile`, check `aws sts get-caller-identity` |
| `ExpiredToken` or SSO errors | The SSO session ended: `aws sso login --profile lab` |
| `AccessDenied` / `UnauthorizedOperation` | The role lacks permissions for that action |
| Resources appear in an unexpected place | Wrong Region or wrong account: check `region` and the caller identity |

### 4.10 Create AWS Services Using Code

A first real deployment: an **S3 bucket with secure defaults** and a **small EC2 instance** reachable through **Session Manager** (no SSH port). Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

variable "region" {
  type    = string
  default = "eu-central-1"
}

variable "aws_profile" {
  type    = string
  default = "lab"
}

variable "tags" {
  type = map(string)
  default = {
    Project     = "ai-terraform-lab"
    Environment = "lab"
    Owner       = "me"
    ManagedBy   = "terraform"
  }
}

provider "aws" {
  region  = var.region
  profile = var.aws_profile
  default_tags { tags = var.tags }
}

data "aws_caller_identity" "current" {}

# ---------- S3 bucket with secure defaults ----------
resource "aws_s3_bucket" "data" {
  bucket = "ai-tf-lab-${data.aws_caller_identity.current.account_id}-${var.region}"
}

resource "aws_s3_bucket_public_access_block" "data" {
  bucket                  = aws_s3_bucket.data.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id
  versioning_configuration {
    status = "Enabled"
  }
}

# ---------- EC2 instance reachable through SSM ----------
data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

data "aws_iam_policy_document" "ec2_assume" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "ssm" {
  name               = "ai-tf-lab-ssm"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume.json
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.ssm.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "ssm" {
  name = "ai-tf-lab-ssm"
  role = aws_iam_role.ssm.name
}

resource "aws_instance" "demo" {
  ami                  = data.aws_ssm_parameter.al2023.value
  instance_type        = "t3.micro"
  subnet_id            = data.aws_subnets.default.ids[0]
  iam_instance_profile = aws_iam_instance_profile.ssm.name

  metadata_options {
    http_tokens = "required"         # IMDSv2 only
  }

  root_block_device {
    encrypted   = true
    volume_size = 8
  }

  tags = { Name = "ai-tf-lab" }
}

output "bucket_name" {
  value = aws_s3_bucket.data.id
}

output "instance_id" {
  value = aws_instance.demo.id
}
```

```powershell
aws sso login --profile lab                  # if you use SSO
terraform init
terraform fmt
terraform validate
terraform plan -out=tfplan                   # read it: only "+ create" expected
terraform apply tfplan

aws s3 ls --profile lab
aws ec2 describe-instances --instance-ids <instance-id> --profile lab --query "Reservations[].Instances[].State.Name"
aws ssm start-session --target <instance-id> --profile lab      # needs the Session Manager plugin

terraform destroy                            # clean up (versioned buckets must be empty first)
```

Notes:

- The default VPC may not exist in every account. In that case create a small VPC (Chapter 5) or pick another Region.
- Which instance types are free-tier eligible depends on your account and Region (the console marks them). A public IPv4 address on the instance is billed per hour.
- A bucket with **versioning** and objects must be emptied (including versions) before it can be deleted. For a lab you can add `force_destroy = true` on the bucket.

**Exercise for the AI.** Ask Copilot to generate this configuration from a **constraint prompt** (Chapter 3), then compare it with the reference above. Check for: provider version, tags, encryption, public access block, IMDSv2, no hard-coded IDs, and an output for each created object. Feed every difference back as a refinement.

---

## Chapter 5: AI-Driven IaC Workflow

### 5.1 Building and Refining Cloud Resources (Networking, Compute, Databases)

Build in **layers**, one prompt per layer, and verify each layer before you add the next. Always give the AI the **output of the previous layer** (names, outputs) so it can reference real resources instead of inventing IDs.

```text
Layer 1: Networking   ->  Layer 2: Compute   ->  Layer 3: Database
validate + plan           validate + plan         validate + plan + review
```

**Layer 1: Networking**

> "Act as a senior AWS architect. Write Terraform (AWS provider ~> 6.0) for a VPC with CIDR from a variable, two public and two private subnets in two AZs (use `for_each` and `cidrsubnet`), an internet gateway, one NAT gateway in the first public subnet, and route tables. Subnets must not assign public IPs automatically. Tag everything with `var.tags`. Return `network.tf`, and list the outputs you create."

```hcl
variable "name"     { type = string }
variable "vpc_cidr" { type = string }
variable "tags"     { type = map(string) }

data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs             = slice(data.aws_availability_zones.available.names, 0, 2)
  public_subnets  = { for i, az in local.azs : az => cidrsubnet(var.vpc_cidr, 8, i) }
  private_subnets = { for i, az in local.azs : az => cidrsubnet(var.vpc_cidr, 8, i + 10) }
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = merge(var.tags, { Name = "${var.name}-vpc" })
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.main.id
  tags   = merge(var.tags, { Name = "${var.name}-igw" })
}

resource "aws_subnet" "public" {
  for_each                = local.public_subnets
  vpc_id                  = aws_vpc.main.id
  availability_zone       = each.key
  cidr_block              = each.value
  map_public_ip_on_launch = false
  tags                    = merge(var.tags, { Name = "${var.name}-public-${each.key}", Tier = "public" })
}

resource "aws_subnet" "private" {
  for_each          = local.private_subnets
  vpc_id            = aws_vpc.main.id
  availability_zone = each.key
  cidr_block        = each.value
  tags              = merge(var.tags, { Name = "${var.name}-private-${each.key}", Tier = "private" })
}

resource "aws_eip" "nat" {
  domain = "vpc"
  tags   = merge(var.tags, { Name = "${var.name}-nat-eip" })
}

resource "aws_nat_gateway" "this" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[local.azs[0]].id
  tags          = merge(var.tags, { Name = "${var.name}-nat" })
  depends_on    = [aws_internet_gateway.this]
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
  tags = merge(var.tags, { Name = "${var.name}-public" })
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.this.id
  }
  tags = merge(var.tags, { Name = "${var.name}-private" })
}

resource "aws_route_table_association" "public" {
  for_each       = aws_subnet.public
  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  for_each       = aws_subnet.private
  subnet_id      = each.value.id
  route_table_id = aws_route_table.private.id
}
```

Review points: no hard-coded AZ names, one NAT gateway (cost: note the trade-off against availability), `map_public_ip_on_launch = false`, everything tagged. **Refinement prompt:** "Add VPC flow logs to CloudWatch Logs with 14-day retention. Do not change existing resources."

**Layer 2: Compute**

> "Using the VPC from `network.tf` (reference `aws_vpc.main` and `aws_subnet.private`), add one `t3.micro` EC2 instance in the first private subnet. Latest Amazon Linux 2023 AMI via the SSM public parameter, IMDSv2 required, encrypted root volume, SSM access through an instance profile, no key pair and no inbound rules. Return `compute.tf`."

(Use the instance code from Chapter 4.10 as the base. The instance needs the NAT gateway or VPC endpoints to reach the SSM service.)

**Layer 3: Database**

> "Add a private PostgreSQL RDS instance to the same VPC. It must be reachable only from the application security group on port 5432. Encrypted storage, `manage_master_user_password = true`, 7-day backups, not publicly accessible, deletion protection controlled by a variable, final snapshot behavior controlled by the same variable. Do not hard-code any password. Return `database.tf` and explain each security-related argument."

```hcl
variable "deletion_protection" {
  type    = bool
  default = false          # set true outside the lab
}

resource "aws_security_group" "app" {
  name        = "${var.name}-app"
  description = "Application tier"
  vpc_id      = aws_vpc.main.id
  tags        = merge(var.tags, { Name = "${var.name}-app" })
}

resource "aws_security_group" "db" {
  name        = "${var.name}-db"
  description = "Database tier, reachable from the application tier only"
  vpc_id      = aws_vpc.main.id
  tags        = merge(var.tags, { Name = "${var.name}-db" })
}

resource "aws_vpc_security_group_ingress_rule" "db_from_app" {
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = aws_security_group.app.id
  from_port                    = 5432
  to_port                      = 5432
  ip_protocol                  = "tcp"
}

resource "aws_db_subnet_group" "db" {
  name       = "${var.name}-db"
  subnet_ids = [for s in aws_subnet.private : s.id]
  tags       = var.tags
}

resource "aws_db_instance" "postgres" {
  identifier                  = "${var.name}-pg"
  engine                      = "postgres"
  instance_class              = "db.t4g.micro"
  allocated_storage           = 20
  storage_type                = "gp3"
  storage_encrypted           = true
  db_name                     = "app"
  username                    = "app_admin"
  manage_master_user_password = true          # password stored in Secrets Manager
  db_subnet_group_name        = aws_db_subnet_group.db.name
  vpc_security_group_ids      = [aws_security_group.db.id]
  publicly_accessible         = false
  multi_az                    = false         # true for production
  backup_retention_period     = 7
  auto_minor_version_upgrade  = true
  deletion_protection         = var.deletion_protection
  skip_final_snapshot         = !var.deletion_protection
  final_snapshot_identifier   = var.deletion_protection ? "${var.name}-pg-final" : null
  tags                        = var.tags
}
```

What to verify in a database answer from an AI: **never** a literal password, `publicly_accessible = false`, encryption on, backups on, a security group that allows **only the app tier**, sensible final-snapshot and deletion-protection behavior, and no change that would **replace** the instance when you refine it later (check for `forces replacement` in the plan).

**Refine like this:** after each layer run `terraform validate` and `terraform plan`, commit, and only then add the next layer. If the AI changes earlier resources, say: "Do not modify existing resources. Add only new files."

### 5.2 The Early Days of Infrastructure as Code

Looking back helps you judge what AI changes and what it does not.

| Period | Development |
|---|---|
| **Before IaC** | Servers set up by hand (click, SSH, runbooks), "snowflake servers" that nobody can rebuild |
| **1990s: shell scripts** | Admin scripts automate steps, but are imperative and fragile |
| **1993** | **CFEngine** introduces desired-state configuration |
| **2005-2012** | **Puppet** (2005), **Chef** (2009), **Salt** (2011) and **Ansible** (2012): configuration management with idempotence |
| **2006-2011** | Cloud arrives: AWS EC2 (2006). **AWS CloudFormation** (2011) makes infrastructure itself declarative |
| **2013-2014** | **Docker** (2013) and **Kubernetes** (2014) change application packaging. **Terraform** (2014) offers one declarative tool for many clouds |
| **2018-2019** | Infrastructure in real languages: **Pulumi** (2018), **AWS CDK** |
| **2023** | HashiCorp changes Terraform's license. The community fork **OpenTofu** appears |
| **2025** | IBM completes the acquisition of HashiCorp |
| **2023 onward** | **AI assistants** write, explain and review infrastructure code |

**Lessons that still apply**

- **Declarative, versioned, repeatable** beats manual. Code can be reviewed, tested and rolled back.
- **State and drift** are the hard parts, not syntax.
- Every wave (scripts, config management, IaC, GitOps, now AI) **raised the speed of change**, and with it the need for **guardrails**.
- AI is the next layer on top: it lowers the cost of **writing** code, but the cost of **verifying** it stays the same or grows.

### 5.3 Using AI to Analyze and Debug Infrastructure Plans

A plan can be long and hard to read. AI is good at **summarizing and explaining** it, but you must still read the critical lines.

**Plan symbols**

| Symbol | Meaning |
|---|---|
| `+` | create |
| `~` | update in place |
| `-` | destroy |
| `-/+` | **replace** (destroy and create): look for `# forces replacement` |
| `<=` | read (data source) |

**Workflow**

```powershell
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform show tfplan                       # human-readable plan
terraform show -json tfplan > plan.json     # machine-readable plan
```

**Prompt for plan analysis** (remove account IDs, secrets and personal data first):

> "You are a cautious senior cloud engineer. Below is the output of `terraform plan`. 1) Summarize what will be created, changed and destroyed. 2) List every **destroy or replace** and explain which argument forces it. 3) Rate the risk (low, medium, high) with a reason: downtime, data loss, security, cost. 4) List questions I should ask before applying. Do not suggest running apply."

**Prompt for debugging an error**

> "`terraform plan` fails with the error below. Here is the relevant resource block and the provider version. Explain the cause in two sentences and give the smallest fix. Do not change anything else."

| Error | Typical cause |
|---|---|
| `Unsupported argument` / `Unsupported block type` | Wrong or deprecated argument (often AI-invented), provider version mismatch |
| `Missing required argument` | Required setting missing |
| `Invalid reference` / `Reference to undeclared` | Typo in a resource address or a variable not declared |
| `Cycle` | Resources depend on each other in a loop |
| `Invalid for_each argument` | The keys are not known until apply (they depend on resource attributes). Use values known at plan time |
| `already exists` | The object exists outside Terraform: `import` it or change the name |
| `Error acquiring the state lock` | Another run holds the lock. Check before using `force-unlock` |
| `AccessDenied` / `UnauthorizedOperation` | IAM rights missing, or wrong account or profile |
| `InvalidParameterValue` | Value rejected by the API (size, name, CIDR, engine version) |

**Deeper debugging**

```powershell
$env:TF_LOG = "DEBUG"             # TRACE, DEBUG, INFO, WARN, ERROR
$env:TF_LOG_PATH = "terraform.log"
terraform plan
Remove-Item Env:TF_LOG
```

Logs can contain **sensitive data**. Review and redact before you paste them anywhere.

**Reading checklist before apply:** no unexpected `destroy` or `-/+` on stateful resources (databases, buckets, volumes, keys), no `0.0.0.0/0` that you did not ask for, no wildcard IAM, resource count and instance sizes match your expectation, and the **account and Region** are the right ones.

### 5.4 Transformation Impact Matrices

An **impact matrix** turns a plan (or an AI-proposed change) into a table that humans can review quickly: **what changes, how risky it is, and how to undo it.**

| Resource | Action | What changes | Downtime | Data risk | Security | Cost | Reversible? | Approval |
|---|---|---|---|---|---|---|---|---|
| `aws_s3_bucket_versioning.data` | update | Enable versioning | None | None | Positive | Small increase | Yes (suspend) | Team |
| `aws_security_group_rule.ssh` | destroy | Remove open SSH | None | None | Positive | None | Yes (re-add) | Team |
| `aws_db_instance.postgres` | **replace** | Engine parameter forces new instance | **Yes** | **High** (data loss without snapshot) | Neutral | Double during migration | Only from backup | **Lead and owner** |
| `aws_instance.app` | update | Instance type change | Short restart | None | Neutral | Higher | Yes | Team |

**How to build it automatically**

```powershell
terraform plan -out=tfplan
terraform show -json tfplan | ConvertFrom-Json |
  Select-Object -ExpandProperty resource_changes |
  Where-Object { $_.change.actions -notcontains "no-op" } |
  ForEach-Object { "{0}`t{1}" -f $_.address, ($_.change.actions -join ",") }
```

```bash
# the same with jq on Linux or macOS
terraform show -json tfplan | jq -r '.resource_changes[] | select(.change.actions != ["no-op"]) | [.address, (.change.actions | join(","))] | @tsv'
```

Then let the AI fill in the **qualitative columns**:

> "Here is a list of planned changes (address and actions). For each, fill in these columns: downtime, data risk, security effect, cost effect, reversibility and who should approve. Mark **destroy** and **replace** on stateful resource types (databases, buckets, volumes, KMS keys, DynamoDB tables) as high risk. Output a Markdown table only."

**Rule-based version (policy as code).** A policy can **block** dangerous transformations automatically, for example with OPA and Conftest on the JSON plan:

```rego
package main

import rego.v1

stateful := {"aws_db_instance", "aws_s3_bucket", "aws_dynamodb_table", "aws_ebs_volume", "aws_kms_key"}

deny contains msg if {
  some rc in input.resource_changes
  rc.type in stateful
  "delete" in rc.change.actions
  msg := sprintf("%s (%s) would be deleted or replaced", [rc.address, rc.type])
}
```

```powershell
conftest test plan.json --policy policy
```

Put the filled-in matrix into the **pull request description**. Reviewers then focus on the rows marked high risk.

---

## Chapter 6: Advanced Vibe Coding for DevOps

### 6.1 What Is Vibe Coding?

**Vibe coding** is a style of programming in which you describe what you want in natural language, accept the AI's code with little or no line-by-line reading, and steer by **running the result and giving feedback**. The term was popularized by AI researcher **Andrej Karpathy** in early 2025.

| Style | How you work | Fits infrastructure? |
|---|---|---|
| **Autocomplete** | AI finishes your line, you stay in control | Yes |
| **Chat-assisted** | You ask, review the proposal, paste or apply it | Yes, with review |
| **Agentic** | The AI edits many files and runs commands | Only with guardrails |
| **Pure "vibes"** | You accept without understanding | **No** for anything that touches real environments |

For **application prototypes** vibe coding can be fine. For **infrastructure** the consequences are different: a wrong line can **delete a database, expose data or cost money**. Advanced vibe coding for DevOps means keeping the **speed** while adding **intent, structure and guardrails**.

**Rules for vibe coding infrastructure**

1. Work in a **sandbox account**. Never let an experiment point at production.
2. Let the AI **plan and propose**. **Humans approve and apply.**
3. Keep **small steps** under version control.
4. Make **tools** (validation, scanners, policy) the judge, not the AI's confidence.
5. If you cannot explain a resource, **do not apply it**.

### 6.2 Intent-Driven Infrastructure Design

Instead of describing **resources**, describe the **intent**: what the system must achieve and under which limits. Let the AI propose the design, then you decide.

Keep an **intent file** in the repository, for example `INTENT.md`:

```markdown
# Intent: Customer portal (production)

## Goal
Serve a web application to about 5,000 daily users in the EU.

## Requirements
- Availability target: 99.9 %
- Data residency: EU only (eu-central-1, eu-west-1)
- Data: customer data in PostgreSQL, must be encrypted and backed up

## Constraints
- Monthly budget: 400 EUR
- No public database, no public buckets
- Everything tagged (Project, Environment, Owner, CostCenter)
- Changes only through pull requests and CI

## Out of scope
- Multi-Region failover (phase 2)
```

**Prompt from intent to design:**

> "Read `INTENT.md`. Propose **two** architectures on AWS that meet the requirements. For each give a short diagram description, the main services, estimated monthly cost drivers, risks and what would have to change for phase 2. Recommend one and say why. Do not write Terraform yet."

Then continue step by step: **decision** (you choose) → **ADR** (write the decision down) → **code** for one component at a time → **checks** → **plan**.

An **Architecture Decision Record (ADR)** keeps the reasoning with the code:

```markdown
# ADR-004: Use RDS PostgreSQL (Single-AZ) in phase 1
Status: accepted
Context: 99.9 % target and 400 EUR budget.
Decision: Single-AZ RDS with 7-day backups, Multi-AZ planned for phase 2.
Consequences: Longer recovery time after an AZ failure; lower cost now.
```

**Traceability:** every important resource should map back to a line in the intent. If you find resources in the plan that no requirement explains, ask why they are there.

### 6.3 Conversational Architecture Evolution

Real architectures grow in steps. A conversation with an assistant is a good way to **evolve** them, if you manage it well.

**Example evolution**

```text
Step 1: "A single-AZ web app: one EC2 instance, one RDS, one S3 bucket."
Step 2: "Make the web tier highly available: Auto Scaling group in two AZs behind an Application Load Balancer."
Step 3: "Add HTTPS with an ACM certificate and redirect HTTP to HTTPS."
Step 4: "Move the instances to private subnets and add a NAT gateway. Show the cost impact."
Step 5: "Enable Multi-AZ for the database. Show which resources are replaced and which are updated in place."
```

**Practices**

| Practice | Why |
|---|---|
| **One change per branch and chat** | Keeps context small and the diff reviewable |
| **Start every step by attaching current files** | The AI works from the truth, not from memory of earlier messages |
| **Ask for a plan summary after each step** | "What will be created, changed and destroyed?" |
| **Ask for the impact before the code** | "Which existing resources would this change or replace?" |
| **Record decisions** | Update the ADRs and `INTENT.md` |
| **Ask for a diagram** | "Describe the current architecture as a Mermaid diagram" and compare it with your mental model |
| **Reset on drift** | If the AI starts contradicting earlier decisions, start a new chat and restate the constraints |

A strong question at every step is: **"What could go wrong with this change, and how would we roll it back?"**

### 6.4 AI-Assisted Refactoring

Refactoring means **changing the structure without changing the behavior**. In Terraform the proof of a correct refactor is simple and strict:

> **After a pure refactoring, `terraform plan` must show "No changes".**

If the plan shows changes, either the refactor altered behavior or Terraform thinks resources were renamed (and would destroy and recreate them).

**Common refactorings**

| Refactoring | Technique |
|---|---|
| Rename a resource | A **`moved`** block |
| `count` to `for_each` | `moved` blocks that map each index to a key |
| Extract a module | `moved` blocks from root addresses to `module.x.…` addresses |
| Adopt an existing resource | An **`import`** block (Terraform 1.5 or later) |
| Remove duplication | Variables, `locals`, `for_each`, modules |
| Add validation | `validation` blocks on variables |
| Pin versions | `required_version` and `required_providers` |

```hcl
# count -> for_each without destroying anything
moved {
  from = aws_subnet.private[0]
  to   = aws_subnet.private["eu-central-1a"]
}

moved {
  from = aws_subnet.private[1]
  to   = aws_subnet.private["eu-central-1b"]
}

# adopt an existing bucket into state
import {
  to = aws_s3_bucket.logs
  id = "existing-bucket-name"
}
```

```powershell
terraform plan -generate-config-out=generated.tf   # draft HCL for imported resources (review it carefully)
terraform state mv aws_instance.web aws_instance.app   # last resort, back up the state first
```

Prefer **`moved` blocks** over `terraform state mv`, because they live in code and are reviewed.

**Variable validation example**

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"
  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "environment must be dev, test or prod."
  }
}
```

**A test for a guardrail** (Terraform 1.6 or later). File `security.tftest.hcl`:

```hcl
run "bucket_blocks_public_policy" {
  command = plan

  assert {
    condition     = aws_s3_bucket_public_access_block.data.block_public_policy == true
    error_message = "Public bucket policies must be blocked."
  }
}
```

```powershell
terraform test
```

**Safe prompt for refactoring**

> "Refactor `network.tf` to use `for_each` instead of `count`. **Behavior must not change.** Add `moved` blocks so no resource is destroyed. Do not change any argument values. Explain each change in one line. I will verify with `terraform plan` and expect 'No changes'."

**Never combine refactoring with functional changes** in one step. Do the refactor first (zero-diff plan), then the improvements (security fixes, new features) in a separate commit, so each plan can be understood.

### 6.5 Guardrails and Validation Before Production

Guardrails are the **layers of automatic checks and human approvals** that stand between an AI draft and production. No single layer is enough.

| Layer | Tool or practice | Catches |
|---|---|---|
| **1. Editor and assistant** | `.github/copilot-instructions.md`, path instructions, Terraform MCP server | Wrong conventions and outdated syntax before the code is written |
| **2. Formatting and syntax** | `terraform fmt -check`, `terraform validate` | Syntax errors, bad references |
| **3. Linting** | **TFLint** (with the AWS ruleset) | Invalid instance types, deprecated syntax, naming rules |
| **4. Security scanning** | **Trivy** (`trivy config .`; it absorbed tfsec), **Checkov** | Open security groups, public buckets, unencrypted storage, wildcard IAM |
| **5. Policy as code** | **OPA/Conftest**, **Sentinel** (HCP Terraform) | Company rules (allowed Regions, required tags, no deletion of stateful resources) |
| **6. Cost** | **Infracost**, AWS Budgets | Cost surprises before apply |
| **7. Tests** | `terraform test` | Regressions in important behavior |
| **8. The plan** | `terraform plan -out`, impact matrix | Unintended changes |
| **9. Human review** | Pull request, **CODEOWNERS**, branch protection, approval gates | Everything the tools miss |
| **10. Controlled apply** | Apply **only from CI** after approval, non-production first, state locking, `prevent_destroy`, deletion protection | Accidents and unauthorized changes |
| **11. Runtime safety nets** | Backups, versioning, Config rules, CloudTrail, GuardDuty | Damage that slips through |

**Example CI workflow** (GitHub Actions; pin action versions or commit hashes in your own repositories, and use OIDC instead of stored keys for any step that needs AWS credentials):

```yaml
name: terraform-checks
on:
  pull_request:

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform fmt -check -recursive
      - run: terraform init -backend=false
      - run: terraform validate
      - uses: terraform-linters/setup-tflint@v4
      - run: tflint --init && tflint
      - run: pip install checkov && checkov -d . --quiet
```

Locally, the same checks run in seconds:

```powershell
terraform fmt -check -recursive
terraform validate
tflint --init; tflint
trivy config .
checkov -d .
infracost breakdown --path .
```

**Guardrails specific to AI**

| Guardrail | Detail |
|---|---|
| **Least privilege for the assistant** | Give AI tools **read-only** access, or none. The agent must not be able to run `apply` or `destroy` |
| **Manual approval of tool calls** | Do not auto-approve terminal commands or MCP tools |
| **No secrets in context** | Keep `.tfvars` with secrets and state files out of prompts. Use content exclusion where available |
| **Trusted tools only** | Review MCP servers and extensions before you install them. External text can contain hidden instructions |
| **Human owner for every change** | Someone must be able to explain and defend each line in the pull request |
| **Traceability** | Mark AI-assisted commits (for example a commit trailer) so reviewers know to look harder |
| **Separate accounts** | Dev, test and prod in different accounts, and different credentials for each |
| **State protection** | Remote backend with locking and encryption. Recent Terraform versions support locking in S3 itself (check the backend documentation) |
| **Destroy protection** | `lifecycle { prevent_destroy = true }` on critical resources, plus service-level deletion protection |
| **No `-auto-approve` outside automation** | And even in automation only after a reviewed plan |

**Pre-production checklist**

- [ ] `fmt`, `validate`, linter and security scan are clean (or every finding is explained)
- [ ] The plan was read, and **destroy/replace** lines are understood
- [ ] The impact matrix is in the pull request
- [ ] Policy checks passed, and the cost estimate is acceptable
- [ ] Applied in a **non-production** environment first
- [ ] A rollback or recovery path exists (backups, previous commit)
- [ ] A human other than the author approved

### 6.6 Activity: Refactor Existing IaC Using AI

**Starting point:** a messy configuration (hard-coded values, copy-and-paste, an open security group, no tags):

```hcl
resource "aws_security_group" "web1" {
  name   = "web1"
  vpc_id = "vpc-0abc1234"
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  count                  = 2
  ami                    = "ami-0123456789abcdef0"
  instance_type          = "t3.large"
  subnet_id              = "subnet-0abc1234"
  vpc_security_group_ids = [aws_security_group.web1.id]
}

resource "aws_s3_bucket" "logs" {
  bucket = "my-logs-bucket"
  acl    = "public-read"
}
```

**Procedure**

1. **Baseline.** Make sure `terraform plan` shows **No changes** against the current state. Commit this as the starting point.
2. **Review only, no edits.**

   > "Review these Terraform files. List problems by category (security, reliability, cost, maintainability) and severity, with the resource and the reason. **Do not change any code.**"

   Expected findings: SSH open to the world, hard-coded VPC/subnet/AMI IDs, no tags, `count` instead of `for_each`, oversized instance type, deprecated `acl` argument and a public bucket, no encryption or versioning, no variables, no provider and version pinning.

3. **Decide** which findings you will fix and in which order. Separate **behavior-preserving refactors** from **behavior-changing fixes**.
4. **Refactor step 1 (zero diff):** variables and `locals`, tags via provider `default_tags`, `count` to `for_each` with `moved` blocks, provider and version pinning.

   > "Refactor with **no behavior change**: introduce variables for VPC ID, subnet ID and AMI ID, replace `count` with `for_each` keyed by `web-1` and `web-2`, add `moved` blocks so nothing is recreated, and pin provider versions. Show only changed files."

   Check: `terraform plan` must say **No changes**.
5. **Fix step 2 (intended changes, separate commit):** restrict or remove SSH (use SSM), enforce IMDSv2, encrypt volumes, replace the legacy bucket ACL with a public access block, encryption and versioning, right-size the instance type, add tags.

   > "Now fix security issues 1 to 4. Replace the open SSH rule with no inbound rule and SSM access, remove the public ACL and add a public access block, enable bucket encryption and versioning. List which resources will be updated in place and which will be replaced."

   Check: the plan shows **only** the intended changes. Build the **impact matrix** (Chapter 5.4).
6. **Validate:** `terraform fmt`, `validate`, TFLint, Trivy/Checkov, optional Infracost.
7. **Review:** ask a **different model** to review the final diff against your constraints.
8. **Document:** let the AI draft the pull request description (summary, impact matrix, risks, rollback) and **you edit it**.

   > "Write a pull request description for these two commits: what changed, impact matrix, risks, how to roll back, and how I tested."

**What you should learn from the exercise:** the AI is fast at finding issues and drafting changes, but the **zero-diff rule**, the **plan** and the **scanners** are what make the result trustworthy.

---

## Chapter 7: Summary, Prompt Library and Checklists

### 7.1 The Ten Rules

1. **You are accountable, not the AI.** Understand every line you apply.
2. **Ground the model.** Give it current documentation (Terraform MCP server, provider docs) and your real files.
3. **State constraints explicitly** (versions, security, naming, cost, scope) and keep them in an instructions file.
4. **Work in small steps** and commit after each working step.
5. **Let tools be the judge:** `fmt`, `validate`, linter, security scanner, policy, tests.
6. **Always read the plan.** Look for `destroy` and `-/+` on stateful resources.
7. **Refactor with a zero-diff plan.** Keep refactoring and functional changes in separate commits.
8. **Least privilege for people and for the assistant.** No auto-approved `apply`. No secrets in prompts.
9. **Non-production first**, human approval, state locking, deletion protection and backups.
10. **Document the intent and decisions** (`INTENT.md`, ADRs) so the reasoning survives.

### 7.2 Prompt Library

Copy these templates and fill in the brackets.

**1. New resource with constraints**

> "Act as a senior [AWS] cloud engineer. Write Terraform ([provider and version]) for [resource description] in Region [region]. Constraints: [versions], tags from `var.tags`, names `<project>-<env>-<component>`, encryption at rest, no public access, least-privilege IAM, no hard-coded IDs or secrets, variables with types and descriptions. Return only HCL in files [file names], then a list of assumptions."

**2. Architecture options (no code)**

> "Read [INTENT.md]. Propose two architectures that meet the requirements. For each: main services, estimated cost drivers, risks, operational effort. Recommend one. Do not write code."

**3. Review only**

> "Act as a strict reviewer for security, reliability, cost and maintainability. Review the attached Terraform. List findings by severity with file, resource and reason. **Do not change code.**"

**4. Explain a plan**

> "Below is a `terraform plan` (secrets removed). Summarize what is created, changed and destroyed. List every destroy or replace and the argument that forces it. Rate the risk and list questions to ask before applying. Do not suggest running apply."

**5. Fix an error with the smallest change**

> "This error occurs in `terraform [command]`: [error]. Here is the relevant code and the provider version. Explain the cause in two sentences. Give the smallest fix as a diff. Change nothing else."

**6. Safe refactoring**

> "Refactor [file] to [goal]. Behavior must not change. Add `moved` blocks so nothing is recreated. Do not change argument values. Explain each change in one line. I will check that `terraform plan` shows no changes."

**7. Impact matrix**

> "Below is the list of planned changes (address and actions). Produce a Markdown table with columns: resource, action, what changes, downtime, data risk, security effect, cost effect, reversible, approver. Mark destroy or replace on stateful resources as high risk."

**8. Security hardening**

> "Harden the attached configuration to meet: [CIS controls / company rules]. For each change list the resource, why, and whether it is an in-place update or a replacement. Keep changes minimal. Return a diff."

**9. Pull request description**

> "Write a pull request description for this diff: summary, impact matrix, risks, test evidence (I will add outputs), rollback plan. Keep it under 300 words."

**10. Module extraction**

> "Extract the resources [list] into a reusable module `modules/[name]` with typed variables, outputs and a README. Add `moved` blocks. The root plan must show no changes."

### 7.3 Common Failure Patterns and Fixes

| Pattern | Symptom | Fix |
|---|---|---|
| **Hallucinated argument** | `Unsupported argument` | Check the provider docs or the MCP server, ask for the minimal fix |
| **Outdated resource syntax** | Deprecation warnings, wrong S3 arguments | Pin the provider, request code for the current major version |
| **Over-wide scope** | The AI rewrites files you did not mention | Say "change only X" and ask for a diff |
| **Wandering conversation** | The AI forgets constraints | New chat, attach files, restate constraints, use an instructions file |
| **Insecure default** | `0.0.0.0/0`, public bucket, unencrypted storage | Constraint prompt, scanners, policy as code |
| **Silent replacement** | `-/+` appears after a harmless-looking change | Read `forces replacement`, revert or plan a migration |
| **Wildcard IAM** | `"Action": "*"` | Demand specific actions and resources, review with Access Analyzer |
| **Secrets in code or prompt** | Passwords in HCL | Secrets manager, `sensitive` values, secret scanning |
| **Cost surprise** | NAT per AZ, large instances | Cost estimate, explicit limits, budgets |
| **Copy of old code** | Different run gives different style | Few-shot examples from your repository |

### 7.4 Command Cheat Sheet

**Terraform**

| Task | Command |
|---|---|
| Initialize | `terraform init` |
| Format and check | `terraform fmt -check -recursive` |
| Validate | `terraform validate` |
| Plan to a file | `terraform plan -out=tfplan` |
| Read a plan | `terraform show tfplan` / `terraform show -json tfplan` |
| Apply the saved plan | `terraform apply tfplan` |
| Destroy | `terraform destroy` |
| Outputs and state | `terraform output`, `terraform state list`, `terraform state show <addr>` |
| Tests | `terraform test` |
| Debug logging (PowerShell) | `$env:TF_LOG="DEBUG"; $env:TF_LOG_PATH="terraform.log"` |
| Draft config for import | `terraform plan -generate-config-out=generated.tf` |

**Quality and security**

| Tool | Command |
|---|---|
| TFLint | `tflint --init; tflint` |
| Trivy | `trivy config .` |
| Checkov | `checkov -d .` |
| Conftest | `conftest test plan.json --policy policy` |
| Infracost | `infracost breakdown --path .` |

**AWS CLI**

| Task | Command |
|---|---|
| Configure SSO | `aws configure sso` then `aws sso login --profile lab` |
| Who am I? | `aws sts get-caller-identity --profile lab` |
| List buckets | `aws s3 ls --profile lab` |
| Start a Session Manager shell | `aws ssm start-session --target <instance-id> --profile lab` |

**Windows**

| Task | Command |
|---|---|
| Install Terraform | `winget install --id HashiCorp.Terraform` |
| Install AWS CLI | `winget install --id Amazon.AWSCLI` |
| Install the VS Code extension | `code --install-extension hashicorp.terraform` |

### 7.5 Before You Apply Anything: The Final Checklist

- [ ] I can explain every resource in the plan.
- [ ] No secrets in code, prompts, state files shared with others, or Git history.
- [ ] Provider and Terraform versions are pinned.
- [ ] `fmt`, `validate`, linter and security scan passed.
- [ ] I read the plan, and I know about every destroy and replace.
- [ ] Region and account are the right ones (`aws sts get-caller-identity`).
- [ ] A budget alert exists.
- [ ] I tried it in a **non-production** environment first.
- [ ] Another person reviewed and approved (for production).
- [ ] I know how to roll back or recover.

### 7.6 Closing Thoughts

AI changes **how fast you can write** infrastructure code. It does not change **what makes infrastructure safe**: clear intent, small reviewable changes, automated checks, a read plan, least privilege and human accountability. Use the assistant for drafting, explaining, reviewing and refactoring, and let validation and people decide what reaches production.

---


{% endraw %}
