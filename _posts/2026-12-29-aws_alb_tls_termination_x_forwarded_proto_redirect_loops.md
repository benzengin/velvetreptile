---
title: "AWS ALB TLS Termination Explained: X-Forwarded-Proto, Redirect Loops & End-to-End Encryption"
date: 2026-12-29 08:06:00 +0100
categories: [DevOps, AWS & Cloud Architecture]
tags: [aws, alb, tls, ssl, acm, networking, security, terraform, nginx, devops]
lang: en
mermaid: true
---

> **TL;DR:** An AWS Application Load Balancer (ALB) can accept **HTTPS** traffic from clients on port `443` while forwarding plain **HTTP** to backend EC2 instances inside your VPC. This pattern—called **TLS Termination**—simplifies certificate management and enables Layer 7 routing, but introduces two critical gotchas: **infinite redirect loops** (solved via `X-Forwarded-Proto`) and **unencrypted internal hops** (solved via HTTPS Target Groups).
> {: .prompt-info }

## 1. How TLS Termination Works on AWS ALB

When you attach an **AWS Certificate Manager (ACM)** certificate to an ALB HTTPS listener, the load balancer handles decryption at the edge of your application tier:

```mermaid
flowchart LR
    CLIENT["Client / Browser"] -->|"HTTPS :443<br/>(Encrypted)"| ALB["AWS ALB<br/>(ACM Certificate)"]
    ALB -->|"TLS Termination<br/>(Decrypts & Adds X-Forwarded-Proto: https)"| HTTP["HTTP :80 / :8080<br/>(Standard Termination)"]
    ALB -.->|"Re-Encrypt<br/>(HTTPS Target Group)"| HTTPS["HTTPS :443 / :8443<br/>(End-to-End TLS)"]
    HTTP --> EC2_A["EC2 Backend<br/>(Private Subnet)"]
    HTTPS --> EC2_B["EC2 Backend<br/>(Regulated / Compliance)"]
```

### Why Teams Use TLS Termination

* **Centralized Certificate Management:** Renewals and rotations happen automatically via **ACM** in one place instead of on every EC2 instance.
* **Reduced Backend CPU Overhead:** EC2 instances focus on application logic rather than handling initial TLS handshakes.
* **Layer 7 Routing:** Because the ALB inspects the decrypted HTTP request, it can route traffic based on **host headers**, **URL paths**, **query strings**, and **HTTP headers**.

## 2. The Classic Trap: Infinite Redirect Loops & `X-Forwarded-Proto`

Because the backend EC2 instance receives a plain **HTTP** request from the ALB, any application configured to *"redirect all HTTP traffic to HTTPS"* will bounce the user back to HTTPS—which the ALB decrypts to HTTP again, creating an **infinite `301/302` redirect loop (`ERR_TOO_MANY_REDIRECTS`)**.

To prevent this, the ALB automatically injects the **`X-Forwarded-Proto`** header into every forwarded request:

* Client connected over **HTTPS** → `X-Forwarded-Proto: https`
* Client connected over **HTTP** → `X-Forwarded-Proto: http`

### Safe Redirect Examples

**NGINX (only redirect if the original client protocol was HTTP):**

```nginx
server {
    listen 80;
    if ($http_x_forwarded_proto = "http") {
        return 301 https://$host$request_uri;
    }
    location / {
        proxy_pass http://localhost:8080;
    }
}
```

**Best Practice — Redirect at the ALB Listener (Terraform):**

Offload HTTP → HTTPS redirection directly to the ALB so backend servers never have to worry about it:

```hcl
resource "aws_lb_listener" "http_redirect" {
  load_balancer_arn = aws_lb.main.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = aws_acm_certificate.main.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

> **Security Note — Header Spoofing & Proxy Trust:** Always configure your web server or framework (e.g., Spring Boot `server.forward-headers-strategy=framework`, Express `app.set('trust proxy', 1)`) to trust `X-Forwarded-Proto` **only** from your ALB or VPC CIDR—never blindly from untrusted clients.
> {: .prompt-warning }

## 3. Need End-to-End Encryption? Use an HTTPS Target Group

HTTPS between the client and ALB does **not** automatically mean HTTPS between the ALB and your EC2 instances. For regulated workloads (PCI-DSS, HIPAA, banking, or zero-trust architectures), switch your Target Group to **HTTPS** so the ALB re-encrypts traffic inside the VPC:

```hcl
resource "aws_lb_target_group" "app_tls" {
  name     = "app-https-tg"
  port     = 8443
  protocol = "HTTPS"
  vpc_id   = var.vpc_id

  health_check {
    protocol = "HTTPS"
    path     = "/health"
    matcher  = "200"
  }
}
```

## 4. Quick Troubleshooting Checklist

* **`ERR_TOO_MANY_REDIRECTS` in Browser:** Check whether your backend app or NGINX config is redirecting to HTTPS without checking `X-Forwarded-Proto`.
* **Mixed Content Warnings (`http://` assets on an `https://` page):** Ensure your application generates absolute URLs using the forwarded protocol header (`X-Forwarded-Proto: https`).
* **HTTPS Target Group Shows `Unhealthy`:** Verify your EC2 instance is listening on the Target Group port (e.g., `8443`) with a valid certificate and that its Security Group allows inbound traffic from the **ALB Security Group**.

> **Key Takeaway:** Always know where your TLS session terminates. Use **ALB TLS Termination + Listener Redirects** for simplicity and scale, and add **HTTPS Target Groups** whenever compliance requires encryption in transit all the way to the backend.
> {: .prompt-tip }

> **Related Posts:** *When One EC2 Instance Isn't Enough: AWS Internal ALB, Launch Templates & Auto Scaling Groups (Terraform)* and *Project 4 Step-by-Step Guide: Terraform + Ansible via GitHub Actions*.
> {: .prompt-info }