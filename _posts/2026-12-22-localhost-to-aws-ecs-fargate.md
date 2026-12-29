---
title: "From Localhost to AWS ECS Fargate: Building a Complete Deployment"
description: "A practical, step-by-step guide to deploying a Go API to AWS using Docker, Amazon ECR, Terraform, ECS Fargate, CloudWatch, an Application Load Balancer, HTTPS, Route 53, and GitHub Actions."
date: 2026-12-21 08:40:00 +0100
categories: [Cloud, AWS, DevOps]
tags: [aws, docker, terraform, ecs, fargate, ecr, golang, cloudwatch, github-actions, cicd]
---
{% raw %}

# From Localhost to AWS ECS Fargate: Building a Complete Deployment 🚀

What does it actually take to move an application from a local development environment into a working cloud deployment?

Writing an application is only one part of the process. A production deployment also requires containerization, image storage, networking, infrastructure provisioning, identity and access management, monitoring, and a reliable release process.

In this practical project, we will take a small Go application called **Scribble API** and move it from localhost to Amazon ECS Fargate.

The objective is not simply to make the application run in AWS. We want to understand how the different components work together, why each component is necessary, and how to troubleshoot the system when something goes wrong.

By the end, we will have a deployment architecture that can be extended for real-world workloads.

## 1. Understanding the Deployment Architecture

Before writing infrastructure code, we should understand the responsibilities of the individual components.

A common mistake in cloud deployments is treating every AWS service as an isolated technology. In reality, each service solves a specific problem and participates in a larger deployment workflow.

### 1.1 The Technologies Behind the Deployment

Our architecture uses the following technologies:

- **Go:** Implements the application and its HTTP API endpoints, including a health endpoint.
- **Docker:** Packages the application and its runtime dependencies into a portable container image.
- **Amazon ECR:** Stores the container image in a private registry.
- **Terraform:** Provisions and manages the AWS infrastructure as code.
- **Amazon ECS:** Orchestrates the deployment and lifecycle of the containers.
- **AWS Fargate:** Provides serverless container compute without requiring us to manage EC2 instances.
- **Application Load Balancer:** Receives incoming HTTP/HTTPS traffic and forwards requests to healthy application tasks.
- **AWS Certificate Manager:** Provides the TLS certificate used by the load balancer.
- **Amazon Route 53:** Connects a domain name to the load balancer.
- **Amazon CloudWatch:** Collects application logs and infrastructure metrics.
- **GitHub Actions:** Automates testing, image building, publishing, and application deployment.

The important distinction is that these components have different responsibilities.

ECR stores the image. ECS manages the application deployment. Fargate supplies the compute capacity. Terraform provisions the infrastructure that connects everything together.

### Example: Understanding the Deployment Workflow

Imagine that a developer changes an API endpoint and pushes the updated source code to GitHub.

The deployment workflow looks like this:

1. GitHub receives the code change.
2. GitHub Actions checks out the repository and runs the tests.
3. Docker builds a new container image.
4. The image is pushed to Amazon ECR.
5. ECS receives a new task definition revision referencing the image.
6. ECS starts replacement tasks using Fargate.
7. The Application Load Balancer performs health checks.
8. Traffic is directed to healthy tasks.
9. CloudWatch collects application logs and operational metrics.

This separation of responsibilities makes the architecture easier to understand, maintain, and troubleshoot.

## 2. Preparing the Go Application

Our starting point is a small Go application that exposes an HTTP API.

The application should be simple enough to understand but realistic enough to demonstrate the requirements of a cloud deployment.

A cloud-hosted application needs more than a working endpoint. It should also expose a health endpoint, listen on a configurable port, handle termination signals, and produce useful logs.

### 2.1 Creating the Application Structure

Start by creating a project directory:

```bash
mkdir scribble-api
cd scribble-api

go mod init github.com/example/scribble-api
```

Create the following structure:

```text
scribble-api/
├── main.go
├── go.mod
├── Dockerfile
├── .dockerignore
└── README.md
```

The application will expose two endpoints:

- `/`: Returns a simple API response.
- `/health`: Indicates whether the application is running.

We will use environment variables to configure the listening port. This avoids hardcoding deployment-specific settings into the application.

### Example: Building the HTTP API

Create `main.go`:

```go
package main

import (
    "context"
    "encoding/json"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    mux := http.NewServeMux()

    mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        response := map[string]string{
            "message": "Scribble API is running!",
        }

        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(response)
    })

    mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("healthy"))
    })

    server := &http.Server{
        Addr:              ":" + port,
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
    }

    go func() {
        log.Printf("Starting Scribble API on port %s", port)

        if err := server.ListenAndServe(); err != nil &&
            err != http.ErrServerClosed {
            log.Fatalf("HTTP server failed: %v", err)
        }
    }()

    stop := make(chan os.Signal, 1)
    signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)
    <-stop

    log.Println("Shutting down application")

    ctx, cancel := context.WithTimeout(
        context.Background(),
        10*time.Second,
    )
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Printf("Graceful shutdown failed: %v", err)
    }
}
```

Run the application:

```bash
go run main.go
```

Test the API:

