---
layout: post
title: "ArgoCD GitOps: Managing Progressive Deployments with Sync Waves and Health Policies"
date: 2026-11-29 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [argocd, gitops, kubernetes, progressive-delivery, sync-waves, health-policies, devops]
description: "A practical guide to using ArgoCD sync waves and health policies for safe progressive deployments in GitOps workflows, with manifests and real-world patterns."
---

# ArgoCD GitOps: Managing Progressive Deployments with Sync Waves and Health Policies

In GitOps workflows, ArgoCD synchronizes the desired state from a Git repository to the Kubernetes cluster. While basic sync works for simple apps, production systems often need progressive delivery — promoting new versions gradually, protecting critical workloads during failures, and coordinating multiple dependent services. ArgoCD's **sync waves** and **health policies** provide the primitives to handle these scenarios without custom controllers.

## Why Sync Waves Matter

When a cluster runs multiple services with dependencies — such as a database migration followed by an application deployment — a single sync wave can cause issues. If ArgoCD applies all manifests simultaneously, the application may start before the database is ready, resulting in startup failures or downtime.

Sync waves let you assign an integer weight to each Application manifest. Lower-numbered waves sync first, ensuring that foundational resources (CRDs, namespaces, databases) are available before dependent workloads are promoted.

### Basic Wave Manifest

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
spec:
  project: default
  source:
    repoURL: https://github.com/org/infra.git
    path: charts/my-app
    targetRevision: HEAD
    helm:
      valuesFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
        - CreateNamespace=true
  syncWindows:
    - weekday: [1,2,3,4,5]
      start: "02:00"
      finish: "03:00"
  syncWave: 1
```

In this example, the Application is assigned to sync wave `1`. Other Applications in the same cluster with wave `0` (the default) will sync first. If you have a database Application with wave `0` and an application with wave `1`, the database always syncs before the application.

### Waves and Service Dependencies

Consider a typical microservices setup:

- **Wave 0**: Core namespaces, CRDs, certificate issuers, monitoring agents
- **Wave 1**: Database clusters, message brokers, caching layers
- **Wave 2**: API services, business logic workloads
- **Wave 3**: Frontend services, ingress controllers

By assigning wave numbers strategically, you guarantee that lower-layer dependencies are healthy before upper-layer services attempt to sync. This is especially useful during cluster rebuilds, disaster recovery, or onboarding new environments.

## Health Policies: Controlling Sync Behavior

Even with waves, a failing manifest can block or disrupt the sync pipeline. ArgoCD's `healthPolicy` lets you define how the controller responds when an Application's health deviates from `Healthy`.

### Available Health Policies

| Policy | Action |
|---|---|
| `Restore` | Automatically revert to the last known healthy revision when the manifest becomes unhealthy. |
| `Replace` | Replace the out-of-sync resource with the desired state from Git, regardless of current state. |
| `Delete` | Delete the out-of-sync resource and let Git reconciliation recreate it. |
| `Pause` | Stop further sync attempts until the health issue is resolved manually. |

### Applying a Health Policy

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    healthPolicy: Replace
```

With `healthPolicy: Replace`, if ArgoCD detects that the live cluster has drifted from Git (e.g., a manual `kubectl scale` or an accidental resource delete), the next sync will replace the resource with the desired state from the Git repository. This is ideal for teams that want ArgoCD to be the source of truth and automatically correct drift.

### Restore Mode

```yaml
healthPolicy: Restore
```

When set to `Restore`, ArgoCD automatically rolls back to the last successful revision if the health check fails. This is useful for progressive delivery pipelines where a canary version might fail health checks — ArgoCD will revert to the previous stable revision without manual intervention.

## Progressive Deployments with Sync Waves

Combining sync waves with Argo Rollouts gives you fine-grained control over progressive delivery at the GitOps level.

### Example: Multi-Stage Progressive Deployment

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-service
spec:
  source:
    repoURL: https://github.com/org/services.git
    path: charts/my-service
    targetRevision: HEAD
    helm:
      valuesFiles:
        - values-prod.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncWave: 2
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
  project: default
