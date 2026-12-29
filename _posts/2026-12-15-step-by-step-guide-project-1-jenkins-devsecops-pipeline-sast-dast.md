---
title: "Project 1 Step-by-Step Guide: Building a Jenkins DevSecOps Pipeline (SAST + DAST)"
date: 2026-12-15 18:30:00 +0100
categories: [DevOps, DevSecOps & CI/CD]
tags: [jenkins, devsecops, sonarqube, trivy, owasp-zap, docker, kubernetes, cicd, portfolio-blueprint]
mermaid: true
---
{% raw %}

> **TL;DR:** This hands-on step-by-step guide walks you through building **Project 1** of the 2027 DevOps Portfolio Series: an end-to-end **Jenkins DevSecOps Pipeline** that enforces automated **Secret Scanning (Gitleaks)**, **SAST & Quality Gates (SonarQube)**, **Hardened Multi-Stage Container Builds**, **Image & SBOM Vulnerability Scanning (Trivy)**, and **Runtime DAST Scanning (OWASP ZAP)** before deploying to Kubernetes.
> {: .prompt-info }

## 1. Architecture & Security Gate Flow

In a traditional CI pipeline, security is often treated as an afterthought or manual audit before release. In this **DevSecOps** architecture, every commit passes through five automated verification gates—failing fast the moment a leaked secret, critical CVE, or runtime web vulnerability is detected.

```mermaid
flowchart LR
    GIT["1. Git Push / PR"] --> SEC["2. Gitleaks<br/>(Secret Scan)"]
    SEC --> SAST["3. SonarQube<br/>(SAST + Quality Gate)"]
    SAST --> BUILD["4. Docker Build<br/>(Multi-Stage Non-Root)"]
    BUILD --> TRIVY["5. Trivy Scan & SBOM<br/>(Fail on CRITICAL/HIGH)"]
    TRIVY --> STAGE["6. Ephemeral Staging<br/>Container"]
    STAGE --> DAST["7. OWASP ZAP<br/>(Baseline DAST Scan)"]
    DAST --> PUSH["8. Push to Registry &<br/>Deploy to Kubernetes"]
```

### Repository Structure

Organize your GitHub repository cleanly so any reviewer or hiring manager can inspect your application, security policies, and pipeline definitions immediately:

```text
jenkins-devsecops-blueprint/
├── app/
│   ├── package.json
│   ├── package-lock.json
│   └── src/
│       └── server.js
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── security/
│   ├── .gitleaks.toml
│   └── zap-rules.tsv
├── Dockerfile
├── docker-compose.tools.yml
├── Jenkinsfile
└── README.md
```

---

## 2. Step-by-Step Implementation

### Step 1: Spin Up Jenkins & SonarQube Locally via Docker Compose

Create `docker-compose.tools.yml` to run **Jenkins** (with Docker CLI access) and **SonarQube Community Edition** side by side:

```yaml
version: "3.9"

services:
  jenkins:
    image: jenkins/jenkins:lts-jdk17
    container_name: devsecops-jenkins
    user: root
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - devsecops-net

  sonarqube:
    image: sonarqube:lts-community
    container_name: devsecops-sonarqube
    ports:
      - "9000:9000"
    environment:
      - SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
    networks:
      - devsecops-net

volumes:
  jenkins_home:
  sonarqube_data:
  sonarqube_extensions:

networks:
  devsecops-net:
    driver: bridge
```

Start both services and verify they are healthy:

```bash
docker compose -f docker-compose.tools.yml up -d
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### Step 2: Install Required Jenkins Plugins & CLI Scanners

1. Retrieve the initial Jenkins admin password:
   ```bash
   docker exec devsecops-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```
2. Open `http://localhost:8080`, install suggested plugins, and add:
   * **SonarQube Scanner**
   * **Docker Pipeline**
   * **Credentials Binding**
   * **Pipeline: Stage View**
3. Install `trivy`, `gitleaks`, and `docker-cli` inside the Jenkins container (or bake them into a custom Jenkins agent Dockerfile):
   ```bash
   docker exec -u root devsecops-jenkins bash -c '
     apt-get update && apt-get install -y curl wget gnupg lsb-release docker.io &&
     curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin &&
     wget -qO- https://github.com/gitleaks/gitleaks/releases/download/v8.21.2/gitleaks_8.21.2_linux_x64.tar.gz | tar -xz -C /usr/local/bin gitleaks
   '
   ```

### Step 3: Configure SonarQube Token & Webhook

1. Log in to SonarQube at `http://localhost:9000` (default `admin` / `admin`, then set a strong password).
2. Navigate to **My Account → Security → Generate Token**, create a token named `jenkins-sast-token`, and store it in **Jenkins → Manage Jenkins → Credentials** as a *Secret text* with ID `sonarqube-token`.
3. Under **Manage Jenkins → System → SonarQube servers**, add `SonarQube-Local` pointing to `http://sonarqube:9000` with `sonarqube-token`.
4. In SonarQube (**Administration → Configuration → Webhooks**), create a webhook pointing back to `http://jenkins:8080/sonarqube-webhook/` so `waitForQualityGate` receives asynchronous pass/fail callbacks.

### Step 4: Create a Hardened Multi-Stage `Dockerfile`

Build a minimal, non-root Node.js production image so Trivy scans a clean runtime footprint:

```dockerfile
# Stage 1: Dependency install & build
FROM node:20-alpine AS builder
WORKDIR /app
COPY app/package*.json ./
RUN npm ci --only=production
COPY app/src ./src

# Stage 2: Minimal non-root runtime
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/src ./src

USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1

CMD ["node", "src/server.js"]
```

### Step 5: Write the Declarative `Jenkinsfile` (SAST + Container Scan + DAST)

Create `Jenkinsfile` in the root of your repository:

```groovy
pipeline {
    agent any

    environment {
        APP_NAME      = "devsecops-demo-api"
        IMAGE_TAG     = "${env.BUILD_NUMBER}-${env.GIT_COMMIT?.take(7) ?: 'local'}"
        REGISTRY_IMG  = "ghcr.io/your-org/${APP_NAME}:${IMAGE_TAG}"
        STAGING_CONT  = "staging-${APP_NAME}-${env.BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout & Secret Scan (Gitleaks)') {
            steps {
                checkout scm
                sh 'gitleaks detect --source . --no-git --verbose --exit-code 1'
            }
        }

        stage('2. Unit Tests & Code Coverage') {
            steps {
                dir('app') {
                    sh 'npm ci && npm test'
                }
            }
        }

        stage('3. SAST Analysis & SonarQube Quality Gate') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    sh '''
                      npx sonarqube-scanner \
                        -Dsonar.projectKey=${APP_NAME} \
                        -Dsonar.sources=app/src \
                        -Dsonar.exclusions=**/node_modules/**
                    '''
                }
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('4. Build Hardened Container Image') {
            steps {
                sh "docker build -t ${REGISTRY_IMG} ."
            }
        }

        stage('5. Trivy CVE Scan & CycloneDX SBOM') {
            steps {
                sh """
                  trivy image --format cyclonedx --output sbom-${IMAGE_TAG}.cdx.json ${REGISTRY_IMG}
                  trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 ${REGISTRY_IMG}
                """
                archiveArtifacts artifacts: "sbom-*.cdx.json", fingerprint: true
            }
        }

        stage('6. Ephemeral Staging & OWASP ZAP DAST') {
            steps {
                sh """
                  docker run -d --name ${STAGING_CONT} --network devsecops-net ${REGISTRY_IMG}
                  sleep 5
                  docker run --rm --network devsecops-net \
                    -v "\$(pwd):/zap/wrk/:rw" \
                    ghcr.io/zaproxy/zaproxy:stable \
                    zap-baseline.py -t http://${STAGING_CONT}:3000 -r zap-report.html -I
                """
            }
            post {
                always {
                    sh "docker rm -f ${STAGING_CONT} || true"
                    archiveArtifacts artifacts: "zap-report.html", allowEmptyArchive: true
                }
            }
        }

        stage('7. Push Signed Artifact & Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo "All SAST, Container CVE, and DAST gates passed for ${REGISTRY_IMG}!"
                // Add docker push & kubectl/ArgoCD manifest update here
            }
        }
    }

    post {
        failure {
            echo "Pipeline halted by a DevSecOps quality or security gate!"
        }
    }
}
```

> **Mounting `/var/run/docker.sock` in Production:** Sharing the host Docker socket works great for a local portfolio lab, but in production Kubernetes clusters you should build images rootlessly using **Kaniko** or **BuildKit** inside ephemeral Jenkins Kubernetes agent pods so builds never gain host-level privileges.
> {: .prompt-warning }

---

## 3. Verifying Your Security Gates (Portfolio Demo Proof)

To prove to interviewers that your pipeline actually enforces security rather than blindly passing every build, capture screenshots and logs of these three deliberate failure tests for your `README.md`:

1. **Test Secret Detection:** Commit a dummy AWS key pattern (`AKIAIOSFODNN7EXAMPLE`) in a test branch → confirm **Stage 1 (Gitleaks)** fails immediately with exit code `1`.
2. **Test Container CVE Gate:** Temporarily switch the base image to an outdated tag (`node:14.0.0`) → confirm **Stage 5 (Trivy)** blocks the build on `CRITICAL` OS vulnerabilities and attaches the CycloneDX SBOM.
3. **Test DAST Header Enforcement:** Remove security headers (`X-Content-Type-Options`, `Content-Security-Policy`) from your Express/Fastify app → inspect the archived `zap-report.html` generated by **Stage 6 (OWASP ZAP)**.

---

## 4. Common Troubleshooting Issues

* **`waitForQualityGate` hangs indefinitely:** Verify that SonarQube can reach `http://jenkins:8080/sonarqube-webhook/` over the shared Docker bridge network (`devsecops-net`) and that the webhook URL ends with a trailing slash `/`.
* **OWASP ZAP permission denied writing `zap-report.html`:** The ZAP container runs as UID `1000` (`zap`). Ensure the Jenkins workspace directory allows write permissions or copy reports out of `/zap/wrk`.
* **Cleanup after testing:** Stop and remove the local stack cleanly when finished:
  ```bash
  docker compose -f docker-compose.tools.yml down -v
  ```

> **Next in the Series:** **Project 2 Step-by-Step Guide: GitOps Control Plane on EKS with Argo CD (App-of-Apps Pattern)** — where we take the verified container image from this Jenkins pipeline and deploy it declaratively into Kubernetes with automated drift self-healing.
> {: .prompt-tip }
{% endraw %}
