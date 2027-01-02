---
title: "AWS IAM Least Privilege in Practice: Roles, Policies & Boundaries"
date: 2027-01-02 09:00:00 +0100
categories: [Tech, AWS, Security]
tags: [aws, iam, security, least-privilege, devops]
toc: true
---
{% raw %}
IAM is the first service you learn in AWS and the one you never stop learning. The exam asks about Users, Groups, Roles, and Policies. Production asks a harder question: **who can do what, and why?**

This guide covers IAM least privilege in practice – roles, policies, permission boundaries, and the mistakes that cause incidents.

---

## 1. Roles vs. Users: The Default Should Be Roles

- **Users** – long-term credentials. Necessary for humans, dangerous for applications.
- **Roles** – temporary credentials, assumed by services or external identities.

If an application needs S3 access, do not create an IAM user with keys. Attach a role to the compute resource (EC2, EKS, Lambda).

**Takeaway:** Hardcoded access keys are a liability. Roles are the default.

---

## 2. Policy Structure: What Actually Matters

A policy has four core elements:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": {
    "StringEquals": {
      "aws:PrincipalTag/env": "prod"
    }
  }
}
```

- **Effect** – Allow or Deny
- **Action** – what operation
- **Resource** – which resource
- **Condition** – under what circumstances

Explicit Deny always overrides Allow. That is the most important rule in IAM.

**Takeaway:** Deny wins. Design your policies with that in mind.

---

## 3. Least Privilege: Start Narrow, Expand Deliberately

The principle is simple: grant only what is needed. In practice:

1. Start with **no permissions**.
2. Add the minimum required for the workload.
3. Test.
4. Expand only when something fails.

Do not start with `AdministratorAccess` and narrow later. That is how permissions accumulate and never get removed.

**Takeaway:** Least privilege is a process, not a one-time configuration.

---

## 4. Permission Boundaries: The Guardrail

A permission boundary sets the maximum permissions an identity can have, regardless of attached policies.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*", "dynamodb:*"],
      "Resource": "*"
    }
  ]
}
```

Attach it to a role or user. Even if an administrator attaches `AdministratorAccess`, the boundary still limits what is possible.

**Takeaway:** Permission boundaries are for delegation – give teams freedom within a safe perimeter.

---

## 5. Service Control Policies (SCPs): Organization-Level Guardrails

In AWS Organizations, SCPs define the maximum permissions for all accounts in an OU.

Example: deny deletion of CloudTrail logs across all accounts:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "cloudtrail:DeleteTrail",
      "Resource": "*"
    }
  ]
}
```

SCPs do not grant permissions – they only limit them.

**Takeaway:** SCPs are the organization-level safety net. Use them for non-negotiable rules.

---

## 6. Common IAM Mistakes

- **Root account used for daily work** – never.
- **Access keys in code or CI** – use roles and OIDC.
- **`*` in Resource** – scope to specific ARNs.
- **No MFA on console users** – enable it.
- **Unused roles and users** – audit and remove.
- **No Access Analyzer** – enable it to find public and cross-account access.

**Takeaway:** IAM hygiene is continuous. Audit regularly.

---

## Final Thoughts

IAM is not a checkbox. It is the security foundation of everything you run in AWS. Roles over users, narrow policies, boundaries for delegation, SCPs for guardrails.

**What is your biggest IAM challenge? Have you ever had an IAM misconfiguration that caused an incident?**
{% endraw %}
