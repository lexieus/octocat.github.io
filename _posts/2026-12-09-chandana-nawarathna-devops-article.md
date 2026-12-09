---
layout: post
title: "Kubernetes Pod Security Standards and Security Contexts: A Practical DevOps Guide"
date: 2026-12-09 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, security, pod-security-standards, security-context, devops, hardening]
description: "A practical guide to implementing Pod Security Standards and configuring security contexts in Kubernetes to harden workloads, restrict container capabilities, and enforce organizational security policies."
---

# Kubernetes Pod Security Standards and Security Contexts: A Practical DevOps Guide

In Kubernetes, every pod runs with implicit privileges unless explicitly constrained. Containers typically run as root with full host access, creating significant security risks in multi-tenant clusters. Pod Security Standards (PSS) and Security Contexts provide the mechanisms to restrict container capabilities, enforce least-privilege principles, and align clusters with organizational security policies.

This article walks through practical implementations you can apply today — no external validators or proprietary tools required.

## Why Pod Security Matters

A container running as root inside a pod can:

- Read host filesystem paths via `/proc`, `/sys`, and mounted volumes
- Bind to privileged ports and escalate to the host namespace
- Execute arbitrary system commands through `exec` entries in specs

Without security boundaries, a single compromised workload can impact other pods on the same node or the underlying infrastructure. Pod Security Standards address this by defining three enforcement levels — **baseline**, **restricted**, and **privileged** — and Security Contexts let you apply these at the pod or container level.

## Pod Security Standards Enforcement Levels

| Level | Description | Key Restrictions |
|---|---|---|
| **baseline** | Minimum security expectations | No `runAsUser` restrictions, but warnings for dangerous settings |
| **restricted** | Strongest baseline for multi-tenant workloads | `runAsNonRoot`, read-only root filesystem, no privileged containers |
| **privileged** | No restrictions (default if none specified) | Full host access, no constraints |

Most production clusters should operate at the **restricted** level or higher.

## Step 1: Enable Pod Security Standards via Namespace Labels

Kubernetes evaluates PSS labels on namespaces. A pod's security context is checked against the namespace's declared level. If a pod violates the namespace's policy, it is rejected by the API server (unless overridden by an explicit `allow` annotation).

Create or update a namespace with the PSS label:

```bash
kubectl label namespace team-alpha-prod \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest \
  --overwrite
```

**Label meanings:**

| Label | Value | Effect |
|---|---|---|
| `pod-security.kubernetes.io/enforce` | `baseline`/`restricted`/`privileged` | Enforces the stated level |
| `pod-security.kubernetes.io/enforce-version` | `latest`/`1.25`/etc | Specifies the API version for evaluation |
| `pod-security.kubernetes.io/warn` | `true`/`false` | Emits warnings instead of rejecting pods (useful for transition) |

**Transition strategy:** Start with `warn: true` for one sprint, then switch to `enforce: restricted` once all workloads are compliant.

## Step 2: Configure Security Context at Pod and Container Levels

Security Context defines privilege and identity settings. It can be applied at the pod level (shared across all containers) or container level (individual settings).

### Pod-Level Security Context

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-webapp
  namespace: team-alpha-prod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    readOnlyRootFilesystem: true
  containers:
  - name: app
    image: nginx:1.25
    ports:
    - containerPort: 80
```

**Fields explained:**

| Field | Value | Effect |
|---|---|---|
| `runAsNonRoot: true` | forces the container to fail if the process attempts to run as root |
| `runAsUser: 1000` | sets the user ID under which the container runs |
| `fsGroup: 1000` | supplementary group ID for filesystem access (e.g., persistent volume ownership) |
| `readOnlyRootFilesystem: true` | mounts the container's root filesystem as read-only; tmpfs can be used for writable temp space |

### Container-Level Security Context

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
  namespace: team-alpha-prod
spec:
  containers:
  - name: app
    image: myapp:latest
    securityContext:
    - allowPrivilegeEscalation: false
    - capability:
        add: ["NET_BIND_SERVICE"]
        drop: ["ALL"]
    readOnlyRootFilesystem: true
  - name: sidecar
    image: my-sidecar:latest
```

**Container-specific fields:**

| Field | Value | Effect |
|---|---|---|
| `allowPrivilegeEscalation: false` | prevents the container from gaining more privileges than its parent process |
| `capability.add` / `capability.drop` | Linux capability manipulation — only grant what's strictly needed |
| `runAsUser`, `runAsNonRoot` | per-container user identity overrides |

## Step 3: Enforce `runAsNonRoot` and `runAsUser` at Admission Time

While PSS labels provide namespace-level enforcement, explicit security contexts give you granular control. Always declare `runAsUser` alongside `runAsNonRoot` so the runtime knows which UID to use.

**Anti-pattern — relying solely on `runAsNonRoot` without `runAsUser`:**

```yaml
# BAD: runtime picks an arbitrary UID, which may not match expectations
securityContext:
  runAsNonRoot: true
```

**Best practice — always pair `runAsNonRoot` with an explicit `runAsUser`:**

```yaml
# GOOD: deterministic user identity
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
```

**Verification:** After applying a pod with the above spec, confirm:

