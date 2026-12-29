---
title: "100 Production-Ready AI Prompts for DevOps Engineers (With Expected Answers)"
date: 2026-12-15 08:25:00 +0100
categories: [DevOps, AI & Automation]
tags: [devops, ai-prompts, prompt-engineering, kubernetes, aws, terraform, docker, cicd, devsecops, gitops]
mermaid: true
---
{% raw %}

> **TL;DR:** A curated, copy-paste-ready library of **100 reliable DevOps AI prompts with concrete expected answers and outputs**, spanning your entire cloud-native tech stack: **Linux & Networking, Docker, Kubernetes (EKS), Terraform & CloudFormation, AWS, Ansible & Azure, CI/CD & GitOps (GitHub Actions, Jenkins, Azure DevOps, Argo CD), DevSecOps (Trivy, SonarQube, OIDC), API Architecture**, and **MCP / Agentic Workflows**.
{: .prompt-info }

## How to Get Reliable (Non-Flaky) Outputs from DevOps Prompts

Every prompt in this catalog follows a deterministic 4-part structure so AI assistants behave like senior platform engineers rather than guessing:

```mermaid
flowchart LR
    ROLE["1. Role & Scope<br/>(Senior SRE / Platform Engineer)"] --> CTX["2. Environment Context<br/>(Versions, Cloud, Runtime)"]
    CTX --> CON["3. Hard Constraints<br/>(Least Privilege, No Secret Leaks)"]
    CON --> OUT["4. Exact Output Contract<br/>(Unified Diff, HCL, YAML, Commands)"]
```

> **Security Rule:** Always redact API keys, AWS Account IDs, internal private keys, and customer PII before pasting logs or manifests into any LLM prompt.
{: .prompt-warning }

---

## Category 1: Linux, Shell Scripting & Networking (Prompts 1–10)

### 1. Safe Bash Script Hardening
* **Prompt:** *"Act as a Senior Linux SRE. Refactor this deployment script to enforce strict error handling (`set -euo pipefail`), validate required environment variables (`APP_ENV`, `IMAGE_TAG`), and clean up temporary files on exit. Output only the hardened bash script."*
* **Expected Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

: "${APP_ENV:?ERROR: APP_ENV must be set}"
: "${IMAGE_TAG:?ERROR: IMAGE_TAG must be set}"

TMP_DIR="$(mktemp -d)"
trap 'rm -rf "$TMP_DIR"' EXIT

echo "Deploying version ${IMAGE_TAG} to ${APP_ENV} using ${TMP_DIR}"
```

### 2. High Disk Usage Triage Without Deleting Open Logs
* **Prompt:** *"A production Ubuntu 24.04 server reports 98% disk usage on `/`, yet `du -sh /*` only accounts for 40%. Provide the exact commands to identify deleted-but-open file descriptors and safely truncate them without restarting services."*
* **Expected Answer:** Run `sudo lsof +L1` (or `sudo find /proc/*/fd -ls 2>/dev/null | grep '(deleted)'`) to locate processes holding open handles to deleted log files, then truncate via `: > /proc/<PID>/fd/<FD>` instead of `rm` so disk blocks are released immediately without restarting the daemon.

### 3. Linux Systemd Service Auto-Restart & Resource Limits
* **Prompt:** *"Write a systemd unit file `/etc/systemd/system/worker.service` for a Python background worker running as non-root user `appuser`, restarting automatically on failure after 5 seconds, and capped at 512MB RAM."*
* **Expected Answer:**
```ini
[Unit]
Description=Background Worker Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/worker
ExecStart=/opt/worker/venv/bin/python -m worker.main
Restart=on-failure
RestartSec=5s
MemoryMax=512M

[Install]
WantedBy=multi-user.target
```

### 4. Diagnosing TCP Connection Timeouts vs. Connection Refused
* **Prompt:** *"Explain the exact network-layer difference between `Connection timed out` and `Connection refused` when testing `curl -v https://internal-api:8443`, and provide a 3-command diagnostic sequence."*
* **Expected Answer:** `Connection refused` means packets reached the host and a TCP `RST` was returned (no process listening on port `8443`). `Connection timed out` means packets were silently dropped (Security Group, NACL, firewall, or missing NAT/route). Run: `ss -tulpn | grep 8443`, `nc -zv -w 3 internal-api 8443`, and `tcpdump -ni any port 8443`.