```bash
curl http://localhost:8080/
curl http://localhost:8080/health
```

Expected responses:

```json
{
  "message": "Scribble API is running!"
}
```

The health endpoint should return:

```text
healthy
```

**Why does this matter?**

The health endpoint gives infrastructure components a way to determine whether the application is responding.

The graceful shutdown logic is equally important. When ECS replaces a task during a deployment or scaling event, the application should have an opportunity to finish existing requests and shut down cleanly.

### 2.2 Preparing the Application for Cloud Deployment

An application should not depend on assumptions about its execution environment.

For example, the port should be configurable, logs should be written to standard output, and the application should not require files from the developer's local machine.

For our project, we will use:

| Setting | Value |
|---|---|
| Application | Scribble API |
| Language | Go |
| Default port | 8080 |
| Main endpoint | `/` |
| Health endpoint | `/health` |
| Log destination | Standard output |
| Runtime | Linux container |

### Example: Testing Application Behaviour

Before moving to Docker, test the application under a few different conditions.

1. Start the application with the default port.
2. Request `/` and verify the JSON response.
3. Request `/health` and verify the HTTP status code.
4. Stop the application using `Ctrl+C`.
5. Start it again with a custom port.

```bash
PORT=9090 go run main.go
```

Test the new port:

```bash
curl http://localhost:9090/health
```

This confirms that the application is not tied to a specific local environment.

## 3. Containerizing the Application with Docker

The next step is to package the Go application into a container image.

Docker provides a consistent execution environment. Instead of configuring Go and its dependencies on every target machine, we build the application once and distribute the resulting image.

For this project, we will use a multi-stage Docker build.

### 3.1 Understanding Multi-Stage Builds

A multi-stage build separates the compilation environment from the final runtime environment.

The first stage contains the Go compiler and builds the application. The second stage contains only the compiled binary and the minimum runtime components required to execute it.

This approach provides several benefits:

- Smaller container images.
- Reduced attack surface.
- No need to include the Go compiler in production.
- More predictable deployment behaviour.

### Example: Creating the Dockerfile

Create a file named `Dockerfile`:

```dockerfile
# Build stage
FROM golang:1.24-alpine AS builder

WORKDIR /app

COPY go.mod ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux \
    go build -trimpath -o scribble-api .

# Runtime stage
FROM alpine:3.21

RUN addgroup -S app && adduser -S app -G app

WORKDIR /app

COPY --from=builder /app/scribble-api .

USER app

EXPOSE 8080

ENTRYPOINT ["./scribble-api"]
```

The example uses pinned major/minor image tags. For production, select currently supported patch versions and pin trusted image digests where appropriate.

Create `.dockerignore`:

```text
.git
.github
README.md
*.log
.env
```

Build the image:

```bash
docker build -t scribble-api:local .
```

Run the container:

```bash
docker run -d \
  --name scribble-api \
  -p 8080:8080 \
  scribble-api:local
```

Test the application:

```bash
curl http://localhost:8080/health
```

Inspect the container logs:

```bash
docker logs scribble-api
```

Stop the container:

```bash
docker stop scribble-api
docker rm scribble-api
```

### 3.2 Testing the Container Before Deployment

A successful Docker build does not automatically mean that the application is ready for production.

We should verify that the container starts, responds to requests, and behaves correctly when stopped.

### Example: Performing a Local Container Test

Follow this workflow:

1. Build the image.
2. Start a container.
3. Check that the container is running.
4. Test the health endpoint.
5. Inspect the logs.
6. Stop the container and verify that it exits cleanly.

Useful commands:

```bash
docker ps
docker inspect scribble-api
docker logs scribble-api
docker stats scribble-api
```

At this point, we have a portable application image.

The next challenge is making that image available to AWS.

## 4. Publishing the Image to Amazon ECR

Amazon Elastic Container Registry (ECR) is a managed container image registry.

It provides a private location where we can store Docker and OCI-compatible images. Amazon ECS can then retrieve those images when it starts application tasks.

It is important to understand that ECR does not run containers. It stores the images that ECS and other container platforms use.

### 4.1 Creating an ECR Repository

An ECR repository is a logical location for storing the images belonging to an application.

For this project, we will create a repository named:

```text
scribble-api
```

Authenticate to AWS:

```bash
aws sts get-caller-identity
```

Set the required variables:

```bash
AWS_REGION="eu-central-1"
AWS_ACCOUNT_ID="123456789012"
ECR_REPOSITORY="scribble-api"
```

Replace the account ID with your actual AWS account ID.

Create the repository:

```bash
aws ecr create-repository \
  --repository-name "$ECR_REPOSITORY" \
  --region "$AWS_REGION"
```

For a production environment, configure image scanning, encryption, repository policies, and lifecycle rules according to your security requirements.

### 4.2 Authenticating Docker and Publishing the Image

ECR requires authentication before Docker can push an image.

Authenticate:

```bash
aws ecr get-login-password \
  --region "$AWS_REGION" \
  | docker login \
      --username AWS \
      --password-stdin \
      "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
```

Tag the image:

```bash
IMAGE_URI="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY"

docker tag scribble-api:local "$IMAGE_URI:v1"
```

Push it:

```bash
docker push "$IMAGE_URI:v1"
```

Verify the image:

```bash
aws ecr describe-images \
  --repository-name "$ECR_REPOSITORY" \
  --region "$AWS_REGION"
```

### Example: Understanding the Image Publishing Workflow

Imagine that a developer releases version `v1.1.0`.

1. The source code is updated.
2. Docker builds a new image.
3. The image receives a unique version tag.
4. Docker authenticates against ECR.
5. The image is pushed to the repository.
6. The image becomes available for ECS deployments.

Use immutable release identifiers, such as Git commit SHAs or version numbers, rather than relying exclusively on the `latest` tag.

For example:

```text
scribble-api:1.1.0
scribble-api:1.1.1
scribble-api:9f31c2a
```

This makes deployments easier to reproduce and roll back.

## 5. Provisioning AWS Infrastructure with Terraform

Now that the application image is stored in ECR, we need infrastructure capable of running it.

Terraform allows us to describe infrastructure using configuration files instead of manually creating resources through the AWS Console.

This makes infrastructure repeatable, reviewable, and version-controlled.

### 5.1 Designing the AWS Network

Our deployment requires a Virtual Private Cloud (VPC).

The VPC provides an isolated network environment for the application.

A sensible starting architecture uses:

- One VPC.
- Two public subnets in separate Availability Zones.
- Two private subnets in separate Availability Zones.
- An Internet Gateway.
- A NAT Gateway or another suitable outbound connectivity design.
- Security groups controlling network access.

The Application Load Balancer will be placed in public subnets.

The ECS Fargate tasks will run in private subnets.

This prevents direct public access to the application containers.

**Important:** Private Fargate tasks still need a route to retrieve images and communicate with required AWS services. This can be provided through NAT or appropriate VPC endpoints, depending on the architecture.

### Example: Understanding the Network Flow

A user requests:

```text
https://api.example.com
```

The request follows this path:

1. Route 53 resolves the domain name.
2. The request reaches the public Application Load Balancer.
3. The load balancer terminates the HTTPS connection.
4. The request is forwarded to a healthy ECS task.
5. The application processes the request.
6. The response travels back through the load balancer.

The ECS task itself does not need a public IP address.

### 5.2 Creating the Terraform Project Structure

Create an infrastructure directory:

```text
scribble-api/
├── main.go
├── go.mod
├── Dockerfile
├── .dockerignore
└── infrastructure/
    ├── versions.tf
    ├── providers.tf
    ├── variables.tf
    ├── network.tf
    ├── security.tf
    ├── ecr.tf
    ├── iam.tf
    ├── ecs.tf
    ├── alb.tf
    ├── logging.tf
    └── outputs.tf
```

This structure separates infrastructure responsibilities.

For a larger environment, these files can evolve into reusable Terraform modules.

### Example: Configuring the Terraform Provider

Create `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

The version constraint is an example. In a real repository, select a provider version that has been tested with your configuration and commit the dependency lock file.

Create `providers.tf`:

```hcl
provider "aws" {
  region = var.aws_region
}
```

Create `variables.tf`:

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "eu-central-1"
}

variable "project_name" {
  description = "Project identifier"
  type        = string
  default     = "scribble-api"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "vpc_cidr" {
  description = "VPC address range"
  type        = string
  default     = "10.0.0.0/16"
}
```

### 5.3 Provisioning the VPC and Subnets

The VPC is the foundation of the deployment network.

You can implement the network using individual Terraform resources or a maintained community module. The important part is understanding the resulting routing and security model.

A simplified module-based example:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "${var.project_name}-${var.environment}"

  cidr = var.vpc_cidr

  azs = ["eu-central-1a", "eu-central-1b"]

  public_subnets = [
    "10.0.1.0/24",
    "10.0.2.0/24"
  ]

  private_subnets = [
    "10.0.11.0/24",
    "10.0.12.0/24"
  ]

  enable_nat_gateway = true
  single_nat_gateway = true

  enable_dns_hostnames = true
  enable_dns_support   = true
}
```

This is a development-oriented example. A single NAT Gateway reduces cost but creates an Availability Zone dependency. A production architecture may use a NAT Gateway per Availability Zone or VPC endpoints where appropriate.

### Example: Verifying the Network

After provisioning, inspect the VPC and subnet configuration.

```bash
aws ec2 describe-vpcs \
  --filters "Name=tag:Name,Values=scribble-api-dev"
