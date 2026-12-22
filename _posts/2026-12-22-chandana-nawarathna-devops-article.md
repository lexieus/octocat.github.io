---
layout: post
title: "Kubernetes Network Policies: Container-Level Traffic Control"
date: 2026-12-22 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags:
  - kubernetes
  - network-policies
  - security
  - devops
description: "Practical guide to container-level network traffic control using Kubernetes Network Policies, with examples for ingress, egress, multi-tenant isolation, and verification."
---
# Kubernetes Network Policies: Container‑Level Traffic Control

By default, all pods in a Kubernetes cluster can communicate with each other freely. In production, this flat network model is a significant security risk — a compromised pod can scan other pods, exfiltrate data, or pivot across the cluster. Network Policies let you declare which pods can accept traffic, effectively creating a firewall around your workloads.

## Why Network Policies Matter

A pod without a Network Policy can receive traffic from any other pod in the same namespace (and across namespaces depending on cluster configuration). This means:

- A vulnerable web server can be probed by other application pods
- A database pod can be accessed by any pod that can reach its IP
- Malware spreading laterally can move freely between workloads

Network Policies replace this implicit allow with explicit rules, following the principle of least privilege for network access.

## Selectors and Rules

A Network Policy consists of **selectors** (which pods the policy applies to) and **rules** (which traffic is allowed or denied). The most common selector matches pods by labels:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-frontend
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: web-frontend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 8080
```

In this example, only pods with `app: backend` can send traffic to pods with `app: web-frontend` on port 8080.

## Egress Control

Network Policies also control **egress** (outbound) traffic, which is essential for preventing data exfiltration or unauthorized external calls:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: restrict-database-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 10.0.0.0/8
        except:
        - 10.0.0.0/24
        - 10.0.1.0/24
    ports:
    - protocol: TCP
      port: 5432
```

This policy allows the database pod to send traffic only to specific IP ranges on port 5432, blocking any other outbound connections.

## Common Patterns

### 1. Allow External Traffic Only from Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-web
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: web
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 80
  policyTypes:
  - Ingress
```

This allows only pods from the `ingress-nginx` namespace to reach the web pods, blocking all other sources.

### 2. Allow Only Same-Namespace Communication

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-same-namespace
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          namespace: default
    ports:
    - protocol: TCP
      port: 9090
```

This restricts inbound traffic to pods within the same namespace only.

### 3. Deny Specific Sources

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-malicious-ip
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: sensitive
  policyTypes:
  - Ingress
  ingress: []
```

An empty `ingress` list explicitly denies all inbound traffic to the `sensitive` pod, effectively isolating it.

### 4. multi-tenant Isolation

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tenant-isolation
  namespace: default
spec:
  podSelector:
    matchLabels:
      tenant: team-a
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tenant: team-a
  policyTypes:
  - Ingress
```

Each team can only communicate with pods belonging to the same team, providing namespace-level multi-tenancy isolation.

## Verifying Network Policies

### Check which policies are active in a namespace

```bash
# List all NetworkPolicies in a namespace
kubectl get networkpolicies -n production
```

### Test connectivity between pods

```bash
# Attempt a connection from pod-A to pod-B
kubectl exec pod-A -- curl -s -o /dev/null -w "%{http_code}" http://pod-B:8080/health
# Expected: 000 (connection refused or timeout if policy blocks it)
```

### Describe a specific policy

```bash
kubectl describe networkpolicy allow-web-frontend -n default
```

## Best Practices

1. **Start with a default-deny policy** — Create a NetworkPolicy that selects all pods with empty ingress rules, then explicitly allow the traffic you need. This ensures only explicitly allowed communication is permitted.

2. **Deploy policies incrementally** — Apply policies to non-critical workloads first, validate that legitimate traffic flows, then expand to more sensitive services.

3. **Use label-based selectors** — Avoid IP-based rules when possible; label selectors are more portable across cluster IP changes.

4. **Combine with Pod Security Standards** — Network Policies work best when combined with `runAsNonRoot`, `readOnlyRootFilesystem`, and other security contexts to defend in depth.

5. **Document policy intent** — Add annotations or comments explaining why each rule exists. This helps during incident response when reviewing why certain traffic was blocked.

6. **Test with a dummy allow rule first** — Before removing all implicit allow, verify your allow rules work by applying a broad rule first, then narrowing it down.

7. **Monitor policy violations** — Some clusters ship audit policies or OPA Gatekeeper constraints that can alert you when a pod communicates outside its expected scope.

## Conclusion

Network Policies are a simple but powerful way to enforce container-level traffic control in Kubernetes. Start by adding a policy that allows only the traffic your workloads actually need, then gradually tighten rules until you have the desired security posture. Pair Network Policies with Security Contexts, PodSecurityPolicies (if available), and ClusterNetworkPolicies for defense-in-depth.

*Always test Network Policy changes on a staging cluster before applying them to production. A misconfigured policy can isolate critical workloads, causing unexpected downtime. Use `allowlists` (explicit allow) rather than `deny` lists wherever possible, and validate that health checks and service mesh mTLS still function with policies active.*

---
*This article draws on common Kubernetes networking patterns. Actual Network Policy behavior depends on your CNI plugin (Calico, Cilium, Romana, etc.) and cluster administrator settings. Consult your CNI documentation for distribution-specific limitations and features.*