### 5. SSL/TLS Certificate Expiry & Chain Audit
* **Prompt:** *"Give a one-line `openssl` command to inspect the full certificate chain, SANs, and expiration dates of `api.example.com:443` using SNI."*
* **Expected Answer:**
```bash
echo | openssl s_client -showcerts -servername api.example.com -connect api.example.com:443 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

### 6. Nginx Reverse Proxy WebSocket & Health Check Config
* **Prompt:** *"Generate an Nginx server block that proxies `/api/` to `http://127.0.0.1:8080`, supports WebSocket upgrades, forwards `X-Forwarded-For` and `X-Forwarded-Proto`, and exposes `/healthz` returning `200 OK`."*
* **Expected Answer:**
```nginx
server {
    listen 80;
    server_name _;

    location = /healthz {
        access_log off;
        return 200 "OK\n";
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 7. Finding Processes Causing High I/O Wait (`iowait`)
* **Prompt:** *"CPU `iowait` spiked to 65% on a Linux database node. List the top 3 commands using `sysstat` and `iotop` to pinpoint the exact PID and block device."*
* **Expected Answer:** Run `iostat -xz 1 3` to identify the saturated block device (`%util` near 100%), `sudo iotop -oPa` to sort active disk-writing PIDs, and `pidstat -d 1 3` for per-process read/write throughput.

### 8. Zero-Downtime Logrotate Configuration
* **Prompt:** *"Create an `/etc/logrotate.d/app` rule that rotates `/var/log/app/*.log` daily, keeps 14 compressed archives, and uses `copytruncate` so open file handles do not break."*
* **Expected Answer:**
```text
/var/log/app/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

### 9. DNS Resolution Debugging (`dig` vs. `/etc/resolv.conf`)
* **Prompt:** *"A container fails to resolve `rds.internal.corp` while the host resolves it cleanly. Give the exact `dig` and `resolvectl` checks to isolate search-domain or `ndots` issues."*
* **Expected Answer:** Compare `cat /etc/resolv.conf` inside the container against the host, run `dig +trace rds.internal.corp`, and test explicit FQDN resolution with a trailing dot (`dig rds.internal.corp.`) to rule out excessive `ndots:5` search-domain amplification.

### 10. SSH Bastion Jump-Host Configuration (`~/.ssh/config`)
* **Prompt:** *"Write a clean `~/.ssh/config` snippet using `ProxyJump` so `ssh prod-app-01` connects transparently through `bastion.example.com` without agent forwarding risks."*
* **Expected Answer:**
```text
Host bastion
    HostName bastion.example.com
    User ec2-user
    IdentityFile ~/.ssh/prod_ed25519
    ForwardAgent no

Host prod-app-*
    User ec2-user
    ProxyJump bastion
    IdentityFile ~/.ssh/prod_ed25519
```

---

## Category 2: Docker & Container Optimization (Prompts 11–20)

### 11. Multi-Stage Node.js Dockerfile with Non-Root User
* **Prompt:** *"Write a production multi-stage Dockerfile for a Node.js 20 TypeScript service using `node:20-alpine`, `npm ci`, pruning devDependencies, and running as non-root user `node`."*
* **Expected Answer:**
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json tsconfig.json ./
RUN npm ci
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### 12. Diagnosing Container `Exit Code 137` (OOMKilled)
* **Prompt:** *"A Java Spring Boot container exits with code `137` under load despite running on a 16GB host. Explain why and provide the exact `JAVA_TOOL_OPTIONS` fix."*
* **Expected Answer:** Exit code `137` (`128 + 9`) indicates `SIGKILL` from the kernel OOM killer because the container exceeded its cgroup memory limit. Set `JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+UseG1GC"` so the JVM sizes its heap relative to container cgroup limits rather than host RAM.

### 13. Distroless Python FastAPI Container
* **Prompt:** *"Create a secure Dockerfile for a Python 3.12 FastAPI app using `gcr.io/distroless/python3-debian12` with zero shell or package manager in the final image."*
* **Expected Answer:**
```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --target=/app/deps -r requirements.txt
COPY app ./app

FROM gcr.io/distroless/python3-debian12
WORKDIR /app
ENV PYTHONPATH=/app/deps
COPY --from=builder /app/deps ./deps
COPY --from=builder /app/app ./app
USER nonroot
CMD ["-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 14. Docker Compose Healthcheck Ordering
* **Prompt:** *"Show a `docker-compose.yml` snippet where `api` waits until `postgres` passes `pg_isready` before starting."*
* **Expected Answer:**
```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
  api:
    image: myorg/api:1.0.0
    depends_on:
      postgres:
        condition: service_healthy
```

### 15. Shrinking Build Context with `.dockerignore`
* **Prompt:** *"Generate a comprehensive `.dockerignore` file for a full-stack Git repository containing Terraform, Node.js, Python, and local secrets."*
* **Expected Answer:**
```text
.git
.github
.terraform
*.tfstate*
node_modules
__pycache__
.venv
.env*
*.pem
*.key
dist
coverage
```

### 16. Docker BuildKit Secret Mounts (No Layer Leakage)
* **Prompt:** *"How do I pass a private npm registry token during `docker build` without leaving it in image layers or `docker history`?"*
* **Expected Answer:** Use BuildKit secret mounts (`RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci`) and build via `docker build --secret id=npmrc,src=$HOME/.npmrc .`.

### 17. Multi-Architecture Build (`amd64` + `arm64`) with Buildx
* **Prompt:** *"Provide the exact `docker buildx` command to build and push a multi-arch image for AWS Graviton (`arm64`) and x86 (`amd64`) to Amazon ECR."*
* **Expected Answer:**
```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t 123456789012.dkr.ecr.eu-central-1.amazonaws.com/backend:1.2.0 \
  --push .
```

### 18. Identifying Bloated Image Layers with `dive`
* **Prompt:** *"A container image grew from 140MB to 920MB after a refactor. Give the CLI workflow using `docker history` and `dive` to locate the offending layer."*
* **Expected Answer:** Run `docker history --no-trunc myimage:latest` to inspect layer sizes, then run `CI=true dive myimage:latest` to pinpoint wasted space, duplicate files, and oversized `RUN` layers.

### 19. Read-Only Root Filesystem Hardening
* **Prompt:** *"Run an Nginx container with `--read-only` root filesystem while still allowing `/var/cache/nginx` and `/var/run` writes in memory."*
* **Expected Answer:**
```bash
docker run -d --name secure-nginx \
  --read-only \
  --tmpfs /var/cache/nginx:rw,noexec,nosuid,size=64m \
  --tmpfs /var/run:rw,noexec,nosuid,size=16m \
  -p 8080:80 nginx:1.27-alpine
```

### 20. Pruning Unused Docker Resources Safely in CI
* **Prompt:** *"Write a cleanup command for self-hosted CI runners that removes stopped containers, dangling images, and build cache older than 48 hours without deleting active volumes."*
* **Expected Answer:**
```bash
docker system prune -af --filter "until=48h" && docker builder prune -af --filter "until=48h"
```

---

## Category 3: Kubernetes & Amazon EKS (Prompts 21–35)

### 21. Troubleshooting `CrashLoopBackOff`
* **Prompt:** *"A pod `payments-api-7d9f` is in `CrashLoopBackOff`. Give the exact 4 `kubectl` commands to inspect previous container logs, events, probes, and resource limits."*
* **Expected Answer:**
```bash
kubectl describe pod payments-api-7d9f -n prod
kubectl logs payments-api-7d9f -n prod --previous
kubectl get events -n prod --sort-by='.lastTimestamp' | tail -n 20
kubectl get pod payments-api-7d9f -n prod -o yaml | grep -A 15 -E "livenessProbe|readinessProbe|resources"
```

### 22. Fixing `503 Service Unavailable` Between Ingress, Service, and Pod
* **Prompt:** *"External traffic to `app.example.com/api` returns `503 Service Temporarily Unavailable` from NGINX Ingress. Explain the exact check on `EndpointSlice` and readiness probes."*
* **Expected Answer:** Run `kubectl get endpointslices -l kubernetes.io/service-name=backend-service`. If the endpoints list is empty, either the Service `selector` labels do not match the Pod `metadata.labels`, or the Pods are failing their `readinessProbe` (`kubectl describe pod <pod>`).

### 23. Pod Disruption Budget (PDB) for Zero-Downtime EKS Upgrades
* **Prompt:** *"Write a `PodDisruptionBudget` YAML ensuring at least 2 replicas of `app: checkout-api` remain available during EKS managed node group drains."*
* **Expected Answer:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout-api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: checkout-api
```

### 24. Hardened Pod `securityContext` (Restricted PSS)
* **Prompt:** *"Provide a Kubernetes `securityContext` snippet compliant with the `Restricted` Pod Security Standard (non-root, read-only rootfs, drop all capabilities, seccompRuntimeDefault)."*
* **Expected Answer:**
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

### 25. Default-Deny Multi-Tenant `NetworkPolicy`
* **Prompt:** *"Write a Kubernetes `NetworkPolicy` in namespace `tenant-alpha` that blocks all cross-namespace ingress except from `ingress-nginx` and allows DNS egress to `kube-system`."*
* **Expected Answer:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tenant-isolation
  namespace: tenant-alpha
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - podSelector: {}
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
  egress:
    - to:
        - podSelector: {}
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
```

### 26. HorizontalPodAutoscaler (HPA) v2 with Memory & CPU
* **Prompt:** *"Create an `autoscaling/v2` HPA manifest scaling `order-worker` between 2 and 15 replicas at 70% CPU utilization with a 180-second scale-down stabilization window."*
* **Expected Answer:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-worker-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-worker
  minReplicas: 2
  maxReplicas: 15
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 180
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### 27. Karpenter `NodePool` for Spot & On-Demand Consolidation
* **Prompt:** *"Write a Karpenter `v1` `NodePool` manifest supporting `amd64` and `arm64`, preferring Spot with On-Demand fallback, and consolidating underutilized nodes after 60 seconds."*
* **Expected Answer:**
```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general-compute
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64", "arm64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 60s
```

### 28. Debugging `ImagePullBackOff` on Amazon ECR
* **Prompt:** *"Pods in EKS fail with `ImagePullBackOff: no basic auth credentials` when pulling from private ECR. List the 3 root causes and fixes."*
* **Expected Answer:** 1) The EKS Node IAM Role lacks `AmazonEC2ContainerRegistryPullOnly`. 2) Cross-account ECR repository policy does not grant `ecr:BatchGetImage` and `ecr:GetDownloadUrlForLayer` to the cluster account. 3) The image tag referenced in the Deployment does not exist in ECR.

### 29. Ephemeral Debug Container (`kubectl debug`)
* **Prompt:** *"How do I inspect network sockets and DNS inside a running distroless pod `api-pod` that has no shell or `curl` installed?"*
* **Expected Answer:**
```bash
kubectl debug -it api-pod --image=nicolaka/netshoot --target=api-container -- bash
```

### 30. Ingress TLS Termination with `cert-manager`
* **Prompt:** *"Add the required annotations and `tls` block to a Kubernetes `Ingress` to automatically provision a Let's Encrypt certificate via `ClusterIssuer` `letsencrypt-prod`."*
* **Expected Answer:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts: ["app.example.com"]
      secretName: app-example-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
```

### 31. `ResourceQuota` and `LimitRange` per Tenant Namespace
* **Prompt:** *"Write a `LimitRange` setting default container requests (`250m` CPU, `256Mi` RAM) and limits (`1` CPU, `1Gi` RAM) in namespace `team-billing`."*
* **Expected Answer:**
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: team-billing
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 250m
        memory: 256Mi
      default:
        cpu: "1"
        memory: 1Gi
```

### 32. Graceful Shutdown (`preStop` Hook) to Prevent `502` Errors
* **Prompt:** *"Why do pods briefly return `502 Bad Gateway` during rolling updates, and how does a `preStop: sleep 10` hook solve it?"*
* **Expected Answer:** Kubernetes removes pod endpoints from `EndpointSlices` asynchronously while simultaneously sending `SIGTERM` to the container. Adding `lifecycle.preStop.exec.command: ["sleep", "10"]` keeps the container accepting in-flight requests until `kube-proxy` and the Ingress Controller finish updating routing rules.

### 33. External Secrets Operator (`ExternalSecret`) from AWS Secrets Manager
* **Prompt:** *"Write an `ExternalSecret` manifest syncing `prod/db/credentials` from AWS Secrets Manager into a Kubernetes Secret `db-secret` every 1 hour."*
* **Expected Answer:**
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-external-secret
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-secret
  dataFrom:
    - extract:
        key: prod/db/credentials
```

### 34. Helm Chart Values Override & Dry-Run Diff
* **Prompt:** *"Show the commands to render templates locally and preview live cluster changes with `helm diff` before upgrading `payments`."*
* **Expected Answer:**
```bash
helm template payments ./charts/payments -f values-prod.yaml
helm diff upgrade payments ./charts/payments -n prod -f values-prod.yaml
```

### 35. Topology Spread Constraints Across Availability Zones
* **Prompt:** *"Ensure pods of `app: gateway` are evenly distributed across `topology.kubernetes.io/zone` with `maxSkew: 1`."*
* **Expected Answer:**
```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: gateway
```

---

## Category 4: Terraform & CloudFormation (Prompts 36–47)

### 36. Remote S3 Backend with Native S3 Lockfile (Terraform 1.10+)
* **Prompt:** *"Write a Terraform `backend "s3"` configuration using encrypted S3 state and native `use_lockfile = true` without requiring a separate DynamoDB lock table."*
* **Expected Answer:**
```hcl
terraform {
  backend "s3" {
    bucket       = "myorg-terraform-state-prod"
    key          = "network/vpc/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

### 37. Resolving Stuck Terraform State Locks Safely
* **Prompt:** *"A CI job crashed and left a Terraform state lock behind. Give the safe procedure before running `terraform force-unlock`."*
* **Expected Answer:** First confirm in your CI system that no active `terraform apply` or `plan` process is still running against that workspace, verify the Lock ID from the error message, and only then run `terraform force-unlock <LOCK_ID>`.

### 38. Refactoring Resource Addresses Without Destruction (`moved` Block)
* **Prompt:** *"I renamed `aws_s3_bucket.logs` to `aws_s3_bucket.audit_logs`. Write the declarative `moved` block so Terraform updates state in-place without recreating the bucket."*
* **Expected Answer:**
```hcl
moved {
  from = aws_s3_bucket.logs
  to   = aws_s3_bucket.audit_logs
}
```

### 39. Automated Terraform Drift Detection in CI
* **Prompt:** *"Explain the exact exit codes of `terraform plan -detailed-exitcode` and how to use them in CI to alert on infrastructure drift."*
* **Expected Answer:** Exit code `0` = no diff (clean), `1` = Terraform error, `2` = drift/changes detected. Capture `$?` in CI and trigger a Slack/PagerDuty alert or GitHub Issue whenever the exit code equals `2`.

### 40. Testing Terraform Modules Locally Against MiniStack
* **Prompt:** *"Write a Terraform `provider "aws"` override block pointing S3, SQS, RDS, and IAM endpoints to MiniStack on `http://localhost:4566`."*
* **Expected Answer:**
```hcl
provider "aws" {
  region                      = "eu-central-1"
  access_key                  = "123456789012"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true
  s3_use_path_style           = true

  endpoints {
    s3  = "http://localhost:4566"
    sqs = "http://localhost:4566"
    rds = "http://localhost:4566"
    iam = "http://localhost:4566"
  }
}
```

### 41. Input Variable Validation Rules in Terraform
* **Prompt:** *"Add a `validation` block to `variable "environment"` allowing only `dev`, `staging`, or `prod`."*
* **Expected Answer:**
```hcl
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be one of: dev, staging, prod."
  }
}
```

### 42. CloudFormation `DependsOn` & `CreationPolicy` for ASG/EC2
* **Prompt:** *"Show a CloudFormation snippet ensuring an EC2 instance signals readiness via `cfn-signal` before stack creation proceeds."*
* **Expected Answer:**
```yaml
WebServerInstance:
  Type: AWS::EC2::Instance
  CreationPolicy:
    ResourceSignal:
      Count: 1
      Timeout: PT10M
  Properties:
    ImageId: !Ref LatestAmiId
    InstanceType: t3.micro
```

### 43. CloudFormation Stack Rollback Troubleshooting (`UPDATE_ROLLBACK_FAILED`)
* **Prompt:** *"A CloudFormation stack is stuck in `UPDATE_ROLLBACK_FAILED` because a manually deleted resource failed during rollback. Give the exact AWS CLI command to recover it."*
* **Expected Answer:**
```bash
aws cloudformation continue-update-rollback \
  --stack-name three-tier-prod \
  --resources-to-skip LogicalResourceIdToSkip
```

### 44. Terraform `lifecycle` Rules (`create_before_destroy` & `prevent_destroy`)
* **Prompt:** *"Write a Terraform `lifecycle` block for a production RDS instance that prevents accidental deletion and ignores external `engine_version` minor patch updates."*
* **Expected Answer:**
```hcl
lifecycle {
  prevent_destroy = true
  ignore_changes  = [engine_version]
}
```

### 45. Importing Existing AWS Resources Declaratively (`import` Block)
* **Prompt:** *"Write a Terraform 1.5+ `import` block to bring an existing VPC `vpc-0abc1234` under `aws_vpc.main` management."*
* **Expected Answer:**
```hcl
import {
  to = aws_vpc.main
  id = "vpc-0abc1234"
}
```

### 46. CloudFormation Cross-Stack Exports (`Fn::ImportValue`)
* **Prompt:** *"Show how a Network stack exports `PrivateSubnet1ID` and an Application stack imports it in CloudFormation YAML."*
* **Expected Answer:**
```yaml
# Network Stack Outputs:
Outputs:
  PrivateSubnet1ID:
    Value: !Ref PrivateSubnet1
    Export:
      Name: !Sub "${AWS::StackName}-PrivateSubnet1"

# App Stack Reference:
SubnetId: !ImportValue network-stack-PrivateSubnet1
```

### 47. Enforcing Policy-as-Code on Terraform Plans with Checkov / OPA
* **Prompt:** *"Give the CLI commands to generate a JSON Terraform plan and scan it with Checkov for unencrypted S3 buckets or open `0.0.0.0/0` SSH security groups."*
* **Expected Answer:**
```bash
terraform plan -out=tfplan.binary
terraform show -json tfplan.binary > tfplan.json
checkov -f tfplan.json --framework terraform_plan
```

---

## Category 5: AWS Architecture & Troubleshooting (Prompts 48–60)

### 48. Debugging Private EC2 Instances Without Outbound Internet Access
* **Prompt:** *"Private EC2 instances in `10.0.10.0/24` cannot run `yum update` or pull Docker images. List the 4 VPC networking components that must align for outbound internet via NAT Gateway."*
* **Expected Answer:** 1) The NAT Gateway must reside in a **public subnet** (whose route table points `0.0.0.0/0` to an **Internet Gateway**). 2) The private subnet's route table must route `0.0.0.0/0` to the `nat-xxxx` ID. 3) NACLs must allow both outbound ephemeral ports and inbound return traffic (`1024-65535`). 4) Security Groups must allow outbound HTTPS (`443`).

### 49. High Availability vs. Auto Scaling Architectural Design
* **Prompt:** *"Design a Multi-AZ AWS web tier using ALB, Auto Scaling Group, and CloudWatch that survives an AZ outage and scales between 2 and 8 instances at 60% CPU."*
* **Expected Answer:** Deploy the ALB across at least two public subnets in different AZs, place the ASG in two private subnets across those same AZs with `min_size = 2`, `health_check_type = "ELB"`, `health_check_grace_period = 120`, and attach a `TargetTrackingScaling` policy targeting `ASGAverageCPUUtilization = 60.0`.

### 50. Replacing SSH Bastions with AWS Systems Manager (SSM) Session Manager
* **Prompt:** *"What IAM managed policy and VPC endpoints are required to connect to private EC2 instances via SSM Session Manager with zero inbound SSH ports?"*
* **Expected Answer:** Attach `AmazonSSMManagedInstanceCore` to the EC2 instance profile and create Interface VPC Endpoints (`com.amazonaws.<region>.ssm`, `ssmmessages`, and `ec2messages`) if the subnet has no NAT Gateway.

### 51. Amazon ECS Fargate Task Definition with Secrets Manager
* **Prompt:** *"Write an ECS Fargate container definition snippet injecting `DB_PASSWORD` securely from AWS Secrets Manager at runtime."*
* **Expected Answer:**
```json
{
  "name": "backend-api",
  "image": "123456789012.dkr.ecr.eu-central-1.amazonaws.com/api:1.4.0",
  "essential": true,
  "portMappings": [{ "containerPort": 8080, "protocol": "tcp" }],
  "secrets": [
    {
      "name": "DB_PASSWORD",
      "valueFrom": "arn:aws:secretsmanager:eu-central-1:123456789012:secret:prod/db-AbCdEf:password::"
    }
  ]
}
```

### 52. S3 Gateway Endpoint to Eliminate NAT Gateway Data Costs
* **Prompt:** *"Why should every private VPC subnet pulling container images from ECR or backups from S3 configure an S3 Gateway VPC Endpoint?"*
* **Expected Answer:** ECR image layers are stored in Amazon S3. Routing S3 traffic through a free **S3 Gateway Endpoint** bypasses the NAT Gateway completely, eliminating `$0.045/GB` NAT data-processing charges and improving throughput.

### 53. RDS Multi-AZ Failover vs. Read Replicas
* **Prompt:** *"Compare Amazon RDS Multi-AZ standby instances vs. Read Replicas in terms of replication type, DNS failover, and read traffic scaling."*
* **Expected Answer:** **Multi-AZ** uses synchronous physical replication for high availability and automatic CNAME failover (~60s) without serving read queries. **Read Replicas** use asynchronous replication to offload read-heavy workloads and can be promoted manually to standalone primaries.

### 54. Least-Privilege S3 Bucket Policy Enforcing TLS & Encryption
* **Prompt:** *"Write an S3 bucket policy that denies any request not using HTTPS (`aws:SecureTransport = false`)."*
* **Expected Answer:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::my-prod-bucket", "arn:aws:s3:::my-prod-bucket/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

### 55. Debugging `AccessDenied` with AWS IAM Policy Simulator & CloudTrail
* **Prompt:** *"An ECS task role gets `AccessDenied` calling `kms:Decrypt`. List the 3 policy layers that can block KMS access even when the IAM role allows it."*
* **Expected Answer:** 1) The **KMS Key Policy** itself must grant decrypt permissions to the account/role. 2) **AWS Organizations SCPs** may restrict KMS actions or regions. 3) **VPC Endpoint Policies** on KMS interface endpoints may omit the role ARN.

### 56. Zero-Downtime ECS Blue/Green Deployment with CodeDeploy
* **Prompt:** *"Explain how AWS CodeDeploy shifts traffic during an ECS Blue/Green deployment using two ALB Target Groups and a Test Listener."*
* **Expected Answer:** CodeDeploy provisions the Green task set behind a secondary Target Group, routes synthetic verification traffic via the ALB Test Listener (e.g., port `8443`), switches the production listener (`443`) to Green upon validation, and keeps Blue alive during a configurable bake time for instant rollback.

### 57. CloudWatch Logs Insights Query for HTTP 5xx Spikes
* **Prompt:** *"Write a CloudWatch Logs Insights query to group HTTP 5xx errors by request path and status code over the last 15 minutes."*
* **Expected Answer:**
```text
fields @timestamp, status, path, message
| filter status >= 500
| stats count(*) as error_count by status, path
| sort error_count desc
| limit 20
```

### 58. IMDSv2 Enforcement on EC2 Instances
* **Prompt:** *"Why is enforcing `http_tokens = "required"` (IMDSv2) critical on EC2 nodes running containers or AI agents?"*
* **Expected Answer:** IMDSv2 requires session-oriented `PUT` requests with a TTL header, preventing SSRF vulnerabilities or sandboxed containers from stealing temporary IAM credentials via simple `GET http://169.254.169.254/latest/meta-data/` calls.

### 59. AWS Budgets & Anomaly Detection Alerting
* **Prompt:** *"Provide an AWS CLI command to inspect current month-to-date unblended costs grouped by AWS service via Cost Explorer."*
* **Expected Answer:**
```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-12-01,End=2026-12-15 \
  --granularity MONTHLY \
  --metrics "UnblendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE
```

### 60. Designing Multi-Region Disaster Recovery (RPO/RTO Tiers)
* **Prompt:** *"Summarize the 4 AWS Disaster Recovery strategies from lowest cost to lowest RTO/RPO."*
* **Expected Answer:** 1) **Backup & Restore** (hours RTO/RPO, lowest cost), 2) **Pilot Light** (core DB replicated, compute scaled on failover), 3) **Warm Standby** (scaled-down full stack running continuously), 4) **Multi-Site Active/Active** (near-zero RTO/RPO, highest cost).

---

## Category 6: Ansible & Microsoft Azure (Prompts 61–68)

### 61. Idempotent Ansible Role for Nginx & SSL Hardening
* **Prompt:** *"Write an idempotent Ansible task block that installs `nginx`, deploys `nginx.conf.j2` with mode `0644`, validates syntax via `nginx -t`, and notifies a reload handler."*
* **Expected Answer:**
```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true

- name: Deploy Nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/sites-available/app.conf
    mode: "0644"
    validate: "nginx -t -c %s"
  notify: Reload Nginx
```

### 62. Ansible Dynamic Inventory on AWS (`amazon.aws.aws_ec2`)
* **Prompt:** *"Create an `aws_ec2.yml` dynamic inventory config that groups EC2 instances by `Environment` and `Role` tags using private IP addresses."*
* **Expected Answer:**
```yaml
plugin: amazon.aws.aws_ec2
regions:
  - eu-central-1
filters:
  instance-state-name: running
keyed_groups:
  - key: tags.Environment
    prefix: env
  - key: tags.Role
    prefix: role
compose:
  ansible_host: private_ip_address
```

### 63. Encrypting Secrets with `ansible-vault`
* **Prompt:** *"Give the commands to encrypt `group_vars/prod/vault.yml` and run `ansible-playbook` using a CI vault password file."*
* **Expected Answer:**
```bash
ansible-vault encrypt group_vars/prod/vault.yml
ansible-playbook -i inventory/prod site.yml --vault-password-file ~/.vault_pass.txt
```

### 64. Azure DevOps Multi-Stage YAML Pipeline (Build → Test → Deploy VM)
* **Prompt:** *"Write an Azure DevOps YAML pipeline stage that builds a Node.js artifact and deploys it to an Azure Linux VM environment (`prod-vm-env`) using SSH/deployment jobs."*
* **Expected Answer:**
```yaml
stages:
  - stage: DeployProd
    dependsOn: BuildAndTest
    jobs:
      - deployment: DeployLinuxVM
        environment:
          name: prod-vm-env
          resourceType: VirtualMachine
        strategy:
          runOnce:
            deploy:
              steps:
                - script: |
                    sudo systemctl stop nextops-app
                    cp -r $(Pipeline.Workspace)/drop/* /opt/nextops/
                    sudo systemctl start nextops-app
                  displayName: "Restart NextOps Service"
```

### 65. Azure Managed Identity vs. Service Principal Secrets
* **Prompt:** *"Why should Azure Linux VMs and AKS workloads use User-Assigned Managed Identities instead of Service Principal client secrets?"*
* **Expected Answer:** Managed Identities eliminate secret rotation outages and credential leaks in source control by automatically issuing short-lived Entra ID tokens directly to the Azure resource metadata endpoint.

### 66. Troubleshooting Ansible SSH Unreachable Errors
* **Prompt:** *"An Ansible playbook fails with `Failed to connect to the host via ssh: Permission denied (publickey)`. Provide the exact `-vvv` diagnostic command and common fixes."*
* **Expected Answer:** Run `ansible all -i inventory.ini -m ping -vvv` to inspect which key file and remote user SSH attempted; verify `ansible_user`, file permissions (`chmod 600 key.pem`), and `host_key_checking = False` for ephemeral cloud VMs.

### 67. Azure Network Security Group (NSG) Rule Ordering
* **Prompt:** *"How do priority numbers work in Azure NSGs, and why should custom rules leave gaps (100, 110, 120)?"*
* **Expected Answer:** Azure evaluates NSG rules from lowest priority number (`100`) to highest (`4096`) and stops on the first match. Leaving increments of 10 allows inserting emergency deny/allow rules later without renumbering the entire rule set.

### 68. Rolling Zero-Downtime Updates in Ansible (`serial`)
* **Prompt:** *"Configure an Ansible playbook targeting `webservers` to update 25% of hosts at a time and abort immediately if more than 10% fail."*
* **Expected Answer:**
```yaml
- hosts: webservers
  serial: "25%"
  max_fail_percentage: 10
  roles:
    - app_deploy
```

---

## Category 7: CI/CD & GitOps (GitHub Actions, Jenkins, Argo CD) (Prompts 69–80)

### 69. Zero-Secret AWS Authentication in GitHub Actions via OIDC
* **Prompt:** *"Write a GitHub Actions job snippet configuring `id-token: write` and `aws-actions/configure-aws-credentials@v4` to assume an IAM role without long-lived AWS access keys."*
* **Expected Answer:**
```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v4
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy
      aws-region: eu-central-1
```

### 70. Debugging Silent CI Failures (`set -euo pipefail` & Exit Codes)
* **Prompt:** *"A multi-line GitHub Actions `run:` block failed on line 2, yet the job continued and failed mysteriously 5 steps later. Explain why and fix it."*
* **Expected Answer:** Without `set -euo pipefail`, a failing command in the middle of a shell block does not abort the script unless it is the final line. Add `shell: bash` and `set -euo pipefail` at the top of the `run:` step.

### 71. Immutable Image Promotion Across Dev → Staging → Prod
* **Prompt:** *"Explain the anti-pattern of rebuilding Docker images per environment, and provide the immutable SHA-tagging pattern instead."*
* **Expected Answer:** Rebuilding images per environment introduces dependency drift between tested and production artifacts. Build once with an immutable Git SHA tag (`app:sha-9f8e7d`), scan it, and promote that exact digest (`@sha256:...`) across Dev, Staging, and Production manifests.

### 72. GitHub Actions Concurrency Control to Cancel Stale PR Runs
* **Prompt:** *"Write a `concurrency` block in GitHub Actions that cancels superseded workflow runs on pull requests while never cancelling `main` branch deployments."*
* **Expected Answer:**
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
```

### 73. Argo CD `Application` with Automated Self-Heal & Prune
* **Prompt:** *"Write an Argo CD `Application` manifest syncing `charts/api` from Git to namespace `prod` with automated drift healing and pruning."*
* **Expected Answer:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: prod-api
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/gitops-manifests.git
    targetRevision: main
    path: apps/prod/api
  destination:
    server: https://kubernetes.default.svc
    namespace: prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### 74. Argo CD `ApplicationSet` for Multi-Tenant SaaS Onboarding
* **Prompt:** *"Show an Argo CD `ApplicationSet` using a Git file generator (`tenants/*.yaml`) to automatically provision isolated namespaces per SaaS tenant."*
* **Expected Answer:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: tenant-onboarding
  namespace: argocd
spec:
  generators:
    - git:
        repoURL: https://github.com/myorg/saas-platform.git
        revision: main
        files:
          - path: "tenants/*.yaml"
  template:
    metadata:
      name: "tenant-{{tenant.id}}"
    spec:
      project: tenants
      source:
        repoURL: https://github.com/myorg/saas-platform.git
        targetRevision: main
        path: charts/tenant-base
      destination:
        server: https://kubernetes.default.svc
        namespace: "tenant-{{tenant.id}}"
```

### 75. Declarative Jenkinsfile Pipeline with SonarQube Quality Gate
* **Prompt:** *"Write a declarative `Jenkinsfile` stage that runs SonarQube analysis and pauses the pipeline until the Quality Gate passes via `waitForQualityGate`."*
* **Expected Answer:**
```groovy
stage('SonarQube Quality Gate') {
    steps {
        withSonarQubeEnv('SonarQube-Prod') {
            sh 'mvn sonar:sonar'
        }
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
```

### 76. Reproducing GitHub Actions Locally with `act`
* **Prompt:** *"Provide the `act` command to test a `pull_request` job named `build-and-scan` locally on an Apple Silicon Mac without `arm64` image issues."*
* **Expected Answer:**
```bash
act pull_request -j build-and-scan --container-architecture linux/amd64
```

### 77. Validating Pipeline YAML Before Pushing (`actionlint`)
* **Prompt:** *"How do you catch invalid GitHub Actions expressions, missing step IDs, and shellcheck errors before committing?"*
* **Expected Answer:** Run `actionlint` in a pre-commit hook or local terminal; it statically validates workflow schema, expression types, runner labels, and embedded shell scripts via `shellcheck`.

### 78. Flux CD Kustomization Health Check & Dependency Ordering
* **Prompt:** *"Show how Flux CD ensures `apps` only reconciles after `infrastructure-controllers` is healthy."*
* **Expected Answer:**
```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps
  namespace: flux-system
spec:
  dependsOn:
    - name: infrastructure-controllers
  interval: 5m
  path: ./apps/prod
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system
```

### 79. Caching Dependencies Safely in GitHub Actions
* **Prompt:** *"Write an `actions/setup-node@v4` step that caches `npm` dependencies tied strictly to `package-lock.json`."*
* **Expected Answer:**
```yaml
- uses: actions/setup-node@v4
  with:
    node-version: "20"
    cache: "npm"
    cache-dependency-path: "**/package-lock.json"
