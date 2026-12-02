---
layout: post
title: "Kubernetes NetworkPolicies: Securing Pod-to-Pod Communication"
date: 2026-12-02 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, networkpolicy, security, cilium, calico, devops]
description: "A practical guide to implementing Kubernetes NetworkPolicies for pod-to-pod traffic control, with Calico and Cilium examples, namespace isolation patterns, and common pitfalls."
---

# Kubernetes NetworkPolicies: Securing Pod-to-Pod Communication

In default Kubernetes clusters, all pods can communicate with each other without restrictions. This flat network model is convenient for development but unacceptable for production workloads. NetworkPolicies provide Kubernetes-native firewall functionality, allowing you to define which pods can send and receive traffic based on labels, namespaces, and ports.

This article walks through practical NetworkPolicy patterns, from basic isolation to advanced use cases with Calico and Cilium.

## Why NetworkPolicies Matter

Without network segmentation, a compromised pod can lateral-move across your cluster, accessing databases, metadata servers, or other workloads it shouldn't touch. NetworkPolicies let you:

- **Reduce the attack surface** by limiting acceptable traffic paths
- **Enforce zero-trust networking** between workloads
- **Meet compliance requirements** for data isolation
- **Prevent blast radius** when a service is breached

## Prerequisites: Choose a CNI that Supports NetworkPolicies

Not all CNI plugins implement the full NetworkPolicy API. Before writing policies, verify your cluster's CNI supports them.

**Check if NetworkPolicies are active:**

```bash
kubectl get networkpolicy -A
```

If you see `No resources found` but your CNI claims support, the plugin may have limited implementation.

**Popular CNIs with full NetworkPolicy support:**

| CNI Plugin | Status |
|---|---|
| Calico | Fully supported |
| Cilium | Fully supported (eBPF-based) |
| Romana | Fully supported |
| Weave Net | Supported with limitations |
| AWS VPC CNI | Partial — requires `networkpolicy` namespace annotation |

If your CNI doesn't support NetworkPolicies, traffic flows as unrestricted as before.

## Basic: Allow Ingress Only from Specific Namespaces

The most common pattern is isolating a namespace so its pods only accept traffic from designated namespaces (e.g., allowing a `production` database namespace to receive traffic only from a `staging` application namespace).

### Manifest: Database namespace accepts traffic only from `apps` namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-apps-to-db
  namespace: production-db
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: apps
    ports:
    - protocol: TCP
      port: 5432
```

**Key parts:**

- `podSelector: {}` — selects all pods in the `production-db` namespace (empty selector matches everything)
- `policyTypes: [Ingress]` — only controls incoming traffic; egress defaults to Allow all
- `namespaceSelector.matchLabels: name: apps` — only pods labeled `name: apps` in any namespace may initiate connections to port 5432

Apply with:

```bash
kubectl apply -f allow-apps-to-db.yaml
```

## Basic: Egress Restriction — Only Allow DNS and Outbound

Restricting outbound traffic is less common but useful for preventing data exfiltration or unexpected external calls.

### Manifest: Pods in `monitoring` namespace may only resolve DNS and reach approved endpoints

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: egress-dns-only
  namespace: monitoring
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        not:  # allow all IPs except these are blocked; use CIDR instead for allow-list
          - 169.254.169.254  # block metadata server access
          - 0.0.0.0/0        # block everything by default (use allow-list style below)
    - ipBlock:
        cidr: 8.8.8.8/32    # allow Google DNS
    - ipBlock:
        cidr: 8.8.4.4/32    # allow Google DNS backup
    ports:
    - protocol: TCP
      port: 53
```

**Note:** Cloud providers often block `169.254.169.254` (metadata endpoint) through other means (instance metadata service hardening). The `not` operator in `ipBlock` is less common; most deployments use allow-lists instead.

## Intermediate: Self-Referencing and Intra-Namespace Control

A common pattern is allowing pods to accept traffic from other pods within the same namespace, while blocking external traffic. This is useful for databases or caches that should only talk to each other.

### Manifest: Allow same-namespace traffic only

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: intra-namespace-only
  namespace: caching
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app in (redis, postgres, elk)
  egress:
  - to:
    - podSelector:
        matchLabels:
          app in (redis, postgres, elk)
```

This policy:

- Allows ingress only from pods labeled `app: redis`, `app: postgres`, or `app: elk` within the same namespace
- Allows egress only to those same pod types
- Effectively blocks all external traffic while keeping intra-namespace communication intact

## Advanced: Using Layer Labels for Multi-Tenant Isolation

In multi-tenant clusters, you may want to isolate workloads by tenant label. This pattern uses a consistent label strategy across all namespaces.

### Label strategy: `tenant: acme` on all resources belonging to Acme Corp

```yaml
# Allow Acme frontend to talk to Acme backend only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: acme-frontend-to-backend
  namespace: acme-prod
spec:
  podSelector:
    matchLabels:
      app: acme-backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: acme-frontend
          tenant: acme
    ports:
    - protocol: TCP
      port: 8080
