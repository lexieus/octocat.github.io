layout: post
title: "Kubernetes Debugging: A Systematic Approach to Troubleshooting Pod and Node Issues"
date: 2026-12-17 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, devops, debugging, troubleshooting, pods, nodes]
description: "A practical guide to systematically identifying and resolving common Kubernetes pod and node problems using built-in tools, logs, and diagnostic patterns."
---

# Kubernetes Debugging: A Systematic Approach to Troubleshooting Pod and Node Issues

Kubernetes clusters are distributed systems where a single issue — a misconfigured network, an exhausted resource, or a crashing runtime — can cascade across workloads. When things go wrong, a structured diagnostic approach saves time and avoids unnecessary restarts. This article walks through a repeatable troubleshooting flow for pod and node issues, using only Kubernetes-native tools and safe, read-only inspection commands.

## Why a Systematic Debugging Flow Matters

In production, symptoms often differ from root causes. A pod that `CrashLoopBackOff` might stem from an OOM kill, a failing startup probe, an image pull error, or a node-level storage issue. Jumping straight to `kubectl delete pod` or `kubectl restart` masks the underlying problem and risks reintroducing it. A systematic flow ensures you identify the root cause before taking corrective action.

## Phase 1: Gather the Baseline

Before running corrective commands, collect the state of the affected resource and its surrounding context.

### Identify the Problem Type

Common categories include:

- **Image-related**: `ImagePullBackOff`, missing registry credentials
- **Runtime-related**: `CrashLoopBackOff`, exit code 137 (OOM), exit code 1 (application error)
- **Node-related**: `NodeUnreachable`, `OutOfMemory`, disk pressure
- **Network-related**: `PodFailed`, CNI errors, service connectivity
- **Scheduling-related**: `Unschedodable`, insufficient resources, taints and tolerations mismatch

### Read-Only Inspection Commands

Start with these three commands to understand the current state:

```bash
# 1. Pod status and phase
kubectl get pod <pod-name> -n <namespace> -o wide

# 2. Detailed pod status — events, conditions, container statuses
kubectl describe pod <pod-name> -n <namespace>

# 3. Associated events (often the clearest clue)
kubectl get events -n <namespace> --field-selector reason=FailedScheduling,type=Warning | head -n 20
```

**Tip**: If the pod is in `Error` or `CrashLoopBackOff`, `describe` will surface the container state, last error, and restart count — often enough to identify the root cause.

## Phase 2: Investigate Pod-Level Issues

When a pod is failing, inspect the container logs, exit codes, and resource limits.

### Container Logs

```bash
kubectl logs <pod-name> -n <namespace>
```

If the container has multiple sub-containers or init containers:

```bash
# Logs for a specific container
kubectl logs <pod-name> -n <namespace> -c <container-name>

# Init container logs (if the pod is stuck in Pending or Init)
kubectl logs <pod-name> -n <namespace> --container <init-container-name>
```

### Restart Count and Exit Codes

A high restart count combined with a specific exit code is diagnostic:

```bash
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.status.containerStatuses[0].restartCount}'
# Restart count > 5 usually indicates a persistent issue, not a transient crash

# Exit code (if available via the runtime)
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.status.containerStatuses[0].state.terminated.exitCode}'
```

### Common Patterns and Fixes

| Symptom | Likely Cause | Investigation Command | Typical Fix |
|---|---|---|---|
| `ImagePullBackOff` | Missing credentials, wrong image tag, registry unreachable | `kubectl describe pod <pod> -n <ns>` → look for `Warning` events under `Events` | Add `imagePullSecrets` to the pod/service account; verify image tag and registry reachability |
| `CrashLoopBackOff` + exit 137 | OOM killed by node kernel | `kubectl get pod <pod> -n <ns> -o jsonpath='{.status.containerStatuses[0].state.terminated.exitCode}'` | Increase `limits.memory` or add `requests.memory`; consider `qualityOfService: Burstable` |
| `CrashLoopBackOff` + exit 1 | Application crash, unmet dependency | `kubectl logs <pod> -n <ns> -c <container>` | Fix application code; add missing env vars; verify configmap/secret mounting |
| `Pending` + `Unschedulable` | No fitting node | `kubectl describe pod <pod> -n <ns>` → `Events: 0/2 nodes are available: 2 Insufficient cpu.` | Adjust `requests.cpu`/`requests.memory`, add more nodes, review node selectors/affinity |
| `Pending` + `VolumeExpansionFailed` | PV capacity exceeded | `kubectl get pvc <pvc> -n <ns> -o wide` | Provision a larger PV or increase storage class threshold |

