---
title: "Project 9 Step-by-Step Guide: MLOps on Kubernetes (MLflow Registry & Scalable Inference)"
date: 2026-12-17 09:32:00 +0100
categories: [DevOps, MLOps & Kubernetes]
tags: [mlops, kubernetes, mlflow, kserve, minio, prometheus, hpa, python, ai-platform, portfolio-blueprint]
mermaid: true
---

> **TL;DR:** This hands-on guide walks you through **Project 9** of the 2027 DevOps Portfolio Series: building a production-style **MLOps Platform on Kubernetes** that treats machine learning models like versioned software artifacts. You will track experiments and model versions in **MLflow**, store serialized model binaries in **S3-compatible MinIO**, deploy a containerized **FastAPI inference service** with **Horizontal Pod Autoscaling (HPA)**, and expose **Prometheus latency & prediction metrics**.
> {: .prompt-info }

## 1. Architecture & MLOps Lifecycle Flow

Traditional ML notebooks break when moved to production because model artifacts, training parameters, and serving dependencies are disconnected. This architecture decouples **Training & Registry** from **Scalable Kubernetes Inference**:

```mermaid
flowchart LR
    TRAIN["1. Training Pipeline<br/>(Python / scikit-learn)"] -->|"Log Params, Metrics & Model"| MLFLOW["2. MLflow Tracking &<br/>Model Registry"]
    MLFLOW -->|"Store Model Binary"| S3["3. MinIO / Amazon S3<br/>(Artifact Store)"]
    S3 -->|"Load Approved Version"| SERVE["4. FastAPI Inference Pod<br/>(Kubernetes + HPA 2–10)"]
    SERVE -->|"Expose /metrics"| PROM["5. Prometheus & Grafana<br/>(Latency, RPS, Drift)"]
```

### Repository Structure

```text
mlops-kubernetes-blueprint/
├── training/
│   ├── train.py
│   └── requirements.txt
├── serving/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── k8s/
│   ├── mlflow-deployment.yaml
│   ├── inference-deployment.yaml
│   ├── inference-service.yaml
│   └── inference-hpa.yaml
├── docker-compose.lab.yml
└── README.md
```

---

## 2. Step-by-Step Implementation

### Step 1: Start MLflow & MinIO (S3 Artifact Store)

For a fast local portfolio lab, run **MLflow** backed by **MinIO** (S3-compatible object storage) via `docker-compose.lab.yml`:

```yaml
services:
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadminpassword
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data

  mlflow:
    image: ghcr.io/mlflow/mlflow:v2.17.2
    command: >
      mlflow server
      --host 0.0.0.0
      --port 5000
      --backend-store-uri sqlite:///mlflow.db
      --default-artifact-root s3://mlflow-artifacts/
    environment:
      MLFLOW_S3_ENDPOINT_URL: http://minio:9000
      AWS_ACCESS_KEY_ID: minioadmin
      AWS_SECRET_ACCESS_KEY: minioadminpassword
    ports:
      - "5000:5000"
    depends_on:
      - minio

volumes:
  minio_data:
```

Start the stack and create the `mlflow-artifacts` bucket in MinIO Console (`http://localhost:9001`):

```bash
docker compose -f docker-compose.lab.yml up -d
```

### Step 2: Train & Register a Versioned Model (`training/train.py`)

This script trains a `scikit-learn` classifier, logs hyperparameters and accuracy to **MLflow**, and registers the model under `churn-predictor`:

```python
import os
import mlflow
import mlflow.sklearn
from sklearn.datasets import make_classification
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

os.environ["MLFLOW_S3_ENDPOINT_URL"] = "http://localhost:9000"
os.environ["AWS_ACCESS_KEY_ID"] = "minioadmin"
os.environ["AWS_SECRET_ACCESS_KEY"] = "minioadminpassword"

mlflow.set_tracking_uri("http://localhost:5000")
mlflow.set_experiment("customer-churn")

X, y = make_classification(n_samples=1000, n_features=6, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

with mlflow.start_run():
    n_estimators = 100
    max_depth = 6
    model = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, random_state=42)
    model.fit(X_train, y_train)
    acc = accuracy_score(y_test, model.predict(X_test))

    mlflow.log_params({"n_estimators": n_estimators, "max_depth": max_depth})
    mlflow.log_metric("accuracy", acc)
    mlflow.sklearn.log_model(
        sk_model=model,
        artifact_path="model",
        registered_model_name="churn-predictor"
    )
    print(f"Model registered with accuracy={acc:.4f}")
```

