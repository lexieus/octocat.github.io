---
layout: post
title: "Kubernetes Security Hardening: Practical Steps for DevOps Engineers"
date: 2026-12-14 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, security, devops, rbac, network-policies, supply-chain, observability]
description: "A practical guide to hardening Kubernetes clusters: RBAC, network policies, pod security, supply-chain defenses, and audit logging with safe, non-destructive examples."
---

# Kubernetes Security Hardening: Practical Steps for DevOps Engineers

Kubernetes clusters often start open and permissive, and hardening them is an iterative process. This article covers concrete, non-destructive steps DevOps engineers can take to reduce the attack surface and improve cluster security.

## Why Kubernetes Security Matters

A default Kubernetes installation provides significant capabilities — but also significant surface area for misuse. Common risks include:

- **Overly permissive RBAC** — grants that exceed what workloads need
- **Missing network policies** — pods can communicate laterally across namespaces
- **Privileged containers and escalated capabilities** — container escape paths
- **Unverified container images** — supply-chain compromises
- **Direct `kubectl` edits** — configuration drift, no audit trail

This guide offers practical mitigations you can adopt gradually, without requiring a cluster restart or breaking workloads.

## 1. RBAC: Grant Minimal Privileges

RBAC is the first line of defense. The default `cluster-admin` user is convenient but dangerous for daily use.

### Check current cluster-level roles

```bash
# List cluster roles and their aggregates
kubectl get clusterrole | grep -E "NAME|aggregated"

# List roles bound to a specific user
kubectl get clusterrolebinding -A | grep <username>
```

### Create a restricted role for a namespace-scoped workload

```hcl
# rbac-reader.yaml — allows watching resources but not modifying
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: reader
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
```

Apply with:

```bash
kubectl apply -f rbac-reader.yaml
kubectl create rolebinding reader-binding \
  --clusterrole=reader \
  --user=user@example.com
```

**Key principle:** Start with `get/list/watch` only. Add `create`, `update`, or `delete` only when a workload genuinely needs it.

## 2. Network Policies: Control Pod-to-Pod Traffic

By default, all pods in a cluster can reach each other. Network policies express allow-lists as Kubernetes resources.

### Deploy a baseline policy that allows only intra-namespace traffic

```yaml
# allow-intra-namespace.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-intra-namespace
  namespace: default
spec:
  podSelector: {}  # selects all pods in this namespace
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector: {}  # allow from any pod in the same namespace
  egress:
  - to:
    - podSelector: {}
```

Apply:

```bash
kubectl apply -f allow-intra-namespace.yaml
```

### Restrict a specific app to only its frontend and database

```yaml
# allow-web-db.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-db
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: web
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: ingress-nginx
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
```

Apply:

```bash
kubectl apply -f allow-web-db.yaml
```

**Verify:** `kubectl get networkpolicy -A` and `kubectl describe networkpolicy <name> -n <ns>`

## 3. Pod Security Standards: Prevent Privilege Escalation

Pod Security Standards (PSS) enforce constraints at the pod or namespace level. They can block privileged containers, hostPath mounts, and capability escalation.

### Enable PSS at the namespace level

```yaml
# pss-enforce.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  annotations:
    pod-security.kubernetes.io/enforce: "restricted"
    pod-security.kubernetes.io/warn: "baseline"
    pod-security.kubernetes.io/audit: "restricted"
```

Apply:

```bash
kubectl apply -f pss-enforce.yaml
```

### Verify the policy is active

```bash
kubectl get namespace production -o jsonpath='{.metadata.annotations.pod-security\.kubernetes\.io}'
```

### Common PSS violations and fixes

| Violation | Impact | Fix |
|---|---|---|
| `runAsNonRoot: false` | Container runs as root | Set `runAsNonRoot: true` |
| `privileged: true` in container spec | Full host access | Remove `privileged: true`; request only needed capabilities |
| `hostPath` mounts | Host filesystem exposure | Avoid hostPath; use ConfigMaps or emptyDir instead |
| `allowedCapabilities: [`*`]` | All capabilities granted | Specify only required capabilities, e.g., `NET_BIND_SERVICE` |

## 4. Supply-Chain Security: Verified Images

A compromised CI pipeline can push malicious images to your registry. Defend at the image level.

