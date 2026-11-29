
---
title: "AWS SAA in Practice: IAM – The Foundation of Everything"
date: 2026-11-30 10:00:00 +0100
categories: [Tech, AWS]
---

When preparing for the AWS Certified Solutions Architect – Associate (SAA-C03) exam, it’s tempting to jump straight into EC2, S3, or Lambda. But after 13 years in DevOps projects, I can tell you: **if you don’t understand IAM, you don’t understand AWS.**

IAM (Identity and Access Management) is the service that controls *who* can do *what* in your AWS account. It’s the first line of defense – and the most common source of misconfigurations.

Here are the core concepts you must master for the exam (and for real-world projects):

## 1. The Four Pillars of IAM

- **Users:** Individual identities (people or applications) with long-term credentials.
- **Groups:** Collections of users. Policies attached to a group apply to all members.
- **Roles:** Temporary identities assumed by AWS services or external users. No long-term credentials – this is the secure way to grant access.
- **Policies:** JSON documents that define permissions. They specify *who* can perform *which actions* on *which resources*.

**Exam Tip:** If a question asks for the most secure way to grant an EC2 instance access to S3, the answer is almost always an **IAM Role** – not an access key.

## 2. Least Privilege – The Golden Rule

The principle of least privilege means granting only the permissions required to perform a task. In practice:
- Never use the Root Account for daily tasks.
- Create specific users with limited permissions.
- Use IAM Roles for services instead of embedding credentials in code.

**Real-world example:** In a recent project, we found an application with `AdministratorAccess` attached to its EC2 role. We narrowed it down to only the specific S3 bucket and DynamoDB table it needed. The risk reduction was enormous.

## 3. MFA is Non-Negotiable

Multi-Factor Authentication (MFA) should be enabled for the Root Account and for all IAM users with console access. AWS supports virtual MFA devices, hardware keys, and even passkeys. For the exam, remember: **MFA adds a layer of security even if passwords are compromised.**

## 4. Policy Structure – What You Need to Know

A policy is a JSON document with `Effect` (Allow/Deny), `Action` (e.g., `s3:GetObject`), `Resource` (e.g., a specific bucket ARN), and optionally `Condition`. 

**Exam Tip:** Explicit Deny always overrides Allow. If a user has an Allow policy but an SCP (Service Control Policy) or a bucket policy explicitly Denies an action, the Deny wins.

## My Key Learning

IAM is not a “set and forget” service. It’s a continuous process of reviewing permissions, rotating credentials, and applying the principle of least privilege. For the SAA exam, focus on the difference between Users, Roles, and Policies – and remember that Roles are almost always the right answer for service-to-service access.

What’s your biggest challenge with IAM? Have you ever had an IAM misconfiguration that caused a security issue?
