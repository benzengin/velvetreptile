---
title: "When One EC2 Instance Isn't Enough: AWS Internal ALB, Launch Templates & Auto Scaling Groups (Terraform)"
date: 2026-12-18 10:00:00 +0100
categories: [DevOps, AWS & Cloud Architecture]
tags: [aws, ec2, alb, auto-scaling, launch-template, terraform, high-availability, networking, devops]
lang: en
mermaid: true
---

> **TL;DR:** Scaling beyond a single backend EC2 instance requires understanding how **traffic distribution** and **compute capacity** work together without stepping on each other. This practical guide walks through the core AWS architecture—**Launch Templates + AMIs**, **Multi-AZ Auto Scaling Groups (ASG)**, and an **Internal Application Load Balancer (ALB) with Target Group Health Checks**—complete with ready-to-use **Terraform** code and troubleshooting checks.
> {: .prompt-info }

## 1. The Core Distinction: Load Balancing vs. Auto Scaling

A common misconception when designing AWS backend infrastructure is treating Load Balancing and Auto Scaling as interchangeable features. In reality, they solve two distinct problems:

| Component | Primary Responsibility | What Happens Without It |
| :--- | :--- | :--- |
| **Application Load Balancer (ALB)** | **Traffic Distribution** — routes incoming requests across healthy targets in multiple AZs | Clients must know individual EC2 IP addresses and hit dead servers during failures |
| **Auto Scaling Group (ASG)** | **Compute Capacity** — maintains desired instance count, replaces unhealthy instances, and scales on demand | Traffic spikes overwhelm fixed servers, or crashed instances stay down permanently |
| **Launch Template + AMI** | **Configuration Consistency** — defines instance type, Security Groups, IAM role, and golden base image | Configuration drift creeps in as manually launched servers diverge over time |

## 2. Multi-AZ Backend Architecture Flow

In a production **Multi-AZ** layout, backend EC2 instances live in **private subnets** behind an **Internal ALB**, ensuring they are never directly exposed to the public internet:

```mermaid
flowchart TB
    CLIENT["Frontend / API Tier<br/>(Public / App Subnets)"] --> ALB["Internal Application Load Balancer<br/>(Multi-AZ)"]
    ALB --> TG["Target Group & Health Checks<br/>(GET /health → HTTP 200)"]

    subgraph ASG["Auto Scaling Group (min: 2, desired: 2, max: 6)"]
        subgraph AZ1["Availability Zone A (Private Subnet)"]
            EC2_A["EC2 Instance<br/>(From Launch Template + AMI)"]
        end
        subgraph AZ2["Availability Zone B (Private Subnet)"]
            EC2_B["EC2 Instance<br/>(From Launch Template + AMI)"]
        end
    end

    TG -->|"Healthy Only"| EC2_A & EC2_B
    LT["Launch Template<br/>(Golden AMI + IMDSv2 + SG)"] -.->|"Defines New Instances"| ASG
```

## 3. Step-by-Step Terraform Implementation

### Step 1: Define the Reusable Launch Template (`launch-template.tf`)

Always enforce **IMDSv2** (`http_tokens = "required"`) and reference a hardened golden AMI so every scaled-out instance boots identically:

```hcl
resource "aws_launch_template" "backend" {
  name_prefix   = "backend-api-lt-"
  image_id      = var.golden_ami_id
  instance_type = "t3.micro"

  vpc_security_group_ids = [aws_security_group.backend_sg.id]

  metadata_options {
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  iam_instance_profile {
    name = aws_iam_instance_profile.ec2_ssm_profile.name
  }

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name        = "backend-api-node"
      Environment = "prod"
      ManagedBy   = "terraform"
    }
  }
}
```

### Step 2: Create the Internal ALB, Target Group & Health Checks (`alb.tf`)

Configure an **internal** ALB spanning at least two private subnets, with a Target Group that checks `/health` before routing any request to a newly launched instance:

```hcl
resource "aws_lb" "backend_internal" {
  name               = "backend-internal-alb"
  internal           = true
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb_sg.id]
  subnets            = var.private_subnet_ids
}

resource "aws_lb_target_group" "backend_tg" {
  name     = "backend-api-tg"
  port     = 8080
  protocol = "HTTP"
  vpc_id   = var.vpc_id

  health_check {
    enabled             = true
    path                = "/health"
    protocol            = "HTTP"
    matcher             = "200"
    interval            = 15
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.backend_internal.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.backend_tg.arn
  }
}
```

### Step 3: Wire the Multi-AZ Auto Scaling Group (`asg.tf`)

Attach the ASG directly to `aws_lb_target_group.backend_tg` and set `health_check_type = "ELB"` so the ASG replaces instances that fail **application-level** health checks—not just VM hypervisor checks:

```hcl
resource "aws_autoscaling_group" "backend_asg" {
  name                      = "backend-api-asg"
  min_size                  = 2
  max_size                  = 6
  desired_capacity          = 2
  vpc_zone_identifier       = var.private_subnet_ids
  target_group_arns         = [aws_lb_target_group.backend_tg.arn]
  health_check_type         = "ELB"
  health_check_grace_period = 120

  launch_template {
    id      = aws_launch_template.backend.id
    version = "$Latest"
  }

  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
    }
  }
}

resource "aws_autoscaling_policy" "cpu_target" {
  name                   = "backend-cpu-target-tracking"
  autoscaling_group_name = aws_autoscaling_group.backend_asg.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 60.0
  }
}
```

> **Always Set `health_check_type = "ELB"`:** With the default `EC2` health check, an instance whose Node.js or Java process has crashed stays in service as long as the underlying Linux VM is still running. Switching to `ELB` guarantees the ASG terminates and replaces application-unhealthy nodes automatically.
> {: .prompt-warning }

## 4. Verification & Troubleshooting Commands

Use the AWS CLI to inspect registered targets, verify health check status, and confirm Auto Scaling activity:

```bash
# Check Target Group health for every registered EC2 instance
aws elbv2 describe-target-health \
  --target-group-arn <TARGET_GROUP_ARN> \
  --query 'TargetHealthDescriptions[*].[Target.Id,TargetHealth.State,TargetHealth.Reason]' \
  --output table

# Inspect recent Auto Scaling launch/terminate events
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name backend-api-asg \
  --max-items 5
```

### Common Issues & Fast Fixes

* **Targets stuck in `unhealthy` (`Target.FailedHealthChecks`):** Confirm the backend Security Group allows inbound TCP `8080` *from the ALB Security Group ID*, and verify your app returns HTTP `200` on `/health`.
* **New instances terminated immediately on boot:** Increase `health_check_grace_period` (e.g., `180` seconds) if your application takes longer to initialize or pull configuration.
* **No traffic reaching instances after deploying an AMI update:** Check `instance_refresh` progress in the ASG console to ensure new instances passed health checks before old ones were drained.

> **Related Posts:** *Project 4 Step-by-Step Guide: Terraform + Ansible via GitHub Actions (OIDC)* and *Zero-Touch GitOps CI/CD on AWS EKS: The 3-Repository Architecture*.
> {: .prompt-tip }
