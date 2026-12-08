---
layout: post
title: "GitOps with Argo CD: A Practical DevOps Guide"
date: 2026-12-08 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [gitops, argocd, kubernetes, ci-cd, devops, observability]
description: "A practical guide to implementing GitOps workflows using Argo CD, including application setup, sync mechanisms, automated rollouts, and troubleshooting patterns for production clusters."
---

# GitOps with Argo CD: A Practical DevOps Guide

GitOps is the de facto standard for managing Kubernetes applications using Git as the single source of truth. Argo CD is the most widely adopted GitOps tool, providing automated sync, progressive rollouts, and built-in visibility. This article walks through a production-ready GitOps setup with concrete manifests and workflow patterns you can adopt today.

## Why GitOps Matters

In traditional Kubernetes workflows, `kubectl apply` commands are scattered across teams, drift accumulates over time, and there is no guaranteed state reconciliation. GitOps solves this by:

- **Declarative desired state**: All cluster state lives in Git; the controller reconciles the cluster to match.
- **Automated sync**: Argo CD continuously watches Git and applies changes to the cluster.
- **Audit trail**: Every change is a commit with a reviewer, making rollbacks and compliance straightforward.
- **Environment parity**: Development, staging, and production configs live in the same Git tree with branch-level promotions.

## Prerequisites: Argo CD Installation

If your cluster does not already have Argo CD installed:

```bash
# Add the Argo CD Helm repository
helm repo add argo-cd https://argoproj.github.io/argo-helm
helm repo update

# Install Argo CD into the argocd namespace
kubectl create namespace argocd
helm install argo-cd argo-cd/argo-cd --namespace argocd
```

Verify the pods are running:

```bash
kubectl get pods -n argocd
```

Retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

Log in via the CLI (or access the UI at `http://<argo-cd-service>.svc:8080`):

```bash
argocd login <argo-cd-server-ip>
argocd account update-password --account admin
```

## Step 1: Create a GitOps Application

The core resource in Argo CD is the `Application`, which describes the desired state of your cluster. Below is a minimal manifest that syncs a simple Nginx deployment from a Helm chart in a Git repository.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argo-cd-example-apps.git
    targetRevision: HEAD
    path: manifest
    helm:
      releaseName: nginx
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply it to the cluster:

```bash
kubectl apply -f nginx-app.yaml
```

## Step 2: Monitor Sync Status

Argo CD provides multiple ways to check the application state:

```bash
# Basic status
argocd app get nginx-demo

# YAML output for programmatic use
kubectl get application nginx-demo -o yaml

# Watch live sync progress
argocd app watch nginx-demo
```

## Step 3: Progressive Rollouts with Argo CD

Argo CD integrates with Argo Rollouts for progressive deployments. When the Application source chart advances to a new version, Argo CD can trigger a canary rollout instead of an immediate replacement.

### Example: Canary rollout via Argo CD

1. Update the Helm chart version in Git (e.g., from `v1` to `v2`).
2. Argo CD detects the change and syncs the new version.
3. If the Application spec includes a `rolloutStrategy`, Argo CD hands off to Argo Rollouts:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-frontend
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/example/web-app.git
    targetRevision: HEAD
    path: k8s
    chart: web-frontend
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
  # Argo CD can optionally trigger an Argo Rollout upon sync
```

In practice, you would define a `Rollout` resource alongside the `Application`, and Argo CD will ensure both are applied in sync.

## Step 4: Manual Sync and Override Workflows

Not every change should be auto-synced. Argo CD supports manual sync and parameter overrides:

```bash
# Manual sync — Argo CD will not auto-apply subsequent Git changes
argocd app sync nginx-demo --auto-prune --revision main

# Apply with parameter overrides (Helm values)
argocd app sync nginx-demo --helm-values '{"image":{"tag":"v2"}}'
```

This is useful for hotfixes or A/B testing without modifying the Git source.

## Step 5: Security and Access Control

### RBAC for Argo CD

Create a dedicated service account with limited scope:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: argocd-reader
  namespace: argocd
```

Grant read-only access:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: argocd-reader
  namespace: argocd
rules:
- apiGroups: ["argoproj.io"]
  resources: ["applications", "apps"]
  verbs: ["get", "list"]
```

Bind the role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-reader-binding
  namespace: argocd
subjects:
- kind: ServiceAccount
  name: argocd-reader
  namespace: argocd
roleRef:
  kind: Role
  name: argocd-reader
  apiGroup: rbac.authorization.k8s.io
```

### SSO Integration (Keycloak/OIDC)

Argo CD supports OIDC for single sign-on. Configure the `argocd-cm` ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  url: "https://argocd.example.com"
  api.v1.auth.openid.connect.enabled: "true"
  api.v1.auth.openid.connect.client.id: "argocd"
  api.v1.auth.openid.connect.client.secret: "<secret>"
  api.v1.auth.openid.connect.discovery.url: "https://keycloak.example.com/realms/tech-realm"
```

Restart the Argo CD server to apply changes:

```bash
kubectl -n argocd rollout restart deployment/argocd-server
```

## Step 6: Troubleshooting Patterns

| Symptom | Likely Cause | Fix |
|---|---|---|
| Application stays `OutOfSync` | Git repo path/chart mismatch | Verify `path` and `targetRevision` in the Application spec |
| Sync fails with `invalid chart` | Helm values schema change | Run `helm lint` on the chart; update values accordingly |
| `selfHeal` not working | RBAC missing `watch` permissions | Grant `get/list/watch` on the Application resource |
| Drift detected after manual `kubectl apply` | `prune: false` in sync policy | Set `prune: true` to let Argo CD remove resources no longer in Git |

**Always test sync behavior in a staging namespace first.** The examples above use read-only inspection (`argocd app get`, `kubectl get application`) and controlled Helm chart updates; avoid aggressive `selfHeal` modes until you understand how they interact with your workload's lifecycle.

## Conclusion

GitOps with Argo CD transforms Kubernetes deployment workflows by making Git the single source of truth, enabling automated sync, progressive rollouts, and full auditability. Start by installing Argo CD, creating your first Application, and observing the automated sync flow. Then incrementally add patterns like self-heal, manual overrides, and RBAC to match your team's needs.

The fastest path to production GitOps is: install Argo CD → define one Application → let it sync → promote that pattern across your environment.

*Always test self-heal and prune behaviors in a non-production namespace first. The examples above use safe, read-only inspection commands and controlled Git-driven updates; avoid aggressive auto-sync modes until you understand how they interact with your application's deployment lifecycle.*

*Further reading: Argo CD Documentation — Application Specification; GitOps Patterns for Kubernetes (O'Reilly, 2024); Securing Argo CD with RBAC and OIDC.*