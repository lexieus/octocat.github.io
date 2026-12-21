---
layout: post
title: "Kubernetes Pod Security Contexts: Running with Least Privilege"
date: 2026-12-21 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, security, security-contexts, pod-security, least-privilege, devops]
description: "Practical guide to configuring Pod and Container Security Contexts for running Kubernetes workloads with least privilege and reduced attack surface."
---

# Kubernetes Pod Security Contexts: Running with Least Privilege

By default, Kubernetes pods run as the root user (UID 0) with full system capabilities. In production, this is a significant security risk — a compromised pod has unrestricted access to the node and cluster. Security Contexts let you declaratively reduce privileges, restrict capabilities, and limit the blast radius if a container is breached.

This article walks through the practical patterns for configuring Security Contexts at the pod and container level.

## Why Security Contexts Matter

A container running as root inside a cluster can:

- Read host files via volume mounts
- escalate privileges through kernel exploits
- access the Kubernetes API socket (`/var/run/kubernetes/kubelet.sock`)
- modify node-level configurations

Security Contexts address this by letting you:

- Run as a non-root user
- Drop all capabilities and selectively add only what's needed
- Make the root filesystem read-only
- Bind to privileged ports without `NET_BIND_SERVICE`
- Enforce seccomp profiles

## Container-Level Security Context

The most granular control is at the container level. Here's a Deployment running a Node.js app with minimal privileges:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: registry.example.com/my-app:latest
        securityContext:
          # Run as non-root user (must be created in the image or UID 65532 "nobody")
          runAsNonRoot: true
          # Drop all capabilities; add only NET_BIND_SERVICE to allow port binding
          capabilities:
            drop:
            - ALL
            add:
            - NET_BIND_SERVICE
          # Make root filesystem read-only ( apps must use tmpfs for writes)
          readOnlyRootFilesystem: true
        ports:
        - containerPort: 8080
```

**Key directives:**

| Directive | Effect |
|---|---|
| `runAsNonRoot: true` | Kernel will reject `runAsUser: 0`; useful even without `runAsUser` set |
| `runAsUser: <UID>` | Override the user the process runs as inside the container |
| `runAsGroup: <GID>` | Override the primary group |
| `capabilities.drop` | Remove kernel capabilities; `ALL` drops everything |
| `capabilities.add` | Add back specific capabilities (sparse use) |
| `readOnlyRootFilesystem: true` | Prevents writes to the container image layers; use `tmpfs` for temp data |

## Pod-Level Security Context

Pod-level Security Context applies to all containers in the pod and the pod's own privilege settings. This is useful for setting a default user across containers:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: multi-container-pod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: multi-container
  template:
    metadata:
      labels:
        app: multi-container
    spec:
      securityContext:
        # Run the pod as UID 65532 (nobody) — affects pod-level syscalls
        runAsUser: 65532
        runAsGroup: 65532
        fsGroup: 65532
        # All containers inherit these unless overridden at container level
      containers:
      - name: sidecar
        image: registry.example.com/sidecar:latest
        # This container can override specific settings if needed
      - name: app
        image: registry.example.com/my-app:latest
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: my-pvc
```

**Important: `fsGroup` and supplemental groups**

When you set `fsGroup: 65532`, Kubernetes:

1. Creates a supplemental group of GID 65532 in the pod
2. Sets the ownership of the linked PVC to that group
3. Any container that mounts the volume will have files owned by GID 65532

This is essential when you want multiple containers in a pod to share data with consistent permissions.

## Common Patterns

### 1. Restricted Workload (Recommended Default)

Most production workloads should run with these minimal settings:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 65532
  capabilities:
    drop: [ALL]
  readOnlyRootFilesystem: true
```

This prevents the common attack paths of running as root while keeping the application functional for most workloads.

### 2. CAP_NET_BIND_SERVICE for HTTP ports

If your app needs to bind to ports below 1025 (e.g., port 80 for an internal service), you need `NET_BIND_SERVICE` without running as root:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000  # or any non-root UID
  capabilities:
    add: [NET_BIND_SERVICE]
```

Then the app can `bind()` to port 80 without root — the kernel checks the capability instead.

### 3. Scratch filesystem with tmpfs

When `readOnlyRootFilesystem: true`, any writes must go to a `tmpfs` volume. Configure this in your pod:

```yaml
securityContext:
  readOnlyRootFilesystem: true
volumes:
- name: tmp
  emptyDir:
    medium: Memory
containers:
- name: app
  image: app:latest
  securityContext:
    runAsNonRoot: true
  volumeMounts:
  - name: tmp
    mountPath: /tmp
```

The `tmpfs` volume provides fast temporary storage that is cleared when the pod is destroyed.

### 4. Running as root only when necessary

Some legacy applications refuse to run as non-root. In those cases, document why and restrict other areas:

```yaml
securityContext:
  # Run as root — required by this legacy binary
  runAsUser: 0
  # But drop all capabilities to limit what root can do
  capabilities:
    drop: [ALL]
  # Read-only root fs with writable tmpfs for runtime needs
  readOnlyRootFilesystem: true
```

## Verifying Security Contexts

### Check the effective user inside a running pod

```bash
# Find the process UID inside the container
kubectl exec deployment/my-app -- id
# Output: uid=65532(my-app) gid=65532(my-app) groups=65532(my-app)
```

### Verify capabilities are dropped

```bash
# List capabilities the process has
kubectl exec deployment/my-app -- cat /proc/self/status | grep Cap
# Look for CapBnd (bounding set) and CapEff (effective set)
```

### Confirm read-only root filesystem

```bash
# Try writing to a protected path — should fail
kubectl exec deployment/my-app -- touch /etc/passwd && echo "WRITE ALLOWED" || echo "WRITE BLOCKED"
```

## Best Practices

1. **Start with `runAsNonRoot: true`** — this alone prevents the most common `runAsUser: 0` misconfiguration.

2. **Always drop ALL capabilities, then add only what's needed** — this is the principle of least privilege for kernel capabilities.

3. **Use `readOnlyRootFilesystem: true` with `tmpfs` for `/tmp`** — prevents persistence of attacker tools across restarts.

4. **Set `runAsUser` to 65532 (nobody) or a dedicated service UID** — avoid arbitrary UIDs that may conflict with system accounts.

5. **Test with a non-critical Deployment first** — some apps break unexpectedly when forced non-root (paths, config files, socket bindings).

6. **Combine with Network Policies and Pod Security Standards** — Security Contexts are one layer; defense-in-depth is essential.

7. **Automate with OPA Gatekeeper or PSP/PSS** — enforce Security Contexts across the cluster so no pod can be deployed without them.

## Conclusion

Security Contexts are a simple but powerful way to reduce the blast radius of container compromises. Start by adding `runAsNonRoot: true` and `readOnlyRootFilesystem: true` to your Deployments, then gradually add capability restrictions and `runAsUser` overrides. Pair this with Network Policies, admission controllers, and regular vulnerability scanning for a hardened cluster posture.

*Always test Security Context changes on a staging cluster before rolling them out to production. A missing config file or inability to write logs can break workloads unexpectedly. Use `tmpfs` volumes for any runtime writes, and validate that your health checks and liveness probes still function with reduced privileges.*

---
*This article draws on common Kubernetes security patterns. Actual Security Context behavior depends on your kernel version, container runtime, and cluster security configuration. Consult your distribution's security guidelines for distribution-specific recommendations.*