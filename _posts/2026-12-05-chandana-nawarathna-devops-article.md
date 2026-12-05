---
layout: post
title: "Kubernetes Canary Deployments with Argo Rollouts"
date: 2026-12-05 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, argo-rollouts, canary, deployment, observability, devops]
description: "A practical guide to implementing canary deployments in Kubernetes using Argo Rollouts, including progressive rollout strategies, automation patterns, and rollback workflows."
---

# Kubernetes Canary Deployments with Argo Rollouts

Modern Kubernetes deployments benefit from progressive rollout strategies that reduce risk and provide confidence before full traffic shift. Unlike simple `kubectl set image` updates, canary deployments gradually shift traffic to the new version while monitoring key metrics, and automatically roll back if issues arise. Argo Rollouts provides this capability natively within Kubernetes, integrating with your existing observability stack.

## Why Canary Deployments Matter

In production clusters, a faulty deployment can cause widespread impact. Traditional deployment strategies either deploy instantly (`RollingUpdate` with `surge` and `maxUnavailable`) or require manual intervention. Canary deployments address this by:

- **Reducing risk**: New version runs side-by-side with the previous version, limiting exposure
- **Automated evaluation**: Traffic shifts are based on observed metrics, not just a timer
- **Quick rollback**: If health checks or metrics fail, traffic instantly returns to the stable version
- **Confidence in releases**: Teams can deploy more frequently with lower perceived risk

## Prerequisites: Argo Rollouts Installation

Argo Rollouts is deployed as a Kubernetes controller and custom resource definition. If your cluster doesn't already have it installed:

```bash
# Add the Argo Rollouts Helm repository
helm repo add argo-rollouts https://argoproj.github.io/argo-rollouts
helm repo update

# Install Argo Rollouts into the argo-rollouts namespace
argo rollouts install \
  --namespace argo-rollouts \
  --create-namespace
```

Verify the installation:

```bash
kubectl get pods -n argo-rollouts
```

## Basic Canary Manifest

The core resource for canary deployments is `Rollout`, which replaces `Deployment` in many workflows. Here's a minimal canary configuration that shifts 10% of traffic to the new version initially:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: web-frontend
spec:
  replicas: 3
  strategy:
    canary:
      steps:
      - setWeight: 20
      - setWeight: 40
      - setWeight: 60
      - setWeight: 100
  template:
    metadata:
      labels:
        app: web-frontend
    spec:
      containers:
      - name: app
        image: registry.example.com/web-frontend:v1
        resources:
          requests:
            cpu: "200m"
            memory: "256Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        ports:
        - containerPort: 8080
```

In this example:
- The rollout starts with 3 replicas running v1
- The canary strategy defines 4 steps, increasing weight by 20% each step
- After `setWeight: 20`, 20% of traffic goes to the new container image; 80% remains on the previous version
- Each subsequent step increases the weight until 100% (full rollout)

To update the image and trigger the rollout:

```bash
kubectl patch rollout web-frontend -p '{"spec":{"template":{"spec":{"containers":[{"name":"app","image":"registry.example.com/web-frontend:v2"}]}}}}'
```

Argo Rollouts will automatically progression through the canary steps. You can observe the rollout status:

```bash
kubectl argo rollouts get rollout web-frontend
```

## Canary Analysis with Metrics

The real power of Argo Rollouts comes from integrating with metrics to auto-advance or roll back based on observed behavior. This section covers two common patterns: health-based progression and Prometheus-integrated analysis.

### Health-Based Progression

Argo Rollouts can check pod readiness and status before advancing to the next step. Configure liveness and readiness probes in your container spec, and Argo Rollouts will wait for pods to become ready before increasing weight:

```yaml
strategy:
  canary:
    steps:
    - setWeight: 20
    - setWeight: 40
    analysis:
      templates:
      - templateName: rollout-stable
        args:
        - name: canary-weight
          value: "20"
      # Wait for pods to be ready before next step
      pause: {
        "duration": "5m",
        "condition": "healthy"
      }
```

### Prometheus-Integrated Analysis

For more sophisticated canary analysis, integrate with Prometheus and Alertmanager. Define a metric check that must pass before advancing, such as verifying error rates remain below a threshold:

```yaml
strategy:
  canary:
    steps:
    - setWeight: 10
    - setWeight: 30
    - setWeight: 60
    analysis:
      templates:
      - templateName: check-error-rate
        args:
        - name: error-rate-threshold
          value: "0.05"  # 5% error rate maximum
        # Use Prometheus query to validate error rate
      # Automatic rollback if analysis fails
      # No pause needed — Argo Rollouts checks analysis before each step
```

The `check-error-rate` template would use a Rego or JS script to evaluate a Prometheus query. Here's a conceptual example using `arctix` or a custom controller:

```rego
package argo.rollouts

