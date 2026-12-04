---
title: "DevOps Master CheatSheet: All Commands & Patterns at a Glance"
date: 2026-12-03 11:30:00 +0100
categories: [DevOps, Study Notes]
tags: [cheatsheet, devops, linux, git, docker, kubernetes, terraform, ansible, prometheus]
mermaid: true
---

> **TL;DR:** Your quick-reference guide for daily operations and technical interviews—combining all 10 parts of the DevOps series (Linux, Git, Docker, GitHub Actions, Kubernetes, Terraform, Ansible, and Prometheus/PromQL).

## End-to-End Overview: From Code to Production

```mermaid
flowchart LR
    CODE["1. Code & Git"] --> CI["2. CI Build & Test<br/>(GitHub Actions)"]
    CI --> REG["3. Container Registry<br/>(Docker Image)"]
    INFRA["4. Provisioning & Config<br/>(Terraform + Ansible)"] --> K8S["5. Orchestration<br/>(Kubernetes / EC2)"]
    REG --> K8S
    K8S --> OBS["6. Observability<br/>(Prometheus & Grafana)"]
```

## 1. Linux & Shell Scripting (Part 1)

### System Analysis & Resources

```bash
uname -a                        # Display kernel and system information
uptime                          # Show uptime and load averages (1, 5, 15 min)
df -h                           # Check disk space usage (human-readable)
df -i                           # Check inode usage (critical when many small files exist)
du -sh * | sort -hr | head -n 10 # Top 10 largest directories/files in current path
free -h                         # Display memory and swap usage
top / htop                      # Monitor live processes, CPU, and RAM load
lsof +L1                        # Find deleted files still held open by running processes
```

### Networking & Processes

```bash
ss -tulnp                       # List all listening TCP/UDP ports with process IDs
curl -I -v https://example.com  # Debug HTTP headers and connection handshake
dig +short example.com          # Verify DNS resolution
ps aux | grep <name>            # Search for a running process
kill -15 <PID>                  # Gracefully terminate a process (SIGTERM)
kill -9 <PID>                   # Force-kill a process immediately (SIGKILL, last resort)
```

### Systemd & Logs

```bash
systemctl status <service>      # Check the status of a systemd service
systemctl restart <service>     # Restart a service
systemctl enable --now <service> # Start a service immediately and enable on boot
journalctl -u <service> -f      # Follow live logs of a service
journalctl -u <service> --since "1 hour ago" # Show logs from the past hour
```

### Safe Bash Script Template

```bash
#!/usr/bin/env bash
set -euo pipefail

# -e: Exit on error | -u: Error on unset variable | -o pipefail: Propagate pipe errors
LOG_FILE="/var/log/deploy.log"
echo "[$(date -Is)] Deployment started" | tee -a "$LOG_FILE"
```

## 2. Git & GitHub Workflows (Part 2)

### Daily Work & Branching

```bash
git status -sb                  # Compact status including current branch info
git switch -c feat/login        # Create and switch to a new feature branch
git add -p                      # Interactively stage changes hunk by hunk
git commit -m "feat: add login" # Meaningful Conventional Commit message
git log --oneline --graph --all # Compact visual branch history
```

### Syncing, Cleanup & Recovery

```bash
git fetch --prune               # Update remote refs and clean up deleted remote branches
git rebase main                 # Rebase local feature branch onto latest main (never on pushed main!)
git stash push -m "wip-auth"    # Temporarily shelve uncommitted changes
git stash pop                   # Re-apply stashed changes
git revert <commit-sha>         # Safely undo a bad commit via a new inverse commit
git reset --soft HEAD~1         # Undo last commit while keeping changes staged
```

## 3. Docker & Docker Compose (Parts 3 & 4)

### Images & Container Lifecycle

```bash
docker build -t myapp:1.0.0 .                   # Build an image from a Dockerfile
docker run -d --name api -p 8080:80 myapp:1.0.0 # Run container in background with port mapping
docker ps -a                                    # List all containers (including stopped ones)
docker logs -f --tail 100 api                   # Follow the last 100 log lines live
docker exec -it api sh                          # Open an interactive shell inside a running container
docker inspect api                              # Inspect detailed JSON config (IPs, mounts, env)
docker stats                                    # View live CPU, RAM, and network usage of containers
```

### Volumes, Networks & Cleanup

```bash
docker volume ls                                # List all Docker volumes
docker network ls                               # List all Docker networks
docker system df                                # Show disk usage by images, containers, and volumes
docker system prune -af --volumes               # Remove all unused containers, networks, images, and volumes
```

### Docker Compose

```bash
docker compose up -d --build                    # Build images and start stack in detached mode
docker compose ps                               # Check status of all services in the stack
docker compose logs -f <service>                # Follow logs of a specific service
docker compose down -v                          # Stop stack and remove associated volumes
```

## 4. CI/CD & GitHub Actions (Part 5)

### Typical CI/CD Workflow (`.github/workflows/deploy.yml`)

```yaml
name: CI-CD Pipeline

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read
  id-token: write # Enables OIDC authentication without static cloud credentials

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Tests
        run: npm ci && npm test

  deploy:
    needs: build-and-test
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Server
        run: echo "Deploying verified artifact..."
```

## 5. Kubernetes (`kubectl`) (Parts 6 & 7)

### Inspecting Clusters & Workloads

```bash
kubectl config get-contexts                     # List available cluster contexts
kubectl config use-context <context-name>       # Switch between clusters
kubectl get nodes -o wide                       # List nodes with IPs, OS, and Kubernetes version
kubectl get all -n <namespace>                  # Show pods, services, deployments, and replicasets in namespace
kubectl get pods -A -o wide                     # List all pods across all namespaces with node placement
```