```

### 80. Argo CD Sync Waves for Database Migrations
* **Prompt:** *"How do you run a Kubernetes database migration `Job` before deploying new API pods in Argo CD?"*
* **Expected Answer:** Annotate the migration `Job` with `argocd.argoproj.io/sync-wave: "-1"` and `argocd.argoproj.io/hook: PreSync` so Argo CD runs and verifies the migration before syncing wave `0` Deployments.

---

## Category 8: DevSecOps, Scanning & Supply Chain Security (Prompts 81–88)

### 81. Blocking Critical CVEs in CI with Trivy
* **Prompt:** *"Give the exact `trivy image` command that fails a CI pipeline (`exit-code 1`) if any `CRITICAL` or `HIGH` vulnerability with an available fix exists."*
* **Expected Answer:**
```bash
trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 myorg/backend:1.4.0
```

### 82. Generating a CycloneDX SBOM in CI
* **Prompt:** *"Write a Trivy command to generate a CycloneDX JSON Software Bill of Materials (`sbom.cdx.json`) for a container image."*
* **Expected Answer:**
```bash
trivy image --format cyclonedx --output sbom.cdx.json myorg/backend:1.4.0
```

### 83. Keyless Image Signing with Sigstore `cosign`
* **Prompt:** *"Show how to sign a container image digest in CI using Sigstore `cosign` keyless OIDC signing."*
* **Expected Answer:**
```bash
cosign sign --yes 123456789012.dkr.ecr.eu-central-1.amazonaws.com/backend@sha256:abcdef123456...
```

### 84. Pre-Commit Secret Scanning with `gitleaks`
* **Prompt:** *"Provide the `gitleaks` command to scan staged Git changes before a commit is created."*
* **Expected Answer:**
```bash
gitleaks protect --staged --verbose
```

### 85. OWASP ZAP Baseline DAST Scan Against Staging
* **Prompt:** *"Run an automated OWASP ZAP baseline security scan against `https://staging.example.com` inside Docker without failing on informational warnings."*
* **Expected Answer:**
```bash
docker run --rm -t ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t https://staging.example.com -I
```