```

This policy only allows pods that have **both** `app: acme-frontend` **and** `tenant: acme` labels to connect to the backend on port 8080. Even if another application has `app: acme-frontend` but a different tenant, traffic is blocked.

## Advanced: Cilium NetworkPolicy with Labels and Identity

If you're using Cilium, you can express policies using Cilium's more expressive labels and identity-based matching, which works across namespaces without needing explicit `namespaceSelector`.

### Manifest: Cilium NetworkPolicy — allow traffic based on security identities

```yaml
apiVersion: cilium.io/v1
kind: CiliumNetworkPolicy
metadata:
  name: allow-web-to-api
  namespace: production
spec:
  ingress:
  - fromEntities:
    - identity: 100  # identity of the frontend pod (e.g., K8sServiceAccount or label-based)
  toPorts:
  - ports:
    - port: "8080"
      protocol: TCP
  selector:
    app: api-server
```

Cilium policies can reference identities by IP, K8s service account, or computed from label selectors. The `fromEntities` field is Cilium-specific and offers richer expression than the standard Kubernetes NetworkPolicy API.

## Common Pitfalls and Gotchas

| Pitfall | Symptom | Fix |
|---|---|---|
| `policyTypes` missing `Ingress` or `Egress` | Traffic still flows unrestricted | Always explicitly set the policy types you want to control |
| Selector matches too many pods | Overly broad blocking/allowing | Use more specific `matchLabels` or `matchExpressions` |
| Forgetting to allow DNS (UDP/TCP 53) | Pods can't resolve names, appear "unhealthy" | Add a policy allowing DNS outbound, or use `169.254.169.254` metadata block as a test |
| Default-allow egress policyTypes only | Egress is wide open by default | Add `policyTypes: [Egress]` to your Ingress-only policies — egress won't be implicitly allowed if you explicitly declare policies |
| Selector syntax error `app in (redis, postgres)` | Policy fails to apply | Ensure label values are quoted and the syntax matches Rego-style set notation |
| NetworkPolicy in wrong namespace | Policy has no effect | NetworkPolicies are namespace-scoped; apply to the namespace containing the `podSelector` |

## Debugging: Verify Policy Effectiveness

**Check if a policy is active and enforced:**

```bash
# List all NetworkPolicies in a namespace
kubectl get networkpolicy -n production

# Describe a specific policy to see rule details
kubectl describe networkpolicy allow-apps-to-db -n production

# Check which pods the policy selects
kubectl get pods -n production -l app=acme-backend -o wide
```

**Test policy enforcement with a dry-run pod:**

```bash
# Create a temporary test pod that should be blocked
kubectl run test-client --image=registry.k8s.io/e2e-test-images/echoserver:2.0 --restart=Never

# Try connecting to the target port from the test pod
kubectl exec test-client -- curl -s -o /dev/null -w "%{http_code}" http://<target-pod>:5432

# If the policy blocks it, you'll get a connection refused or timeout
```

**View audit logs (if your CNI supports it):**

```bash
# Calico logs
kubectl logs -n kube-system -l k8s-app=calico-node

# Cilium logs
kubectl logs -n kube-system -l k8s-app=cilium
```

## Best Practices

1. **Start with a "logging-only" or audit mode** — Most CNIs let you observe what NetworkPolicies would block without actually blocking. Calico, for example, can be configured to log denied packets without enforcement. Use this to validate policies before full rollout.

2. **One policy per concern** — Instead of one giant NetworkPolicy with 20 rules, create separate policies for distinct goals: one for ingress, one for egress, one for database isolation, one for monitoring access. This makes them easier to review, debug, and compose.

3. **Use consistent label patterns** — Adopt a labeling convention (e.g., `tier: frontend`, `tier: backend`, `app: <service>`, `tenant: <org>`) and apply it universally. Consistent labels make policies composable and reduce the chance of accidental gaps.

4. **Allow DNS and metadata first** — Before restricting traffic, ensure your policies allow necessary DNS resolution and, if applicable, instance metadata access. A common migration pattern is: (1) allow all, (2) add restrictive policies, (3) verify connectivity, (4) remove broad allow rules.

5. **Pair with PodSecurityPolicies or Pod Security Standards** — NetworkPolicies control network flow, but Pod Security Standards control runtime behavior. Together they provide defense-in-depth: even if a pod is reached, its capabilities and privileges are limited.

6. **Version your NetworkPolicy manifests** — Treat them like any other infra code: store in Git, review in CI, and track changes. A drifted NetworkPolicy is a security risk that's easy to miss.

## Conclusion

Kubernetes NetworkPolicies are the platform's native way to enforce network segmentation and zero-trust networking. Starting with namespace-level ingress restrictions, progressing to per-pod egress controls, and combining with CNI-specific features (Calico's `not` ipBlock, Cilium's identity-based policies) gives you a graduated approach to securing your cluster.

Begin with a single policy that isolates a critical namespace — for example, blocking all external ingress to your database tier — then iterate outward. Pair NetworkPolicies with consistent labeling, CI-tested manifests, and regular connectivity verification to keep your cluster both secure and operational.

*Always test new NetworkPolicies in a non-critical namespace or with your CNI's audit/logging mode before enforcing them cluster-wide. A misconfigured policy can block legitimate workloads and cause unexpected outages.*

---