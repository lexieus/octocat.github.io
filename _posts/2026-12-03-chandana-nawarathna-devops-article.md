---
layout: post
title: "Kubernetes Cost Optimization: Right-Sizing Workloads and Reducing Cloud Costs"
date: 2026-12-03 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, cost-optimization, resource-requests, horizontal-pod-autoscaler, vertical-pod-autoscaler, observability, devops]
description: "A practical guide to identifying and fixing over-provisioned Kubernetes workloads, with concrete commands and patterns to reduce cloud infrastructure costs."
---

# Kubernetes Cost Optimization: Right-Sizing Workloads and Reducing Cloud Costs

Modern Kubernetes clusters on cloud providers often grow faster than necessary. A common starting point is generous resource requests and limits applied during development, which then propagate to production without review. Over time, this leads to paying for compute capacity that workloads never actually use. This article walks through a repeatable, non-destructive process for identifying over-provisioned workloads and right-sizing them with minimal risk.

## Why Cost Optimization Matters in Kubernetes

In many organizations, the largest recurring expense is the underlying cloud infrastructure running Kubernetes. Unlike traditional virtual machines, Kubernetes abstracts resource usage, which makes it easy to lose visibility into what is actually being consumed versus what is allocated. The result is often "compute waste" — pods requesting more CPU and memory than they peak at, running on nodes that are already partially full.

Common root causes include:

- **Default resource templates** from golden images or CI/CD pipelines that include high baseline requests
- **Lack of per-namespace quotas** that would otherwise surface imbalances
- **Autoscaler configurations** that scale nodes based on average utilization, masking individual pod inefficiencies
- **Manual deployments** that copy resource fields from previous workloads without adjustment

The goal of cost optimization is not to squeeze every last megahertz, but to ensure that the aggregate cluster allocation matches actual traffic patterns with a reasonable safety margin.

## Step 1: Baseline Current Utilization

Before making changes, you need data. The most effective approach is to collect CPU and memory usage metrics over a representative period — typically at least one full business cycle (7–14 days) to capture peak, average, and off-peak patterns.

### Collecting Metrics with Prometheus

If your cluster already runs Prometheus and the kube-state-metrics / metrics-server stack, you can query recent utilization:

```bash
# Average CPU usage across all pods (last 7 days)
kubectl top pods --all-namespaces --containers \
  --sort-by='cpu' \
  --use-metrics-server \
  -A > /tmp/pod-cpu-usage.txt

# Average memory usage across all pods
kubectl top pods --all-namespaces --containers \
  --sort-by='memory' \
  --use-metrics-server \
  -A > /tmp/pod-memory-usage.txt
```

If metrics-server is not installed, enable it via the Kubernetes Metrics API or deploy the Prometheus Adapter to expose historical data from Prometheus.

### Identifying Over-Provisioned Workloads

For each pod, compare the current resource requests to the observed peak and average usage. A typical starting point is:

| Metric | Target for right-sizing |
|--------|------------------------|
| **CPU request** | 1.2x – 1.5x the observed peak CPU |
| **Memory request** | 1.3x – 2x the observed average memory usage |
| **CPU limit** | Set to the observed peak + 20% margin, or removed entirely if you want the scheduler to make better placement decisions |
| **Memory limit** | Set to observed peak memory + margin, or removed to allow OOMScore adjustment |

Workloards where the CPU usage histogram shows consistent headroom of >50% above the request are prime candidates for reduction.

## Step 2: Right-Size Resource Requests and Limits

Once you have identified workloads with excessive requests, update the pod spec (or the Helm/ArgoCD template that generates them). Always make changes to a copy first, verify in a staging namespace, then promote.

### Example: Reducing CPU Requests for a Deployment

```yaml
# Before: generous request that causes unnecessary node allocation
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-frontend
spec:
  template:
    spec:
      containers:
        - name: app
          image: registry.example.com/web-frontend:latest
          resources:
            requests:
              cpu: "500m"   # 0.5 CPU — may be higher than needed
              memory: "512Mi"
            limits:
              cpu: "1000m"  # 1.0 CPU
              memory: "1Gi"
```

After analysis shows the peak CPU is consistently ~150m, you might reduce to:

```yaml
# After: request aligned with actual usage
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-frontend
spec:
  template:
    spec:
      containers:
        - name: app
          image: registry.example.com/web-frontend:latest
          resources:
            requests:
              cpu: "200m"   # aligned to observed peak
              memory: "256Mi"
            limits:
              cpu: "300m"   # modest margin above request
              memory: "512Mi"
```

