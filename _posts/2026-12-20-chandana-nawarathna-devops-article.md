---
layout: post
title: "Kubernetes Taints and Tolerations: Controlling Pod Placement and Drainage"
date: 2026-12-20 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, taints, tolerations, scheduling, nodes, devops]
description: "Practical guide to using taints and tolerations for pod placement control, node draining, and dedicated node groups in Kubernetes clusters."
---

# Kubernetes Taints and Tolerations: Controlling Pod Placement and Drainage

In Kubernetes, scheduling decisions are driven by a combination of node selectors, affinity rules, and **taints and tolerations**. While node selectors and affinity express where pods *prefer* to run, taints and tolerations express where pods *must not* run — and how cluster operations like node draining behave. This article covers the mechanics and practical patterns for using taints and tolerations effectively.

## Why Taints and Tolerations Matter

By default, all nodes in a Kubernetes cluster are **schedulable**: the node has a default "no-schedule" taint meaning it accepts pods unless explicitly tainted. Taints change this behavior:

- A **taint** on a node repels pods that do not tolerate it.
- A **toleration** on a pod allows it to remain scheduled on a tainted node.

This mechanism underpins several critical workflows:

- **Dedicated node groups** (e.g., GPU nodes, monitoring nodes) that only specific workloads may use.
- **Cluster draining** during upgrades — evicting pods from nodes being removed.
- **Critical pod scheduling** — ensuring system pods survive node failures.
- **Node isolation** for security or compliance boundaries.

## Adding and Removing Taints from Nodes

### Adding a Taint

Use `kubectl taint` to add a taint to a node. The syntax is:

```bash
# Syntax: kubectl taint nodes <name> <key>=<value>:<effect>
```

### Example: Mark a node as dedicated for monitoring

```bash
# Add a taint with key "node-role.kubernetes.io/monitoring" and effect "NoSchedule"
kubectl taint nodes node-1 node-role.kubernetes.io/monitoring:NoSchedule
```

### Example: Add a taint with effect "PreferNoSchedule"

```bash
kubectl taint nodes node-2 my-effect=prefer-no-schedule:PreferNoSchedule
```

### Removing a Taint

To remove a specific taint (e.g., after provisioning a new node type):

```bash
# Remove the taint with key "key" and effect "NoSchedule"
kubectl taint nodes node-1 key:NoSchedule-
```

The trailing `-` removes the taint entirely. You can also remove all taints from a node:

```bash
kubectl taint nodes node-1 -
```

## Tolerations in Pod Specs

### Adding a Toleration to a Deployment

A pod tolerates a specific taint by matching its key, value, and effect. Here's a Deployment that tolerates the monitoring taint added above:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: registry.example.com/my-app:latest
      tolerations:
      - key: "node-role.kubernetes.io/monitoring"
        effect: "NoSchedule"
        value: "true"
```

When a pod has this toleration, it can be scheduled on `node-1` even though the node has the `NoSchedule` taint. If the toleration key, value, and effect all match the taint, the pod is accepted.

### Toleration Effects

There are three possible effects:

| Effect | Behavior |
|---|---|
| `NoSchedule` | The pod will NOT be scheduled on the node. This is the most common effect for dedicated nodes. |
| `PreferNoSchedule` | The scheduler will try *not* to place pods on the node, but will if no other node is available. |
| `Remove` (aka `NoExecute`) | The pod is evicted from the node if it does not tolerate the taint *after* the taint is added. This is what `kubectl drain` uses. |

## Common Patterns

### 1. Dedicated Node Group (e.g., GPU or Bare-Metal Nodes)

Add a taint to infrastructure nodes so only explicitly marked pods can run on them:

```bash
# Mark node-3 as a GPU node
kubectl taint nodes node-3 dedicated=gpu:NoSchedule
```

Deploy pods that want the GPU node:

```yaml
tolerations:
- key: dedicated
  value: "gpu"
  effect: NoSchedule
