---
title: "Building a Kubernetes AI Agent: A Hands-on Guide with LangChain, LangGraph, AWS Bedrock, and Amazon EKS"
date: 2026-12-29 08:00:00 +0100
categories: [AI, Kubernetes, DevOps]
tags: [kubernetes, ai-agents, langchain, langgraph, aws-bedrock, eks, python, devops, cloud-native]
description: "Learn how to design, build, secure, and deploy a production-oriented AI agent on Kubernetes using LangChain, LangGraph, AWS Bedrock, and Amazon EKS."
toc: true
---

# Building a Kubernetes AI Agent: A Hands-on Guide

## Introduction

AI agents are becoming an important part of modern software engineering. Unlike traditional applications that follow predefined instructions, AI agents can interpret requests, make decisions, call tools, maintain state, and execute multi-step workflows.

For DevOps and platform engineers, understanding how these agents operate is becoming increasingly valuable.

Imagine an engineer asking:

> Why is my Kubernetes application experiencing repeated restarts?

A traditional monitoring system can display pod events, logs, and metrics. An AI agent can go further: retrieve the relevant information, investigate possible causes, correlate findings, and present a structured explanation.

However, building an AI agent involves much more than connecting a language model to an API.

You need to understand:

- Agent architecture and execution flow.
- Language models and tool integration.
- State management and workflow orchestration.
- Security and controlled access to infrastructure.
- Containerization and Kubernetes deployment.
- Monitoring, troubleshooting, and operational reliability.

This ebook develops those skills through a practical project: building a Kubernetes-aware AI agent using Python, LangChain, LangGraph, AWS Bedrock, and Amazon EKS.

The goal is not simply to deploy an AI application. It is to understand how its components work together and how to operate the resulting system responsibly.

---

## Table of Contents