```

In this setup, `my-service` is assigned to wave `2`. A separate `database-service` Application might be in wave `1`, ensuring the database is ready before the service syncs. Within the service itself, Argo Rollouts handles the actual traffic shifting (canary steps, analysis, promotion), while ArgoCD ensures the correct Helm chart version and values are applied at the right time.

### Coordination Pattern

1. **Wave 0**: Deploy monitoring, ingress, and foundational services
2. **Wave 1**: Deploy databases, message queues, caching layers
3. **Wave 2**: Deploy API services with Argo Rollouts canary strategy
4. **Wave 3**: Deploy frontend and UI workloads

Each wave depends on the previous wave's resources being healthy. ArgoCD's built-in health assessment (based on Kubernetes pod status, readiness gates, and container health) determines when the next wave may begin syncing.

## Health Policies in Practice

### Scenario 1: Canary Failure Auto-Restore

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    healthPolicy: Restore
```

When a canary deployment fails (high error rate, pod crashes), the Argo Rollout marks the Application as unhealthy. With `healthPolicy: Restore`, ArgoCD automatically rolls back to the previous stable Helm revision, restoring the cluster to a known-good state.

### Scenario 2: Drift Correction

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    healthPolicy: Replace
```

If a team member manually scales a deployment or modifies a resource outside of Git, the health check detects the drift. The next sync replaces the resource with the Git-desired state, effectively undoing the manual change.

### Scenario 3: Pause on Failure

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    healthPolicy: Pause
```

This policy stops automatic syncs when health issues arise. The team reviews the failure, fixes the underlying problem, and then triggers a manual sync. This is useful for staging environments where you want to inspect failures before propagating changes.

## Sync Windows for Maintenance

For organizations that want to control *when* syncs happen (e.g., only during business hours or maintenance windows), ArgoCD supports `syncWindows`. This is complementary to waves — waves determine *order*, and windows determine *timing*.

```yaml
spec:
  syncWindows:
    - weekday: [1,2,3,4,5]
      start: "02:00"
      finish: "03:00"
```

During the window, ArgoCD will sync Applications that are out of sync. Outside the window, syncs are held back, even if the health status is unhealthy. This is useful for preventing unexpected deployments during peak traffic periods.

## Best Practices

1. **Assign wave numbers deliberately** — Map wave numbers to your dependency graph. Wave `0` for foundational infra, wave `1` for data layers, wave `2` for business services, etc.

2. **Use `healthPolicy: Restore` for progressive pipelines** — Automatic rollbacks on health failure reduce mean time to recovery and keep the cluster in a stable state.

3. **Combine waves with Argo Rollouts** — Sync waves ensure dependencies are available; Rollouts handle the actual traffic shifting and analysis.

4. **Monitor sync wave progression** — Use `argocd app get <app-name> -o json` to verify which wave an Application belongs to and confirm the expected sync order.

5. **Lync sync windows with wave promotions** — If you have strict maintenance windows, combine `syncWindows` with wave assignments to control both order and timing of deployments.

6. **Avoid overly many waves** — Each additional wave adds synchronization complexity. Most clusters operate fine with 3–4 waves: infrastructure, data, services, and frontend.

## Conclusion

Sync waves and health policies are two of ArgoCD's most underrated features for production GitOps workflows. Waves enforce ordering based on infrastructure dependencies, while health policies dictate how the controller reacts to drift or failure. When used together — especially with Argo Rollouts for traffic management — they provide a robust framework for safe, automated progressive deployments.

Start with wave `0` for your core infra and wave `1` for your first service, then iterate. Pair `healthPolicy: Restore` with canary deployments to get automatic rollbacks, and add `syncWindows` if your organization needs time-gated deployments.

*Always test wave assignments and health policies in a staging namespace before promoting to production. The examples above use read-only inspection and safe ArgoCD patterns; avoid `argocd app sync --revert` on critical workloads until you've verified the restore behavior matches your recovery objectives.*