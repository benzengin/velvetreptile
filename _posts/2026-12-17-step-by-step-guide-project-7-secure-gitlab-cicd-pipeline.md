---
{% raw %}
title: "Project 7 Step-by-Step Guide: Secure GitLab CI/CD Pipeline (Gitleaks, Trivy, SBOM & Cosign)"
date: 2026-12-17 09:20:00 +0100
categories: [DevOps, DevSecOps & CI/CD]
tags: [gitlab-ci, devsecops, cosign, trivy, gitleaks, sbom, supply-chain-security, oidc, docker, portfolio-blueprint]
mermaid: true
---
{% raw %}

> **TL;DR:** This hands-on guide walks you through **Project 7** of the 2027 DevOps Portfolio Series: building a **Zero-Trust, Supply-Chain-Hardened GitLab CI/CD Pipeline**. Instead of blindly building and pushing containers with static credentials, this pipeline enforces **Gitleaks secret detection**, **multi-stage Docker builds**, **Trivy vulnerability & misconfiguration gates**, **CycloneDX SBOM generation**, **keyless Sigstore Cosign image signing via OIDC JWTs**, and **Protected Production Environments**.
> {: .prompt-info }

## 1. Architecture & Supply-Chain Security Flow

Modern software supply-chain attacks target CI runners, leaked tokens, and mutable container tags (`:latest`). This blueprint defends every stage from commit to deployment using **immutable digests (`@sha256:...`)** and **short-lived OIDC identity tokens**:

```mermaid
flowchart LR
    GIT["1. Git Push / MR<br/>(GitLab Repo)"] --> SEC["2. Gitleaks<br/>(Secret Scan)"]
    SEC --> TEST["3. Unit Tests &<br/>Trivy IaC Config Scan"]
    TEST --> BUILD["4. Docker Build & Push<br/>(GitLab Registry | Immutable SHA)"]
    BUILD --> TRIVY["5. Trivy CVE Gate &<br/>CycloneDX SBOM"]
    TRIVY --> SIGN["6. Sigstore Cosign<br/>(Keyless OIDC Signing)"]
    SIGN --> DEPLOY["7. Protected Production Env<br/>(Verify Signature → Deploy)"]
```

### Repository Structure

```text
secure-gitlab-cicd-blueprint/
├── app/
│   ├── package.json
│   └── src/
│       └── server.js
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── .gitleaks.toml
├── Dockerfile
├── .gitlab-ci.yml
└── README.md
```

## 2. Step-by-Step Implementation

### Step 1: Create a Hardened Multi-Stage `Dockerfile`

Ensure your application runs as a non-root user on a minimal Alpine base image:

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY app/package*.json ./
RUN npm ci --only=production
COPY app/src ./src

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/src ./src
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

### Step 2: Configure Protected Environments in GitLab

1. Navigate to your GitLab project → **Settings → CI/CD → Protected environments**.
2. Protect the `production` environment so only **Maintainers** can trigger or approve deployments.
3. Under **Settings → Repository → Protected branches**, protect `main` and require passing pipelines (`Pipelines must succeed`) before merging.

### Step 3: Write the Hardened `.gitlab-ci.yml`

Create `.gitlab-ci.yml` in the root of your repository. Notice how `id_tokens:` issues a short-lived **OIDC JWT** for **Sigstore Cosign** keyless signing—eliminating static signing keys completely:

```yaml
stages:
  - secret-scan
  - test-and-lint
  - build
  - security-scan
  - sign
  - deploy

variables:
  IMAGE_TAG: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  DOCKER_TLS_CERTDIR: "/certs"

# 1. Fail fast on any leaked API keys, tokens, or private keys
gitleaks_scan:
  stage: secret-scan
  image:
    name: zricethezav/gitleaks:latest
    entrypoint: [""]
  script:
    - gitleaks detect --source . --no-git --verbose --exit-code 1

# 2. Unit tests & static Kubernetes/Dockerfile misconfiguration scan
unit_tests:
  stage: test-and-lint
  image: node:20-alpine
  script:
    - cd app
    - npm ci
    - npm test

trivy_config_scan:
  stage: test-and-lint
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  script:
    - trivy config --severity HIGH,CRITICAL --exit-code 1 ./k8s/

# 3. Build & push immutable SHA-tagged image to GitLab Container Registry
build_and_push:
  stage: build
  image: docker:27.3.1
  services:
    - docker:27.3.1-dind
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
  script:
    - docker build -t "$IMAGE_TAG" .
    - docker push "$IMAGE_TAG"
    - |
      IMAGE_DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE_TAG")
      echo "IMAGE_DIGEST=$IMAGE_DIGEST" > build.env
  artifacts:
    reports:
      dotenv: build.env

# 4. Generate CycloneDX SBOM & enforce Trivy CVE Gate
trivy_image_scan:
  stage: security-scan
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  needs: ["build_and_push"]
  script:
    - trivy image --format cyclonedx --output sbom.cdx.json "$IMAGE_DIGEST"
    - trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 "$IMAGE_DIGEST"
  artifacts:
    paths:
      - sbom.cdx.json
    expire_in: 30 days

# 5. Keyless Container Image Signing via Sigstore Cosign & GitLab OIDC
cosign_sign_image:
  stage: sign
  image:
    name: ghcr.io/sigstore/cosign/cosign:v2.4.1
    entrypoint: [""]
  id_tokens:
    SIGSTORE_ID_TOKEN:
      aud: sigstore
  needs: ["build_and_push", "trivy_image_scan"]
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    - cosign sign --yes "$IMAGE_DIGEST"

# 6. Verify signature & deploy to Protected Production Environment
deploy_production:
  stage: deploy
  image:
    name: ghcr.io/sigstore/cosign/cosign:v2.4.1
    entrypoint: [""]
  needs: ["build_and_push", "cosign_sign_image"]
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  script:
    - |
      cosign verify "$IMAGE_DIGEST" \
        --certificate-identity-regexp="https://gitlab.com/$CI_PROJECT_PATH/.*" \
        --certificate-oidc-issuer="https://gitlab.com"
    - echo "Verified signed digest $IMAGE_DIGEST! Ready for cluster rollout."
```

> **Always Sign and Deploy by `@sha256` Digest:** Signing a mutable tag (`:latest` or even `:1.0.0`) allows an attacker with registry push access to overwrite the tag later. Passing `IMAGE_DIGEST` via `dotenv` artifacts guarantees that **Trivy**, **Cosign**, and **production deployment** all operate on the exact same immutable byte-for-byte artifact.
> {: .prompt-warning }

## 3. Verifying Supply-Chain Integrity (Portfolio Demo Proof)

Add screenshots and terminal logs of these three checks to your GitHub/GitLab `README.md`:

1. **Blocked Secret Commit:** Push a test branch containing a fake AWS key (`AKIAIOSFODNN7EXAMPLE`) → confirm `gitleaks_scan` halts the pipeline in stage 1 before any Docker build starts.
2. **SBOM Artifact Download:** Download `sbom.cdx.json` from the `trivy_image_scan` job artifacts to show full dependency transparency for compliance audits.
3. **Keyless Signature Verification:** Run `cosign verify` locally against your pushed image digest and capture the Rekor transparency log confirmation output.

## 4. Common Troubleshooting Issues

* **`cosign sign` fails with `missing OIDC token`:** Ensure the job defines `id_tokens: SIGSTORE_ID_TOKEN: aud: sigstore` and that your GitLab instance (self-hosted or GitLab.com) supports OIDC ID tokens.
* **Docker-in-Docker (`dind`) connection refused:** Verify `DOCKER_TLS_CERTDIR: "/certs"` is set globally and your GitLab Runner runs in privileged mode (standard on GitLab.com SaaS runners).
* **Tag vs. Digest mismatch in `build.env`:** `docker inspect --format='{{index .RepoDigests 0}}'` only returns a digest *after* `docker push` succeeds—never run it before pushing.

> **Next in the Series:** **Project 8 Step-by-Step Guide: GitLab CI/CD End-to-End to Red Hat OpenShift** — deploying non-root, SCC-compliant enterprise workloads with OpenShift Routes and automated rollouts.
> {: .prompt-tip }
{% endraw %}
{% endraw %}
