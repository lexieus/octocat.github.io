---
layout: post
title: "GitOps with ArgoCD: Practical Guide for Kubernetes Deployments"
date: 2026-12-23 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, gitops, argocd, ci-cd, devops]
description: "Practical guide to implementing GitOps workflows using ArgoCD for automated Kubernetes deployments, with real-world examples and best practices."
---

# GitOps with ArgoCD: Practical Guide for Kubernetes Deployments

GitOps is more than a buzzword — it's a paradigm shift in how Kubernetes clusters are managed. At its core, GitOps means: **the desired state of your cluster is described in Git, and a continuous reconciliation loop ensures the cluster matches that state.** ArgoCD is the most popular implementation of GitOps for Kubernetes, and in this article we'll walk through a practical, production-ready setup.

## Why GitOps Matters

Traditional Kubernetes workflows often involve `kubectl apply` commands, imperatively deployed manifests, or configuration management tools that drift from the actual cluster state. This leads to:

- **Configuration drift** — manual changes made directly to clusters that are lost on redeploy
- **Secrets leakage** — sensitive values checked into Git or hardcoded in manifests
- **Promotion gaps** — changes tested in staging never making it to production
- **Audit uncertainty** — who changed what, and when

GitOps solves this by making Git the single source of truth. Every change goes through pull requests, code review, and CI pipelines before reaching the cluster.

## ArgoCD Core Concepts

Before diving into the setup, understand these three ArgoCD concepts:

| Concept | Description |
|---|---|
| **Application** | The Kubernetes resource representing the desired state — includes source, destination, and sync policy |
| **Source** | Where the manifests live — typically a Git repository, Helm chart, Kustomize directory, or plain YAML |
| **Destination** | The target cluster and namespace where the application gets deployed |

## Setting Up ArgoCD

The quickest way to get started is via the ArgoCD Helm chart:

```bash
# Install ArgoCD namespace
kubectl create namespace argocd

# Install ArgoCD using Helm
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm install argocd argo/argo-cd \
  --namespace argocd \
  --set config.rbac.role.admin.name=argocd-admin \
  --set server.type=NodePort \
  --set server.nodePort=30080
```

Once installed, access the UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Log in with the initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-password -o jsonpath="{.data.password}" | base64 -d
```

## Practical: Hello World with GitOps

Let's deploy a simple application using GitOps workflow.

### 1. Repository Structure

```
argocd-demo/
├── manifests/
│   ├── deployment.yaml
│   └── service.yaml
├── kustomize/
│   base/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── overlays/
│       ├── staging/
│       │   └── patch-staging.yaml
│       └── production/
│           └── patch-production.yaml
└── argocd-app.yaml
```

### 2. Application Manifest

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: hello-world
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/argocd-demo.git
    targetRevision: main
    path: manifests/kustomize/overlays/production
    # For Helm: chart: https://github.com/your-org/charts/hello-world
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### 3. Kustomize Base Manifest

```yaml
# manifests/kustomize/base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-world
  labels:
    app: hello-world
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello-world
  template:
    metadata:
      labels:
        app: hello-world
    spec:
      containers:
      - name: app
        image: registry.example.com/hello-world:latest
        ports:
        - containerPort: 8080
---
# manifests/kustomize/base/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-world
  labels:
    app: hello-world
spec:
  selector:
    app: hello-world
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

### 4. Kustomize Patches

```yaml
# kustomize/overlays/production/patch-production.yaml
resources:
- ../base

patchesStrategicMerge:
  - deployment.yaml
  - service.yaml

# Example production-specific patch
patch-staging.yaml (would go in staging overlay):
  # Can override image tag, replica count, etc.
```

### 5. Sync Policy

The `syncPolicy` in the Application resource controls how ArgoCD reconciles the application. Two key automated features:

- **`prune: true`** — removes resources from the cluster that are no longer in Git
- **`selfHeal: true`** — automatically fixes drift caused by direct `kubectl` changes

For progressive delivery, you can use the `sync windows` and `sync options` to control when and how applications sync.

## Real-World Patterns

### 1. Multi-Cluster Deployment

```yaml
destination:
  - server: https://cluster1.example.com
    namespace: production
  - server: https://cluster2.example.com
    namespace: production
```

