---
title: "Hands-On Kubernetes Observability on AWS EKS: From Terraform to Load Testing & Interview Defense"
date: 2027-01-01 19:32:00 +0100
categories: [AWS, Kubernetes, Observability]
tags: [eks, terraform, helm, argocd, prometheus, grafana, nginx-ingress, load-testing]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: Provisioning AWS EKS Infrastructure with Terraform](#section-1-provisioning-aws-eks-infrastructure-with-terraform)
  - [1.1 Designing the EKS & VPC Blueprint](#11-designing-the-eks--vpc-blueprint)
    - [Example](#example)
  - [1.2 Applying, Validating & Managing Cluster State](#12-applying-validating--managing-cluster-state)
    - [Example](#example-1)
- [Section 2: Deploying Kubernetes Components with Helm](#section-2-deploying-kubernetes-components-with-helm)
  - [2.1 Installing NGINX Ingress Controller via Helm](#21-installing-nginx-ingress-controller-via-helm)
    - [Example](#example-2)
  - [2.2 Installing the Prometheus & Grafana Stack](#22-installing-the-prometheus--grafana-stack)
    - [Example](#example-3)
- [Section 3: Integrating Argo CD for GitOps Delivery](#section-3-integrating-argo-cd-for-gitops-delivery)
  - [3.1 Bootstrapping Argo CD & Repository Structure](#31-bootstrapping-argo-cd--repository-structure)
    - [Example](#example-4)
  - [3.2 Managing Sync Waves, Drift & Rollbacks](#32-managing-sync-waves-drift--rollbacks)
    - [Example](#example-5)
- [Section 4: NGINX Ingress Monitoring with Prometheus & Grafana](#section-4-nginx-ingress-monitoring-with-prometheus--grafana)
  - [4.1 Configuring Scrape Targets & ServiceMonitors](#41-configuring-scrape-targets--servicemonitors)
    - [Example](#example-6)
  - [4.2 Building Actionable Grafana Dashboards](#42-building-actionable-grafana-dashboards)
    - [Example](#example-7)
- [Section 5: Load Testing & Application Performance Analysis](#section-5-load-testing--application-performance-analysis)
  - [5.1 Simulating 50 Concurrent Clients](#51-simulating-50-concurrent-clients)
    - [Example](#example-8)
  - [5.2 Correlating Load with Ingress & Cluster Metrics](#52-correlating-load-with-ingress--cluster-metrics)
    - [Example](#example-9)
- [Section 6: Troubleshooting Playbook & Interview Defense](#section-6-troubleshooting-playbook--interview-defense)
  - [6.1 Diagnosing Missing Metrics & Performance Regressions](#61-diagnosing-missing-metrics--performance-regressions)
    - [Example](#example-10)
  - [6.2 Articulating the Project in Technical Interviews](#62-articulating-the-project-in-technical-interviews)
    - [Example](#example-11)

## Section 1: Provisioning AWS EKS Infrastructure with Terraform

*Building a reproducible, version-controlled cluster foundation before installing any workloads.*

### 1.1 Designing the EKS & VPC Blueprint

A reliable Kubernetes observability project starts with clean, automated infrastructure. Clicking through the AWS Console creates drift and makes tearing down test clusters painful.

Using modular **Terraform** to define public/private subnets, NAT gateways, IAM roles, and managed node groups keeps your AWS EKS cluster reproducible, auditable, and easy to scale.

* **Zero click-ops drift:** Captures VPC networking, subnets, and EKS versions in Git.
* **Least-privilege IAM:** Scopes cluster and node-group roles explicitly from day one.
* **Safe remote state:** Uses S3 + state locking so teams can collaborate without overwriting changes.

#### Example

Structure a minimal Terraform layout for an EKS observability cluster:

1. **Create Remote Backend:** Configure an S3 bucket (with versioning) and state locking inside `backend.tf`.
2. **Define VPC Module:** Provision two public subnets (for load balancers), two private subnets (for worker nodes), and a NAT gateway.
3. **Define EKS Module:** Create the EKS control plane and a managed node group (`t3.medium` or `m6i.large`, min `2` / max `4` nodes).
4. **Separate Variables:** Store region, cluster name, and CIDR blocks inside `variables.tf` and `terraform.tfvars`.

### 1.2 Applying, Validating & Managing Cluster State

Once your Terraform blueprint is written, treat infrastructure validation just like code review. Always inspect the execution plan before creating billable cloud resources.

After provisioning, verify node readiness, CoreDNS health, and API connectivity immediately so downstream Helm and Argo CD installs start on a healthy foundation.

* **Predictable rollouts:** `terraform plan` previews every subnet, role, and cluster change before applying.
* **Clean credentials:** Pairs short-lived AWS SSO/IAM roles with `aws eks update-kubeconfig`.
* **Fast baseline check:** Confirms nodes and `kube-system` Pods are healthy before deploying add-ons.

#### Example

Provision and verify your EKS cluster from the terminal:

1. **Initialize & Plan:** Run `terraform init` followed by `terraform plan -out=eks.tfplan`.
2. **Apply Safely:** Run `terraform apply eks.tfplan` and wait for EKS creation to complete.
3. **Update Kubeconfig:** Run `aws eks update-kubeconfig --region eu-central-1 --name obs-eks-cluster`.
4. **Verify Health:** Run `kubectl get nodes` and `kubectl get pods -n kube-system` to confirm all nodes are `Ready`.

## Section 2: Deploying Kubernetes Components with Helm

*Packaging and standardizing platform add-ons for repeatable cluster bootstrapping.*

### 2.1 Installing NGINX Ingress Controller via Helm

Every external request enters your cluster through the **NGINX Ingress Controller**. Installing it via **Helm** lets you pin versions, enable AWS Load Balancer annotations, and turn on Prometheus metrics in one repeatable step.

Enabling the metrics endpoint and `ServiceMonitor` right in `values.yaml` eliminates manual patching later.

* **Repeatable edge setup:** Pins controller version and AWS NLB/ELB annotations in Git.
* **Observability-ready:** Exposes port `10254` for Prometheus scraping out of the box.
* **Right-sized capacity:** Sets explicit CPU/memory requests so load tests stay predictable.

#### Example

Install the NGINX Ingress Controller with metrics enabled via Helm:

1. **Add Helm Repo:** Run `helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx && helm repo update`.
2. **Enable Metrics:** In `nginx-values.yaml`, set `controller.metrics.enabled: true` and `controller.metrics.serviceMonitor.enabled: true`.
3. **Install Release:** Run `helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace -f nginx-values.yaml`.
4. **Verify Load Balancer:** Run `kubectl get svc -n ingress-nginx` and confirm the external AWS hostname is assigned.

### 2.2 Installing the Prometheus & Grafana Stack

The **`kube-prometheus-stack`** Helm chart bundles Prometheus, Alertmanager, Grafana, and core Kubernetes exporters into a single release.

Always override defaults using a dedicated `values.yaml` file so retention windows, persistent volumes, and credentials stay explicit and version-controlled.

* **All-in-one baseline:** Ships pre-built Kubernetes dashboards and alerting rules immediately.
* **Custom retention:** Keeps storage usage predictable inside your EKS node EBS volumes.
* **Declarative config:** Avoids manual click-ops changes that disappear on chart upgrades.

#### Example

Deploy `kube-prometheus-stack` cleanly inside the `monitoring` namespace:

1. **Add Chart Repo:** Run `helm repo add prometheus-community https://prometheus-community.github.io/helm-charts && helm repo update`.
2. **Configure Values:** Set Prometheus `retention: 7d`, PVC size, and Grafana admin secret reference in `prom-values.yaml`.
3. **Install Stack:** Run `helm upgrade --install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace -f prom-values.yaml`.
4. **Check Pods:** Run `kubectl get pods -n monitoring` until Prometheus, Grafana, and Alertmanager show `Running`.

## Section 3: Integrating Argo CD for GitOps Delivery

*Turning manual Helm commands into declarative, drift-resistant cluster state.*

### 3.1 Bootstrapping Argo CD & Repository Structure

Manual `helm upgrade` commands work for one engineer, but break down as teams grow. **Argo CD** watches your Git repository and continuously reconciles the EKS cluster to match it.

Keeping a clean folder structure—separating platform add-ons from application manifests—makes every deployment reviewable through pull requests.

* **Single source of truth:** Git defines exactly what should be running on EKS.
* **Automated drift repair:** Self-healing reverts unauthorized manual `kubectl edit` changes.
* **Clear audit history:** Ties every cluster change directly to a Git commit and author.

#### Example

Bootstrap Argo CD and connect your GitOps application repository:

1. **Install Argo CD:** Deploy Argo CD into the `argocd` namespace via Helm or the official manifest.
2. **Structure Repo:** Organize folders as `apps/demo-api/`, `platform/ingress/`, and `platform/monitoring/`.
3. **Create Application:** Apply an Argo CD `Application` YAML pointing `spec.source.repoURL` to your repo with `automated: { prune: true, selfHeal: true }`.
4. **Verify Sync:** Open the Argo CD UI (or run `argocd app list`) and confirm status shows `Synced` and `Healthy`.

### 3.2 Managing Sync Waves, Drift & Rollbacks

Deployments often depend on strict ordering: CRDs and namespaces must exist before controllers, and controllers before `ServiceMonitor` resources.

Argo CD **sync waves** handle ordering deterministically, while Git history makes rolling back a bad release a single revert commit.

* **Ordered bootstrapping:** Eliminates race conditions between CRDs and custom resources.
* **Instant drift detection:** Flags `OutOfSync` resources immediately in the UI and alerts.
* **Fearless rollbacks:** Reverts broken configs cleanly via `git revert`.

#### Example

Enforce deployment ordering and test a GitOps rollback:

1. **Tag Sync Waves:** Add annotation `argocd.argoproj.io/sync-wave: "-1"` on namespaces/CRDs and `"1"` on app deployments.
2. **Trigger Drift Test:** Manually scale a deployment with `kubectl scale` and watch Argo CD detect `OutOfSync` and restore the Git replica count.
3. **Simulate Bad Commit:** Push an invalid image tag or bad Ingress path to Git.
4. **Roll Back:** Run `git revert HEAD && git push` and verify Argo CD restores the healthy version automatically.

## Section 4: NGINX Ingress Monitoring with Prometheus & Grafana

*Instrumenting the cluster entry point so traffic, errors, and latency are visible in real time.*

### 4.1 Configuring Scrape Targets & ServiceMonitors

For Prometheus to scrape NGINX Ingress metrics automatically, the `ServiceMonitor` resource must carry the exact label selector configured in `kube-prometheus-stack`.

Verifying targets inside the Prometheus UI proves metrics are actually flowing before you spend time building Grafana dashboards.

* **Automatic discovery:** New Ingress replicas are scraped immediately without editing static configs.
* **Zero blind spots:** Confirms every controller Pod reports `UP` in Prometheus targets.
* **Clean metric baseline:** Exposes raw request counters, histograms, and connection gauges.

#### Example

Wire and verify NGINX Ingress scraping in Prometheus:

1. **Check Selector Label:** Inspect `serviceMonitorSelector` inside Prometheus (commonly `release: monitoring`).
2. **Label ServiceMonitor:** Ensure the `ingress-nginx` `ServiceMonitor` includes that matching label.
3. **Inspect Targets:** Port-forward Prometheus (`kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090`) and check **Status -> Targets**.
4. **Run Quick Query:** Query `nginx_ingress_controller_requests` in Prometheus Explore to confirm live series exist.

### 4.2 Building Actionable Grafana Dashboards

Raw PromQL queries are great for debugging, but during an outage you need instant visual clarity.

Focus your NGINX Ingress Grafana dashboard on **five core signals**: HTTP request volume, success rates, response codes (`2xx`/`4xx`/`5xx`), latency percentiles (`p50`/`p95`/`p99`), and active connections.

* **User-impact focus:** Immediately shows whether errors or latency are hitting real traffic.
* **Dynamic filtering:** Template variables (`namespace`, `ingress`, `service`) keep one dashboard reusable.
* **Fast triage:** Highlights regressions within seconds of a bad release or load spike.

#### Example

Build your five-panel NGINX Ingress dashboard in Grafana:

1. **HTTP Requests:** Plot `sum(rate(nginx_ingress_controller_requests[1m]))` to track requests per second.
2. **Success Rate:** Plot non-`5xx` requests divided by total requests as a percentage.
3. **Response Codes:** Break down `sum by (status) (rate(nginx_ingress_controller_requests[1m]))` to spot `4xx`/`5xx` spikes.
4. **Latency & Connections:** Add p50/p95/p99 panels using `nginx_ingress_controller_request_duration_seconds_bucket` and active connections via `nginx_ingress_controller_nginx_process_connections`.

## Section 5: Load Testing & Application Performance Analysis

*Generating realistic concurrency to prove your monitoring stack catches bottlenecks under pressure.*

### 5.1 Simulating 50 Concurrent Clients

A dashboard sitting at zero requests proves nothing. Generating realistic concurrent traffic validates both your Ingress scaling and your observability pipeline.

Using tools like **`k6`**, **`hey`**, or **`wrk`** to simulate **50 concurrent clients** exposes latency curves, connection pooling behavior, and error thresholds cleanly.

* **Repeatable benchmarks:** Produces consistent load profiles (ramp-up, steady state, teardown).
* **Real concurrency testing:** Reveals queueing and thread contention invisible to single `curl` tests.
* **Baseline metrics:** Gives concrete before/after numbers for every optimization.

#### Example

Generate steady traffic with 50 concurrent clients using `k6` (or `hey`):

1. **Define Load Profile:** Target your Ingress URL with `50` virtual users (VUs) for `2m`.
2. **Run Test:** Execute `k6 run --vus 50 --duration 2m loadtest.js` (or `hey -c 50 -z 2m https://<ingress-url>/api`).
3. **Capture Summary:** Save the CLI summary covering throughput (req/s), p95 latency, and non-`2xx` counts.
4. **Keep Client Clean:** Run the load generator from a separate host so client CPU never bottlenecks the test.

### 5.2 Correlating Load with Ingress & Cluster Metrics

Generating load is only half the exercise—the real skill is **reading the system's reaction**. Watch your Grafana dashboard live while the 50 concurrent clients hit the cluster.

Compare NGINX Ingress signals (requests, success rate, status codes, latency, active connections) directly against Pod CPU/memory graphs to pinpoint where saturation begins.

* **Pinpoints bottlenecks:** Separates NGINX saturation from slow application pods or CPU throttling.
* **Validates autoscaling:** Proves whether HPA reacts quickly enough to keep p99 latency flat.
* **Evidence-based tuning:** Replaces guessed CPU/memory limits with measured load data.

#### Example

Analyze performance live during the 50-client test run:

1. **Watch Active Connections:** Confirm active connections climb smoothly toward `50` as clients ramp up.
2. **Inspect Latency Curves:** Check if `p95` and `p99` stay flat or spike sharply under sustained concurrency.
3. **Check Response Codes:** Verify `2xx` success rate holds near `100%` (or investigate any `502`/`504` responses).
4. **Correlate Pod CPU:** Check `kubectl top pods` or Grafana compute panels to see if backend Pods hit CPU limits or restarted.

## Section 6: Troubleshooting Playbook & Interview Defense

*Turning hands-on implementation into crisp, high-signal engineering stories.*

### 6.1 Diagnosing Missing Metrics & Performance Regressions

Even well-designed observability stacks break occasionally. When Grafana shows **"No Data"** or latency spikes unexpectedly, follow a repeatable checklist instead of guessing.

Always trace sequentially: **ServiceMonitor labels -> Prometheus Targets -> Raw PromQL Query -> Grafana Dashboard Variables**.

* **Fast root-cause isolation:** Eliminates blind `helm upgrade` retries during incidents.
* **Clear ownership checks:** Verifies RBAC, namespaces, and readiness probes systematically.
* **Repeatable runbook:** Gives your team one calm triage flow for missing telemetry.

#### Example

Troubleshoot an empty NGINX Ingress dashboard in Grafana:

1. **Check ServiceMonitor Labels:** Run `kubectl get servicemonitor -A --show-labels` and match against Prometheus's `serviceMonitorSelector`.
2. **Verify Prometheus Target:** Open **Status -> Targets** in Prometheus and confirm the `ingress-nginx` job is `UP` (not `0/0`).
3. **Test Raw Metric:** Run `nginx_ingress_controller_requests` in Prometheus directly to verify the metric name and traffic.
4. **Check Grafana Time Range & Datasource:** Confirm the dashboard points to the right Prometheus datasource and covers the load-test time window.

### 6.2 Articulating the Project in Technical Interviews

Hands-on projects stand out in DevOps and SRE interviews when you explain **why** each tool is there and **what** you proved with data.

Frame your implementation as one cohesive story: **Terraform** (infra) -> **Helm** (packaging) -> **Argo CD** (GitOps) -> **NGINX Ingress + Prometheus/Grafana** (observability) -> **50-client load test** (validation).

* **End-to-end ownership:** Shows you can build, ship, monitor, and load-test a complete EKS stack.
* **Data-backed impact:** Replaces vague buzzwords with concrete metrics (requests, success rate, latency, connections).
* **Trade-off maturity:** Explains GitOps drift control, pull-based scraping, and node sizing clearly.

#### Example

Deliver a crisp 60-second interview answer summarizing this EKS project:

1. **State the Foundation:** Mention provisioning AWS EKS and VPC networking cleanly with modular **Terraform**.
2. **Explain Delivery:** Note packaging NGINX Ingress and `kube-prometheus-stack` with **Helm**, then automating syncs and drift protection via **Argo CD**.
3. **Highlight Observability:** Describe exposing Ingress metrics via `ServiceMonitor` and tracking HTTP requests, success rates, response codes, latency, and active connections in **Prometheus and Grafana**.
4. **Close with Validation:** Share how you generated **50 concurrent clients** to stress-test the app, analyze p95/p99 latency under load, and verify system stability.
{% endraw %}
