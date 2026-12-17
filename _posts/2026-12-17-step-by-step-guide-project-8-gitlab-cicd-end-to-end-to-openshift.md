---
title: "Project 8 Step-by-Step Guide: GitLab CI/CD End-to-End to Red Hat OpenShift"
date: 2026-12-17 09:30:00 +0100
categories: [DevOps, Enterprise Kubernetes]
tags: [openshift, gitlab-ci, red-hat, kubernetes, scc, devsecops, routes, cicd, portfolio-blueprint]
mermaid: true
---

> **TL;DR:** This hands-on guide walks you through **Project 8** of the 2027 DevOps Portfolio Series: deploying a **hardened, non-root microservice** end-to-end from **GitLab CI/CD** to **Red Hat OpenShift**. Unlike vanilla Kubernetes, OpenShift enforces strict **Security Context Constraints (`restricted-v2` SCC)** by running every container with an **arbitrary random UID** in group `0`. Mastering this pattern proves enterprise readiness for banking, telecom, and public-sector platform teams.
> {: .prompt-info }

## 1. Architecture & Enterprise OpenShift Flow

In upstream Kubernetes, containers often run as UID `1000` or even `root` unless explicitly blocked. **Red Hat OpenShift** flips the default to secure-by-design: every pod receives a random UID assigned from the namespace range (for example, `1000670000`) with group ID `0` (`root` group). Combined with native **OpenShift Routes** (TLS edge termination) and **GitLab CI/CD**, deployments stay compliant without ever granting privileged `anyuid` exceptions.

```mermaid
flowchart LR
    GIT["1. Git Push<br/>(GitLab Repo)"] --> CI["2. GitLab CI Build & Scan<br/>(Arbitrary-UID Dockerfile + Trivy)"]
    CI --> REG["3. GitLab Container Registry<br/>(Immutable SHA Tag)"]
    REG --> OC["4. OpenShift CLI Deploy<br/>(oc apply + rollout status)"]
    OC --> OCP["5. OpenShift Project<br/>(restricted-v2 SCC Pod)"]
    OCP --> ROUTE["6. OpenShift Route<br/>(TLS Edge Termination)"]
```

### Repository Structure

```text
gitlab-openshift-blueprint/
├── app/
│   ├── package.json
│   └── src/
│       └── server.js
├── openshift/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── route.yaml
├── Dockerfile
├── .gitlab-ci.yml
└── README.md
```

## 2. Step-by-Step Implementation

### Step 1: Write an OpenShift-Compatible (Arbitrary-UID) `Dockerfile`

Any directory that your application writes to at runtime must be owned by **group `0`** with **group read/write/execute permissions (`chgrp -R 0 && chmod -R g=u`)**, and the container must bind to an **unprivileged port (`8080`, never `80`)**:

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /opt/app-root/src
COPY app/package*.json ./
RUN npm ci --only=production
COPY app/src ./src

FROM node:20-alpine
WORKDIR /opt/app-root/src
ENV NODE_ENV=production \
    PORT=8080

COPY --from=builder /opt/app-root/src ./

# OpenShift arbitrary-UID compliance: grant group 0 same permissions as owner
RUN chgrp -R 0 /opt/app-root && \
    chmod -R g=u /opt/app-root

USER 1001
EXPOSE 8080
CMD ["node", "src/server.js"]
```

> **Why `USER 1001` Works on OpenShift:** OpenShift overrides `1001` with a randomized namespace UID at runtime while keeping `GID=0`. Setting `USER 1001` ensures the image *also* runs as non-root in vanilla Kubernetes and Docker.
> {: .prompt-tip }

### Step 2: Create the OpenShift Manifests (`Deployment`, `Service`, `Route`)

Create `openshift/deployment.yaml` without hardcoding `runAsUser` (allowing OpenShift to inject the namespace UID automatically):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ocp-demo-api
  labels:
    app: ocp-demo-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ocp-demo-api
  template:
    metadata:
      labels:
        app: ocp-demo-api
    spec:
      containers:
        - name: api
          image: registry.gitlab.com/your-org/gitlab-openshift-blueprint:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
            seccompProfile:
              type: RuntimeDefault
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 300m
              memory: 256Mi
```

Create `openshift/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ocp-demo-api-svc
spec:
  selector:
    app: ocp-demo-api
  ports:
    - name: http
      port: 8080
      targetPort: 8080
```

