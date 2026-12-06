---
title: "DevOps Interview Questions & Answers: The Deep-Dive Guide"
date: 2026-12-06 10:00:00 +0100
categories: [DevOps, Study Notes]
tags: [devops, interview, kubernetes, docker, terraform, ansible, cicd, gitops, devsecops, monitoring]
mermaid: true
---

> **TL;DR:** A comprehensive collection of **30+ scenario-based DevOps interview questions and production-grade answers** covering Linux, Git, Docker, CI/CD, Kubernetes, Terraform, Ansible, Prometheus/Observability, GitOps, Helm/Kustomize, and DevSecOps—complete with architecture diagrams, troubleshooting playbooks, and CLI/YAML snippets.

## 1. DevOps Culture, Linux & Shell Scripting (Part 1)

### Question 1: What is the practical difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?

* **Answer:**
  * **Continuous Integration (CI):** Developers merge code frequently (multiple times a day) into the main branch. Every push triggers automated builds, linting, security scans, and unit/integration tests.
  * **Continuous Delivery:** Builds on CI and guarantees that the software is always in a deployable state (e.g., packaged as a verified container image in a registry). However, releasing to production requires an explicit human approval gate (*business decision*).
  * **Continuous Deployment:** Goes one step further: every change that passes all automated quality and security gates is automatically deployed straight to production without manual intervention.

### Question 2: A Linux production server reports `No space left on device`, yet `df -h` shows 35% free disk space. What happened?

* **Answer:** There are two classic root causes:
  1. **Inodes are exhausted:** Millions of tiny files (e.g., uncleaned session files or cache artifacts) have consumed all available filesystem inodes. Verify with `df -i`.
  2. **Deleted files still held open by a running process:** A process (such as Nginx or a JVM service) still holds an open file descriptor to a large log file that was deleted via `rm`. The kernel only reclaims the disk blocks once the file descriptor is closed or the process is restarted. Verify with `lsof +L1` (lists unlinked files with link count 0).

### Question 3: A web server on Linux is unreachable externally even though `systemctl status nginx` reports `active (running)`. How do you troubleshoot systematically?

* **Answer:**
  1. **Test locally on the host:** `curl -I http://127.0.0.1:80` — if Nginx responds locally, the issue lies in socket binding, firewall rules, or cloud networking.
  2. **Inspect listening sockets:** `ss -tulnp | grep 80` — is the service bound only to `127.0.0.1:80` instead of `0.0.0.0:80`?
  3. **Check host-level firewall:** Run `sudo ufw status` or `sudo iptables -L -n -v`.
  4. **Check cloud/network layers:** In AWS, inspect **Security Groups** (stateful), **Network ACLs** (stateless, including ephemeral return ports), Route Tables, and Load Balancer Target Group health checks.
  5. **Inspect logs:** Check `journalctl -u nginx -n 50` and `/var/log/nginx/error.log`.

### Question 4: Why should production Bash scripts start with `set -euo pipefail`?

* **Answer:**
  * `-e` (`errexit`): Exits immediately if any command returns a non-zero exit code, preventing cascading failures.
  * `-u` (`nounset`): Treats referencing unset variables as an error instead of expanding to an empty string (preventing disasters like `rm -rf /$UNSET_VAR`).
  * `-o pipefail`: Ensures a pipeline (`cmd1 | cmd2`) returns the failure exit code of `cmd1` if it fails, rather than masking it with `cmd2`'s exit code.

## 2. Git, GitHub & Environment Management (Part 2)

### Question 5: When do you use `git merge`, `git rebase`, and `git revert`?

* **Answer:**
  * **`git merge`:** Preserves exact chronological history and creates a merge commit. Ideal when integrating feature branches into `main` via Pull Requests.
  * **`git rebase`:** Replays local commits onto the tip of an updated base branch (`git rebase main`) to maintain a clean, linear history. **Golden rule:** Never rebase shared/public branches like `main`!
  * **`git revert <commit>`:** Creates a *new* inverse commit that undoes the changes of a faulty commit without rewriting Git history—the safest way to roll back a bad change on `main`.

### Question 6: A developer accidentally committed an AWS API key and pushed it to GitHub. Is creating a new commit that deletes the key enough?

* **Answer:** **No, never.** The secret remains permanently visible in Git commit history and potentially in forks or CI caches. Follow this exact order:
  1. **Revoke and rotate immediately:** Deactivate the leaked key in AWS IAM right away and generate a new credential (top priority!).
  2. **Purge Git history:** Rewrite repository history using `git filter-repo` (or BFG Repo-Cleaner) to remove the sensitive blob from all commits, then force-push.
  3. **Prevent recurrence:** Enable pre-commit secret hooks (`gitleaks` / `trufflehog`) and GitHub Secret Scanning with Push Protection.

