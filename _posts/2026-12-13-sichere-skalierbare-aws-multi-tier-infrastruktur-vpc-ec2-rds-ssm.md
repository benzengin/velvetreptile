---
title: "Projekt-Blueprint: Sichere, hochverfügbare & skalierbare AWS-Infrastruktur (VPC, EC2, ALB, ASG, RDS & SSM)"
date: 2026-12-13 10:30:00 +0100
lang: de
categories: [DevOps, Cloud-Architektur]
tags: [aws, vpc, ec2, rds, postgresql, nginx, autoscaling, ssm, iam, terraform, devops]
mermaid: true
---

> **TL;DR:** Ein kompletter Praxis-Blueprint für eine mehrschichtige **AWS-Cloud-Architektur** über zwei Availability Zones – mit isoliertem **Custom VPC** (Public & Private Subnets), **Nginx Reverse Proxy**, **Internal Application Load Balancer**, **Auto Scaling Group (Node.js + PM2)**, privater **Amazon RDS (PostgreSQL)**-Datenbank, **AWS Systems Manager (SSM)** ohne offene SSH-Ports sowie einer Troubleshooting-Checkliste für typische Netzwerk- und IAM-Stolperfallen.
{: .prompt-info }

## 1. Architektur-Überblick: Mehrschichtige Infrastruktur auf AWS

Im Gegensatz zu containerisierten Architekturen auf ECS oder EKS zeigt dieses klassische **Multi-Tier-Setup auf AWS EC2**, wie Netzwerk-Segmentierung, Lastverteilung, automatische Skalierung und sichere Administration auf Infrastruktur-Ebene exakt zusammenspielen:

```mermaid
flowchart TB
    USER["Internet / Clients"] --> IGW["Internet Gateway (IGW)"]
    IGW --> PUB["Public Subnets (AZ-a & AZ-b)<br/>Nginx Reverse Proxy (Frontend) + NAT Gateway"]
    PUB -->|"/api/* Forward"| IALB["Internal Application Load Balancer<br/>(Private Subnets)"]
    IALB --> ASG["Auto Scaling Group (Launch Template)<br/>Private EC2 Instanzen: Node.js + PM2"]
    ASG -->|"Outbound Updates & Packages"| NAT["NAT Gateway"]
    NAT --> IGW
    ASG -->|"Port 5432 (nur SG Backend)"| RDS["Amazon RDS (PostgreSQL)<br/>Private DB Subnets"]
    ASG -.->|"IAM Instance Profile"| S3_SSM["Amazon S3 (Configs) &<br/>AWS Systems Manager (SSM)"]
```

## 2. Die 11 Kernkomponenten im Detail

| Komponente | Schicht / Netzwerkbereich | Aufgabe & Sicherheitsprinzip |
| :--- | :--- | :--- |
| **Amazon VPC** | Netzwerk-Basis (2 AZs) | Eigener IP-Adressraum (`10.0.0.0/16`) mit sauberer Trennung zwischen öffentlichen und privaten Subnetzen über zwei Availability Zones (`eu-central-1a`, `eu-central-1b`). |
| **Internet Gateway & NAT Gateway** | Routing & Egress | Das **IGW** verbindet Public Subnets mit dem Internet; das **NAT Gateway** ermöglicht privaten EC2-Instanzen ausgehende Paket-Updates, ohne dass sie von außen erreichbar sind. |
| **Public EC2 + Nginx** | Presentation / Reverse Proxy | Hostet das statische Frontend und leitet API-Anfragen (`/api/`) als Reverse Proxy sicher an den internen Load Balancer weiter. |
| **Internal Application Load Balancer** | Interne Lastverteilung | Verteilt eingehenden API-Traffic aus der Proxy-Schicht auf alle gesunden Backend-Instanzen über beide AZs hinweg. |
| **Launch Templates & Auto Scaling Group** | Compute & Skalierung | Nutzt vorkonfigurierte AMIs und Launch Templates, um **Node.js + PM2**-Backend-Instanzen automatisch nach Last hoch- und herunterzuskalieren. |
| **Amazon RDS (PostgreSQL)** | Datenhaltung (Private) | Verwaltete relationale Datenbank im isolierten privaten Subnetz ohne öffentliche IP-Adresse. |
| **AWS IAM** | Identität & Zugriff | Stellt über **IAM Instance Profiles** und **Least-Privilege-Policies** sicher, dass EC2-Instanzen ohne hartcodierte Access Keys auf S3 und SSM zugreifen dürfen. |
| **AWS Systems Manager (SSM)** | Sichere Administration | Ermöglicht interaktive Terminal-Sitzungen (*Session Manager*) auf privaten EC2-Instanzen ohne Bastion-Host und ohne offenen SSH-Port (`22`). |
| **Amazon S3** | Artefakte & Konfiguration | Zentraler Speicher für Konfigurationsdateien, Build-Artefakte und statische Ressourcen (verschlüsselt, ohne öffentlichen Zugriff). |
| **Security Groups & Route Tables** | Stateful Firewall & Routing | Security Groups erlauben Traffic strikt nach Referenzprinzip (z. B. RDS akzeptiert Port `5432` ausschließlich von der Backend-Security-Group). |

