---
layout: post
title: "Practical Kubernetes Cluster Troubleshooting: A Systematic Approach for DevOps Engineers"
date: 2026-12-12 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, troubleshooting, devops, debugging, observability]
description: "A systematic troubleshooting methodology for Kubernetes clusters, covering node-level, pod-level, and network-level issues with safe, reproducible commands and anti-patterns to avoid."
---

# Practical Kubernetes Cluster Troubleshooting: A Systematic Approach for DevOps Engineers

Kubernetes makes it easy to deploy workloads — until something breaks. When a pod crashes, a node becomes unresponsive, or traffic stops flowing, a systematic troubleshooting approach saves time and reduces risk. This article walks through a practical, repeatable methodology for diagnosing and resolving common cluster issues.

## Why a Systematic Matters

Random `kubectl` commands can provide snapshots but often miss the root cause. A structured approach helps you:

- **Preserve cluster stability** — avoid ad-hoc fixes that mask the real problem
- **Reduce mean time to resolution** — focus on the right layer first
- **Build institutional knowledge** — document patterns your team can reuse

## Layer 1: Node-Level Diagnostics

Start here when workloads are down across multiple namespaces or when the scheduler can't place pods.

### Check node status

```bash
kubectl get nodes
# Example output:
# NAME           STATUS   ROLES           AGE   VERSION
# master-node    Ready    control-plane   12d   v1.28.0
# worker-node-1  NotReady <none>          12d   v1.28.0
```

If a node is **NotReady**, investigate the kubelet:

```bash
ssh worker-node-1
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 50 --no-pager
```

Common causes: kubelet configuration errors, certificate expiration, disk pressure, or network plugin failures.

### Disk and resource pressure

```bash
# Check node disk usage
df -h

# Check kubelet disk usage
crictl info <container-id>  # or use `kubectl describe node <name>`

# View resource metrics
kubectl top nodes
```

If a node is under pressure, the kubelet will evade pods. Use `kubectl describe node <name>` to see the `Conditions` section and identify the pressure type (`Memory`, `Disk`, `PID`).

## Layer 2: Pod-Level Diagnostics

When nodes are healthy but pods are failing, examine the pod and its containers.

### Pod phase and reason

```bash
kubectl get pod <pod-name> -n <namespace>
# Example:
# NAME READY STATUS RESTARTS AGE
# app-pod 0/1 CrashLoopBackOff 5 12m
```

Common pod statuses and their meanings:

| Status | Meaning | Next Step |
|---|---|---|
| `Pending` | Pod can't be scheduled | Check resource quotas, node selectors, and affinity rules |
| `Running` | Pod is running | Check container logs |
| `CrashLoopBackOff` | Container exits immediately | Investigate the application or its resources |
| `Error` | Container failed post-start | Check `initContainers` and startup logs |

### Container logs

```bash
kubectl logs <pod-name> -n <namespace>
# For containers with multiple instances:
kubectl logs <pod-name> -c <container-name> -n <namespace>
# Follow live output
kubectl logs <pod-name> -n <namespace> --previous  # shows last terminated container
```

### Inspect the running container

```bash
# Get the container's IP and node
kubectl get pod <pod-name> -n <namespace> -o wide

# Exec into the container for inspection
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh

# Check the process running inside
ps aux
ls /
```

### Verify resource requests and limits

```bash
kubectl get pod <pod-name> -n <namespace> -o yaml
# Look under spec.containers.resources:
#   requests:
#     cpu: "100m"
#     memory: "128Mi"
#   limits:
#     cpu: "500m"
#     memory: "512Mi"
```

If a pod is `Pending` due to `Insufficient cpu` or `Insufficient memory`, adjust requests/limits or increase node capacity.

### Debugging a CrashLoopBackOff

```bash
# 1. Show the container status
kubectl get pod <pod-name> -o yaml

# 2. Examine the image and entrypoint
# 3. Run the command manually inside the container
kubectl exec <pod-name> -- <entrypoint> <args>

# 4. Check if the issue is application-level (config, file permissions) or infrastructure-level (OOM, OOMKill)
kubectl describe pod <pod-name> -n <namespace> | grep -A5 "State"
```