```bash
kubectl exec secure-webapp -- id
# expected output: uid=1000(app) gid=1000(app) groups=1000(app)
```

## Step 4: Restrict Linux Capabilities

Containers start with a broad set of Linux capabilities. Dropping unnecessary ones and adding only what's required reduces the attack surface.

**Minimal capability set for a typical web application:**

```yaml
securityContext:
  capabilities:
    add:
    - NET_BIND_SERVICE       # needed to bind to ports < 1025 without root
    drop:
    - ALL                  # drop all capabilities by default
```

**Common capabilities and when they're needed:**

| Capability | When it's needed |
|---|---|
| `NET_BIND_SERVICE` | Binding to privileged ports (< 1025) without running as root |
| `NET_RAW` | Raw socket operations (packet capture, some CNI plugins) |
| `SYS_ADMIN` | Broad syscall access — avoid unless absolutely necessary |
| `KILL` | Sending signals to other processes in the same namespace |
| `SETUID`, `SETGID` | Changing effective UID/GID at runtime |

**Rule of thumb:** Start with `drop: ALL`, then `add` only the capabilities your application demonstrably needs. Use `kubectl describe pod <pod-name> -o yaml` to audit which capabilities a running container actually holds.

## Step 5: Enforce Image and Runtime Constraints

Beyond the security context, additional hardening steps further reduce risk.

### Run a Non-Root User in the Application Image

Prefer distroless or distroless-based images that don't include a shell or package manager. If using a custom image, ensure the application runs as a non-root user already baked in:

```dockerfile
# Dockerfile snippet
USER appuser
CMD ["my-app"]
```

Then reference that user in the security context (or let the image define it):

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000  # matches the image's appuser UID
```

### Prevent Privileged Mode

Explicitly set `privileged: false` to ensure the container cannot request privileged mode, even if the namespace policy is permissive:

```yaml
securityContext:
  privileged: false
```

### Use Seccomp Profiles

Seccomp (Secure Computing Mode) restricts the system calls a container can make. Kubernetes defaults to `runtime/default`, but you can specify a profile:

```yaml
securityContext:
  seccompProfile:
    type: RuntimeDefault
    # Or specify a local profile mounted from a ConfigMap:
    # localhost/my-seccomp-profile
```

## Step 6: Validate and Audit Security Contexts

After deploying security contexts, verify that pods are running as expected and that no workloads have been silently blocked.

### Check the effective security context:

```bash
kubectl get pod secure-webapp -o yaml -n team-alpha-prod | grep -A5 "securityContext:"
```

### List namespaces with PSS enforcement:

```bash
kubectl get namespaces -o json | jq '.items[] | {name: .metadata.name, enforce: .metadata.annotations."pod-security.kubernetes.io/enforce"}'
```

### Simulate a privileged escalation attempt and confirm rejection:

```yaml
# Temporary test manifest — should be rejected if PSS restricted is active
apiVersion: v1
kind: Pod
metadata:
  name: privileged-test
  namespace: team-alpha-prod
spec:
  securityContext:
    privileged: true
  containers:
  - name: test
    image: nginx:1.25
```

Apply it and observe the status:

```bash
kubectl apply -f privileged-test.yaml
# expected: Error: pod "privileged-test" is denied by PodSecurityPolicy: privileged containers are not allowed
# (or PSS rejection message depending on cluster configuration)
```

## Step 7: Organize Security Policies Across Environments

Consistent policy application across namespaces and clusters is key to maintainable security.

### Recommended folder structure:

```
k8s/
├── base/
│   ├── namespace/
│   │   └── team-alpha-prod.yaml   # includes PSS labels
│   ├── deployment/
│   │   └── webapp.yaml            # includes securityContext
│   └── rbac/
│       └── restrictive-role.yaml
├── overlays/
│   ├── dev/
│   ├── staging/
│   └── prod/
```

### CI/CD integration: Add a pre-apply step that validates security context compliance:

```bash
# In a GitHub Actions or GitLab CI job
python3 validate_pss.py \
  --namespace team-alpha-prod \
  --manifest deployment/webapp.yaml
```

The script can check for required fields (`runAsNonRoot`, `runAsUser`, `readOnlyRootFilesystem`) and fail the pipeline if they're missing.

## Conclusion

Pod Security Standards and Security Contexts are the foundation of Kubernetes cluster hardening. By declaring namespace-level enforcement labels, configuring `runAsNonRoot`/`runAsUser`, dropping unnecessary Linux capabilities, and enforcing read-only root filesystems, you reduce the attack surface of every workload without requiring expensive third-party tools.

**Start small:** Pick one team's namespace, add the PSS label, update a Deployment with a minimal security context, and verify it works. Then roll the pattern outward — adding capabilities restrictions, fsGroup handling, and Seccomp profiles as your team gains confidence.

*Always test security context changes in a development or staging namespace first. The examples above use read-only inspection commands and safe configuration patterns; avoid reducing `runAsUser` below the application's actual requirements without validating runtime behavior.*

*Further reading: Kubernetes Pod Security Standards (official doc); Seccomp in Kubernetes; Linux Capabilities Explained; OPA Gatekeeper: Policy-as-Code for Kubernetes Security.*