ArgoCD will deploy the same application to both clusters, which is essential for multi-region or hybrid setups.

### 2. Git Structure Strategies

**Pattern A: Single repo, multiple apps**

```
argocd/
  apps/
    app1/
      argocd-app.yaml
    app2/
      argocd-app.yaml
charts/
  chart1/
  chart2/
```

**Pattern B: One repo per application**

Each repository contains its own `argocd-app.yaml` and manifests. Easier to ownership and permissions, but more repositories to manage.

### 3. CI Integration with GitHub Actions

```yaml
# .github/workflows/argocd-deploy.yml
name: Deploy with ArgoCD
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Generate kubeconfig
        run: |
          echo "${{ secrets.KUBE_CONFIG }}" > kubeconfig

      - name: ArgoCD App Sync
        run: |
          argocd app sync hello-world \
            --auth-token "${{ secrets.ARGOCD_TOKEN }}" \
            --repo https://github.com/your-org/argocd-demo.git
```

### 4. Password and Secret Management

Never commit secrets to Git. Use one of these approaches:

- **Sealed Secrets** — encrypt secrets in Git, ArgoCD decrypts them
- **Bitnami External Secrets Operator** — syncs secrets from external providers (AWS Secrets Manager, GCP Secret Manager, Vault)
- **ArgoCD Secret Management** — use `stringData` vs `data` in the Application spec, and mount secrets via sidecars

## Verifying the Setup

Once ArgoCD is running and your first application is synced:

```bash
# Check application status
argocd app get hello-world -n argocd

# View sync status
argocd app sync hello-world -n argocd

# Watch live logs
argocd app watch hello-world -n argocd
```

### Expected Output

```
Name:                hello-world
Namespace:           argocd
Server:              https://kubernetes.default.svc
Source:              https://github.com/your-org/argocd-demo.git
Target:              main
Sync Window:         -
Sync Options:        CreateNamespace
Prune:               true
Self Heal:           true
Health Status:       Healthy
Sync Status:         Synced at 2026-12-23T09:00:00+0530
```

### Common Issues and Fixes

| Issue | Fix |
|---|---|
| `Application not found` | Ensure the Application manifest is in the `argocd` namespace |
| `Failed to sync` | Check `argocd app logs <app-name>` for detailed error output |
| `Permission denied` | Verify the service account has `cluster-admin` or appropriate RBAC roles |
| `Source not found` | Confirm the Git repository URL is accessible and the path is correct |

## Best Practices

1. **Use `automated.prune: true`** — ensures dead resources are cleaned up when removed from Git
2. **Enable `automated.selfHeal: true`** — automatically reverses accidental direct cluster changes
3. **Protect the `argocd` namespace** — restrict access to the ArgoCD UI and API
4. **Use application sets** — manage groups of related applications (e.g., "frontend", "backend", "database") as a single unit
5. **Implement health checks** — define `health` checks in the Application spec for custom readiness criteria
6. **Add sync windows** — prevent syncs during business-critical windows if desired
7. **Version your ArgoCD manifests** — treat ArgoCD configuration as code, version it, and review changes

## Conclusion

GitOps with ArgoCD transforms Kubernetes deployments from ad-hoc `kubectl` commands into a disciplined, auditable pipeline. By making Git the source of truth, you gain:

- **Change visibility** — every deployment is a pull request with a reviewer
- **Automated reconciliation** — the cluster self-corrects to match Git
- **Multi-cluster consistency** — the same Git state deploys everywhere
- **Reduced cognitive load** — focus on desired state, not imperative commands

Start small: pick one non-critical application, set up the ArgoCD Application manifest, and let the reconciliation loop handle the rest. As you gain confidence, expand to more services and leverage advanced patterns like application sets, multi-cluster deployment, and CI integration.

*Always test GitOps changes on a staging cluster before applying them to production. A misconfigured Application or sync policy can cause unexpected resource deletion or deployment delays. Use `prune: false` initially and verify the sync behavior before enabling automatic pruning.*

---
*This article draws on common ArgoCD GitOps patterns. Actual behavior depends on your cluster configuration, CNI plugin, and Git repository setup. Consult the [ArgoCD Documentation](https://argo-cd.readthedocs.io) for distribution-specific guidance and advanced features.*