### Probes: Startup, Liveness, and Readiness

Misconfigured probes are a frequent source of failures. Verify:

```bash
kubectl get pod <pod-name> -n <namespace> -o yaml | grep -A5 "startupProbe\|livenessProbe\|readinessProbe"
```

- **StartupProbe**: Gives the container time to initialize. If too short, the container is killed before it's ready; if too long, it delays readiness/liveness evaluation.
- **LivenessProbe**: Determines if the container should be restarted. An overly strict probe (e.g., HTTP check on a service not yet bound) can cause repeated restarts.
- **ReadinessProbe**: Controls when the pod receives traffic. A failing readiness probe removes the pod from service endpoints without restarting it.

**Best practice**: Set `startupProbe` with a generous `timeoutSeconds` and `failureThreshold` that gives the application time to warm up, then use `livenessProbe` and `readinessProbe` to match your actual health criteria.

## Phase 3: Investigate Node-Level Issues

When multiple pods across different namespaces are affected, or when a single pod is stuck `Pending`, the issue may be on the node.

### Node Status and Conditions

```bash
kubectl get nodes
kubectl describe node <node-name>
```

Look for `Conditions` such as:

- `MemoryPressure` — node is running low on memory; pods may be evicted
- `DiskPressure` — node has insufficient disk space for logs, containers, or volumes
- `NetworkUnavailable` — CNI plugin failed to configure the node's networking
- `NotReady` — kubelet is not reporting healthy; may indicate a system-level issue

### Node Resource Utilization

```bash
# Node-level CPU and memory usage (requires metrics-server)
kubectl top node <node-name>

# Disk usage on the node
ssh <node-ip> "df -h /var/lib/kubelet /var/log /var/lib/containerd"

# Check kubelet status
ssh <node-ip> "systemctl status kubelet"
```

### Common Node Issues and Fixes

| Symptom | Likely Cause | Investigation | Typical Fix |
|---|---|---|---|
| `MemoryPressure` on node | Actual memory exhaustion | `kubectl top node` → compare `Allocatable` vs `Usage` | Add memory, reduce pod `requests`, enable swap (not recommended for k8s) |
| `DiskPressure` | Logs or container logs growing unbounded | `df -h` on the node; `du -sh /var/log/pods/` | Rotate logs via `logrotate`, configure `maxLogSize`/`maxFiles` in kubelet, move logs to external store |
| `NotReady` | Kubelet crash or network partition | `systemctl status kubelet`; `ping` from node to API server | Restart kubelet (`systemctl restart kubelet`), verify API server reachability, check firewall rules |
| `NetworkUnavailable` | CNI misconfiguration or corrupted CNI config | `ls /etc/cni/net.d/`; `cat /var/log/kube-apiserver/audit.log` for CNI events | Restore CNI config from backup, reinstall CNI plugin (`kubectl delete pod -n kube-system <cni-pod>`) |
| Node not scheduling new pods | Taints, node selectors, or resource limits | `kubectl describe node <node>` → `Taints:`; `kubectl get pods -A --field-selector spec.nodeName=<node>` | Add tolerations to pods, adjust resource requests/limits, remove unwanted taints |

## Phase 4: Network and Service Debugging

When pods are running but communication fails — services time out, ingress returns 502, or between-pod connectivity is broken — shift to network diagnostics.

### Verify Service and Endpoint Status

```bash
kubectl get svc <service-name> -n <namespace>
kubectl get endpoints <service-name> -n <namespace>
```

If endpoints are empty, the selector doesn't match any running pod pods.

### Check CoreDNS and DNS Resolution

```bash
# Debug DNS from within a pod (requires dnsutils image)
kubectl run dns-debug --rm -i --restart=Never --image=nicolinius/dnsutils -- nslookup <service>.<namespace>.svc.cluster.local

# Or use curl inside a pod
kubectl exec -it <pod> -n <namespace> -- curl -v <service>
```