### 86. Pinning GitHub Actions to Full Commit SHAs
* **Prompt:** *"Why is `uses: actions/checkout@v4` vulnerable to supply-chain tag hijacking, and how should it be pinned?"*
* **Expected Answer:** Mutable version tags (`@v4`) can be force-pushed if an upstream maintainer account is compromised. Pin actions to their immutable 40-character commit SHA with a version comment: `uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2`.

### 87. Scanning Kubernetes Manifests for Misconfigurations (`kube-score` / `trivy config`)
* **Prompt:** *"Give the command to scan `./k8s/` manifests for missing resource limits, privileged containers, and `latest` image tags."*
* **Expected Answer:**
```bash
trivy config --severity HIGH,CRITICAL --exit-code 1 ./k8s/
```

### 88. Rotating Compromised Secrets Incident Checklist
* **Prompt:** *"An AWS IAM key was accidentally pushed to a public GitHub repo. List the exact 4-step emergency containment sequence."*
* **Expected Answer:** 1) Immediately deactivate/delete the IAM Access Key in AWS IAM. 2) Audit AWS CloudTrail (`LookupEvents`) for unauthorized API calls using that Access Key ID. 3) Rotate any downstream database/API credentials exposed alongside it. 4) Rewrite Git history (`git filter-repo`) and invalidate GitHub caches.

