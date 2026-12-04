---
title: "Mastering L1 & L2 Interviews: Platform Engineering, Kubernetes & Public Sector"
date: 2026-12-04 10:00:00 +0100
categories: [Tech, Career]
---

Preparing for a technical interview in the German public sector can be challenging. It’s not just about knowing Kubernetes – it’s about understanding security clearances (SÜ2), working with legacy systems, and proving that you can take over an existing platform safely.

I have an upcoming interview for a Platform Engineering role at a global IT service provider. To prepare, I’ve compiled this comprehensive guide covering both the **L1 (Screening)** and **L2 (Technical Deep-Dive)** phases, focusing on DevOps, Kubernetes, OpenShift, and the specific requirements of the public sector.

---

## Part 1: L1 Interview – The Screening Phase
*The L1 interview is usually 30 minutes and focuses on your background, availability, and high-level technical fit.*

### 1. Tell me about yourself and your experience.
**Answer:** I am a Senior DevOps & Cloud Engineer with over 25 years of IT experience and 13 years specializing in DevOps and Cloud Transformation. My core focus is on Kubernetes, OpenShift, and Infrastructure as Code using Terraform and Ansible. I have worked in highly regulated environments like Credit Suisse in Zürich, where I architected a large-scale AKS platform for 60,000+ users.

### 2. Why are you interested in this specific role?
**Answer:** I am looking for a role that combines high-level architecture with hands-on platform engineering. The opportunity to manage Kubernetes and OpenShift environments for a public sector client perfectly aligns with my skills in automation, security, and platform stability. The global scale and focus on digital transformation of the hiring company are also very appealing.

### 3. What are your salary expectations?
**Answer:** Based on my experience and the current market for Senior DevOps/Platform Engineers in Germany, I am looking for a salary in the range of [Insert your actual desired range, e.g., 85k - 95k EUR]. I am open to discussing the total package, including benefits and remote work arrangements.

### 4. Are you willing to undergo the SÜ2 security clearance?
**Answer:** Yes, I am fully willing to undergo the SÜ2 process. I want to be transparent: my parents live in Turkey, which might extend the review process. However, I am fully committed to complying with all security requirements and have experience working in highly regulated environments.

---

## Part 2: L2 Interview – The Technical Deep-Dive
*The L2 interview is longer and focuses on architecture, troubleshooting, and how you handle complex scenarios.*

### 5. What is the difference between Vanilla Kubernetes and Red Hat OpenShift?
**Answer:** Vanilla Kubernetes is the open-source orchestrator. OpenShift is an enterprise-grade distribution by Red Hat built on top of Kubernetes. It includes additional features like an integrated CI/CD pipeline (Tekton), an internal image registry (Harbor/Quay), built-in monitoring (Prometheus/Grafana), and stricter security defaults (e.g., running containers as non-root by default). For the public sector, OpenShift is often preferred because it offers enterprise support and better out-of-the-box security compliance.

### 6. What is the difference between a Deployment and a StatefulSet?
**Answer:** A Deployment is used for stateless applications (like a web frontend). Pods are interchangeable, and there is no guarantee about which pod is which. A StatefulSet is used for stateful applications (like databases). It guarantees a stable, unique network identity for each pod (e.g., `db-0`, `db-1`) and ensures that storage volumes are persistent and bound to the specific pod.

### 7. How does the Kubernetes Scheduler work?
**Answer:** The Scheduler is responsible for assigning pods to nodes. It evaluates the resource requests (CPU/Memory) and applies constraints like node affinity, taints and tolerations, and topology spread constraints to find the best fit.

### 8. What happens when you run `kubectl apply -f deployment.yaml`?
**Answer:** `kubectl` sends the YAML to the Kubernetes API server. The API server validates the request, applies the configuration to etcd (the cluster's database), and notifies the relevant controllers. The Deployment controller then creates a ReplicaSet, which in turn creates the required Pods. The Scheduler then assigns those Pods to available nodes.

### 9. How do you handle a Pod that is in `CrashLoopBackOff`?
**Answer:** I follow a systematic approach:
1. Check the exit code (`kubectl describe pod`). Exit code 137 means OOMKilled (memory limit hit).
2. Check the previous logs (`kubectl logs --previous`).
3. Verify resource limits and liveness/readiness probes.
4. If necessary, I reproduce the issue locally to find the root cause.

### 10. How do you troubleshoot a Pod that is stuck in `Pending`?
**Answer:** A `Pending` pod means the Scheduler cannot find a suitable node. I check:
1. `kubectl describe pod` for events (e.g., `Insufficient CPU/Memory`).
2. Node status (`kubectl get nodes`) to see if all nodes are `Ready`.
3. Taints and Tolerations (is the node tainted, and does the pod have the matching toleration?).
4. Node Affinity / Anti-Affinity rules.

### 11. How do you automate infrastructure provisioning with Terraform?
**Answer:** I use Terraform to define Infrastructure as Code (IaC). I structure the code into reusable modules (e.g., for VPCs, EKS clusters, or databases). The state is stored remotely (e.g., in an S3 bucket with DynamoDB locking) to allow team collaboration. In the pipeline, I run `terraform plan` for review and `terraform apply` for deployment.

### 12. What is GitOps and how does it work with Kubernetes?
**Answer:** GitOps is a paradigm where Git is the single source of truth for the desired state of the infrastructure. Tools like ArgoCD or Flux continuously monitor the Git repository. When a change is merged, the tool automatically syncs the cluster state to match the Git state. This provides auditability, reproducibility, and easy rollbacks.

### 13. How do you ensure a smooth handover when taking over an existing platform?
**Answer:** I follow a structured approach:
1. Review existing documentation and architecture diagrams.
2. Conduct a knowledge transfer with the departing team member (pairing, shadowing).
3. Document all processes, runbooks, and known issues.
4. Verify the setup by doing a dry-run of common operations (e.g., a rolling update) in a staging environment before touching production.

### 14. Which tools do you use for monitoring a Kubernetes cluster?
**Answer:** The standard stack is Prometheus for metrics collection and Grafana for visualization. For logging, I use the ELK stack (Elasticsearch, Logstash, Kibana) or Loki. In an OpenShift environment, these are often built-in.

### 15. What is Harbor and why is it used?
**Answer:** Harbor is an open-source container registry that stores and distributes Docker images and Helm charts. It provides features like vulnerability scanning, image signing, and role-based access control (RBAC), which are essential for supply chain security.

### 16. Tell me about a time you had to troubleshoot a complex Kubernetes issue.
**Answer:** (STAR Method)
*   **Situation:** At a previous client, a critical pod was in `CrashLoopBackOff`.
*   **Task:** I needed to find the root cause quickly.
*   **Action:** I checked the logs (`kubectl logs --previous`), analyzed the exit code (OOMKilled), and reviewed the resource limits.
*   **Result:** I increased the memory limit, and the application stabilized immediately, preventing a major outage.

---

## My Key Takeaway
Interviews in the public sector are as much about trust and reliability as they are about technical skills. Being transparent about the SÜ2 process and demonstrating a structured approach to operations (documentation, handover, troubleshooting) is just as important as knowing the difference between a Pod and a Deployment.