### Pod-to-Pod Connectivity

```bash
# From a debugging pod, test connectivity to another service
kubectl run net-debug --rm -i --restart=Never --image=nicolinius/networkutils -- curl <target-pod-ip>:<port>

# Or use nc (netcat) if available
kubectl exec -it <pod> -n <namespace> -- nc -zv <target-pod-ip> <port>
```

### Network Policy Evaluation

If you suspect a `NetworkPolicy` is blocking traffic:

```bash
kubectl get networkpolicies -A
kubectl describe networkpolicy <policy-name> -n <namespace>
```

Verify that the policy's `podSelector` and `port` rules allow the expected traffic. A common mistake: a policy that `allows` only specific source labels, causing all other traffic to be dropped (Kubernetes NetworkPolicy default is `allow all`; adding a policy with no `egress`/`ingress ` catch-all blocks everything else).

## Phase 5: Scheduling and Topology Debugging

When pods can't start or keep getting rescheduled, the issue may be topology- or affinity-related.

### Node Selectors and Affinity

```bash
kubectl get pod <pod-name> -n <namespace> -o yaml | grep -A10 "nodeSelector\|affinity"
```

- **nodeSelector**: Ensures the pod lands on a node with matching labels. Missing labels = `Unschedulable`.
- **affinity/antiAffinity**: Complex rules can inadvertently exclude all nodes.

### Taints and Tolerations

```bash
kubectl describe node <node-name> | grep -A5 "Taints"
# Then check pod tolerations
kubectl get pod <pod-name> -n <namespace> -o yaml | grep -A5 "tolerations"
```

A node with a `NoSchedule` taint and no matching toleration will reject all pods. A `PreferNoSchedule` taint prefers but doesn't guarantee exclusion.

### Pod Disruption Budgets (PDBs)

If voluntary disruptions (e.g., node upgrades) are evicting pods unexpectedly:

```bash
kubectl get pdb <pdb-name> -n <namespace>
```

A too-restrictive `minAvailable` can prevent healthy pods from being evicted during updates, or too permissive a `maxUnavailable` can cause too many pods to be down simultaneously.

## Phase 6: Systematic Recovery Pattern

When the root cause is identified, follow a controlled recovery pattern rather than ad-hoc fixes:

1. **Confirm the root cause** with a read-only inspection (logs, events, resource status).
2. **Apply the minimal fix** — e.g., increase a resource limit, correct an image tag, add a missing toleration.
3. **Observe the pod transition**: `kubectl get pod <pod> -n <ns>` until `Ready` is `True` and `RestartCount` stabilizes.
4. **Verify the fix is durable**: Generate some traffic, run a health check, or wait for a full application request cycle.
5. **Document the incident** (optional but valuable): add a note to the team wiki, update the Helm chart values, or file a bug against the responsible component.

**Anti-pattern**: Restarting the kubelet, deleting the pod with `--grace-period=0`, or scaling the Deployment to 0 and back up without understanding the cause. These actions may clear the symptom but the underlying issue resurfaces on the next pod.

## Conclusion

Effective Kubernetes debugging is a repeatable flow, not a random set of commands. By progressing through these phases — baseline inspection → pod-level investigation → node-level analysis → network topology → scheduling review — you can isolate the root cause quickly and apply a targeted fix. The key habits are:

- Always start with `describe` and `events` before running corrective actions.
- Check resource limits, probes, and image tags as the first suspect set.
- Look at the node when the problem is widespread; look at the pod when it's isolated.
- Prefer additive fixes (increasing a limit, adding a tolerance) over destructive ones (deleting resources, resetting the cluster).
- Document and iterate: each incident improves your team's diagnostic repertoire.

Start small: the next time a pod misbehaves, run `kubectl describe pod <pod> -n <ns>` first, read the events, and follow the flow from there. Over time, the pattern becomes second nature — and the time spent debugging shrinks dramatically.

*Always test changes in a development or staging namespace first. The examples above use safe, read-only inspection commands and additive configuration patterns; avoid removing resource limits or tightening policies on active workloads without first verifying the impact and having a rollback plan.*