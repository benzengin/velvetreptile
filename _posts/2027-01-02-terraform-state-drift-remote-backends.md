---
title: "Terraform State, Drift & Remote Backends: A Practical Guide"
date: 2027-01-02 09:00:00 +0100
categories: [Tech, Terraform]
tags: [terraform, iac, state, drift, aws, devops]
toc: true
---
{% raw %}
Terraform is easy until the state file becomes the problem. In every real project, sooner or later you hit one of these: state is locked, state has drifted, or state is on someone's laptop.

This guide covers the three things that matter most in production: remote backends, drift detection, and state operations.

---

## 1. Remote Backends: Why Local State Is a Liability

Local state means one person holds the truth. That breaks down with a team, and it breaks down completely in CI/CD.

A remote backend solves three problems:

- **Locking** – prevents two people from applying at the same time
- **Shared state** – everyone sees the same truth
- **Durability** – state survives a laptop loss

For AWS, the standard pattern is S3 + DynamoDB locking:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/network/terraform.tfstate"
    region         = "eu-central-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

Create the lock table once:

```hcl
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

**Takeaway:** If your state is local, you do not have a team workflow. You have a single point of failure.

---

## 2. Drift: When Reality Diverges from Code

Drift is when someone changes infrastructure outside Terraform – a manual console change, a hotfix, an emergency.

Terraform detects drift on `terraform plan`:

```bash
terraform plan
```

You will see resources marked for update or replacement even though you did not change the code.

**How to handle drift:**

1. **Inspect before acting.** Run `terraform plan` and read the diff carefully.
2. **Decide: revert or adopt.** Either apply Terraform to bring reality back, or update the code to match reality.
3. **Document the decision.** Drift is not always a mistake – sometimes it is a legitimate emergency change that should be codified.

**Takeaway:** Drift is a signal, not a failure. Read the plan before you apply.

---

## 3. `terraform import`: Bringing Existing Resources Under Management

When a resource exists but is not in state, you can import it:

```bash
terraform import aws_s3_bucket.existing my-existing-bucket
```

Then write the matching resource block in your configuration. Terraform will not generate the code for you – you write it, then import, then plan to verify no diff.

**Takeaway:** Import is a bridge, not a solution. Always follow with a plan that shows no changes.

---

## 4. `prevent_destroy`: Protecting Critical Resources

For databases, S3 buckets with data, and IAM roles, add a lifecycle rule:

```hcl
resource "aws_db_instance" "prod" {
  # ...
  lifecycle {
    prevent_destroy = true
  }
}
```

If someone tries to destroy the resource, Terraform refuses.

**Takeaway:** `prevent_destroy` is not paranoia. It is a cheap safeguard against catastrophic mistakes.

---

## 5. Workspaces vs. Directories

- **Workspaces** – same configuration, multiple state files. Good for simple environments.
- **Directories** – separate configurations per environment. Good for complex setups with different requirements.

Do not mix both in one project. Pick one and be consistent.

**Takeaway:** The choice matters less than the consistency.

---

## Final Thoughts

Terraform state is the heart of your infrastructure. Treat it like production data: remote, locked, encrypted, and backed up.

Drift is inevitable. The question is whether you detect it before it becomes an incident.

**What is your most important Terraform lesson? Have you ever had a state file disaster?**
{% endraw %}
