---
layout: post
title: "Blue-Green and Canary Deployments in Kubernetes: Strategies for Zero-Downtime Releases"
date: 2026-12-19 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, deployment, ci-cd, zero-downtime, argo-cd, helm, strategy]
description: "Practical blue-green and canary deployment strategies for Kubernetes using kubectl, Helm, and ArgoCD with rollback patterns and verification steps."
---

# Blue-Green and Canary Deployments in Kubernetes: Strategies for Zero-Downtime Releases

Kubernetes workloads evolve, and how you release new versions determines whether users experience downtime, errors, or a smooth transition. Two patterns dominate production deployments: **blue-green** for instant switch-over and **canary** for gradual risk reduction. This article walks through both strategies with practical manifests, command-line examples, and rollback procedures you can adopt today.

## Why Deployment Strategy Matters

A naive `kubectl apply` or Helm upgrade replaces pods immediately. If the new version has a bug, downtime is unavoidable — or you spend precious minutes rolling back. Production clusters demand strategies that:

- **Blue-green**: Spin up a parallel fleet, shift traffic atomically, and keep the old version running until validation is complete.
- **Canary**: Deploy the new version to a small subset, monitor metrics, and promote or abort based on observed health.

Both patterns give you a safety net. Choose blue-green when you need instant fallback; choose canary when you want to limit exposure and rely on automated health checks.

## 1. Blue-Green Deployments

Blue-green maintains two identical deployments — `app-blue` and `app-green` — with a Service that points at one at a time. Switching traffic is a matter of updating the Service selector.

### Manifests: Two Deployments and Two Services

```yaml
# deployment-blue.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: blue
  template:
    metadata:
      labels:
        app: my-app
        version: blue
    spec:
      containers:
      - name: app
        image: registry.example.com/my-app:v2
        ports:
        - containerPort: 80
---
# deployment-green.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: green
  template:
    metadata:
      labels:
        app: my-app
        version: green
    spec:
      containers:
      - name: app
        image: registry.example.com/my-app:v3
        ports:
        - containerPort: 80
---
# blue-green-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
    version: blue  # starts pointing at blue
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

### Commands: Switching Traffic

```bash
# Verify current endpoint
kubectl get svc my-app-service -o jsonpath='{.spec.selector}'

# Switch to green: update the Service selector without touching pods
kubectl patch service my-app-service -p '{"spec":{"selector":{"app":"my-app","version":"green"}}}'

# Verify the switch
kubectl get endpoints my-app-service -o jsonpath='{.subsets[].addresses[*].ip}'
```

### Rollback

Rolling back is immediate — just switch the selector back:

```bash
kubectl patch service my-app-service -p '{"spec":{"selector":{"app":"my-app","version":"blue"}}}'
```

**Key habit:** Before switching, run `kubectl get pods -l version=green` and verify the new pods are `Ready`. Use `kubectl rollout status deployment/app-green` to confirm.

## 2. Canary Deployments

Canary releases introduce the new version to a small fraction of traffic, monitor metrics, and then either promote to 100% or rollback automatically.

### Using `kubectl` with `kubectl rollout pause` and `resume`

```bash
# Scale the canary to 1 replica while production stays at 3
kubectl scale deployment/app --replicas=3

# Initiate a canary: add a label to distinguish canary pods
kubectl set selector deployment/app -l version=canary --overwrite=false

# Or use a dedicated canary deployment
kubectl apply -f deployment-canary.yaml
```

### Canary with Helm

Helm 3 supports built-in canary strategies via `--set strategy=canary` and `values.yaml` overrides.

```bash
# Install with a canary strategy (30% traffic to v2 initially)
helm upgrade my-app oci://registry.example.com/charts/my-app \
  --set image.tag=v2 \
  --set canary.percentage=30 \
  --set canary.duration="5m"
```

### Canary ArgoCD Application Manifest

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  source:
    repoName: my-repo
    targetRevision: HEAD
    path: k8s/
  project: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
    - PrunePropagationPolicy=foreground
    - Replace=true
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  health:
    criteria:
    - type: AllAvailable
  parameters:
  - name: canaryPercent
    value: "20"
  - name: canaryPauseSeconds
    value: "30"
```

ArgoCD can be configured with **sync waves** and **automated canary analysis** using tools like **Kubernetes' `rollouts`** API or **Flux** with **weaveworks/flagger**.

## 3. Verification and Health Checks

Regardless of strategy, these checks should be automated before promoting traffic:

```bash
# Wait for all pods Ready
kubectl wait --for=condition=Ready pod -l version=green --timeout=300s

# Check request latency and error rate (example with curl loop)
for i in {1..10}; do curl -s -o /dev/null -w "%{http_code} %{time_total}\\n" http://my-app-service; done | awk '{sum+=$2; e+=$1==500||$1==503||$1==0} END {print "avg latency:", sum/10"s, "errors:", e}'

# Verify deployment status
kubectl rollout status deployment/app-green
```

## 4. Rollback Patterns

### Blue-Green Rollback

```bash
# Switch service back to blue instantly
kubectl patch service my-app-service -p '{"spec":{"selector":{"app":"my-app","version":"blue"}}}'
```

### Canary Rollback

If using ArgoCD with automated analysis, the rollout stops and reverses automatically when health checks fail. For manual canaries:

```bash
# Pause the rollout
kubectl rollout pause deployment/app-green

# Undo to previous version
kubectl rollout undo deployment/app-green

# Resume if needed
kubectl rollout resume deployment/app-green
```

## Checklist: Which Strategy Should You Use?

| Situation | Recommended Strategy |
|---|---|
| Instant fallback required, strict zero-downtime guarantee | Blue-green |
| Limit blast radius, rely on metrics/autoscaling | Canary |
| Small team, simple manifests preferred | Blue-green with `kubectl patch` |
| GitOps/ArgoCD-driven pipelines | Canary with ArgoCD automated sync |
| Frequent releases with confidence in CI testing | Canary, automated promotion |

## Conclusion

Blue-green and canary deployments are not mutually exclusive — many teams use blue-green for major releases and canary for incremental updates. The key is to automate the switch-and-verify cycle so that human intervention is only needed when something actually goes wrong. Start with blue-green `kubectl patch` patterns, then graduate to Helm or ArgoCD canary strategies as your pipeline matures.

*Always test deployment strategies in a staging cluster that mirrors production topology. The examples above use safe, additive patterns; avoid shifting traffic before verifying new pods are Ready, and always have a rollback plan before promoting to 100% traffic.*

*Further reading: Kubernetes Rolling Updates, ArgoCD Progressive Delivery, Terraform Zero-Downtime Deployments*