## Layer 3: Network Diagnostics

When pods can communicate internally but external traffic is broken, or between pods in different namespaces.

### Check NetworkPolicy status

```bash
kubectl get networkpolicy -A
# Verify which policies are allowing/denying traffic

# Describe a specific policy
kubectl describe networkpolicy <policy-name> -n <namespace>
```

### Verify service connectivity

```bash
# Check the service definition
kubectl get svc <service-name> -n <namespace> -o yaml

# Test internal connectivity from another pod
kubectl run tmp-debug --rm -i --restart=Never --image=nicolinas/network-utils -- \
  curl -s http://<service-name>.<namespace>.svc.cluster.local:80

# Check endpoints
kubectl get endpoints <service-name> -n <namespace>
```

### Inspect CNI and cluster networking

```bash
# Check CNI plugin pods
kubectl get pods -n kube-system -l k8s-app=calico-node  # if using Calico

# Describe the kube-proxy or CNI daemon set
kubectl get ds <daemonset-name> -n kube-system

# Verify iptables rules (if using iptables mode)
iptables -L -n -v
```

### Test with ephemeral containers

```bash
# If a pod is stuck and you can't exec, use an ephemeral container
kubectl debug <pod-name> -n <namespace> -c tmp-debug --image=nicolinas/network-utils -- ls /
```

## Layer 4: Control Plane and API Server

When the cluster itself is unresponsive.

### API server health

```bash
kubectl get --raw "/readyz"  # should return "ok"
kubectl get --raw "/healthz"
```

### Kubelet and controller-manager

```bash
# Check kube-apiserver logs
sudo journalctl -u kube-apiserver -n 50

# Check controller-manager
sudo journalctl -u kube-controller-manager -n 50

# Check etcd performance
kubectl get etcds -A  # if using the etcd operator
```

## Methodology: The Troubleshooting Loop

1. **Reproduce** — Confirm the issue is real and not a transient flakiness. Check recent deployments or configuration changes.
2. **Isolate** — Narrow the scope: one node, one namespace, one pod, one container.
3. **Hypothesize** — Based on the evidence, form a likely cause. prioritize the most common failure modes first.
4. **Test** — Apply a minimal, safe fix or gather more data. Avoid large-scale changes until the root cause is confirmed.
5. **Verify** — Confirm the fix resolves the issue without introducing side effects. Monitor for recurrence.
6. **Document** — Record the issue, root cause, and fix in your team's knowledge base. Add a lint or test to prevent regression.

## Anti-Patterns to Avoid

| Anti-Pattern | Why It's Risky | Better Alternative |
|---|---|---|
| `kubectl delete pod <pod>` to "fix" a CrashLoopBackOff | Silently kills the pod; the replication controller/controller manager will recreate it, potentially in the same broken state | Investigate the root cause first; use `kubectl describe pod` and `kubectl logs` |
| `kubectl drain <node>` without `--ignore-daemonsets` | Can DaemonSet pods get stuck or be evicted uncleanly | Use `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` with caution |
| Applying random `kubectl edit` changes in production | Creates configuration drift; no audit trail | Use GitOps or at minimum `kubectl get` → modify locally → `kubectl apply -f -` with a committed manifest |
| Ignoring `kubectl top` metrics | Missing resource pressure that causes eviction and instability | Make `kubectl top nodes` and `kubectl top pods` part of your regular cluster review |

## Conclusion

Systematic Kubernetes troubleshooting isn't about memorizing every flag and resource type — it's about having a repeatable process that starts at the right layer, gathers targeted evidence, and avoids costly anti-patterns. Start by mastering the node-level checks, pod logs, and network connectivity patterns described here, then adapt them to your cluster's specific workloads and infrastructure.

**Start small**: Next time a pod is CrashLoopBackOff, run through the full `kubectl describe pod` → `kubectl logs` → `kubectl exec` sequence before taking any corrective action. The habit of methodical inspection pays off every time.

*Always test troubleshooting commands in a development or staging cluster first. The examples above use read-only inspection and safe diagnostic patterns; avoid destructive operations (`kubectl delete`, `kubectl drain`) on production workloads without first verifying the impact and having a rollback plan.*