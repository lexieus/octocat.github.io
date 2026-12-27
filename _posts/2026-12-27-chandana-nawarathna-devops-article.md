---
layout: post
title: "Kubernetes Pod Debugging: Systematic Steps to Identify and Resolve Common Failures"
date: 2026-12-27 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, debugging, ops, troubleshooting, containers]
description: "A practical, step-by-step framework for debugging Kubernetes pods — from basic status checks to container logs, events, and resource diagnostics."
---

# Kubernetes Pod Debugging: Systematic Steps to Identify and Resolve Common Failures

A Kubernetes pod that won't start or keeps restarting is one of the most common
scenarios for any DevOps engineer. The difference between a five-minute fix and
a twenty-minute Googling session is having a systematic approach. This article
provides a repeatable framework for debugging pod failures, using only `kubectl`
and standard Kubernetes debugging patterns.

## 1. Start with the pod status

Always begin by checking the pod's phase and container states.

```bash
# Show all pods across namespaces (filter as needed)
kubectl get pods -A

# Focus on a specific namespace
kubectl get pods -n production
```

| Phase    | Meaning |
|----------|---------|
| `Running` | All containers are running and healthy |
| `Pending` | The pod cannot be scheduled, or is waiting for some condition |
| `Succeeded` | The container finished successfully (not typical for services) |
| `Failed` | The container exited with a non-zero exit code |
| `Unknown` | The cluster lost communication with the pod |

## 2. Inspect container restart policy and status

```bash
kubectl get pod <pod-name> -n <namespace> -o wide
```

Look for:

- `RESTARTS` count — increasing restarts usually indicate a crashing container
- `STATUS` — `Error` or `CrashLoopBackOff` means the container is failing
- `READY` — `0/1` means the container is not passing readiness checks

## 3. Read the container logs

```bash
kubectl logs <pod-name> -n <namespace>
```

If the container crashes quickly, you may see only the last few lines. Use
`--previous` to inspect the most recent container incarnation if the pod has
already been restarted:

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

## 4. Check pod events

Events are the primary way Kubernetes records why a pod is in a given state.

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Scroll to the **Events** section at the bottom. Look for entries such as:

- `FailedScheduling` — the pod could not be scheduled onto any node
- `BackOff` — Kubernetes is retrying based on a failure policy (e.g. `ImagePullBackOff`, `ErrImagePull`)
- `DefaultWarning` / `Normal` — usually informational, but worth scanning
- `Warning` with `MountVolume.SetupFailed` — volume attachment or permission issue

## 5. Investigate node-level issues

If the pod is `Pending` due to scheduling, check node resources:

```bash
# Show node resource status
kubectl describe nodes

# Check for volume capacity or CPU/memory constraints
kubectl get nodes -o wide
```

A `Pending` pod with `0/1 nodes are available: 1 Insufficient cpu.` means the
cluster does not have enough CPU capacity. Similarly, `Insufficient memory`
indicates a memory shortage.

## 6. Examine the container image and image pull policy

If events show `ImagePullBackOff` or `ErrImagePull`:

```bash
# Verify the image exists and is accessible
docker pull <image-name>:<tag>

# Check the imagePullPolicy in the pod spec
# - Always: always pull (good for CI/CD, bad for slow networks)
# - IfNotPresent: use local image if available
# - Never: never pull (use only if you manage images manually)
```

Also verify:

- The image repository and tag are correct
- The cluster has pull access to the registry (private repo credentials?)
- The `imagePullSecret` is attached to the pod or service account

## 7. Inspect resource requests and limits

Incorrect resource configuration can cause `OOMKilled` or scheduling failures.

```bash
kubectl get pod <pod-name> -n <namespace> -o yaml
```

Look at the `resources:` section under `containers:`. Common issues:

- **`OOMKilled`** — the container exceeded its memory limit; consider raising
  `limits.memory` or adding `requests.memory` for scheduler awareness
- **`CPU throttling`** — the container hit its CPU limit; raise `limits.cpu` if
  the workload legitimately needs more
- **Missing requests** — the scheduler may not place the pod optimally; add
  reasonable `requests` values

## 8. Verify security context and permissions

```bash
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.spec.containers[0].securityContext}'
```

Check for:

- `runAsNonRoot: true` — recommended practice
- `runAsUser` — ensures the container runs as a specific user
- `allowPrivilegeEscalation: false` — prevents privilege escalation
- `capabilities.drop` — drops all capabilities by default

If the pod was previously working and you just changed the security context,
reverting those changes often restores functionality.

## 9. Debug with an interactive shell

If the container is running but you need to inspect the filesystem or run
commands inside it:

```bash
# If the container has bash or sh
kubectl exec -it <pod-name> -n <namespace> -- /bin/bash

# If the container does not have a shell, use sh
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh
```

From inside the shell, you can:

- Check log files under `/var/log/`
- Inspect configuration files
- Test network connectivity with `ping`, `curl`, or `nc`
- Verify environment variables with `env` or `printenv`

> **Security note:** Only use `kubectl exec` on clusters and namespaces you
> own. Avoid running privileged commands or exposing secrets from inside a
> debug shell.

## 10. Common failure patterns and fixes

| Symptom | Likely Cause | Quick Fix |
|---------|-------------|-----------|
| `CrashLoopBackOff` | Container exits immediately | `kubectl logs` → fix application code or config |
| `ImagePullBackOff` | Wrong image tag, registry auth issue | Check image name/pull policy; add `imagePullSecret` |
| `Pending` | No node has enough resources | Add node capacity, or reduce resource requests/limits |
| `OOMKilled` | Memory limit too low | Increase `limits.memory`; ensure `requests.memory` is set |
| `Evicted` | Node ran out of memory/kubelet eviction threshold | Add more nodes, or reduce memory requests on the pod |
| `Eviction` | Kubelet proactively evicting pods | Check `eviction-rate-limit` and node pressure conditions |

## Conclusion

A systematic debugging approach turns an opaque failure into a series of
verifiable steps. Start from the top of this checklist and work downwards —
status → logs → events → node resources → image → resources → security context.
Most pod failures are resolved within the first three steps. When you document
the pattern you used to resolve each incident, you build internal knowledge that
reduces mean time to resolution (MTTR) for the entire team.

*Always test changes in a staging or development namespace before applying them
to production. Kubernetes debugging can reveal configuration issues that, if
remediated incorrectly, may impact other workloads on the same cluster.*

---
*This article draws on common Kubernetes debugging patterns and production
experience. Actual debugging steps vary by cluster configuration, container
runtime, and environment. Consult your cluster's documentation and your
organization's runbooks for distribution-specific guidance.*