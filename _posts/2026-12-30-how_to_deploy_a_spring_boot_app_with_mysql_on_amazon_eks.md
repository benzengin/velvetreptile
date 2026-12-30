---
title: "How to Deploy a Spring Boot App with MySQL on Amazon EKS"
date: 2026-12-30 10:28:00 +0100
categories: [DevOps, Kubernetes, AWS]
tags: [spring-boot, mysql, amazon-eks, aws, rds, ecr, docker, vpc, kubernetes]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: AWS Network & Database Foundations](#section-1-aws-network--database-foundations)
  - [1.1 Designing the VPC & Subnet Architecture](#11-designing-the-vpc--subnet-architecture)
    - [Example](#example)
  - [1.2 Provisioning Managed MySQL with Amazon RDS](#12-provisioning-managed-mysql-with-amazon-rds)
    - [Example](#example-1)
- [Section 2: Containerizing Spring Boot & Publishing to ECR](#section-2-containerizing-spring-boot--publishing-to-ecr)
  - [2.1 Dockerizing the Spring Boot Application](#21-dockerizing-the-spring-boot-application)
    - [Example](#example-2)
  - [2.2 Pushing the Image to Amazon ECR](#22-pushing-the-image-to-amazon-ecr)
    - [Example](#example-3)
- [Section 3: Setting Up & Configuring Amazon EKS](#section-3-setting-up--configuring-amazon-eks)
  - [3.1 Provisioning the EKS Cluster & Node Groups](#31-provisioning-the-eks-cluster--node-groups)
    - [Example](#example-4)
  - [3.2 Managing Secrets & Spring Boot Config in Kubernetes](#32-managing-secrets--spring-boot-config-in-kubernetes)
    - [Example](#example-5)
- [Section 4: Deploying & Exposing the Application](#section-4-deploying--exposing-the-application)
  - [4.1 Creating the Kubernetes Deployment & Health Probes](#41-creating-the-kubernetes-deployment--health-probes)
    - [Example](#example-6)
  - [4.2 Exposing the App with an AWS Load Balancer](#42-exposing-the-app-with-an-aws-load-balancer)
    - [Example](#example-7)

---

## Section 1: AWS Network & Database Foundations

*Building a secure, isolated AWS network and managed MySQL database before deploying Kubernetes workloads.*

### 1.1 Designing the VPC & Subnet Architecture

A production EKS cluster should never drop worker nodes and databases into the same public subnet. Separating **public subnets** (for load balancers and NAT gateways) from **private subnets** (for EKS nodes and RDS MySQL) keeps your data tier completely unreachable from the public internet.

* **Network isolation:** Keeps application nodes and MySQL strictly inside private subnets.
* **High availability:** Spans at least two Availability Zones (AZs) so a single zone failure does not take down the app.
* **EKS readiness:** Proper subnet tags allow the AWS Load Balancer Controller to discover subnets automatically.

#### Example

Set up a two-AZ VPC foundation for EKS and RDS:

1. **Create VPC:** Provision a VPC with CIDR `10.0.0.0/16`, DNS support, and DNS hostnames enabled.
2. **Add Subnets:** Create two public subnets (`10.0.1.0/24`, `10.0.2.0/24`) and two private subnets (`10.0.10.0/24`, `10.0.11.0/24`) across two AZs.
3. **Attach Routing:** Attach an Internet Gateway (IGW) to the public route table and a NAT Gateway to the private route table so private nodes can pull images without accepting inbound traffic.
4. **Tag for EKS:** Add `kubernetes.io/role/elb=1` on public subnets and `kubernetes.io/role/internal-elb=1` on private subnets.

### 1.2 Provisioning Managed MySQL with Amazon RDS

Running MySQL directly inside a Kubernetes pod introduces storage complexity, backup risk, and failover headaches. **Amazon RDS for MySQL** offloads patching, automated snapshots, and Multi-AZ failover so Kubernetes only manages your stateless Spring Boot API.

* **Managed durability:** Automated daily backups and point-in-time recovery out of the box.
* **Tight firewall control:** Only EKS worker nodes can reach TCP port `3306`.
* **Clean decoupling:** Scale or restart your Spring Boot pods freely without risking database state.

#### Example

Launch a private RDS MySQL instance reachable only by your EKS cluster:

1. **Create DB Subnet Group:** Group your two private subnets inside RDS.
2. **Configure Security Group:** Create `rds-mysql-sg` with an inbound rule allowing TCP port `3306` *only* from your EKS node security group—never `0.0.0.0/0`.
3. **Provision RDS:** Launch a MySQL 8.0 instance with public access set to **No**, automated backups enabled, and an initial database name (e.g., `appdb`).
4. **Record Endpoint:** Save the generated JDBC endpoint (`appdb.xxxxxx.eu-central-1.rds.amazonaws.com:3306`) for Kubernetes configuration.

---

## Section 2: Containerizing Spring Boot & Publishing to ECR

*Packaging your Java JAR into a lean container image and storing it securely inside AWS.*

### 2.1 Dockerizing the Spring Boot Application

Spring Boot compiles cleanly into an executable JAR via Maven or Gradle. Using a multi-stage `Dockerfile` lets you compile inside a full JDK image and run inside a lightweight JRE image.

* **Smaller images:** Drops the final container size significantly by excluding Maven and source code.
* **Faster pod scheduling:** Smaller images pull onto new EKS nodes much faster during autoscaling.
* **Environment parity:** Runs the exact same JVM flags and Spring profile locally and on EKS.

#### Example

Create a multi-stage `Dockerfile` at the root of your Spring Boot project:

1. **Build Stage:** Use `FROM maven:3.9-eclipse-temurin-17 AS builder`, copy `pom.xml`, run `mvn dependency:go-offline`, then copy `src/` and run `mvn clean package -DskipTests`.
2. **Runtime Stage:** Use `FROM eclipse-temurin:17-jre-alpine`, create a non-root user (`addgroup -S app && adduser -S app -G app`), and set `WORKDIR /app`.
3. **Copy JAR:** Use `COPY --from=builder /app/target/*.jar app.jar` and switch to `USER app`.
4. **Verify Locally:** Add `EXPOSE 8080` and `ENTRYPOINT ["java", "-jar", "app.jar"]`, then test with `docker build -t spring-eks-app:1.0.0 .`.

### 2.2 Pushing the Image to Amazon ECR

**Amazon Elastic Container Registry (ECR)** is tightly integrated with AWS IAM, allowing EKS worker nodes to pull private images seamlessly without managing static Docker Hub passwords.

* **Private by default:** Keeps proprietary business logic locked inside your AWS account.
* **Low-latency pulls:** Transfers image layers over the internal AWS network within the same region.
* **Built-in scanning:** Flags vulnerable OS packages and Java libraries automatically on push.

#### Example

Create an ECR repository and push your tagged Spring Boot image:

1. **Create Repository:** Run `aws ecr create-repository --repository-name spring-eks-app --region eu-central-1`.
2. **Authenticate Docker:** Pipe the temporary ECR login token into Docker:
   `aws ecr get-login-password --region eu-central-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.eu-central-1.amazonaws.com`.
3. **Tag Image:** Run `docker tag spring-eks-app:1.0.0 <account-id>.dkr.ecr.eu-central-1.amazonaws.com/spring-eks-app:1.0.0`.
4. **Push Release:** Run `docker push <account-id>.dkr.ecr.eu-central-1.amazonaws.com/spring-eks-app:1.0.0` and verify it appears in the ECR console.

---

## Section 3: Setting Up & Configuring Amazon EKS

*Provisioning your managed Kubernetes control plane and injecting database credentials safely.*

### 3.1 Provisioning the EKS Cluster & Node Groups

**Amazon EKS** manages the Kubernetes control plane (API server, etcd, scheduler) across multiple AZs while **managed node groups** run your EC2 worker instances inside the private subnets you created earlier.

* **Zero control-plane ops:** AWS patches and scales Kubernetes master nodes automatically.
* **IAM integration:** Connects AWS permissions directly to Kubernetes nodes and service accounts.
* **Elastic compute:** Easily scales worker node counts up or down with traffic.

#### Example

Provision an EKS cluster and connect `kubectl` locally:

1. **Create Cluster:** Use `eksctl create cluster` or Terraform to deploy an EKS cluster inside your private subnets with a managed node group (e.g., 2x `t3.medium` instances).
2. **Update Kubeconfig:** Run `aws eks update-kubeconfig --region eu-central-1 --name my-spring-eks`.
3. **Verify Nodes:** Run `kubectl get nodes` and confirm all worker nodes report `Ready`.
4. **Allow RDS Traffic:** Ensure the RDS security group permits inbound port `3306` from the EKS node group's security group ID.

### 3.2 Managing Secrets & Spring Boot Config in Kubernetes

Hardcoding database passwords or JDBC URLs inside `application.properties` forces a rebuild every time credentials rotate. Kubernetes separates non-sensitive configuration (`ConfigMap`) from credentials (`Secret`) and injects them as environment variables at runtime.

* **Zero secrets in Git:** Keeps production MySQL passwords out of source repositories and Docker layers.
* **Clean Spring mapping:** Spring Boot automatically maps `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` to `DataSource` settings.
* **Easy updates:** Change configuration without recompiling the JAR.

#### Example

Create a dedicated namespace, `ConfigMap`, and `Secret` for your Spring Boot app:

1. **Create Namespace:** Run `kubectl create namespace spring-app`.
2. **Create ConfigMap:** Store non-sensitive settings (`SPRING_PROFILES_ACTIVE=prod` and `SPRING_DATASOURCE_URL=jdbc:mysql://<rds-endpoint>:3306/appdb`).
3. **Create Secret:** Run `kubectl create secret generic mysql-creds -n spring-app --from-literal=username=admin --from-literal=password='<strong-password>'`.
4. **Verify Objects:** Run `kubectl get cm,secret -n spring-app` to confirm both exist cleanly.

---

## Section 4: Deploying & Exposing the Application

*Running resilient Spring Boot replicas inside EKS and routing public HTTPS traffic through an AWS Load Balancer.*

### 4.1 Creating the Kubernetes Deployment & Health Probes

A **Deployment** keeps the desired number of Spring Boot replicas running across your cluster. Pairing it with **Spring Boot Actuator** readiness and liveness probes ensures Kubernetes never sends traffic to a pod that is still booting or has lost its MySQL connection.

* **Zero-downtime rollouts:** Replaces pods incrementally during new releases.
* **Self-healing:** Restarts frozen containers automatically when liveness probes fail.
* **Smart traffic routing:** Holds back user requests until `/actuator/health/readiness` returns `UP`.

#### Example

Deploy two replicas of your Spring Boot image into EKS:

1. **Write `deployment.yaml`:** Reference your exact ECR image URI, set `replicas: 2`, and expose `containerPort: 8080`.
2. **Inject Env Vars:** Use `envFrom` to load your `ConfigMap` and `valueFrom.secretKeyRef` to inject MySQL username and password from `mysql-creds`.
3. **Configure Probes & Resources:** Add `readinessProbe` pointing to `/actuator/health/readiness` (with `initialDelaySeconds: 30` for JVM startup) and define CPU/memory `requests` and `limits`.
4. **Apply & Watch:** Run `kubectl apply -f deployment.yaml -n spring-app` and verify with `kubectl rollout status deployment/spring-eks-app -n spring-app`.

### 4.2 Exposing the App with an AWS Load Balancer

Pods inside EKS have ephemeral internal IPs. Exposing the deployment via a Kubernetes `Service` of type `LoadBalancer` (or an `Ingress` backed by the AWS Load Balancer Controller) provisions a managed AWS Load Balancer that forwards public traffic cleanly to healthy pods.

* **Stable public endpoint:** Gives users a single DNS name even as pods restart or scale.
* **Automated target registration:** AWS automatically adds and removes healthy pod IPs from the target group.
* **Production ready:** Pairs cleanly with Route 53 custom domains and AWS ACM TLS certificates.

#### Example

Expose your Spring Boot API to the internet and verify end-to-end database connectivity:

1. **Create `service.yaml`:** Define a `Service` in namespace `spring-app` with `type: LoadBalancer`, selector matching your Deployment label, `port: 80`, and `targetPort: 8080`.
2. **Apply Service:** Run `kubectl apply -f service.yaml -n spring-app`.
3. **Retrieve DNS Name:** Run `kubectl get svc -n spring-app -w` until the `EXTERNAL-IP` displays your provisioned AWS Load Balancer DNS hostname.
4. **Run Smoke Test:** Send a request via `curl http://<aws-lb-dns>/actuator/health` and execute a sample CRUD endpoint to confirm Spring Boot reads and writes to RDS MySQL cleanly.
{% endraw %}