- [1. Understanding AI Agents](#1-understanding-ai-agents)
  - [1.1 What Is an AI Agent?](#11-what-is-an-ai-agent)
  - [1.2 AI Agents vs. Traditional Applications](#12-ai-agents-vs-traditional-applications)
  - [1.3 The Agent Execution Loop](#13-the-agent-execution-loop)
- [2. Understanding the Architecture](#2-understanding-the-architecture)
  - [2.1 Core Components of an AI Agent](#21-core-components-of-an-ai-agent)
  - [2.2 Understanding the Request Lifecycle](#22-understanding-the-request-lifecycle)
  - [2.3 Designing a Kubernetes-Aware Agent](#23-designing-a-kubernetes-aware-agent)
- [3. Preparing the Development Environment](#3-preparing-the-development-environment)
  - [3.1 Installing Python and Development Tools](#31-installing-python-and-development-tools)
  - [3.2 Setting Up LangChain and LangGraph](#32-setting-up-langchain-and-langgraph)
  - [3.3 Preparing AWS Credentials and Bedrock Access](#33-preparing-aws-credentials-and-bedrock-access)
- [4. Understanding the Agent Code Structure](#4-understanding-the-agent-code-structure)
  - [4.1 Organizing the Project](#41-organizing-the-project)
  - [4.2 Separating Models, Tools, and Workflows](#42-separating-models-tools-and-workflows)
  - [4.3 Managing Configuration and Dependencies](#43-managing-configuration-and-dependencies)
- [5. Building the Agent with LangChain](#5-building-the-agent-with-langchain)
  - [5.1 Connecting a Language Model](#51-connecting-a-language-model)
  - [5.2 Creating Custom Tools](#52-creating-custom-tools)
  - [5.3 Connecting the Model and Tools](#53-connecting-the-model-and-tools)
- [6. Orchestrating Workflows with LangGraph](#6-orchestrating-workflows-with-langgraph)
  - [6.1 Understanding Graph-Based Execution](#61-understanding-graph-based-execution)
  - [6.2 Implementing Agent State](#62-implementing-agent-state)
  - [6.3 Building Conditional Workflows](#63-building-conditional-workflows)
- [7. Implementing Kubernetes Tools](#7-implementing-kubernetes-tools)
  - [7.1 Connecting to the Kubernetes API](#71-connecting-to-the-kubernetes-api)
  - [7.2 Retrieving Pods, Events, and Logs](#72-retrieving-pods-events-and-logs)
  - [7.3 Investigating Application Problems](#73-investigating-application-problems)
- [8. Working with AWS Bedrock](#8-working-with-aws-bedrock)
  - [8.1 Understanding Amazon Bedrock](#81-understanding-amazon-bedrock)
  - [8.2 Selecting and Configuring Models](#82-selecting-and-configuring-models)
  - [8.3 Managing Model Access and Permissions](#83-managing-model-access-and-permissions)
- [9. Implementing Security and Human Approval](#9-implementing-security-and-human-approval)
  - [9.1 Applying Least-Privilege Access](#91-applying-least-privilege-access)
  - [9.2 Protecting Agent Tools](#92-protecting-agent-tools)
  - [9.3 Implementing Human-in-the-Loop Approval](#93-implementing-human-in-the-loop-approval)
- [10. Containerizing the AI Agent](#10-containerizing-the-ai-agent)
  - [10.1 Creating a Dockerfile](#101-creating-a-dockerfile)
  - [10.2 Building and Testing the Image](#102-building-and-testing-the-image)
  - [10.3 Publishing the Image to Amazon ECR](#103-publishing-the-image-to-amazon-ecr)
- [11. Deploying the Agent on Amazon EKS](#11-deploying-the-agent-on-amazon-eks)
  - [11.1 Preparing the EKS Environment](#111-preparing-the-eks-environment)
  - [11.2 Creating Kubernetes Resources](#112-creating-kubernetes-resources)
  - [11.3 Exposing the Agent Application](#113-exposing-the-agent-application)
- [12. Understanding the End-to-End Request Flow](#12-understanding-the-end-to-end-request-flow)
  - [12.1 Following a User Request](#121-following-a-user-request)
  - [12.2 Understanding Tool Execution and State](#122-understanding-tool-execution-and-state)
  - [12.3 Handling Errors and Recovery](#123-handling-errors-and-recovery)
- [13. Observability and Troubleshooting](#13-observability-and-troubleshooting)
  - [13.1 Logging Agent Execution](#131-logging-agent-execution)
  - [13.2 Monitoring Kubernetes and Model Performance](#132-monitoring-kubernetes-and-model-performance)
  - [13.3 Troubleshooting Common Problems](#133-troubleshooting-common-problems)
- [14. Production Readiness and Scaling](#14-production-readiness-and-scaling)
  - [14.1 Managing Performance and Costs](#141-managing-performance-and-costs)
  - [14.2 Scaling the Agent on Kubernetes](#142-scaling-the-agent-on-kubernetes)
  - [14.3 Reliability, Resilience, and Deployment Strategies](#143-reliability-resilience-and-deployment-strategies)
- [15. Practical Projects](#15-practical-projects)
  - [15.1 Kubernetes Troubleshooting Agent](#151-kubernetes-troubleshooting-agent)
  - [15.2 AI-Powered Deployment Assistant](#152-ai-powered-deployment-assistant)
  - [15.3 Intelligent Infrastructure Operations Agent](#153-intelligent-infrastructure-operations-agent)
- [16. Final Review and Learning Roadmap](#16-final-review-and-learning-roadmap)
  - [16.1 Knowledge Validation](#161-knowledge-validation)
  - [16.2 Recommended Improvements](#162-recommended-improvements)
  - [16.3 Final Architecture Review](#163-final-architecture-review)

---

## 1. Understanding AI Agents

Before writing code, it is important to understand what makes an AI agent different from an ordinary application.

An AI agent combines a language model with tools, context, and an execution mechanism. It can interpret a request, decide which operation is appropriate, execute that operation, and use the result to determine its next step.

### 1.1 What Is an AI Agent?

An AI agent is a software system that uses an AI model to interpret information and determine which actions should be performed to achieve a goal.

A typical agent contains four important elements:

- **Model:** Interprets requests and supports decision-making.
- **Tools:** Allow the agent to interact with external systems.
- **State:** Stores relevant information during workflow execution.
- **Orchestration:** Controls the order and conditions of execution.

For example, a Kubernetes troubleshooting agent could receive the question:

"Why is the payment-service pod failing?"

The agent might decide to retrieve pod information, inspect events, collect logs, and analyze the results.

The language model does not automatically know the current state of the cluster. It must obtain that information through controlled tools.

**Example: Building a simple agent workflow**

1. Receive a question from the user.
2. Send the question and available tool descriptions to the model.
3. Let the model determine which tool is relevant.
4. Execute the selected tool.
5. Return the result to the model.
6. Generate a final explanation based on the retrieved information.

The important lesson is that the model provides reasoning capabilities, while tools provide access to real information.

### 1.2 AI Agents vs. Traditional Applications

Traditional applications usually follow predefined execution paths.

For example, an application may receive an HTTP request, validate the input, execute a database query, and return a response.

An AI agent introduces a decision-making layer. Its execution path can change depending on the user's request and the information returned by its tools.

Consider two approaches to Kubernetes troubleshooting:

- Traditional application: Always retrieves pod status and displays it.
- AI agent: Determines whether it needs pod status, events, logs, or additional information before generating an explanation.

This flexibility is useful, but it introduces additional complexity.

Agents can make incorrect decisions, select inappropriate tools, or generate unreliable explanations. Therefore, their capabilities must be restricted and validated.

**Example: Comparing two troubleshooting approaches**

1. Create a traditional script that retrieves pod status.
2. Execute it against a Kubernetes cluster.
3. Observe that the script always performs the same operation.
4. Build an agent that can select between pod inspection and log retrieval.
5. Submit two different troubleshooting questions.
6. Compare the execution paths.

You should now understand why an agent needs orchestration, tool restrictions, and validation rather than simply a model connection.

### 1.3 The Agent Execution Loop

The agent execution loop describes how an agent moves from a user request to a completed task.

A simplified workflow looks like this:

```text
User Request
     |
     v
Language Model
     |
     v
Select an Action
     |
     v
Execute Tool
     |
     v
Receive Tool Result
     |
     v
Evaluate Result
     |
     +------> Another Tool Required?
     |                    |
     |                   Yes
     |                    |
     |<-------------------+
     |
     No
     |
     v
Final Response
```

The agent can repeat this process until it has enough information to answer the request or reaches a configured execution limit.

For example, a failed pod investigation might require several operations:

1. Retrieve the pod status.
2. Inspect the pod's events.
3. Retrieve container logs.
4. Identify a likely failure category.
5. Produce a structured diagnosis.

**Example: Simulating an agent loop**

1. Submit: "Investigate why my API pod is restarting."
2. Allow the model to select a pod-inspection tool.
3. Return the pod's restart count and state.
4. Allow the model to request recent events.
5. Return the event information.
6. Allow the model to request container logs if necessary.
7. Generate a final diagnosis.

This workflow demonstrates that an agent is an iterative system, not simply a chatbot that generates text.

---

## 2. Understanding the Architecture

A reliable AI agent requires a clear architecture. Understanding the relationship between its components makes development and troubleshooting much easier.

### 2.1 Core Components of an AI Agent

The architecture can be divided into several responsibilities.

**Language model**

The model interprets user instructions, evaluates available information, and selects appropriate actions.

**Tool layer**

Tools connect the agent to external systems such as Kubernetes, AWS, databases, or monitoring platforms.

**State management**

State contains information needed during execution, such as the original request, previous messages, and tool results.

**Workflow orchestration**

The orchestration layer determines which component executes next and when the process should stop.

**User interface**

The interface receives requests and displays the agent's responses.

**Example: Mapping the components to a Kubernetes troubleshooting agent**

1. The user submits a question through an API.
2. The application forwards it to the agent workflow.
3. LangGraph manages the workflow state.
4. LangChain integrates the model and available tools.
5. AWS Bedrock provides the selected foundation model.
6. Kubernetes tools retrieve cluster information.
7. The agent analyzes the results.
8. The API returns a structured response.

Separating these responsibilities makes the application easier to test, maintain, and extend.

### 2.2 Understanding the Request Lifecycle

The request lifecycle describes how information moves through the system.

A user request does not go directly from the browser to Kubernetes. It passes through multiple application components.

A typical flow is:

```text
User
 |
 v
API / Frontend
 |
 v
Agent Application
 |
 v
LangGraph Workflow
 |
 v
Language Model
 |
 v
Tool Selection
 |
 v
Kubernetes API
 |
 v
Tool Result
 |
 v
Language Model
 |
 v
Final Response
```

AWS Bedrock provides model inference, while Amazon EKS hosts the agent application.

The Kubernetes API remains responsible for cluster operations. The agent accesses it through its configured identity and permissions.

**Example: Tracing one request**

1. Submit a request through the agent API.
2. Inspect application logs to identify the incoming request.
3. Trace the workflow execution.
4. Identify the model invocation.
5. Inspect the selected tool.
6. Verify the Kubernetes API request.
7. Inspect the returned data.
8. Confirm that the final response uses the retrieved information.

Tracing this lifecycle helps identify whether a failure originates in the application, model integration, tool execution, or Kubernetes API.

### 2.3 Designing a Kubernetes-Aware Agent

A Kubernetes-aware agent should solve a specific operational problem.

It should not receive unrestricted access to the cluster simply because it needs to investigate workloads.

Start with read-only operations:

- Retrieve pods.
- Inspect pod details.
- Retrieve container logs.
- Read Kubernetes events.
- Inspect deployments.
- Review resource information.

Avoid allowing the initial version to delete resources, modify deployments, or restart workloads.

**Example: Defining the first version of the agent**

1. Define the problem: investigate unhealthy application pods.
2. Identify the required Kubernetes information.
3. Create a list of read-only operations.
4. Implement one tool for each operation.
5. Configure Kubernetes RBAC permissions.
6. Connect the tools to the agent.
7. Test the workflow using deliberately unhealthy workloads.

This approach provides useful functionality without introducing unnecessary operational risk.

---

## 3. Preparing the Development Environment

A consistent development environment reduces configuration problems and makes it easier to reproduce results.

The first version of the project should run locally before being deployed to Kubernetes.

### 3.1 Installing Python and Development Tools

Python is commonly used for agent development because of its extensive ecosystem of AI libraries.

Install Python, Git, Docker, and a code editor.

Create a project directory:

```bash
mkdir kubernetes-ai-agent
cd kubernetes-ai-agent
```

Create a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

A virtual environment keeps project dependencies separate from system-wide Python packages.

**Example: Preparing a clean development environment**

1. Install Python 3.11 or another version supported by your selected dependencies.
2. Install Git and Docker.
3. Create the project directory.
4. Create and activate the virtual environment.
5. Install the initial dependencies.
6. Verify the Python and Docker versions.

The result should be a reproducible environment in which the application can be developed and tested independently.

### 3.2 Setting Up LangChain and LangGraph

LangChain provides abstractions for connecting language models with tools and other application components.

LangGraph provides a graph-based execution model for building workflows with state, conditional transitions, and controlled execution.

Install the relevant packages:

```bash
pip install langchain
pip install langgraph
pip install langchain-aws
pip install boto3
pip install kubernetes
pip install fastapi uvicorn
```

For a real project, pin and test compatible dependency versions in a requirements file or lock file.

Understand the responsibilities:

| Component | Responsibility |
|---|---|
| LangChain | Model and tool integration |
| LangGraph | Workflow orchestration |
| boto3 | AWS SDK |
| langchain-aws | AWS model integrations |
| kubernetes | Kubernetes Python client |
| FastAPI | HTTP API |
| Uvicorn | Application server |

**Example: Verifying the dependencies**

1. Install the packages.
2. Run `pip freeze` to inspect installed versions.
3. Import LangChain and LangGraph in a Python script.
4. Import the Kubernetes client.
5. Start a minimal FastAPI application.
6. Confirm that the application starts successfully.

This validates the development environment before introducing model or cluster dependencies.

### 3.3 Preparing AWS Credentials and Bedrock Access

AWS Bedrock provides access to supported foundation models through managed APIs.

Before using it, you need an AWS account, an appropriate AWS Region, model access where required, and IAM permissions.

For local development, configure AWS credentials using an approved method:

```bash
aws configure
```

Check the active identity:

```bash
aws sts get-caller-identity
```

Never place AWS access keys directly in source code or commit credential files to Git.

For workloads running on EKS, prefer IAM Roles for Service Accounts (IRSA) or EKS Pod Identity, where supported and configured for your environment.

**Example: Verifying Bedrock access**

1. Select an AWS Region where your chosen Bedrock model is available.
2. Check the model's availability and access requirements.
3. Configure the required IAM permissions.
4. Configure your local AWS identity.
5. Verify the identity using STS.
6. Test a Bedrock model invocation using the AWS SDK.
7. Confirm that the application receives a model response.

If the invocation fails, inspect the Region, model identifier, IAM policy, and model access configuration.

---

## 4. Understanding the Agent Code Structure

A maintainable agent should separate its model integration, tools, workflow, API, and configuration.

Putting everything into one Python file may be convenient for a demonstration, but it becomes difficult to manage as the project grows.

### 4.1 Organizing the Project

A possible project structure is:

```text
kubernetes-ai-agent/
|
├── app/
│   ├── main.py
│   ├── config.py
│   |
│   ├── agent/
│   │   ├── graph.py
│   │   ├── state.py
│   │   └── prompts.py
│   |
│   ├── models/
│   │   └── bedrock.py
│   |
│   ├── tools/
│   │   ├── pods.py
│   │   ├── events.py
│   │   ├── logs.py
│   │   └── deployments.py
│   |
│   └── api/
│       └── routes.py
|
├── tests/
├── requirements.txt
├── Dockerfile
├── .env.example
└── README.md
```

Each directory has a specific responsibility.

- `agent/` contains the workflow and execution logic.
- `models/` manages language model integration.
- `tools/` contains external system integrations.
- `api/` exposes the application.
- `tests/` contains automated tests.

**Example: Creating the project structure**

1. Create the main project directory.
2. Create the `app`, `tests`, and configuration files.
3. Add the agent, model, and tools subdirectories.
4. Create an empty Python module in each directory.
5. Add a minimal application entry point.
6. Verify that Python imports work correctly.

The objective is to create an architecture that supports independent development and testing.

### 4.2 Separating Models, Tools, and Workflows

The model should not contain Kubernetes API implementation details.

Similarly, Kubernetes tools should not be responsible for deciding the entire agent workflow.

Consider the following separation:

**Model module**

Responsible for creating and configuring the Bedrock model client.

**Tool modules**

Responsible for retrieving information from Kubernetes.

**Workflow module**

Responsible for deciding how the model and tools interact.

**API module**

Responsible for accepting requests and returning responses.

**Example: Separating responsibilities**

1. Implement a function that creates the Bedrock model.
2. Implement a separate function that retrieves pod information.
3. Implement a workflow that connects the model to the tool.
4. Implement an API endpoint that invokes the workflow.
5. Test each component independently.
6. Run an end-to-end request.

This separation reduces coupling and makes it easier to replace a model or add a new tool without rewriting the entire application.

### 4.3 Managing Configuration and Dependencies

Configuration should be separated from application logic.

Typical configuration values include:

- AWS Region.
- Bedrock model identifier.
- Application environment.
- Kubernetes namespace restrictions.
- API port.
- Logging level.
- Request timeout.
- Maximum agent iterations.

For local development, environment variables are useful.

Example `.env.example`:

```dotenv
AWS_REGION=eu-central-1
BEDROCK_MODEL_ID=replace-with-supported-model-id
APP_ENV=development
LOG_LEVEL=INFO
PORT=8000
```

Do not commit actual secrets.

For production, use an approved secrets management solution and workload identity rather than embedding credentials in configuration files.

**Example: Configuring the application**

1. Create a configuration module.
2. Read non-secret settings from environment variables.
3. Validate mandatory values during application startup.
4. Keep credentials outside the repository.
5. Configure separate development and production settings.
6. Test application startup with missing or invalid values.

A predictable configuration process makes deployments easier to automate.

---

## 5. Building the Agent with LangChain

LangChain helps connect a language model to external capabilities.

The central concept is that a model can request tool execution when additional information is needed.

### 5.1 Connecting a Language Model

The first step is to create a model client.

For AWS Bedrock, LangChain provides integrations through the `langchain-aws` package.

A simplified example:

```python
import os

from langchain_aws import ChatBedrockConverse

model = ChatBedrockConverse(
    model=os.environ["BEDROCK_MODEL_ID"],
    region_name=os.environ["AWS_REGION"],
    temperature=0,
)
```

The model identifier must refer to a model supported by the selected Bedrock API and Region.

The model's supported capabilities, including tool calling, must also be verified.

**Example: Testing the model connection**

1. Configure the AWS Region.
2. Configure a supported model identifier.
3. Initialize the model client.
4. Send a simple test prompt.
5. Print the response.
6. Test an invalid model identifier to understand the resulting error.
7. Verify that the application handles model failures gracefully.

Do not proceed to complex agent logic until model communication works reliably.

### 5.2 Creating Custom Tools

Tools are functions that allow the agent to interact with external systems.

A Kubernetes tool could retrieve pods from a specific namespace.

Example:

```python
from langchain_core.tools import tool
from kubernetes import client, config


@tool
def list_pods(namespace: str) -> str:
    """List pods in an allowed Kubernetes namespace."""

    config.load_incluster_config()

    v1 = client.CoreV1Api()

    pods = v1.list_namespaced_pod(
        namespace=namespace
    )

    results = []

    for pod in pods.items:
        results.append({
            "name": pod.metadata.name,
            "phase": pod.status.phase,
            "namespace": pod.metadata.namespace,
        })

    return str(results)
```

This example demonstrates the integration concept. A production implementation should validate the namespace against an explicit allowlist, use structured output, handle API exceptions, and apply response-size limits.

**Example: Building a pod-inspection tool**

1. Import the Kubernetes Python client.
2. Configure local or in-cluster authentication.
3. Create a function that retrieves pods.
4. Restrict access to approved namespaces.
5. Return only relevant fields.
6. Handle missing namespaces and API failures.
7. Test the function independently.

A tool should perform one clearly defined operation and expose only the information the agent needs.

### 5.3 Connecting the Model and Tools

Once the model and tools are available, they can be connected using LangChain's tool-calling capabilities.

For example:

```python
tools = [list_pods]

model_with_tools = model.bind_tools(tools)
```

The model can now select an available tool when it determines that external information is required.

However, binding tools does not execute them automatically. The application or workflow must process the model's tool calls.

This is one reason workflow orchestration becomes important.

**Example: Testing tool selection**

1. Define the pod-inspection tool.
2. Bind it to the model.
3. Submit a question about pod health.
4. Inspect the model response.
5. Determine whether the model requested the tool.
6. Execute the tool through the workflow.
7. Return the tool result to the model.
8. Generate a final answer.

The important distinction is between selecting a tool and safely executing it.

---

## 6. Orchestrating Workflows with LangGraph

LangGraph provides a structured way to build agent workflows.

Instead of relying on a single function with many nested conditions, you can represent execution as nodes connected by transitions.

### 6.1 Understanding Graph-Based Execution

A graph contains nodes and edges.

- **Nodes** represent operations.
- **Edges** determine which node executes next.
- **Conditional edges** select a path based on the current state.
- **State** carries information between nodes.

A simple agent graph could contain:

```text
START
  |
  v
Agent Node
  |
  v
Tool Required?
  |
  +------ Yes ------> Tool Node
  |                       |
  |                       v
  |                   Agent Node
  |
  +------ No -------> END
```

This structure makes the execution path easier to understand and test.

**Example: Designing a basic workflow**

1. Define the initial state.
2. Create an agent node that invokes the model.
3. Create a tool node that executes approved tools.
4. Add a conditional edge to inspect whether tool calls exist.
5. Return to the agent after tool execution.
6. End the workflow when a final response is produced.
7. Test both the tool and no-tool paths.

The graph becomes the control structure of the agent.

### 6.2 Implementing Agent State

State stores information needed throughout a workflow.

A simplified state definition might look like this:

```python
from typing import TypedDict
from langchain_core.messages import AnyMessage


class AgentState(TypedDict):
    messages: list[AnyMessage]
```

The `messages` field stores the conversation history and tool interactions.

A more advanced implementation may also track:

- Request identifier.
- Current execution stage.
- Selected namespace.
- Tool execution results.
- Approval status.
- Error information.
- Execution limits.

**Example: Following state changes**

1. Receive a user request.
2. Create the initial message state.
3. Pass the state to the agent node.
4. Store the model response.
5. Execute a requested tool.
6. Store the tool result.
7. Pass the updated state back to the model.
8. Return the final response.

State is essential because it allows the agent to make decisions based on previous operations rather than treating every step as an isolated request.

### 6.3 Building Conditional Workflows

Not every request requires a tool.

A question such as "What is a Kubernetes Deployment?" may be answered directly.

A question such as "Why is my deployment unavailable?" may require cluster inspection.

Conditional routing allows the workflow to distinguish between these situations.

A typical condition checks whether the model response contains tool calls.

**Example: Creating conditional execution**

1. Invoke the model.
2. Inspect its response.
3. If tool calls exist, route to the tool node.
4. If no tool calls exist, return the response.
5. After tool execution, route back to the model.
6. Enforce a maximum number of iterations.
7. Return a controlled error if the limit is reached.

This prevents unnecessary tool execution and helps protect the application from endless agent loops.

---

## 7. Implementing Kubernetes Tools

The agent becomes operationally useful when it can retrieve real information from a Kubernetes cluster.

Start with read-only operations and expand only after the security model has been tested.

### 7.1 Connecting to the Kubernetes API

The Kubernetes Python client provides access to Kubernetes API resources.

There are two common authentication approaches.

**Local development**

Use the kubeconfig file:

```python
from kubernetes import config

config.load_kube_config()
```

**Running inside Kubernetes**

Use the ServiceAccount identity:

```python
from kubernetes import config

config.load_incluster_config()
```

The in-cluster method uses the workload's Kubernetes identity and associated RBAC permissions.

**Example: Connecting to a development cluster**

1. Configure a local Kubernetes cluster or development environment.
2. Verify connectivity using `kubectl cluster-info`.
3. Configure the Python client to load kubeconfig.
4. Retrieve namespaces.
5. Retrieve pods from an approved namespace.
6. Verify that unauthorized operations are rejected.

This confirms that the Python application can communicate with the Kubernetes API.

### 7.2 Retrieving Pods, Events, and Logs

Pod information alone is often insufficient to diagnose a problem.

A useful troubleshooting agent should retrieve multiple types of information.

**Pod status**

Shows the current phase and container states.

**Events**

Show scheduling problems, image pull failures, mount errors, and other cluster events.

**Container logs**

Show application-level errors and startup failures.

Example commands:

```bash
kubectl get pods -n production

kubectl describe pod api-123 -n production

kubectl get events -n production \
  --sort-by=.metadata.creationTimestamp

kubectl logs api-123 -n production
```

For containers with previous crashes, use:

```bash
kubectl logs api-123 -n production --previous
```

**Example: Collecting troubleshooting information**

1. Retrieve the pod list.
2. Identify pods that are not healthy.
3. Retrieve details for the selected pod.
4. Collect recent namespace events.
5. Retrieve current container logs.
6. Retrieve previous container logs if the container restarted.
7. Combine the results into a structured investigation record.

The agent should use this information to support its diagnosis rather than inventing cluster conditions.

### 7.3 Investigating Application Problems

A useful agent should recognize common Kubernetes failure categories.

Examples include:

- `CrashLoopBackOff`
- `ImagePullBackOff`
- `Pending`
- `OOMKilled`
- Failed readiness or liveness probes.
- Persistent volume mount failures.
- Insufficient CPU or memory.
- Network connectivity problems.

The agent should distinguish observed facts from possible explanations.

For example:

**Observed:** A container was terminated with reason `OOMKilled`.

**Possible explanation:** The container exceeded its memory limit.

**Recommended investigation:** Review memory usage, container limits, and application behavior.

**Example: Diagnosing an OOMKilled container**

1. Ask the agent to investigate a specific pod.
2. Retrieve its container status.
3. Identify the termination reason.
4. Retrieve the pod's resource requests and limits.
5. Review available metrics if the monitoring integration exists.
6. Compare observations with the configured memory limit.
7. Generate a diagnosis and recommended investigation steps.

This approach encourages evidence-based troubleshooting instead of relying on generic AI recommendations.

---

## 8. Working with AWS Bedrock

AWS Bedrock provides managed access to foundation models without requiring you to operate the underlying model infrastructure.

For an EKS-hosted agent, Bedrock can provide the inference capability while Kubernetes runs the application.

### 8.1 Understanding Amazon Bedrock

Amazon Bedrock is a managed AWS service for accessing foundation models.

Its main advantages include:

- Managed model access.
- AWS identity and access management integration.
- Regional service availability.
- Integration with other AWS services.
- Model selection based on application requirements.

The model is not the agent itself.

The agent application remains responsible for managing tools, workflow state, permissions, and request handling.

**Example: Understanding the model integration**

1. Create or select an AWS account.
2. Identify a Bedrock-supported Region.
3. Review the available foundation models.
4. Select a model appropriate for tool calling.
5. Configure the required IAM permissions.
6. Invoke the model through the application.
7. Confirm that the agent receives a valid response.

This separates model inference from the infrastructure running the agent.

### 8.2 Selecting and Configuring Models

Different models have different capabilities, response speeds, costs, and context limits.

A model suitable for simple classification may not be the best choice for complex multi-step reasoning.

When selecting a model, evaluate:

- Tool-calling support.
- Response quality.
- Latency.
- Input and output token limits.
- Cost.
- Regional availability.
- Operational requirements.

Do not assume that every model supports the same features or request format.

**Example: Evaluating two models**

1. Define a representative set of Kubernetes troubleshooting questions.
2. Test each candidate model against the same questions.
3. Compare tool selection accuracy.
4. Compare the quality of generated explanations.
5. Measure response latency.
6. Review estimated inference costs.
7. Select the model that meets the application's requirements.

Use repeatable test cases rather than choosing a model based only on general reputation.

### 8.3 Managing Model Access and Permissions

The agent needs permission to invoke the selected model.

AWS IAM policies should grant only the actions required by the application.

For example, a workload may need permission to invoke a specific Bedrock model rather than unrestricted access to every model in the account.

**Example: Configuring model permissions**

1. Identify the selected model and AWS Region.
2. Identify the required Bedrock API actions.
3. Create a least-privilege IAM policy.
4. Associate the identity with the EKS workload.
5. Test model invocation.
6. Confirm that unauthorized model operations are denied.
7. Review access through AWS audit logs.

The goal is to make model access explicit, controlled, and auditable.

---

## 9. Implementing Security and Human Approval

An AI agent that interacts with infrastructure must be treated as an operational application with privileged capabilities.

A model should never receive unrestricted infrastructure access simply because it can generate commands.

### 9.1 Applying Least-Privilege Access

Kubernetes RBAC determines what the agent can access.

A read-only agent might require permission to list and get pods, read events, and retrieve logs.

Example Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ai-agent-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources:
      - pods
      - events
    verbs:
      - get
      - list
  - apiGroups: [""]
    resources:
      - pods/log
    verbs:
      - get
```

Bind this Role to a dedicated ServiceAccount through a RoleBinding.

Avoid using `cluster-admin` for the agent.

**Example: Testing read-only permissions**

1. Create a dedicated ServiceAccount.
2. Create the Role in an approved namespace.
3. Create a RoleBinding.
4. Test whether the identity can list pods.
5. Test whether it can retrieve logs.
6. Test whether it can delete a pod.
7. Confirm that the delete operation is denied.

This verifies that the agent's technical permissions match its intended responsibilities.

### 9.2 Protecting Agent Tools

Tool security must be enforced by application code, not just by instructions in the model prompt.

A model might request an operation outside the intended scope. The tool layer must reject it.

Important safeguards include:

- Namespace allowlists.
- Input validation.
- Resource name validation.
- Timeouts.
- Response-size limits.
- Rate limits.
- Structured error handling.
- Audit logging.

Do not expose arbitrary shell execution or unrestricted Kubernetes API access to the model.

**Example: Restricting namespace access**

1. Define an allowlist of approved namespaces.
2. Validate every namespace argument.
3. Reject requests outside the allowlist.
4. Use a ServiceAccount with matching RBAC permissions.
5. Log rejected operations.
6. Test both permitted and prohibited requests.

Security should be enforced at multiple layers so that a mistake in one component does not automatically compromise the cluster.

### 9.3 Implementing Human-in-the-Loop Approval

Some operations should require human approval.

For example:

- Restarting a production deployment.
- Scaling a workload.
- Modifying a configuration.
- Deleting a Kubernetes resource.

LangGraph supports workflows that can pause for human input and resume later.

A safe operational workflow might look like:

```text
User Request
     |
     v
Agent Analysis
     |
     v
Proposed Operation
     |
     v
Approval Required?
     |
     +---- No ----> Continue
     |
     +---- Yes ---> Human Review
                         |
                  Approved / Rejected
                         |
                         v
                   Execute or Stop
```

**Example: Requiring approval before restarting a deployment**

1. User asks the agent to investigate and restart a failing deployment.
2. Agent retrieves deployment and pod information.
3. Agent prepares a proposed restart operation.
4. Workflow pauses for approval.
5. An authorized engineer reviews the target namespace and deployment.
6. The engineer approves or rejects the operation.
7. If approved, a separately authorized execution tool performs the action.
8. The workflow records the result.

The approval mechanism should be implemented in the application workflow, with authorization checks independent of the model's generated response.

---

## 10. Containerizing the AI Agent

Once the application works locally, package it into a container image.

Containerization provides a consistent runtime for development, testing, and Kubernetes deployment.

### 10.1 Creating a Dockerfile

A simplified Dockerfile:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

RUN useradd --create-home appuser

USER appuser

EXPOSE 8000

CMD [
  "uvicorn",
  "app.main:app",
  "--host",
  "0.0.0.0",
  "--port",
  "8000"
]
```

For production, pin the base image by digest, use a maintained base image, scan dependencies, and consider a multi-stage build.

**Example: Building the container**

1. Create the Dockerfile.
2. Create the dependency file.
3. Build the image:

```bash
docker build -t kubernetes-ai-agent:v1 .
```

4. Inspect the image:

```bash
docker images
```

5. Run the container locally.
6. Check the application logs.
7. Test the API endpoint.

The objective is to prove that the application works independently of the local Python development environment.

### 10.2 Building and Testing the Image

A container image should be tested before it is deployed.

Useful checks include:

- Container starts successfully.
- API endpoint responds.
- Configuration is loaded correctly.
- AWS credentials are available through the intended identity mechanism.
- Kubernetes connectivity works where applicable.
- The process runs as a non-root user.
- The image contains no unnecessary tools or secrets.

**Example: Testing the container**

1. Start the container.
2. Check its health endpoint.
3. Submit a test request.
4. Inspect application logs.
5. Test an invalid request.
6. Stop and restart the container.
7. Confirm that it starts without manual intervention.

This verifies the application runtime before introducing Kubernetes deployment complexity.

### 10.3 Publishing the Image to Amazon ECR

Amazon Elastic Container Registry provides a managed registry for container images.

Authenticate Docker to ECR:

```bash
aws ecr get-login-password \
  --region eu-central-1 |
docker login \
  --username AWS \
  --password-stdin ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com
```

Tag the image:

```bash
docker tag kubernetes-ai-agent:v1 \
  ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/kubernetes-ai-agent:v1
```

Push the image:

```bash
docker push \
  ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/kubernetes-ai-agent:v1
```

**Example: Publishing the application**

1. Create an ECR repository.
2. Authenticate Docker.
3. Tag the local image.
4. Push the image.
5. Verify that the image appears in ECR.
6. Record the image digest.
7. Configure the Kubernetes deployment to use the published image.

Using immutable image references helps make deployments reproducible.

---

## 11. Deploying the Agent on Amazon EKS

Amazon EKS provides a managed Kubernetes control plane.

The agent runs as a Kubernetes workload and communicates with AWS Bedrock through an appropriate AWS identity.

### 11.1 Preparing the EKS Environment

Before deployment, verify:

- An EKS cluster is available.
- Worker nodes can pull images from ECR.
- The application namespace exists.
- Kubernetes RBAC is configured.
- The workload has appropriate AWS permissions.
- Network policies and egress rules allow required communication.

Configure kubectl:

```bash
aws eks update-kubeconfig \
  --region eu-central-1 \
  --name ai-agent-cluster
```

Verify connectivity:

```bash
kubectl get nodes
kubectl get namespaces
```

**Example: Preparing the cluster**

1. Create or select an EKS cluster.
2. Configure kubectl access.
3. Verify node health.
4. Create a dedicated namespace.
5. Create the Kubernetes ServiceAccount.
6. Configure its AWS workload identity.
7. Verify access to the required AWS services.

The cluster should be ready before the application is deployed.

### 11.2 Creating Kubernetes Resources

The application requires several Kubernetes resources.

**Deployment**

Defines the application containers and replica count.

**Service**

Provides stable internal network access to the pods.

**ServiceAccount**

Defines the workload's Kubernetes identity.

**ConfigMap**

Stores non-sensitive configuration.

**Secret**

Stores sensitive configuration when needed, subject to an appropriate secret-management design.

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubernetes-ai-agent
  namespace: ai-agent
spec:
  replicas: 2
  selector:
    matchLabels:
      app: kubernetes-ai-agent
  template:
    metadata:
      labels:
        app: kubernetes-ai-agent
    spec:
      serviceAccountName: ai-agent
      containers:
        - name: agent
          image: ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/kubernetes-ai-agent:v1
          ports:
            - containerPort: 8000
          env:
            - name: AWS_REGION
              value: eu-central-1
            - name: BEDROCK_MODEL_ID
              value: replace-with-supported-model-id
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 20
            periodSeconds: 20
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
```

The example assumes that the application implements `/health` and that the ServiceAccount and namespace already exist.

**Example: Deploying the agent**

1. Create the namespace.
2. Create the ServiceAccount.
3. Apply the required RBAC and AWS identity configuration.
4. Apply the Deployment.
5. Apply the Service.
6. Inspect pod status.
7. Review application logs.
8. Verify that the agent can invoke Bedrock.

This is the first point at which the complete agent application runs inside Kubernetes.

### 11.3 Exposing the Agent Application

A Kubernetes Service exposes the application inside the cluster.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kubernetes-ai-agent
  namespace: ai-agent
spec:
  selector:
    app: kubernetes-ai-agent
  ports:
    - port: 80
      targetPort: 8000
  type: ClusterIP
```

For external access, use an appropriate Ingress or Gateway API implementation, together with TLS and authentication.

Do not expose an operational agent publicly without access controls.

**Example: Testing application connectivity**

1. Create the Service.
2. Verify its endpoints.
3. Start a temporary test pod or use port forwarding.
4. Send an HTTP request to the agent.
5. Verify that the API returns a response.
6. Review the agent logs.
7. Configure authenticated external access if required.

This confirms that the application can be reached through Kubernetes networking.

---

## 12. Understanding the End-to-End Request Flow

Understanding the complete request flow is one of the most important learning objectives.

You should be able to explain what happens between the user's question and the final answer.

### 12.1 Following a User Request

Consider this request:

"Why is the payment API pod restarting in the production namespace?"

The application receives the request and starts the agent workflow.

The model may determine that it needs pod status, events, and logs.

The Kubernetes tools retrieve this information and return it to the workflow.

The model then evaluates the evidence and produces a response.

**Example: Tracing the request**

1. Submit the troubleshooting request.
2. Record the request identifier.
3. Inspect the initial agent state.
4. Inspect the model invocation.
5. Identify the selected Kubernetes tool.
6. Verify the Kubernetes API request.
7. Inspect the returned pod information.
8. Follow subsequent tool calls.
9. Inspect the final response.

A good implementation should make each step observable without exposing sensitive data.

### 12.2 Understanding Tool Execution and State

A tool call is a structured request to execute a specific function.

The model proposes the operation, but the application controls whether and how it is executed.

State carries the results between steps.

For example:

```text
Initial State
    |
    v
User Message
    |
    v
Model Response
    |
    v
Tool Request
    |
    v
Tool Result
    |
    v
Updated State
    |
    v
Model Evaluation
    |
    v
Final Answer
```

**Example: Following state through an investigation**

1. Create a new request state.
2. Store the user message.
3. Invoke the model.
4. Store its tool request.
5. Execute the approved tool.
6. Store the tool response.
7. Invoke the model again.
8. Return the final answer.

This is the foundation for understanding more advanced agent features such as checkpointing, conversation memory, and approval workflows.

### 12.3 Handling Errors and Recovery

An agent depends on multiple external systems.

Failures can originate from:

- AWS Bedrock.
- IAM permissions.
- Kubernetes API connectivity.
- Invalid tool arguments.
- Model timeouts.
- Network interruptions.
- Application exceptions.

Each failure should produce a controlled result.

For example, if the Kubernetes API is unavailable, the agent should not pretend that it successfully inspected the cluster.

**Example: Testing failure handling**

1. Submit a normal request.
2. Submit a request using an invalid namespace.
3. Test the application with an unauthorized Kubernetes identity.
4. Simulate a model timeout where practical.
5. Verify that the application records the error.
6. Confirm that retries are bounded.
7. Ensure that the final response accurately describes unavailable information.

Reliable agents must be able to explain what they could not verify.

---

## 13. Observability and Troubleshooting

An AI agent introduces new operational signals beyond ordinary Kubernetes metrics.

You need visibility into both infrastructure behavior and agent execution.

### 13.1 Logging Agent Execution

Application logs should help answer:

- Which request was received?
- Which workflow executed?
- Which tools were selected?
- How long did each operation take?
- Did model invocation succeed?
- Did the workflow encounter an error?

Use structured logging rather than relying exclusively on unstructured print statements.

A useful log record may contain:

```json
{
  "request_id": "req-123",
  "component": "kubernetes-tool",
  "operation": "list_pods",
  "namespace": "production",
  "status": "success",
  "duration_ms": 145
}
```

Do not log credentials, authorization headers, sensitive prompts, or unrestricted application data.

**Example: Tracing an agent request**

1. Generate a request ID.
2. Include it in application logs.
3. Record workflow start and completion.
4. Record tool execution duration.
5. Record model invocation duration.
6. Record sanitized errors.
7. Search logs using the request ID.

This makes it possible to reconstruct a request without exposing sensitive information.

### 13.2 Monitoring Kubernetes and Model Performance

Monitor the application and its dependencies.

**Kubernetes metrics**

- CPU and memory usage.
- Pod restarts.
- Container readiness.
- Request throughput.
- Network errors.

**Agent metrics**

- Model invocation latency.
- Tool execution latency.
- Number of tool calls.
- Failed workflow executions.
- Token consumption.
- Estimated inference cost.
- Approval and rejection rates.

Prometheus and Grafana can help visualize application and infrastructure metrics.

AWS monitoring services can also provide visibility into relevant Bedrock and EKS activity.

**Example: Creating an operational dashboard**

1. Instrument the application with metrics.
2. Expose a metrics endpoint.
3. Configure Prometheus scraping.
4. Create Grafana panels for latency and errors.
5. Monitor pod resource consumption.
6. Add alerts for repeated workflow failures.
7. Review trends during load testing.

A useful dashboard should show whether the agent is healthy, not merely whether its Kubernetes pods are running.

### 13.3 Troubleshooting Common Problems

A healthy pod does not guarantee a healthy agent.

The application may be running while model invocations fail or Kubernetes tools are denied.

Common problems include:

| Symptom | Possible cause | Investigation |
|---|---|---|
| Model invocation denied | IAM permissions | Review workload identity and IAM policies |
| Pod cannot start | Image or configuration issue | Inspect pod events |
| Kubernetes API returns forbidden | RBAC configuration | Review Role and RoleBinding |
| Agent responds slowly | Model latency or slow tools | Measure individual execution stages |
| Tool not selected | Model or tool schema issue | Inspect tool descriptions and model output |
| Repeated workflow execution | Incorrect graph routing | Review conditional transitions |
| Agent returns incomplete information | Tool errors or response limits | Inspect tool results and logs |

**Example: Troubleshooting a Bedrock authorization error**

1. Retrieve the agent pod logs.
2. Identify the failed Bedrock operation.
3. Inspect the workload's AWS identity.
4. Review the IAM permissions.
5. Verify the AWS Region and model identifier.
6. Test the same operation with the intended identity.
7. Retry the agent request after correcting the configuration.

Troubleshooting should follow the actual request path rather than assuming that every problem originates in Kubernetes.

---

## 14. Production Readiness and Scaling

Moving from a working demonstration to a production application requires additional engineering.

The system must handle concurrent requests, failures, changing workloads, and security requirements.

### 14.1 Managing Performance and Costs

Model inference can become a significant part of the application's operating cost.

Measure the cost of each request and identify unnecessary operations.

Useful optimization techniques include:

- Selecting an appropriate model.
- Limiting unnecessary tool calls.
- Restricting prompt size.
- Avoiding repeated retrieval of identical information.
- Setting request timeouts.
- Applying bounded retries.
- Caching suitable non-sensitive results.
- Limiting concurrent model invocations.

**Example: Optimizing a troubleshooting request**

1. Record the number of model calls.
2. Record the number of Kubernetes tool calls.
3. Measure total request latency.
4. Identify repeated operations.
5. Reduce unnecessary model interactions.
6. Test the revised workflow.
7. Compare response quality, latency, and cost.

Optimization should not reduce the accuracy or safety of the agent.

### 14.2 Scaling the Agent on Kubernetes

Kubernetes can run multiple replicas of the agent application.

However, scaling the pods is only one part of the solution.

You must also consider:

- Concurrent model requests.
- AWS service quotas.
- API rate limits.
- Shared workflow state.
- Request timeouts.
- Database or checkpoint storage.
- Horizontal Pod Autoscaling.

For example, if workflow state is stored only in local process memory, requests handled by different replicas may not share that state.

Use an appropriate persistent state backend when workflows must survive process restarts or move between replicas.

**Example: Scaling the agent**

1. Deploy two replicas.
2. Generate concurrent test requests.
3. Monitor CPU and memory usage.
4. Monitor model latency and throttling.
5. Configure resource requests and limits.
6. Introduce autoscaling based on suitable metrics.
7. Test scaling under increasing request volume.

The goal is to scale the application without overwhelming its model or external dependencies.

### 14.3 Reliability, Resilience, and Deployment Strategies

A production agent should remain predictable when dependencies become unavailable.

Important practices include:

- Health and readiness probes.
- Bounded retries with backoff.
- Request timeouts.
- Graceful shutdown.
- Persistent workflow checkpoints where required.
- Controlled concurrency.
- Resource limits.
- Versioned application deployments.
- Rollback procedures.

A rolling deployment can reduce downtime when updating the application.

**Example: Testing a new agent release**

1. Build and scan a new container image.
2. Deploy it to a test environment.
3. Run functional and security tests.
4. Verify model and Kubernetes connectivity.
5. Deploy the new version using a controlled rollout.
6. Monitor error rates and latency.
7. Roll back if the new version causes unacceptable failures.

A successful deployment is not simply one where Kubernetes reports that all replicas are available. The agent's complete functionality must also be verified.

---

## 15. Practical Projects

The following projects turn the concepts into practical engineering experience.

Each project should be developed incrementally, documented, tested, and deployed.

### 15.1 Kubernetes Troubleshooting Agent

**Objective**

Build an agent that investigates unhealthy Kubernetes workloads and produces evidence-based explanations.

**Required capabilities**

- Retrieve pod status.
- Inspect Kubernetes events.
- Retrieve container logs.
- Identify common failure conditions.
- Generate troubleshooting recommendations.

**Example: Building the troubleshooting agent**

1. Create a local Kubernetes development cluster.
2. Deploy a sample application.
3. Create a pod with an invalid image reference.
4. Implement a tool for retrieving pod status.
5. Implement tools for events and logs.
6. Connect the tools to LangChain.
7. Create the LangGraph workflow.
8. Connect the Bedrock model.
9. Submit a troubleshooting request.
10. Verify that the response identifies the image-pull problem using actual cluster evidence.
11. Containerize the application.
12. Deploy it to EKS.

**Expected result**

A working AI assistant that can investigate selected Kubernetes problems using read-only cluster access.

### 15.2 AI-Powered Deployment Assistant

**Objective**

Build an agent that helps engineers understand Kubernetes deployment status and proposes safe deployment operations.

The first version should focus on analysis and recommendations.

Possible features include:

- Inspect deployments.
- Compare desired and available replicas.
- Review rollout status.
- Identify unhealthy pods.
- Explain rollout failures.
- Generate deployment recommendations.
- Request approval before any modification.

**Example: Building the deployment assistant**

1. Deploy a sample application.
2. Create a tool for retrieving deployment information.
3. Create a tool for retrieving rollout status.
4. Connect the tools to the agent.
5. Submit a request to investigate a failed rollout.
6. Retrieve deployment events and pod information.
7. Generate an explanation.
8. Add an approval workflow for a controlled restart operation.
9. Test approval and rejection paths.
10. Record the action and its result.

**Expected result**

An assistant that helps engineers understand deployment health while keeping operational decisions under human control.

### 15.3 Intelligent Infrastructure Operations Agent

**Objective**

Extend the agent beyond Kubernetes troubleshooting and integrate it with infrastructure monitoring and AWS services.

Possible integrations include:

- Prometheus metrics.
- Grafana dashboards.
- AWS CloudWatch.
- Kubernetes API.
- AWS resource information.
- Incident management systems.

The agent should correlate information from different systems rather than relying on a single source.

**Example: Investigating high application latency**

1. Deploy an application to EKS.
2. Configure Prometheus monitoring.
3. Expose application latency metrics.
4. Create a tool to retrieve relevant metrics.
5. Create a tool to inspect Kubernetes pod health.
6. Add a CloudWatch integration where relevant.
7. Ask the agent to investigate increased latency.
8. Let it retrieve metrics and workload information.
9. Generate a structured investigation report.
10. Add human approval for any proposed operational changes.

**Expected result**

A more advanced operations assistant that combines infrastructure information with AI-assisted analysis.

---

## 16. Final Review and Learning Roadmap

The final stage is to validate your understanding and identify areas that need further development.

The objective is to become capable of designing, building, deploying, and troubleshooting an AI agent independently.

### 16.1 Knowledge Validation

You should be able to explain the following concepts without relying on code examples:

- What makes an AI agent different from a traditional application?
- What role does a language model play?
- How do tools interact with external systems?
- What is the purpose of agent state?
- How does LangGraph control execution?
- How does LangChain integrate models and tools?
- How does AWS Bedrock provide model inference?
- How does the agent authenticate with Kubernetes?
- Why is RBAC important?
- How does human approval reduce operational risk?

**Example: Validating your knowledge**

1. Draw the complete agent architecture.
2. Explain the responsibility of every component.
3. Trace a request from the user to the final response.
4. Explain how tool calls are executed.
5. Describe how state changes during execution.
6. Explain how AWS and Kubernetes permissions are enforced.
7. Demonstrate how to investigate a failed request.
8. Present the deployment architecture.

If you can explain these steps clearly, you understand the fundamental architecture rather than simply knowing how to run the application.

### 16.2 Recommended Improvements

After completing the first working version, improve the system gradually.

Suggested enhancements:

- Add persistent conversation history.
- Introduce checkpointing for long-running workflows.
- Implement structured output validation.
- Add additional Kubernetes troubleshooting tools.
- Integrate Prometheus and CloudWatch.
- Implement approval workflows.
- Add automated tests for model and tool interactions.
- Introduce CI/CD pipelines.
- Add distributed tracing.
- Implement stronger access controls and audit reporting.

**Example: Improving the project incrementally**

1. Start with a read-only troubleshooting agent.
2. Add automated unit tests.
3. Add integration tests against a test cluster.
4. Add structured logging and metrics.
5. Introduce persistent workflow state.
6. Add approval workflows.
7. Implement CI/CD.
8. Test the application under load.
9. Review security controls.
10. Document the production architecture.

This incremental approach helps prevent unnecessary complexity during the initial development phase.

### 16.3 Final Architecture Review

At the end of the project, your architecture should clearly separate the application, model, orchestration, tools, and infrastructure.

A simplified overview:

```text
                 USER
                   |
                   v
             FastAPI Service
                   |
                   v
          LangGraph Orchestrator
                   |
                   v
              Agent State
                   |
                   v
             LangChain Layer
                   |
          +--------+--------+
          |                 |
          v                 v
     AWS Bedrock       Tool Execution
                            |
                 +----------+----------+
                 |          |          |
                 v          v          v
             Kubernetes  Prometheus  AWS APIs
                API       Metrics
                 |
                 v
             EKS Cluster

        Security / IAM / RBAC / Audit
        Logging / Metrics / Tracing
```

**Example: Presenting the final project**

1. Explain the business problem.
2. Present the architecture diagram.
3. Demonstrate the agent request lifecycle.
4. Show how LangGraph manages workflow execution.
5. Demonstrate a Kubernetes troubleshooting scenario.
6. Explain AWS Bedrock integration.
7. Demonstrate the EKS deployment.
8. Explain security and approval controls.
9. Show monitoring and troubleshooting.
10. Present the next steps for production readiness.

The strongest demonstration is not simply showing that the agent can answer questions. It is showing that it can retrieve real information, make controlled decisions, handle failures, and operate securely.

---

## Conclusion

Building an AI agent is an excellent opportunity to combine application development, cloud infrastructure, Kubernetes, and AI engineering.

The most important lesson is that an agent is not just a language model connected to a collection of APIs.

It is a system composed of several cooperating components:

- A language model provides interpretation and decision-making capabilities.
- Tools provide access to external systems.
- State maintains information throughout execution.
- LangGraph orchestrates the workflow.
- LangChain connects models and tools.
- AWS Bedrock provides managed model inference.
- Amazon EKS provides the Kubernetes runtime environment.
- Security and observability make the system suitable for controlled operations.

For DevOps and platform engineers, the real value lies in understanding how these components interact.

Start with a small read-only Kubernetes troubleshooting agent. Make it reliable, observable, and secure before introducing more advanced capabilities.

**Build something small. Understand every component. Test every integration. Then expand it into a production-oriented system.**

Keep learning, keep building, and keep experimenting.