### Question 7: How do you separate configuration cleanly across `dev`, `staging`, and `prod` (12-Factor App principle)?

* **Answer:** Following *"Build once, deploy anywhere"*, the **exact same immutable artifact** (e.g., a Docker image tagged by Git SHA) is promoted across all environments. Environment-specific settings—database URLs, API endpoints, feature flags—are injected strictly at runtime via **environment variables**, **ConfigMaps/Secrets**, or a **Secrets Manager**, never via environment-specific branches or hardcoded `if (env === "prod")` build logic.

## 3. Containers & Docker (Parts 3 & 4)

### Question 8: What happens under the hood on Linux when Docker starts a container?

* **Answer:** A container is not a virtual machine with its own guest kernel; it is an isolated Linux process sharing the host kernel. Docker combines:
  * **Linux Namespaces:** Isolate visibility (`pid` for processes, `net` for network interfaces/ports, `mnt` for filesystem mounts, `uts` for hostname).
  * **cgroups (Control Groups):** Enforce resource quotas and accounting for CPU, memory, and disk I/O so one container cannot starve the host.
  * **Union Filesystem (OverlayFS):** Stacks immutable read-only image layers with a thin writable container layer on top (*Copy-on-Write*).

### Question 9: How do you optimize a production Dockerfile for image size, build speed, and security?

* **Answer:**
  1. **Multi-Stage Builds:** Compile code and install build tools in a builder stage, then copy only the compiled binary/bundle into a minimal runtime image (`alpine` or `gcr.io/distroless/...`).
  2. **Optimize Layer Caching:** Copy dependency manifests (`package.json`, `go.mod`, `requirements.txt`) and install dependencies *before* copying application source code (`COPY . .`).
  3. **Maintain `.dockerignore`:** Exclude `.git`, `node_modules`, `.env`, and local test artifacts from the build context.
  4. **Least Privilege:** Switch to a non-root `USER` and never bake secrets into image layers via `ARG` or `ENV`.

### Question 10: Why should containers in Docker Compose communicate via service names on a user-defined bridge network rather than IP addresses?

* **Answer:** Container IP addresses are ephemeral and change across restarts. On a user-defined bridge network, Docker provides an **embedded DNS server** that resolves service names (e.g., `postgres:5432`) reliably, while also isolating network traffic from unrelated Compose stacks on the same host.

## 4. CI/CD & Automation (Part 5)

### Question 11: How do you harden a GitHub Actions pipeline against supply-chain attacks and credential leaks?

* **Answer:**
  * **OIDC instead of static cloud keys:** Configure OpenID Connect (`id-token: write`) so GitHub Actions exchanges short-lived JWTs for temporary AWS IAM role credentials—eliminating long-lived `AWS_SECRET_ACCESS_KEY` secrets.
  * **Pin third-party Actions by full commit SHA:** Use `uses: actions/checkout@<full-sha>` instead of mutable tags like `@v4`.
  * **Minimal `permissions:`:** Set top-level `GITHUB_TOKEN` permissions to `read-only` and grant write scopes only to the specific job that needs them.
  * **Environment Protection Rules:** Protect `production` environments with required reviewers and branch restrictions (`main` only).

### Question 12: How do you achieve a zero-downtime deployment on a single AWS EC2 instance running Docker?

* **Answer:** Instead of stopping the old container before starting the new one, run a **Blue/Green swap** behind a reverse proxy (Nginx or Traefik):
  1. Start the new container (`app-v2`) on a secondary internal port.
  2. Poll its health check endpoint (`/healthz`) until it returns `200 OK`.
  3. Update the reverse proxy upstream to point to `app-v2` and reload gracefully (`nginx -s reload`).
  4. Stop and remove the old container (`app-v1`).

## 5. Kubernetes Architecture & Workloads (Parts 6 & 7)

### Question 13: Walk through step by step what happens inside Kubernetes when you run `kubectl apply -f deployment.yaml`.

* **Answer:**

```mermaid
flowchart LR
    KUB["kubectl apply"] -->|"1. AuthN/AuthZ + Validation"| API["kube-apiserver"]
    API -->|"2. Persist desired state"| ETCD["etcd"]
    DEPLOY["Deployment Controller"] -->|"3. Create ReplicaSet"| API
    RS["ReplicaSet Controller"] -->|"4. Create Pod objects"| API
    SCHED["kube-scheduler"] -->|"5. Bind Pod to Node"| API
    KUBELET["kubelet on Worker Node"] -->|"6. Start container"| CRI["containerd"]
```