## 3. Praxis-Konfigurationen: Nginx, PM2 & Terraform-Gerüst

### Nginx Reverse Proxy Konfiguration (`/etc/nginx/conf.d/app.conf`)

Der Nginx-Server liefert das Frontend aus und reicht API-Requests mit den richtigen Client-Headern an den **Internal ALB** weiter:

```nginx
server {
    listen 80;
    server_name _;

    root /var/www/frontend;
    index index.html;

    # Frontend (Single Page Application)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API-Weiterleitung an den Internal Application Load Balancer
    location /api/ {
        proxy_pass http://internal-backend-alb-123456789.eu-central-1.elb.amazonaws.com/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 10s;
        proxy_read_timeout 60s;
    }
}
```

### Node.js Backend-Prozessmanagement mit PM2 (`ecosystem.config.js`)

Auf den privaten Backend-Instanzen sorgt **PM2** für Cluster-Mode (Ausnutzung aller vCPUs) und automatische Neustarts:

```javascript
module.exports = {
  apps: [
    {
      name: "backend-api",
      script: "./src/server.js",
      instances: "max",
      exec_mode: "cluster",
      env_production: {
        NODE_ENV: "production",
        PORT: 3000
      }
    }
  ]
};
```

### Terraform-Auszug: Security Groups nach dem Referenz-Prinzip (`security.tf`)

Statt breiter CIDR-Bereiche referenzieren sich Security Groups gegenseitig:

```hcl
# 1. Internal ALB Security Group (nimmt nur Traffic von Frontend/Proxy entgegen)
resource "aws_security_group" "internal_alb_sg" {
  name        = "internal-alb-sg"
  description = "Allow HTTP from Nginx Frontend SG"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [aws_security_group.frontend_sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# 2. Backend EC2 Security Group (nimmt nur Traffic vom Internal ALB entgegen)
resource "aws_security_group" "backend_sg" {
  name        = "backend-ec2-sg"
  description = "Allow Node.js port 3000 from Internal ALB"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 3000
    to_port         = 3000
    protocol        = "tcp"
    security_groups = [aws_security_group.internal_alb_sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# 3. RDS PostgreSQL Security Group (nimmt nur Port 5432 vom Backend entgegen)
resource "aws_security_group" "rds_sg" {
  name        = "rds-postgres-sg"
  description = "Allow PostgreSQL from Backend SG only"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.backend_sg.id]
  }
}
```

## 4. Troubleshooting-Playbook: Die 5 typischen Stolperfallen lösen