---

## Category 9: API Architecture, Gateways & Observability (Prompts 89–94)

### 89. Choosing Between REST, GraphQL, gRPC, and SOAP
* **Prompt:** *"Give a concise architectural decision matrix for choosing between REST, GraphQL, gRPC, and SOAP in a microservices platform."*
* **Expected Answer:** Use **REST** for public cacheable resource APIs; **GraphQL** for mobile/frontend aggregation to prevent over-fetching; **gRPC** (HTTP/2 + Protobuf) for low-latency internal service-to-service communication; **SOAP** only when integrating legacy banking/enterprise XML contracts.

### 90. Idempotency Keys for Safe Payment `POST` Retries
* **Prompt:** *"Explain why `POST /v1/payments` is not naturally idempotent and how an `Idempotency-Key` header prevents duplicate charges."*
* **Expected Answer:** Network timeouts can cause clients to retry a `POST` request that already succeeded on the server. Storing the `Idempotency-Key` in Redis with the serialized response ensures retries return the original result without re-executing the charge.

### 91. OpenTelemetry Collector Configuration for Traces & Metrics
* **Prompt:** *"Write a minimal `otel-collector-config.yaml` receiving OTLP over gRPC/HTTP and exporting traces to Tempo and metrics to Prometheus."*
* **Expected Answer:**
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

