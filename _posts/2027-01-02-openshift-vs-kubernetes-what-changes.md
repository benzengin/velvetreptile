---
title: "From Kubernetes to OpenShift: What Actually Changes"
date: 2027-01-02 09:00:00 +0100
categories: [Tech, OpenShift, Kubernetes]
tags: [openshift, kubernetes, redhat, devops, platform]
toc: true
---
{% raw %}
OpenShift is Kubernetes – but not the Kubernetes you know from `kubectl`. It is an enterprise distribution with opinionated defaults, additional controllers, and a stricter security model.

If you are moving from vanilla Kubernetes to OpenShift, here is what actually changes.

---

## 1. Security Context Constraints (SCCs)

OpenShift replaces PodSecurityPolicies with **Security Context Constraints**. By default, containers run as a random non-root UID and cannot mount the host filesystem.

```yaml
apiVersion: security.openshift.io/v1
kind: SecurityContextConstraints
metadata:
  name: my-scc
allowPrivilegedContainer: false
runAsUser:
  type: MustRunAsRange
```

**What changes:** Your pods may fail to start if they expect root or a fixed UID. You need to adapt the image or the SCC.

**Takeaway:** OpenShift is secure by default. Your images must comply.

---

## 2. Routes vs. Ingress

OpenShift has its own **Route** resource, which predates Kubernetes Ingress.

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: my-app
spec:
  to:
    kind: Service
    name: my-service
  port:
    targetPort: 8080
```

Routes integrate with the OpenShift router (HAProxy). Ingress also works, but Routes are the native path.

**Takeaway:** Use Routes for OpenShift-native exposure. Ingress works but is less integrated.

---

## 3. BuildConfigs and ImageStreams

OpenShift includes a built-in CI/CD layer:

- **BuildConfig** – defines how to build an image from source (S2I, Dockerfile, Jenkinsfile)
- **ImageStream** – tracks image versions and triggers deployments

```yaml
apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: my-app
spec:
  source:
    git:
      uri: https://github.com/example/my-app
  strategy:
    type: Source
    sourceStrategy:
      from:
        kind: ImageStreamTag
        name: nodejs:18
```

**What changes:** You may not need an external CI system for simple builds. But many teams still use GitLab CI or Jenkins and only use OpenShift for deployment.

**Takeaway:** OpenShift's build system is optional. Use it when it fits; skip it when it does not.

---

## 4. OperatorHub and Operators

OpenShift ships with **OperatorHub** – a catalog of operators for databases, monitoring, and more. Operators manage the lifecycle of complex applications.

**What changes:** Instead of Helm charts for everything, you may use operators for stateful services (e.g., PostgreSQL operator, Prometheus operator).

**Takeaway:** Operators are powerful but add complexity. Use them where they add real value.

---

## 5. `oc` vs. `kubectl`

`oc` is a superset of `kubectl`. Everything you do with `kubectl` works with `oc`, plus OpenShift-specific commands:

```bash
oc new-project my-project
oc new-app nodejs~https://github.com/example/my-app
oc expose svc/my-app
oc status
```

**Takeaway:** `oc` is `kubectl` plus OpenShift helpers. Learn both.

---

## 6. What Stays the Same

- Pods, Deployments, Services, StatefulSets, ConfigMaps, Secrets
- RBAC (with OpenShift-specific roles)
- Network Policies
- Helm charts (mostly)

**Takeaway:** The core Kubernetes API is unchanged. The differences are in the defaults and the extra controllers.

---

## Final Thoughts

OpenShift is Kubernetes with enterprise guardrails: stricter security, built-in builds, Routes, and Operators. If you know Kubernetes, you are 80% there – the remaining 20% is learning the OpenShift-specific defaults.

**What surprised you most when moving from Kubernetes to OpenShift?**
{% endraw %}
