---
layout: post
title: "GitOps with ArgoCD: A Practical DevOps Guide"
date: 2026-12-11 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [argocd, gitops, kubernetes, ci-cd, devops, helm, helmfile]
description: "A practical guide to implementing GitOps workflows using ArgoCD, including application setup, sync policies, automated rollouts, and best practices for production clusters."
---

# GitOps with ArgoCD: A Practical DevOps Guide

GitOps is the de facto standard for managing Kubernetes infrastructure and applications using Git as the single source of truth. ArgoCD is the most popular GitOps tool, providing automated sync, rollout visibility, and progressive delivery capabilities. This article walks through a practical, production-ready GitOps workflow using ArgoCD.

## Why GitOps Matters

In traditional Kubernetes workflows, `kubectl apply` commands are scattered across shells and CI pipelines. This creates configuration drift, inconsistent environments, and no audit trail. GitOps solves this by:

- **Git as source of truth**: Desired state lives declaratively in Git; the cluster state converges to match.
- **Automated sync**: ArgoCD continuously monitors live clusters and auto-applies changes from Git.
- **Audit trail**: Every change is a Git commit with a reviewer, timestamp, and description.
- **Progressive delivery**: ArgoCD supports canary deployments, automated rollbacks, and health checks.

## Prerequisites

- A Kubernetes cluster with ArgoCD installed (`kubectl apply -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml`)
- `argocd` CLI installed (`brew install argocd` or `curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/download/v2.11.7/argocd-linux-amd64`)
- An existing application manifest (Helm chart, Kustomize directory, or plain YAML)

## Step 1: Deploy and Log in to ArgoCD

```bash
# Port-forward the ArgoCD server to localhost:8080
argocd login localhost:8080 \
  --username admin \
  --password password \
  --insecure

# The initial password is auto-generated; retrieve it with:
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

## Step 2: Add an Application via the UI or CLI

The simplest way to get started is via the ArgoCD UI at `http://localhost:8080`. Alternatively, use the CLI:

```bash
argocd app create my-app \
  --repo https://github.com/your-org/your-repo.git \
  --path ./k8s/prod \
  --sync-option self-heal \
  --sync-option prune \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace production
```

**Key flags explained:**

| Flag | Purpose |
|------|---------|
| `--repo` | Git repository containing manifests |
| `--path` | Relative path inside the repo (Helm, Kustomize, or plain YAML) |
| `--sync-option self-heal` | Auto-reconcile live state when Git diverges |
| `--sync-option prune` | Remove resources no longer defined in Git |
| `--dest-namespace` | Target Kubernetes namespace |

## Step 3: Author Manifests with Helm

Most teams package applications as Helm charts. Here's a minimal `Chart.yaml` and `values.yaml` structure:

```yaml
# Chart.yaml
apiVersion: v2
name: my-app
description: A simple Helm chart for demonstration
type: application
version: 0.1.0
appVersion: "1.0"

# values.yaml
replicaCount: 2
image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "1.25"
service:
  type: LoadBalancer
  port: 80
```

Deploy a specific version from Git:

```bash
argocd app sync my-app \
  --parameter image.tag=1.26.0 \
  --prune
```

The `--parameter` flag overrides `values.yaml` at sync time without modifying Git.

## Step 4: Sync Policies and Automation

ArgoCD's `Application` spec defines when and how sync happens. A production-ready sync policy looks like:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
spec:
  source:
    repo: https://github.com/your-org/your-repo.git
    path: ./k8s/prod
    targetRevision: HEAD
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - ReplaceResource=true
```

**Automated behaviors:**

- `selfHeal`: ArgoCD automatically re-applies the desired state if the cluster diverges (e.g., someone ran `kubectl edit` directly).
- `prune`: Resources deleted from Git are removed from the cluster.
- `allowEmpty: false`: Prevents sync when the manifest is empty (useful for debugging).

**Manual sync** can always be triggered via `argocd app sync my-app` or from the UI.

## Step 5: Progressive Delivery with Argo Rollouts

ArgoCD integrates with Argo Rollouts for safe deployments. Instead of a single `helm upgrade`, use a Rollout:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
        # Argo Rollouts tracks this via the rollout.kubernetes.io/...
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app-rollout
spec:
  replicas: 3
  strategy:
    canary:
      steps:
      - setWeight: 20
        pause: {duration: 5m}
      - setWeight: 50
        pause: {duration: 5m}
      - setWeight: 100
  # ArgoCD monitors the Rollout's health and status
```

When the Helm chart updates the image tag, ArgoCD triggers the Rollout strategy, progressively shifting traffic and auto-rolling back on failure.

## Step 6: Application Sets for Multi-Environment Management

Managing dev, staging, and prod environments is handled by an `ApplicationSet`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: environments
spec:
  generators:
  - list:
      elements:
      - name: dev
        targetRevision: main
        patch:
          ops:
          - op: replace
            path: /spec/destination/namespace
            value: development
          - op: replace
            path: /spec/source/path
            value: ./k8s/dev
      - name: prod
        targetRevision: main
        patch:
          ops:
          - op: replace
            path: /spec/destination/namespace
            value: production
          - op: replace
            path: /spec/source/path
            value: ./k8s/prod
  template:
    metadata:
      name: "{{name}}"
    spec:
      source:
        repo: https://github.com/your-org/your-repo.git
        targetRevision: main
        path: "{{patch.path}}"
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{patch.namespace}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

Run `argocd app set-list environments` to see all generated apps, or let ArgoCD render them on `argocd app create`.

## Step 7: Troubleshooting Common Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| App stuck on `OutOfSync` | Live cluster drifted from Git | Run `argocd app sync my-app --revert` or `git commit` the desired change |
| `applicationSet` not generating apps | Generator config mismatch | Verify `targetRevision` and `path` values; check ArgoCD API logs |
| Rollout stuck at `Paused` | Health check failure | Inspect `kubectl get rollout my-app-rollout -o yaml`; fix container image or resources |
| `argocd app create` permission denied | RBAC restriction | Ask cluster admin to grant `argocd` API access or use the UI |

## Best Practices

1. **Keep manifests in Git first**: Never push from `kubectl`. Always `git commit` the desired state.
2. **Use `self-heal` and `prune`**: Enable these automated sync options for production apps.
3. **Namespace labeling**: Label namespaces `argocd.argoproj.io/app: my-app` for easier filtering in the UI.
4. **Parameterize images**: Use `--parameter` or Helm value overrides instead of hardcoding tags in Git.
5. **Audit changes**: Require PR approval before merging changes to environment manifests.
6. **Backup etcd**: ArgoCD state is stored in etcd; regular backups prevent loss of application history.

## Conclusion

GitOps with ArgoCD replaces ad-hoc `kubectl` workflows with a declarative, auditable, and automated pipeline. By keeping Git as the single source of truth, enabling automated sync, and integrating with Argo Rollouts for progressive delivery, teams reduce drift, improve security, and accelerate delivery velocity.

**Start small**: Pick one namespace, deploy ArgoCD, add a single Helm-based app with `selfHeal` enabled, and iterate from there. The goal is sustainable infrastructure management, not the perfect GitOps setup from day one.

*Always test changes in a development namespace first. The examples above use read-only inspection commands (`argocd app get`, `kubectl get rollout`) and safe sync patterns; avoid `argocd app set` on critical production apps without first verifying the rendered result.*