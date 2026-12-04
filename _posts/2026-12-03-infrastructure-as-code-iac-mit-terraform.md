---
title: "Infrastructure as Code (IaC) mit Terraform"
date: 2026-12-03 12:00:00 +0100
categories: [DevOps, Kurs-Notizen]
tags: [terraform, iac, aws, infrastructure-as-code, state, devops]
mermaid: true
---

> **TL;DR:** **Infrastructure as Code (IaC)** beschreibt Server, Netzwerke und Cloud-Dienste deklarativ in versionierbarem Code statt über manuelle Klicks in der Web-Konsole. **Terraform** vergleicht den gewünschten Zustand (*HCL-Konfiguration*) mit dem aktuellen Zustand (*Terraform State*) und wendet Änderungen sicher über `init`, `plan` und `apply` an.

## 1. Der Terraform-Workflow im Überblick

```mermaid
flowchart LR
    HCL["HCL-Code<br/>(main.tf, variables.tf)"] --> INIT["terraform init<br/>(Provider & Backend laden)"]
    INIT --> PLAN["terraform plan<br/>(Änderungen berechnen)"]
    PLAN --> APPLY["terraform apply<br/>(Ressourcen erstellen/ändern)"]
    APPLY <--> STATE["terraform.tfstate<br/>(Remote State z. B. S3 + Locking)"]
    APPLY --> CLOUD["Cloud-Infrastruktur<br/>(AWS VPC, EC2, EKS)"]
```

## 2. Zentrale Bausteine in Terraform

| Baustein | Datei / Block | Zweck |
| :--- | :--- | :--- |
| **Provider** | `provider "aws"` | Schnittstelle zur Zielplattform (z. B. AWS, Azure, Kubernetes, GitHub). |
| **Resource** | `resource "aws_instance" "web"` | Konkrete Infrastruktur-Komponente, die erstellt und verwaltet wird. |
| **Data Source** | `data "aws_ami" "ubuntu"` | Liest bestehende Informationen aus der Cloud aus, ohne sie zu verändern. |
| **Variables** | `variables.tf` (`variable`) | Parametrisiert Konfigurationen für verschiedene Umgebungen (`dev`, `prod`). |
| **Outputs** | `outputs.tf` (`output`) | Gibt wichtige Werte nach dem `apply` aus (z. B. Public IP, VPC-ID). |
| **Modules** | `module "vpc"` | Wiederverwendbare Pakete aus zusammengehörigen Ressourcen. |

## 3. Praxisbeispiel: AWS EC2 + Security Group mit HCL

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

variable "aws_region" {
  type    = string
  default = "eu-central-1"
}

resource "aws_security_group" "web_sg" {
  name        = "devops-web-sg"
  description = "Erlaubt HTTP und SSH"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "app_server" {
  ami                    = "ami-0faab6bdbac9486fb"
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  tags = {
    Name        = "devops-app-server"
    Environment = "dev"
  }
}

output "instance_public_ip" {
  value = aws_instance.app_server.public_ip
}
```

## 4. State-Management & Best Practices im Team

Terraform speichert die Zuordnung zwischen deinem Code und den real existierenden Cloud-Ressourcen in der **`terraform.tfstate`**-Datei:

* **Remote State statt lokalem State:** In Teams gehört der State nicht ins Git-Repository, sondern in ein zentrales Backend (z. B. **AWS S3** mit Verschlüsselung und Versionierung).
* **State Locking:** Verhindert, dass zwei Entwickler oder CI-Pipelines gleichzeitig `terraform apply` ausführen und den State korrumpieren (z. B. via S3 Native Lockfile oder DynamoDB).
* **Keine Secrets im Code:** Zugangsdaten niemals hart in `.tf`-Dateien schreiben – stattdessen Umgebungsvariablen (`AWS_ACCESS_KEY_ID`, `TF_VAR_...`), IAM-Rollen (OIDC in GitHub Actions) oder den AWS Secrets Manager nutzen.
* **Umgebungen sauber trennen:** Separate State-Dateien für `dev`, `staging` und `prod` verwenden, damit ein Testlauf niemals versehentlich Produktionsressourcen löscht.

## 5. Typische Stolperfallen & Debugging

* **`Error acquiring the state lock`:**
  Ein vorheriger Lauf wurde abgebrochen oder läuft gerade parallel. Lösung: Sicherstellen, dass keine andere Pipeline aktiv ist, und erst danach im Notfall mit `terraform force-unlock <LOCK_ID>` entsperren.
* **Configuration Drift (manuelle Änderungen in der Cloud):**
  Jemand hat eine Security Group oder EC2-Instanz manuell in der AWS-Konsole geändert. Beim nächsten `terraform plan` will Terraform den im Code definierten Soll-Zustand wiederherstellen. Lösung: Änderungen immer über Code ausrollen und Drift regelmäßig per `terraform plan` prüfen.
* **Versehentliches Löschen zustandsbehafteter Ressourcen:**
  Manche Änderungen erzwingen ein *Replace* (`-/+ destroy and then create replacement`), z. B. bei bestimmten Datenbank- oder VPC-Parametern. Lösung: Den Output von `terraform plan` vor jedem `apply` genau auf `destroy` oder `replace` prüfen und bei kritischen Ressourcen `lifecycle { prevent_destroy = true }` setzen.

**Vorheriger Teil:** *Teil 7 – Kubernetes vertieft: ConfigMaps, Secrets, Storage & Ingress*