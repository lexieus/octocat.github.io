---
layout: post
title: "GitOps with ArgoCD: Practical Guide for Kubernetes Continuous Delivery"
date: 2027-01-02 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [argocd, gitops, kubernetes, ci-cd, observability]
description: "A practical guide to setting up GitOps workflows using ArgoCD — from repository structure to progressive delivery and cluster management."
---

# GitOps with ArgoCD: Practical Guide for Kubernetes Continuous Delivery

GitOps is the de facto pattern for managing Kubernetes clusters declaratively. By moving the desired state of your infrastructure and applications into Git, you get a single source of truth, automated reconciliations, and a clear audit trail. ArgoCD is the most widely adopted GitOps operator for Kubernetes, and this article walks through a practical, production-ready setup.

## 1. Why GitOps?

Traditional Kubernetes workflows often rely on `kubectl apply` commands or CI/CD scripts that push changes directly to the cluster. This approach has several pain points:

- **No single source of truth**: The cluster state diverges from the intended configuration.
- **Manual steps**: Forgetting to run `kubectl apply` or applying in the wrong order leads to drift.
- **Limited auditability**: It is difficult to trace who changed what and when.
- **No built-in sync automation**: You must write custom scripts to reconcile the desired state.

GitOps solves this by declaring the desired state in Git and letting a controller continuously reconcile the cluster to match. ArgoCD watches the Git repository and automatically applies any changes to the cluster.

## 2. Repository Structure

A GitOps repository for ArgoCD typically contains two main parts:

1. **Application manifests** — Kubernetes manifests (Deployment, Service, ConfigMap, etc.) for each workload.
2. **Application definitions** — ArgoCD Application resources that tell ArgoCD how to deploy each manifest.

### Minimal Directory Layout

```text
argocd/
  apps/
    guestbook.yaml
    observability.yaml
  clusters/
    in-cluster.yaml
    external.yaml
  base/
    nginx/
      deployment.yaml
      service.yaml
      hpa.yaml
    postgres/
      deployment.yaml
      service.yaml
      pvc.yaml
  overlays/
    dev/
      kustomization.yaml
      patch-common.yaml
    prod/
      kustomization.yaml
      patch-replicas.yaml
    staging/
      kustomization.yaml
      patch-resources.yaml
```

### Application Manifest Example

```yaml
# argocd/apps/guestbook.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/infra.git
    targetRevision: HEAD
    path: base/guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: guestbook
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Kustomize Overlay Example

```yaml
# argocd/base/guestbook/kustomization.yaml
resources:
  - deployment.yaml
  - service.yaml
patchesStrategicMerge:
  - patch-common.yaml
```

## 3. ArgoCD Installation

The easiest way to install ArgoCD is via the Helm chart:

```bash
# Install ArgoCD namespace and release
kubectl create namespace argocd

# Add the ArgoCD Helm repo
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Install ArgoCD
helm install argo-cd argo/argo-cd \
  --namespace argocd \
  --set config.rbac.scope=namespace \
  --set server.extraArgs='--disable-admins'
```

### Initial Access

After installation, retrieve the initial password:

```bash
kubectl -n argocd get secret argo-cd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

Or port-forward to access the UI:

```bash
kubectl -n argocd port-forward svc/argo-cd-argocd-server 8080:443
```

Then visit `https://localhost:8080` with the retrieved password.

## 4. First Application Sync

There are two ways to add an application to ArgoCD:

1. **UI**: Click "NEW APPLICATION", fill in the source repo, path, and destination.
2. **CLI**: Use `argocd app create` with a Application manifest.

### Creating an App via CLI

```bash
argocd app create guestbook \
  --source-repo https://github.com/your-org/infra.git \
  --source-path base/guestbook \
  --destination-server https://kubernetes.default.svc \
  --destination-namespace guestbook \
  --sync-policy automated
```

### Automatic Sync

When `automated` sync policy is enabled:

- ArgoCD automatically syncs the application when the source changes.
- `prune: true` removes resources that no longer exist in the manifest.
- `selfHeal: true` automatically fixes detected drift (e.g., manually scaled replicas).