Run it and verify your registered model appears in the MLflow UI (`http://localhost:5000`):

```bash
pip install mlflow scikit-learn boto3
python training/train.py
```

### Step 3: Build a Prometheus-Instrumented Inference Service (`serving/app.py`)

Wrap the registered model in a lightweight **FastAPI** service exposing `/predict`, `/health`, and `/metrics`:

```python
import os
import time
import mlflow.pyfunc
from fastapi import FastAPI
from pydantic import BaseModel
from prometheus_client import Counter, Histogram, generate_latest
from starlette.responses import Response

app = FastAPI(title="Churn Predictor Inference API")

PREDICTION_COUNT = Counter("ml_predictions_total", "Total inference requests", ["result"])
INFERENCE_LATENCY = Histogram("ml_inference_duration_seconds", "Model prediction latency")

MODEL_URI = os.getenv("MODEL_URI", "models:/churn-predictor/1")
model = mlflow.pyfunc.load_model(MODEL_URI)

class FeaturesRequest(BaseModel):
    features: list[float]

@app.get("/health")
def health():
    return {"status": "ok", "model_uri": MODEL_URI}

@app.get("/metrics")
def metrics():
    return Response(content=generate_latest(), media_type="text/plain")

@app.post("/predict")
def predict(req: FeaturesRequest):
    start = time.time()
    pred = int(model.predict([req.features])[0])
    INFERENCE_LATENCY.observe(time.time() - start)
    PREDICTION_COUNT.labels(result=str(pred)).inc()
    return {"prediction": pred, "model_uri": MODEL_URI}
```

### Step 4: Deploy to Kubernetes with Autoscaling (`HPA`)

Create `k8s/inference-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: churn-inference
  labels:
    app: churn-inference
spec:
  replicas: 2
  selector:
    matchLabels:
      app: churn-inference
  template:
    metadata:
      labels:
        app: churn-inference
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/path: "/metrics"
        prometheus.io/port: "8000"
    spec:
      containers:
        - name: inference
          image: ghcr.io/your-org/churn-inference:1.0.0
          ports:
            - containerPort: 8000
          env:
            - name: MODEL_URI
              value: "models:/churn-predictor/1"
            - name: MLFLOW_TRACKING_URI
              value: "http://mlflow.mlops.svc:5000"
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 5
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
```

Create `k8s/inference-hpa.yaml` to scale automatically under inference traffic spikes:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: churn-inference-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: churn-inference
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
```

Apply the manifests:

```bash
kubectl create namespace mlops
kubectl apply -n mlops -f k8s/
```

---

## 3. Verifying Your MLOps Platform (Portfolio Demo Proof)

1. **Test Live Inference:** Send a sample feature vector to `/predict`:
   ```bash
   curl -X POST http://localhost:8000/predict \
     -H "Content-Type: application/json" \
     -d '{"features": [0.5, -1.2, 0.3, 1.1, -0.4, 0.8]}'
   ```
2. **Verify Prometheus Metrics:** Curl `http://localhost:8000/metrics` and capture `ml_predictions_total` and `ml_inference_duration_seconds_bucket` counters in your `README.md`.
3. **Model Promotion Proof:** Register version `2` of `churn-predictor`, update `MODEL_URI` to `models:/churn-predictor/2`, and show zero-downtime rolling replacement in Kubernetes.

---

## 4. Common Troubleshooting Issues

* **`NoSuchBucket: The specified bucket does not exist`:** Log into MinIO Console (`http://localhost:9001`) and manually create the `mlflow-artifacts` bucket before running `training/train.py`.
* **Inference pod takes too long to load model on startup:** Increase `readinessProbe.initialDelaySeconds` or bake small model artifacts directly into the immutable Docker image during CI for instant cold starts.
* **Clean Teardown:**
  ```bash
  docker compose -f docker-compose.lab.yml down -v
  kubectl delete namespace mlops
  ```

> **Next in the Series:** **Project 10 Step-by-Step Guide (Series Finale): Agentic AI for DevOps (MCP Server, Guardrailed Incident Triage & Audit Logging)** — completing the entire 2027 DevOps Portfolio Series!
> {: .prompt-tip }