| Herausforderung | Häufigste Ursache | Konkrete Lösung |
| :--- | :--- | :--- |
| **1. Private EC2 hat keinen Internetzugang (`apt`/`yum` hängt)** | Das NAT Gateway wurde versehentlich in ein **Private Subnet** statt ein **Public Subnet** gelegt, oder die Route `0.0.0.0/0 → nat-gateway` fehlt in der Private Route Table. | NAT Gateway zwingend im **Public Subnet** (mit Route zum Internet Gateway) platzieren und der Private Route Table als Default-Route zuweisen. |
| **2. Nginx liefert `502 Bad Gateway` bei `/api/`** | Security Group des Internal ALB blockiert die Frontend-SG, falscher Ziel-Port in der ALB Target Group (`3000` vs. `80`), oder der Health Check des ALB schlägt fehl. | Target-Group-Health-Status prüfen (`/health` Endpoint), Port-Mapping verifizieren und SG-Regeln zwischen Nginx und Internal ALB abgleichen. |
| **3. S3-Zugriff von EC2 schlägt mit `AccessDenied` fehl** | IAM-Role existiert zwar, ist aber nicht als **Instance Profile** an das Launch Template gebunden, oder der S3-Bucket-ARN in der Policy fehlt `/*` für Objekte. | IAM Instance Profile im Launch Template hinterlegen und sowohl `arn:aws:s3:::bucket` (`ListBucket`) als auch `arn:aws:s3:::bucket/*` (`GetObject`) freigeben. |
| **4. Private EC2 taucht nicht im AWS Systems Manager (SSM) auf** | Fehlende `AmazonSSMManagedInstanceCore`-Policy auf der IAM-Rolle oder fehlender HTTPS-Egress (`Port 443`) zu den SSM-Endpoints. | Policy anhängen und entweder NAT-Gateway-Egress sicherstellen oder **VPC Interface Endpoints** (`ssm`, `ssmmessages`, `ec2messages`) anlegen. |
| **5. Backend kann sich nicht mit RDS PostgreSQL verbinden** | RDS liegt in falscher Security Group, DB-Subnet-Group deckt nicht die richtigen Private Subnets ab, oder SSL-Erzwingung (`rds.force_ssl`) wird vom Node.js-Client nicht beachtet. | Inbound Port `5432` für `backend_sg` prüfen, Verbindung direkt per `nc -zv <rds-endpoint> 5432` testen und im Node.js-Client SSL-Zertifikat korrekt konfigurieren. |

## 5. Zwei wichtige Architektur-Upgrades für volle Hochverfügbarkeit

Wenn du dieses Setup für kritische Produktions-Workloads weiterhärtest, lohnen sich besonders zwei Erweiterungen:

1. **Public Application Load Balancer vor der Frontend-Schicht:**
   Läuft Nginx auf einer einzelnen öffentlichen EC2-Instanz, entsteht dort noch ein *Single Point of Failure*. Ein **Public ALB** (mit AWS Certificate Manager für HTTPS) über beide Availability Zones hinweg verteilt den Traffic auf mehrere Frontend-Instanzen (oder ersetzt diese bei rein statischen SPAs durch **Amazon S3 + CloudFront**).
2. **Multi-AZ RDS & Secrets Manager statt S3-Klartext-Configs:**
   Aktiviere für Amazon RDS **Multi-AZ** (automatisches Failover in Sekunden) und speichere Datenbank-Passwörter im **AWS Secrets Manager** (inklusive automatischer Passwort-Rotation) statt in regulären Konfigurationsdateien auf S3.

> **Sicherheitshinweis:** Öffne niemals Port `22` (SSH) auf `0.0.0.0/0` in deinen Security Groups. Mit **AWS Systems Manager Session Manager** erhältst du vollständiges IAM-basiertes Zugriffskontroll- und CloudTrail-Audit-Logging, ohne einen einzigen eingehenden Verwaltungsport öffnen zu müssen.
{: .prompt-warning }

> **Verwandte Artikel:** *Teil 8 – Infrastructure as Code mit Terraform*, *Cloud Architecture & Production Patterns (AWS & Terraform)*, *Amazon ECS (Fargate) & ECR Blueprint* sowie *End-to-End Kubernetes Project Blueprint auf AWS EKS*.
{: .prompt-tip }