To sync manually:

```bash
argocd app sync guestbook
```

Or enable automatic sync via the UI or by patching the Application manifest:

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

## 5. Progressive Delivery with Argo Rollouts

ArgoCD integrates with Argo Rollouts to provide progressive delivery patterns (canary, blue-green) without manual intervention.

### Rollout Configuration

```yaml
# argocd/base/guestbook/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guestbook
  labels:
    app: guestbook
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
  template:
    metadata:
      labels:
        app: guestbook
    spec:
      containers:
        - name: guestbook
          image: docker.io/guestbook:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
          # Argo Rollouts annotations enable progressive delivery
          args:
            - /bin/sh
            - -c
            - >
              while true; do
                echo "Hello world";
                sleep 1;
              done
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: guestbook
  labels:
    app: guestbook
spec:
  strategy:
    canary:
      steps:
        - setWeight: 20
          pause: {duration: 5m}
        - setWeight: 40
          pause: {duration: 5m}
        - setWeight: 60
          pause: {duration: 5m}
        - setWeight: 80
          pause: {duration: 5m}
        - setWeight: 100
  # Enable monitoring integration
  metadata:
    annotations:
      prometheus.io/scrape: "true"
      prometheus.io/port: "80"
```

### Canary Example

With the above configuration, ArgoCD will:

1. Deploy 20% of pods with the new image.
2. Wait 5 minutes, verify health.
3. Deploy 40% more pods.
4. Continue until 100% are on the new version.
5. Automatically rollback if any step fails (health checks, canary analysis).

## 6. Cluster and Environment Management

### Multiple Clusters

ArgoCD can manage multiple clusters from a single installation. Define clusters in the `clusters/` directory:

```yaml
# argocd/clusters/in-cluster.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: monitoring
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/your-org/infra.git
    targetRevision: HEAD
    path: base/monitoring
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
```

```yaml
# argocd/clusters/external.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: monitoring-external
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/your-org/infra.git
    targetRevision: HEAD
    path: base/monitoring
  destination:
    server: https://api.external-cluster.example.com
    namespace: monitoring
```

### Environment Isolation

Use ArgoCD Projects to enforce access control and separation:

```yaml
# argocd/apps/prod-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: prod-api
  namespace: argocd
spec:
  project: production
  # ... source and destination
```

```yaml
# argocd/apps/dev-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dev-api
  namespace: argocd
spec:
  project: development
  # ... source and destination
```

Project policies can restrict which users can create or sync applications in each project.

## 7. Authentication and SSO

ArgoCD supports multiple authentication methods:

### SSO Integration (Keycloak/Okta)

Configure ArgoCD to authenticate against an OpenID Connect provider:

```yaml
# argocd/dex.yaml (or via helm values)
extraEnv:
  - name: ARGOCD_AUTHENTICATION_OPENID_ISSUER_URL
    value: "https://auth.example.com/realms/realm"
  - name: ARGOCD_AUTHENTICATION_OPENID_CLIENT_ID
    value: "argocd"
  - name: ARGOCD_AUTHENTICATION_OPENID_CLIENT_SECRET
    valueFrom:
      secretKeyRef:
        name: argocd-secrets
        key: oidc-client-secret
```

### RBAC in ArgoCD

Define granular access control via RBAC:

```yaml
# argocd/rbac.yaml
apiVersion: v1
kind: Role
metadata:
  name: developer-role
  namespace: argocd
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["get", "list", "watch"]
```

Map LDAP/SSO groups to ArgoCD roles for centralized user management.

## 8. Common Pitfalls and How to Avoid Them

| Pitfall | Result | Fix |
|---------|--------|-----|
| `prune: false` in sync policy | Orphaned resources remain in cluster after manifest removal | Always enable `prune: true` |
| `selfHeal: false` with manual changes | Drift between Git and cluster goes undetected | Use `selfHeal: true` and treat cluster changes as Git updates |
| Applying manifests directly via `kubectl` | Resources created outside ArgoCD are not managed | Enforce `kubectl` restrictions; use `kubectl auth can-i` policies to block direct writes |
| Overlapping application paths | Two applications manage the same resources | Ensure each `path` in the source is unique per application |
| Missing `destination.namespace` | Application fails to sync | Always specify the target namespace explicitly |

