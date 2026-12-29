---
title: "Kubernetes Build Security: Securing Container Images with Trivy, Cosign & SLSA"
date: 2026-12-29 08:20:00 +0100
categories: [DevOps, Kubernetes & Security]
tags: [kubernetes, devsecops, security, trivy, cosign, sigstore, slsa, supply-chain, github-actions, container]
lang: en
mermaid: true
---
{% raw %}

> **TL;DR:** Security shouldn't begin after deployment—it starts during the build process itself. In a DevSecOps environment, hardening your container image build pipeline protects against CVEs, unauthorized code changes, and supply-chain attacks. This guide walks through the **7 essential Kubernetes Build Security practices**, a **secure CI/CD pipeline architecture**, a **GitHub Actions workflow** with **Trivy** and **Cosign**, and cluster-side verification.
> {: .prompt-info }

## 1. Secure Build Pipeline Architecture

A hardened build pipeline embeds verification gates at every stage between a developer's commit and the running Pod in Kubernetes:

```mermaid
flowchart LR
    DEV["Developer"] --> GIT["Git Repository<br/>(Branch Protection)"]
    GIT --> PR["Code Review<br/>& SAST"]
    PR --> CI["CI/CD Pipeline<br/>(Least Privilege)"]
    CI --> DEP["Dependency<br/>Scan"]
    DEP --> BUILD["Docker Build<br/>(Minimal Base)"]
    BUILD --> TRIVY["Trivy Scan<br/>(Fail on CRITICAL)"]
    TRIVY --> COSIGN["Cosign Sign<br/>+ Provenance"]
    COSIGN --> REG["Container<br/>Registry"]
    REG --> K8S["Kubernetes<br/>(Verify & Deploy)"]
```

## 2. The 7 Key Kubernetes Build Security Practices

| # | Practice | Core Goal | Recommended Tooling |
| :- | :--- | :--- | :--- |
| **1** | **Secure Source Code** | Branch protection, mandatory code reviews, prevent unauthorized commits, static code scans | GitHub/GitLab Branch Rules, SonarQube, Semgrep |
| **2** | **Secure CI/CD Pipeline** | Restrict pipeline permissions, use trusted/ephemeral runners, enable audit logging | GitHub Actions OIDC, Jenkins Agents, RBAC |
| **3** | **Dependency Scanning** | Detect vulnerable open-source libraries, enforce trusted registries, patch fast | Dependabot, Renovate, Snyk, OWASP Dependency-Check |
| **4** | **Container Image Scanning** | Scan images for OS/library CVEs and fail builds on `HIGH`/`CRITICAL` findings | **Trivy**, Grype, Clair |
| **5** | **Secure Build Secrets** | Zero hardcoded tokens/passwords, scoped credential access, automatic rotation | Vault, AWS Secrets Manager, GitHub Encrypted Secrets |
| **6** | **Image Signing** | Cryptographically sign images and reject untrusted artifacts at deploy time | **Cosign** (Sigstore), Notary v2 |
| **7** | **Build Provenance** | Record where/how an image was built and prove supply-chain integrity | **Sigstore**, **SLSA**-compliant builders, Syft (SBOM) |

## 3. Hands-On: GitHub Actions Workflow (Trivy + Keyless Cosign)

This workflow builds a Docker image, fails the build if `CRITICAL` or `HIGH` CVEs with available fixes are found using **Trivy**, pushes the image to GHCR, and signs it keylessly using **Cosign** and GitHub's OIDC identity:

```yaml
name: Secure Build, Scan & Sign

on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write
  id-token: write # Required for keyless Cosign signing (OIDC)

jobs:
  build-scan-sign:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build container image
        run: |
          IMAGE="ghcr.io/${{ github.repository }}:${{ github.sha }}"
          docker build -t "$IMAGE" .
          echo "IMAGE=$IMAGE" >> "$GITHUB_ENV"

      - name: Scan image with Trivy (fail on CRITICAL/HIGH)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ${{ env.IMAGE }}
          format: "table"
          exit-code: "1"
          ignore-unfixed: true
          vuln-type: "os,library"
          severity: "CRITICAL,HIGH"

      - name: Push verified image
        run: docker push "$IMAGE"

      - name: Install Cosign
        uses: sigstore/cosign-installer@v3.7.0

      - name: Sign image with Cosign (keyless via OIDC)
        env:
          COSIGN_YES: "true"
        run: cosign sign "$IMAGE"
```

> **Never Hardcode Credentials:** Notice `id-token: write` above—using OIDC federation for both cloud logins (AWS/Azure) and Cosign signing eliminates long-lived private keys and reduces the blast radius of a leaked secret.
> {: .prompt-warning }

## 4. Verifying Signed Images in Kubernetes

Signing an image only protects your cluster if Kubernetes **refuses to run unsigned images**. Use a policy engine like **Kyverno** (or OPA Gatekeeper / Sigstore Policy Controller) to enforce verification at admission time:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-signed-images
spec:
  validationFailureAction: Enforce
  background: false
  rules:
    - name: verify-cosign-signature
      match:
        any:
          - resources:
              kinds:
                - Pod
      verifyImages:
        - imageReferences:
            - "ghcr.io/your-org/*"
          attestors:
            - entries:
                - keyless:
                    subject: "https://github.com/your-org/*"
                    issuer: "https://token.actions.githubusercontent.com"
```

You can also verify an image signature manually from your terminal before deploying:

```bash
cosign verify \
  --certificate-identity-regexp="https://github.com/your-org/.*" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  ghcr.io/your-org/your-app:<tag>
```

## 5. Key Takeaway

A secure Kubernetes environment starts long before `kubectl apply`:

**Build Secure → Scan Continuously → Sign Images → Verify Integrity → Deploy with Confidence.**

> **Related Posts:** *Kubernetes Network Security: Network Policies, Calico/Cilium, TLS & Zero Trust Networking* and *Inside kube-scheduler: Filtering, Scoring, Binding & Debugging Pending Pods*.
> {: .prompt-tip }
{% endraw %}
