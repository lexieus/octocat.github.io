## Jekyll YAML Front Matter

layout: post
title: "Practical Kubernetes Network Policies: Securing Inter-Workload Communication"
date: 2026-12-01 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, network-policies, security, cilium, calico, devops]
description: "A practical guide to implementing NetworkPolicies in Kubernetes, covering baseline security, allowing selective traffic, and common patterns with Cilium and Calico."

---

# Practical Kubernetes Network Policies: Securing Inter-Workload Communication

When multiple namespaces and applications share a Kubernetes cluster, the default **allow-all** network policy is a significant security liability. Without explicit policies, every pod can reach every other pod on the cluster network, meaning a compromised application can scan, probe, or exfiltrate data from any other workload. This article walks through practical NetworkPolicy patterns you can apply today, using both native Kubernetes resources and popular CNI plugins like Cilium and Calico.

## Why Network Policies Matter

Kubernetes clusters often start with a flat network where all pods can communicate freely. This default posture is convenient during development but unacceptable in production. Network policies let you:

- **Reduce the attack surface** by limiting which pods can send/receive traffic
- **Enforce zero-trust networking** between namespaces and services
- **Contain breaches** — if one workload is compromised, lateral movement is restricted
- **Meet compliance requirements** for network isolation and access control

## Baseline: Explicitly Deny All Traffic

The most effective starting point is to install a default-deny NetworkPolicy in each namespace. This blocks all traffic *into* and *out of* the namespace unless a specific allow rule matches.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

**Important:** Apply this policy *after* your allow-lists. If you have a namespace where you want selective access, add allow rules *before* or *adjacent* to the default-deny policy.

## Allow Selective Ingress from Specific Services

A common pattern is allowing ingress only from designated services, such as an API gateway or database proxy. Here's an example that permits traffic from a service named `api-gateway` in the `frontend` namespace to pods labeled `app: backend` in the `production` namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: frontend
    - podSelector:
        matchLabels:
          app: api-gateway
  policyTypes:
  - Ingress
```

**Key fields explained:**

- `podSelector` — Selects the destination pods this rule applies to (based on labels)
- `ingress.from` — Defines the permitted sources, composable from:
  - `namespaceSelector` — Match by namespace labels (e.g., `name: frontend`)
  - `podSelector` — Match by pod labels (e.g., `app: api-gateway`)
  - `ipBlock` — Exclude or allow specific CIDRs
  - `port` — Restrict to specific ports and protocols
- `policyTypes` — `Ingress` controls inbound traffic; `Egress` controls outbound

## Allow Selective Egress to External Resources

Outbound traffic rules are equally important. For example, to allow your backend pods to reach only the required external databases while blocking everything else:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backed-egress-db
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  egress:
  - to:
    - ipBlock:
        cidr: 10.20.30.0/24
    - namespaceSelector:
        matchLabels:
          name: database
    ports:
    - protocol: TCP
      port: 5432
  policyTypes:
  - Egress
```

This rule permits egress only to CIDR `10.20.30.0/24` or pods in a namespace labeled `name: database`, specifically on port 5432 (PostgreSQL). All other outbound traffic is blocked.

## Common Patterns and Best Practices

### 1. Allow HTTP/HTTPS Ingress from an Ingress Controller

If you use an Ingress controller (NGINX, Ambassador, Traefik), you typically need to allow inbound HTTP/HTTPS traffic from the controller's service account or namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-from-ingress-nginx
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          k8s-app: ingress-nginx
    ports:
    - protocol: TCP
      port: 80
    - protocol: TCP
      port: 443
  policyTypes:
  - Ingress
```

### 2. Allow Database Access from Application Pods Only

Restrict database access to application pods that actually need it, using a label selector:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-app-to-db
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: backend
    ports:
    - protocol: TCP
      port: 5432
  policyTypes:
  - Ingress
```

### 3. Self-Referencing Traffic (Pods Talking to Themselves)