```

Check the route tables:

```bash
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=<VPC_ID>"
```

Verify that:

1. Public subnets route internet-bound traffic through the Internet Gateway.
2. Private subnets use the intended outbound connectivity mechanism.
3. The load balancer is associated with public subnets.
4. ECS tasks are associated with private subnets.

Understanding routing is essential when troubleshooting containers that cannot pull images or reach external services.

## 6. Configuring IAM and Security Groups

Networking determines where traffic can travel. IAM determines which AWS resources a component can access.

These are two different security mechanisms, and both are necessary.

### 6.1 Understanding ECS IAM Roles

ECS deployments commonly involve two distinct IAM roles.

**Task execution role**

This role is used by the ECS/Fargate infrastructure to perform tasks such as:

- Pulling container images from ECR.
- Sending container logs to CloudWatch.
- Retrieving supported secrets during task startup.

**Task role**

This role provides AWS permissions to the application running inside the container.

For example, if the Go application needs to read an object from S3, that permission belongs to the task role.

The application should not receive broad administrative permissions.

### Example: Creating the Task Execution Role

A simplified Terraform example:

```hcl
resource "aws_iam_role" "ecs_execution" {
  name = "${var.project_name}-execution-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Service = "ecs-tasks.amazonaws.com"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ecs_execution" {
  role = aws_iam_role.ecs_execution.name

  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}
```

This attaches the AWS-managed execution policy. Review its permissions and use a narrower custom policy where your security requirements demand it.

Create a separate task role for the application, even if it initially has no additional permissions.

### 6.2 Restricting Network Access with Security Groups

Security groups act as stateful virtual firewalls.

We will create two main security groups:

- **ALB security group:** Accepts inbound HTTP/HTTPS traffic.
- **ECS task security group:** Accepts application traffic only from the ALB security group.

The intended network policy is:

| Component | Direction | Port | Source |
|---|---|---:|---|
| ALB | Inbound | 443 | Internet |
| ALB | Inbound | 80 | Internet |
| ECS tasks | Inbound | 8080 | ALB security group |
| ECS tasks | Outbound | Required destinations | According to policy |

### Example: Creating the ECS Security Group

```hcl
resource "aws_security_group" "ecs_tasks" {
  name        = "${var.project_name}-ecs-tasks"
  description = "Allow traffic from the ALB"
  vpc_id      = module.vpc.vpc_id

  ingress {
    description     = "Application traffic from ALB"
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

The ALB security group must allow inbound HTTPS and, if redirecting HTTP to HTTPS, inbound HTTP.

Its outbound rules should permit traffic to the ECS task security group on port `8080`.

### Example: Testing the Security Model

Once the infrastructure is deployed:

1. Confirm that the ALB is reachable publicly.
2. Confirm that the ECS task has no public IP address.
3. Verify that the ECS security group accepts traffic from the ALB security group.
4. Check that direct internet access to the task is not possible.
5. Verify that the application is reachable through the load balancer.

The goal is to expose the application without exposing the underlying container directly.

## 7. Deploying the Application to Amazon ECS Fargate

We now have the basic infrastructure components.

The next step is to configure ECS to run the container.

Amazon ECS uses three important concepts:

- **Cluster:** A logical grouping for ECS services and tasks.
- **Task definition:** A blueprint describing how containers should run.
- **Service:** Maintains the desired number of running tasks and manages their lifecycle.

Fargate supplies the compute environment for those tasks.

### 7.1 Creating an ECS Cluster

The ECS cluster provides a logical home for our application services.

A simplified Terraform resource:

```hcl
resource "aws_ecs_cluster" "main" {
  name = "${var.project_name}-${var.environment}"
}
```

For this project, we will use the Fargate launch type. We do not need to create or manage EC2 instances.

### 7.2 Defining the ECS Task

The task definition describes:

- Container image.
- CPU and memory allocation.
- Application port.
- IAM roles.
- Logging configuration.
- Health check.
- Environment variables.

A simplified Terraform example:

```hcl
resource "aws_ecs_task_definition" "app" {
  family                   = var.project_name
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]

  cpu    = "256"
  memory = "512"

  execution_role_arn = aws_iam_role.ecs_execution.arn
  task_role_arn      = aws_iam_role.ecs_task.arn

  container_definitions = jsonencode([
    {
      name      = "scribble-api"
      image     = "${aws_ecr_repository.app.repository_url}:v1"
      essential = true

      portMappings = [{
        containerPort = 8080
        protocol      = "tcp"
      }]

      environment = [{
        name  = "PORT"
        value = "8080"
      }]

      logConfiguration = {
        logDriver = "awslogs"

        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.app.name
          "awslogs-region"        = var.aws_region
          "awslogs-stream-prefix" = "ecs"
        }
      }
    }
  ])
}
```

This example assumes the ECR image already exists and that the referenced Terraform resources are defined elsewhere in the project.

In a production task definition, configure a container health check as well. ECS does not automatically use a Dockerfile health check unless the health check is represented in the task definition.

### 7.3 Creating the ECS Service

An ECS service maintains the desired number of application tasks.

For example, if the desired count is two, ECS attempts to keep two tasks running.

A simplified service configuration:

```hcl
resource "aws_ecs_service" "app" {
  name            = "${var.project_name}-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn

  desired_count = 2
  launch_type   = "FARGATE"

  network_configuration {
    subnets          = module.vpc.private_subnets
    security_groups  = [aws_security_group.ecs_tasks.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = "scribble-api"
    container_port   = 8080
  }

  depends_on = [
    aws_lb_listener.https
  ]
}
```

The load balancer and target group must be defined before this service can be created.

For a first deployment, you can initially set `desired_count = 0`, publish the image, and then increase the desired count to start the application.

### Example: Deploying the First ECS Task

The deployment workflow is:

1. Create the ECR repository.
2. Build the Docker image.
3. Push the image to ECR.
4. Create the ECS cluster.
5. Register the task definition.
6. Create the ECS service.
7. Wait for the service to become stable.
8. Verify the running task.

Useful commands:

```bash
aws ecs list-clusters
```

```bash
aws ecs list-services \
  --cluster scribble-api-dev
```

```bash
aws ecs describe-services \
  --cluster scribble-api-dev \
  --services scribble-api-service
```

Inspect running tasks:

```bash
aws ecs list-tasks \
  --cluster scribble-api-dev \
  --service-name scribble-api-service
```

If the task fails to start, inspect its stopped reason and the ECS service events before changing the infrastructure.

## 8. Exposing the Application with an Application Load Balancer

Our application is running inside private subnets.

We now need a controlled entry point for external users.

An Application Load Balancer (ALB) operates at the application layer and can route HTTP/HTTPS requests to registered targets.

For ECS Fargate services using `awsvpc` networking, the target group should use the `ip` target type.

### 8.1 Creating the Target Group

The target group defines where the load balancer forwards application traffic.

Our application listens on port `8080`, so the target group will use that port.

The health check will call:

```text
/health
```

A successful response indicates that the application is ready to receive traffic.

### Example: Configuring the Target Group

```hcl
resource "aws_lb_target_group" "app" {
  name        = "scribble-api-tg"
  port        = 8080
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = module.vpc.vpc_id

  health_check {
    enabled             = true
    path                = "/health"
    protocol            = "HTTP"
    matcher             = "200"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}
```

The ALB uses this health check to determine whether a target should receive traffic.

### 8.2 Creating the Load Balancer

The load balancer is placed in public subnets.

A simplified example:

```hcl
resource "aws_lb" "app" {
  name               = "scribble-api-alb"
  internal           = false
  load_balancer_type = "application"

  subnets         = module.vpc.public_subnets
  security_groups = [aws_security_group.alb.id]
}
```

An HTTP listener can redirect requests to HTTPS:

```hcl
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"

    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}
```

The HTTPS listener will be configured in the next section.

### Example: Verifying Load Balancer Health

After deploying the ECS service, inspect the target group:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <TARGET_GROUP_ARN>
```

A healthy target should report:

```text
State: healthy
```

If the target is unhealthy, investigate:

- Whether the application is listening on port `8080`.
- Whether `/health` returns HTTP `200`.
- Whether the ECS security group allows traffic from the ALB.
- Whether the target group uses the correct target type.
- Whether the container starts successfully.

A running ECS task is not necessarily a healthy application.

## 9. Enabling HTTPS with AWS Certificate Manager

HTTP traffic is not encrypted.

For a public application, we should use HTTPS to protect data while it travels between clients and the load balancer.

AWS Certificate Manager (ACM) provides managed TLS certificates that can be associated with an Application Load Balancer.

### 9.1 Requesting a TLS Certificate

Before requesting a certificate, you need a domain name that you control.

For example:

```text
example.com
api.example.com
```

Request a certificate in the same AWS Region as the Application Load Balancer.

For this project, we use:

```text
eu-central-1
```

A simplified Terraform example:

```hcl
resource "aws_acm_certificate" "app" {
  domain_name       = "api.example.com"
  validation_method = "DNS"

  lifecycle {
    create_before_destroy = true
  }
}
```

ACM will provide DNS validation records.

You must publish the required validation records in the domain's DNS zone before the certificate can become issued.

### 9.2 Configuring the HTTPS Listener

Once the certificate is issued, configure the ALB listener.

```hcl
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.app.arn

  port            = 443
  protocol        = "HTTPS"
  certificate_arn = aws_acm_certificate.app.arn

  ssl_policy = "ELBSecurityPolicy-TLS13-1-2-2021-06"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

Choose a TLS security policy that satisfies your organization's security requirements and supported client compatibility.

### Example: Testing HTTPS

After the certificate is issued and the listener is active:

```bash
curl -I https://api.example.com
```

Verify that:

1. The DNS name resolves.
2. The certificate is valid.
3. The certificate matches the requested domain.
4. The HTTPS listener forwards requests to the target group.
5. HTTP requests redirect to HTTPS.

TLS encryption is now handled at the load balancer, while traffic from the ALB to the ECS task uses HTTP within the VPC in this example.

If your security requirements demand encryption between the load balancer and the application container, design and configure backend TLS separately.

## 10. Connecting the Domain with Amazon Route 53

Users should not need to remember an AWS-generated load balancer hostname.

Route 53 provides DNS services that allow us to connect a friendly domain name to the ALB.

For example:

```text
api.example.com
```

### 10.1 Creating the DNS Record

If your domain is hosted in Route 53, create an alias record that points to the load balancer.

A simplified Terraform example:

```hcl
resource "aws_route53_record" "api" {
  zone_id = var.route53_zone_id
  name    = "api.example.com"
  type    = "A"

  alias {
    name                   = aws_lb.app.dns_name
    zone_id                = aws_lb.app.zone_id
    evaluate_target_health = true
  }
}
```

The hosted zone ID should be provided through a Terraform variable.

If your domain is registered with another provider, you can either delegate DNS to Route 53 or configure the appropriate DNS record with your existing provider.

### Example: Verifying DNS Resolution

Run:

```bash
dig api.example.com
```

Then test the application:

```bash
curl https://api.example.com/health
```

The request should resolve to the ALB and return the application's health response.

At this point, the application has a public HTTPS endpoint.

## 11. Monitoring Application Logs with Amazon CloudWatch

A successful deployment is not the end of the operational lifecycle.

We need to know what the application is doing, whether it is healthy, and why something fails.

Amazon CloudWatch provides centralized logging and monitoring capabilities.

### 11.1 Creating a CloudWatch Log Group

ECS can send container logs directly to CloudWatch using the `awslogs` log driver.

Create a log group:

```hcl
resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/scribble-api"
  retention_in_days = 30
}
```

The task definition references this log group in its logging configuration.

The execution role needs permission to publish logs.

### 11.2 Inspecting Application Logs

Once the ECS task is running, logs can be inspected through the AWS Console or CLI.

For example:

```bash
aws logs describe-log-groups \
  --log-group-name-prefix /ecs/scribble-api
```

Retrieve recent log events:

```bash
aws logs tail /ecs/scribble-api \
  --follow \
  --region eu-central-1
```

### Example: Troubleshooting a Failed Deployment

Imagine that a new application version starts but immediately exits.

Follow this workflow:

1. Open the ECS cluster.
2. Select the affected service.
3. Inspect the service events.
4. Identify the stopped task.
5. Review the stopped reason and container exit code.
6. Open the associated CloudWatch log stream.
7. Identify the application error.
8. Correct the application or deployment configuration.
9. Publish a corrected image.
10. Deploy a new task definition revision.

Do not rely only on the ECS task status.

The task status tells you what happened at the infrastructure level. Application logs help explain why it happened.

### 11.3 Monitoring More Than Logs

CloudWatch can also monitor metrics such as:

- ECS CPU utilization.
- ECS memory utilization.
- Running task count.
- ALB request count.
- ALB response time.
- HTTP 4xx and 5xx responses.
- Healthy and unhealthy target counts.

Create alarms for operationally important conditions.

For example, an alarm could notify the team if the ECS service has no running tasks or if the load balancer reports no healthy targets.

For production, also consider structured JSON logs, correlation IDs, tracing, and dashboards.

## 12. Automating Deployment with GitHub Actions

So far, we have built and deployed the application manually.

This is useful for understanding the architecture, but it is not an efficient release process.

A CI/CD pipeline automates repetitive deployment activities and makes releases more consistent.

Our pipeline will:

1. Check out the source code.
2. Run Go tests.
3. Build the Docker image.
4. Authenticate to AWS.
5. Push the image to ECR.
6. Register a new ECS task definition revision.
7. Update the ECS service.
8. Wait for the service to become stable.

### 12.1 Configuring Secure AWS Authentication

GitHub Actions needs permission to interact with AWS.

One option is storing AWS access keys as GitHub secrets. However, long-lived credentials create additional security and rotation responsibilities.

A better approach is to use OpenID Connect (OIDC).

With OIDC:

- GitHub Actions requests a short-lived identity token.
- AWS validates the token against a configured trust relationship.
- AWS issues temporary credentials for an authorized IAM role.
- The workflow uses those credentials to access AWS.

The IAM trust policy should restrict access to the intended GitHub organization, repository, branch, or deployment environment.

### Example: Configuring the GitHub OIDC Role

Create an IAM OIDC provider for:

```text
https://token.actions.githubusercontent.com
```

Configure an IAM role with a trust policy that restricts the subject claim.

For example, a branch-specific trust condition can look like:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:YOUR_ORG/YOUR_REPO:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Replace the account ID, organization, and repository with your actual values.

The role permissions should be limited to the required ECR and ECS operations. Avoid giving the CI/CD role broad administrative access.

### 12.2 Creating the GitHub Actions Workflow

Create:

```text
.github/workflows/deploy.yml
```

Example workflow:

```yaml
name: Build and Deploy Scribble API

on:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

env:
  AWS_REGION: eu-central-1
  ECR_REPOSITORY: scribble-api
  ECS_CLUSTER: scribble-api-dev
  ECS_SERVICE: scribble-api-service
  CONTAINER_NAME: scribble-api

jobs:
  deploy:
    name: Build and Deploy
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.24'

      - name: Run tests
        run: go test ./...

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Log in to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push Docker image
        id: build-image
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build \
            -t $REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .

          docker push \
            $REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

          echo "image=$REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" \
            >> "$GITHUB_OUTPUT"

      - name: Render ECS task definition
        id: task-def
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: task-definition.json
          container-name: ${{ env.CONTAINER_NAME }}
          image: ${{ steps.build-image.outputs.image }}

      - name: Deploy to Amazon ECS
        uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.task-def.outputs.task-definition }}
          service: ${{ env.ECS_SERVICE }}
          cluster: ${{ env.ECS_CLUSTER }}
          wait-for-service-stability: true
```

This example expects a task definition template named `task-definition.json` in the repository. It must contain the container name and configuration expected by the workflow.

The workflow also assumes that the ECS service, cluster, ECR repository, and deployment IAM role have already been created.

Pin third-party and official actions to reviewed commit SHAs in production rather than relying indefinitely on movable version tags.

### 12.3 Understanding the Automated Release Process

A developer changes the application and pushes the code to the main branch.

GitHub Actions takes over.

### Example: Deploying a New Application Version

1. A developer modifies `main.go`.
2. The developer commits and pushes the change.
3. GitHub Actions starts the workflow.
4. Go tests execute.
5. Docker builds a new image using the Git commit SHA.
6. The image is pushed to ECR.
7. The ECS task definition is updated with the new image.
8. ECS starts replacement tasks.
9. The ALB checks the health of the new tasks.
10. The workflow waits for the ECS service to stabilize.

The result is a repeatable deployment process without manually building and pushing images.

For production, add deployment approvals, vulnerability scanning, image signing, environment protection rules, and a rollback strategy.

## 13. Troubleshooting Common Deployment Problems

Cloud deployments involve multiple layers.

A failure in one layer can appear as a problem in another. A container that cannot start may be caused by an IAM permission, a network route, an invalid image reference, or an application error.

A structured troubleshooting approach helps avoid random configuration changes.

### 13.1 ECS Tasks Cannot Start

Possible causes:

- The image does not exist in ECR.
- The execution role cannot pull the image.
- The task has insufficient CPU or memory configuration.
- The task cannot reach ECR or other required endpoints.
- The container exits immediately after startup.

**Example: Investigating a Stopped Task**

Start by listing the tasks:

```bash
aws ecs list-tasks \
  --cluster scribble-api-dev \
  --desired-status STOPPED
```

Inspect the task:

```bash
aws ecs describe-tasks \
  --cluster scribble-api-dev \
  --tasks <TASK_ARN>
```

Pay particular attention to:

- `stoppedReason`
- `stopCode`
- Container exit codes
- Container reason messages

Then inspect the CloudWatch logs.

### 13.2 The ALB Reports Unhealthy Targets

Possible causes:

- The application listens on the wrong port.
- The health endpoint returns an unexpected HTTP status.
- The ECS security group blocks the ALB.
- The target group has an incorrect health check path.
- The application takes longer to start than expected.

**Example: Investigating an Unhealthy Target**

1. Inspect the target group health status.
2. Verify the target port.
3. Check the application's `/health` endpoint.
4. Verify the security group rules.
5. Inspect application startup logs.
6. Confirm that the application listens on `0.0.0.0` rather than only `127.0.0.1`.

The last point is particularly important: a server listening only on localhost inside a container cannot normally receive traffic from the load balancer.

### 13.3 The Application Is Not Reachable

Possible causes:

- DNS is pointing to the wrong destination.
- The ALB listener is missing.
- The certificate is not issued.
- The ALB security group blocks inbound traffic.
- The ECS service has no healthy targets.

**Example: Following the Request Path**

Troubleshoot from the outside inward:

```bash
dig api.example.com
```

```bash
curl -Iv https://api.example.com
```

Then inspect:

1. DNS resolution.
2. ALB listener configuration.
3. Certificate status.
4. Target group health.
5. ECS service events.
6. Application logs.

This approach helps isolate the failing layer.

## 14. Improving the Deployment for Production

The architecture we have built is a useful starting point, but production systems require additional controls.

A production deployment should be designed around availability, security, cost, and operational visibility.

### 14.1 Improving Availability and Scaling

Running two tasks in separate Availability Zones is a better starting point than running a single task.

ECS Service Auto Scaling can adjust the desired task count based on metrics such as CPU or memory utilization.

**Example: Scaling Based on CPU Utilization**

A practical workflow:

1. Define a minimum task count.
2. Define a maximum task count.
3. Create a target tracking scaling policy.
4. Select an appropriate CPU utilization target.
5. Monitor scaling activity.
6. Adjust the target based on actual workload behaviour.

Avoid choosing scaling thresholds without observing application performance and traffic patterns.

### 14.2 Strengthening Security

Review the following areas:

- Use least-privilege IAM policies.
- Keep ECS tasks in private subnets.
- Avoid public IP addresses on application tasks.
- Restrict security group rules.
- Store secrets in AWS Secrets Manager or Systems Manager Parameter Store.
- Enable ECR image scanning.
- Use image tags that identify specific releases.
- Protect the GitHub deployment role with restrictive OIDC conditions.
- Keep base images updated.
- Review CloudTrail activity and security findings.

Never place AWS credentials, database passwords, or API tokens directly into a Docker image or source repository.

### 14.3 Managing Cost and Operational Risk

Fargate removes the need to manage EC2 instances, but it does not remove infrastructure costs.

Consider the following:

- Fargate CPU and memory allocation.
- Number of running tasks.
- ALB hourly and traffic charges.
- NAT Gateway costs.
- CloudWatch log ingestion and retention.
- Data transfer.
- ECR image storage.

For example, a NAT Gateway can become a significant cost in a small development environment. VPC endpoints may reduce some traffic costs, but they also have their own pricing and design considerations.

Use AWS Budgets and cost alerts to detect unexpected spending.

## 15. Final Architecture and Deployment Workflow

We have moved from a local Go application to a cloud-hosted service.

The final architecture separates application development, image storage, infrastructure management, container orchestration, network access, and monitoring.

### 15.1 Architecture Overview

```text
                    Developer
                        |
                        v
                 GitHub Repository
                        |
                        v
                 GitHub Actions
                  /           \
                 v             v
            Go Tests       Docker Build
                                |
                                v
                         Amazon ECR
                                |
                                v
                      Amazon ECS Service
                                |
                                v
                         AWS Fargate
                                |
                         Private Subnets
                                |
                                v
                        ECS Application
                                |
                         Target Group
                                |
                                v
                      Application Load
                          Balancer
                                |
                       HTTPS / ACM
                                |
                                v
                       Route 53 Domain
                                |
                                v
                             Users

              Terraform provisions the AWS infrastructure.

              CloudWatch collects application logs and metrics.
```

### 15.2 Understanding the Responsibilities

| Technology | Main responsibility |
|---|---|
| Go | Application logic and API endpoints |
| Docker | Container image creation |
| Amazon ECR | Private image storage |
| Terraform | Infrastructure provisioning |
| IAM | Identity and access management |
| VPC | Network isolation and routing |
| ECS | Container orchestration |
| Fargate | Managed container compute |
| ALB | Incoming application traffic |
| ACM | TLS certificate management |
| Route 53 | DNS resolution |
| CloudWatch | Logs, metrics, and alarms |
| GitHub Actions | Automated build and deployment |

The most important concept is the separation of responsibilities.

ECR stores the image, ECS manages the deployment, Fargate runs the container, Terraform provisions the infrastructure, and the ALB provides the application entry point.

## 16. Practical Exercises

The best way to understand a cloud architecture is to change it, break it, troubleshoot it, and improve it.

Use the following exercises to validate your knowledge.

### Exercise 1: Modify the Go Application

- Add a `/version` endpoint.
- Return the application version through an environment variable.
- Rebuild the Docker image.
- Run the container locally.
- Verify the endpoint.

### Exercise 2: Improve the Container Image

- Add a non-root runtime user.
- Review the final image size.
- Pin base image versions.
- Scan the image for vulnerabilities.
- Verify that the application still works.

### Exercise 3: Change the Infrastructure

- Add a second private subnet.
- Deploy tasks in two Availability Zones.
- Review the route tables.
- Inspect security group rules.
- Verify that the application remains reachable.

### Exercise 4: Introduce a Deployment Failure

- Publish an image with an incorrect application port.
- Deploy the image.
- Observe the ECS service events.
- Inspect the stopped task.
- Review the ALB target health.
- Correct the configuration and redeploy.

### Exercise 5: Improve the CI/CD Pipeline

- Add a separate test job.
- Add container image scanning.
- Use a unique image tag for every commit.
- Add a manual production approval.
- Implement a rollback procedure.

## 17. Cleanup: Removing the AWS Resources

AWS resources can continue generating costs even when an application is no longer being used.

Once the exercises are complete, remove the infrastructure.

If Terraform manages the resources, use:

```bash
terraform destroy
```

Review the Terraform plan before confirming the operation.

Also verify that no separately created resources remain, including:

- ECR images and repositories.
- CloudWatch log groups.
- ACM certificates.
- Route 53 records and hosted zones.
- NAT Gateways.
- Load balancers.
- Unmanaged IAM roles or policies.

Be especially careful with shared DNS zones and infrastructure that may be used by other applications.

## Conclusion

We started with a small Go application running on localhost and transformed it into a cloud-hosted service using AWS.

Along the way, we explored how several technologies work together:

- Go provides the application functionality.
- Docker packages the application.
- ECR stores the container image.
- Terraform provisions the infrastructure.
- IAM controls access to AWS resources.
- ECS manages the container lifecycle.
- Fargate provides the compute environment.
- The Application Load Balancer distributes incoming requests.
- ACM enables HTTPS.
- Route 53 provides domain resolution.
- CloudWatch supports monitoring and troubleshooting.
- GitHub Actions automates the deployment process.

One of the most important lessons is that deploying an application is not just about running a container in the cloud.

A reliable deployment requires a complete system: networking, identity, security, availability, observability, and automation.

Once these responsibilities are understood, the architecture becomes easier to extend.

**Scribble API is now running on Amazon ECS Fargate, with an automated deployment workflow and a foundation that can be developed further for production workloads.**

Next, we could extend the project with database integration, managed secrets, autoscaling, blue/green deployments, distributed tracing, and a more advanced CI/CD strategy.

---

## Further Reading

- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [AWS Fargate Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Amazon ECS Task Definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)
- [Amazon ECS Health Checks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/healthcheck.html)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [GitHub Actions: Configure AWS Credentials with OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

---

*This tutorial is intended as a learning project. Review AWS security, availability, operational, and cost requirements before using the architecture for production workloads.*

{% endraw %}