### Example: Removing Counterproductive Memory Limits

Some teams set memory limits thinking they prevent OOM kills, but they can actually trigger evictions prematurely if the limit is set slightly below the true peak. Removing the limit (or raising it to the actual peak + margin) lets the kernel's OOM killer make the decision only when necessary.

```yaml
# After: removing an unnecessarily low memory limit
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-processor
spec:
  template:
    spec:
      containers:
        - name: processor
          image: registry.example.com/data-processor:latest
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            # limits omitted entirely — pod can use what it needs,
            # and the kernel OOM killer will only act at real memory pressure
```

### Applying Changes Safely

- **Use `kubectl edit`** on a single Deployment first to validate the impact before template-wide changes.
- **Pair with HPA** — if you reduce requests but the Horizontal Pod Autoscaler was previously scaled based on higher utilization, verify the new scale-up behavior.
- **Roll out per-namespace** — start with a non-critical namespace, verify no pod restarts or latency changes, then move to others.

## Step 3: Enable and Tune Autoscalers

Right-sizing requests is only half the equation. If the cluster autoscaler still provisions nodes based on old utilization patterns, you'll see wasted node capacity alongside right-sized pods.

### Horizontal Pod Autoscaler (HPA)

Ensure each workload that should scale has an HPA defined. A typical pattern:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-frontend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-frontend
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

If `averageUtilization` is set too low, the HPA will keep more replicas running than necessary. If set too high, the pod may experience latency spikes during traffic bursts. Start with 50% and adjust based on observed queueing during peak traffic.

### Cluster Autoscaler

The cluster autoscaler adds or removes nodes based on pod pending/unschedulable events. After right-sizing, you may find that some nodes have excess allocatable resources. You can:

- **Manually reduce node pool size** if you have a fixed set of node groups.
- **Use `cluster-autoscaler.scale-down.unneeded-timeout`** to give the autolooler time to consolidate pods before removing a node.
- **Set `k8s.io/cluster-autoscaler/node-template/resources.requests.cpu/memory`** limits on the node group to prevent over-provisioning at the infrastructure level.

## Step 4: Continuous Monitoring and Regression Prevention

Cost optimization is not a one-time project. As workloads evolve, requests that were once accurate become stale. Establish a recurring review cycle:

### Monthly Utilization Review

Set a calendar reminder to run `kubectl top pods` and compare current requests to actual usage. Tag any workload where the request-to-usage ratio exceeds 2.0 as needing review.

### Prevent Drift with Policy as Code

Reintroduce OPA Gatekeeper (as covered in the 2026-11-30 post) to enforce maximum request values. A simple policy can warn or reject pod specs that exceed a configured ceiling:

```rego
package k8sResourceLimit

deny[msg] {
  input.review.object.kind == "Pod"
  some container in input.review.object.spec.containers
  container.resources.requests.cpu == "1000m"  # example ceiling
  sprintf("CPU request %s exceeds recommended ceiling", [container.resources.requests.cpu])
}
```

Apply this as a ConstraintTemplate + Constraint pair to catch future over-provisioning at the API server level.

### Integrate into CI/CD

If your team uses GitOps (ArgoCD, Flux, etc.), add a pre-merge check that runs `kubectl top pods` in a temporary staging environment and fails the pipeline if any container's resource requests exceed a threshold. This prevents the "set it and forget it" cycle from recurring.

## Conclusion

Kubernetes cost optimization is an iterative practice of aligning declared resource requests with actual workload behavior. The fastest wins come from:

1. **Collecting 7–14 days of utilization data** across all namespaces
2. **Reducing CPU and memory requests** to 1.2x–1.5x observed peak/average
3. **Removing unnecessarily low memory limits** that trigger premature evictions
4. **Tuning HPA `averageUtilization`** to match the new request sizes
5. **Enforcing request ceilings with policy as code** to prevent regression

Start with the namespace or Deployment that has the highest total requested CPU, right-size it, verify with `kubectl top pods`, and then move to the next. Over a few cycles, the aggregate cluster request footprint often drops 20–40% without any service degradation — translating to direct cost savings on your cloud invoice.

*Always test resource changes in a staging or development namespace first. The examples above use read-only inspection (`kubectl top`) and safe edits to pod specs; avoid mass `kubectl scale` or node pool reductions until you've verified pod stability with the new requests.*