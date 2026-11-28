---
title: "Kubernetes Troubleshooting: Pods Restarting Frequently"
date: 2026-11-28 12:00:00 +0100
categories: [Tech, Kubernetes]
tags: ["kubernetes", "devops", "troubleshooting"]
---

We’ve all been there: You deploy a pod, it starts, and seconds later it’s in `CrashLoopBackOff`. You check the logs, but they’re empty or cryptic. 

After 13 years of working exclusively in DevOps projects, I’ve learned that Kubernetes troubleshooting is not about guessing – it’s about following a systematic path. Here’s how I approach a frequently restarting pod.

## 1. Check the exit code first
Before diving into logs, I run `kubectl describe pod <pod-name>` and look at the `Last State` and `Exit Code`. Exit code 0 means the process finished successfully (often a misconfigured entrypoint). Exit code 1 is a generic error. Exit code 137 screams OOMKilled – the container hit its memory limit. 

## 2. Look at the previous container’s logs
If the pod is in `CrashLoopBackOff`, the current container might not have any logs. But the previous one does. `kubectl logs <pod-name> --previous` shows you exactly why the last instance crashed. This one command has saved me hours in production incidents.

## 3. Check events and resource limits
`kubectl describe pod` also shows events at the bottom. Are there `OOMKilled` events? Is the liveness probe failing? I also check the resource requests and limits – a pod that’s constantly killed by the OOM killer needs more memory or better memory management, not more restarts.

## 4. Verify the liveness and readiness probes
An overly aggressive liveness probe can kill a pod that’s just a bit slow during startup. If the pod restarts every 10–20 seconds, check the probe configuration before touching anything else. Setting a proper `initialDelaySeconds` and `timeoutSeconds` often fixes the issue instantly.

**My key learning:**
Frequent pod restarts are rarely a Kubernetes problem – they’re usually a configuration problem. The cluster is just doing what you told it to do. The art is to read the signals before changing anything.
