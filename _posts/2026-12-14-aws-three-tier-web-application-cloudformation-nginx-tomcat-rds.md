---
title: "Projekt-Blueprint: AWS Three-Tier Web Application Deployment mit CloudFormation (Nginx, Apache Tomcat & MySQL RDS)"
date: 2026-12-14 08:40:00 +0100
lang: de
categories: [DevOps, Cloud-Architektur]
tags: [aws, cloudformation, vpc, ec2, nginx, tomcat, rds, mysql, iac, devops]
mermaid: true
---

> **TL;DR:** Ein praxisnaher End-to-End-Blueprint für eine klassische **Three-Tier-Webanwendung auf AWS** – vollständig als **Infrastructure as Code (IaC) mit AWS CloudFormation** definiert: mit isoliertem **Amazon VPC** (Public & Private Subnets), **Nginx Reverse Proxy** im Public Subnet, **Apache Tomcat (Java WAR-Deployment)** im Private Subnet sowie einer verwalteten **Amazon RDS (MySQL)**-Datenbank inklusive Bastion/Proxy-Zugriff und Troubleshooting-Playbook.
{: .prompt-info }

## 1. Architektur-Überblick: Drei Schichten sauber getrennt

Eine **Three-Tier-Architektur** trennt Präsentation, Anwendungslogik und Datenhaltung physisch und netzwerktechnisch voneinander. Dadurch bleibt sowohl der Application-Server (**Apache Tomcat**) als auch die Datenbank (**Amazon RDS MySQL**) vor direktem Zugriff aus dem Internet geschützt:

```mermaid
flowchart TB
    USER["Internet / Clients"] --> IGW["Internet Gateway (IGW)"]
    IGW --> WEB["Tier 1: Presentation Layer (Public Subnet)<br/>EC2 Nginx Reverse Proxy + Bastion"]
    WEB -->|"HTTP Port 8080<br/>(nur Nginx SG)"| APP["Tier 2: Application Layer (Private Subnet)<br/>EC2 Apache Tomcat (Java WAR)"]
    APP -->|"Outbound Updates"| NAT["NAT Gateway (Public Subnet)"]
    NAT --> IGW
    APP -->|"MySQL Port 3306<br/>(nur Tomcat SG)"| DB["Tier 3: Data Layer (Private DB Subnets)<br/>Amazon RDS (MySQL)"]
    ADMIN["DevOps Engineer"] -.->|"SSH ProxyJump / Bastion"| APP
```

## 2. Tech-Stack & AWS-Komponenten im Zusammenspiel

| Schicht / Bereich | AWS Service / Werkzeug | Aufgabe in der Architektur |
| :--- | :--- | :--- |
| **Infrastructure as Code** | **AWS CloudFormation** | Beschreibt VPC, Subnets, Route Tables, Security Groups, EC2-Instanzen und RDS deklarativ in YAML-Templates. |
| **Netzwerk & Isolation** | **Amazon VPC, IGW & NAT Gateway** | Trennt öffentliche Proxy-Ressourcen von privaten Anwendungs- und Datenbankservern bei kontrolliertem Outbound-Traffic. |
| **Firewall & Zugriff** | **Security Groups** | Erzwingt strikte Schicht-zu-Schicht-Kommunikation (Internet → Nginx `80/443` → Tomcat `8080` → RDS `3306`). |
| **Tier 1: Web / Proxy** | **EC2 + Nginx** | Terminiert eingehende Client-Anfragen, liefert statische Assets aus und leitet dynamische Requests an Apache Tomcat weiter. |
| **Tier 2: Application** | **EC2 + Apache Tomcat** | Führt die Java-Webanwendung (`.war`-Datei) im geschützten Private Subnet aus. |
| **Tier 3: Database** | **Amazon RDS (MySQL)** | Verwaltete relationale Datenbank im privaten Subnetz mit automatischen Backups und Patch-Management. |

## 3. AWS CloudFormation Template-Auszug (`three-tier-stack.yaml`)

In **AWS CloudFormation** werden Ressourcen, Parameter und Sicherheitsregeln deklarativ verknüpft. Wichtig ist dabei `NoEcho: true` für Datenbank-Passwörter, damit sensible Werte niemals in der AWS-Konsole oder in Logs im Klartext erscheinen:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Three-Tier Web Application Architecture (VPC, Nginx, Tomcat, RDS MySQL)"

Parameters:
  VpcCidr:
    Type: String
    Default: "10.0.0.0/16"
  DBMasterUsername:
    Type: String
    Default: "admin"
  DBMasterPassword:
    Type: String
    NoEcho: true
    MinLength: 12

Resources:
  # 1. VPC & Internet Gateway
  AppVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCidr
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: three-tier-vpc

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref AppVPC
      InternetGatewayId: !Ref InternetGateway

  # 2. Security Groups (Strikte Tier-zu-Tier-Referenzen)
  NginxSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow HTTP/HTTPS and SSH to Public Nginx Proxy"
      VpcId: !Ref AppVPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 203.0.113.10/32 # Eigene Admin-IP einschränken!

  TomcatSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow Tomcat 8080 and SSH only from Nginx/Bastion SG"
      VpcId: !Ref AppVPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 8080
          ToPort: 8080
          SourceSecurityGroupId: !Ref NginxSecurityGroup
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          SourceSecurityGroupId: !Ref NginxSecurityGroup

  RDSSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow MySQL 3306 only from Tomcat Application SG"
      VpcId: !Ref AppVPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 3306
          ToPort: 3306
          SourceSecurityGroupId: !Ref TomcatSecurityGroup
