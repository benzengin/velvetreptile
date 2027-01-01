---
title: "From git push to production: How a Jenkins Pipeline Stops a Bad Release"
date: 2027-01-01 07:18:00 +0100
categories: [DevOps, CI/CD]
tags: [jenkins, cicd, kubernetes, devsecops, sonarqube, trivy, docker]
toc: true
---
{% raw %}
## Table of Contents

* [Section 1: Shift-Left Quality & Artifact Integrity](#section-1-shift-left-quality--artifact-integrity)
  * [1.1 Fail Early: Unit Tests, SonarQube & Trivy](#11-fail-early-unit-tests-sonarqube--trivy)
    * [Example](#example)
  * [1.2 Build Once: Immutable Images Across Environments](#12-build-once-immutable-images-across-environments)
    * [Example](#example-1)
* [Section 2: Pipeline Orchestration & Safe Approvals](#section-2-pipeline-orchestration--safe-approvals)
  * [2.1 Never Block a Jenkins Agent Waiting for Approval](#21-never-block-a-jenkins-agent-waiting-for-approval)
    * [Example](#example-2)
* [Section 3: Safe Kubernetes Rollouts & Rollbacks](#section-3-safe-kubernetes-rollouts--rollbacks)
  * [3.1 Don't Trust a Green `kubectl apply`](#31-dont-trust-a-green-kubectl-apply)
    * [Example](#example-3)
  * [3.2 Plan the Rollback Before the Release](#32-plan-the-rollback-before-the-release)
    * [Example](#example-4)
* [Section 4: Agent Hygiene & Preventing Pipeline Failures](#section-4-agent-hygiene--preventing-pipeline-failures)
  * [4.1 Fixing "No Space Left on Device" Permanently](#41-fixing-no-space-left-on-device-permanently)
    * [Example](#example-5)

## Section 1: Shift-Left Quality & Artifact Integrity

*The true design of a CI/CD pipeline shows on a bad day—catching defects early and promoting one trusted artifact.*

### 1.1 Fail Early: Unit Tests, SonarQube & Trivy

Running security scans or quality checks *after* deploying wastes compute and risks exposing production. By gating your pipeline with unit tests, **SonarQube** quality gates, and **Trivy** vulnerability scans before packaging, broken or vulnerable builds stop in minutes.

* **Fast developer feedback:** Catches bugs and CVEs right after `git push`.
* **Lower CI waste:** Avoids pushing broken container images to registries or clusters.
* **Built-in DevSecOps:** Enforces code quality and security automatically on every build.

#### Example

Configure early quality and security gates inside your `Jenkinsfile`:

1. **Run Unit Tests:** Execute `mvn test` right after checkout to fail fast on broken logic.
2. **Enforce SonarQube Gate:** Run the SonarQube scanner followed by `waitForQualityGate abortPipeline: true`.
3. **Scan with Trivy:** Run `trivy fs . --exit-code 1 --severity HIGH,CRITICAL` (and scan the built image before pushing).
4. **Halt on Failure:** Confirm the pipeline stops immediately before the Docker push or deploy stage if any gate fails.

### 1.2 Build Once: Immutable Images Across Environments

Rebuilding your Docker image separately for staging and production breaks repeatability—a minor upstream dependency change can slip into production untested. **Build once** and promote the exact same image digest from staging to production.

* **True parity:** The exact binary tested in staging is what runs in production.
* **Auditable releases:** Links every production pod directly to a single build number and Git SHA.
* **Faster promotions:** Production deploys skip compilation and simply pull the pre-verified image.

#### Example

Promote build `#43` from staging to production without rebuilding:

1. **Build & Tag Once:** Build `my-app:build-43` (or tag with the Git commit SHA) once during CI.
2. **Deploy to Staging:** Push the image to your registry and deploy `my-app:build-43` to staging.
3. **Run Verification:** Execute integration or smoke tests against staging using that exact tag.
4. **Promote Tag:** Deploy the identical `my-app:build-43` image digest to production—never run a second `docker build`.

## Section 2: Pipeline Orchestration & Safe Approvals

*Keeping Jenkins agents free so manual approval gates never stall your entire team's CI queue.*

### 2.1 Never Block a Jenkins Agent Waiting for Approval

Putting a Jenkins `input` step inside an `agent any` block holds an executor slot hostage until a human clicks **Approve**. During busy release days, a few waiting deployments can starve the entire CI cluster.

* **Higher CI throughput:** Keeps build executors free for active builds and tests.
* **Lower runner costs:** Avoids paying for idle cloud build agents waiting on humans.
* **Clean timeouts:** Prevents approvals from hanging indefinitely over weekends.

#### Example

Move the production approval gate outside the Jenkins agent allocation:

1. **Separate the Stage:** Declare `agent none` on your approval stage inside the Declarative Pipeline.
2. **Add Timeout Wrapper:** Wrap the `input message: 'Deploy build #43 to production?'` step inside `timeout(time: 1, unit: 'HOURS')`.
3. **Re-Acquire Agent:** Only allocate an `agent` on the *following* stage once approval is granted.
4. **Verify Behavior:** Trigger a build and confirm the Jenkins executor immediately becomes available for other jobs while waiting for the click.

## Section 3: Safe Kubernetes Rollouts & Rollbacks

*Ensuring Jenkins waits for real pod readiness and that bad releases never reach end users.*

### 3.1 Don't Trust a Green `kubectl apply`

A successful `kubectl apply` exit code only means the Kubernetes API server accepted your YAML—it does **not** mean your new pods started, passed health checks, or avoided `CrashLoopBackOff`.

* **Honest pipeline status:** Marks the Jenkins build failed when pods fail to become ready.
* **Catches runtime errors early:** Flags missing Secrets, bad env vars, or OOM kills during deployment.
* **Clear release feedback:** Eliminates silent broken deployments showing green checkmarks in CI.

#### Example

Verify actual rollout health right inside your Jenkins deploy stage:

1. **Apply Manifest:** Run `kubectl apply -f k8s/deployment.yaml -n prod`.
2. **Wait for Readiness:** Immediately follow with `kubectl rollout status deployment/my-app -n prod --timeout=120s`.
3. **Capture Failure:** If pods stay unready past `120s`, the command exits non-zero and fails the Jenkins stage.
4. **Inspect Diagnostics:** Print `kubectl get pods -n prod` and recent events on failure so engineers see the cause instantly.

### 3.2 Plan the Rollback Before the Release

Even when build `#43` passes every unit test and staging check, real production traffic can still trigger an unexpected failure. Pairing **Kubernetes readiness probes** with a fast **`kubectl rollout undo`** ensures users never notice the bad release.

* **Zero user impact:** Readiness probes keep traffic routed to healthy old pods while new pods fail to boot.
* **Instant recovery:** Rolls back to the last known-good replica set in seconds.
* **Repeatable safety net:** Removes panic during failed production deployments.

#### Example

Protect production users automatically when build `#43` fails on startup:

1. **Configure Readiness Probe:** Ensure your Kubernetes Deployment defines a `readinessProbe` hitting `/health/ready`.
2. **Hold Traffic on Old Pods:** When build `#43` fails its readiness check, Kubernetes keeps 100% of live traffic on build `#42`.
3. **Trigger Rollback:** Add a `post { failure { ... } }` block in Jenkins (or run manually) executing `kubectl rollout undo deployment/my-app -n prod`.
4. **Confirm Recovery:** Run `kubectl rollout status deployment/my-app -n prod` to verify build `#42` is fully healthy.

## Section 4: Agent Hygiene & Preventing Pipeline Failures

*Keeping Jenkins build agents healthy so infrastructure glitches never break valid releases.*

### 4.1 Fixing "No Space Left on Device" Permanently

Sometimes the code isn't the problem at all. Builds suddenly fail with **`no space left on device`** when old Docker images, dangling build caches, and stale workspaces silently fill the Jenkins agent disk.

* **Stops sudden CI outages:** Prevents valid pull requests from failing on full disks.
* **Self-maintaining agents:** Replaces emergency SSH cleanups with automated schedules.
* **Proactive visibility:** Disk alerts warn you *before* builds start failing.

#### Example

Eliminate disk-full failures across your Jenkins agents:

1. **Clean Workspaces:** Add `cleanWs()` inside the `post { always { ... } }` block of your `Jenkinsfile`.
2. **Schedule Docker Pruning:** Configure a daily cron job on Jenkins agents running `docker system prune -af --filter "until=48h"`.
3. **Add Disk Alerting:** Set a monitoring alert (e.g., Prometheus/Grafana or CloudWatch) when agent disk usage crosses `80%`.
4. **Verify Headroom:** Run `df -h` and `docker system df` on the agent to confirm healthy free space after automated cleanup.
{% endraw %}