Create `openshift/route.yaml` using native OpenShift **edge TLS termination** (automatic HTTPS at the OpenShift HAProxy router):

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: ocp-demo-api-route
spec:
  to:
    kind: Service
    name: ocp-demo-api-svc
  port:
    targetPort: http
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

### Step 3: Create a Scoped OpenShift ServiceAccount Token for GitLab CI

Never grant `cluster-admin` to CI pipelines. Create a dedicated ServiceAccount inside your target OpenShift project (`prod-apps`) with the `edit` role:

```bash
oc new-project prod-apps
oc create serviceaccount gitlab-deployer -n prod-apps
oc policy add-role-to-user edit -z gitlab-deployer -n prod-apps

# Generate a short-lived/scoped token for GitLab CI/CD masked variables
oc create token gitlab-deployer -n prod-apps --duration=720h
```

Store the following **Masked & Protected Variables** in GitLab (**Settings → CI/CD → Variables**):
- `OPENSHIFT_SERVER` (e.g., `https://api.sandbox.openshift.com:6443`)
- `OPENSHIFT_TOKEN` (output of `oc create token`)
- `OPENSHIFT_NAMESPACE` (`prod-apps`)

### Step 4: Write the Complete `.gitlab-ci.yml`

```yaml
stages:
  - test
  - build
  - scan
  - deploy

variables:
  IMAGE_TAG: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  DOCKER_TLS_CERTDIR: "/certs"

unit_tests:
  stage: test
  image: node:20-alpine
  script:
    - cd app && npm ci && npm test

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

trivy_scan:
  stage: scan
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  script:
    - trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 "$IMAGE_TAG"

deploy_to_openshift:
  stage: deploy
  image: quay.io/openshift/origin-cli:4.16
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  environment:
    name: openshift-prod
  script:
    - oc login --token="$OPENSHIFT_TOKEN" --server="$OPENSHIFT_SERVER" --insecure-skip-tls-verify=false
    - oc project "$OPENSHIFT_NAMESPACE"
    - |
      sed -i "s|image: .*|image: ${IMAGE_TAG}|g" openshift/deployment.yaml
      oc apply -f openshift/
      oc rollout status deployment/ocp-demo-api --timeout=180s
      ROUTE_HOST=$(oc get route ocp-demo-api-route -o jsonpath='{.spec.host}')
      echo "Deployed successfully to https://${ROUTE_HOST}"
```

> **Never Use `oc adm policy add-scc-to-user anyuid` as a Shortcut:** Granting `anyuid` defeats OpenShift's core multi-tenant container isolation. Always fix directory permissions (`chgrp -R 0 && chmod -R g=u`) and unprivileged ports (`8080`) in your `Dockerfile` instead.
> {: .prompt-warning }

## 3. Verifying OpenShift Deployment & SCC Compliance (Portfolio Demo Proof)

Include these three outputs in your GitHub/GitLab `README.md`:

1. **Verify `restricted-v2` SCC & Random UID:**
   ```bash
   oc get pod -l app=ocp-demo-api -o jsonpath='{.items[0].metadata.annotations.openshift\.io/scc}'
   oc exec deploy/ocp-demo-api -- id
   ```
   Confirm the pod runs under `restricted-v2` with a high randomized UID and `gid=0(root)`.

2. **Verify Edge TLS Route:**
   ```bash
   curl -i https://$(oc get route ocp-demo-api-route -o jsonpath='{.spec.host}')/health
   ```
   Capture the HTTP `200 OK` response over HTTPS.

3. **Clean Teardown:**
   ```bash
   oc delete project prod-apps
   ```

## 4. Common Troubleshooting Issues

* **`CrashLoopBackOff` with `EACCES: permission denied`:** A directory written by your app or framework lacks group-`0` write permissions. Add it to `chgrp -R 0 && chmod -R g=u` in the `Dockerfile`.
* **`ImagePullBackOff` pulling from private GitLab Registry:** Create a Kubernetes pull secret (`oc create secret docker-registry gitlab-reg ...`) and link it to the default ServiceAccount (`oc secrets link default gitlab-reg --for=pull`).

> **Next in the Series:** **Project 9 Step-by-Step Guide: MLOps on Kubernetes (MLflow Model Registry & KServe Inference)** — deploying, versioning, and autoscaling machine learning models like production microservices.
> {: .prompt-tip }