### Deploying, Scaling & Rollouts

```bash
kubectl apply -f manifest.yaml                  # Declaratively apply or update resources
kubectl delete -f manifest.yaml                 # Delete resources defined in manifest
kubectl scale deployment/web-api --replicas=4   # Scale the number of pod replicas
kubectl rollout status deployment/web-api       # Watch rollout progress until completion
kubectl rollout history deployment/web-api      # View revision history of a deployment
kubectl rollout undo deployment/web-api         # Immediately roll back to the previous revision
kubectl rollout restart deployment/web-api      # Trigger a rolling restart (e.g., after ConfigMap update)
```

### Debugging & Troubleshooting

```bash
kubectl describe pod <pod-name>                 # Inspect events, scheduling, probes, and image status
kubectl logs <pod-name> -c <container> -f       # Stream live logs from a specific container in a pod
kubectl logs <pod-name> --previous              # View logs from a crashed previous container (CrashLoopBackOff)
kubectl exec -it <pod-name> -- sh               # Open an interactive shell inside a pod
kubectl get endpoints <service-name>            # Verify whether a Service has active backing pod IPs
kubectl port-forward svc/<service-name> 8080:80 # Forward local port 8080 to a cluster Service
kubectl top pods -A                             # Display pod CPU and memory usage (requires Metrics Server)
```

## 6. Terraform (Part 8)

### Standard Workflow & State Management

```bash
terraform init                  # Download provider plugins and initialize backend
terraform fmt -recursive        # Format HCL files consistently
terraform validate              # Validate syntax and internal configuration consistency
terraform plan -out=tfplan      # Compute and save an execution plan
terraform apply tfplan          # Apply the exact saved execution plan
terraform destroy               # Tear down all managed infrastructure resources
```

### Inspection, Drift & State Commands

```bash
terraform state list            # List all resources tracked in the state file
terraform state show <address>  # Show detailed attributes of a single resource in state
terraform output                # Print all defined output values
terraform apply -refresh-only   # Sync state with real cloud infrastructure (drift detection)
terraform import <addr> <id>    # Import an existing cloud resource into Terraform state
terraform force-unlock <id>     # Manually release a stuck state lock in emergencies
```

## 7. Ansible (Part 9)

### Ad-Hoc Commands, Playbooks & Vault

```bash
ansible all -i inventory.ini -m ping                      # Test SSH connectivity and Python on all hosts
ansible webservers -i inventory.ini -m shell -a "uptime"  # Run an ad-hoc command on a host group
ansible-playbook -i inventory.ini site.yml --syntax-check # Validate YAML and playbook syntax
ansible-playbook -i inventory.ini site.yml --check --diff # Dry-run with a diff of file changes
ansible-playbook -i inventory.ini site.yml --tags "nginx" # Execute only tasks matching a specific tag
ansible-vault create secrets.yml                          # Create a new encrypted variables file
ansible-vault edit secrets.yml                            # Edit an encrypted Vault file
ansible-playbook -i inventory.ini site.yml --ask-vault-pass # Run playbook prompting for Vault password
```

## 8. Monitoring & PromQL (Part 10)

### Essential PromQL Patterns

```promql
# 1. Availability of all scrape targets (1 = up, 0 = down)
up

# 2. Request rate per second over the last 5 minutes
sum(rate(http_requests_total[5m])) by (service)

# 3. Error rate (HTTP 5xx percentage)
(
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
  sum(rate(http_requests_total[5m]))
) * 100

# 4. 95th percentile response latency from a histogram metric
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))

# 5. CPU utilization per node in percent
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 6. Available memory per node in percent
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

### The "Four Golden Signals" at a Glance

| Signal | What Is Measured? | Example Metric |
| :--- | :--- | :--- |
| **Latency** | How long it takes to serve a request (including failed requests) | `http_request_duration_seconds` (p95 / p99) |
| **Traffic** | How much demand is being placed on the system | `rate(http_requests_total[5m])` |
| **Errors** | Rate of requests that fail explicitly or implicitly | HTTP `5xx` rate / exceptions |
| **Saturation** | How "full" the service is and how constrained resources are | CPU, RAM, Disk I/O, or queue depth |

## 9. Quick-Troubleshooting Matrix (Symptom → Cause → First Command)

| Symptom / Error Message | Most Likely Cause | First Debug Command |
| :--- | :--- | :--- |
| `CrashLoopBackOff` (K8s) | App crashes right after startup (missing env, bug, wrong command) | `kubectl logs <pod> --previous` |
| `ImagePullBackOff` (K8s) | Invalid image name/tag or missing `imagePullSecrets` | `kubectl describe pod <pod>` |
| `OOMKilled` (Exit Code `137`) | Container exceeded its `resources.limits.memory` | `kubectl describe pod <pod>` |
| `No space left on device` (despite free `df -h`) | Inodes exhausted or deleted file still held open by a process | `df -i` and `lsof +L1` |
| `Error acquiring the state lock` (Terraform) | Concurrent CI run active or previous run crashed mid-apply | Check CI jobs, then `terraform force-unlock` if safe |
| `Connection refused` on Port 80/443 | Service is not running or only bound to `127.0.0.1` | `ss -tulnp` |

**Related Posts:** *Parts 1 to 10 of the DevOps Series* and the *Bonus Post: DevOps Interview Questions & Answers*.
