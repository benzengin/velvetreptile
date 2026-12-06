---
title: "DevSecOps & Container Security: Shifting Security Left"
date: 2026-12-06 10:30:00 +0100
categories: [DevOps, Study Notes]
tags: [devsecops, security, docker, kubernetes, trivy, sbom, rbac, devops]
mermaid: true
---

> **TL;DR:** **DevSecOps** integrates automated security controls into every phase of the software delivery lifecycle (*Shift Left*) rather than treating security as a manual gate right before release. For container and Kubernetes workloads, effective defense-in-depth covers **hardened images**, **CI vulnerability & secret scanning**, **signed provenance**, and **least-privilege runtime policies**.

## 1. The DevSecOps Pipeline: Defense in Depth

Security works best in layers—if one control is bypassed, the next layer still limits the blast radius.

```mermaid
flowchart LR
    CODE["1. Code & Git<br/>(Pre-commit + Gitleaks)"] --> SAST["2. CI Static Analysis<br/>(SAST + Dependency Audit)"]
    SAST --> IMG["3. Image Build & Scan<br/>(Distroless + Trivy + SBOM)"]
    IMG --> SIGN["4. Sign & Attest<br/>(Cosign / Registry Policy)"]
    SIGN --> K8S["5. K8s Runtime Security<br/>(RBAC, NetworkPolicy, PSS)"]
```

## 2. Container Image Hardening (Build Time)

Most container vulnerabilities originate from bloated base images and containers running as `root`.

### Hardened Multi-Stage Dockerfile Example

```dockerfile
# Stage 1: Build environment (contains compilers & build tools)
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server ./cmd/server

# Stage 2: Minimal runtime (no shell, no package manager, non-root user)
FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /
COPY --from=builder /app/server /server
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/server"]
```

### Key Image Hardening Rules

* **Minimal Base Images:** Prefer `distroless`, `scratch`, or pinned `alpine` tags over full OS images (`ubuntu:latest`). Fewer packages mean a smaller attack surface and fewer CVEs.
* **Never Run as Root:** Define a dedicated non-root `USER` in the `Dockerfile` and enforce `runAsNonRoot: true` in Kubernetes.
* **No Secrets in Layers:** Never pass API keys or passwords via `ARG` or `ENV` during `docker build`—anyone with `docker history` or image pull access can inspect every layer.
* **Immutable Tags & Digests:** Pin base images and production deployments by SHA-256 digest (`image@sha256:...`) rather than mutable tags like `:latest`.

## 3. Automated Security Gates in CI/CD

| Security Control | Purpose | Popular Open-Source Tools |
| :--- | :--- | :--- |
| **Secret Scanning** | Detects accidentally committed API keys, tokens, and private keys before or after push. | `gitleaks`, `trufflehog`, GitHub Secret Scanning |
| **SAST (Static Application Security Testing)** | Analyzes source code for patterns like SQL injection, XSS, or insecure crypto. | `Semgrep`, `SonarQube`, `CodeQL` |
| **SCA (Software Composition Analysis)** | Identifies known CVEs in third-party libraries (`package.json`, `go.mod`, `pom.xml`). | `Trivy`, `Grype`, `OWASP Dependency-Check` |
| **Container & IaC Scanning** | Scans Docker images, Terraform HCL, and Kubernetes YAML for CVEs and misconfigurations. | `Trivy`, `Checkov`, `tfsec` / `kubesec` |
| **SBOM & Image Signing** | Generates a Software Bill of Materials (CycloneDX/SPDX) and cryptographically signs images. | `Syft`, `Cosign` (Sigstore) |

### Example: Trivy Image & IaC Scan in CI

```bash
# Fail the CI pipeline if CRITICAL or HIGH vulnerabilities with an available fix exist
trivy image --exit-code 1 --severity CRITICAL,HIGH --ignore-unfixed my-org/orders-api:1.4.2

# Scan Terraform and Kubernetes manifests for security misconfigurations
trivy config --exit-code 1 --severity CRITICAL,HIGH ./infrastructure
```

## 4. Kubernetes Runtime Security & Zero Trust

Once a container runs in a cluster, Kubernetes provides strong primitives to restrict what that workload can access or modify:

### Pod `securityContext` Hardening

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hardened-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hardened-api
  template:
    metadata:
      labels:
        app: hardened-api
    spec:
      automountServiceAccountToken: false # Disable API token mount if Pod doesn't call K8s API
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: ghcr.io/my-org/orders-api@sha256:9f8e7d6c5b4a...
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true # Prevent runtime binary tampering
            capabilities:
              drop:
                - ALL
```

### Core Cluster Guardrails

* **RBAC (Role-Based Access Control):** Follow the **Principle of Least Privilege**. Avoid `cluster-admin` bindings for applications; scope `Role` and `RoleBinding` resources to a single namespace and specific verbs (`get`, `list`, `watch`).
* **NetworkPolicies (Micro-Segmentation):** By default, all Pods in Kubernetes can talk to all other Pods. Apply a **default-deny** `NetworkPolicy` per namespace and explicitly allow only required ingress/egress paths (e.g., `frontend` $\rightarrow$ `backend` $\rightarrow$ `postgres`).
* **Pod Security Standards (PSS):** Enforce `baseline` or `restricted` profiles at the namespace level (`pod-security.kubernetes.io/enforce: restricted`) to reject privileged Pods before they start.
* **Secrets Management:** Enable `etcd` encryption at rest and integrate external secret stores (**AWS Secrets Manager**, **HashiCorp Vault**) via the **External Secrets Operator** instead of storing raw secrets in Git.

## 5. Common Pitfalls & Best Practices

* **Ignoring Unfixed CVEs vs. Alert Overload:**
  Blocking builds on every `LOW` or unpatched informational CVE stalls engineering velocity. Start by gating on `CRITICAL` and `HIGH` vulnerabilities with available fixes (`--ignore-unfixed`), and review exceptions regularly.
* **Leaving `automountServiceAccountToken: true` Everywhere:**
  If an attacker compromises a web-facing Pod that has an auto-mounted ServiceAccount token, they can query the Kubernetes API directly from inside the container. Set `automountServiceAccountToken: false` whenever a workload does not interact with the Kubernetes API.
* **Forgetting `emptyDir` Volumes with `readOnlyRootFilesystem: true`:**
  Applications often need to write temporary files (`/tmp`) or cache data. When enabling `readOnlyRootFilesystem: true`, mount an in-memory or ephemeral `emptyDir` volume at `/tmp` so the app runs cleanly while keeping the container filesystem immutable.

## 6. Typical Interview Questions

* **What does "Shifting Security Left" mean in practice?**
  It means moving security checks earlier into the developer workflow—IDE linters, pre-commit secret hooks, pull-request SAST/IaC scans, and automated image vulnerability gates—where fixing issues is orders of magnitude faster and cheaper than after a production breach.
* **How do you prevent an unverified or tampered container image from running in production?**
  Sign images during CI using **Cosign** (ideally keyless via OIDC), store the signature alongside the image in the registry, and enforce a Kubernetes **Admission Controller** policy (such as **Kyverno** or **OPA Gatekeeper**) that rejects any Pod referencing unsigned images or `:latest` tags.
* **Why is `readOnlyRootFilesystem: true` valuable for container security?**
  Even if an application vulnerability allows remote code execution, an attacker cannot download malicious binaries, modify application scripts, or persist malware on the container's root filesystem.