exporters:
  otlp/tempo:
    endpoint: tempo.observability.svc:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:8889

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      exporters: [prometheus]
```

### 92. PromQL Alert for High Error Burn Rate (SLO Monitoring)
* **Prompt:** *"Write a PromQL expression calculating the 5-minute HTTP 5xx error ratio for service `checkout-api`."*
* **Expected Answer:**
```promql
sum(rate(http_requests_total{service="checkout-api",status=~"5.."}[5m]))
/
sum(rate(http_requests_total{service="checkout-api"}[5m]))
```

### 93. API Gateway Rate Limiting & Burst Protection
* **Prompt:** *"Explain the Token Bucket algorithm used by AWS API Gateway to enforce `rateLimit = 100 req/s` and `burstLimit = 200`."*
* **Expected Answer:** The bucket holds up to `200` tokens (allowing sudden spikes of 200 concurrent requests) and refills steadily at `100` tokens per second; excess requests receive `429 Too Many Requests` until tokens replenish.

### 94. Structured JSON Logging Standard for Microservices
* **Prompt:** *"Define a mandatory JSON log schema for production microservices so logs correlate seamlessly across API Gateway, Kubernetes, and OpenTelemetry."*
* **Expected Answer:** Include `timestamp` (ISO-8601 UTC), `level`, `service`, `env`, `trace_id`, `span_id`, `request_id`, `http_method`, `path`, `status_code`, `latency_ms`, and `message`.

---

## Category 10: AI Agents, MCP & Prompts-as-Code (Prompts 95–100)

### 95. Scoped Read-Only MCP Tool with Input Guardrails
* **Prompt:** *"Write a Python `FastMCP` tool `inspect_dns_record(domain: str)` that validates domain syntax via regex, blocks internal `.local` lookups, and returns A/AAAA records safely without shell execution."*
* **Expected Answer:**
```python
import re
import socket
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("network-diagnostics")
DOMAIN_RE = re.compile(r"^(?!-)[A-Za-z0-9-]{1,63}(?<!-)(\.[A-Za-z]{2,})+$")