Workloads often need to receive their own traffic (e.g., for health checks or session affinity). You can allow a pod to accept its own initiated connections:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-self-referencing
  namespace: production
spec:
  podSelector: {}
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: my-service
  policyTypes:
  - Ingress
```

### 4. RDS/Aurora or External Service Isolation

When using managed database services, you may want to restrict access to specific CIDRs assigned by the cloud provider:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-db-from-trusted-subnets
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
  - from:
    - ipBlock:
        cidr: 10.0.0.0/8   # Replace with your VPC/CIDR range
  policyTypes:
  - Ingress
```

## Implementing with CNI Plugins

The native Kubernetes NetworkPolicy API is supported by most CNI plugins, but some advanced features require plugin-specific custom resources.

### Cilium

Cilium extends NetworkPolicy with Layer 7 filtering and identity-based rules:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: allow-http-from-frontend
  namespace: production
spec:
  selector:
    app: backend
  ingress:
  - fromEndpoints:
    - matchLabels:
        k8s-app: ingress-nginx
  egress:
  - toEndpoints:
    - matchLabels:
        k8s-app: backend-service
  applicationProtocol: http
```

### Calico

Calico's NetworkPolicy syntax is identical to the native Kubernetes API, but you can also use its `GlobalNetworkPolicy` for cluster-wide rules:

```yaml
apiVersion: networking.k8s.io/v1
kind: GlobalNetworkPolicy
metadata:
  name: block-egress-to-unauthorized
spec:
  selector: {}
  egress:
  - action: deny
    source:
      nets: ['10.0.0.0/8']
    ports:
    - port: '0-65535'
    protocol: 'all'
```

## Debugging and Validation

### Check Which Pods a Policy Affects

```bash
# List network policies in a namespace
kubectl get networkpolicy -n production

# Describe a specific policy
kubectl describe networkpolicy allow-frontend-to-backend -n production
```

### Simulate Policy Behavior

Many clusters ship with `dry-run` or audit modes. For example, with Cilium:

```bash
cilium policy explain --show-logging allow-frontend-to-backend
```

This outputs a detailed explanation of how the policy is evaluated, including which rules match and which packets are accepted or rejected.

### Verify Policy Installation

```bash
# Confirm the CNI plugin is active and NetworkPolicy CRD is available
kubectl get cni-config -n kube-system
kubectl api-versions | grep networking
```

## Migration Checklist

If you're transitioning from an allow-all cluster to a policy-enforced one:

1. **Start with audit-only mode** — If your CNI supports it, configure policies to log violations without blocking, then iterate the allow rules until no new logs appear.
2. **Add allow rules before default-deny** — Write your permit rules first, then install the default-deny policy so you don't lock yourself out.
3. **Test in a non-critical namespace first** — Validate policies on a dev or staging namespace before rolling out to production.
4. **Version-control all NetworkPolicy manifests** — Treat them as infrastructure code: review in PRs, test in CI, and roll out gradually.
5. **Document exception rules** — Keep a running list of why each allow rule exists, to avoid " zombie rules " that no one remembers the purpose of.

## Conclusion

Network policies are one of the most impactful security controls you can add to a Kubernetes cluster with minimal friction. Start with a default-deny baseline, then add targeted allow rules for your actual traffic patterns — Ingress from ingress controllers, Egress to approved databases, and controlled pod-to-pod communication. Use label selectors and namespace selectors to keep policies concise and maintainable, and always validate in a non-critical environment before enforcing cluster-wide.

*Always test new NetworkPolicies in audit mode before enforcing them. A misconfigured rule can block legitimate workloads and cause unexpected outages. CNI plugin features (L7 filtering, identity-based rules) vary — consult your plugin's documentation for advanced use cases.*

*Further reading: Kubernetes Docs – "NetworkPolicies," Cilium Documentation, Calico NetworkPolicy Guide, "Designing Machine Learning Systems" – network security best practices.*