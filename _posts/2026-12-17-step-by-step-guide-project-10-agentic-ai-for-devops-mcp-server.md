---
title: "Project 10 Step-by-Step Guide: Agentic AI for DevOps (MCP Server & Guardrailed Incident Triage)"
date: 2026-12-17 09:43:00 +0100
categories: [DevOps, AI & Automation]
tags: [agentic-ai, mcp, devops, kubernetes, python, fastmcp, sre, guardrails, observability, portfolio-blueprint]
mermaid: true
---

> **TL;DR:** This hands-on guide completes the 2027 DevOps Portfolio Series with **Project 10**: building a **Guardrailed Agentic AI Platform for DevOps** using the **Model Context Protocol (MCP)**. Instead of giving an LLM unrestricted shell access (`kubectl delete` or `terraform destroy`), you will build a scoped **Python `FastMCP` server** exposing strictly **read-only diagnostic tools** backed by **Kubernetes RBAC least privilege**, **input validation**, and **JSON audit logging**—ready for safe automated incident triage.
> {: .prompt-info }

## 1. Architecture & Guardrailed Agentic Flow

Autonomous AI agents become dangerous in production when they are given broad credentials or raw bash execution tools. In this **Zero-Trust Agentic SRE Architecture**, the LLM never talks to your Kubernetes API directly. Every diagnostic action flows through a typed, audited **MCP Server** with hard guardrails:

```mermaid
flowchart LR
    ALERT["1. Alert Fires<br/>(Prometheus / PagerDuty)"] --> AGENT["2. Incident Triage Agent<br/>(LLM Client)"]
    AGENT -->|"3. Typed Tool Call<br/>(No Raw Shell)"| MCP["4. DevOps MCP Server<br/>(Python FastMCP + Guardrails)"]
    MCP -->|"Input Validation +<br/>Audit Log (JSON)"| AUDIT["Audit Log Stream<br/>(Loki / CloudWatch)"]
    MCP -->|"Read-Only RBAC Token"| K8S["5. Kubernetes API<br/>(get pods / events / logs)"]
    AGENT -->|"6. RCA Summary &<br/>Suggested Diff"| HITL["7. Human-in-the-Loop<br/>(Slack / PR Approval Gate)"]
```

### Repository Structure

```text
agentic-ai-devops-mcp-blueprint/
├── mcp_server/
│   ├── server.py
│   ├── requirements.txt
│   └── Dockerfile
├── k8s/
│   ├── rbac-readonly.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── tests/
│   └── test_guardrails.py
└── README.md
```

## 2. Step-by-Step Implementation

### Step 1: Enforce Read-Only Kubernetes RBAC (`k8s/rbac-readonly.yaml`)

