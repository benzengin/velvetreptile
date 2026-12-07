---
title: "AWS Certified Cloud Practitioner (CLF-C02): Complete Study Guide"
date: 2026-12-07
tags: [aws, cloud-practitioner, clf-c02, certification, iam, s3, ec2, vpc, rds, lambda, cloudformation, study-guide]
---

{% raw %}
# AWS Certified Cloud Practitioner (CLF-C02): Complete Study Guide

These are my study notes for the **AWS Certified Cloud Practitioner (CLF)** exam prep course, combined into one article. They follow the chapter order of the course: cloud basics and exam preparation, management and governance, security, storage, compute, networking, databases, application integration, analytics, developer tools and migration, followed by a summary with exam strategy.

Each section covers one video or topic of the course: the key concepts, the points the exam likes to test, and, where the course has a hands-on lab (**[HOL]**), the typical steps with the matching AWS CLI commands.

## The Exam at a Glance

| Item | Value |
|---|---|
| Exam code | CLF-C02 |
| Level | Foundational, no prerequisites |
| Questions | 65 (50 scored plus 15 unscored) |
| Question types | Multiple choice and multiple response |
| Duration | 90 minutes |
| Passing score | 700 out of 1,000 (scaled score 100-1,000) |
| Fee | 100 USD |
| Validity | 3 years |

| Domain | Weight |
|---|---|
| 1. Cloud Concepts | 24 % |
| 2. Security and Compliance | 30 % |
| 3. Cloud Technology and Services | 34 % |
| 4. Billing, Pricing, and Support | 12 % |

I checked the numbers above against the official exam guide and AWS pages in December 2026. Exam details, service names and prices change from time to time, so look at the current exam guide before you book.

## How to Use This Guide

- **Learn the "what is it for" of each service.** The exam asks which service fits a described situation, rarely how to configure it.
- **Compare similar services.** Many questions test the difference between two services (CloudWatch vs. CloudTrail, Security Group vs. NACL, SQS vs. SNS, and so on). Each chapter has comparison tables.
- **Watch for key words** such as "serverless", "managed", "lowest cost", "highly available", "audit", "encrypt" and "on-premises". They usually point to one service.
- Commands, names and IDs in the lab sections are **examples**. Replace them with your own values. Never use real credentials in a public repository.
- Hands-on labs create real resources. **Delete them afterwards** to avoid charges.
- AWS renames and retires services regularly. Where I know of recent changes, I mention them. Always trust the current console and documentation over any course video or study note.

## Table of Contents