```

Stack-Validierung und Deployment über die AWS CLI:

```bash
# 1. CloudFormation-Template vorab auf Syntax- und Ressourcenfehler prüfen
aws cloudformation validate-template \
  --template-body file://three-tier-stack.yaml

# 2. Stack ausrollen
aws cloudformation deploy \
  --stack-name three-tier-webapp-prod \
  --template-file three-tier-stack.yaml \
  --parameter-overrides DBMasterPassword="S3cureRdsPassword!2026" \
  --capabilities CAPABILITY_IAM
```

## 4. Praxis-Konfiguration: Nginx Reverse Proxy & Tomcat WAR-Deployment

### Nginx Reverse Proxy (`/etc/nginx/conf.d/tomcat-proxy.conf`)

Auf der öffentlichen EC2-Instanz nimmt **Nginx** eingehende Requests auf Port `80` an und leitet sie an die private IP-Adresse des **Apache Tomcat**-Servers (`Port 8080`) weiter:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://<TOMCAT_PRIVATE_IP>:8080/;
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

### SSH ProxyJump & WAR-Deployment auf Apache Tomcat

Da der Tomcat-Server im **Private Subnet** keine öffentliche IP besitzt, verbindest du dich über den öffentlichen Proxy/Bastion-Host (`ProxyJump`) und deployt die `.war`-Datei in das `webapps/`-Verzeichnis von Tomcat:

```bash
# 1. WAR-Datei über Bastion/Proxy-Host auf den privaten Tomcat-Server kopieren
scp -o ProxyJump=ec2-user@<NGINX_PUBLIC_IP> \
  target/myapp.war ec2-user@<TOMCAT_PRIVATE_IP>:/tmp/myapp.war

# 2. Per SSH ProxyJump verbinden und Tomcat-Deployment aktivieren
ssh -J ec2-user@<NGINX_PUBLIC_IP> ec2-user@<TOMCAT_PRIVATE_IP> << 'EOF'
  sudo mv /tmp/myapp.war /opt/tomcat/webapps/ROOT.war
  sudo chown tomcat:tomcat /opt/tomcat/webapps/ROOT.war
  sudo systemctl restart tomcat
EOF
```

## 5. Troubleshooting-Guide für typische Three-Tier-Probleme

| Problem / Symptom | Häufige Ursache | Schnelle Lösung |
| :--- | :--- | :--- |
| **`502 Bad Gateway` im Browser** | Nginx erreicht Tomcat nicht (falsche Private IP, Security Group blockiert Port `8080` oder Tomcat-Dienst läuft nicht). | Auf dem Nginx-Server `curl -I http://<TOMCAT_PRIVATE_IP>:8080` testen und `TomcatSecurityGroup` prüfen. |
| **Java-App startet, aber RDS-Verbindung schlägt fehl** | `RDSSecurityGroup` erlaubt Port `3306` nicht von `TomcatSecurityGroup`, oder JDBC-URL/Credentials in `context.xml` / `application.properties` stimmen nicht. | Von der Tomcat-Instanz aus `nc -zv <RDS_ENDPOINT> 3306` prüfen und JDBC-Verbindungsparameter verifizieren. |
| **CloudFormation-Rollback (`CREATE_FAILED`)** | RDS benötigt mindestens **zwei Private Subnets in zwei verschiedenen Availability Zones** für die `AWS::RDS::DBSubnetGroup`. | Im CloudFormation-Template immer mindestens zwei Private Subnets (z. B. `eu-central-1a` und `eu-central-1b`) für RDS anlegen. |
| **SSH-Zugriff auf Tomcat im Private Subnet schlägt fehl** | SSH-Key liegt nicht im lokalen `ssh-agent` (`ssh-add`) oder `TomcatSecurityGroup` erlaubt Port `22` nicht vom Bastion-Host. | `ssh-add ~/.ssh/aws-key.pem` ausführen und Inbound-Regel für Port `22` in der Tomcat-SG prüfen. |

> **Wichtige CloudFormation-Regel für RDS:** Auch wenn du nur eine einzelne RDS-Instanz startest, verlangt AWS für die `DBSubnetGroup` zwingend **mindestens zwei Subnets in unterschiedlichen Availability Zones** – andernfalls schlägt die Stack-Erstellung sofort mit einem Rollback fehl.
{: .prompt-warning }

> **Verwandte Artikel:** *Sichere, hochverfügbare & skalierbare AWS-Infrastruktur (VPC, EC2, ALB, ASG, RDS & SSM)*, *AWS VPC Troubleshooting: Sicherer Internetzugang für private EC2-Instanzen mit NAT Gateway* sowie *Project Blueprint: Ansible Two-Tier Architecture Deployment on AWS*.
{: .prompt-tip }