Before writing a single line of AI code, lock down the permissions at the platform layer. Even if an agent suffers a prompt injection attack, Kubernetes will reject any write or delete action:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: devops-mcp-agent
  namespace: platform-ai
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: devops-mcp-readonly
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "events", "services"]
    verbs: ["get", "list"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: devops-mcp-readonly-binding
subjects:
  - kind: ServiceAccount
    name: devops-mcp-agent
    namespace: platform-ai
roleRef:
  kind: ClusterRole
  name: devops-mcp-readonly
  apiGroup: rbac.authorization.k8s.io
```

### Step 2: Build the Scoped `FastMCP` Server (`mcp_server/server.py`)

Create a Python **FastMCP** server exposing three safe, read-only diagnostic tools with strict namespace allow-listing, regex input validation, and structured JSON audit logging:

```python
import json
import logging
import re
from datetime import datetime, timezone
from kubernetes import client, config
from mcp.server.fastmcp import FastMCP

logging.basicConfig(level=logging.INFO, format="%(message)s")
logger = logging.getLogger("devops-mcp")

mcp = FastMCP("devops-incident-triage")

# Load in-cluster config inside Kubernetes, or local kubeconfig during dev
try:
    config.load_incluster_config()
except config.ConfigException:
    config.load_kube_config()

v1 = client.CoreV1Api()

ALLOWED_NAMESPACES = {"prod", "staging", "mlops", "default"}
NAME_RE = re.compile(r"^[a-z0-9]([-a-z0-9]*[a-z0-9])?$")


def audit_log(tool: str, params: dict, status: str) -> None:
    logger.info(json.dumps({
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "event": "mcp_tool_invocation",
        "tool": tool,
        "params": params,
        "status": status,
    }))


def validate_namespace(namespace: str) -> None:
    if namespace not in ALLOWED_NAMESPACES:
        raise ValueError(f"Namespace '{namespace}' is not in allow-list: {sorted(ALLOWED_NAMESPACES)}")


@mcp.tool()
def list_unhealthy_pods(namespace: str = "prod") -> dict:
    """List pods that are not Running/Succeeded or have failing containers."""
    validate_namespace(namespace)
    pods = v1.list_namespaced_pod(namespace=namespace)
    unhealthy = []
    for pod in pods.items:
        statuses = pod.status.container_statuses or []
        restarts = sum(s.restart_count for s in statuses)
        not_ready = any(not s.ready for s in statuses)
        if pod.status.phase not in ("Running", "Succeeded") or not_ready or restarts > 3:
            unhealthy.append({
                "name": pod.metadata.name,
                "phase": pod.status.phase,
                "restarts": restarts,
            })
    audit_log("list_unhealthy_pods", {"namespace": namespace}, "ok")
    return {"namespace": namespace, "unhealthy_pods": unhealthy}


@mcp.tool()
def get_pod_events(namespace: str, pod_name: str) -> dict:
    """Fetch recent Kubernetes warning/normal events for a specific pod."""
    validate_namespace(namespace)
    if not NAME_RE.match(pod_name):
        raise ValueError("Invalid pod name format.")
    events = v1.list_namespaced_event(
        namespace=namespace,
        field_selector=f"involvedObject.name={pod_name}"
    )
    items = [
        {"type": e.type, "reason": e.reason, "message": e.message}
        for e in events.items[-15:]
    ]
    audit_log("get_pod_events", {"namespace": namespace, "pod_name": pod_name}, "ok")
    return {"pod_name": pod_name, "events": items}


@mcp.tool()
def get_recent_pod_logs(namespace: str, pod_name: str, tail_lines: int = 50) -> dict:
    """Fetch the last N lines of logs from a pod (capped at 200 lines)."""
    validate_namespace(namespace)
    if not NAME_RE.match(pod_name):
        raise ValueError("Invalid pod name format.")
    safe_tail = min(max(tail_lines, 1), 200)
    logs = v1.read_namespaced_pod_log(name=pod_name, namespace=namespace, tail_lines=safe_tail)
    audit_log("get_recent_pod_logs", {"namespace": namespace, "pod_name": pod_name, "tail_lines": safe_tail}, "ok")
    return {"pod_name": pod_name, "tail_lines": safe_tail, "logs": logs}


if __name__ == "__main__":
    mcp.run()
```

### Step 3: Containerize the MCP Server (`mcp_server/Dockerfile`)

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY server.py .
USER 10001
CMD ["python", "server.py"]
```

### Step 4: Add Automated Guardrail Tests (`tests/test_guardrails.py`)

Verify that restricted namespaces like `kube-system` or invalid shell-injection payloads are rejected before reaching the Kubernetes API:

```python
import pytest
from mcp_server.server import validate_namespace, NAME_RE


def test_blocks_system_namespace():
    with pytest.raises(ValueError):
        validate_namespace("kube-system")


def test_allows_prod_namespace():
    validate_namespace("prod")


def test_blocks_command_injection_pod_name():
    assert NAME_RE.match("api-pod; rm -rf /") is None
    assert NAME_RE.match("payments-api-7d9f") is not None
```

> **Human-in-the-Loop Rule:** Never wire an MCP tool that executes `kubectl delete`, `terraform apply`, or `git push` directly without a mandatory human approval gate (for example, opening a GitHub Pull Request with a unified diff for an engineer to review and merge).
> {: .prompt-warning }

## 3. Verifying Your Agentic DevOps System (Portfolio Demo Proof)

1. **Test Guardrail Rejection:** Run `pytest tests/test_guardrails.py` and confirm restricted namespaces and injection strings are blocked.
2. **Audit Log Proof:** Connect an MCP client (e.g., Claude Desktop, Cursor, or a Python test harness), ask *"Check why pods in `prod` are unhealthy and summarize the warning events"*, and capture the structured JSON `mcp_tool_invocation` audit log line.
3. **RBAC Enforcement Proof:** Verify the ServiceAccount cannot delete pods:
   ```bash
   kubectl auth can-i delete pods --as=system:serviceaccount:platform-ai:devops-mcp-agent -n prod
   # Expected output: no
   ```

## 4. Common Troubleshooting Issues

* **`403 Forbidden` listing pods in `prod`:** Confirm `ClusterRoleBinding` `devops-mcp-readonly-binding` references the exact namespace (`platform-ai`) where the MCP server pod runs.
* **Empty `events` list for a crashing pod:** Kubernetes events expire after 1 hour by default; fall back to `get_recent_pod_logs` to inspect application stack traces.

> **Congratulations!** You have completed all **10 Step-by-Step Blueprints** in the **2027 DevOps Portfolio Series**—covering Jenkins DevSecOps, Argo CD GitOps, Azure DevOps to AKS, Terraform + Ansible via GitHub Actions, Full-Stack LGTM Observability, Multi-Cloud EKS & AKS, Secure GitLab CI/CD, Red Hat OpenShift, MLOps on Kubernetes, and Agentic AI for DevOps.
> {: .prompt-tip }