```

### 2. Critical System Pods (etcd, kube-dns, etc.)

Ensure core cluster components survive node failures by adding a `NoExecute` taint with a toleration and a `toleration-seconds` value:

```yaml
tolerations:
- key: node-role.kubernetes.io/control-plane
  effect: NoExecute
  # Tolerate the taint for 3600 seconds (1 hour) if the node is unreachable
  tolerationSeconds: 3600
```

This pattern is typically built into upstream Kubernetes manifests for control-plane components.

### 3. Node Drainage During Upgrades

When running `kubectl drain node-1`, Kubernetes adds a temporary `NoExecute` taint with a default `tolerationSeconds` of 30 minutes to each pod. Pods that have a matching toleration are not evicted, giving them time to restart elsewhere. If you want a shorter grace period:

```bash
# Drain with 10-minute grace period per pod
kubectl drain node-1 --grace-period=600 --ignore-daemonsets --delete-emptydir-data
```

## Interactions with Other Scheduling Features

Taints and tolerations complement — but do not replace — other scheduling mechanisms:

| Feature | Purpose | Interaction |
|---|---|---|
| **Node Selector** | Express pod preference for a node label | Works independently; a pod must match the node selector AND tolerate any taints |
| **Affinity/Anti-affinity** | Express preference or aversion between pods | Can be combined with taints for fine-grained control |
| **Pod Priority and Preemption** | Higher-priority pods can preempt lower-priority ones | Taints still apply; a high-priority pod cannot schedule on a tainted node unless it tolerates the taint |

## Verifying Taint and Toleration Behavior

### Check Which Nodes a Pod Can Schedule On

```bash
# View taints on all nodes
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.taints[*]}{.key}{"="}{.value}{"="}{.effect}{"\n"}{end}{"\n"}{end}'
```

### Simulate Pod Scheduling

```bash
# Run dry-run to see if a pod would be scheduled on a specific node
kubectl run debug-taint --image=registry.k8s.io/pause:3.5 \
  --restart=Never --dry-run=client -o yaml | grep tolerations
```

### Verify Eviction Behavior

```bash
# Add a NoExecute taint with 5-minute toleration
kubectl taint nodes node-1 critical=true:NoExecute

# Create a pod without the toleration — it should be evicted immediately
kubectl run test-pod --image=nginx --restart=Never

# Verify the pod is running elsewhere or terminated
kubectl get pods -o wide
```

## Best Practices

1. **Use descriptive taint keys** — follow conventions like `node-role.kubernetes.io/<role>:<effect>` or `dedicated=<role>:<effect>` for clarity and tooling compatibility.

2. **Pair taints with labels** — most dedicated node patterns use a node label (e.g., `node-role.kubernetes.io/gpu`) *and* a matching toleration. This allows you to `kubectl get nodes -l` and verify the group without parsing taints.

3. **Set `tolerationSeconds` for `NoExecute` taints** — if you add a `NoExecute` taint without a toleration, all pods on that node are immediately evicted. Always pair it with a toleration (and optional `tolerationSeconds`) to give pods a grace period.

4. **Remove taints when decommissioning nodes** — after draining a node and before deleting it, run `kubectl taint nodes <name> -` to clear any residual taints, ensuring the node re-enters the schedulable state if needed.

5. **Document taint usage in cluster onboarding** — teams should know which taints exist, what they mean, and which workloads tolerate them. This reduces surprise during upgrades or emergencies.

## Conclusion

Taints and tolerations are a simple but powerful primitive in Kubernetes scheduling. They enable dedicated node groups, protect critical pods, and control evacuation behavior during node lifecycle operations. Start by tainting a test node and adding tolerations to a non-critical Deployment — the pattern is straightforward, and the control it provides over where pods run is immediate.

*Always test taint/toleration changes on a staging cluster or a non-critical node first. A missing toleration on a critical Deployment can cause unexpected evictions during upgrades. Pair taints with node labels for discoverability, and set `tolerationSeconds` on `NoExecute` taints to give pods a predictable grace period.*

---
*This article draws on common Kubernetes administration patterns. Taint and toleration behavior depends on your CNI and kube-controller-manager configuration. For distribution-specific guidance, consult your Kubernetes vendor's documentation.*