1. **`kube-apiserver`** authenticates and authorizes the request (RBAC), validates the schema, and persists the `Deployment` object in **`etcd`**.
2. The **Deployment Controller** watches for new Deployments and creates a corresponding **`ReplicaSet`**.
3. The **ReplicaSet Controller** creates the desired number of **`Pod`** objects (initially without a `nodeName`).
4. The **`kube-scheduler`** detects unscheduled Pods, evaluates resource `requests`, taints/tolerations, and affinity rules, and binds each Pod to a suitable Worker Node.
5. The **`kubelet`** on that Worker Node sees the binding, instructs the container runtime (**`containerd`**) to pull the image and start the containers, and reports status back to the API Server.

### Question 14: What is the difference between `livenessProbe`, `readinessProbe`, and `startupProbe`?

* **Answer:**
  * **`startupProbe`:** Checks whether a slow-starting application has finished initializing. While pending, liveness and readiness probes are paused so the container isn't prematurely killed.
  * **`readinessProbe`:** Determines whether a Pod is ready to **receive traffic**. If it fails, Kubernetes removes the Pod's IP from the Service's `Endpoints` (without restarting the container).
  * **`livenessProbe`:** Checks whether the application is healthy or stuck in a deadlock. If it fails, the `kubelet` restarts the container.

### Question 15: Why are `resources.requests` and `resources.limits` critical in production Deployments?

* **Answer:**
  * **`requests`:** Guaranteed minimum resources used by the **`kube-scheduler`** to place Pods onto nodes with sufficient capacity.
  * **`limits`:** Hard ceiling enforced by Linux cgroups. Exceeding the **memory limit** triggers an immediate kernel **OOMKill (Exit Code 137)**. Exceeding the **CPU limit** causes **CPU throttling** (slower execution, no kill). Without requests and limits, a single runaway Pod can destabilize an entire Worker Node (*Noisy Neighbor* problem).

### Question 16: A Kubernetes Service has no Endpoints (`kubectl get endpoints my-svc` is empty). How do you debug it?

* **Answer:**
  1. **Verify selector labels:** `spec.selector` on the `Service` must match `spec.template.metadata.labels` on the `Deployment` (`kubectl get pods --show-labels`).
  2. **Check Namespace:** Both `Service` and `Pods` must reside in the same namespace.
  3. **Check Pod readiness:** Pods failing their `readinessProbe` are excluded from active Service endpoints (`kubectl describe pod <name>`).

### Question 17: When do you choose a `Deployment` vs. a `StatefulSet`?

* **Answer:**
  * **`Deployment`:** Best for **stateless** workloads (APIs, frontends, queue workers). Pods are interchangeable, receive random hash suffixes (`api-7d9f8b-xk2p9`), and can scale up or down in any order.
  * **`StatefulSet`:** Built for **stateful** systems (databases, Kafka, Elasticsearch). Provides stable, predictable Pod hostnames (`db-0`, `db-1`), ordered rollout/termination, and a dedicated `PersistentVolumeClaim` per replica.

## 6. Infrastructure as Code with Terraform (Part 8)

### Question 18: What is the difference between `terraform plan`, `terraform apply`, and `terraform apply -refresh-only`?

* **Answer:**
  * **`terraform plan`:** Reads current state and cloud APIs, compares them against `.tf` configurations, and generates an execution preview (`+ create`, `~ update in-place`, `-/+ destroy and replace`).
  * **`terraform apply`:** Executes the planned infrastructure changes and updates `terraform.tfstate`. In CI/CD, run `terraform plan -out=tfplan` followed by `terraform apply tfplan` to guarantee exact plan execution.
  * **`terraform apply -refresh-only`:** Updates the state file to match real-world cloud resources without modifying infrastructure—ideal for inspecting *configuration drift*.

### Question 19: How do you bring an existing, manually created AWS resource under Terraform management?

* **Answer:**
  1. Write the matching `resource` block in HCL.
  2. Import the resource into state using a declarative **`import` block** (Terraform 1.5+) or `terraform import <resource_address> <cloud_id>`.
  3. Run `terraform plan` and refine the HCL attributes until Terraform reports `No changes. Your infrastructure matches the configuration.`

### Question 20: Why is `for_each` generally preferred over `count` in Terraform?

* **Answer:** `count` indexes resources numerically (`aws_subnet.private[0]`, `[1]`, `[2]`). Removing the first item from a list shifts every subsequent index, causing Terraform to destroy and recreate all remaining resources! **`for_each`** keys resources by stable map or set identifiers (`aws_subnet.private["eu-central-1a"]`), so removing one entry destroys only that specific resource.

## 7. Configuration Management with Ansible (Part 9)

### Question 21: How do Terraform and Ansible complement each other in a single pipeline?

* **Answer:** **Terraform** handles **infrastructure provisioning** (VPCs, subnets, EC2 instances, RDS, load balancers), while **Ansible** handles **configuration management** inside the OS (users, SSH hardening, packages, config templates).
  * **Integration pattern:** Terraform provisions EC2 instances tagged with `Role=web`, and Ansible uses an **AWS Dynamic Inventory plugin** (`amazon.aws.aws_ec2`) to automatically discover those instances by tag and configure them immediately afterward.