## 9. CI/CD Integration

ArgoCD fits naturally into existing CI pipelines. The typical flow is:

1. **Developer pushes code** → CI builds Docker image, pushes to registry.
2. **CI updates image tag** in the manifest (or uses automated semver).
3. **Git commit triggers ArgoCD webhook** (or ArgoCD polls the repo).
4. **ArgoCD syncs the application** → new image is deployed.
5. **Rollback** → revert the Git commit; ArgoCD automatically rolls back.

### GitHub Actions Example

```yaml
name: Update Image Tag
on:
  workflow_dispatch:
    inputs:
      new_tag:
        description: "New image tag"
        required: true
      environment:
        description: "Target environment"
        required: true
        default: "staging"

jobs:
  update-tag:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Update image tag in manifest
        run: |
          sed -i "s|:v[0-9]*\.v[0-9]*\.v[0-9]*|:$${NEW_TAG}|" argocd/base/app/deployment.yaml

      - name: Commit and push
        run: |
          git config user.name "github-actions"
          git config user.email "github-actions@github.com"
          git add argocd/base/app/deployment.yaml
          git commit -m "chore: update image to ${NEW_TAG}"
          git push origin HEAD:${GITHUB_REF}
```

### ArgoCD App Deletion Workflow

When an application is no longer needed:

1. Delete the Application manifest from Git.
2. ArgoCD detects the removal and asks to delete the application.
3. Confirm deletion — ArgoCD will also delete associated Kubernetes resources (if `prune: true`).

## 10. Monitoring and Observability

ArgoCD provides built-in metrics and a healthy UI, but you should also monitor the operator itself.

### ArgoCD Metrics

ArgoCD exposes Prometheus metrics at `/metrics` endpoint. Key metrics include:

- `argocd_app_sync_status{application="<name>"}` — current sync status (0=success, 1=pending, 2=failed)
- `argocd_app_health{application="<name>"}` — health state (0=healthy, 1=degraded, 2=missing)
- `argocd_reconciler_sync_duration_seconds` — how long a sync cycle takes

### Dashboards

Recommended Grafana dashboard panels:

| Panel | Description |
|-------|-------------|
| App sync success rate per day | Trend analysis of automated sync operations |
| Apps by health state | Distribution of healthy vs degraded vs unhealthy applications |
| Sync duration over time | Detect slow reconciliations or timeouts |
| Cluster resource usage | Correlate ArgoCD activity with cluster capacity |

### Health Probes

```yaml
# ArgoCD Application with health configuration
spec:
  syncPolicy:
    automated:
      healthCheckOptions:
        - avoidPatterns: [".*"]
          prune: true
          selfHeal: true
```

The `healthCheckOptions` control how ArgoCD evaluates application health, including ignoring specific patterns and controlling self-healing behavior.

## Conclusion

GitOps with ArgoCD transforms Kubernetes deployment and operations from a series of manual `kubectl` commands into a declarative, auditable, and automated workflow. By moving the desired state into Git and letting ArgoCD continuously reconcile the cluster, you gain:

- **Single source of truth**: Git is the authoritative state of your infrastructure.
- **Automated reconciliations**: Drift is detected and fixed automatically.
- **Auditability**: Every change is a Git commit with a full commit history.
- **Progressive delivery**: Canary and blue-green deployments via Argo Rollouts.
- **Environment isolation**: ArgoCD Projects and multiple cluster management.

Start small: add ArgoCD to one namespace, migrate a non-critical application, and iterate. As your team becomes comfortable with the workflow, expand to environment-wide and multi-cluster setups. The upfront investment in repository structure, RBAC, and monitoring pays off quickly in reduced MTTR and increased deployment confidence.

*Always test ArgoCD changes in a staging environment first. GitOps configuration affects which resources are created, modified, or deleted in your clusters — review applied manifests carefully, especially when using prune and selfHeal. Consult your organization's runbooks and change management processes for production deployments.*