deny[msg] {
  some rule in input.evaluatedRules
  reason == "error_rate_too_high"
  sprintf("Canary error rate exceeds threshold: %s", [reason])
}
```

In practice, you'd configure the analysis using Argo Rollouts' built-in metric providers or external tools like `k6`, `kubesight`, or custom Prometheus queries watched by the rollout controller.

## Canary vs RollingUpdate: Choosing the Strategy

| Strategy | Characteristics | Best For |
|---|---|---|
| **RollingUpdate** (default) | Continuous replacement; `maxUnavailable` controls parallelism; no built-in traffic shifting | Simple updates where any version is acceptable; low-risk changes |
| **Canary (Argo Rollouts)** | Progressive weight shifts; metric-based progression/rollback; explicit steps | Production deployments where risk mitigation and validation are important |
| **Blue-Green** | Two complete environments; instant switch via Service selector | When you need to instantly revert or run both versions simultaneously for A/B testing |

Choose canary when you want gradual validation with automatic rollback. Choose blue-green when you need full environment isolation or want to run performance benchmarks between versions.

## Automating Rollout Promotion and Rollback

Argo Rollouts provides CLI commands for managing the deployment lifecycle beyond the automated canary steps.

### Promote a Completed Canary

If the canary steps complete successfully and you want to finalize the rollout (skip remaining steps and set weight to 100%):

```bash
kubectl argo rollouts promote rollout/web-frontend
```

This sets the canary weight to 100%, effectively completing the rollout and making the new version the stable version.

### Rollback to Previous Version

If the canary is experiencing issues, roll back to the previous stable version:

```bash
# Rollback to the previous revision
kubectl argo rollouts abort rollout/web-frontend

# Or rollback to a specific revision
kubectl argo rollouts undo rollout/web-frontend --to-revision 3
```

The `abort` command halts the rollout and reverts traffic to the previous version. The `undo` command rolls back to a specific numbered revision, preserving the revision history for audit and recovery.

## Canary Workflow Example: End-to-End

Here's a typical production workflow for deploying a new version with Argo Rollouts:

1. **Prepare the new container image** and push to your registry
2. **Update the Rollout manifest** (or use CI to patch the image):
   ```bash
   kubectl patch rollout web-frontend -p '{"spec":{"template":{"spec":{"containers":[{"name":"app","image":"registry.example.com/web-frontend:v2"}]}}}}'
   ```
3. **Observe the canary progression**:
   ```bash
   # Watch the rollout status update in real-time
   kubectl argo rollouts get rollout web-frontend -w
   ```
4. **Monitor metrics** during each weight step (error rate, latency, CPU, etc.)
5. **Auto-advance** if all metrics are within acceptable thresholds, or **automatic rollback** if any metric crosses its alert threshold
6. **Promote** the canary once confident:
   ```bash
   kubectl argo rollouts promote rollout/web-frontend
   ```
7. **Clean up** old replicas and verify the new version is serving traffic

## Integration with GitOps and CI/CD

Argo Rollouts works naturally with GitOps workflows. In an Argo CD setup:

- The `Rollout` manifest lives in Git alongside your `Deployment` or other K8s manifests
- Argo CD syncs the Rollout to the cluster
- CI pipelines can trigger canary steps by patching the Rollout's image
- Progress can be viewed in the Argo CD UI alongside other workloads

A typical GitOps CI step might look like:

```yaml
# .github/workflows/deploy.yml
steps:
  - name: Build and push container image
    run: |
      docker build -t registry.example.com/web-frontend:${{ github.sha }} .
      docker push registry.example.com/web-frontend:${{ github.sha }}

  - name: Trigger canary rollout
    run: |
      kubectl patch rollout web-frontend \
        -p "{\"spec\":{\"template\":{\"spec\":{\"containers\":[{\"name\":\"app\",\"image\":\"registry.example.com/web-frontend:${{ github.sha }}\"}]}}}}"
```

## Best Practices for Canary Deployments

1. **Start conservative**: Begin with small weight steps (5–10%) and increase gradually
2. **Define clear success criteria**: Establish what metrics must pass before advancing (error rate, latency, request rate)
3. **Allow sufficient step duration**: Give each weight step time to reveal issues (5–15 minutes typical)
4. **Keep rollback fast**: Ensure your rollback strategy (< 2 minutes) is tested and documented
5. **Integrate with observability**: Connect Argo Rollouts alerts to your monitoring stack (Prometheus Alertmanager, Grafana, PagerDuty)
6. **Version your Rollout manifests**: Treat Rollout definitions as code — store in Git, review in PRs, track changes
7. **Test the rollback path**: Regularly practice `kubectl argo rollouts abort` in a staging namespace

## Conclusion

Argo Rollouts transforms Kubernetes deployments from risky, instantaneous updates into controlled, progressive rollouts with automatic evaluation and rollback. By integrating metric-based analysis and explicit weight steps, teams can deploy to production with greater confidence and faster feedback loops.

Start by replacing one of your `Deployment` resources with a `Rollout` and experimenting with a simple two-step canary (e.g., 20% → 100%). Once comfortable, expand to more granular steps and integrate Prometheus-based analysis for fully automated progressive delivery.

*Always test canary configurations in a non-production namespace first. The examples above use safe, read-only inspection commands (`kubectl argo rollouts get`) and controlled weight-shifting patterns; avoid aggressive weight steps or short analysis windows until you understand your workload's behavior under gradual traffic shifts.*