@mcp.tool()
def inspect_dns_record(domain: str) -> dict:
    if not DOMAIN_RE.match(domain) or domain.endswith(".local"):
        raise ValueError("Invalid or restricted domain.")
    ips = sorted({info[4][0] for info in socket.getaddrinfo(domain, None)})
    return {"domain": domain, "resolved_ips": ips}
```

### 96. Preventing Runaway Agent Loops in Production
* **Prompt:** *"List the 4 mandatory runtime guardrails for an autonomous incident-triage AI agent connected to Kubernetes and AWS APIs."*
* **Expected Answer:** 1) Read-only RBAC/IAM permissions by default, 2) Human-in-the-loop approval gates before any state-mutating action, 3) Hard `max_steps` and token-budget caps per workflow, and 4) Structured audit logging of every MCP tool invocation.

### 97. Converting a Flaky DevOps Prompt into a Deterministic Prompt
* **Prompt:** *"Rewrite the flaky prompt `'Fix my broken Kubernetes deployment'` into a reliable, constraint-driven SRE prompt."*
* **Expected Answer:** *"Act as a Senior Kubernetes SRE. Analyze the attached Deployment YAML (`k8s/api.yaml`) and `kubectl describe pod` output below. Identify why pods fail readiness probes, preserve all existing resource limits and labels, and output only a valid unified diff (`diff -u`)."*

### 98. Sandboxing Code-Executing AI Agents on EKS
* **Prompt:** *"Why are standard Linux containers insufficient when an AI agent executes untrusted LLM-generated Python or shell code, and which runtimes solve this?"*
* **Expected Answer:** Standard containers share the host Linux kernel; a kernel exploit allows container escape across tenants. Isolate untrusted agent execution using microVM or user-space kernel sandboxes such as **Kata Containers**, **gVisor**, or **AWS Firecracker** paired with strict egress `NetworkPolicies`.

### 99. Versioning & Evaluating Prompts Like Code in Git
* **Prompt:** *"Design a Git repository structure and CI test workflow for treating DevOps system prompts as versioned, tested code."*
* **Expected Answer:** Store prompts as versioned Markdown/YAML templates under `prompts/<domain>/<name>.v1.yaml` with metadata (`model`, `temperature: 0`, `output_schema`), pair each prompt with golden log/YAML fixtures under `tests/fixtures/`, and run automated schema and regression assertions on every Pull Request.

### 100. Post-Incident Root Cause Analysis (RCA) Generator Prompt
* **Prompt:** *"Act as an Incident Commander. Using the timeline, metrics, and mitigation logs below, generate a blameless Post-Incident Review containing: Executive Summary, Root Cause, Timeline (UTC), What Went Well, Where We Got Lucky, and Concrete Action Items with owners."*
* **Expected Answer:** Produces a structured, blameless SRE postmortem separating proximate triggers from systemic architectural gaps, with measurable prevention tasks (e.g., adding readiness probes, alert thresholds, or CI policy checks) rather than blaming individual engineers.

> **Related Posts:** *How to Debug CI/CD Pipelines: A Practical Handbook*, *Architektur-Blueprint: AI-Ready Multi-Tenant SaaS-Plattformen auf Amazon EKS*, *Building an Agentic Home Network Security System with MCP & Cloud Deployment*, and *MiniStack: Leichtgewichtiger Open-Source-AWS-Emulator*.
{: .prompt-tip }{% endraw %}