### Pin image versions (never `:latest`)

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      containers:
      - name: app
        image: registry.example.com/my-app@sha256:3a8f72e9d5b8...  # digest, not tag
        # or, if using tags:
        # image: registry.example.com/my-app:1.2.3
```

### Admit only signed images with SigStore (cosign)

```bash
# Verify an image before deploying
cosign verify-registry registry.example.com/my-app:1.2.5

# Or check an image has SBOM and vulnerability scan passed
cosign verify --key cosign.keys.yaml registry.example.com/my-app:1.2.5
```

### Integrate Trivy into CI

```yaml
# .github/workflows/ci.yml
- name: Scan image with Trivy
  run: |
    trivy image registry.example.com/my-app:1.2.5 --exit-code 1 --severity HIGH,CRITICAL
```

## 5. Audit Logging: Who Did What and When

Kubernetes audit logging records every API server request. Enable it to detect ad-hoc `kubectl` changes and troubleshoot incidents.

### Enable audit logging (KubeAPI flags)

Start the API server with:

```bash
--audit-log-path=/var/log/kube-apiserver/audit.log
--audit-log-maxage=30
--audit-log-maxbackup=5
--audit-log-maxsize=100
```

### Define a simple policy (as a ClusterRole, then passed to kube-apiserver)

```yaml
# audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
- level: RequestResponse  # log request and response bodies
  resources:
  - group: ""  # core API group
    resources: ["pods", "services", "configmaps"]
- level: Metalevel  # minimal logging for all other requests
```

### Query the log

```bash
tail -n 50 /var/log/kube-apiserver/audit.log | jq '.objectRoster | .[] | {user, verb, resource, requestKind}'
```

**Practical tip:** Start at `Metadata` level (logs only request metadata, not bodies), then transition to `RequestResponse` for security investigations.

## 6. Secrets Management: Beyond Native K8s Secrets

Kubernetes `Secret` objects are base64-encoded by default — not encrypted at rest, and visible to anyone with `read` access to the secret resource.

### Use external secret stores

| Tool | Use case | Integration |
|---|---|---|
| **HashiCorp Vault** | Dynamic secrets, lease-based access | Vault Agent sidecar or CSI driver |
| **AWS Secrets Manager / GCP Secret Manager** | Cloud-native teams | Provider-specific csi driver |
| **Sealed Secrets (Bitnami)** | Encrypted secrets in Git | `kubectl apply -f` encrypts automatically |

### Example: Sealed Secrets workflow

```bash
# Encrypt a secret so it can be checked into Git
kubectl create secret generic my-secret \
  --from-literal=password=hunter2 \
  -n production

# Seals it — the output is safe to commit
kubectl apply -n production -f - <<'EOF'
apiVersion: bitnami.com/v1
kind: SealedSecret
metadata:
  name: my-secret
  namespace: production
spec:
  encryptedData:
    password: AgB...\n  # base64 of the sealed blob
EOF
```

**Never store raw credentials in Git.** Use one of the above patterns instead.

## Checklist: Is Your Cluster Hardened?

- [ ] RBAC: No user or service account has `cluster-admin` for daily operations
- [ ] Network policies: At least one namespace has an explicit allow policy
- [ ] Pod Security Standards: `restricted` or `baseline` enforced on namespaces
- [ ] Images: All deployments pin image digests, not tags
- [ ] Supply chain: CI scans images for CVEs before promotion
- [ ] Audit logging: API server writes audit logs; logs are shipped to a SIEM
- [ ] Secrets: No raw passwords in `Secret` objects; external store or sealed secrets in use

## Conclusion

Kubernetes security is not a one-time checklist — it's a layering of controls that compound over time. Start with the low-hanging fruit: enable RBAC least-privilege, deploy a basic network policy, and pin image digests. Then iterate: add Pod Security Standards, integrate image signing, and enable audit logging.

**Start small:** Next time you deploy a workload, add `image: my-app@sha256:...` instead of a tag, and add a `NetworkPolicy` that allows only the specific services it needs. The habit of security-first thinking pays off every time.

*Always test changes in a development or staging cluster first. The examples above use read-only inspection and safe, additive patterns; avoid removing permissions or tightening policies on production clusters without first verifying the impact and having a rollback plan.*