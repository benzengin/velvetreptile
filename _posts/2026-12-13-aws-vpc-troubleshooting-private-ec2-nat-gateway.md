---
title: "AWS VPC Troubleshooting: Sicherer Internetzugang für private EC2-Instanzen mit NAT Gateway"
date: 2026-12-13 18:15:00 +0100
lang: de
categories: [DevOps, Cloud-Architektur]
tags: [aws, vpc, ec2, nat-gateway, networking, troubleshooting, terraform, security, devops]
mermaid: true
---

> **TL;DR:** Wenn EC2-Instanzen in einem **Private Subnet** keine System-Updates oder Pakete installieren können, liegt selten ein Serverfehler vor – meist fehlt die korrekte **VPC-Routing-Architektur**. Dieser Guide zeigt Schritt für Schritt, wie du ein **AWS NAT Gateway** sauber im Public Subnet platzierst, die **Route Tables** konfigurierst, typische Fehlerquellen (*NACLs, Security Groups, Subnets*) diagnostizierst und Kosten über **VPC Endpoints** senkst.
> {: .prompt-info }

## 1. Ausgangsproblem & Netzwerk-Architektur

EC2-Instanzen in einem **Private Subnet** besitzen bewusst keine öffentliche IP-Adresse und keine direkte Route zum **Internet Gateway (IGW)**, damit sie nicht aus dem Internet angreifbar sind. Genau dadurch schlagen jedoch ausgehende Verbindungen (`apt update`, `yum install`, `curl` zu externen APIs oder Paket-Registries) zunächst mit einem Timeout fehl.

Die saubere Lösung ist ein **AWS NAT Gateway**: Es übersetzt ausgehende Anfragen aus dem privaten Subnetz auf seine eigene **Elastic IP (EIP)** im öffentlichen Subnetz, blockiert aber gleichzeitig jede unaufgeforderte eingehende Verbindung aus dem Internet:

```mermaid
flowchart LR
    EC2["Private EC2 Instanz<br/>(10.0.2.15 — keine Public IP)"] -->|"1. Outbound Traffic<br/>0.0.0.0/0 → nat-gw"| NAT["AWS NAT Gateway<br/>(im Public Subnet + Elastic IP)"]
    NAT -->|"2. Default Route<br/>0.0.0.0/0 → igw"| IGW["Internet Gateway (IGW)"]
    IGW <-->|"3. Pakete & Updates"| INET["Internet / Paket-Repositories"]
    INET -.->|"Unaufgeforderter Inbound<br/>wird blockiert ❌"| NAT
```

## 2. Schritt-für-Schritt-Implementierung (5 Schritte)

### Schritt 1: NAT Gateway im Public Subnet erstellen
Ein häufiger Anfängerfehler besteht darin, das NAT Gateway direkt in das betroffene Private Subnet zu legen. Damit das NAT Gateway selbst das Internet erreichen kann, **muss** es zwingend in einem **Public Subnet** platziert werden.

### Schritt 2: Elastic IP (EIP) zuweisen
Beim Erstellen des NAT Gateways wird eine statische **Elastic IP (EIP)** zugewiesen. Alle ausgehenden Pakete der privaten Instanzen erscheinen nach außen unter dieser festen öffentlichen IP-Adresse (praktisch auch für IP-Allowlisting bei externen Partner-APIs).

### Schritt 3: Public Route Table prüfen
Stelle sicher, dass die Route Table des **Public Subnets** eine Default-Route auf das **Internet Gateway** besitzt:

| Ziel (Destination) | Ziel-Ressource (Target) | Bedeutung |
| :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | Interne Kommunikation innerhalb des gesamten VPCs |
| `0.0.0.0/0` | `igw-0a1b2c3d4e5f` | Sämtlicher externer Traffic geht direkt über das Internet Gateway |

### Schritt 4: Private Route Table aktualisieren
In der Route Table, die mit dem **Private Subnet** verknüpft ist, leitest du ausgehenden Internet-Traffic (`0.0.0.0/0`) auf das **NAT Gateway**:

| Ziel (Destination) | Ziel-Ressource (Target) | Bedeutung |
| :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | Interne VPC-Kommunikation (z. B. zu RDS oder Internal ALB) |
| `0.0.0.0/0` | `nat-0987654321fedcba` | Ausgehender Internetzugang über das NAT Gateway |

### Schritt 5: Konnektivität auf der privaten EC2-Instanz testen
Verbinde dich per **AWS Systems Manager (SSM)** oder Bastion-Host mit der privaten Instanz und verifiziere die Verbindung:

```bash
# 1. Ausgehende öffentliche IP prüfen (muss die Elastic IP des NAT Gateways sein)
curl -s https://checkip.amazonaws.com

# 2. Paketmanager-Konnektivität testen (Ubuntu/Debian oder Amazon Linux)
sudo apt-get update -y || sudo dnf check-update
```

## 3. Infrastructure as Code: Terraform-Beispiel

So definierst du Elastic IP, NAT Gateway und die zugehörige Private Route Table reproduzierbar in Terraform:

```hcl
# 1. Statische Elastic IP für das NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"

  tags = {
    Name = "prod-nat-eip"
  }
}

# 2. NAT Gateway im Public Subnet platzieren
resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public_a.id

  tags = {
    Name = "prod-nat-gateway"
  }

  depends_on = [aws_internet_gateway.main]
}

# 3. Private Route Table mit Default-Route auf das NAT Gateway
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name = "prod-private-rt"
  }
}

# 4. Private Subnet mit der Private Route Table verknüpfen
resource "aws_route_table_association" "private_a" {
  subnet_id      = aws_subnet.private_a.id
  route_table_id = aws_route_table.private.id
}
```

## 4. Troubleshooting-Checkliste: Wenn es trotzdem noch klemmt

Falls `curl` oder `apt update` trotz eingerichtetem NAT Gateway weiterhin hängt, prüfe diese vier Punkte in genau dieser Reihenfolge:

| Prüfpunkt | Typisches Symptom | Lösung |
| :--- | :--- | :--- |
| **1. Subnet-Verknüpfung (Subnet Associations)** | Route Table hat zwar `0.0.0.0/0 → nat-gw`, aber das Private Subnet nutzt noch die **Main Route Table** des VPCs. | Unter *VPC → Route Tables → Subnet Associations* prüfen, ob das Private Subnet explizit verknüpft ist. |
| **2. Platzierung des NAT Gateways** | `curl` läuft in ein Timeout, obwohl die Private Route Table stimmt. | Prüfen, ob das NAT Gateway wirklich in einem **Public Subnet** (mit Route `0.0.0.0/0 → igw`) liegt und nicht versehentlich in einem Private Subnet. |
| **3. Security Group Egress** | Verbindung wird sofort blockiert oder timed out. | Security Groups sind zwar *stateful*, benötigen aber eine **Outbound-Regel** (`0.0.0.0/0` auf Port `80`/`443` bzw. `All Traffic`). |
| **4. Network ACLs (NACLs) — Stateless!** | Ausgehende Anfrage geht raus, aber die Antwortpakete werden verworfen. | NACLs sind **stateless**: Neben Outbound `80`/`443` muss im Public- und Private-Subnet-NACL auch **Inbound für Ephemeral Ports (`1024–65535`)** erlaubt sein! |

## 5. Zwei Architektur-Upgrades für Produktion & Kostenoptimierung

1. **Multi-AZ Hochverfügbarkeit:**
   Ein einzelnes NAT Gateway liegt immer in genau einer Availability Zone. Fällt diese AZ aus, verlieren auch private Instanzen in anderen AZs ihren Internetzugang. Für kritische Produktionsumgebungen platziert man **pro Availability Zone ein eigenes NAT Gateway** mit jeweils eigener Private Route Table.

2. **Kosten senken mit VPC Endpoints (S3, ECR, SSM):**
   Beim NAT Gateway fallen neben der Stundengebühr auch Kosten pro verarbeitetem Gigabyte an. Wenn deine privaten EC2-Instanzen große Docker-Images aus **Amazon ECR** ziehen oder Daten mit **Amazon S3** austauschen, solltest du kostenlose **Gateway VPC Endpoints (S3 & DynamoDB)** bzw. **Interface Endpoints (ECR, SSM, CloudWatch)** einrichten – der Traffic bleibt dann komplett im AWS-Backbone und umgeht das NAT Gateway.

> **Wichtigste Erkenntnis:** Was auf den ersten Blick wie ein Problem auf der EC2-Instanz aussieht, ist in der Cloud oft eine **Routing- und Netzwerkarchitektur-Frage**. Wer *Subnets, Route Tables, IGW, NAT Gateway, Security Groups* und *stateless NACLs* sauber voneinander trennt, löst 95 % aller AWS-Netzwerkprobleme in wenigen Minuten.
> {: .prompt-tip }

> **Verwandte Artikel:** *Sichere, hochverfügbare & skalierbare AWS-Infrastruktur (VPC, EC2, ALB, ASG, RDS & SSM)* sowie *Project Blueprint: Ansible Two-Tier Architecture Deployment on AWS*.
> {: .prompt-info }
