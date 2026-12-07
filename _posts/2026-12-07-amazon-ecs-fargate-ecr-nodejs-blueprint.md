---
title: "Projekt-Blueprint: Containerisierte Node.js-App mit Amazon ECR & ECS Fargate deployen"
date: 2026-12-07 10:15:00 +0100
lang: de
categories: [DevOps, Kurs-Notizen]
tags: [aws, ecs, fargate, ecr, docker, nodejs, iam, cloud, devops]
mermaid: true
---

> **TL;DR:** Ein kompletter Praxis-Leitfaden, um eine containerisierte **Node.js-Anwendung** von Grund auf über **Amazon ECR** (Container Registry) und **Amazon ECS mit AWS Fargate** (Serverless Container Runtime) bereitzustellen – inklusive aller CLI-Befehle, IAM-Policies, Security-Group-Regeln, Troubleshooting-Tipps und Produktions-Upgrades.
{: .prompt-info }

## 1. Architektur & Projekt-Ablauf im Überblick

Während **Amazon EKS** ein vollständiges Kubernetes-Cluster bereitstellt, bietet **Amazon ECS mit Fargate** einen deutlich schlankeren Weg, Container auf AWS auszuführen – komplett ohne eigene Control-Plane oder EC2-Worker-Nodes verwalten zu müssen.

```mermaid
flowchart LR
    EC2["1. Build-Host (Ubuntu EC2)<br/>Docker + AWS CLI v2"] -->|"2. docker build & push"| ECR["3. Amazon ECR<br/>(Container Image Registry)"]
    ECR -->|"4. Image Pull"| ECS["5. Amazon ECS Cluster<br/>(AWS Fargate Task - Port 8000)"]
    USER["6. Browser / Client"] -->|"HTTP :8000<br/>(Security Group offen)"| ECS
```

## 2. Beispiel-Anwendung (`Node.js` + `Dockerfile`)

Für das Projekt genügt eine schlanke Node.js-Anwendung auf Port `8000` inklusive Health-Endpoint:

### `server.js`

```javascript
const http = require("http");

const PORT = process.env.PORT || 8000;

const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    return res.end(JSON.stringify({ status: "healthy" }));
  }

  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(
    JSON.stringify({
      message: "Hello from Amazon ECS Fargate!",
      timestamp: new Date().toISOString(),
    })
  );
});

server.listen(PORT, "0.0.0.0", () => {
  console.log(`Server running on port ${PORT}`);
});
```

### `Dockerfile`

```dockerfile
FROM node:20-alpine

WORKDIR /app
COPY server.js ./

USER node
EXPOSE 8000

CMD ["node", "server.js"]
```

## 3. Schritt-für-Schritt-Implementierung

### Schritt 1: Ubuntu-Instanz vorbereiten & Docker installieren

Starte eine Ubuntu-EC2-Instanz (z. B. `t3.micro`), verbinde dich per SSH und installiere Docker sauber ohne Paket-Tippfehler:

```bash
sudo apt-get update -y
sudo apt-get install -y docker.io unzip curl

sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker

# Installation prüfen
docker --version
```

> **Achtung bei Paketnamen:** Ein einzelnes versehentliches Leerzeichen wie `docker. io` statt `docker.io` führt sofort zum Abbruch von `apt-get install`.
{: .prompt-warning }

### Schritt 2: AWS CLI v2 installieren & IAM-Zugriff einrichten

Installiere die aktuelle **AWS CLI v2** und verknüpfe sie über eine **IAM-Instanzrolle** (empfohlen) oder einen IAM-User:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q awscliv2.zip
sudo ./aws/install

aws --version
aws sts get-caller-identity
```

### Schritt 3: Image bauen & nach Amazon ECR pushen

Hier gibt es zwei Varianten – **Public ECR** (wie im schnellen Demo-Setup) und **Private ECR** (Standard für Unternehmens-Workloads):

#### Variante A: Public ECR (`us-east-1` Pflicht für Login!)

```bash
# Public ECR Authentifizierung läuft IMMER über us-east-1!
aws ecr-public get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin public.ecr.aws

# Public Repository anlegen
aws ecr-public create-repository \
  --repository-name nodejs-ecs-demo \
  --region us-east-1

# Image bauen, taggen & pushen (Alias aus der AWS-Ausgabe einsetzen)
docker build -t nodejs-ecs-demo:v1 .
docker tag nodejs-ecs-demo:v1 public.ecr.aws/<DEIN_ALIAS>/nodejs-ecs-demo:v1
docker push public.ecr.aws/<DEIN_ALIAS>/nodejs-ecs-demo:v1
```

#### Variante B: Private ECR (Best Practice für Produktion)

```bash
AWS_REGION="eu-central-1"
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REPO_NAME="nodejs-ecs-demo"

aws ecr create-repository --repository-name $REPO_NAME --region $AWS_REGION

aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

