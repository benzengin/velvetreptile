---
title: "AWS Core Services and Infrastructure: A Hands-On Guide (IAM, EC2, VPC, S3)"
date: 2026-12-15
tags: [aws, iam, ec2, vpc, s3, static-website, nat-gateway, hands-on, cloud-infrastructure]
---

{% raw %}
# AWS Core Services and Infrastructure: A Hands-On Guide (IAM, EC2, VPC, S3)

These are my notes for the course section **AWS Core Services and Infrastructure** (13 lectures, about 4 hours 20 minutes). The section is hands-on: you create an account, secure it with IAM, launch and use EC2 instances, build a VPC from scratch, and work with S3, including a static website.

Every lecture gets its own section here, in the same order as the course. For each one I add the key concepts, the **console steps**, the matching **AWS CLI commands**, common problems and clean-up steps. A concept-level overview of the same services for the Cloud Practitioner exam is in my separate *AWS Certified Cloud Practitioner (CLF-C02): Complete Study Guide*.

> **Cost warning:** Several resources in this guide cost money while they exist: NAT gateways, Elastic IP addresses, public IPv4 addresses, running EC2 instances and data transfer. Every section ends with a clean-up list. **Delete what you create**, and set a budget alert first.

## Table of Contents

1. [Lecture 1: Creating an AWS Account](#lecture-1-creating-an-aws-account)
2. [Lecture 2: Overview of AWS Services](#lecture-2-overview-of-aws-services)
3. [Lecture 3: Introduction to AWS IAM](#lecture-3-introduction-to-aws-iam)
4. [Lecture 4: Creating IAM Users, Groups and Policies](#lecture-4-creating-iam-users-groups-and-policies)
5. [Lecture 5: Introduction to Amazon EC2, AMIs and Instance Types](#lecture-5-introduction-to-amazon-ec2-amis-and-instance-types)
6. [Lecture 6: Deploying a Website Using EC2](#lecture-6-deploying-a-website-using-ec2)
7. [Lecture 7: AWS VPC Fundamentals](#lecture-7-aws-vpc-fundamentals)
8. [Lecture 8: Understanding AWS Storage and Amazon S3](#lecture-8-understanding-aws-storage-and-amazon-s3)
9. [Lecture 9: AWS VPC Project Overview](#lecture-9-aws-vpc-project-overview)
10. [Lecture 10: AWS VPC Hands-On Project](#lecture-10-aws-vpc-hands-on-project)
11. [Lecture 11: Introduction to AWS Storage and Amazon S3](#lecture-11-introduction-to-aws-storage-and-amazon-s3)
12. [Lecture 12: Creating an S3 Bucket](#lecture-12-creating-an-s3-bucket)
13. [Lecture 13: Static Website Hosting with Amazon S3](#lecture-13-static-website-hosting-with-amazon-s3)
14. [Cheat Sheet and Clean-Up Checklist](#cheat-sheet-and-clean-up-checklist)

---

## Lecture 1: Creating an AWS Account

An **AWS account** is the container for your resources, your billing and your security boundary. The first user you create is the **root user** (the e-mail address you sign up with). It has unrestricted access to everything.

### Steps

1. Open the AWS sign-up page and create an account with an **e-mail address**, a **password** and an **account name**.
2. Enter contact information and a **payment method**. A payment method is required even if you only want to use the free offers.
3. Verify your identity (phone or SMS code).
4. Choose a **support plan**. **Basic** is free and the default.
5. Sign in to the **AWS Management Console** as the root user and select a **Region** in the top-right menu (for example `eu-central-1`, Frankfurt).

### The AWS Free Tier (new accounts since July 2025)

| | Free plan | Paid plan |
|---|---|---|
| Credits | Up to about **200 USD** (about 100 USD at sign-up, up to 100 USD more by trying key services) | The same credits |
| Duration | Up to **6 months** or until the credits are used, whichever comes first | No time limit |
| Charges | None. The account cannot exceed the plan, and some services are limited | Pay-as-you-go after the credits |

Some offers are **always free** (for example a monthly allowance for Lambda and DynamoDB). Read the current rules on the Free Tier page before you rely on them. If a service is blocked on the free plan, upgrade to the paid plan.

### Secure the account immediately

1. **Enable MFA on the root user** (account menu → *Security credentials* → *Assign MFA device*). Use an authenticator app or a passkey/security key.
2. **Do not create access keys for the root user**, and do not use the root user for daily work.
3. Create an **admin identity** for daily work (Lecture 4, or better **IAM Identity Center**).
4. Create a **budget** (*Billing and Cost Management → Budgets*): for example a monthly cost budget of 10 USD with e-mail alerts at 80 % and 100 % of actual and 100 % of forecasted cost.
5. Add **alternate contacts** (billing, operations, security) under *Account*.
6. Optional: set an **account alias** so that users sign in at `https://<alias>.signin.aws.amazon.com/console` instead of using the 12-digit account ID:

```bash
aws iam create-account-alias --account-alias my-lab-account
aws iam list-account-aliases
```

### Root user tasks (use the root user only for these)

Changing the account name, e-mail address or root password, closing the account, changing or cancelling the AWS Support plan, restoring IAM permissions if everybody is locked out, and a few billing and bucket-policy repairs.

### Console basics

| Element | Use |
|---|---|
| **Region selector** | Almost every resource lives in one Region. **Check it before you create anything** |
| **Service search** | `Alt+S` or the search bar |
| **CloudShell** | Browser shell with the CLI and your console credentials |
| **Billing dashboard** | Costs, credits, Free Tier usage |
| **Tag Editor / Resource Groups** | Find resources across Regions by tag |

### Common problems

| Problem | Cause / fix |
|---|---|
| Sign-up asks for a payment method that is rejected | Use a card that supports online payments, or try another one, and contact AWS Support |
| You cannot find a resource you created | Wrong **Region** selected |
| Unexpected charges | Forgotten resources: check *Billing → Bills* and *Cost Explorer*, then delete them |

---

## Lecture 2: Overview of AWS Services

AWS offers more than 200 services. For the core, remember the **categories**:

| Category | Core services | Purpose |
|---|---|---|
| **Compute** | EC2, Lambda, ECS, EKS, Elastic Beanstalk, Lightsail | Run applications |
| **Storage** | S3, EBS, EFS, FSx, Glacier, Storage Gateway | Store data |
| **Networking** | VPC, Route 53, CloudFront, ELB, Direct Connect, VPN | Connect and deliver |
| **Database** | RDS, Aurora, DynamoDB, ElastiCache, Redshift | Store structured data |
| **Security and identity** | IAM, KMS, Secrets Manager, GuardDuty, WAF, Shield | Protect and control access |
| **Management** | CloudWatch, CloudTrail, Config, Systems Manager, CloudFormation | Operate and govern |
| **Integration** | SQS, SNS, EventBridge, API Gateway, Step Functions | Connect applications |
| **Analytics and ML** | Athena, Glue, EMR, Kinesis, SageMaker, Bedrock | Analyze data and build models |
| **Developer tools** | CodeBuild, CodeDeploy, CodePipeline, CodeCommit | CI/CD |

### Where does a service live? (scope)

| Scope | Examples |
|---|---|
| **Global** | IAM, Route 53, CloudFront, AWS Organizations (the console may show "Global") |
| **Regional** | EC2, VPC, RDS, Lambda, S3 (a bucket lives in one Region, but bucket names are globally unique) |
| **Availability Zone** | Subnets, EBS volumes, individual EC2 instances |

### Core ideas of the platform

- **Region:** a geographic area. **Availability Zone (AZ):** one or more isolated data centers in a Region. Use several AZs for high availability.
- **Pay as you go:** you pay for usage, no upfront investment.
- **Shared responsibility:** AWS secures the cloud (data centers, hardware, managed-service software). You secure what you put in the cloud (data, identities, OS patches on EC2, network rules).
- **Everything is an API call.** The console, CLI, SDKs and Terraform all call the same APIs.

### How the course services fit together

```text
You (IAM user/role) --> Console / CLI
   |
   +--> VPC (network)  --> subnets --> EC2 instances (web server)
   |                                      |
   +--> S3 (object storage, static website) <--+
```

---

## Lecture 3: Introduction to AWS IAM

**IAM (Identity and Access Management)** controls **who** can do **what** on **which resources**. IAM is **global** and **free**.

### Authentication vs. authorization

| | Question | Mechanism |
|---|---|---|
| **Authentication** | Who are you? | Password + MFA, access keys, temporary credentials |
| **Authorization** | What may you do? | **Policies** attached to identities or resources |

### IAM building blocks

| Element | Description |
|---|---|
| **Root user** | The account owner, full access. Protect with MFA, avoid daily use |
| **IAM user** | A person or application with long-term credentials (a console password and/or access keys) |
| **IAM group** | A collection of users. Attach policies to the group. Groups cannot contain groups |
| **IAM role** | An identity without long-term credentials. Services (an EC2 instance), other accounts or federated users **assume** it and get **temporary credentials** from STS |
| **Policy** | A JSON document with permissions |
| **MFA** | A second factor for sign-in |
| **Access key** | An ID plus secret for programmatic access (CLI, SDK). Rotate and avoid |

### Policy structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListAndReadOneBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetObject"],
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"]
    }
  ]
}
```

| Element | Meaning |
|---|---|
| `Effect` | `Allow` or `Deny` |
| `Action` | The API operations (`service:Action`, wildcards allowed) |
| `Resource` | The affected resources as ARNs |
| `Condition` | Optional restrictions (IP address, MFA, tags, time, Region) |
| `Principal` | Who (only in resource-based and trust policies) |

### Policy types

| Type | Description |
|---|---|
| **AWS managed** | Created and maintained by AWS (`AdministratorAccess`, `ReadOnlyAccess`, `AmazonS3FullAccess`, `AmazonEC2ReadOnlyAccess`) |
| **Customer managed** | Created by you, reusable, versioned |
| **Inline** | Embedded in one user, group or role. Avoid unless it must live and die with that identity |
| **Resource-based** | Attached to a resource, for example an **S3 bucket policy** |
| **Permissions boundary / SCP** | Set the maximum permissions for an identity or an account |

### Evaluation logic

1. By default everything is **denied** (implicit deny).
2. An **explicit Deny** always wins.
3. Otherwise an **Allow** is needed (in an identity-based or resource-based policy).

### Best practices

1. Lock down the root user (MFA, no access keys).
2. Give people **individual identities**, never share credentials.
3. Use **groups** to assign permissions.
4. Apply **least privilege**: start small and add what is needed.
5. Use **roles** for applications and AWS services (for example an EC2 instance profile) instead of access keys on servers.
6. Require **MFA** and a strong **password policy**. Rotate and delete unused credentials.
7. Prefer **IAM Identity Center** (single sign-on) for workforce access. IAM users are fine for a small lab.
8. Monitor with **CloudTrail**, and review with **IAM Access Analyzer** and the **credential report**.

```bash
aws sts get-caller-identity               # who am I?
aws iam list-users
aws iam list-groups
aws iam list-policies --scope Local       # customer managed policies
aws iam get-account-summary
aws iam generate-credential-report && aws iam get-credential-report --query Content --output text | base64 --decode
```

---

## Lecture 4: Creating IAM Users, Groups and Policies

**Goal:** a group `Developers` with limited rights and a user `alice` who is a member of it. Then a custom policy, and a test of what is allowed and what is denied.

### Step 1: Set an account password policy

Console: *IAM → Account settings → Password policy → Edit*. Typical choices: minimum length 14, require upper and lower case, numbers and symbols, password expiry optional, allow users to change their own password.

```bash
aws iam update-account-password-policy --minimum-password-length 14 \
    --require-symbols --require-numbers --require-uppercase-characters --require-lowercase-characters \
    --allow-users-to-change-password
```

### Step 2: Create a group and attach a policy

Console: *IAM → User groups → Create group* → name `Developers` → attach `AmazonEC2ReadOnlyAccess` and `AmazonS3ReadOnlyAccess`.

```bash
aws iam create-group --group-name Developers
aws iam attach-group-policy --group-name Developers --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess
aws iam attach-group-policy --group-name Developers --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam list-attached-group-policies --group-name Developers
```

### Step 3: Create the user

Console: *IAM → Users → Create user* → user name `alice` → tick **Provide user access to the AWS Management Console** → set a **custom password** and require a password change at the next sign-in → add the user to the group `Developers` → tags (optional) → *Create user*. Save the sign-in URL and the initial password and share them over a safe channel.

> AWS recommends **IAM Identity Center** for people. The console shows this hint while you create an IAM user. For a lab and for application users, an IAM user is fine.

```bash
aws iam create-user --user-name alice
aws iam create-login-profile --user-name alice --password '<initial-password>' --password-reset-required
aws iam add-user-to-group --user-name alice --group-name Developers
aws iam get-group --group-name Developers
```

### Step 4: Create a custom policy

Console: *IAM → Policies → Create policy → JSON*. Example: **start and stop only EC2 instances that have the tag `Environment=dev`** and read the instance list:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeAll",
      "Effect": "Allow",
      "Action": ["ec2:Describe*"],
      "Resource": "*"
    },
    {
      "Sid": "StartStopDevInstances",
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/Environment": "dev" }
      }
    }
  ]
}
```

```bash
aws iam create-policy --policy-name DevEc2StartStop --policy-document file://dev-ec2-policy.json
aws iam attach-group-policy --group-name Developers \
    --policy-arn arn:aws:iam::<account-id>:policy/DevEc2StartStop
```

A second example: **S3 access to one bucket only**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::lab-bucket-1234" },
    { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject"], "Resource": "arn:aws:s3:::lab-bucket-1234/*" }
  ]
}
```

### Step 5: Test

1. Open a **private browser window**, sign in at `https://<account-id-or-alias>.signin.aws.amazon.com/console` as `alice`, and change the password.
2. List EC2 instances: it works. Try to **launch** an instance or **delete** a bucket: you get **"not authorized"**.
3. Start an instance **without** the `Environment=dev` tag: denied. With the tag: allowed.
4. Use the **IAM policy simulator** (*IAM → Policy simulator*) or the CLI to test without signing in:

```bash
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::<account-id>:user/alice \
    --action-names ec2:StartInstances ec2:RunInstances s3:GetObject
```

### Step 6: Enable MFA for the user and review

*IAM → Users → alice → Security credentials → Assign MFA device*. Check *Last activity* and **Access Advisor** (which services the user actually used) to trim permissions later.

### Typical errors

| Message | Meaning |
|---|---|
| `User: ... is not authorized to perform: ec2:RunInstances ... because no identity-based policy allows the ec2:RunInstances action` | The action is not allowed anywhere: add it to a policy |
| `... with an explicit deny in ...` | Some policy (including an SCP or boundary) denies it: remove or change the deny |
| Cannot sign in as IAM user | Wrong account ID/alias in the URL, wrong password, MFA missing |
| Policy JSON error | Missing comma, wrong `Version`, invalid ARN. Use the policy validator |

### Clean-up

```bash
aws iam remove-user-from-group --user-name alice --group-name Developers
aws iam delete-login-profile --user-name alice
aws iam delete-user --user-name alice
aws iam detach-group-policy --group-name Developers --policy-arn arn:aws:iam::<account-id>:policy/DevEc2StartStop
aws iam delete-group --group-name Developers
```

(A user with MFA devices, access keys or attached policies must have those removed first.)

---

## Lecture 5: Introduction to Amazon EC2, AMIs and Instance Types

**Amazon EC2 (Elastic Compute Cloud)** gives you virtual servers (**instances**) that you can start in minutes and pay for by the second. You manage the operating system and everything above it (IaaS).

### Core concepts

| Concept | Meaning |
|---|---|
| **Instance** | A virtual server |
| **AMI (Amazon Machine Image)** | The template: operating system, software, settings. **Region-specific** (copy it to use it elsewhere) |
| **Instance type** | The hardware profile: vCPUs, memory, network, storage |
| **EBS volume** | Persistent network block storage for the instance (in one AZ) |
| **Instance store** | Fast local disk, **lost** when the instance stops or terminates |
| **Key pair** | SSH key for Linux login (public key on the instance, private key with you) |
| **Security group** | Instance-level firewall: stateful, allow rules only |
| **Tags** | Key-value labels (`Name`, `Environment`, `Owner`) for organization and cost tracking |
| **User data** | A script that runs once at first boot |
| **Instance profile** | Attaches an IAM role to the instance |

### AMIs

An AMI contains: the root volume snapshot, launch permissions and a block device mapping. Sources: **AWS-provided** (Amazon Linux, Ubuntu, Windows, Red Hat), **AWS Marketplace**, **community**, and **your own** (custom AMIs).

> **Amazon Linux:** use **Amazon Linux 2023 (AL2023)**. **Amazon Linux 2 reached end of support on June 30, 2026**, so it no longer receives updates from AWS. If a video uses Amazon Linux 2, the commands are very similar (AL2023 uses `dnf`; `yum` still works as an alias, but `amazon-linux-extras` does not exist).

```bash
# find the latest Amazon Linux 2023 AMI in your Region
aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
    --query Parameter.Value --output text

# create your own AMI from an instance
aws ec2 create-image --instance-id i-0123456789abcdef0 --name "web-v1" --no-reboot
aws ec2 describe-images --owners self
aws ec2 copy-image --source-image-id ami-0123456789abcdef0 --source-region eu-central-1 --region eu-west-1 --name "web-v1"
aws ec2 deregister-image --image-id ami-0123456789abcdef0    # then delete the snapshot too
```

### Instance types

Name pattern: `m7g.xlarge` = family **m**, generation **7**, attribute **g** (Graviton/Arm), size **xlarge**.

| Family | Optimized for | Examples |
|---|---|---|
| **General purpose** | Balanced workloads | `t3`, `t4g` (burstable), `m7i`, `m7g` |
| **Compute optimized** | CPU-bound tasks | `c7i`, `c7g` |
| **Memory optimized** | Large in-memory data | `r7i`, `x2` |
| **Storage optimized** | High local I/O | `i4i`, `d3` |
| **Accelerated computing** | GPUs and ML chips | `p5`, `g6`, `inf2`, `trn1` |

Attribute letters: `g` Graviton (Arm), `a` AMD, `i` Intel, `d` local NVMe storage, `n` network optimized. **Burstable** (`t`) instances earn CPU credits and are good for light, spiky workloads such as a small website.

### Free Tier and instance types

Which instance types are free-tier eligible **depends on when your account was created**:

| Account created | Free-tier eligible instance types |
|---|---|
| Before 15 July 2025 | `t2.micro`, `t3.micro` |
| On or after 15 July 2025 | `t3.micro`, `t3.small`, `t4g.micro`, `t4g.small`, `c7i-flex.large`, `m7i-flex.large` |

```bash
aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true \
    --query "InstanceTypes[*].InstanceType" --output text | tr '\t' '\n' | sort
```

(`t4g` instances use Arm processors and need an **Arm64 AMI**.)

### Purchasing options (short)

On-Demand, Savings Plans, Reserved Instances, Spot Instances, Dedicated Hosts. For this course On-Demand is enough.

### Launching an instance (console)

*EC2 → Launch instance*:

1. **Name and tags**: `web-server-1`.
2. **AMI**: Amazon Linux 2023 (free-tier eligible marker).
3. **Instance type**: a free-tier eligible type such as `t3.micro`.
4. **Key pair**: create or choose one (type ED25519 or RSA, `.pem` format for OpenSSH).
5. **Network settings** (*Edit*): VPC, subnet, **Auto-assign public IP** (enable for a public web server), **security group** (Lecture 6).
6. **Storage**: 8 GB `gp3` (encrypted if possible).
7. **Advanced details**: IAM instance profile (optional), **Metadata version: V2 only (token required)**, user data.
8. **Launch instance**.

```bash
aws ec2 create-key-pair --key-name lab-key --key-type ed25519 --query KeyMaterial --output text > lab-key.pem
chmod 400 lab-key.pem        # Linux/macOS. On Windows: restrict the file to your user with icacls

aws ec2 run-instances --image-id <ami-id> --instance-type t3.micro --key-name lab-key \
    --security-group-ids <sg-id> --subnet-id <subnet-id> --associate-public-ip-address \
    --metadata-options HttpTokens=required \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server-1},{Key=Environment,Value=dev}]'
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]" --output table
```

### Instance states and billing

| State | Compute charged? |
|---|---|
| `pending` → `running` | Yes (per second, minimum 60 seconds for Linux) |
| `stopped` | No compute charge, **EBS volumes still cost** |
| `terminated` | No. The instance is gone (its root volume is deleted by default) |

A **stop/start** gives the instance a **new public IP** unless you use an **Elastic IP**. A **reboot** keeps it. **Public IPv4 addresses are charged per hour**, whether auto-assigned or Elastic.

### Connecting

| Method | Notes |
|---|---|
| **EC2 Instance Connect** (browser) | Needs port 22 reachable from the AWS service range |
| **SSH** | `ssh -i lab-key.pem ec2-user@<public-ip>` (default user `ec2-user` on Amazon Linux, `ubuntu` on Ubuntu) |
| **Session Manager** | No open port. Needs an instance profile with `AmazonSSMManagedInstanceCore` |

### Typical problems

| Problem | Cause / fix |
|---|---|
| SSH `Connection timed out` | Security group does not allow port 22 from your IP, no public IP, no internet gateway route |
| `Permission denied (publickey)` | Wrong user name, wrong key file, wrong key pair, key permissions too open |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 400` the key (Windows: remove inherited permissions with `icacls`) |
| `InsufficientInstanceCapacity` | Try another AZ or instance type |
| `Instance type not eligible` | Choose a free-tier eligible type, or accept charges |
| Instance in a stopped state still costs | EBS volumes and Elastic IPs are charged |

---

## Lecture 6: Deploying a Website Using EC2

**Goal:** a web server on EC2 that serves a page to the internet.

```text
Internet --> Internet Gateway --> Public subnet --> EC2 (Apache, port 80) with a security group
```

### Step 1: Security group

Create a security group `web-sg` in your VPC (the default VPC is fine for this lecture):

| Direction | Type | Port | Source | Why |
|---|---|---|---|---|
| Inbound | HTTP | 80 | `0.0.0.0/0` | Anyone may open the website |
| Inbound | SSH | 22 | **My IP** only | Administration |
| Outbound | All | all | `0.0.0.0/0` | Default |

> Never open SSH to `0.0.0.0/0`. Use **My IP** or Session Manager.

```bash
aws ec2 create-security-group --group-name web-sg --description "Web server" --vpc-id <vpc-id>
aws ec2 authorize-security-group-ingress --group-id <sg-id> --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id <sg-id> --protocol tcp --port 22 --cidr <your-ip>/32
```

### Step 2: Launch the instance with user data

Launch as in Lecture 5, in a **public subnet** with a public IP, and paste this in *Advanced details → User data* (Amazon Linux 2023):

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable --now httpd

TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)

cat > /var/www/html/index.html <<HTML
<!DOCTYPE html>
<html>
  <head><title>My first AWS website</title></head>
  <body>
    <h1>Hello from EC2</h1>
    <p>Instance: $ID</p>
    <p>Availability Zone: $AZ</p>
  </body>
</html>
HTML
```

User data runs **once, as root**, at the first boot.

### Step 3: Test

1. Wait until the instance is `running` and the status checks pass (2/2).
2. Copy the **public IPv4 address** and open `http://<public-ip>` in a browser. Use **http**, not https.
3. From a terminal: `curl http://<public-ip>`.

### Updating the page by hand

```bash
ssh -i lab-key.pem ec2-user@<public-ip>
sudo vi /var/www/html/index.html
sudo systemctl status httpd
sudo systemctl restart httpd
# copy a file from your computer
scp -i lab-key.pem index.html ec2-user@<public-ip>:/tmp/ && ssh -i lab-key.pem ec2-user@<public-ip> "sudo mv /tmp/index.html /var/www/html/"
```

### Make the address stable (optional)

A stop/start changes the public IP. An **Elastic IP** is a static address:

```bash
aws ec2 allocate-address --domain vpc
aws ec2 associate-address --instance-id <instance-id> --allocation-id <eipalloc-id>
aws ec2 release-address --allocation-id <eipalloc-id>        # when done: unused Elastic IPs cost money
```

For a real website add a **DNS name** (Route 53) and **HTTPS** (an Application Load Balancer with an ACM certificate, or CloudFront).

### Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Browser **times out** | Security group lacks port 80, no public IP, subnet has no route to an internet gateway, NACL blocks | SG inbound rules, instance public IP, route table (`0.0.0.0/0 → igw-...`), NACL |
| **Connection refused** | Apache is not running or not installed | `sudo systemctl status httpd`, user data log |
| **403 Forbidden** | `index.html` missing or wrong permissions or SELinux context | `ls -l /var/www/html`, `sudo restorecon -Rv /var/www/html` |
| Apache default page instead of yours | The user data script failed | `sudo cat /var/log/cloud-init-output.log` |
| Page works with `http://` but not `https://` | No TLS configured | Add HTTPS through a load balancer or CloudFront |
| User data did not run | Missing `#!/bin/bash` first line, or edited after launch (it only runs at first boot) | Recreate or run the commands manually |

### Clean-up

Terminate the instance (`aws ec2 terminate-instances --instance-ids <id>`), release any Elastic IP, delete the security group and the key pair (`aws ec2 delete-key-pair --key-name lab-key`, and delete the `.pem` file).

---

## Lecture 7: AWS VPC Fundamentals

This is the longest lecture of the section (about 56 minutes), and the most important. Everything you launch in AWS (instances, databases, load balancers) lives in a network, and the network is a **VPC**.

### 7.1 What Is a VPC?

A **VPC (Virtual Private Cloud)** is your **own logically isolated virtual network** in **one Region**. You control the IP address range, the subnets, the routing and the gateways. A VPC spans **all Availability Zones** of its Region, and subnets live in **one AZ each**.

```text
Region
└── VPC  10.0.0.0/16
    ├── Availability Zone A
    │   ├── Public subnet   10.0.1.0/24
    │   └── Private subnet  10.0.11.0/24
    └── Availability Zone B
        ├── Public subnet   10.0.2.0/24
        └── Private subnet  10.0.12.0/24
```

### 7.2 IP Addresses and CIDR

An IPv4 address has 32 bits. **CIDR notation** `10.0.0.0/16` says that the first 16 bits are the **network** part and the rest are the host addresses.

| CIDR | Addresses | Usable in an AWS subnet (minus 5) |
|---|---|---|
| `/16` | 65,536 | (largest VPC size) |
| `/20` | 4,096 | 4,091 |
| `/24` | 256 | 251 |
| `/26` | 64 | 59 |
| `/28` | 16 | 11 (smallest subnet and VPC size) |

- A VPC CIDR block must be between **/16 and /28**. You can add **secondary CIDR blocks** later.
- Use **private ranges** (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Plan so that ranges never overlap** with other VPCs or your on-premises network. Peering and VPN connections need non-overlapping ranges, and changing a CIDR later is painful.
- **AWS reserves 5 addresses in every subnet** (example `10.0.1.0/24`): `.0` network address, `.1` VPC router, `.2` DNS server, `.3` reserved for future use, `.255` broadcast (not supported, but reserved).

### 7.3 Default VPC

Every Region of a new account has a **default VPC**:

- CIDR `172.31.0.0/16`, one **/20 public subnet per AZ**, an attached **internet gateway**, a main route table with `0.0.0.0/0 → igw`, a default security group and a default NACL.
- Subnets **auto-assign public IPs**, so an instance you launch is reachable at once.
- It is convenient for tests. For real workloads create **your own VPC** with a deliberate layout. The default VPC can be deleted and recreated.

### 7.4 Subnets: Public and Private

| | **Public subnet** | **Private subnet** |
|---|---|---|
| Route to an internet gateway | **Yes** (`0.0.0.0/0 → igw-...`) | No |
| Instances have public IPs | Usually yes | No |
| Typical content | Load balancers, bastion hosts, NAT gateways | Application servers, databases |
| Reachable from the internet | Yes, if security group and NACL allow | **No** |
| Outbound internet | Through the internet gateway | Through a **NAT gateway** (optional) |

What makes a subnet "public" is **its route table**, not its name. An instance in a public subnet also needs a **public IPv4 address** (auto-assigned or Elastic IP) to be reachable.

### 7.5 Route Tables

A **route table** contains routes that decide where network traffic from a subnet goes.

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Traffic inside the VPC (always present, cannot be removed) |
| `0.0.0.0/0` | `igw-...` | Everything else goes to the internet gateway (**public** subnet) |
| `0.0.0.0/0` | `nat-...` | Everything else goes to the NAT gateway (**private** subnet with outbound internet) |
| `10.1.0.0/16` | `pcx-...` | Traffic to a peered VPC |
| `192.168.0.0/16` | `vgw-...` / `tgw-...` | Traffic to on-premises through VPN or Transit Gateway |

- Every subnet is associated with **one** route table. Without an explicit association it uses the **main route table**. **Best practice:** keep the main route table private (no internet route) and associate **custom route tables** explicitly.
- When several routes match, the **most specific** route (longest prefix) wins.

### 7.6 Internet Gateway, NAT Gateway and Elastic IPs

| Component | Purpose |
|---|---|
| **Internet Gateway (IGW)** | The VPC's door to the internet. Horizontally scaled and highly available, **no charge**. One per VPC. It performs one-to-one NAT for instances that have a public IPv4 address |
| **NAT gateway** | A managed service that lets instances in **private subnets** start connections to the internet (updates, APIs) while the internet **cannot start connections to them**. It lives in a **public subnet** and needs an **Elastic IP**. It works **within one AZ**, so use **one per AZ** for high availability. **Charged per hour and per GB processed** |
| **Elastic IP** | A static public IPv4 address that you own until you release it. **All public IPv4 addresses are charged per hour** |
| **Egress-only internet gateway** | The IPv6 equivalent for outbound-only traffic |
| **NAT instance** | The old do-it-yourself NAT on EC2. Do not use for new designs |

AWS has also added newer NAT gateway deployment options (for example a regional mode). Check the current NAT gateway documentation if you design a production network.

### 7.6 Security Groups and Network ACLs

| | **Security group** | **Network ACL (NACL)** |
|---|---|---|
| Applies to | Instance or network interface | **Subnet** |
| State | **Stateful** (replies are allowed automatically) | **Stateless** (allow both directions, including ephemeral ports 1024-65535) |
| Rules | **Allow only** | **Allow and deny** |
| Evaluation | All rules together | **In number order**, the first match wins |
| Default | New SG: all inbound denied, all outbound allowed | Default NACL allows everything. A new custom NACL denies everything |

Security groups can use **another security group as the source**. Example: the database SG allows port 5432 **only from the app SG**. This is cleaner than IP ranges, because it keeps working when addresses change.

### 7.7 Connecting to Other Networks and Services

| Feature | Use |
|---|---|
| **VPC endpoints: gateway** | Private access to **S3 and DynamoDB** through a route table entry. **Free** |
| **VPC endpoints: interface (PrivateLink)** | Private IP in your subnet for many AWS services and for your own services. Hourly and data charges |
| **VPC peering** | Private connection between **two VPCs** (also across accounts and Regions). **Not transitive**, ranges must not overlap, routes must be added on both sides |
| **Transit Gateway** | A hub that connects many VPCs and on-premises networks |
| **Site-to-Site VPN** | Encrypted tunnels to your on-premises network over the internet |
| **Direct Connect** | A dedicated private line to AWS |
| **VPC Flow Logs** | Records IP traffic metadata (accepted or rejected) to CloudWatch Logs, S3 or Firehose |
| **Reachability Analyzer** | Tests and explains whether a path between two resources works |

### 7.8 DNS in a VPC

- `enableDnsSupport` turns on the **Amazon-provided DNS resolver** (at the VPC base address `+2`).
- `enableDnsHostnames` gives instances **public DNS names** (needed for some features).
- **Private hosted zones** in Route 53 give your own names inside the VPC.

### 7.9 Creating a VPC in the Console

*VPC → Create VPC* offers two modes:

| Mode | Result |
|---|---|
| **VPC only** | Just the VPC. You create the rest by hand (good for learning) |
| **VPC and more** | A **wizard** that creates the VPC, subnets, route tables, internet gateway, optional NAT gateways and a gateway endpoint for S3, with a **preview diagram** |

Wizard choices: name, IPv4 CIDR, number of AZs (1-6), number of public and private subnets, **NAT gateways** (none, one per AZ, or in one AZ), S3 gateway endpoint, DNS options. For learning, one AZ pair, two public and two private subnets and **no NAT gateway** (or a single one) keeps cost low.

```bash
aws ec2 describe-vpcs --query "Vpcs[].[VpcId,CidrBlock,IsDefault]" --output table
aws ec2 describe-subnets --filters Name=vpc-id,Values=<vpc-id> \
    --query "Subnets[].[SubnetId,CidrBlock,AvailabilityZone,MapPublicIpOnLaunch]" --output table
aws ec2 describe-route-tables --filters Name=vpc-id,Values=<vpc-id>
aws ec2 create-flow-logs --resource-type VPC --resource-ids <vpc-id> --traffic-type ALL \
    --log-destination-type cloud-watch-logs --log-group-name /vpc/lab --deliver-logs-permission-arn <role-arn>
```

### 7.10 Design Guidelines

1. **Plan the CIDR first.** Leave room for growth and for other VPCs.
2. Use **at least two AZs** for anything important.
3. **Separate tiers** into subnets: public (load balancer), private (application), private data (database).
4. Put **only what must be public** into public subnets. Databases never go there.
5. Chain **security groups** between tiers. Keep NACLs simple.
6. **One NAT gateway per AZ** for production, a single one to save money in a lab.
7. Use **gateway endpoints for S3/DynamoDB** to reduce NAT traffic and cost.
8. **Tag everything** (`Name`, `Environment`, `Owner`).
9. Turn on **Flow Logs** where you need visibility, and use **Reachability Analyzer** for connectivity problems.
10. Default quotas apply (for example 5 VPCs per Region and a limit on subnets per VPC). Most can be raised.

### 7.11 Common Problems

| Problem | Cause / fix |
|---|---|
| Instance in a public subnet has no internet | No `0.0.0.0/0 → igw` route, IGW not attached, no public IP, security group or NACL blocks |
| Instance in a private subnet cannot reach the internet | No NAT gateway, no route `0.0.0.0/0 → nat`, NAT gateway placed in a private subnet, security group blocks outbound |
| Peering works one way or not at all | Routes missing on one side, overlapping CIDRs, security groups do not allow the other VPC |
| Cannot create a subnet | The CIDR is outside the VPC range or overlaps another subnet |
| Cannot delete a VPC | Dependent objects remain (instances, NAT gateway, endpoints, network interfaces). Delete them first |

---

## Lecture 8: Understanding AWS Storage and Amazon S3

A short overview before the hands-on parts. AWS offers three basic kinds of storage:

| Type | Service | Access | Typical use |
|---|---|---|---|
| **Object storage** | **Amazon S3** | HTTP API, SDK, CLI, console | Files, backups, static websites, data lakes, media |
| **Block storage** | **Amazon EBS** (and instance store) | Attached to one EC2 instance like a disk | OS disks, databases |
| **File storage** | **Amazon EFS**, **FSx** | NFS or SMB, shared by many servers | Shared files, home directories |

**Amazon S3 (Simple Storage Service)** in one paragraph: you store **objects** (a file plus metadata) in **buckets**. Capacity is virtually unlimited, durability is designed for **99.999999999 % (11 nines)**, you pay for what you store and transfer, and you reach the data over HTTPS from anywhere. S3 is the backbone of many architectures: backups, logs, images and videos, software downloads, data lakes and **static websites**.

| Question | Answer |
|---|---|
| Where does a bucket live? | In one **Region** (data stays there unless you replicate it) |
| Are bucket names unique? | **Globally**, across all AWS accounts |
| Maximum object size? | **5 TB** (a single upload request up to 5 GB, use multipart upload above) |
| Is there a folder structure? | No, a **flat namespace** with keys. The console shows prefixes as folders |
| How do I secure it? | IAM policies, bucket policies, Block Public Access, encryption |

Lectures 11 to 13 go into the details and the practice.

---

## Lecture 9: AWS VPC Project Overview

The course now builds a complete network in a hands-on project. I do not have the exact project text from the video, so this is the **typical design** for such a project. Compare it with your lecture and adapt the details.

### Goal

Build a **custom VPC** with a **public tier** (internet-facing web server) and a **private tier** (an instance that must not be reachable from the internet but can reach the internet for updates), and **test** that the rules work.

### Architecture

```text
                          Internet
                              |
                       Internet Gateway
                              |
        VPC 10.0.0.0/16       |
   ┌──────────────────────────┼───────────────────────────┐
   │   AZ-a                   |                  AZ-b     │
   │  Public subnet 10.0.1.0/24     Public subnet 10.0.2.0/24
   │   - Web server (Apache)        (spare for a 2nd web server / ALB)
   │   - NAT gateway                                       │
   │        |                                              │
   │  Private subnet 10.0.11.0/24   Private subnet 10.0.12.0/24
   │   - App/database instance      (spare for a standby)  │
   └───────────────────────────────────────────────────────┘
```

### Requirements checklist

| # | Requirement | How it is met |
|---|---|---|
| 1 | Own VPC with a documented CIDR plan | `10.0.0.0/16`, four /24 subnets |
| 2 | Two AZs | Subnets in `a` and `b` |
| 3 | Public web server reachable on HTTP | Public subnet, internet gateway, public IP, `web-sg` (80 from anywhere) |
| 4 | Admin access only from my IP | `web-sg` SSH rule restricted to my IP |
| 5 | Private instance not reachable from the internet | Private subnet without an internet gateway route, no public IP |
| 6 | Private instance can reach the internet for updates | NAT gateway in a public subnet and a private route table `0.0.0.0/0 → nat` |
| 7 | Only the web tier may connect to the private tier | `app-sg` allows SSH (and the app port) only from `web-sg` |
| 8 | Everything tagged and named consistently | `lab-...` names, `Environment=lab` tag |

### Decisions you should be able to explain

- **Why a NAT gateway and not an internet gateway for the private tier?** It allows outbound-only access.
- **Why one NAT gateway?** Lower cost in a lab. Production uses one per AZ.
- **Why reference security groups instead of IP ranges?** It follows the instances, not addresses.
- **Why are the subnets /24?** Enough room (251 usable addresses) and easy to read.

### Acceptance tests (you will run these in Lecture 10)

1. `http://<web-public-ip>` shows the page.
2. SSH to the web server works from my IP only.
3. From the web server, SSH to the private instance works (through the web server as a jump host).
4. The private instance reaches the internet (`curl https://checkip.amazonaws.com` returns the **NAT gateway's** public IP).
5. The private instance has **no public IP** and **cannot be reached directly** from the internet.

### Cost awareness

The NAT gateway (per hour and per GB), the public IPv4 addresses and the EC2 instances cost money. Plan to finish the project in one sitting and **delete everything** in the order shown in Lecture 10.

---

## Lecture 10: AWS VPC Hands-On Project

You can click through the console (*VPC and more*, then add the pieces) or script it. The script below builds the project with the AWS CLI. Run it in **AWS CloudShell** (bash, already authenticated) or in any bash shell with the CLI configured. Check the Region first.

### Step 1: Variables and the VPC

```bash
REGION=eu-central-1
AZ1=${REGION}a
AZ2=${REGION}b
export AWS_DEFAULT_REGION=$REGION

VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc},{Key=Environment,Value=lab}]' \
  --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'
echo "VPC: $VPC_ID"
```

### Step 2: Subnets

```bash
mk_subnet() {  # name cidr az
  aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block "$2" --availability-zone "$3" \
    --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$1},{Key=Environment,Value=lab}]" \
    --query Subnet.SubnetId --output text
}
PUB1=$(mk_subnet lab-public-1  10.0.1.0/24  $AZ1)
PUB2=$(mk_subnet lab-public-2  10.0.2.0/24  $AZ2)
PRIV1=$(mk_subnet lab-private-1 10.0.11.0/24 $AZ1)
PRIV2=$(mk_subnet lab-private-2 10.0.12.0/24 $AZ2)

aws ec2 modify-subnet-attribute --subnet-id $PUB1 --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id $PUB2 --map-public-ip-on-launch
```

### Step 3: Internet gateway and public route table

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab-igw}]' \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

RT_PUB=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab-public-rt}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PUB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB1
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB2
```

### Step 4: NAT gateway and private route table

```bash
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB1 --allocation-id $EIP_ALLOC \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=lab-nat}]' \
  --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID      # takes a few minutes

RT_PRIV=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab-private-rt}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PRIV --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
aws ec2 associate-route-table --route-table-id $RT_PRIV --subnet-id $PRIV1
aws ec2 associate-route-table --route-table-id $RT_PRIV --subnet-id $PRIV2
```

The NAT gateway sits in the **public** subnet `PUB1` (it needs the route to the internet gateway). The private subnets send their internet traffic to it.

### Step 5: Security groups

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com)

WEB_SG=$(aws ec2 create-security-group --group-name lab-web-sg --description "Web tier" \
  --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $WEB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $WEB_SG --protocol tcp --port 22 --cidr ${MY_IP}/32

APP_SG=$(aws ec2 create-security-group --group-name lab-app-sg --description "App tier" \
  --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $APP_SG --protocol tcp --port 22 --source-group $WEB_SG
```

### Step 6: Instances

```bash
AMI=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)
aws ec2 create-key-pair --key-name lab-key --key-type ed25519 --query KeyMaterial --output text > lab-key.pem
chmod 400 lab-key.pem

# web server in the public subnet (user-data.sh from Lecture 6)
WEB_ID=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro --key-name lab-key \
  --subnet-id $PUB1 --security-group-ids $WEB_SG --associate-public-ip-address \
  --metadata-options HttpTokens=required --user-data file://user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab-web}]' \
  --query Instances[0].InstanceId --output text)

# app instance in the private subnet, no public IP
APP_ID=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro --key-name lab-key \
  --subnet-id $PRIV1 --security-group-ids $APP_SG --no-associate-public-ip-address \
  --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab-app}]' \
  --query Instances[0].InstanceId --output text)

aws ec2 wait instance-running --instance-ids $WEB_ID $APP_ID
aws ec2 describe-instances --instance-ids $WEB_ID $APP_ID \
  --query "Reservations[].Instances[].[Tags[?Key=='Name']|[0].Value,PublicIpAddress,PrivateIpAddress]" --output table
```

Use a free-tier eligible instance type for your account (Lecture 5). In the console the same steps are: *Launch instance → Network settings → Edit → choose VPC, subnet, public IP on or off, security group*.

### Step 7: Test (the acceptance tests)

```bash
# 1. the website
curl http://<web-public-ip>

# 2. and 3. SSH to the web server, then to the private instance (jump host)
ssh -i lab-key.pem -J ec2-user@<web-public-ip> ec2-user@<app-private-ip>

# 4. from the private instance: outbound internet goes through the NAT gateway
curl -s https://checkip.amazonaws.com        # prints the Elastic IP of the NAT gateway
sudo dnf check-update | head

# 5. the private instance has no public IP and cannot be reached directly
aws ec2 describe-instances --instance-ids $APP_ID --query "Reservations[].Instances[].PublicIpAddress"
```

| Test | Expected result |
|---|---|
| Web page | Hello page with the instance ID and AZ |
| SSH to the web server from my IP | Works. From another IP: times out |
| SSH to the private instance through the web server | Works |
| Direct SSH to the private IP from the internet | Not possible (no route, no public IP) |
| Outbound internet from the private instance | Works, shows the **NAT** public IP |
| Same test **after deleting the NAT route** | Fails (proves the NAT gateway is the path) |

### Troubleshooting

| Problem | Likely cause | Check |
|---|---|---|
| Web page times out | `lab-web-sg` lacks port 80, route table missing `0.0.0.0/0 → igw`, IGW not attached, no public IP | Security group rules, `aws ec2 describe-route-tables`, instance public IP |
| SSH to the web server times out | Your IP changed, the SG allows another IP | Update the SSH rule to the current IP |
| SSH to the private instance times out | `lab-app-sg` source is wrong | The rule must reference `lab-web-sg`, port 22 |
| `Permission denied (publickey)` on the hop | The key is not available for the second connection | Use `-J` with `-i`, or SSH agent forwarding (`ssh-add lab-key.pem`, then `ssh -A`) |
| Private instance has no internet | NAT gateway not `available`, route to NAT missing, NAT in a private subnet, no Elastic IP | `aws ec2 describe-nat-gateways`, private route table |
| `curl` works but `dnf` fails | DNS or proxy setting, no outbound rule | Security group egress, `enableDnsSupport` |
| Use **Reachability Analyzer** | | *VPC → Reachability Analyzer*: path from the web instance to the app instance shows the blocking component |

### Optional extensions

- Add a **gateway endpoint for S3** to the private route table (no NAT traffic for S3).
- Turn on **VPC Flow Logs** and look at `REJECT` entries when you test a blocked connection.
- Add a **NACL** rule that denies your own IP on port 80, test it, and remove it. This shows the stateless, ordered behavior.
- Replace the single NAT gateway by one per AZ.
- Rebuild the whole project with **Terraform** (see my AI-assisted Terraform guide).

### Clean-up (in this order)

```bash
aws ec2 terminate-instances --instance-ids $WEB_ID $APP_ID
aws ec2 wait instance-terminated --instance-ids $WEB_ID $APP_ID

aws ec2 delete-nat-gateway --nat-gateway-id $NAT_ID
# wait until the state is "deleted": aws ec2 describe-nat-gateways --nat-gateway-ids $NAT_ID
aws ec2 release-address --allocation-id $EIP_ALLOC

aws ec2 delete-security-group --group-id $APP_SG        # the app SG first (it references the web SG)
aws ec2 delete-security-group --group-id $WEB_SG

aws ec2 delete-route-table --route-table-id $RT_PRIV    # delete explicit route tables (associations go with them)
aws ec2 delete-route-table --route-table-id $RT_PUB
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

for s in $PUB1 $PUB2 $PRIV1 $PRIV2; do aws ec2 delete-subnet --subnet-id $s; done
aws ec2 delete-vpc --vpc-id $VPC_ID
aws ec2 delete-key-pair --key-name lab-key && rm lab-key.pem
```

If a deletion fails with `DependencyViolation`, a dependent object is still there (network interface, endpoint, NAT gateway not yet deleted). Wait, check, and retry. Finally look at *Billing → Bills* the next day to confirm that nothing is still charging.

---

## Lecture 11: Introduction to AWS Storage and Amazon S3

This lecture goes deeper than Lecture 8. It covers how S3 works, its storage classes, security and pricing.

### 11.1 Buckets, Objects and Keys

| Term | Meaning |
|---|---|
| **Bucket** | A container for objects. Name is **globally unique**, 3-63 characters, lowercase letters, numbers and hyphens. Created in **one Region** |
| **Object** | The stored file: data (up to **5 TB**), a **key**, metadata, optional version ID and tags |
| **Key** | The full name of the object, for example `images/2026/logo.png`. S3 has a **flat namespace**, the console just shows the `/` parts as folders (called **prefixes**) |
| **Region** | Data stays in the Region you choose unless you copy or replicate it |

Ways to address an object:

```text
Virtual-hosted style (current):  https://my-bucket.s3.eu-central-1.amazonaws.com/images/logo.png
S3 URI (CLI):                    s3://my-bucket/images/logo.png
```

Limits and performance:

- A single upload (PUT) can be up to **5 GB**. Use **multipart upload** for objects above about 100 MB (required above 5 GB). The CLI does this automatically.
- S3 supports at least **3,500 write requests and 5,500 read requests per second per prefix**, and you can use many prefixes in parallel.
- **Strong read-after-write consistency**: after a successful write you read the new data.
- **Byte-range fetches** read only part of an object. **Transfer Acceleration** speeds up uploads over long distances.

### 11.2 Storage Classes

| Class | Use | Retrieval | Min. duration |
|---|---|---|---|
| **S3 Standard** | Frequently accessed data | Milliseconds | none |
| **S3 Intelligent-Tiering** | Unknown or changing access. Moves objects between tiers automatically (small monitoring fee) | Milliseconds | none |
| **S3 Standard-IA** | Infrequent access, rapid retrieval, multi-AZ | Milliseconds, retrieval fee | 30 days |
| **S3 One Zone-IA** | Infrequent access, re-creatable data, **one AZ only** | Milliseconds, retrieval fee | 30 days |
| **S3 Glacier Instant Retrieval** | Archive with rare access | Milliseconds | 90 days |
| **S3 Glacier Flexible Retrieval** | Archive | Minutes to hours | 90 days |
| **S3 Glacier Deep Archive** | **Cheapest**, long-term archive | Hours (about 12 h, bulk up to 48 h) | 180 days |
| **S3 Express One Zone** | Very low latency, one AZ | Single-digit milliseconds | none |

Durability is designed for **11 nines** for the standard classes (data is stored redundantly across at least three AZs, except the One Zone classes). Availability differs by class (Standard is designed for 99.99 %).

### 11.3 Features

| Feature | Purpose |
|---|---|
| **Versioning** | Keep every version of an object. Protects against accidental overwrite and delete (a delete adds a **delete marker**) |
| **Lifecycle rules** | Move objects to cheaper classes and expire them automatically |
| **Replication (CRR/SRR)** | Copy objects to another bucket in another Region or the same Region (needs versioning) |
| **Object Lock** | WORM protection (governance or compliance mode, legal hold). Set when creating the bucket |
| **MFA Delete** | Require MFA to delete versions |
| **Static website hosting** | Serve a static site over HTTP (Lecture 13) |
| **Event notifications** | Trigger Lambda, SQS, SNS or EventBridge on object events |
| **Server access logs / CloudTrail data events** | Audit who accessed what |
| **S3 Select, Athena** | Query data in place |
| **Storage Lens, Inventory** | Usage visibility |

### 11.4 Security and Access Control

Security is layered:

| Layer | Description |
|---|---|
| **Block Public Access** | Safety switch at **account and bucket level** that prevents public access through policies or ACLs. **On by default** for new buckets |
| **IAM policies** | Permissions for users and roles in your account |
| **Bucket policies** | Resource-based JSON policy on the bucket. Used for cross-account access, public access and conditions |
| **Object Ownership / ACLs** | **ACLs are disabled by default** (*Bucket owner enforced*). Keep it that way |
| **Pre-signed URLs** | Temporary link for one object without AWS credentials |
| **Access Points** | Named endpoints with their own policy for different applications |
| **VPC endpoint (gateway)** | Private access from a VPC without a NAT gateway |

**Encryption**

| Option | Description |
|---|---|
| **SSE-S3** | S3 manages the keys. **Default for all new objects** |
| **SSE-KMS** | Keys in AWS KMS: key policy, audit trail in CloudTrail, extra cost per request |
| **SSE-C** | You supply the key with each request |
| **Client-side** | You encrypt before uploading |
| **In transit** | HTTPS (enforce with a bucket policy that denies `aws:SecureTransport = false`) |

### 11.5 Pricing Components

You pay for: **storage** (per GB-month, by class), **requests** (PUT/GET/LIST...), **retrieval** from IA and archive classes, **data transfer out** to the internet and between Regions (**transfer in is free**, and transfer to CloudFront is free), and optional features (replication, Intelligent-Tiering monitoring, Storage Lens). An empty bucket costs nothing.

### 11.6 S3 Compared with EBS and EFS

| | **S3** | **EBS** | **EFS** |
|---|---|---|---|
| Type | Object | Block | File (NFS) |
| Attach to | Nothing, use over HTTP | One EC2 instance (same AZ) | Many instances in several AZs (Linux) |
| Capacity | Unlimited | Fixed size you choose | Elastic |
| Good for | Backups, static content, data lakes | OS disk, databases | Shared files |

---

## Lecture 12: Creating an S3 Bucket

### Step 1: Create the bucket (console)

*S3 → Create bucket*:

| Setting | Recommended choice |
|---|---|
| **Bucket type** | General purpose |
| **Bucket name** | Globally unique, for example `lab-bucket-<account-id>-eu-central-1`. Avoid dots in the name if you plan to use HTTPS with virtual-hosted style |
| **AWS Region** | The Region closest to your users and your other resources |
| **Object Ownership** | **ACLs disabled** (Bucket owner enforced) |
| **Block Public Access** | **Keep all four settings on** (unless you deliberately host a public site, Lecture 13) |
| **Bucket Versioning** | **Enable** for anything you cannot lose |
| **Tags** | `Environment`, `Owner` |
| **Default encryption** | **SSE-S3** (default). Choose SSE-KMS if you need key control and audit |
| **Advanced: Object Lock** | Only if you need WORM. It can only be enabled at creation |

```bash
BUCKET=lab-bucket-$(aws sts get-caller-identity --query Account --output text)-eu-central-1

aws s3api create-bucket --bucket $BUCKET --region eu-central-1 \
    --create-bucket-configuration LocationConstraint=eu-central-1     # not needed in us-east-1
aws s3api put-public-access-block --bucket $BUCKET \
    --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket $BUCKET --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket $BUCKET \
    --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-bucket-tagging --bucket $BUCKET --tagging 'TagSet=[{Key=Environment,Value=lab}]'
aws s3 ls
```

### Step 2: Upload and explore objects

Console: open the bucket → *Upload* → add files or a folder → choose the **storage class** (Standard by default) → *Upload*. You can also *Create folder* (it creates an empty prefix object).

```bash
echo "Hello S3" > hello.txt
aws s3 cp hello.txt s3://$BUCKET/
aws s3 cp hello.txt s3://$BUCKET/archive/hello-ia.txt --storage-class STANDARD_IA
aws s3 cp ./photos s3://$BUCKET/photos/ --recursive
aws s3 sync ./site s3://$BUCKET/site --delete
aws s3 ls s3://$BUCKET/ --recursive --human-readable --summarize
aws s3 cp s3://$BUCKET/hello.txt ./hello-copy.txt
aws s3 mv s3://$BUCKET/hello.txt s3://$BUCKET/docs/hello.txt
aws s3api head-object --bucket $BUCKET --key docs/hello.txt       # metadata, encryption, storage class
```

Click an object in the console to see **Properties** (size, storage class, encryption, ETag), **Permissions** and **Versions**.

### Step 3: See that the bucket is private

Copy the **Object URL** from the object page and open it in a browser: you get **Access Denied**. That is correct. The bucket is private. To share a single object **temporarily**, create a **pre-signed URL**:

```bash
aws s3 presign s3://$BUCKET/docs/hello.txt --expires-in 600       # valid for 10 minutes
```

Anyone with the link can download the object until it expires. Treat the link like a password.

### Step 4: Try versioning

```bash
echo "version 1" > note.txt && aws s3 cp note.txt s3://$BUCKET/note.txt
echo "version 2" > note.txt && aws s3 cp note.txt s3://$BUCKET/note.txt
aws s3api list-object-versions --bucket $BUCKET --prefix note.txt
aws s3 rm s3://$BUCKET/note.txt                                    # adds a delete marker, nothing is lost
aws s3api list-object-versions --bucket $BUCKET --prefix note.txt  # shows DeleteMarkers
aws s3api delete-object --bucket $BUCKET --key note.txt --version-id <delete-marker-version-id>   # "undelete"
```

### Step 5 (optional): A lifecycle rule

Console: *Management → Create lifecycle rule*, or:

```bash
aws s3api put-bucket-lifecycle-configuration --bucket $BUCKET --lifecycle-configuration '{
  "Rules": [{
    "ID": "archive-logs",
    "Status": "Enabled",
    "Filter": { "Prefix": "logs/" },
    "Transitions": [
      { "Days": 30, "StorageClass": "STANDARD_IA" },
      { "Days": 90, "StorageClass": "GLACIER" }
    ],
    "Expiration": { "Days": 365 },
    "NoncurrentVersionExpiration": { "NoncurrentDays": 30 }
  }]
}'
```

### Step 6: An example bucket policy (HTTPS only)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::lab-bucket-1234", "arn:aws:s3:::lab-bucket-1234/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

```bash
aws s3api put-bucket-policy --bucket $BUCKET --policy file://https-only.json
```

### Troubleshooting

| Error | Cause / fix |
|---|---|
| `BucketAlreadyExists` | The name is taken by **someone else** (names are global). Choose another |
| `BucketAlreadyOwnedByYou` | You already created this bucket |
| `IllegalLocationConstraintException` | `LocationConstraint` does not match the Region |
| `AccessDenied` on upload or download | IAM policy missing, bucket policy denies, KMS key permission missing, wrong account |
| `The bucket you are attempting to access must be addressed using the specified endpoint` | Wrong Region: use `--region` |
| `NoSuchBucket` / `NoSuchKey` | Typo in the name or key (keys are case-sensitive) |
| `BucketNotEmpty` | Empty the bucket first (including **all versions and delete markers**) |
| Public access fails although the policy allows it | **Block Public Access** is on (account or bucket level) |

### Clean-up

```bash
aws s3 rm s3://$BUCKET --recursive
# versioned buckets also need all versions and delete markers removed:
aws s3api delete-objects --bucket $BUCKET --delete "$(aws s3api list-object-versions --bucket $BUCKET \
    --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json)"
aws s3api delete-objects --bucket $BUCKET --delete "$(aws s3api list-object-versions --bucket $BUCKET \
    --query '{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}' --output json)"
aws s3 rb s3://$BUCKET
```

(In the console use *Empty* and then *Delete*. Each delete-objects call needs a non-empty list, so skip a call if there is nothing to delete.)

---

## Lecture 13: Static Website Hosting with Amazon S3

S3 can serve a **static website** (HTML, CSS, JavaScript, images) without any server. It is cheap, scales automatically and needs no patching. A static website cannot run server-side code (use Lambda and API Gateway for dynamic parts).

```text
Browser --> S3 website endpoint (HTTP) --> bucket objects (index.html, error.html, assets)
```

### Step 1: Create the site files

`index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>My S3 Website</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <h1>Hello from Amazon S3</h1>
    <p>This page is served from a static website bucket.</p>
    <a href="about.html">About</a>
  </body>
</html>
```

`error.html`:

```html
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>Not found</title></head>
<body><h1>404 - Page not found</h1><a href="/">Back to the start page</a></body></html>
```

Add a `style.css` and an `about.html` if you like.

### Step 2: Create the bucket for the site

Create a bucket as in Lecture 12 (for example `my-site-<unique>`). If you plan to use a **custom domain** with Route 53 later, the bucket name must **equal the domain name** (for example `www.example.com`).

### Step 3: Turn off Block Public Access (for this bucket only)

A website endpoint serves **anonymous** requests, so the bucket has to be public. This is a deliberate exception, so **use a dedicated bucket that contains only public site files.**

Console: *Permissions → Block public access → Edit → untick Block all public access* (at minimum *Block public access to buckets and objects granted through new public bucket or access point policies* and *... through any public bucket or access point policies*) → confirm. If the **account-level** setting still blocks it, change it there too.

```bash
aws s3api put-public-access-block --bucket $SITE_BUCKET \
    --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false
```

(ACLs stay blocked. Only public **bucket policies** are allowed.)

### Step 4: Enable static website hosting

Console: *Properties → Static website hosting → Edit → Enable → Host a static website → Index document `index.html`, Error document `error.html` → Save*. The console shows the **website endpoint**.

```bash
aws s3 website s3://$SITE_BUCKET/ --index-document index.html --error-document error.html
aws s3api get-bucket-website --bucket $SITE_BUCKET
```

### Step 5: Upload the files

```bash
aws s3 sync ./site s3://$SITE_BUCKET --delete
```

(Optionally set the content type, for example `--content-type text/html`. The CLI detects it from the file extension.)

### Step 6: Allow public reads with a bucket policy

*Permissions → Bucket policy*:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-site-bucket-1234/*"
    }
  ]
}
```

```bash
aws s3api put-bucket-policy --bucket $SITE_BUCKET --policy file://public-read.json
```

Only `s3:GetObject` is granted: visitors can read objects but cannot list the bucket or write.

### Step 7: Test

Open the **bucket website endpoint** from *Properties → Static website hosting*. Its format is `http://<bucket>.s3-website.<region>.amazonaws.com` (older Regions use a dash: `s3-website-<region>`). Use the exact URL the console shows.

```bash
curl -I http://my-site-bucket-1234.s3-website.eu-central-1.amazonaws.com
curl http://my-site-bucket-1234.s3-website.eu-central-1.amazonaws.com/missing.html     # returns your error.html with 404
```

### Troubleshooting

| Symptom | Cause / fix |
|---|---|
| **403 Forbidden** | Block Public Access is still on, the bucket policy is missing or has the wrong bucket name in `Resource`, the object is encrypted with a KMS key the public cannot use (website hosting needs SSE-S3 or unencrypted-for-reader objects) |
| **404 Not Found** | Wrong index document name, file not uploaded, wrong key or case |
| **The REST endpoint shows XML or downloads the file** | You used the REST endpoint (`...s3.<region>.amazonaws.com`) instead of the **website endpoint** (`...s3-website...`) |
| **Browser says "not secure" / HTTPS does not work** | The website endpoint supports **HTTP only**. Put **CloudFront** in front for HTTPS |
| Changes do not show | Browser cache, or the CloudFront cache (create an invalidation) |
| `AccessDenied` when saving the policy | Block Public Access blocks public policies at bucket or account level |

### Production Version: Private Bucket, CloudFront and HTTPS

The simple setup above is great for learning. For a real site use:

1. Keep the **bucket private** (Block Public Access **on**).
2. Create a **CloudFront distribution** with the bucket as origin and **Origin Access Control (OAC)**. Only CloudFront can read the bucket. Set the default root object to `index.html`.
3. Add an **ACM certificate** (request it in **us-east-1** for CloudFront) and a **custom domain** with a Route 53 **alias** record.
4. Redirect HTTP to HTTPS, and add a custom error response for 404 if you want your own error page.
5. Deploy with `aws s3 sync` and an invalidation:

```bash
aws s3 sync ./site s3://$SITE_BUCKET --delete
aws cloudfront create-invalidation --distribution-id <id> --paths "/*"
```

| | **S3 website endpoint** | **CloudFront + OAC** |
|---|---|---|
| Bucket | Must be **public** | Stays **private** |
| HTTPS | No | **Yes** |
| Custom domain with TLS | No | Yes |
| Caching and global speed | No | Yes |
| Extra protection (WAF, geo restriction) | No | Yes |
| Cost and complexity | Lowest | Slightly more |

### Useful extras

Redirection rules (JSON in the website settings), a **redirect** of one bucket to another (for example `example.com` to `www.example.com`), **CORS** configuration if scripts on another origin load your files, and **versioning** so you can roll back a bad deployment.

### Clean-up

```bash
aws s3 rm s3://$SITE_BUCKET --recursive
aws s3 rb s3://$SITE_BUCKET            # remove versions and delete markers too if versioning was on
```

Delete the CloudFront distribution (disable it first), the ACM certificate and the Route 53 records if you created them.

---

## Cheat Sheet and Clean-Up Checklist

### Key facts to remember

| Topic | Fact |
|---|---|
| Root user | MFA on, no access keys, use only for account-level tasks |
| IAM | Global and free. Groups for permissions, roles for services. Default deny, explicit deny wins |
| EC2 Free Tier types | Depend on the account creation date (Lecture 5) |
| Amazon Linux | Use Amazon Linux 2023. Amazon Linux 2 reached end of support on 30 June 2026 |
| Stopped EC2 instance | No compute charge, EBS still charged |
| Public IPv4 address | Charged per hour |
| VPC CIDR | /16 to /28. 5 addresses reserved per subnet |
| Public subnet | Has a route to an internet gateway |
| Private subnet + outbound internet | NAT gateway in a **public** subnet plus a route |
| Security group vs NACL | SG: instance, stateful, allow only. NACL: subnet, stateless, allow and deny |
| S3 bucket names | Globally unique. Bucket lives in one Region |
| S3 object size | Up to 5 TB. Single PUT up to 5 GB |
| S3 website endpoint | HTTP only. Needs a public bucket. Use CloudFront for HTTPS |
| Block Public Access | On by default. Turn it off only for deliberate public buckets |

### Commands at a glance

| Task | Command |
|---|---|
| Who am I? | `aws sts get-caller-identity` |
| Create IAM user and group | `aws iam create-user`, `aws iam create-group`, `aws iam add-user-to-group` |
| Attach a policy | `aws iam attach-group-policy --group-name <g> --policy-arn <arn>` |
| Launch an instance | `aws ec2 run-instances --image-id <ami> --instance-type t3.micro ...` |
| List instances | `aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name]"` |
| Create a VPC | `aws ec2 create-vpc --cidr-block 10.0.0.0/16` |
| Create a bucket | `aws s3api create-bucket --bucket <name> --region <r> --create-bucket-configuration LocationConstraint=<r>` |
| Upload a folder | `aws s3 sync ./site s3://<bucket> --delete` |
| Presigned URL | `aws s3 presign s3://<bucket>/<key> --expires-in 600` |
| Website hosting | `aws s3 website s3://<bucket>/ --index-document index.html --error-document error.html` |

### What costs money (and how to stop it)

| Resource | Why it costs | Stop it |
|---|---|---|
| **NAT gateway** | Hourly plus per GB | Delete it |
| **Elastic IP / public IPv4** | Hourly | Release the Elastic IP, stop or terminate instances |
| **Running EC2 instances** | Per second | Stop or terminate |
| **EBS volumes and snapshots** | Per GB-month, even for stopped instances | Delete unused volumes and old snapshots |
| **S3 storage and requests** | Per GB and per request | Empty and delete buckets, including old versions |
| **CloudFront, Route 53, ACM private CA** | Requests, hosted zones, CA | Delete what you created |
| **Load balancers** | Hourly | Delete |

### Final clean-up checklist

- [ ] Instances terminated, key pairs deleted
- [ ] NAT gateways deleted, Elastic IPs released
- [ ] Security groups, route tables, subnets, internet gateway and VPC deleted
- [ ] IAM test users, groups and custom policies deleted, MFA devices removed
- [ ] S3 buckets emptied (all versions) and deleted
- [ ] CloudFront distributions, Route 53 records and certificates removed
- [ ] *Billing → Bills* and the budget alert checked the next day

---


{% endraw %}
