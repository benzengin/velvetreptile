## title: "Project Blueprint: Deploying the NextOps Application to an Azure Linux VM with Azure DevOps CI/CD"
date: 2026-12-13 11:00:00 +0100
categories: \[DevOps, CI/CD\]
tags: \[azure, azure-devops, cicd, nginx, linux, ssh, npm, pipelines, devops\]
mermaid: true

> **TL;DR:** A practical end-to-end guide to building and deploying the **NextOps** web application onto an **Azure Linux VM** running **Nginx** using **Azure DevOps CI/CD Pipelines**—including a **self-hosted build agent**, **NPM build & pipeline artifacts**, an **SSH service connection**, and step-by-step troubleshooting for Linux file permissions.
> {: .prompt-info }

## 1. Architecture & CI/CD Pipeline Overview

This workflow separates **Build (CI)** and **Release/Deployment (CD)** stages inside **Azure DevOps Pipelines**, uses a **self-hosted agent** for fast local NPM builds and caching, transfers versioned build artifacts over an **SSH Service Connection**, and serves the application from **Nginx** on an **Azure Linux VM**.

```
flowchart LR
    GIT["1. Git Repository<br/>(NextOps Source Code)"] -->|"Trigger / Push"| AGENT["2. Self-Hosted Azure DevOps Agent<br/>(npm ci & npm run build)"]
    AGENT -->|"3. Publish Artifact"| ART["4. Pipeline Artifacts<br/>(Versioned Build Drop)"]
    ART -->|"5. Download Artifact"| CD["6. CD Stage<br/>(SSH Service Connection)"]
    CD -->|"7. Copy Files Over SSH<br/>& Reload Nginx"| VM["8. Azure Linux VM<br/>(Nginx Web Server)"]

```

## 2. Stack & Key Components

| Component | Role in Pipeline | Key Responsibility | 
| ----- | ----- | ----- | 
| **Microsoft Azure** | Cloud Infrastructure | Hosts the Linux Virtual Machine (`Ubuntu`) and network security rules (NSG allowing HTTP `80`/HTTPS `443` and SSH `22`). | 
| **Azure DevOps Pipelines** | CI/CD Orchestration | Runs YAML-defined build and deployment stages, manages artifacts, and handles service connections. | 
| **Git Repository** | Source of Truth | Stores NextOps application code and pipeline configuration (`azure-pipelines.yml`). | 
| **Self-Hosted Azure DevOps Agent** | Build Runner | Executes `npm` commands with persistent local cache and direct access to internal tools or networks. | 
| **NPM & Build Artifacts** | Packaging | Compiles the application bundle (`dist/` or `build/`) and publishes it as a reusable pipeline artifact. | 
| **SSH Service Connection** | Secure Transport | Authenticates Azure DevOps securely to the Azure Linux VM without embedding raw keys in YAML. | 
| **Nginx on Linux VM** | Web Server | Serves the built NextOps static/SPA files cleanly and reliably. | 

## 3. Step-by-Step Implementation

### Step 1: Prepare the Self-Hosted Azure DevOps Agent

On your build machine or VM running the agent, verify Node.js and `npm` are available and register the agent with your Azure DevOps organization and project:

```
node -v
npm -v

# Configure Azure DevOps Agent (run inside the agent directory)
./config.sh \
  --url https://dev.azure.com/<YOUR_ORG> \
  --auth pat \
  --token <YOUR_PAT> \
  --pool <YOUR_AGENT_POOL> \
  --agent nextops-build-agent \
  --acceptTeeEula

sudo ./svc.sh install
sudo ./svc.sh start

```

### Step 2: Prepare the Azure Linux VM & Nginx

Install Nginx on the target Azure Linux VM and make sure the web root directory exists and is owned appropriately:

```
sudo apt-get update -y
sudo apt-get install -y nginx

sudo mkdir -p /var/www/nextops
sudo chown -R $USER:www-data /var/www/nextops
sudo chmod -R 775 /var/www/nextops

```

Configure Nginx (`/etc/nginx/sites-available/nextops`) to serve the application with SPA fallback support:

```
server {
    listen 80;
    server_name _;

    root /var/www/nextops;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}

```

Enable the site and reload Nginx:

```
sudo ln -sf /etc/nginx/sites-available/nextops /etc/nginx/sites-enabled/nextops
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx

```

### Step 3: Create an SSH Service Connection in Azure DevOps

In **Azure DevOps → Project Settings → Service connections → New service connection → SSH**:

1. Enter the **Host name** (Public IP or DNS name of your Azure Linux VM).
2. Set **Port** to `22` (restricted to your Azure DevOps / agent IP range in the Azure Network Security Group).
3. Provide the **User name** (e.g., `azureuser` or `deployuser`) and **Private key** (matching the authorized public key on the VM).
4. Name the connection `azure-vm-ssh-connection` and save.

### Step 4: Azure DevOps CI/CD Pipeline (`azure-pipelines.yml`)

This multi-stage pipeline builds the NextOps app with `npm` on the self-hosted agent, publishes the build artifact, downloads it in the deploy stage, copies files over SSH, and reloads Nginx:

```
trigger:
  branches:
    include:
      - main

pool:
  name: Default # Replace with your self-hosted agent pool name

variables:
  sshConnectionName: "azure-vm-ssh-connection"
  targetWebDir: "/var/www/nextops"

stages:
  - stage: Build
    displayName: "CI: Build NextOps App with NPM"
    jobs:
      - job: BuildJob
        displayName: "Install Dependencies, Build & Publish Artifact"
        steps:
          - task: NodeTool@0
            displayName: "Use Node.js 20.x"
            inputs:
              versionSpec: "20.x"

          - script: |
              npm ci
              npm run build
            displayName: "Run NPM Install and Production Build"

          - task: PublishPipelineArtifact@1
            displayName: "Publish NextOps Build Artifact"
            inputs:
              targetPath: "$(System.DefaultWorkingDirectory)/dist"
              artifact: "nextops-build"
              publishLocation: "pipeline"

  - stage: Deploy
    displayName: "CD: Deploy to Azure Linux VM via SSH"
    dependsOn: Build
    condition: succeeded()
    jobs:
      - job: DeployJob
        displayName: "Download Artifact, Copy Over SSH & Reload Nginx"
        steps:
          - task: DownloadPipelineArtifact@2
            displayName: "Download NextOps Build Artifact"
            inputs:
              buildType: "current"
              artifactName: "nextops-build"
              targetPath: "$(Pipeline.Workspace)/nextops-build"

          - task: CopyFilesOverSSH@0
            displayName: "Copy Build Files to Azure Linux VM"
            inputs:
              sshEndpoint: "$(sshConnectionName)"
              sourceFolder: "$(Pipeline.Workspace)/nextops-build"
              contents: "**"
              targetFolder: "$(targetWebDir)"
              cleanTargetFolder: true
              overwrite: true

          - task: SSH@0
            displayName: "Verify Permissions & Reload Nginx"
            inputs:
              sshEndpoint: "$(sshConnectionName)"
              runOptions: "inline"
              inline: |
                set -e
                sudo chown -R www-data:www-data $(targetWebDir)
                sudo find $(targetWebDir) -type d -exec chmod 755 {} \;
                sudo find $(targetWebDir) -type f -exec chmod 644 {} \;
                sudo nginx -t
                sudo systemctl reload nginx
                echo "Deployment succeeded!"

```

## 4. Troubleshooting Linux File Permissions & Deployment Issues

Permission errors on the target Linux VM are one of the most common hurdles when deploying web files via SSH:

| Symptom / Error | Root Cause | Fix | 
| ----- | ----- | ----- | 
| **`Permission denied` during `CopyFilesOverSSH`** | The SSH login user does not own or have write access to `/var/www/nextops` (often owned by `root` or `www-data` with `755`). | Grant group ownership or add the deploy user to the target group and set `775` on the directory before copying, then normalize ownership (`www-data:www-data`) after copying. | 
| **Nginx returns `403 Forbidden` after deployment** | Uploaded files have overly restrictive permissions (e.g., `600` from strict `umask`) or directories lack execute (`+x`) permission. | Ensure directories have `755` (`rwxr-xr-x`) and files have `644` (`rw-r--r--`) so the Nginx worker process can traverse and read them. | 
| **Pipeline fails with `Permission denied (publickey)`** | Wrong private key in the SSH Service Connection or incorrect permissions on `~/.ssh/authorized_keys` on the VM. | Ensure `~/.ssh` is `700` and `~/.ssh/authorized_keys` is `600` owned by the SSH user on the Azure Linux VM. | 
| **`npm run build` fails on self-hosted agent** | Outdated Node/NPM version, missing system build tools, or stale `node_modules` cache. | Use `npm ci` instead of `npm install` for deterministic builds and verify the agent service runs with the expected `PATH`. | 

> **Avoid `chmod 777`:** Never leave web directories set to `777` (world-writable). Instead, keep your SSH deploy user's group permissions clean during upload and set `www-data:www-data` (`755` for directories, `644` for files) once files are in place.
> {: .prompt-warning }

## 5. Next Evolution Steps

Once your VM + SSH + Nginx pipeline is rock-solid, consider these natural upgrades for production scale:

1. **HTTPS with TLS Certificates:** Front Nginx with **Let's Encrypt (Certbot)** or terminate TLS on an **Azure Application Gateway / Load Balancer**.
2. **Environments & Approvals:** Add Azure DevOps `environments` (e.g., `staging`, `production`) with deployment checks and manual approvals before promoting builds.
3. **Containerized Path:** Package the NextOps build into a Docker image pushed to **Azure Container Registry (ACR)** and deploy to **Azure Container Apps** or **Azure Kubernetes Service (AKS)**.

> **Related Posts:** *Project Blueprint: Ansible Two-Tier Architecture Deployment on AWS*, *Top 180 DevOps Interview Questions & Answers*, and *Cloud Architecture & Production Patterns*.
> {: .prompt-tip }