docker build -t $REPO_NAME:v1 .
docker tag $REPO_NAME:v1 $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$REPO_NAME:v1
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$REPO_NAME:v1
```

### Schritt 4: IAM Execution Role für ECS Fargate

Damit ECS Fargate das Image aus ECR herunterladen und Container-Logs nach CloudWatch schreiben darf, benötigt der Task eine `ecsTaskExecutionRole`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

```bash
aws iam create-role \
  --role-name ecsTaskExecutionRole \
  --assume-role-policy-document file://trust-policy.json

aws iam attach-role-policy \
  --role-name ecsTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

### Schritt 5: ECS-Cluster, Task-Definition & Task starten

1. **ECS-Cluster erstellen:**
   ```bash
   aws ecs create-cluster --cluster-name nodejs-fargate-cluster --region eu-central-1
   ```
2. **Task-Definition (`task-def.json`) registrieren:**
   ```json
   {
     "family": "nodejs-app-task",
     "networkMode": "awsvpc",
     "requiresCompatibilities": ["FARGATE"],
     "cpu": "256",
     "memory": "512",
     "executionRoleArn": "arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskExecutionRole",
     "containerDefinitions": [
       {
         "name": "nodejs-app",
         "image": "public.ecr.aws/<DEIN_ALIAS>/nodejs-ecs-demo:v1",
         "essential": true,
         "portMappings": [
           {
             "containerPort": 8000,
             "hostPort": 8000,
             "protocol": "tcp"
           }
         ]
       }
     ]
   }
   ```
   ```bash
   aws ecs register-task-definition \
     --cli-input-json file://task-def.json \
     --region eu-central-1
   ```
3. **Security Group für Port `8000` öffnen & Task starten:**
   ```bash
   # Eingehenden Traffic auf Port 8000 erlauben
   aws ec2 authorize-security-group-ingress \
     --group-id <SG_ID> \
     --protocol tcp \
     --port 8000 \
     --cidr 0.0.0.0/0 \
     --region eu-central-1

   # Fargate Task mit Public IP starten
   aws ecs run-task \
     --cluster nodejs-fargate-cluster \
     --launch-type FARGATE \
     --task-definition nodejs-app-task \
     --network-configuration "awsvpcConfiguration={subnets=[<PUBLIC_SUBNET_ID>],securityGroups=[<SG_ID>],assignPublicIp=ENABLED}" \
     --region eu-central-1
   ```

Nach wenigen Sekunden wechselt der Task-Status auf `RUNNING`. Über die zugewiesene **Public IP** (`http://<PUBLIC_IP>:8000`) antwortet deine Node.js-App direkt aus Fargate.

## 4. Troubleshooting-Checkliste (Typische Stolperfallen)

| Problem / Symptom | Häufigste Ursache | Lösung |
| :--- | :--- | :--- |
| **`docker login` bei Public ECR schlägt fehl** | Falsche AWS-Region im Login-Befehl übergeben. | Für `public.ecr.aws` immer `--region us-east-1` verwenden – selbst wenn dein Cluster in `eu-central-1` läuft. |
| **Browser lädt endlos (`Connection timed out`)** | Port `8000` fehlt in der Security Group oder `assignPublicIp=DISABLED`. | Inbound-Regel für TCP Port `8000` prüfen und sicherstellen, dass der Task in einem Public Subnet mit aktivierter Public IP läuft. |
| **Task stoppt sofort mit `CannotPullContainerError`** | `ecsTaskExecutionRole` fehlt oder hat keine ECR-Leserechte. | `AmazonECSTaskExecutionRolePolicy` an die Execution Role anhängen und Image-URI auf Tippfehler prüfen. |
| **App startet im Container, ist aber von außen nicht erreichbar** | Server lauscht nur auf `127.0.0.1` statt `0.0.0.0`. | In Node.js explizit `server.listen(8000, "0.0.0.0")` konfigurieren. |

## 5. Vom Demo-Setup zur Produktions-Architektur

Für den produktiven Betrieb solltest du dieses Setup um drei Bausteine erweitern:

1. **ECS Service + Application Load Balancer (ALB):** Statt eines einzelnen Tasks mit wechselnder Public IP betreibst du einen **ECS Service** in *Private Subnets* hinter einem **ALB** (inklusive HTTPS/ACM-Zertifikat, Health Checks und Auto-Scaling).
2. **CI/CD mit GitHub Actions statt EC2-Build-Server:** Baue und pushe das Docker-Image automatisiert über **GitHub Actions + OIDC** nach Private ECR – dann brauchst du keine dauerhaft laufende EC2-Instanz als Build-Server.
3. **Aufräumen nicht vergessen (`Cleanup`):** Nach Abschluss deiner Tests den Task stoppen (`aws ecs stop-task`), das ECR-Repository löschen und die Build-EC2-Instanz terminieren, um unnötige AWS-Kosten zu vermeiden.

> **Verwandte Artikel:** *Teil 3 & 4 – Docker & Container*, *Teil 5 – CI/CD & Automatisierung*, *End-to-End Kubernetes Project Blueprint auf AWS EKS* sowie *Cloud Architecture & Production Patterns (AWS & Terraform)*.
{: .prompt-tip }