1. [Chapter 1: Introduction](#chapter-1-introduction)
2. [Chapter 2: Cloud Basics and Exam Preparation](#chapter-2-cloud-basics-and-exam-preparation)
3. [Chapter 3: Management and Governance](#chapter-3-management-and-governance)
4. [Chapter 4: Security, Identity and Compliance](#chapter-4-security-identity-and-compliance)
5. [Chapter 5: Storage](#chapter-5-storage)
6. [Chapter 6: Compute](#chapter-6-compute)
7. [Chapter 7: Networking and Content Delivery](#chapter-7-networking-and-content-delivery)
8. [Chapter 8: Database](#chapter-8-database)
9. [Chapter 9: Application Integration](#chapter-9-application-integration)
10. [Chapter 10: Analytics](#chapter-10-analytics)
11. [Chapter 11: Developer Tools](#chapter-11-developer-tools)
12. [Chapter 12: Migration and Transfer](#chapter-12-migration-and-transfer)
13. [Chapter 13: Summary and Exam Strategy](#chapter-13-summary-and-exam-strategy)

---

## Chapter 1: Introduction

The course starts with an introduction video, an HTML page with the course material and a PDF of the slides. Use the slides as your summary sheet and this guide as the longer explanation.

**Suggested study plan**

1. Watch each chapter once and note the services and keywords.
2. Do the hands-on labs in a **fresh AWS account** with a budget alert (see Chapter 3).
3. Re-read the comparison tables in this guide.
4. Take **practice exams** in the exam format (65 questions, 90 minutes) and review every wrong answer.
5. Read the official **exam guide** and the AWS whitepaper overview once before the exam.

---

## Chapter 2: Cloud Basics and Exam Preparation

### 2.1 What Is AWS?

**Amazon Web Services (AWS)** is a cloud platform that provides computing, storage, networking, databases, analytics, security, machine learning and many more services over the internet. You rent resources **on demand** and **pay for what you use**, instead of buying and running your own hardware.

**Global infrastructure**

| Concept | Meaning |
|---|---|
| **Region** | A geographic area with several isolated locations (for example `eu-central-1` = Frankfurt) |
| **Availability Zone (AZ)** | One or more data centers inside a Region with independent power, cooling and network. Each Region has at least three AZs in most cases |
| **Edge location** | A site of the content delivery network (CloudFront, Route 53) close to users |
| **Local Zone** | An extension of a Region closer to a large city, for low-latency workloads |
| **Wavelength Zone** | AWS compute inside 5G networks of telecom providers |
| **Outposts** | AWS infrastructure installed in **your** data center |

How to choose a Region: **compliance and data residency** first, then **latency** to users, then **service availability** and **price**. Data does not leave a Region unless you move it.

For **high availability** use several AZs. For **disaster recovery** or global reach use several Regions.

### 2.2 Your AWS Learning Path

AWS certifications are grouped in levels:

| Level | Examples |
|---|---|
| **Foundational** | Cloud Practitioner, AI Practitioner |
| **Associate** | Solutions Architect, Developer, SysOps Administrator, Data Engineer, Machine Learning Engineer |
| **Professional** | Solutions Architect Professional, DevOps Engineer Professional |
| **Specialty** | Security, Advanced Networking, Machine Learning, and others |

Cloud Practitioner is a good first step for everyone who works with AWS, including non-technical roles. A typical next step is **Solutions Architect Associate**, **Developer Associate** or **SysOps Administrator Associate**. Certifications are valid for **3 years**. Passing a higher certification renews a lower one.

Good free resources: the **AWS Skill Builder** (including the Cloud Practitioner Essentials course), the AWS **whitepapers**, the **AWS Free Tier** and the official **exam guide**.

### 2.3 Overview of the AWS Certification Exam

See the table at the top of this guide for the format and the domain weights.

| Domain | What it covers |
|---|---|
| **Cloud Concepts (24 %)** | Benefits of the AWS Cloud, Well-Architected Framework, Cloud Adoption Framework, migration strategies, cloud economics |
| **Security and Compliance (30 %)** | Shared responsibility model, IAM, security services, compliance resources |
| **Cloud Technology and Services (34 %)** | Deployment and operation methods, global infrastructure, and the core services (compute, storage, network, database, AI/ML, analytics, and more) |
| **Billing, Pricing, and Support (12 %)** | Pricing models, billing and cost tools, support plans |

Exam tips:

- Questions are **scenario based**. Look for the requirement words (cheapest, most secure, least operational effort, fully managed).
- **Eliminate** clearly wrong answers first. There is no penalty for guessing, so never leave a question blank.
- For *multiple response* questions the question says how many answers to choose.
- Flag long questions and come back. 90 minutes is usually enough.
- The score is calculated **for the exam as a whole**. You do not need to pass each domain separately.

### 2.4 Fundamentals of Cloud Computing

**Cloud computing** is the **on-demand delivery of IT resources over the internet with pay-as-you-go pricing.**

| | Traditional on-premises IT | Cloud |
|---|---|---|
| Cost model | Large upfront investment (CapEx) | Pay per use (OpEx) |
| Capacity | Estimate in advance, often over- or under-provisioned | Scale up and down in minutes |
| Time to get resources | Weeks or months | Minutes |
| Maintenance | You run data centers, hardware, power, cooling | The provider does |
| Global reach | Build or rent sites | Deploy to Regions worldwide |

**The six advantages of cloud computing (AWS whitepaper)**

1. **Trade fixed expense for variable expense:** no upfront investment, pay for what you consume.
2. **Benefit from massive economies of scale:** lower prices because AWS aggregates the usage of many customers.
3. **Stop guessing capacity:** scale to demand instead of buying for peak load.
4. **Increase speed and agility:** resources are available in minutes, so experiments are cheap.
5. **Stop spending money running and maintaining data centers:** focus on your business.
6. **Go global in minutes:** deploy in multiple Regions close to your customers.

### 2.5 Characteristics of Cloud Computing

The five essential characteristics (NIST definition):

| Characteristic | Meaning |
|---|---|
| **On-demand self-service** | You provision resources yourself, without talking to a person |
| **Broad network access** | Resources are available over the network from many device types |
| **Resource pooling (multi-tenancy)** | The provider serves many customers from shared resources, logically isolated |
| **Rapid elasticity** | Capacity scales out and in quickly, often automatically |
| **Measured service** | Usage is metered, so you pay for what you use |

Related terms that appear on the exam:

| Term | Meaning |
|---|---|
| **Scalability** | The ability to handle growing load (vertical = bigger machine, horizontal = more machines) |
| **Elasticity** | Scaling **automatically** with demand, both out and in |
| **High availability** | The system keeps working when a component fails (for example several AZs) |
| **Fault tolerance** | The system keeps working **without interruption** when parts fail |
| **Agility** | Fast provisioning and change |

### 2.6 Types of Cloud Computing

**Deployment models**

| Model | Description |
|---|---|
| **Public cloud (cloud-native)** | All resources run in the cloud provider (for example AWS) |
| **Private cloud (on-premises)** | Cloud-like infrastructure in your own data center |
| **Hybrid cloud** | Combination of cloud and on-premises, connected (for example Direct Connect, VPN, Outposts, Storage Gateway) |

**Service models**

| Model | You manage | Provider manages | AWS examples |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service) | OS, runtime, data, apps | Hardware, virtualization, network | Amazon EC2, EBS, VPC |
| **PaaS** (Platform as a Service) | Application and data | Everything below, including OS and runtime | AWS Elastic Beanstalk, RDS |
| **SaaS** (Software as a Service) | Only your use and settings | The whole application | Amazon Chime, Amazon WorkMail, Gmail, Salesforce |

Serverless services (Lambda, Fargate, DynamoDB, S3) go beyond IaaS: you run **no servers at all** and pay per use.

### 2.7 Management Tools

There are several ways to work with AWS:

| Tool | Description |
|---|---|
| **AWS Management Console** | Web interface. Good for learning and one-off tasks |
| **AWS CLI** | Command line tool (`aws`), scriptable |
| **AWS SDKs** | Libraries for Python (boto3), JavaScript, Java, .NET, Go and more |
| **AWS CloudShell** | Browser-based shell with the CLI already set up and your console credentials |
| **AWS CloudFormation / CDK** | Infrastructure as code (Chapter 3) |
| **AWS Console Mobile Application** | Monitoring and simple actions from a phone |

Programmatic access (CLI, SDK, API) uses **access keys** (access key ID plus secret) or, better, **temporary credentials** from IAM Identity Center or roles.

```bash
aws --version
aws configure                      # access key, secret, default region, output format
aws sts get-caller-identity        # which identity am I?
aws s3 ls                          # list S3 buckets
aws ec2 describe-regions --output table
aws configure list-profiles
aws s3 ls --profile dev --region eu-central-1
```

Credentials are stored in `~/.aws/credentials` and settings in `~/.aws/config`. **Never commit access keys to Git.**

### 2.8 Creating an AWS Account

**Steps**

1. Go to the AWS sign-up page and choose a sign-up method.
2. Enter an e-mail address, an account name and a password. This creates the **root user**.
3. Provide contact details and a **payment method**. A payment method is required even for the free plan.
4. Verify your identity (phone or SMS) and choose a **Support plan** (Basic is free and the default).
5. Sign in to the console and choose a **Region**.

**AWS Free Tier (changed in July 2025)**

New accounts choose between two plans:

| | Free plan | Paid plan |
|---|---|---|
| Credits | Up to **$200** (about $100 at sign-up, up to $100 more by trying key services) | Also eligible for the same credits |
| Duration | Up to **6 months** or until the credits are used, whichever comes first | No time limit |
| Charges | None, the account **cannot exceed** the plan. Some services are not available | Pay-as-you-go after the credits are used |
| Support | Basic | Basic or a paid plan |

On the free plan you must upgrade to a paid plan to keep using the account when it ends. The **always-free** offers (over 30 services with monthly free usage) exist under both plans. Joining an AWS Organization upgrades a free plan to a paid plan and the credits expire at once. These rules were current when I checked in December 2026, but read the Free Tier page before you sign up.

**Secure your new account right away**

1. **Enable MFA on the root user** and do not use the root user for daily work.
2. Create an **admin identity** (IAM Identity Center user, or an IAM user with administrator permissions) and work with that.
3. Create a **budget and billing alarm** (Chapter 3, Cost Management Tools).
4. Do **not** create access keys for the root user.
5. Set **alternate contacts** (billing, operations, security).

**Tasks that need the root user** (examples): change the account name, e-mail address or root password; close the account; change or cancel the AWS Support plan; restore IAM permissions if you locked yourself out; some billing and tax settings; certain S3 bucket policy repairs; sign up for GovCloud.

---

## Chapter 3: Management and Governance

How to organize accounts, monitor and audit what happens, track configuration, manage servers, provision infrastructure as code, control costs and follow best practices.

### 3.1 AWS Organizations

**AWS Organizations** lets you manage **several AWS accounts centrally**.

| Concept | Meaning |
|---|---|
| **Management account** | The account that creates the organization and pays the bill |
| **Member accounts** | The other accounts in the organization |
| **Root** | The top-level container |
| **Organizational unit (OU)** | A group of accounts (for example Production, Development), can be nested |
| **Service control policy (SCP)** | A guardrail that sets the **maximum permissions** for accounts or OUs |
| **Consolidated billing** | One bill for all accounts. Usage is combined for volume discounts and for sharing Reserved Instances and Savings Plans |

Why multiple accounts: separate environments and teams, limit the blast radius of mistakes, separate billing, apply different policies.

**Service control policies (SCPs)**

- An SCP **does not grant permissions.** It only **limits** what IAM identities in the account can be allowed to do. An action needs an allow in IAM **and** no block by the SCP.
- SCPs apply to **all users and roles in member accounts, including the root user of the member account**.
- SCPs do **not** apply to the **management account**.
- Typical uses: prevent leaving the organization, deny unused Regions, prevent disabling CloudTrail or Config, deny root user actions.

**Feature sets:** *All features* (SCPs, tag policies and more) or *Consolidated billing only*. **AWS Control Tower** builds a **landing zone** (a pre-configured multi-account environment with guardrails) on top of Organizations. **IAM Identity Center** gives your workforce single sign-on to all accounts.

### 3.2 [HOL] SCP of an Organizational Unit

The lab attaches an SCP (a sample file `SampleSCPs.json`) to an OU and tests it.

Typical steps:

1. Enable Organizations and create an **OU** (for example `Sandbox`), then move a test account into it.
2. In *Policies*, enable **Service control policies**. The `FullAWSAccess` SCP is attached by default.
3. Create a new SCP, attach it to the OU, and detach (or keep) `FullAWSAccess` depending on whether you use a deny list or an allow list.
4. Sign in to the member account and check that the blocked action fails with an explicit deny.

Example SCP (deny all actions outside two Regions, excluding global services). It is only an illustration:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideAllowedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*", "organizations:*", "route53:*", "route53domains:*",
        "cloudfront:*", "support:*", "budgets:*", "sts:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["eu-central-1", "eu-west-1"]
        }
      }
    }
  ]
}
```

Deny-list strategy (allow everything, then deny specific actions) is the easy default. An allow-list strategy (remove `FullAWSAccess` and allow only named services) is stricter but more work.

```bash
aws organizations describe-organization
aws organizations list-accounts
aws organizations list-roots
aws organizations list-organizational-units-for-parent --parent-id r-abcd
aws organizations create-policy --name DenyRegions --type SERVICE_CONTROL_POLICY \
    --description "Region guardrail" --content file://SampleSCPs.json
aws organizations attach-policy --policy-id p-12345678 --target-id ou-abcd-12345678
```

### 3.3 What Is System Monitoring?

**Monitoring** collects and analyzes data about systems so you can detect problems, understand behavior and react. Three kinds of data:

| Data | Question it answers | AWS service |
|---|---|---|
| **Metrics** | How is it performing? (CPU, requests, latency) | CloudWatch Metrics |
| **Logs** | What happened? | CloudWatch Logs, CloudTrail |
| **Traces** | Where does a request spend its time? | AWS X-Ray |

Goals: availability, performance, security, cost and capacity planning. Alerts notify people or trigger automatic actions.

### 3.4 Amazon CloudWatch

**Amazon CloudWatch** is the monitoring and observability service for AWS resources and applications.

| Feature | Purpose |
|---|---|
| **Metrics** | Time-series numbers (CPU utilization, network, request count) |
| **Logs** | Collect, store and search log data |
| **Alarms** | Watch a metric and trigger an action |
| **Dashboards** | Custom graphs of your metrics |
| **EventBridge** (formerly CloudWatch Events) | React to events and run schedules |
| **Logs Insights** | Query language for logs |
| **Synthetics / RUM** | Canaries and real user monitoring |
| **Application Signals / Container Insights** | Application and container monitoring |

Important details:

- EC2 sends basic metrics every **5 minutes** by default. **Detailed monitoring** is **1 minute** (extra cost).
- EC2 does **not** report **memory** or **disk usage** by default. Install the **CloudWatch agent** for those, plus custom logs.
- Metrics are organized by **namespace** (for example `AWS/EC2`), **metric name** and **dimensions** (for example `InstanceId`).

### 3.5 CloudWatch Logs

| Concept | Meaning |
|---|---|
| **Log group** | A collection of log streams that share retention and access settings (for example one application) |
| **Log stream** | A sequence of log events from one source (for example one instance) |
| **Retention** | How long logs are kept (from 1 day to never expire). The default is **never expire**, so set a retention to control cost |
| **Metric filter** | Creates a metric from log patterns (for example count of `ERROR`) |
| **Subscription filter** | Streams logs to Lambda, Kinesis or Firehose |
| **Logs Insights** | SQL-like queries across log groups |
| **Export** | Send logs to S3 |

Sources: EC2 (agent), Lambda (automatic), ECS/EKS, API Gateway, VPC Flow Logs, CloudTrail, Route 53 query logs and more.

```bash
aws logs create-log-group --log-group-name /demo/app
aws logs put-retention-policy --log-group-name /demo/app --retention-in-days 14
aws logs describe-log-groups
aws logs tail /aws/lambda/hello --follow
aws logs filter-log-events --log-group-name /demo/app --filter-pattern ERROR
```

### 3.6 CloudWatch Metrics and Alarms

An **alarm** watches one metric (or a math expression or other alarms) over a number of periods and compares it with a **threshold**.

| Alarm state | Meaning |
|---|---|
| `OK` | The metric is within the threshold |
| `ALARM` | The threshold is breached |
| `INSUFFICIENT_DATA` | Not enough data yet |

Alarm **actions**: send a notification through **SNS**, run an **Auto Scaling** policy, or perform an **EC2 action** (stop, terminate, reboot, recover). **Composite alarms** combine several alarms to reduce noise. **Anomaly detection** learns the normal band of a metric.

```bash
aws cloudwatch put-metric-alarm --alarm-name cpu-high \
    --namespace AWS/EC2 --metric-name CPUUtilization \
    --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
    --statistic Average --period 300 --evaluation-periods 2 \
    --threshold 80 --comparison-operator GreaterThanOrEqualToThreshold \
    --alarm-actions arn:aws:sns:eu-central-1:111122223333:alerts
aws cloudwatch describe-alarms --alarm-names cpu-high
aws cloudwatch set-alarm-state --alarm-name cpu-high --state-value ALARM --state-reason "test"
```

### 3.7 [HOL] CloudWatch Basic Settings

The lab (with a `cloudwatch-basic-putmetric.md` file) typically does these steps:

1. Open the CloudWatch console and browse the **metrics** of an EC2 instance.
2. Publish a **custom metric** with the CLI:

```bash
aws cloudwatch put-metric-data --namespace "MyApp" \
    --metric-name PageViews --value 1 --unit Count
aws cloudwatch put-metric-data --namespace "MyApp" \
    --metric-name Latency --value 123 --unit Milliseconds \
    --dimensions Environment=dev
aws cloudwatch list-metrics --namespace "MyApp"
aws cloudwatch get-metric-statistics --namespace "MyApp" --metric-name PageViews \
    --start-time 2026-12-01T00:00:00Z --end-time 2026-12-01T23:59:59Z \
    --period 300 --statistics Sum
```

3. Create an **alarm** on the custom metric and an **SNS topic** for the notification (confirm the e-mail subscription).
4. Build a **dashboard** with a few widgets.
5. Clean up: delete the alarms, dashboard and test resources.

### 3.8 AWS CloudTrail

**AWS CloudTrail** records **API calls and account activity** (who did what, when, from where). It answers **"who did this?"**.

| Event type | Content |
|---|---|
| **Management events** | Control plane operations (create/delete/change resources, IAM, sign-in). Recorded by default |
| **Data events** | Data plane operations (S3 object reads/writes, Lambda invocations). Off by default, extra cost |
| **Insights events** | Unusual API activity (for example a spike of calls) |

- **Event history** shows the last **90 days** of management events for free in each Region.
- To keep records longer, create a **trail** that delivers logs to an **S3 bucket** (optionally CloudWatch Logs). A trail can be **multi-Region** and **organization-wide**.
- **Log file integrity validation** shows whether log files were changed.
- **CloudTrail Lake** is a managed event data store with SQL queries.

| | CloudWatch | CloudTrail |
|---|---|---|
| Question | **How is it performing?** (metrics, logs, alarms) | **Who did what?** (API activity, audit) |
| Data | Performance metrics, application logs | API calls and account events |

### 3.9 [HOL] CloudTrail Basic Settings

```bash
# look at recent events (event history)
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin --max-results 5
aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=alice

# create a trail that logs to S3
aws cloudtrail create-trail --name org-trail --s3-bucket-name my-trail-bucket \
    --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --name org-trail
aws cloudtrail get-trail-status --name org-trail
aws cloudtrail validate-logs --trail-arn <trail-arn> --start-time 2026-12-01T00:00:00Z
```

The S3 bucket needs a bucket policy that allows `cloudtrail.amazonaws.com` to write. The console creates it for you. Test it by performing an action (for example creating a bucket), then find the event in the log files or the event history.

### 3.10 AWS Config

**AWS Config** records the **configuration of your resources over time** and checks it against **rules**. It answers **"what did it look like and is it compliant?"**.

| Feature | Meaning |
|---|---|
| **Configuration items / timeline** | History of how a resource was configured and related to others |
| **Config rules** | Managed (prebuilt) or custom (Lambda/Guard) rules that evaluate resources as `COMPLIANT` or `NON_COMPLIANT` |
| **Conformance packs** | Collections of rules and remediation actions |
| **Aggregator** | Combine data from multiple accounts and Regions |
| **Remediation** | Fix non-compliant resources automatically through **Systems Manager Automation** |
| **Advanced queries** | SQL-like queries over current resource configuration |

Examples of managed rules: `s3-bucket-public-read-prohibited`, `restricted-ssh`, `encrypted-volumes`, `required-tags`, `root-account-mfa-enabled`.

| | Config | CloudTrail |
|---|---|---|
| Records | Resource **configuration state** and changes | **API calls** (the actor and the action) |
| Use | Compliance, configuration history | Auditing and investigation |

### 3.11 [HOL] Config and Remediation

Typical steps: turn on Config (recorder, S3 bucket for delivery), add a managed rule (for example `s3-bucket-public-read-prohibited` or `restricted-ssh`), create a non-compliant resource, view the finding and set up a **remediation action** (an SSM Automation document such as `AWS-DisablePublicAccessForSecurityGroup`, with an IAM role that allows it to act).

```bash
aws configservice describe-configuration-recorders
aws configservice put-config-rule --config-rule file://rule.json
aws configservice describe-compliance-by-config-rule
aws configservice get-compliance-details-by-config-rule --config-rule-name restricted-ssh
aws configservice put-remediation-configurations --remediation-configurations file://remediation.json
```

### 3.12 AWS Systems Manager

**AWS Systems Manager (SSM)** gives you operational control over servers (EC2 and on-premises) at scale. It needs the **SSM Agent** on the instance and an **instance profile** with the managed policy `AmazonSSMManagedInstanceCore`.

| Capability | Purpose |
|---|---|
| **Session Manager** | Browser or CLI shell **without SSH, open ports or bastion hosts**, with audit logs |
| **Run Command** | Run commands on many instances at once |
| **Patch Manager** | Scan and install patches by schedule and baseline |
| **State Manager** | Keep instances in a defined state |
| **Automation** | Runbooks for common tasks (also used by Config remediation) |
| **Parameter Store** | Hierarchical store for configuration values and secrets (`String`, `SecureString`) |
| **Inventory** | Collect software and configuration data |
| **Fleet Manager** | Central view and management of nodes |
| **Maintenance Windows** | Schedule tasks |
| **OpsCenter / Explorer** | Operational issues and dashboards |

### 3.13 [HOL] Systems Manager: Node Management

```bash
# is the instance managed?
aws ssm describe-instance-information

# start a shell without SSH
aws ssm start-session --target i-0123456789abcdef0     # needs the Session Manager plugin

# run a command on instances
aws ssm send-command --document-name "AWS-RunShellScript" \
    --targets "Key=tag:Environment,Values=dev" \
    --parameters 'commands=["uptime","df -h"]'
aws ssm list-command-invocations --details

# Parameter Store
aws ssm put-parameter --name /app/db/host --value db.example.internal --type String
aws ssm put-parameter --name /app/db/password --value 'S3cret!' --type SecureString
aws ssm get-parameter --name /app/db/password --with-decryption
```

If an instance does not appear: check the **instance profile**, the **SSM Agent** status, and outbound connectivity to the SSM endpoints (internet or VPC endpoints `ssm`, `ssmmessages`, `ec2messages`).

### 3.14 AWS License Manager

**AWS License Manager** helps you manage **software licenses** (Microsoft, Oracle, SAP, IBM and others) from vendors with **bring-your-own-license (BYOL)** models. You define **license rules** (for example number of cores or sockets), track usage in EC2, on-premises servers and other services, and **stop launches** that would exceed the limit. It integrates with AWS Organizations and Systems Manager.

### 3.15 AWS Health

**AWS Health** provides information about **events that may affect your AWS resources**: service issues, scheduled maintenance, and account notifications.

| View | Content |
|---|---|
| **Service health** (public) | Status of AWS services in all Regions |
| **Your account health** | Events that affect **your** resources, with affected resources and guidance |

You can route Health events through **EventBridge** to SNS, e-mail, chat or automation. The **organizational view** shows events across all accounts. The AWS Health API is available with the paid Support plans. The Health Dashboard replaces the older "Personal Health Dashboard".

### 3.16 AWS CloudFormation

**AWS CloudFormation** provisions infrastructure from **templates** (JSON or YAML). This is **infrastructure as code**: repeatable, versioned and reviewable. CloudFormation itself is free. You pay for the resources it creates.

| Concept | Meaning |
|---|---|
| **Template** | The description of resources, parameters, mappings, conditions and outputs |
| **Stack** | The set of resources created from a template, managed as one unit |
| **StackSets** | Deploy a stack to multiple accounts and Regions |
| **Change set** | A preview of what an update will change |
| **Drift detection** | Finds resources changed outside CloudFormation |
| **Rollback** | Return to the last good state when a create/update fails |
| **Stack policy** | Protects resources in a stack from unintended updates |

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Example stack with an S3 bucket
Parameters:
  BucketSuffix:
    Type: String
    Default: demo
Resources:
  DataBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    Properties:
      BucketName: !Sub "my-data-${AWS::AccountId}-${BucketSuffix}"
      VersioningConfiguration:
        Status: Enabled
Outputs:
  BucketArn:
    Value: !GetAtt DataBucket.Arn
```

Intrinsic functions: `!Ref`, `!GetAtt`, `!Sub`, `!Join`, `!FindInMap`, `!If`, `!ImportValue`. The AWS **CDK** lets you write the same infrastructure in a programming language that generates CloudFormation templates.

```bash
aws cloudformation validate-template --template-body file://template.yaml
aws cloudformation create-stack --stack-name demo --template-body file://template.yaml
aws cloudformation describe-stacks --stack-name demo
aws cloudformation describe-stack-events --stack-name demo
aws cloudformation delete-stack --stack-name demo
```

### 3.17 CloudFormation: Change Sets

A **change set** shows **what would change** before you apply an update. It tells you which resources are added, modified or **replaced** (replacement means the old resource is deleted and a new one created).

```bash
aws cloudformation create-change-set --stack-name demo --change-set-name cs1 \
    --template-body file://template-v2.yaml
aws cloudformation describe-change-set --stack-name demo --change-set-name cs1
aws cloudformation execute-change-set --stack-name demo --change-set-name cs1
aws cloudformation delete-change-set --stack-name demo --change-set-name cs1
```

### 3.18 CloudFormation: Drift Detection

**Drift** is a difference between the template and the real resources, for example somebody changed a security group in the console.

```bash
aws cloudformation detect-stack-drift --stack-name demo
aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id <id>
aws cloudformation describe-stack-resource-drifts --stack-name demo \
    --stack-resource-drift-status-filters MODIFIED DELETED
```

Status values: `IN_SYNC`, `MODIFIED`, `DELETED`, `NOT_CHECKED`. Fix drift by changing the resource back, or update the template to match and apply it. Drift detection only **reports**.

### 3.19 CloudFormation: Rollback

If creating a stack fails, CloudFormation **rolls back** and deletes what it created (`ROLLBACK_COMPLETE`). If an **update** fails, it returns to the previous state (`UPDATE_ROLLBACK_COMPLETE`).

| Status | Meaning |
|---|---|
| `CREATE_FAILED` / `ROLLBACK_IN_PROGRESS` / `ROLLBACK_COMPLETE` | The creation failed and was rolled back. The stack must be deleted before reusing the name |
| `UPDATE_ROLLBACK_COMPLETE` | An update failed and returned to the old state |
| `UPDATE_ROLLBACK_FAILED` | The rollback itself failed: fix the cause, then `continue-update-rollback` |

```bash
aws cloudformation create-stack --stack-name demo --template-body file://t.yaml --disable-rollback
aws cloudformation continue-update-rollback --stack-name demo
```

You can configure **rollback triggers** (CloudWatch alarms that cause a rollback). Use **termination protection** and `DeletionPolicy: Retain` or `Snapshot` for important resources.

### 3.20 [HOL] CloudFormation: Rollback, Change Set, Drift Detection

The lab (with a `cfn_rollback_changeset_stackpolicy.md` file) combines the three topics:

1. Create a stack with a simple template (for example an S3 bucket or a security group).
2. **Break an update on purpose** (for example reference a resource that does not exist) and watch the **rollback**.
3. Create a **change set** for a correct update and read the preview before executing it.
4. Change a resource by hand in the console and run **drift detection**.
5. Add a **stack policy** to protect a resource:

```json
{
  "Statement": [
    { "Effect": "Allow", "Action": "Update:*", "Principal": "*", "Resource": "*" },
    { "Effect": "Deny",  "Action": ["Update:Replace", "Update:Delete"], "Principal": "*",
      "Resource": "LogicalResourceId/DataBucket" }
  ]
}
```

```bash
aws cloudformation set-stack-policy --stack-name demo --stack-policy-body file://stack-policy.json
aws cloudformation get-stack-policy --stack-name demo
```

6. Delete the stack to clean up.

### 3.21 Cost Management Tools

| Tool | Purpose |
|---|---|
| **Billing and Cost Management console** | Bills, payment, credits, Free Tier usage |
| **AWS Cost Explorer** | Visualize and analyze cost and usage, forecasts, rightsizing and Savings Plans recommendations |
| **AWS Budgets** | Set cost or usage budgets with alerts (e-mail/SNS), and budget actions |
| **Cost and Usage Report / Data Exports** | The most detailed cost data, delivered to S3 |
| **Cost allocation tags** | Tag resources and see cost by project, team or environment (must be activated in Billing) |
| **AWS Cost Anomaly Detection** | Detects unusual spend with machine learning |
| **AWS Pricing Calculator** | Estimate the cost of a planned architecture |
| **AWS Compute Optimizer** | Rightsizing recommendations for EC2, EBS, Lambda and more |
| **Savings Plans / Reserved Instances** | Discounts for committed usage |
| **Migration Evaluator** | Business case and total cost of ownership (TCO) for moving to AWS |
| **Consolidated billing (Organizations)** | One bill, combined volume discounts |

**Pricing models (compute)**

| Model | Description | Typical saving |
|---|---|---|
| **On-Demand** | Pay by the second or hour, no commitment | Baseline |
| **Savings Plans** | Commit to a **dollar amount per hour** for 1 or 3 years (Compute or EC2 Instance Savings Plans) | Up to about 72 % |
| **Reserved Instances** | Commit to an instance configuration for 1 or 3 years (Standard or Convertible) | Up to about 72 % |
| **Spot Instances** | Spare capacity, can be **interrupted** with a 2-minute notice | Up to about 90 % |
| **Dedicated Hosts / Instances** | Physical servers for you, for licensing or compliance | Higher cost |

**Pricing principles:** pay as you go; pay less when you reserve; pay less when you use more (volume discounts, for example S3 tiered pricing); **data transfer into AWS is free**, transfer **out** to the internet and between Regions costs money; transfer between AZs usually costs a little; some services have a **free tier**.

**Billing and budgets in practice**

```bash
aws budgets describe-budgets --account-id 111122223333
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-05 \
    --granularity DAILY --metrics UnblendedCost
```

### 3.22 [HOL] Cost Management Tools

Typical lab steps:

1. Turn on **Cost Explorer** (data appears after about 24 hours).
2. Create a **monthly cost budget** (for example 10 USD) with alerts at 80 % and 100 % (actual) and 100 % (forecast), sent to your e-mail.
3. Activate **cost allocation tags** and filter Cost Explorer by tag.
4. Look at the **Free Tier usage** page, and create a **billing alarm** or budget as a safety net.
5. Try the **Pricing Calculator** to estimate an EC2 plus S3 plus RDS setup.

### 3.23 AWS Trusted Advisor and the Well-Architected Framework

**AWS Trusted Advisor** inspects your account and gives **recommendations** based on best practices.

| Category | Examples |
|---|---|
| **Cost optimization** | Idle load balancers, unused EBS volumes, underused instances |
| **Performance** | Over-utilized instances, high-utilization services |
| **Security** | Open security group ports, S3 bucket permissions, root MFA, exposed access keys |
| **Fault tolerance** | Missing backups, single-AZ resources |
| **Service quotas** | Resources close to a quota |
| **Operational excellence** | Operational best practices |

Basic accounts see only a limited set of core checks (mainly security and quotas). The **full set of checks** and the API need a paid Support plan (Business Support+, Enterprise Support or Unified Operations; the older Business and Enterprise plans too).

**AWS Well-Architected Framework**: six pillars:

| Pillar | Idea |
|---|---|
| **Operational excellence** | Run and monitor systems, improve processes (automation, small reversible changes) |
| **Security** | Protect data and systems (least privilege, traceability, encryption) |
| **Reliability** | Recover from failure and meet demand (multi-AZ, backups, scaling) |
| **Performance efficiency** | Use resources efficiently (right services, serverless, experiments) |
| **Cost optimization** | Avoid unnecessary cost (right-sizing, pay-per-use, measure) |
| **Sustainability** | Minimize the environmental impact (efficiency, shared resources) |

The **AWS Well-Architected Tool** (free) lets you review a workload against these pillars. The **AWS Cloud Adoption Framework (CAF)** is a separate guide for the **organizational** side of a cloud journey, with perspectives such as Business, People, Governance, Platform, Security and Operations.

**Chapter 3 cheat sheet**

| Need | Service |
|---|---|
| Manage many accounts, apply guardrails | Organizations (SCPs), Control Tower |
| Metrics, alarms, logs | CloudWatch |
| Who made which API call | CloudTrail |
| Resource configuration history and compliance | Config |
| Manage and patch servers, shell without SSH | Systems Manager |
| Track software licenses | License Manager |
| Events affecting my resources | AWS Health |
| Infrastructure as code | CloudFormation (or CDK) |
| Cost visibility, budgets, forecasts | Cost Explorer, Budgets, Cost and Usage Report |
| Best-practice checks of my account | Trusted Advisor |
| Review an architecture | Well-Architected Tool |

---

## Chapter 4: Security, Identity and Compliance

This domain is **30 % of the exam**, the biggest one. Know the shared responsibility model, IAM, encryption, threat detection and protection services.

### 4.1 The Shared Responsibility Model

Security is a **shared** job between AWS and you.

| | Who | What |
|---|---|---|
| **Security OF the cloud** | **AWS** | Physical data centers, hardware, network, the virtualization layer, and the managed-service software |
| **Security IN the cloud** | **You** | Your data, IAM users/roles/permissions, OS patches on EC2, network settings (security groups), application code, client- and server-side encryption |

How it shifts with the service type:

| Service type | Example | You are responsible for |
|---|---|---|
| **Infrastructure (IaaS)** | EC2 | Guest OS, patches, firewall, applications, data, IAM |
| **Container / platform** | RDS, Elastic Beanstalk | Data, access control, database settings, security groups (AWS patches the OS and DB engine) |
| **Abstracted / serverless** | S3, DynamoDB, Lambda | Data, IAM policies, encryption settings, bucket permissions |

**Shared controls** apply to both sides, for example patch management (AWS patches the infrastructure, you patch your guest OS and apps), configuration management, and awareness and training. **Inherited controls** you get from AWS, such as physical security.

### 4.2 AWS IAM (Identity and Access Management)

**IAM** controls **who** (authentication) can do **what** (authorization) on **which resources**. It is a **global** service and **free**.

| Element | Description |
|---|---|
| **Root user** | The account owner with unrestricted access. Secure it with MFA and avoid daily use |
| **IAM user** | A person or application with long-term credentials (password, access keys) |
| **IAM group** | A set of users. Attach policies to the group. A group cannot contain other groups and cannot be a principal in a policy |
| **IAM role** | An identity **without** long-term credentials. Anyone allowed (a service, another account, a federated user) **assumes** the role and gets **temporary credentials** from AWS STS |
| **Policy** | A JSON document that defines permissions |
| **MFA** | A second factor (virtual authenticator app, passkey/security key, hardware token) |

**Best practices**

1. Lock down the **root user**: MFA, no access keys, use only when required.
2. Use **IAM Identity Center** or federation for people, **roles** for applications and AWS services (for example an EC2 instance profile) instead of long-term access keys.
3. Apply **least privilege**: start with no access and add what is needed.
4. Use **groups** to assign permissions.
5. Enforce **MFA** and a strong **password policy**. **Rotate** credentials and remove unused ones (the **credential report** and **IAM Access Advisor** help).
6. Use **conditions** and **permission boundaries** where useful, and monitor with **CloudTrail**.

**IAM Identity Center** (successor of AWS Single Sign-On) provides single sign-on to multiple accounts and applications with permission sets. It is the recommended way to give your workforce access to AWS. **IAM Access Analyzer** finds resources shared with external entities and helps generate least-privilege policies. **AWS Directory Service** provides managed Microsoft Active Directory.

```bash
aws iam create-user --user-name alice
aws iam create-group --group-name developers
aws iam add-user-to-group --group-name developers --user-name alice
aws iam attach-group-policy --group-name developers --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam list-attached-group-policies --group-name developers
aws iam generate-credential-report && aws iam get-credential-report
aws sts get-caller-identity
```

### 4.3 IAM Policies

A policy lists **statements**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReportsBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::my-reports", "arn:aws:s3:::my-reports/*"],
      "Condition": { "IpAddress": { "aws:SourceIp": "203.0.113.0/24" } }
    }
  ]
}
```

| Element | Meaning |
|---|---|
| `Effect` | `Allow` or `Deny` |
| `Action` | The API actions (`service:Action`, wildcards allowed) |
| `Resource` | The affected resources (ARNs) |
| `Principal` | Who (only in resource-based and trust policies) |
| `Condition` | Optional restrictions (IP, time, MFA, tags, Region) |

**Policy types**

| Type | Attached to | Notes |
|---|---|---|
| **Identity-based** | Users, groups, roles | AWS managed, customer managed, or inline |
| **Resource-based** | A resource (S3 bucket policy, SQS queue policy, KMS key policy, role trust policy) | Contains a `Principal` |
| **Permissions boundary** | A user or role | Sets the **maximum** permissions an identity-based policy can grant |
| **SCP** | Accounts or OUs in Organizations | Maximum permissions for accounts |
| **Session policy** | A temporary session | Limits a session |

**Evaluation logic:** by default everything is **denied** (implicit deny). An **explicit Deny always wins**, then an explicit Allow is needed.

**AWS managed policies** (for example `AdministratorAccess`, `ReadOnlyAccess`, `AmazonS3FullAccess`) are maintained by AWS. **Customer managed policies** are yours and reusable. **Inline policies** belong to one identity only. Prefer managed policies.

### 4.4 [HOL] ABAC and RBAC

**RBAC (role-based access control)** gives permissions to **roles or groups** by job function (for example `Developers`, `Auditors`).

**ABAC (attribute-based access control)** gives permissions based on **attributes (tags)** of the user and the resource. It scales better because you do not edit a policy for each new project: you tag people and resources.

Example ABAC policy: a user can start and stop only EC2 instances whose `Project` tag equals the user's own `Project` tag.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/Project": "${aws:PrincipalTag/Project}" }
      }
    }
  ]
}
```

Typical lab steps: create users with the tag `Project=Alpha` or `Project=Beta`, create instances with matching tags, attach the policy (or a role), and test that each user can only manage his own project's instances.

| | RBAC | ABAC |
|---|---|---|
| Based on | Role / group membership | Tags (attributes) |
| Scaling | New policy for each new group of resources | Same policy, just tag new resources |
| Complexity | Simpler to understand | Needs a disciplined tagging strategy |

### 4.5 Amazon Cognito

**Amazon Cognito** adds **sign-up, sign-in and access control for the users of your web and mobile apps** (customer identity).

| Component | Purpose |
|---|---|
| **User pool** | A user directory: sign-up/sign-in, MFA, password rules, social and enterprise identity providers (Google, Facebook, Apple, SAML, OIDC). Returns **JWT tokens** |
| **Identity pool** (federated identities) | Exchanges a token for **temporary AWS credentials** so that users can access AWS resources (for example upload to S3) |

Use Cognito for **application users**. Use **IAM Identity Center** for your **workforce** (employees accessing AWS accounts).

### 4.6 Encryption

| Term | Meaning |
|---|---|
| **Encryption at rest** | Data is encrypted where it is stored (S3, EBS, RDS, DynamoDB) |
| **Encryption in transit** | Data is encrypted while moving (**TLS/HTTPS**) |
| **Symmetric** | One key encrypts and decrypts (AES-256) |
| **Asymmetric** | A public/private key pair |
| **Envelope encryption** | A data key encrypts the data and a master key (KMS) encrypts the data key |
| **Server-side encryption (SSE)** | The service encrypts for you |
| **Client-side encryption** | You encrypt before you upload |

Most AWS services integrate with **KMS** and can encrypt with a single setting. New S3 objects are encrypted by default.

### 4.7 AWS KMS (Key Management Service)

**AWS KMS** creates and manages **encryption keys** and controls their use. Keys never leave KMS unencrypted. KMS is integrated with **CloudTrail**, so each use of a key is logged.

| Key type | Description |
|---|---|
| **AWS owned keys** | Used by AWS in many services, invisible to you, free |
| **AWS managed keys** | Created for your account by a service (for example `aws/s3`), you can view them, AWS manages rotation |
| **Customer managed keys** | You create and control (key policy, rotation, enable/disable, schedule deletion). Monthly fee plus request charges |

- Access is controlled by the **key policy** (and optionally IAM policies and **grants**).
- **Automatic rotation** can be enabled for customer managed keys.
- Keys are **Regional**. **Multi-Region keys** exist for cross-Region use.
- Deleting a key has a **waiting period of 7 to 30 days**.
- The direct `Encrypt` API handles up to 4 KB. For bigger data use **envelope encryption** with `GenerateDataKey`.
- **AWS CloudHSM** gives you a **dedicated hardware security module** (single-tenant, FIPS 140 validated) when you need full control of the keys.

### 4.8 [HOL] KMS Basic Settings

```bash
aws kms create-key --description "demo key"
aws kms create-alias --alias-name alias/demo --target-key-id <key-id>
aws kms list-keys
aws kms enable-key-rotation --key-id <key-id>
aws kms get-key-rotation-status --key-id <key-id>

# encrypt and decrypt a small file
echo "my secret" > secret.txt
aws kms encrypt --key-id alias/demo --plaintext fileb://secret.txt \
    --query CiphertextBlob --output text | base64 --decode > secret.enc
aws kms decrypt --ciphertext-blob fileb://secret.enc \
    --query Plaintext --output text | base64 --decode

# schedule deletion (7 to 30 days) to avoid ongoing cost
aws kms schedule-key-deletion --key-id <key-id> --pending-window-in-days 7
```

In the console you also look at the key policy and the CloudTrail events for the key usage.

### 4.9 AWS Certificate Manager (ACM)

**AWS Certificate Manager** provisions, manages and deploys **SSL/TLS certificates**.

- **Public certificates** from ACM are **free** for use with integrated services: Elastic Load Balancing, CloudFront, API Gateway and others. ACM can **renew automatically** (with DNS validation through Route 53 it is the easiest way).
- Certificates are **Regional**. For CloudFront the certificate must be requested in **us-east-1**.
- You **cannot install ACM public certificates on an EC2 server directly** (the private key is not available), unless you use the exportable option AWS introduced in 2025, which has an extra fee. Check the current ACM documentation.
- **AWS Private CA** issues **private** certificates for internal use (a paid service).
- Validation methods: **DNS** (preferred) or **e-mail**.

### 4.10 AWS Secrets Manager

**Secrets Manager** stores and **rotates** secrets such as database credentials, API keys and tokens. Secrets are **encrypted with KMS**, access is controlled by **IAM**, and applications fetch them with an API call instead of storing passwords in code or config.

| Feature | Meaning |
|---|---|
| **Automatic rotation** | Rotates secrets on a schedule with a Lambda function. Built in for RDS, Aurora, Redshift and DocumentDB |
| **Versions** | Staging labels `AWSCURRENT` and `AWSPREVIOUS` |
| **Replication** | Replicate to other Regions |
| **Resource policy** | Cross-account access |
| **Pricing** | Per secret per month plus per 10,000 API calls |

| | Secrets Manager | Systems Manager Parameter Store |
|---|---|---|
| Purpose | Secrets with **rotation** | Configuration values and simple secrets |
| Rotation | Built in | Not built in |
| Cost | Charged per secret | Standard parameters are free |
| Encryption | Always (KMS) | Optional (`SecureString`) |

### 4.11 [HOL] Secrets Manager Basic Settings

```bash
aws secretsmanager create-secret --name prod/app/db \
    --secret-string '{"username":"admin","password":"S3cr3t!"}'
aws secretsmanager list-secrets
aws secretsmanager get-secret-value --secret-id prod/app/db --query SecretString --output text
aws secretsmanager put-secret-value --secret-id prod/app/db \
    --secret-string '{"username":"admin","password":"N3wS3cr3t!"}'
aws secretsmanager describe-secret --secret-id prod/app/db
aws secretsmanager rotate-secret --secret-id prod/app/db --rotation-lambda-arn <lambda-arn> \
    --rotation-rules AutomaticallyAfterDays=30
aws secretsmanager delete-secret --secret-id prod/app/db --recovery-window-in-days 7
```

Grant the application role permission `secretsmanager:GetSecretValue` for this secret only. A secret deleted with a recovery window can be restored until the window ends.

### 4.12 Threat Detection

| Service | Purpose |
|---|---|
| **Amazon Macie** | Discovers **sensitive data** (PII, financial data) in **S3** with machine learning |
| **Amazon GuardDuty** | **Threat detection** by analyzing CloudTrail, VPC Flow Logs, DNS logs and more |
| **Amazon Detective** | **Investigates** findings and finds the root cause with graphs |
| **Amazon Inspector** | **Vulnerability scanning** of EC2, container images (ECR) and Lambda |
| **AWS Security Hub** | **Aggregates** findings from many services with compliance checks |

### 4.13 Amazon Macie

Macie scans **S3 buckets** for sensitive data such as **names, addresses, credit card numbers and credentials**, and evaluates bucket security (public access, unencrypted buckets, sharing with other accounts). Findings go to **EventBridge** and **Security Hub**. Use it for data privacy and compliance (GDPR, HIPAA).

### 4.14 Amazon GuardDuty

GuardDuty is a **continuous threat detection service**. You enable it with one click and it needs **no agents**. It analyzes:

- **CloudTrail** management and data events
- **VPC Flow Logs**
- **DNS query logs**
- and extra protection plans for S3, EKS, Lambda, RDS login activity, malware scanning for EBS volumes and S3 objects, and runtime monitoring

It detects things like crypto-mining, communication with known malicious IPs, unusual API calls, brute-force attempts and credential exfiltration. Findings have a **severity** and can trigger **EventBridge** rules, Lambda automation or notifications. GuardDuty can be managed across accounts through Organizations (delegated administrator).

### 4.15 Amazon Detective

Detective **collects and links** data from CloudTrail, VPC Flow Logs, GuardDuty findings and more into a **graph**. Use it to **investigate** a finding: what did the suspicious IP or role do, which resources were touched, how does it differ from normal behavior.

**GuardDuty detects, Detective investigates.**

### 4.16 AWS WAF

**AWS WAF** is a **web application firewall (Layer 7)** that filters HTTP(S) requests.

- You create a **web ACL** with **rules** (allow, block, count, CAPTCHA) and attach it to **CloudFront**, an **Application Load Balancer**, **API Gateway**, **AppSync**, a Cognito user pool, App Runner or Verified Access.
- Rules can match IP addresses, geography, headers, body, SQL injection and cross-site scripting patterns, and **rate limits** (rate-based rules).
- **AWS Managed Rules** and marketplace rule groups provide ready-made protection (OWASP-style, bot control, known bad inputs).

### 4.17 AWS Network Firewall

**AWS Network Firewall** is a **managed network firewall and intrusion prevention service for your VPC**. It filters traffic at the **VPC level** (Layers 3 to 7): stateless and stateful rules, domain-name filtering and **Suricata-compatible** intrusion rules. You deploy it in **dedicated firewall subnets** and route traffic through it. **AWS Firewall Manager** manages WAF, Shield Advanced, Network Firewall and security group policies across accounts.

| | Security group | NACL | WAF | Network Firewall |
|---|---|---|---|---|
| Level | Instance | Subnet | HTTP(S) requests (L7) | VPC traffic (L3-L7) |
| Stateful | Yes | No | n/a | Both |

### 4.18 AWS Shield

**AWS Shield** protects against **DDoS attacks**.

| | Shield Standard | Shield Advanced |
|---|---|---|
| Cost | **Free**, automatic for all customers | Paid subscription (monthly fee with a 1-year commitment, plus data transfer) |
| Protection | Common network and transport layer attacks (Layer 3/4) | Larger attacks, with Layer 7 protection together with WAF |
| Extras | none | 24/7 **Shield Response Team (SRT)**, attack visibility and diagnostics, **DDoS cost protection**, automatic application-layer mitigation |
| Protects | CloudFront, Route 53, and others | CloudFront, Route 53, Global Accelerator, ELB, Elastic IPs |

Reduce your attack surface and absorb attacks with **CloudFront**, **Route 53** and **Auto Scaling**.

### 4.19 Compliance Resources

| Service | Purpose |
|---|---|
| **AWS Artifact** | **Portal for compliance reports and agreements** (SOC, PCI, ISO certifications; sign a BAA for HIPAA). Free |
| **AWS Audit Manager** | Continuously collect evidence for audits |
| **AWS Config** | Check configuration against rules (Chapter 3) |
| **AWS Security Hub** | Compliance checks against standards (CIS, PCI DSS, AWS best practices) |
| **AWS Trusted Advisor** | Security checks (Chapter 3) |
| **AWS Control Tower** | Governance guardrails for a multi-account setup |

AWS supports many compliance programs (ISO 27001, SOC 1/2/3, PCI DSS, HIPAA, GDPR support, FedRAMP). **You are still responsible for using AWS in a compliant way.** Compliance is also a shared responsibility.

**Chapter 4 cheat sheet**

| Question | Answer |
|---|---|
| Who handles OS patching of an EC2 instance? | **You** |
| Who handles patching of the RDS database engine? | **AWS** |
| Grant AWS services or cross-account access without long-term keys | **IAM role** |
| Employees sign in to many accounts with SSO | **IAM Identity Center** |
| Sign-in for the users of my mobile app | **Cognito** |
| Create and control encryption keys, audited | **KMS** |
| Single-tenant hardware key storage | **CloudHSM** |
| Free public TLS certificates | **ACM** |
| Store and rotate database passwords | **Secrets Manager** |
| Find PII in S3 | **Macie** |
| Detect threats, malicious activity | **GuardDuty** |
| Investigate a security finding | **Detective** |
| Scan EC2/containers for vulnerabilities | **Inspector** |
| Block SQL injection and XSS | **WAF** |
| Network-level firewall in the VPC | **Network Firewall** |
| Protect from DDoS | **Shield** (Standard is free) |
| Download compliance reports | **Artifact** |
| Central view of security findings | **Security Hub** |

---

## Chapter 5: Storage

### 5.1 Storage Types

| Type | What it is | AWS service | Typical use |
|---|---|---|---|
| **Object storage** | Files (objects) with metadata in a flat namespace, accessed over HTTP APIs | **Amazon S3**, S3 Glacier | Backups, data lakes, static websites, media |
| **Block storage** | Raw volumes, like a hard disk, attached to one server | **Amazon EBS**, instance store | Operating systems, databases |
| **File storage** | Shared file system with folders, accessed over NFS or SMB | **Amazon EFS**, **Amazon FSx** | Shared content, home directories, lift-and-shift apps |
| **Hybrid storage** | On-premises access to cloud storage | **AWS Storage Gateway** | Backup, tiering, migration |
| **Backup** | Centralized backup management | **AWS Backup** | Policy-based backups |

### 5.2 Amazon S3 (Simple Storage Service)

**S3** is **object storage** with virtually unlimited capacity, designed for **99.999999999 % (11 nines) durability**. Objects are stored in **buckets**.

| Fact | Detail |
|---|---|
| Bucket names | **Globally unique**, 3-63 characters, lowercase |
| Bucket scope | Created in **one Region**. Data stays there unless you replicate it |
| Object | Key (name), value (data up to **5 TB**), metadata, version ID |
| Upload | One PUT up to **5 GB**. Use **multipart upload** above 100 MB and for more than 5 GB |
| Consistency | **Strong read-after-write** consistency |
| Encryption | All new objects are encrypted by default with **SSE-S3**. Other options: SSE-KMS, SSE-C, client-side |
| Access | Console, CLI, SDK, REST API, `https://bucket.s3.region.amazonaws.com/key` |

**Storage classes**

| Class | Use | Retrieval | Min. storage duration |
|---|---|---|---|
| **S3 Standard** | Frequently accessed data | Milliseconds | none |
| **S3 Intelligent-Tiering** | Unknown or changing access patterns, **moves objects automatically** between tiers (small monitoring fee per object) | Milliseconds (archive tiers optional) | none |
| **S3 Standard-IA** | Infrequent access, rapid retrieval, **multi-AZ** | Milliseconds, retrieval fee | 30 days |
| **S3 One Zone-IA** | Infrequent access, re-creatable data, **one AZ only** (cheaper, lost if the AZ is lost) | Milliseconds, retrieval fee | 30 days |
| **S3 Glacier Instant Retrieval** | Archive with rare access, **millisecond** access | Milliseconds | 90 days |
| **S3 Glacier Flexible Retrieval** | Archive, retrieval in minutes to hours | Expedited 1-5 min, Standard 3-5 h, Bulk 5-12 h | 90 days |
| **S3 Glacier Deep Archive** | **Cheapest**, long-term archive (7-10+ years), compliance data | Standard within 12 h, Bulk within 48 h | 180 days |
| **S3 Express One Zone** | Very low latency (single-digit milliseconds) for frequently accessed data, one AZ | Milliseconds | none |

**Features**

| Feature | Purpose |
|---|---|
| **Versioning** | Keep multiple versions of an object. Protects against overwrite and delete (a delete adds a delete marker) |
| **Lifecycle rules** | Move objects between classes and expire them automatically (for example to Glacier after 90 days, delete after 365 days) |
| **Replication** | **CRR** (cross-Region) and **SRR** (same-Region). Needs versioning on both buckets |
| **Object Lock** | **WORM** (write once, read many): governance or compliance retention mode and legal holds |
| **MFA Delete** | Require MFA to delete versions |
| **Static website hosting** | Serve a static site (HTTP only, use **CloudFront** for HTTPS and custom domains) |
| **Transfer Acceleration** | Faster uploads over long distances using edge locations |
| **Event notifications** | Trigger Lambda, SQS, SNS or EventBridge on object events |
| **S3 Select / Athena** | Query data in place |
| **Requester Pays** | The requester pays for downloads |
| **Storage Lens / Inventory** | Visibility into usage and objects |

**Pricing components:** storage (per GB-month, depends on class), **requests**, **data retrieval** for IA and archive classes, **data transfer out** to the internet (transfer **in** is free, and transfer to CloudFront is free), and management features. You pay nothing for an empty bucket.

### 5.3 Amazon S3 Access Control

| Method | Description |
|---|---|
| **IAM policies** | Permissions for users and roles in your account |
| **Bucket policies** | Resource-based JSON policy on the bucket. Also for **cross-account** access and public access |
| **ACLs** (access control lists) | Legacy per-object or per-bucket permissions. **Disabled by default** on new buckets (*Bucket owner enforced*). Avoid |
| **Block Public Access** | Account- and bucket-level safety switch that overrides policies and ACLs that would make data public. **On by default** for new buckets |
| **Pre-signed URLs** | Temporary link to one object for a user without AWS credentials |
| **Access Points** | Named endpoints with their own policies, simplify access for many applications |
| **VPC endpoints** | Reach S3 privately from a VPC (gateway endpoint is free) |
| **Access Analyzer for S3** | Shows buckets shared publicly or with other accounts |

Example bucket policy: **deny all requests that do not use HTTPS**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

**Never make a bucket public unless it is intended** (for example a public website). Most data leaks come from public buckets.

### 5.4 [HOL] S3 Basic Settings

```bash
# create a bucket (outside us-east-1 a location constraint is required)
aws s3api create-bucket --bucket my-unique-bucket-12345 --region eu-central-1 \
    --create-bucket-configuration LocationConstraint=eu-central-1
aws s3 ls

# upload, list, download, sync, delete
aws s3 cp hello.txt s3://my-unique-bucket-12345/
aws s3 cp hello.txt s3://my-unique-bucket-12345/archive/ --storage-class STANDARD_IA
aws s3 ls s3://my-unique-bucket-12345/ --recursive --human-readable
aws s3 cp s3://my-unique-bucket-12345/hello.txt ./copy.txt
aws s3 sync ./site s3://my-unique-bucket-12345/site --delete
aws s3 rm s3://my-unique-bucket-12345/hello.txt

# versioning and a pre-signed URL
aws s3api put-bucket-versioning --bucket my-unique-bucket-12345 \
    --versioning-configuration Status=Enabled
aws s3api list-object-versions --bucket my-unique-bucket-12345
aws s3 presign s3://my-unique-bucket-12345/hello.txt --expires-in 3600

# lifecycle rule
aws s3api put-bucket-lifecycle-configuration --bucket my-unique-bucket-12345 \
    --lifecycle-configuration file://lifecycle.json

# clean up (also deletes all objects)
aws s3 rb s3://my-unique-bucket-12345 --force
```

`lifecycle.json`:

```json
{
  "Rules": [
    {
      "ID": "archive-then-expire",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 365 }
    }
  ]
}
```

In the console the lab typically also covers: **Block Public Access**, **default encryption**, **static website hosting** (index document, public read policy) and **bucket versioning**.

### 5.5 AWS Storage Gateway

**Storage Gateway** connects **on-premises applications to cloud storage** through a local virtual or hardware appliance with a **local cache**. Typical uses: hybrid storage, backup and archive, disaster recovery, and migration.

| Gateway | Protocol | Backed by | Use |
|---|---|---|---|
| **S3 File Gateway** | NFS, SMB | S3 | Files as objects in S3, with local cache |
| **FSx File Gateway** | SMB | FSx for Windows File Server | Low-latency access to Windows file shares (closed to new customers in 2024) |
| **Volume Gateway** | iSCSI | S3 + EBS snapshots | Block volumes: **cached** (data in AWS, hot data local) or **stored** (all data local, async backup to AWS) |
| **Tape Gateway** | iSCSI VTL | S3 Glacier | Replace physical tape libraries and backup software |

The gateway runs as a VM (VMware ESXi, Hyper-V, KVM), a **hardware appliance**, or on EC2.

### 5.6 Storage for Compute: EBS and EFS

**Amazon EBS (Elastic Block Store)** is **block storage for a single EC2 instance**.

- A volume lives in **one Availability Zone** and attaches to instances **in the same AZ**.
- It is **persistent**: data survives stop and start. The root volume is deleted on termination by default (additional volumes are not).
- **Snapshots** are incremental backups stored in S3 (managed by AWS). You can create a volume from a snapshot in another AZ or Region.
- **Encryption** with KMS is available (data, snapshots and traffic to the instance).
- **Multi-Attach** (Provisioned IOPS volumes) attaches one volume to several Nitro instances in the same AZ.
- **Amazon Data Lifecycle Manager** automates snapshots.

| Volume type | Class | Use |
|---|---|---|
| **gp3 / gp2** | General purpose SSD | Boot volumes, most workloads |
| **io2 / io1** | Provisioned IOPS SSD | Latency-sensitive databases |
| **st1** | Throughput-optimized HDD | Big data, logs, streaming |
| **sc1** | Cold HDD | Infrequently accessed, lowest cost |

**EC2 instance store** is storage **physically attached to the host**. It is very fast, but **ephemeral**: data is lost when the instance is stopped, hibernated or terminated, or if the hardware fails. Use it for caches and temporary data.

**Amazon EFS (Elastic File System)** is a **managed, elastic NFS file system** for **Linux** instances.

- **Regional**: mounted from many instances in **multiple AZs** at the same time (through **mount targets**, one per AZ).
- **Elastic**: grows and shrinks automatically, you pay for what you store.
- NFS v4.1, POSIX permissions. **Not for Windows** (use FSx for Windows File Server).
- **Storage classes:** Standard, Infrequent Access (IA) and Archive with **lifecycle management**. One Zone options are cheaper.
- Encryption at rest with KMS and **in transit** with TLS.

| | EBS | EFS | S3 |
|---|---|---|---|
| Type | Block | File (NFS) | Object |
| Attach to | One instance (same AZ) | Many instances, multiple AZs | Anywhere over HTTP |
| Capacity | You choose the size | Elastic | Unlimited |
| Typical use | OS disk, database | Shared files | Backups, static content, data lake |

**Amazon FSx** offers managed third-party file systems: **FSx for Windows File Server** (SMB, Active Directory), **FSx for Lustre** (high-performance computing), **FSx for NetApp ONTAP**, **FSx for OpenZFS**.

### 5.7 [HOL] EFS Mount on EC2

1. Create a **security group** for EFS that allows **NFS (TCP 2049)** from the security group of your instances.
2. Create the **EFS file system** (Regional) with a **mount target** in each AZ you use.
3. Launch two EC2 instances (for example in two AZs) with Amazon Linux.
4. On each instance, install the mount helper and mount:

```bash
sudo dnf install -y amazon-efs-utils          # Amazon Linux 2023 (yum on Amazon Linux 2)
sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs

df -h /mnt/efs
echo "Hello from instance 1" | sudo tee /mnt/efs/hello.txt
```

5. On the second instance mount the same file system and read `/mnt/efs/hello.txt`. The file is **shared**.
6. Make the mount permanent in `/etc/fstab`:

```text
fs-0123456789abcdef0:/ /mnt/efs efs _netdev,tls 0 0
```

Alternative without the helper: `sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport fs-0123456789abcdef0.efs.eu-central-1.amazonaws.com:/ /mnt/efs`.

If the mount hangs: check the security group on **port 2049**, a mount target in the **same AZ**, and **DNS resolution** in the VPC. Delete the file system and instances afterwards.

### 5.8 AWS Backup

**AWS Backup** is a **centralized, policy-based backup service** across many AWS services (EC2/EBS, EFS, FSx, RDS, Aurora, DynamoDB, S3, Storage Gateway, DocumentDB, Neptune and more).

| Concept | Meaning |
|---|---|
| **Backup plan** | Schedule (frequency, window), **retention** and lifecycle (move to cold storage) |
| **Resource assignment** | Select resources by **ID or tag** |
| **Backup vault** | Where backups are stored (encrypted with KMS). **Vault Lock** (WORM) prevents deletion |
| **Cross-Region / cross-account copy** | Disaster recovery and protection against account compromise |
| **Restore** | Restore to a new resource, including point-in-time restore for supported services |
| **Audit Manager / reports** | Prove backup compliance |

It supports **Organizations** (organization-wide policies). Use it instead of managing separate snapshot schedules for each service.

**Chapter 5 cheat sheet**

| Need | Service |
|---|---|
| Store files/backups/static assets, unlimited | **S3** |
| Cheapest long-term archive | **S3 Glacier Deep Archive** |
| Unpredictable access pattern | **S3 Intelligent-Tiering** |
| Disk for one EC2 instance | **EBS** |
| Shared Linux file system across instances/AZs | **EFS** |
| Shared Windows file system (SMB) | **FSx for Windows File Server** |
| Very fast temporary disk | **Instance store** |
| On-premises access to S3, tape replacement | **Storage Gateway** |
| Central backup policies | **AWS Backup** |
| WORM (cannot be deleted/overwritten) | **S3 Object Lock** |

---

## Chapter 6: Compute

### 6.1 Amazon EC2

**Amazon EC2 (Elastic Compute Cloud)** provides **resizable virtual servers** (instances) in the cloud. It is **IaaS**: you manage the operating system and everything on top.

**Instance types**

| Family | Optimized for | Examples |
|---|---|---|
| **General purpose** | Balanced CPU/memory/network | M, T (burstable) |
| **Compute optimized** | CPU-heavy work (batch, gaming, scientific) | C |
| **Memory optimized** | Large in-memory data (databases, caching) | R, X |
| **Storage optimized** | High local I/O | I, D |
| **Accelerated computing** | GPUs and custom chips (machine learning, graphics) | P, G, Inf, Trn |

Name example: `m7g.large` = family **m**, generation **7**, processor **g** (AWS **Graviton**, Arm: good price/performance), size **large**.

**Key concepts**

| Concept | Meaning |
|---|---|
| **AMI** (Amazon Machine Image) | Template with OS and software to launch instances. Regional (copyable). Sources: AWS, Marketplace, community, your own |
| **Instance states** | `pending` → `running` → `stopping`/`stopped` → `terminated` (shutting-down). A **stopped** instance costs no compute fee, but EBS volumes still cost. **Hibernate** saves the RAM |
| **Billing** | Per second (minimum 60 seconds) for most Linux and Windows On-Demand instances |
| **Key pair** | SSH key (Linux) or password retrieval (Windows) |
| **Security group** | Virtual firewall (stateful, allow rules only) on the instance |
| **User data** | A script run **once at first boot** (as root) to configure the instance |
| **Instance metadata** | `http://169.254.169.254/` (use **IMDSv2**, token-based) |
| **Elastic IP** | A static public IPv4 address. Since 2024 **all public IPv4 addresses are charged per hour**, so release unused ones |
| **Placement groups** | **Cluster** (low latency, one AZ), **Spread** (separate hardware for few critical instances), **Partition** (large distributed systems) |
| **Tenancy** | Shared (default), Dedicated Instance, **Dedicated Host** (licensing, compliance) |
| **Roles** | Attach an **instance profile** (IAM role) instead of storing access keys on the instance |
| **Access** | SSH, **EC2 Instance Connect**, **Session Manager** (no open port) |

**Purchasing options**

| Option | Use |
|---|---|
| **On-Demand** | Short, unpredictable workloads, no commitment |
| **Savings Plans** | Commit to spend per hour for 1 or 3 years, flexible across instance families and Regions (Compute Savings Plans) |
| **Reserved Instances** | Commit to specific instance attributes for 1 or 3 years, Standard or Convertible |
| **Spot Instances** | Up to about 90 % off, **can be interrupted** (2-minute warning). For fault-tolerant, flexible jobs (batch, CI, big data) |
| **Dedicated Hosts** | A whole physical server, bring your own server-bound licenses |
| **Capacity Reservations** | Reserve capacity in a specific AZ (any term) |

```bash
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType]" --output table
aws ec2 run-instances --image-id ami-0abcdef1234567890 --instance-type t3.micro \
    --key-name my-key --security-group-ids sg-0123456789abcdef0 --subnet-id subnet-0123456789abcdef0 \
    --iam-instance-profile Name=ssm-profile --count 1 \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=demo}]'
aws ec2 stop-instances --instance-ids i-0123456789abcdef0
aws ec2 start-instances --instance-ids i-0123456789abcdef0
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
```

### 6.2 Auto Scaling

**Amazon EC2 Auto Scaling** keeps the right number of instances running. It improves **availability** and **cost efficiency**. There is **no extra charge** for Auto Scaling, only for the resources.

| Concept | Meaning |
|---|---|
| **Launch template** | What to launch: AMI, instance type, key pair, security groups, user data |
| **Auto Scaling group (ASG)** | The group of instances with **minimum, desired and maximum** size, spread over **several AZs** |
| **Health checks** | EC2 status checks and optionally **ELB health checks**. Unhealthy instances are replaced |
| **Scaling policies** | When and how to scale |

| Scaling policy | Behavior |
|---|---|
| **Target tracking** | Keep a metric at a target (for example **average CPU 50 %**). The simplest option |
| **Step / simple scaling** | Add or remove a number of instances depending on alarm thresholds |
| **Scheduled** | Scale at known times (for example every weekday morning) |
| **Predictive** | Uses machine learning to scale ahead of expected load |

Scale **out/in** = more/fewer instances (horizontal). Scale **up/down** = a bigger/smaller instance (vertical). Auto Scaling does horizontal scaling. With a **load balancer** (Chapter 7) it distributes traffic to the instances and gives you **elasticity and high availability**. **AWS Auto Scaling** scales other services too (ECS tasks, DynamoDB capacity, Aurora replicas).

```bash
aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg \
    --launch-template LaunchTemplateName=web-template,Version='$Latest' \
    --min-size 2 --max-size 6 --desired-capacity 2 \
    --vpc-zone-identifier "subnet-aaa111,subnet-bbb222" \
    --target-group-arns <target-group-arn> --health-check-type ELB --health-check-grace-period 120
aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg --policy-name cpu50 \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50.0}'
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg
```

### 6.3 Container Services: ECS, EKS and ECR

A **container** packages an application with its dependencies and runs the same way everywhere. Containers start in seconds and use fewer resources than virtual machines.

| Service | Purpose |
|---|---|
| **Amazon ECS** (Elastic Container Service) | **AWS-native** container orchestrator. You define **task definitions** and run **tasks** or **services** in a **cluster** |
| **Amazon EKS** (Elastic Kubernetes Service) | **Managed Kubernetes**. Use it for Kubernetes skills, portability or the Kubernetes ecosystem |
| **Amazon ECR** (Elastic Container Registry) | **Private registry** for container images, with image scanning and lifecycle rules |
| **AWS Fargate** | **Serverless compute for containers**: no servers or nodes to manage (works with ECS and EKS) |
| **AWS App Runner** | Deploy a web app or API from source code or an image with almost no setup |

| Launch type (ECS/EKS) | You manage |
|---|---|
| **EC2** | The EC2 instances (cluster capacity, patching, scaling) |
| **Fargate** | Nothing at server level. You pay for vCPU and memory used by the task |

```bash
aws ecr create-repository --repository-name my-app
aws ecr get-login-password | docker login --username AWS --password-stdin 111122223333.dkr.ecr.eu-central-1.amazonaws.com
docker tag my-app:latest 111122223333.dkr.ecr.eu-central-1.amazonaws.com/my-app:latest
docker push 111122223333.dkr.ecr.eu-central-1.amazonaws.com/my-app:latest
aws ecs list-clusters
```

ECS vs. EKS: choose **ECS** for simplicity and deep AWS integration, **EKS** if you need standard Kubernetes.

### 6.4 AWS Lambda

**AWS Lambda** runs your code **without servers**. You upload a function, and Lambda runs it **on demand in response to events**, scales automatically and bills per use.

| Fact | Detail |
|---|---|
| Model | **Serverless**, event-driven, Function as a Service |
| Languages | Python, Node.js, Java, .NET, Ruby, Go and others via custom runtimes or **container images** |
| Maximum runtime | **15 minutes** per invocation |
| Memory | 128 MB to **10,240 MB** (CPU scales with memory) |
| Temp storage | `/tmp` 512 MB up to 10 GB |
| Scaling | Automatic, one execution environment per concurrent request. Default account limit of **1,000 concurrent executions** per Region (can be raised) |
| Pricing | **Requests** plus **duration** (GB-seconds). **Always free** each month: 1 million requests and 400,000 GB-seconds |
| Permissions | An **execution role** (IAM) for what the function may do |

**Triggers (event sources):** API Gateway, S3, SNS, SQS, DynamoDB Streams, Kinesis, EventBridge schedules, Cognito, ALB, **function URLs** and more.

Good for: web back ends behind API Gateway, file processing on S3 upload, scheduled jobs, stream processing, automation glue. Not good for **long-running** (over 15 minutes) or permanently running workloads.

Related terms: **cold start** (extra latency when a new environment starts, reduced with **Provisioned Concurrency** or **SnapStart**), **layers** (shared libraries), **versions and aliases**, **environment variables**.

### 6.5 [HOL] Lambda Basic Settings

Create a function (console: *Create function → Author from scratch*, choose a runtime). The code:

```python
def lambda_handler(event, context):
    name = event.get("name", "World")
    return {"statusCode": 200, "body": f"Hello, {name}!"}
```

Test it with a **test event** in the console, or with the CLI (a `lambda-basic-config.md` file accompanies the lab):

```bash
zip function.zip lambda_function.py
aws lambda create-function --function-name hello --runtime python3.13 \
    --handler lambda_function.lambda_handler --zip-file fileb://function.zip \
    --role arn:aws:iam::111122223333:role/lambda-basic-role

aws lambda invoke --function-name hello --cli-binary-format raw-in-base64-out \
    --payload '{"name":"AWS"}' out.json && cat out.json

aws lambda update-function-configuration --function-name hello \
    --memory-size 256 --timeout 10 --environment "Variables={STAGE=dev}"
aws lambda get-function-configuration --function-name hello
aws logs tail /aws/lambda/hello --follow
aws lambda delete-function --function-name hello
```

Use a currently supported runtime (AWS retires old ones). The basic role needs the policy `AWSLambdaBasicExecutionRole` so the function can write logs to CloudWatch. In the lab you also look at **memory/timeout**, **environment variables**, the **monitoring tab** and **CloudWatch Logs**.

### 6.6 AWS Batch

**AWS Batch** runs **batch computing jobs** at any scale. You submit jobs and Batch provisions the compute (EC2, **Spot**, or Fargate) to run them, based on the queue.

| Concept | Meaning |
|---|---|
| **Job definition** | What to run (container image, command, vCPU/memory) |
| **Job queue** | Where jobs wait, with priority |
| **Compute environment** | The managed pool of compute resources |

**Batch itself is free**: you pay only for the underlying compute. Use it for data processing, simulations, rendering and similar jobs that are not real-time. Compared with Lambda: Batch is for **long-running or heavy** jobs with no 15-minute limit.

### 6.7 Other Compute Services

| Service | Purpose |
|---|---|
| **AWS Elastic Beanstalk** | **PaaS**: upload code (Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker) and Beanstalk provisions and manages EC2, load balancer, Auto Scaling and monitoring. You still own the resources. The service is free, you pay for the resources |
| **Amazon Lightsail** | Simple virtual servers, databases, networking and storage with **predictable monthly pricing**, for small projects |
| **AWS Outposts** | AWS infrastructure and services in **your data center** (hybrid) |
| **AWS Local Zones / Wavelength** | Compute closer to users or inside 5G networks |
| **AWS Snow Family** | Rugged devices for **edge computing and data transfer** (Chapter 12) |
| **EC2 Image Builder** | Automate building and testing AMIs and container images |
| **AWS Serverless Application Model (SAM)** | Shorthand to define serverless applications in CloudFormation |
| **AWS Fargate** | Serverless containers (see above) |

**Which compute service?**

| Requirement | Service |
|---|---|
| Full control of the OS, any workload | **EC2** |
| Run code on events, no servers | **Lambda** |
| Containers, AWS-native | **ECS** (+ Fargate for serverless) |
| Containers with Kubernetes | **EKS** |
| Upload code, let AWS handle the environment | **Elastic Beanstalk** |
| Simple, cheap, predictable VPS | **Lightsail** |
| Long-running batch jobs | **AWS Batch** |
| AWS in my own data center | **Outposts** |
| Automatically add/remove EC2 capacity | **Auto Scaling** |

**Chapter 6 cheat sheet**

| Question | Answer |
|---|---|
| Cheapest for interruptible, flexible workloads | **Spot Instances** |
| Steady 24/7 workload, commit 1 or 3 years | **Savings Plans / Reserved Instances** |
| Short, unpredictable, no commitment | **On-Demand** |
| Keep a minimum number of healthy instances | **Auto Scaling group** |
| Store container images | **ECR** |
| Containers without managing servers | **Fargate** |
| Code limit 15 minutes, pay per request | **Lambda** |
| A disk that survives instance termination | **EBS** (not instance store) |

---

## Chapter 7: Networking and Content Delivery

### 7.1 Overview of Network Services

| Service | Purpose |
|---|---|
| **Amazon VPC** | Your private, isolated virtual network in AWS |
| **Security groups / network ACLs** | Firewalls at instance and subnet level |
| **AWS Site-to-Site VPN / Client VPN** | Encrypted connections over the internet |
| **AWS Direct Connect** | Dedicated private connection to AWS |
| **Amazon CloudFront** | Content delivery network (CDN) |
| **AWS Global Accelerator** | Static IPs and faster routing over the AWS network |
| **Amazon Route 53** | DNS, domain registration and health checks |
| **Elastic Load Balancing** | Distribute traffic across targets |
| **AWS Transit Gateway** | Hub that connects many VPCs and on-premises networks |
| **AWS PrivateLink / VPC endpoints** | Private access to AWS services without the internet |

### 7.2 Amazon VPC

A **VPC (Virtual Private Cloud)** is a logically isolated network in **one Region** that spans **all AZs** of the Region. You choose the IP range, subnets, routing and gateways.

| Component | Description |
|---|---|
| **CIDR block** | The IP range of the VPC, from /16 (65,536 addresses) to /28. Use private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) |
| **Subnet** | A range inside the VPC in **one AZ**. AWS reserves **5 IP addresses** in every subnet |
| **Public subnet** | A subnet whose route table has a route to an **Internet Gateway** |
| **Private subnet** | No route to the Internet Gateway. Resources have no direct internet access |
| **Route table** | Rules that decide where traffic goes (`10.0.0.0/16 → local`, `0.0.0.0/0 → igw-...`) |
| **Internet Gateway (IGW)** | Connects the VPC to the internet (horizontally scaled, highly available, no cost) |
| **NAT gateway** | Lets resources in **private subnets** reach the internet **outbound only**. It lives in a **public subnet**, needs an **Elastic IP** and is charged per hour plus per GB |
| **Egress-only IGW** | Outbound-only internet access for IPv6 |
| **Elastic IP** | A static public IPv4 address (public IPv4 addresses are charged per hour) |
| **VPC endpoint** | Private connection to AWS services. **Gateway endpoints** (S3 and DynamoDB, free) or **interface endpoints** (PrivateLink, most other services, hourly and data charges) |
| **VPC peering** | A private connection between two VPCs (same or different accounts and Regions). **Non-transitive**, and the CIDR ranges must not overlap |
| **Transit Gateway** | A central hub for many VPCs and VPN/Direct Connect connections |
| **VPC Flow Logs** | Record information about IP traffic (accepted/rejected) to CloudWatch Logs, S3 or Firehose. They do not capture packet contents |

Every Region has a **default VPC** (`172.31.0.0/16`) with a public subnet in each AZ, so you can launch instances right away.

A typical **three-tier layout**: public subnets (load balancer, NAT gateway), private application subnets, private database subnets, in at least **two AZs**.

### 7.3 Security Groups and Network ACLs

| | **Security group** | **Network ACL (NACL)** |
|---|---|---|
| Level | **Instance / network interface** | **Subnet** |
| State | **Stateful**: replies to allowed traffic are allowed automatically | **Stateless**: allow rules are needed for **both directions** (including ephemeral ports 1024-65535 for replies) |
| Rules | **Allow** only | **Allow and deny** |
| Evaluation | All rules are evaluated | Rules are evaluated **in number order**, the first match wins |
| Default | New SG: all inbound denied, all outbound allowed. Default SG: allows traffic from members | **Default NACL** allows all traffic. A **custom NACL** denies all until you add rules |
| Applies to | Only instances you assign it to | All instances in the subnet |

Use **security groups** as the main firewall and **NACLs** as an extra coarse layer (for example to block a specific IP range). Security groups can reference **other security groups** as source (for example "only the load balancer SG may reach the web servers on port 80").

### 7.4 [HOL] Amazon VPC (Labs 1 to 3)

The course builds a VPC step by step in three labs. The typical flow is:

**Lab 1: a VPC with a public subnet**

```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 --query Vpc.VpcId --output text)
aws ec2 create-tags --resources $VPC_ID --tags Key=Name,Value=lab-vpc
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames "{\"Value\":true}"

SUBNET_PUB=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 \
    --availability-zone eu-central-1a --query Subnet.SubnetId --output text)
aws ec2 modify-subnet-attribute --subnet-id $SUBNET_PUB --map-public-ip-on-launch

IGW_ID=$(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

RT_PUB=$(aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PUB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $SUBNET_PUB
```

Launch an instance in the public subnet with a security group that allows SSH (from your IP) and HTTP, and check that you can reach it.

**Lab 2: a private subnet and a NAT gateway**

```bash
SUBNET_PRIV=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.11.0/24 \
    --availability-zone eu-central-1a --query Subnet.SubnetId --output text)
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $SUBNET_PUB --allocation-id $EIP_ALLOC \
    --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID

RT_PRIV=$(aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PRIV --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
aws ec2 associate-route-table --route-table-id $RT_PRIV --subnet-id $SUBNET_PRIV
```

An instance in the private subnet has no public IP, reaches the internet outbound through the NAT gateway, and is reachable from the public subnet (bastion) or through **Session Manager**.

**Lab 3: security controls and connectivity.** Compare **security groups and NACLs** (for example block an IP with a NACL deny rule), add a **gateway endpoint for S3**, turn on **VPC Flow Logs**, or set up **VPC peering** between two VPCs.

**Clean up in the right order** (NAT gateways and Elastic IPs cost money): terminate instances → delete the NAT gateway (wait) → release the Elastic IP → detach and delete the IGW → delete subnets and route tables → delete the VPC.

### 7.5 AWS VPN

| Option | Description |
|---|---|
| **Site-to-Site VPN** | An **IPsec** VPN between your on-premises network and your VPC over the **internet**. It has **two tunnels** for redundancy. On the AWS side a **virtual private gateway** or a **Transit Gateway**. On your side a **customer gateway** (device or software) |
| **Client VPN** | A managed, **OpenVPN-based** VPN for **individual users** to access AWS or on-premises resources |
| **AWS VPN CloudHub** | Connect multiple sites to each other through the AWS VPN |

VPN is **quick to set up** and **cheap**, and the traffic is **encrypted**, but it goes over the **public internet**, so bandwidth and latency vary.

### 7.6 AWS Direct Connect

**Direct Connect** is a **dedicated private network connection** from your data center to AWS, through a Direct Connect location.

- Consistent **low latency and bandwidth** (dedicated connections of **1, 10 or 100 Gbps**, hosted connections from **50 Mbps**).
- **Not encrypted by default**, because the traffic does not use the internet. Add a **VPN over Direct Connect** or **MACsec** for encryption.
- Takes **weeks** to provision. Often reduces data transfer costs.
- **Virtual interfaces (VIFs):** private (VPC), public (AWS public services), transit (Transit Gateway).
- For high availability use **two connections in different locations**, or Direct Connect plus a VPN as backup.

| | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Path | Public internet | Private dedicated line |
| Setup time | Minutes to hours | Weeks |
| Bandwidth/latency | Variable | Consistent |
| Encryption | Yes (IPsec) | Not by default |
| Cost | Low | Higher (port and line) |

### 7.7 Amazon CloudFront

**CloudFront** is a **content delivery network (CDN)**. It caches copies of your content in **edge locations** worldwide, so users get it with **low latency**, and it lowers load on the origin.

| Concept | Meaning |
|---|---|
| **Distribution** | The CloudFront configuration with a domain name (`d123.cloudfront.net`) |
| **Origin** | The source of the content: **S3 bucket**, ALB, EC2, API Gateway or any HTTP server |
| **Edge location / regional edge cache** | Where content is cached close to users |
| **Cache behavior / TTL** | What to cache and for how long |
| **Invalidation** | Remove objects from the cache before the TTL ends (for example `/*`) |
| **Signed URLs / cookies** | Restrict content to authorized users |
| **Geo restriction** | Allow or block countries |
| **Origin Access Control (OAC)** | Lets only CloudFront read a **private S3 bucket** (successor of the legacy Origin Access Identity) |
| **HTTPS** | Free certificates from ACM (request them in **us-east-1**) |
| **Lambda@Edge / CloudFront Functions** | Run code at the edge |
| **AWS WAF and Shield** | Protect the distribution |

Use it for static websites, video streaming, software downloads and dynamic API acceleration. **Data transfer from S3 to CloudFront is free**, and CloudFront has its own price classes and a free usage allowance.

### 7.8 [HOL] CloudFront: Origin Access Control

Serve a **private S3 bucket** through CloudFront so users cannot bypass it.

1. Create an S3 bucket (keep **Block Public Access on**) and upload an `index.html`.
2. Create a CloudFront distribution, choose the bucket as origin, choose **Origin access control**, create an OAC (sign requests), and set the **default root object** to `index.html`.
3. Copy the **bucket policy** that CloudFront offers (or write it) and apply it to the bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/EDFDVBD6EXAMPLE"
        }
      }
    }
  ]
}
```

4. Wait until the distribution status is **Deployed**. Test: `curl -I https://d123.cloudfront.net/index.html` works, and the direct S3 URL returns **403 AccessDenied**.
5. Update the file in S3 and create an **invalidation** (`/*`) to see the change immediately.

```bash
aws cloudfront list-distributions --query "DistributionList.Items[].[Id,DomainName,Status]" --output table
aws cloudfront create-invalidation --distribution-id EDFDVBD6EXAMPLE --paths "/*"
```

Delete the distribution (disable first) and the bucket afterwards.

### 7.9 AWS Global Accelerator

**Global Accelerator** gives your application **two static anycast IP addresses**. User traffic enters the AWS **global network** at the nearest edge location and travels over the AWS backbone to the **best healthy endpoint** (ALB, NLB, EC2 instance or Elastic IP) in one or more Regions. It has **health checks** and **fast failover**.

| | CloudFront | Global Accelerator |
|---|---|---|
| Purpose | **Cache** and deliver content (HTTP/HTTPS) | **Route** TCP/UDP traffic to the best endpoint |
| Caching | Yes | No |
| Static IPs | No (DNS name) | **Yes** (two anycast IPs) |
| Use | Websites, media, downloads | Gaming, IoT, VoIP, non-HTTP apps, apps that need fixed IPs, fast regional failover |

### 7.10 Amazon Route 53

**Route 53** is a **highly available and scalable DNS** service. It also offers **domain registration** and **health checks**. It is a global service with a 100 % availability SLA.

| Record type | Purpose |
|---|---|
| **A / AAAA** | Name to IPv4 / IPv6 address |
| **CNAME** | Name to another name (not at the zone apex) |
| **Alias** | Route 53 extension: points to AWS resources (CloudFront, ELB, S3 website, API Gateway). Works at the **zone apex** and queries are **free** |
| **MX / TXT / NS / SOA** | Mail, text (verification), name servers, zone authority |

**Hosted zones** are public (internet) or private (inside VPCs).

| Routing policy | Behavior | Use |
|---|---|---|
| **Simple** | One record, one or more values | Single resource |
| **Weighted** | Split traffic by percentage | A/B tests, gradual migration |
| **Latency** | Lowest latency Region | Global apps |
| **Failover** | Primary and secondary with health check | Active-passive disaster recovery |
| **Geolocation** | By the user's location | Localization, compliance |
| **Geoproximity** | By distance, with bias | Shift traffic between Regions |
| **Multivalue answer** | Several healthy values | Simple load distribution with health checks |
| **IP-based** | By the client's IP range | Optimize for known ISPs |

**Health checks** monitor endpoints and can feed failover and CloudWatch alarms. **Route 53 Resolver** handles DNS between a VPC and on-premises networks.

### 7.11 Elastic Load Balancing (ELB)

**ELB** distributes incoming traffic across multiple **targets** (EC2 instances, containers, IP addresses, Lambda functions) in **multiple AZs**. It is fully managed, scales automatically and checks target **health**.

| Type | Layer | Use |
|---|---|---|
| **Application Load Balancer (ALB)** | **7** (HTTP/HTTPS) | Web apps. **Path-based and host-based routing**, WebSocket, HTTP/2, authentication with Cognito/OIDC, Lambda targets, WAF integration |
| **Network Load Balancer (NLB)** | **4** (TCP, UDP, TLS) | Extreme performance and **ultra-low latency**, millions of requests per second, **static IP** or Elastic IP per AZ |
| **Gateway Load Balancer (GWLB)** | **3** | Deploy and scale **third-party virtual appliances** (firewalls, inspection) |
| **Classic Load Balancer** | 4 and 7 | **Legacy**, do not use for new designs |

| Concept | Meaning |
|---|---|
| **Listener** | Checks for connection requests on a protocol and port and forwards by rules |
| **Target group** | A group of targets with a health check |
| **Health check** | Only healthy targets receive traffic |
| **Cross-zone load balancing** | Distribute evenly across all targets in all enabled AZs (on by default for ALB) |
| **Sticky sessions** | Send a client to the same target |
| **Deregistration delay** | Let in-flight requests finish before a target is removed |
| **TLS termination** | The load balancer holds the certificate (ACM) and decrypts |

An ALB has a **DNS name** that you reach with a Route 53 alias record. Load balancers are placed in **public subnets** (internet-facing) or private subnets (internal). The security group of the instances should allow traffic **only from the load balancer's security group**.

### 7.12 [HOL] Auto Scaling and ALB (Labs 1 and 2)

**Lab 1: build the load-balanced web tier.** Typical steps:

1. Create two security groups: the **ALB SG** (inbound HTTP 80 from anywhere) and the **instance SG** (inbound HTTP 80 **only from the ALB SG**).
2. Create a **launch template** with this **user data**, which shows the instance ID and AZ on the page:

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>Hello from $ID in $AZ</h1>" > /var/www/html/index.html
```

3. Create a **target group** (HTTP 80, health check path `/`), an **Application Load Balancer** across two public subnets, and a **listener** on port 80 that forwards to the target group.

```bash
aws elbv2 create-target-group --name web-tg --protocol HTTP --port 80 --vpc-id $VPC_ID --health-check-path /
aws elbv2 create-load-balancer --name web-alb --subnets $SUBNET_A $SUBNET_B --security-groups $ALB_SG
aws elbv2 create-listener --load-balancer-arn <alb-arn> --protocol HTTP --port 80 \
    --default-actions Type=forward,TargetGroupArn=<tg-arn>
aws elbv2 describe-target-health --target-group-arn <tg-arn>
```

**Lab 2: add Auto Scaling.**

1. Create an **Auto Scaling group** from the launch template in two AZs, min 2 / desired 2 / max 4, **attached to the target group**, with **ELB health checks**.
2. Add a **target tracking policy** (average CPU 50 %).
3. Open the ALB DNS name and refresh: the page shows **different instances and AZs**.
4. Generate load (for example `stress-ng --cpu 2 --timeout 600s` on an instance) and watch the group **scale out**. **Terminate an instance** and see the group **replace it**.
5. Clean up: delete the Auto Scaling group, load balancer, target group, launch template and security groups.

**Chapter 7 cheat sheet**

| Need | Service |
|---|---|
| Private network in AWS | **VPC** |
| Instances in a private subnet need outbound internet | **NAT gateway** |
| Reach S3/DynamoDB privately from a VPC | **Gateway VPC endpoint** |
| Connect two VPCs | **VPC peering** (or **Transit Gateway** for many) |
| Stateful instance firewall | **Security group** |
| Stateless subnet firewall with deny rules | **Network ACL** |
| Encrypted tunnel from on-premises over the internet | **Site-to-Site VPN** |
| Private dedicated line to AWS | **Direct Connect** |
| Cache content near users | **CloudFront** |
| Static IPs and faster global routing for TCP/UDP | **Global Accelerator** |
| DNS, health checks, failover, geo routing | **Route 53** |
| HTTP routing by path/host | **ALB** |
| Extreme performance, static IP, TCP/UDP | **NLB** |
| Third-party network appliances | **GWLB** |

---

## Chapter 8: Database

### 8.1 Overview of Database as a Service (DBaaS)

With **managed database services** AWS takes over the heavy lifting: hardware, installation, patching, backups, replication and failover. You focus on **schema, data and queries**.

| | Self-managed on EC2 | Managed (DBaaS) |
|---|---|---|
| OS and database patching | You | AWS |
| Backups, high availability | You build it | Built in |
| Scaling | You | Simple settings |
| Control | Full (OS access) | Limited (no OS access, except RDS Custom) |

**Relational vs. non-relational**

| | Relational (SQL) | Non-relational (NoSQL) |
|---|---|---|
| Model | Tables, rows, fixed schema, joins | Key-value, document, graph, wide-column, in-memory |
| Scaling | Mostly vertical, read replicas | Horizontal scaling |
| Consistency | ACID transactions | Flexible |
| AWS | RDS, Aurora, Redshift | DynamoDB, DocumentDB, Neptune, ElastiCache, Keyspaces |

**OLTP** (many small transactions, such as orders: RDS/Aurora/DynamoDB) vs. **OLAP** (analytics on large data: **Redshift**).

**Which database?**

| Requirement | Service |
|---|---|
| Relational database, standard engines | **RDS** |
| High-performance, cloud-native relational (MySQL/PostgreSQL compatible) | **Aurora** |
| Key-value/document, single-digit ms at any scale, serverless | **DynamoDB** |
| Data warehouse, analytics | **Redshift** |
| In-memory cache | **ElastiCache** |
| Durable in-memory primary database (Redis compatible) | **MemoryDB** |
| MongoDB-compatible documents | **DocumentDB** |
| Graph relationships | **Neptune** |
| Apache Cassandra-compatible | **Keyspaces** |

### 8.2 Amazon RDS

**Amazon RDS (Relational Database Service)** runs managed relational databases.

- **Engines:** Amazon **Aurora**, **MySQL**, **PostgreSQL**, **MariaDB**, **Oracle**, **Microsoft SQL Server** and **IBM Db2**.
- You **cannot SSH** into the instance (no OS access). Use **RDS Custom** for engines that need OS access.
- Storage: **General Purpose SSD (gp3)** and **Provisioned IOPS**. **Storage auto scaling** is available.

| Feature | Meaning |
|---|---|
| **Multi-AZ** | A **synchronous standby** in another AZ with **automatic failover**. For **high availability**, not for read scaling |
| **Read replicas** | **Asynchronous** copies for **read scaling** (up to 15 for MySQL, PostgreSQL, MariaDB), also cross-Region. Can be promoted |
| **Automated backups** | Daily snapshot plus transaction logs, **point-in-time recovery**, retention 1-35 days |
| **Manual snapshots** | Kept until you delete them |
| **Encryption** | With KMS, **chosen at creation** (at rest, snapshots, replicas). TLS in transit |
| **RDS Proxy** | Connection pooling for Lambda and busy apps |
| **Parameter / option / subnet groups** | Engine settings and the subnets where the DB may live |
| **Performance Insights** | Visual analysis of database load |
| **Blue/green deployments** | Safer upgrades and changes |

| | Multi-AZ | Read replica |
|---|---|---|
| Purpose | **High availability / failover** | **Performance (read scaling)** |
| Replication | Synchronous | Asynchronous |
| Can serve reads | No (standard Multi-AZ) | Yes |
| Different Region | No | Yes |

**Pricing:** instance hours (On-Demand or **Reserved**), storage, provisioned IOPS, backup storage beyond the size of the database, and data transfer. AWS also offers Database Savings Plans (introduced in late 2025, check the current terms).

### 8.3 [HOL] RDS DB Instance

Typical lab steps: create a database in the console (*Standard create*, MySQL or PostgreSQL, the **Free tier** template, `db.t3.micro` or `db.t4g.micro`), set the master credentials, put it in a **DB subnet group** with private subnets, create a **security group** that allows the DB port from your application instance only, and connect.

```bash
aws rds create-db-instance --db-instance-identifier lab-mysql \
    --engine mysql --db-instance-class db.t3.micro --allocated-storage 20 \
    --master-username admin --manage-master-user-password \
    --no-publicly-accessible --backup-retention-period 7 \
    --db-subnet-group-name lab-subnet-group --vpc-security-group-ids sg-0123456789abcdef0

aws rds describe-db-instances --db-instance-identifier lab-mysql \
    --query "DBInstances[].[DBInstanceStatus,Endpoint.Address]" --output text

mysql -h lab-mysql.xxxxxxxx.eu-central-1.rds.amazonaws.com -u admin -p     # from an instance in the VPC

aws rds create-db-snapshot --db-instance-identifier lab-mysql --db-snapshot-identifier lab-snap-1
aws rds modify-db-instance --db-instance-identifier lab-mysql --multi-az --apply-immediately
aws rds reboot-db-instance --db-instance-identifier lab-mysql --force-failover
aws rds create-db-instance-read-replica --db-instance-identifier lab-mysql-ro --source-db-instance-identifier lab-mysql
aws rds delete-db-instance --db-instance-identifier lab-mysql --skip-final-snapshot
```

`--manage-master-user-password` lets RDS store and rotate the master password in **Secrets Manager**. A database that is **not publicly accessible** is the safe default. Delete the database, snapshots and read replicas afterwards to stop charges. A stopped RDS instance is started again automatically after seven days.

### 8.4 Amazon Aurora

**Aurora** is a **cloud-native relational database**, **compatible with MySQL and PostgreSQL**, built for performance and availability.

| Feature | Detail |
|---|---|
| Performance | AWS states up to 5x the throughput of standard MySQL and 3x of standard PostgreSQL |
| Storage | A **shared cluster volume** that is replicated **six times across three AZs**. It grows automatically in 10 GB steps up to **128 TiB** |
| Replicas | Up to **15 Aurora Replicas** that share the same storage, with fast failover (typically under 30 seconds) |
| Endpoints | **Writer (cluster) endpoint** and **reader endpoint** that balances across replicas |
| **Aurora Serverless v2** | Capacity scales automatically in fine steps (measured in ACUs), good for variable workloads |
| **Aurora Global Database** | One primary Region and read-only secondary Regions with typical replication under one second, fast cross-Region disaster recovery |
| **Backtrack** (MySQL) | Rewind a database in place without restoring from a backup |
| Backups | Continuous backup to S3, point-in-time recovery |
| Cost | Instance prices are typically somewhat higher than comparable RDS instances, but Aurora is often better value at scale |

### 8.5 [HOL] Aurora Creation and Monitoring

```bash
aws rds create-db-cluster --db-cluster-identifier lab-aurora --engine aurora-mysql \
    --master-username admin --manage-master-user-password \
    --db-subnet-group-name lab-subnet-group --vpc-security-group-ids sg-0123456789abcdef0 \
    --storage-encrypted
aws rds create-db-instance --db-instance-identifier lab-aurora-1 --db-cluster-identifier lab-aurora \
    --engine aurora-mysql --db-instance-class db.t3.medium
aws rds describe-db-clusters --db-cluster-identifier lab-aurora \
    --query "DBClusters[].[Status,Endpoint,ReaderEndpoint]"
```

Then **add a reader** (a second instance in another AZ), **test a failover**, and look at monitoring:

- **CloudWatch metrics:** `CPUUtilization`, `DatabaseConnections`, `FreeableMemory`, `AuroraReplicaLag`, `VolumeBytesUsed`.
- **Performance Insights** (load by SQL statement, wait events) and **Enhanced Monitoring** (OS-level metrics).
- **RDS events** and **log exports** to CloudWatch Logs.

```bash
aws rds failover-db-cluster --db-cluster-identifier lab-aurora
aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name CPUUtilization \
    --dimensions Name=DBClusterIdentifier,Value=lab-aurora --start-time 2026-12-05T08:00:00Z \
    --end-time 2026-12-05T09:00:00Z --period 300 --statistics Average
```

Delete the instances, then the cluster (`aws rds delete-db-instance ...`, `aws rds delete-db-cluster --skip-final-snapshot`). Aurora instances cost money while they exist.

### 8.6 Amazon Redshift

**Redshift** is a **fully managed, petabyte-scale data warehouse** for **analytics (OLAP)** with standard SQL.

- **Columnar storage** and **massively parallel processing (MPP)** make queries over huge data sets fast.
- A **cluster** has a leader node and compute nodes (**RA3** nodes separate compute and managed storage). **Redshift Serverless** removes cluster management.
- **Redshift Spectrum** queries data **directly in S3**. Loading uses the `COPY` command from S3.
- Integrates with **QuickSight** and other BI tools, and supports snapshots, encryption and cross-Region copies.

Use Redshift for **reports and analytics on structured data**. Do not use it for many small transactions (use RDS/Aurora/DynamoDB).

### 8.7 Amazon DynamoDB

**DynamoDB** is a **fully managed, serverless NoSQL key-value and document database** with **single-digit millisecond** performance at any scale.

| Concept | Meaning |
|---|---|
| **Table, item, attribute** | Like table, row, column, but items can have different attributes (item size up to 400 KB) |
| **Partition key** (+ optional **sort key**) | The primary key. It decides data distribution |
| **Capacity modes** | **On-demand** (pay per request, no planning) or **Provisioned** (set read/write capacity units, with auto scaling) |
| **RCU / WCU** | 1 RCU = one strongly consistent read per second up to 4 KB. 1 WCU = one write per second up to 1 KB |
| **Read consistency** | Eventually consistent (default, cheaper) or strongly consistent |
| **Secondary indexes** | **GSI** and **LSI** for other query patterns |
| **DAX** | **In-memory cache** in front of DynamoDB (microsecond reads) |
| **Global Tables** | **Multi-Region, multi-active** replication |
| **Streams** | A time-ordered log of item changes (trigger Lambda) |
| **TTL** | Automatically expire items |
| **Backup** | On-demand backups and **point-in-time recovery** (35 days) |
| **Security** | Encrypted at rest always, IAM access control, VPC gateway endpoint |
| **Transactions** | ACID transactions across items |

Good for: shopping carts, session data, gaming leaderboards, IoT, high-traffic web backends. Not for complex joins or ad-hoc analytics.

### 8.8 [HOL] DynamoDB: Key Configuration

```bash
aws dynamodb create-table --table-name Orders \
    --attribute-definitions AttributeName=CustomerId,AttributeType=S AttributeName=OrderId,AttributeType=S \
    --key-schema AttributeName=CustomerId,KeyType=HASH AttributeName=OrderId,KeyType=RANGE \
    --billing-mode PAY_PER_REQUEST

aws dynamodb put-item --table-name Orders \
    --item '{"CustomerId":{"S":"c1"},"OrderId":{"S":"o1"},"Total":{"N":"42.5"}}'
aws dynamodb get-item --table-name Orders \
    --key '{"CustomerId":{"S":"c1"},"OrderId":{"S":"o1"}}'
aws dynamodb query --table-name Orders --key-condition-expression "CustomerId = :c" \
    --expression-attribute-values '{":c":{"S":"c1"}}'
aws dynamodb scan --table-name Orders
aws dynamodb update-time-to-live --table-name Orders \
    --time-to-live-specification Enabled=true,AttributeName=expiresAt
aws dynamodb delete-table --table-name Orders
```

The lab shows how the **partition key** (and sort key) decide how you can query: a **Query** needs the partition key and is efficient, a **Scan** reads the whole table and is expensive. Compare the **on-demand** and **provisioned** modes and enable **point-in-time recovery**.

### 8.9 Amazon MemoryDB and Amazon ElastiCache

| | **ElastiCache** | **MemoryDB** |
|---|---|---|
| Purpose | **Cache** in front of a database to speed up reads | **Durable, in-memory primary database** |
| Engines | **Valkey**, **Redis OSS**, **Memcached** | Redis OSS / Valkey compatible |
| Durability | Data is not the primary copy (replication possible) | **Multi-AZ transaction log**: data survives failures |
| Latency | Microseconds | Microsecond reads, single-digit millisecond writes |

Typical use of ElastiCache: store **session data**, database query results, leaderboards. Compared with Memcached, Redis/Valkey offers persistence, replication, data structures and Multi-AZ failover. Memcached is simple and multi-threaded.

**Other databases for the exam**

| Service | Purpose |
|---|---|
| **Amazon DocumentDB** | MongoDB-compatible document database |
| **Amazon Neptune** | Graph database (social networks, fraud detection) |
| **Amazon Keyspaces** | Managed Apache Cassandra-compatible database |
| **Amazon Timestream** | Time-series data |
| **Amazon QLDB** | Ledger database. **AWS ended support for QLDB in 2025**: migrate to other services (for example Aurora PostgreSQL) |
| **AWS Database Migration Service (DMS)** | Migrate databases (Chapter 12) |

**Chapter 8 cheat sheet**

| Question | Answer |
|---|---|
| Managed relational database, no OS access | **RDS** |
| High availability and automatic failover for RDS | **Multi-AZ** |
| Scale read traffic | **Read replicas** |
| MySQL/PostgreSQL compatible with higher performance, 6 copies in 3 AZs | **Aurora** |
| Serverless NoSQL with millisecond latency | **DynamoDB** |
| Cache for DynamoDB | **DAX** |
| Data warehouse and BI reports | **Redshift** |
| Cache in front of a database | **ElastiCache** |
| In-memory database that is durable | **MemoryDB** |
| Multi-Region, multi-active NoSQL | **DynamoDB Global Tables** |

---

## Chapter 9: Application Integration

Services that **decouple** the parts of an application so they can scale and fail independently.

### 9.1 Amazon API Gateway

**API Gateway** is a **fully managed service to create, publish, secure and monitor APIs** at any scale. It is the "front door" for applications to access back-end services such as **Lambda**, EC2 or any HTTP endpoint.

| API type | Description |
|---|---|
| **REST API** | Full-featured: API keys, usage plans, request validation, caching, canary releases |
| **HTTP API** | Simpler, lower latency and **lower price**. JWT/OIDC authorizers |
| **WebSocket API** | Two-way real-time communication (chat, live dashboards) |

Features: **throttling** and **usage plans**, **authorization** (IAM, **Cognito**, Lambda authorizers), **caching**, **stages** (dev, prod) and deployments, **custom domains** with ACM certificates, **AWS WAF** integration, request/response transformation, CloudWatch logs and metrics. You pay for **API calls and data transfer**.

Classic **serverless web pattern**: Client → **CloudFront** → **API Gateway** → **Lambda** → **DynamoDB**.

### 9.2 Amazon SQS (Simple Queue Service)

**SQS** is a **fully managed message queue** that **decouples** producers and consumers. Producers send messages and consumers **pull** them when ready. It is one of the oldest AWS services and practically unlimited in scale.

| | **Standard queue** | **FIFO queue** |
|---|---|---|
| Throughput | Nearly unlimited | Limited (300 messages/s, 3,000 with batching, higher in high-throughput mode) |
| Delivery | **At least once** (duplicates possible) | **Exactly once processing** |
| Ordering | **Best effort** | **Strict order** (per message group) |
| Name | any | must end in `.fifo` |

| Concept | Meaning |
|---|---|
| **Message size** | Up to **1 MiB** (raised from 256 KiB in 2025). Larger payloads via S3 (Extended Client Library) |
| **Retention** | 1 minute to **14 days**, default **4 days** |
| **Visibility timeout** | After a consumer receives a message it is hidden for a time (default **30 seconds**, up to 12 hours). It must **delete** it after processing, or it becomes visible again |
| **Long polling** | Wait up to 20 seconds for messages: fewer empty responses, lower cost |
| **Delay queue** | Delay delivery up to 15 minutes |
| **Dead-letter queue (DLQ)** | Receives messages that failed processing after a number of attempts |
| **Encryption** | At rest (SQS-managed or KMS) and in transit |

Typical pattern: **web tier → SQS → Auto Scaling worker tier**, where the queue length scales the workers. Lambda can consume an SQS queue directly.

### 9.3 [HOL] SQS Queue Setting

```bash
aws sqs create-queue --queue-name lab-queue --attributes VisibilityTimeout=60,ReceiveMessageWaitTimeSeconds=10
aws sqs list-queues
QUEUE_URL=$(aws sqs get-queue-url --queue-name lab-queue --query QueueUrl --output text)

aws sqs send-message --queue-url $QUEUE_URL --message-body "Hello SQS"
aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 10 --max-number-of-messages 1
aws sqs delete-message --queue-url $QUEUE_URL --receipt-handle "<receipt-handle>"
aws sqs get-queue-attributes --queue-url $QUEUE_URL --attribute-names All
aws sqs purge-queue --queue-url $QUEUE_URL
aws sqs delete-queue --queue-url $QUEUE_URL
```

In the lab you also set a **dead-letter queue** (`maxReceiveCount` 3), see the message become **invisible** after `receive-message` and **reappear** after the visibility timeout when you do not delete it, and compare a **standard** and a **FIFO** queue.

### 9.4 Amazon SNS (Simple Notification Service)

**SNS** is a fully managed **publish/subscribe (pub/sub)** messaging service. A publisher sends a message to a **topic** and SNS **pushes** it to **all subscribers**.

| Subscriber type | Examples |
|---|---|
| **AWS services** | SQS queues, Lambda functions, Kinesis Data Firehose |
| **Endpoints** | HTTP/HTTPS, e-mail, e-mail JSON |
| **A2P messaging** | SMS text messages, mobile push (APNs, FCM and others) |

- **Topic types:** Standard (best-effort ordering, at least once) and **FIFO**.
- **Message filtering** lets each subscriber receive only messages that match its filter policy.
- **Fan-out pattern:** **SNS topic → several SQS queues**: one event is processed by several independent systems.

| | **SQS** | **SNS** |
|---|---|---|
| Model | **Queue**: consumers **pull** | **Pub/sub**: SNS **pushes** to subscribers |
| One message goes to | **One consumer** | **All subscribers** |
| Use | Decoupling, buffering, work queues | Notifications, alerts, fan-out |

```bash
aws sns create-topic --name alerts
aws sns subscribe --topic-arn arn:aws:sns:eu-central-1:111122223333:alerts --protocol email --notification-endpoint you@example.com
aws sns publish --topic-arn arn:aws:sns:eu-central-1:111122223333:alerts --subject "Test" --message "Hello SNS"
```

### 9.5 AWS Step Functions

**Step Functions** is a **serverless orchestration service** that coordinates multiple AWS services into **workflows** (state machines) with a **visual designer** (Workflow Studio). Workflows are defined in **Amazon States Language (JSON)**.

| State | Purpose |
|---|---|
| **Task** | Do work: call Lambda or another AWS service (200+ integrations) |
| **Choice** | Branch on a condition |
| **Parallel** | Run branches in parallel |
| **Map** | Iterate over a list |
| **Wait** | Pause for a time |
| **Pass / Succeed / Fail** | Pass data, end successfully, or fail |

Features: built-in **retry and error handling** (`Retry`, `Catch`), passing data between steps, **human approval** steps (callback), execution history. Two types: **Standard** (up to one year, exactly-once, auditable) and **Express** (up to 5 minutes, very high volume, at-least-once).

Use it to orchestrate order processing, ETL pipelines, machine learning workflows and long-running processes, instead of chaining Lambda functions in code.

### 9.6 [HOL] Step Functions Basic Settings

A minimal state machine:

```json
{
  "Comment": "Hello World",
  "StartAt": "Hello",
  "States": {
    "Hello": { "Type": "Pass", "Result": "Hello, Step Functions!", "Next": "Wait" },
    "Wait":  { "Type": "Wait", "Seconds": 3, "Next": "Done" },
    "Done":  { "Type": "Succeed" }
  }
}
```

```bash
aws stepfunctions create-state-machine --name lab-hello --definition file://hello.json \
    --role-arn arn:aws:iam::111122223333:role/StepFunctionsRole
aws stepfunctions start-execution --state-machine-arn <arn> --input '{"user":"alice"}'
aws stepfunctions describe-execution --execution-arn <execution-arn>
aws stepfunctions delete-state-machine --state-machine-arn <arn>
```

In the console, build the workflow visually in **Workflow Studio**, run an execution and look at the **graph view** that shows the state of each step. A Task state with error handling looks like this:

```json
"Process": {
  "Type": "Task",
  "Resource": "arn:aws:states:::lambda:invoke",
  "Parameters": { "FunctionName": "process-order", "Payload.$": "$" },
  "Retry": [ { "ErrorEquals": ["States.ALL"], "IntervalSeconds": 2, "MaxAttempts": 3, "BackoffRate": 2.0 } ],
  "Catch": [ { "ErrorEquals": ["States.ALL"], "Next": "NotifyFailure" } ],
  "Next": "Done"
}
```

**Other integration services**

| Service | Purpose |
|---|---|
| **Amazon EventBridge** | **Serverless event bus**: route events from AWS services, your apps and SaaS partners to targets with rules, and run schedules |
| **Amazon MQ** | Managed **Apache ActiveMQ and RabbitMQ**, for migrating existing message brokers |
| **AWS AppSync** | Managed **GraphQL** APIs |
| **Amazon AppFlow** | Move data between SaaS applications (for example Salesforce) and AWS |
| **Amazon MSK** | Managed Apache Kafka |

**Chapter 9 cheat sheet**

| Need | Service |
|---|---|
| Create and manage REST/HTTP/WebSocket APIs | **API Gateway** |
| Decouple with a buffer, consumers pull | **SQS** |
| One message to many subscribers (push) | **SNS** |
| Strict ordering, exactly-once processing | **SQS FIFO** |
| Failed messages for later analysis | **Dead-letter queue** |
| Orchestrate several steps with retries and branches | **Step Functions** |
| React to events and schedule things | **EventBridge** |
| Managed GraphQL | **AppSync** |
| Migrate an existing message broker | **Amazon MQ** |

---

## Chapter 10: Analytics

Services to **collect, store, process, search and visualize** data. A typical **data lake** pipeline: sources → **Kinesis/Firehose** → **S3** → **Glue** (catalog and ETL) → **Athena** or **EMR** or **Redshift** → **QuickSight**.

### 10.1 Amazon Kinesis

**Kinesis** processes **streaming data in real time** (clickstreams, logs, IoT data, financial ticks).

| Service | Purpose |
|---|---|
| **Kinesis Data Streams** | Real-time ingestion of data into **shards**. Your own consumers read the data. Retention 24 hours by default, up to 365 days. **On-demand** or **provisioned** capacity |
| **Amazon Data Firehose** (formerly Kinesis Data Firehose) | **Fully managed delivery** of streaming data to **S3, Redshift, OpenSearch, Splunk, HTTP endpoints** and others, with optional transformation (Lambda) and format conversion. **Near real-time**, no consumer code and no shard management |
| **Managed Service for Apache Flink** (formerly Kinesis Data Analytics) | **Process streams with SQL or Apache Flink** in real time |
| **Kinesis Video Streams** | Ingest and process video streams |

| | Data Streams | Firehose |
|---|---|---|
| Control | You manage shards and write consumers | Fully managed, **no administration** |
| Latency | Real time (about 200 ms) | Near real time (buffering, 60 seconds or more) |
| Storage | Data retained for replay | Data is delivered, **not retained** |
| Destinations | Any consumer | S3, Redshift, OpenSearch, Splunk, HTTP and more |

**Amazon MSK** (Managed Streaming for Apache Kafka) is the managed alternative if you already use Kafka.

### 10.2 AWS Glue

**AWS Glue** is a **serverless data integration (ETL) service**: *Extract, Transform, Load*.

| Component | Purpose |
|---|---|
| **Data Catalog** | Central **metadata repository** (databases and tables) that Athena, EMR and Redshift Spectrum also use |
| **Crawlers** | Scan data sources (S3, databases), infer the schema and create or update catalog tables |
| **ETL jobs** | Spark (Python/Scala) or Python shell jobs that transform data. You pay per DPU-hour |
| **Glue Studio** | Visual job authoring |
| **Glue DataBrew** | Visual data preparation without code |
| **Triggers / workflows** | Schedule and orchestrate jobs |
| **Glue Data Quality** | Check data quality rules |

Use Glue to prepare raw data in S3 (for example convert CSV to **Parquet**) so that Athena queries are faster and cheaper. **AWS Lake Formation** builds on Glue to set up and secure data lakes.

### 10.3 Amazon EMR

**Amazon EMR** is a managed **big data platform** to run **Apache Hadoop, Spark, Hive, Presto/Trino, HBase, Flink** and similar frameworks on large data sets.

- Runs on **EC2 clusters** (primary, core and task nodes), **EKS** or **EMR Serverless**.
- **Transient clusters** (start, run the job, terminate) save money. Use **Spot Instances** for task nodes.
- Reads from and writes to **S3** (EMRFS), so storage and compute are separated.
- Use cases: log analysis, machine learning data prep, ETL at scale, genomics.

**Glue vs. EMR:** Glue is **serverless and simple** (managed ETL). EMR gives **more control and framework choice** for large, custom big-data processing.

### 10.4 Amazon Athena

**Athena** is a **serverless interactive query service**: run **standard SQL directly on data in S3**, with no servers or loading.

- You pay **per amount of data scanned** (per TB). There is no infrastructure cost.
- Reduce cost and speed up queries by using **columnar formats (Parquet, ORC)**, **compression** and **partitioning**.
- Uses the **Glue Data Catalog** for table definitions. Query results are written to an S3 bucket.
- Query logs (ALB, CloudTrail, VPC Flow Logs), CSV/JSON/Parquet files, and other sources through **federated queries**.

```sql
CREATE EXTERNAL TABLE logs (ts string, status int, path string)
STORED AS PARQUET LOCATION 's3://my-bucket/logs/';

SELECT status, count(*) AS requests FROM logs GROUP BY status ORDER BY requests DESC;
```

| | Athena | Redshift |
|---|---|---|
| Model | Query data **in S3**, serverless, pay per scan | **Data warehouse** with loaded data, cluster or serverless |
| Best for | Ad-hoc queries on a data lake | Frequent, complex analytics and BI at scale |

### 10.5 Amazon OpenSearch Service

**OpenSearch Service** is a managed **search and analytics engine** (successor of Amazon Elasticsearch Service) based on the open-source **OpenSearch** project.

- **Full-text search** (website or app search), **log and event analytics** (the "ELK-like" stack) and **real-time monitoring**.
- **OpenSearch Dashboards** for visualization.
- Runs as **domains** (clusters across one to three AZs) or **OpenSearch Serverless** collections.
- Data is often delivered by **Firehose** or ingestion pipelines.

### 10.6 Amazon QuickSight

**Amazon QuickSight** is a **cloud business intelligence (BI) service** to build **interactive dashboards** and visualizations that you can share. AWS has been folding it into its **Quick** product family (Amazon Quick Suite, now AWS Quick), so the service name in the console may differ from the course videos.

- Connects to S3, Athena, Redshift, RDS, Aurora, Salesforce, files and more.
- **SPICE**: the **in-memory engine** that makes dashboards fast.
- **Machine learning insights** such as anomaly detection and forecasting, **natural-language queries**, and **embedded analytics**.
- **Serverless** and pay per user (authors and readers), with a session-based option for readers.

**Chapter 10 cheat sheet**

| Need | Service |
|---|---|
| Real-time streaming ingestion, custom consumers | **Kinesis Data Streams** |
| Load streaming data into S3/Redshift/OpenSearch, no code | **Firehose** |
| Real-time stream analytics with SQL/Flink | **Managed Service for Apache Flink** |
| Serverless ETL and data catalog | **Glue** |
| Hadoop/Spark big data processing | **EMR** |
| SQL on S3, pay per query | **Athena** |
| Search and log analytics | **OpenSearch Service** |
| Data warehouse | **Redshift** |
| BI dashboards | **QuickSight** |
| Build and secure a data lake | **Lake Formation** |
| Managed Kafka | **MSK** |

---

## Chapter 11: Developer Tools

### 11.1 What Is CI/CD?

| Term | Meaning |
|---|---|
| **Continuous Integration (CI)** | Developers **merge code often** into a shared repository. Each change is **built and tested automatically** |
| **Continuous Delivery (CD)** | Every change that passes the tests is **ready to release** to production. The final release step is **manual (approval)** |
| **Continuous Deployment** | Every change that passes is **deployed to production automatically**, with no manual step |

Benefits: faster releases, fewer integration problems, early bug detection, repeatable processes.

```text
Source (Git) → Build (compile, test) → Deploy (staging) → Approve → Deploy (production)
```

**Deployment strategies**

| Strategy | Behavior |
|---|---|
| **All at once** | Replace everything immediately. Fast, but downtime and risk |
| **Rolling** | Update in batches |
| **Blue/green** | Run the new version (green) next to the old (blue), then switch traffic. Easy rollback |
| **Canary** | Send a small percentage of traffic to the new version first |
| **Linear** | Shift traffic in equal steps over time |

### 11.2 What Is Git?

**Git** is a **distributed version control system**. Every developer has the full history locally, and teams work together with **branches**, **commits** and **merges** (see the Git articles in this series).

```bash
git clone <url>
git checkout -b feature/login
git add . && git commit -m "Add login"
git push -u origin feature/login
git merge feature/login
```

**AWS CodeCommit** is a **managed, private Git repository service** (no servers to run, encrypted, integrated with IAM). AWS stopped accepting new customers in 2024 but **brought CodeCommit back to general availability in late 2025**, so check the current status. Many teams also use **GitHub, GitLab or Bitbucket** with AWS through **AWS CodeConnections**.

### 11.3 AWS CodeBuild

**CodeBuild** is a **fully managed build service** that compiles source code, runs tests and produces **artifacts**. There are **no build servers to manage**, it scales automatically and you **pay per build minute**.

- The build steps are in a **`buildspec.yml`** file in the repository.
- Runs in a container with a managed or **custom Docker image** and supports caching.
- Input from CodeCommit, GitHub, Bitbucket or S3, output to **S3** or **ECR**.
- Logs go to **CloudWatch Logs**. Access to AWS is through an **IAM service role**.

```yaml
version: 0.2
phases:
  install:
    runtime-versions:
      python: 3.12
  pre_build:
    commands:
      - pip install -r requirements.txt
  build:
    commands:
      - pytest
      - zip -r app.zip . -x "tests/*"
  post_build:
    commands:
      - echo "Build finished"
artifacts:
  files:
    - app.zip
cache:
  paths:
    - '/root/.cache/pip/**/*'
```

### 11.4 AWS CodeDeploy

**CodeDeploy** automates **application deployments** to **EC2 instances, on-premises servers, AWS Lambda and Amazon ECS**.

| Option | Description |
|---|---|
| **In-place** | Stop the application on the instances, install the new version, restart. Instances are updated in batches (EC2/on-premises) |
| **Blue/green** | Launch new instances (or shift Lambda/ECS traffic) and switch over. Fast rollback |

- The deployment is described in an **`appspec.yml`** (files to copy and **lifecycle hooks**).
- EC2 and on-premises servers need the **CodeDeploy agent**.
- Supports **automatic rollback** on failure or CloudWatch alarms.
- There is **no extra charge** for deployments to EC2, Lambda and ECS (small fee for on-premises instances).

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/html
hooks:
  BeforeInstall:
    - location: scripts/stop_server.sh
      timeout: 60
      runas: root
  AfterInstall:
    - location: scripts/install_dependencies.sh
  ApplicationStart:
    - location: scripts/start_server.sh
  ValidateService:
    - location: scripts/validate.sh
```

### 11.5 AWS CodePipeline

**CodePipeline** is a **fully managed continuous delivery service** that **orchestrates** the whole release process as a **pipeline** of stages and actions.

| Concept | Meaning |
|---|---|
| **Pipeline** | The workflow from source to production |
| **Stage** | A phase such as *Source*, *Build*, *Test*, *Deploy* |
| **Action** | A task in a stage (a CodeBuild project, a CodeDeploy deployment, a Lambda call, a manual approval) |
| **Artifact** | Files passed between stages, stored in **S3** |
| **Transition / approval** | Pause for a **manual approval** (for example before production) |

- Sources: **CodeCommit, GitHub/GitLab/Bitbucket (CodeConnections), S3, ECR**. A new commit **triggers** the pipeline automatically.
- Deploy targets: CodeDeploy, **CloudFormation**, ECS, Elastic Beanstalk, S3, Lambda and more.
- Integrates with **EventBridge** and **CloudWatch** for notifications.

```text
CodeCommit/GitHub → CodeBuild (build + test) → CodeDeploy (staging) → Manual approval → CodeDeploy (production)
```

```bash
aws codepipeline list-pipelines
aws codepipeline start-pipeline-execution --name my-pipeline
aws codepipeline get-pipeline-state --name my-pipeline
```

**Other developer tools**

| Service | Purpose |
|---|---|
| **AWS CodeArtifact** | Managed **artifact repository** for packages (npm, pip, Maven, NuGet) |
| **AWS X-Ray** | **Distributed tracing**: find bottlenecks and errors across microservices |
| **AWS CDK** | Define infrastructure in code (TypeScript, Python, Java and more), generates CloudFormation |
| **AWS CloudShell** | Browser-based shell with the CLI |
| **AWS Amplify** | Build and host full-stack web and mobile apps |
| **AWS CLI and SDKs** | Programmatic access |
| **AWS Infrastructure Composer** | Visual designer for CloudFormation templates |

**Chapter 11 cheat sheet**

| Need | Service |
|---|---|
| Private Git repositories | **CodeCommit** |
| Compile and test, no build servers | **CodeBuild** |
| Deploy to EC2, Lambda, ECS, on-premises | **CodeDeploy** |
| Orchestrate the release pipeline | **CodePipeline** |
| Store packages and dependencies | **CodeArtifact** |
| Trace requests across services | **X-Ray** |
| Infrastructure as code in a programming language | **CDK** |
| Config file names | `buildspec.yml` (CodeBuild), `appspec.yml` (CodeDeploy) |

---

## Chapter 12: Migration and Transfer

### 12.1 Overview of Migration and Transfer Services

**The 7 Rs of migration** (migration strategies):

| Strategy | Meaning | Effort |
|---|---|---|
| **Retire** | Turn off applications that are no longer needed | Lowest |
| **Retain** | Keep it where it is for now (revisit later) | None |
| **Rehost** ("lift and shift") | Move to AWS **without changes** (servers to EC2) | Low |
| **Relocate** | Move to the cloud at the hypervisor level (for example VMware) without changes | Low |
| **Repurchase** ("drop and shop") | Switch to a different product, usually **SaaS** | Medium |
| **Replatform** ("lift, tinker and shift") | Small optimizations, such as moving a database to **RDS** | Medium |
| **Refactor / re-architect** | Redesign for cloud-native (serverless, microservices) | Highest |

The **AWS Cloud Adoption Framework (CAF)** and the migration phases **Assess → Mobilize → Migrate and modernize** guide the project.

### 12.2 Migration Management Tools

| Tool | Purpose |
|---|---|
| **AWS Application Discovery Service** | Collects information about on-premises servers (configuration, usage, dependencies) to plan a migration |
| **AWS Migration Hub** | Central place to **track migrations** across tools. AWS has been moving this functionality into **AWS Transform**, so check availability for new accounts |
| **Migration Evaluator** | Builds the **business case** and estimates cost (TCO) before moving |
| **AWS Pricing Calculator** | Estimate the monthly cost of the planned architecture |
| **AWS Transform** | AI-assisted analysis and modernization of workloads such as VMware, .NET and mainframe |

### 12.3 Data Migration

| Service | Purpose |
|---|---|
| **AWS DataSync** | **Online** transfer of large amounts of data between on-premises storage (NFS, SMB, HDFS) or other clouds and **S3, EFS, FSx**. Automated, scheduled, encrypted, with integrity checks, much faster than manual tools |
| **AWS Transfer Family** | **SFTP, FTPS, FTP and AS2** access to data in **S3 or EFS**, for partners who use file transfer clients |
| **AWS Snow Family** | **Physical devices** for **offline** transfer and edge computing: Snowball Edge (storage or compute optimized, tens to hundreds of TB) and the larger or smaller models. AWS has been narrowing the family, so check which devices are still offered |
| **AWS Storage Gateway** | Hybrid access and ongoing sync (Chapter 5) |
| **S3 Transfer Acceleration** | Faster uploads to S3 over long distances |
| **AWS Direct Connect** | A dedicated network line for large, regular transfers (Chapter 7) |

**Rule of thumb:** if moving the data over your network would take **more than about a week**, consider a **Snow device**. For ongoing sync use **DataSync**. For partner file exchange use **Transfer Family**.

```bash
aws datasync list-tasks
aws datasync start-task-execution --task-arn <task-arn>
```

### 12.4 Server Migration

**AWS Application Migration Service (MGN)** is the main service to **rehost (lift and shift)** physical, virtual and cloud servers to EC2. It replaced the older **Server Migration Service** and CloudEndure Migration.

1. Install the **replication agent** on the source server.
2. MGN **continuously replicates** the disks (block level) to a staging area in AWS.
3. **Launch test instances** to validate, then do the **cutover** with minimal downtime.

**AWS Elastic Disaster Recovery** uses the same replication to protect servers and recover them quickly in AWS. For VMware environments, AWS offers **Amazon Elastic VMware Service** and the older VMware Cloud on AWS (check which is available to you).

### 12.5 Application Migration

Applications are moved with the strategies above. Which tool fits depends on the type:

| Case | Approach |
|---|---|
| Server-based app, no changes | **Rehost** with **Application Migration Service** |
| App with database | **Replatform**: servers to EC2 and database to **RDS/Aurora** with **DMS** |
| Mainframe or .NET modernization | **AWS Transform**, AWS Mainframe Modernization |
| Old product to a SaaS product | **Repurchase** |
| Rewrite for the cloud | **Refactor**: Lambda, containers, DynamoDB |
| Large portfolio | Plan and track with **Application Discovery Service** and Migration Hub / AWS Transform |

### 12.6 Database Migration

**AWS Database Migration Service (DMS)** migrates databases to AWS **quickly and securely** while the **source database stays operational**, which minimizes downtime.

| Concept | Meaning |
|---|---|
| **Replication instance** (or **DMS Serverless**) | The compute that runs the migration |
| **Source / target endpoints** | Where the data comes from and goes to (Oracle, SQL Server, MySQL, PostgreSQL, MongoDB, S3 and more, to RDS, Aurora, Redshift, DynamoDB, S3) |
| **Full load** | Copies the existing data |
| **Change data capture (CDC)** | Keeps source and target in sync until cutover (ongoing replication) |

| Migration type | Example | Tools |
|---|---|---|
| **Homogeneous** (same engine) | MySQL → RDS MySQL | DMS (or native tools such as `mysqldump`, `pg_dump`) |
| **Heterogeneous** (different engine) | Oracle → Aurora PostgreSQL | **AWS Schema Conversion Tool (SCT)** or **DMS Schema Conversion** to convert the schema and code, then DMS to move the data |

Other ways: restore a **snapshot**, create an **Aurora read replica** of an RDS MySQL/PostgreSQL database and promote it, or use **Babelfish for Aurora PostgreSQL** for SQL Server applications.

**Chapter 12 cheat sheet**

| Need | Service |
|---|---|
| Plan: discover on-premises servers | **Application Discovery Service** |
| Business case and TCO | **Migration Evaluator** |
| Move files online (NFS/SMB to S3/EFS/FSx) | **DataSync** |
| Move huge data offline | **Snow Family** |
| SFTP into S3 | **Transfer Family** |
| Lift-and-shift servers to EC2 | **Application Migration Service (MGN)** |
| Migrate a database with little downtime | **DMS** |
| Convert a database schema between engines | **SCT / DMS Schema Conversion** |
| Disaster recovery of servers in AWS | **Elastic Disaster Recovery** |

---

## Chapter 13: Summary and Exam Strategy

### 13.1 The Big Picture

| Domain | Core knowledge |
|---|---|
| **Cloud Concepts (24 %)** | Six advantages of the cloud, CapEx vs. OpEx, **Well-Architected** pillars, **CAF**, the 7 Rs, high availability across AZs and Regions |
| **Security and Compliance (30 %)** | **Shared responsibility**, IAM (users, groups, roles, policies, MFA), KMS, ACM, Secrets Manager, GuardDuty, Macie, Inspector, WAF, Shield, Artifact, CloudTrail, Config |
| **Cloud Technology and Services (34 %)** | Global infrastructure, compute (EC2, Lambda, containers), storage (S3, EBS, EFS), databases (RDS, Aurora, DynamoDB, Redshift), networking (VPC, Route 53, CloudFront, ELB), integration (SQS, SNS), monitoring, deployment tools |
| **Billing, Pricing and Support (12 %)** | Pricing models, Free Tier, Cost Explorer, Budgets, consolidated billing, Savings Plans, support plans, Trusted Advisor |

### 13.2 Disaster Recovery Strategies

**RPO** (recovery point objective) is how much data you can afford to lose. **RTO** (recovery time objective) is how long you can be down.

| Strategy | Description | RTO/RPO | Cost |
|---|---|---|---|
| **Backup and restore** | Back up data (S3, AWS Backup) and restore after a disaster | Hours | Lowest |
| **Pilot light** | Core components (database replication) run, the rest is off and started on demand | Tens of minutes | Low |
| **Warm standby** | A scaled-down but fully working copy runs all the time | Minutes | Medium |
| **Multi-site active/active** | Full capacity in more than one Region at the same time | Near zero | Highest |

Design for failure: **several AZs** for high availability (load balancer, Auto Scaling, Multi-AZ database), **several Regions** for disaster recovery (replication, Route 53 failover, Global Accelerator, Aurora Global Database, S3 cross-Region replication, DynamoDB Global Tables).

### 13.3 Pricing and Billing Fundamentals

**How AWS charges**

1. **Pay as you go**: no upfront cost, pay for what you use.
2. **Pay less when you reserve**: Savings Plans and Reserved Instances (1 or 3 years).
3. **Pay less as you use more**: volume discounts (for example tiered S3 pricing, consolidated billing).
4. **Pay even less as AWS grows**: AWS passes economies of scale to customers.

**Costs of most services have these dimensions:** compute time, storage, **data transfer out** (data into AWS is free), and requests. Typical **free** items: inbound data transfer, IAM, VPC, Auto Scaling, CloudFormation (you pay for the resources), Organizations, Elastic Beanstalk (you pay for the resources).

**Cost tools:** Cost Explorer (visualize), **Budgets** (alert), Cost and Usage Report (details), Pricing Calculator (estimate), Cost Anomaly Detection, Compute Optimizer, cost allocation **tags**, **Trusted Advisor** (cost checks). **Consolidated billing** in Organizations combines usage across accounts for volume discounts and shares Reserved Instances and Savings Plans.

**AWS Free Tier** (new accounts since July 2025): a **free plan** with up to $200 in credits for up to 6 months, or a **paid plan** with the same credits. **Always-free** offers (for example Lambda's 1 million requests per month, DynamoDB's 25 GB) remain. Always confirm current terms on the Free Tier page.

**Total cost of ownership (TCO):** compare the **full cost of on-premises** (hardware, data center, power, staff, maintenance) with AWS using the **Pricing Calculator** and **Migration Evaluator**.

**AWS Marketplace** is a catalog of third-party software you can buy and deploy, billed through AWS.

### 13.4 AWS Support Plans

AWS changed its support plans in **late 2025**. The exam and older course material may still teach the **classic plans**, so know both.

**Current plans**

| Plan | Typical use | Highlights |
|---|---|---|
| **Basic** | Everyone (included) | 24/7 customer service for **account and billing** questions, documentation, whitepapers, forums, **AWS Health** and a limited set of **Trusted Advisor** checks |
| **Business Support+** | Production workloads | 24/7 **AI-powered assistance with AWS experts**. Faster critical-case response (about 30 minutes). Starts at about **$29 per month** |
| **Enterprise Support** | Business-critical workloads | Faster response (about 15 minutes), **designated Technical Account Managers (TAMs)**, proactive guidance. Starts at about **$5,000 per month** |
| **Unified Operations** | Mission-critical, largest workloads | Fastest response (about 5 minutes), a **designated team of experts**. Starts at about **$50,000 per month** |

**Classic plans** (sign-ups ended in December 2025, and AWS announced that the old plans end on **January 1, 2027**, so verify the dates on the support page):

| | **Basic** | **Developer** | **Business** | **Enterprise On-Ramp** | **Enterprise** |
|---|---|---|---|---|---|
| Price (minimum) | Free | about $29/month | about $100/month | about $5,500/month | about $15,000/month |
| Support channel | Customer service for account/billing, forums | Business-hours **e-mail** (Cloud Support Associates) | **24/7 phone, chat, e-mail** (Cloud Support Engineers) | 24/7, with a **pool of TAMs** | 24/7, **designated TAM** |
| Trusted Advisor | Core checks | Core checks | **Full checks** and API | Full | Full |
| Response, production system down | n/a | n/a | under 1 hour | n/a | n/a |
| Response, business-critical system down | n/a | n/a | n/a | under 30 minutes | under 15 minutes |
| Contacts | n/a | 1 | Unlimited | Unlimited | Unlimited |
| Infrastructure Event Management | n/a | n/a | Extra fee | Included (limited) | Included |
| Other | | | Third-party software guidance | | Concierge support team, Well-Architected reviews, training |

Typical exam logic: **TAM** or **concierge** means **Enterprise**; **24/7 phone and full Trusted Advisor** means **Business** (or **Business Support+** today); **business-hours e-mail only** means **Developer**; **free** means **Basic**.

### 13.5 Commonly Confused Services

| Question | A | B |
|---|---|---|
| Performance and alarms vs. who made the API call | **CloudWatch** | **CloudTrail** |
| Resource configuration and compliance vs. API audit | **Config** | **CloudTrail** |
| Instance firewall vs. subnet firewall | **Security group** (stateful, allow) | **NACL** (stateless, allow and deny) |
| Pull queue vs. push pub/sub | **SQS** | **SNS** |
| Cache content vs. static IPs and routing | **CloudFront** | **Global Accelerator** |
| High availability vs. read scaling (RDS) | **Multi-AZ** | **Read replica** |
| Block vs. file vs. object storage | **EBS** | **EFS** / **S3** |
| Detect threats vs. investigate them | **GuardDuty** | **Detective** |
| Find sensitive data vs. find vulnerabilities | **Macie** | **Inspector** |
| Web (L7) firewall vs. DDoS protection | **WAF** | **Shield** |
| Secret rotation vs. config values | **Secrets Manager** | **Parameter Store** |
| Users of my app vs. employees of my company | **Cognito** | **IAM Identity Center** |
| ETL and catalog vs. big data frameworks | **Glue** | **EMR** |
| Ad-hoc SQL on S3 vs. data warehouse | **Athena** | **Redshift** |
| Container orchestration, AWS-native vs. Kubernetes | **ECS** | **EKS** |
| Serverless functions vs. long-running batch | **Lambda** | **Batch** |
| VPN over the internet vs. private dedicated line | **Site-to-Site VPN** | **Direct Connect** |
| Storage Gateway (hybrid) vs. DataSync (online transfer) | **Storage Gateway** | **DataSync** |
| Lift and shift servers vs. databases | **Application Migration Service** | **DMS** |
| Infrastructure as code (declarative) vs. in a language | **CloudFormation** | **CDK** |

### 13.6 Keyword Finder

| If the question says ... | Think of ... |
|---|---|
| "serverless", "no servers to manage", "pay per request" | Lambda, DynamoDB, S3, Fargate, Athena, API Gateway |
| "lowest cost, can be interrupted" | Spot Instances |
| "steady usage, 1-3 year commitment" | Savings Plans, Reserved Instances |
| "decouple", "buffer", "queue" | SQS |
| "fan-out", "notifications" | SNS |
| "orchestrate", "workflow" | Step Functions |
| "audit", "who deleted", "API calls" | CloudTrail |
| "metrics", "alarm", "logs" | CloudWatch |
| "compliance reports", "ISO/SOC/PCI" | AWS Artifact |
| "encrypt", "keys" | KMS |
| "DDoS" | Shield |
| "SQL injection", "XSS" | WAF |
| "global content delivery", "edge" | CloudFront |
| "DNS", "domain", "failover routing" | Route 53 |
| "relational, managed" | RDS / Aurora |
| "key-value, single-digit millisecond" | DynamoDB |
| "data warehouse" | Redshift |
| "cache" | ElastiCache, DAX, CloudFront |
| "infrastructure as code" | CloudFormation, CDK |
| "cost visibility", "budget alerts" | Cost Explorer, Budgets |
| "best-practice checks" | Trusted Advisor |
| "architecture review" | Well-Architected Tool |
| "multiple accounts, central policies" | Organizations (SCPs) |
| "hybrid", "on-premises storage in AWS" | Storage Gateway, Outposts, Direct Connect |

### 13.7 Exam Strategy

**Before the exam**

1. Read the **official exam guide** (domains and the list of in-scope services).
2. Finish the course, then take **at least three full practice exams**. Review every wrong answer and write down why.
3. Memorize the **small set of facts that appear again and again**: the six advantages, the six Well-Architected pillars, shared responsibility, the S3 storage classes, EC2 purchasing options, support plan differences.
4. Book the exam (online with a proctor or at a test center) and check ID requirements and the system test for online proctoring.
5. Sleep well the night before.

**During the exam**

- **Read the whole question**, then the answers. Look for the requirement words: *cost-effective*, *most secure*, *least operational overhead*, *highly available*, *fault tolerant*.
- **Eliminate** answers that are clearly wrong. Often two remain.
- **Prefer managed and serverless** options over self-managed ones when the question mentions operational effort.
- **Never leave a question blank.** Guess if needed. Unanswered questions score zero.
- **Flag** hard questions and return to them. Watch the clock: about 80 seconds per question on average.
- For *multiple response* questions, choose exactly the number asked.

**Facts worth memorizing**

| Topic | Fact |
|---|---|
| S3 durability | 99.999999999 % (11 nines) |
| S3 object size | Up to 5 TB, single PUT up to 5 GB |
| Lambda | Max 15 minutes, memory up to 10 GB |
| SQS | Retention default 4 days (max 14), visibility timeout default 30 s |
| EBS | One AZ, attach to instances in the same AZ |
| EFS | Multi-AZ, NFS, Linux only |
| CloudTrail | Event history 90 days |
| EC2 monitoring | 5 minutes basic, 1 minute detailed |
| Spot | Up to about 90 % off, 2-minute warning |
| Reserved / Savings Plans | Up to about 72 % off for 1 or 3 years |
| Data transfer | **In is free**, out and between Regions costs |
| Security group | Stateful, allow only |
| NACL | Stateless, allow and deny, numbered rules |
| Aurora | 6 copies across 3 AZs, up to 15 replicas, up to 128 TiB |
| Well-Architected | 6 pillars |
| Exam | 65 questions, 90 minutes, pass at 700 of 1,000 |

**After the exam:** you receive a preliminary result right away and the official score report within a few days. Your **digital badge** and certificate appear in your AWS Certification account. The certification is valid for **3 years**.

### 13.8 Where to Go Next

- **Hands-on practice**: rebuild the labs of this guide in your own account and delete the resources afterwards.
- **AWS Skill Builder** and the official **practice question set** for the exam.
- Next certifications: **Solutions Architect Associate**, **Developer Associate** or **SysOps Administrator Associate**, depending on your role.
- Read the **AWS Well-Architected Framework** and the **Overview of Amazon Web Services** whitepaper.

Good luck with the exam!

---


{% endraw %}