### Question 22: What is the difference between `import_tasks` and `include_tasks` in Ansible?

* **Answer:**
  * **`import_tasks` (static):** Pre-processed when the playbook is parsed before execution begins. Cannot be combined with `loop`, and tags are inherited statically.
  * **`include_tasks` (dynamic):** Loaded dynamically at runtime during playbook execution—ideal when paired with `when:` conditionals or `loop:`.

## 8. Monitoring, Observability & Incident Response (Part 10)

### Question 23: Why does Prometheus use a pull (scraping) model instead of a push model?

* **Answer:**
  1. **Built-in target health detection:** If Prometheus cannot scrape `/metrics`, it immediately knows the target is down via `up == 0`.
  2. **Backpressure and rate control:** Prometheus controls its own scrape intervals and cannot be overwhelmed by misbehaving clients flooding metrics.
  3. **Dynamic Service Discovery:** In Kubernetes, Prometheus automatically discovers new Pods via the Kubernetes API without Pods needing to know the monitoring server's address. *(Short-lived batch jobs use the Prometheus **Pushgateway** as an exception.)*

### Question 24: When do you use `rate()` vs. `irate()` in PromQL?

* **Answer:** Both compute per-second rates for **Counter** metrics (e.g., `http_requests_total`) and automatically handle counter resets on Pod restarts:
  * **`rate(http_requests_total[5m])`:** Calculates the average per-second rate across the entire `5m` window. Best for **alerting rules** and trend graphs because it smooths out brief spikes.
  * **`irate(http_requests_total[5m])`:** Calculates the instantaneous rate using only the last two data points in the window. Best for high-resolution **Grafana dashboards** where you want to spot sharp, short-lived traffic bursts.

### Question 25: Right after a production deployment, HTTP `5xx` errors spike sharply. Walk through your incident response process.

* **Answer:**
  1. **Mitigate first:** Stop user impact immediately by rolling back to the previous known-good version (`kubectl rollout undo deployment/<name>` or CI rollback) before diving into deep debugging.
  2. **Communicate:** Update the incident channel and stakeholders with status and ETA.
  3. **Root Cause Analysis (RCA):** Correlate **Metrics** (exact timestamp of spike), **Logs** (stack traces in Loki/CloudWatch), and **Traces** to reproduce the defect safely in staging.
  4. **Blameless Postmortem:** Document timeline, root cause, and actionable follow-up items (e.g., missing integration test, canary rollout gate) without blaming individuals.

## 9. GitOps, Helm/Kustomize & DevSecOps (Bonus Deep Dives)

### Question 26: How does GitOps differ from traditional push-based CI/CD?

* **Answer:** In push-based CI/CD, the CI runner holds cluster credentials and runs `kubectl apply` or `helm upgrade` directly against the cluster. In **GitOps** (ArgoCD / Flux), the CI pipeline only updates declarative manifests in Git; an **in-cluster operator** continuously pulls desired state from Git, detects configuration drift (`OutOfSync`), and reconciles the cluster automatically (*pull-based reconciliation*).

### Question 27: When would you choose Kustomize over Helm, and vice versa?

* **Answer:** Use **Helm** when packaging reusable, versioned applications or installing off-the-shelf third-party stacks (`ingress-nginx`, `kube-prometheus-stack`) via `values.yaml`. Use **Kustomize** when customizing your own internal Kubernetes YAML across `dev`, `staging`, and `prod` using clean `base/` and `overlays/` without template syntax complexity.

### Question 28: How do you prevent unverified or tampered container images from running in a production Kubernetes cluster?

* **Answer:**
  1. Build minimal, non-root images and generate an **SBOM** (`Syft`) plus vulnerability scan (`Trivy`) in CI.
  2. Cryptographically sign the image digest using **Cosign** (keyless via OIDC).
  3. Enforce a Kubernetes **Admission Controller** policy (**Kyverno** or **OPA Gatekeeper**) that verifies the cryptographic signature and blocks `:latest` tags or unsigned images before Pod creation.

## 10. The 4-Step Framework for Every Interview Answer

```mermaid
flowchart LR
    A["1. Concept & Purpose<br/>(What problem does it solve?)"] --> B["2. Concrete Example<br/>(YAML / CLI / Architecture)"]
    B --> C["3. Troubleshooting<br/>(Common failure modes & logs)"]
    C --> D["4. Security & Trade-offs<br/>(Best practices & limits)"]
```

> **Interview Tip:** Structure technical answers using this 4-step pattern (*Concept → Concrete Example → Troubleshooting → Security & Trade-offs*). It demonstrates real production ownership rather than memorized CLI flags.
