---
layout: post
title: "Kubernetes Security Best Practices for Production Clusters"
date: 2026-12-31 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, security, devops, container, cluster-hardening]
description: "A practical guide to securing production Kubernetes clusters with defense-in-depth strategies for control plane hardening, RBAC, NetworkPolicies, Pod Security Admission, supply chain security, and secrets management."
---
Kubernetes Security Best Practices for Production Clusters

# Kubernetes Security Best Practices for Production Clusters

A production Kubernetes cluster is a complex distributed system that requires defense-in-depth across the control plane, node layer, and workload runtime. This article outlines practical, battle-tested security patterns that DevOps and platform engineering teams can apply immediately.

## 1. Control Plane Hardening

The control plane is the brain of your cluster — securing it is the highest priority.

### API Server Settings

```bash
# Recommended API server flags (via kube-apiserver)
--authorization-mode=RBAC --authorization-webhook-config-file=...
--admission-control=NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,NodeRestriction,ResourceQuota
--secure-port=6443 --bind-address=127.0.0.1
--tls-cert-file=/etc/kubernetes/pki/apiserver.crt --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
--client-ca-file=/etc/kubernetes/pki/ca.crt
--requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt
```

**Key controls:**
- Bind API server to localhost only; use a reverse proxy (nginx, haproxy) for external access
- Enable `NodeRestriction` admission plugin so nodes can only manage their own objects
- Require client certificates for all API access (no bearer tokens alone)
- Audit log everything: `--audit-log-maxage=30 --audit-log-maxbackup=3 --audit-log-maxsize=100`

### etcd Encryption and Hardening

```bash
# etcd encryption at rest
encryption-provider-config.yaml:
  providers:
    aes256-gcm:
      key: <base64-encoded-32-bytes>
  default: aes256-gcm

# Start etcd with encryption
--enable-server-truerevision --experimental-encryption-provider-config=/etc/etcd/encryption-provider-config.yaml
--peer-client-cert-auth=true --peer-trusted-ca-file=/etc/etcd/peer-ca.crt
--peer-cert-file=/etc/etcd/peer.crt --peer-key-file=/etc/etcd/peer.key
```

- Enable encryption at rest so sensitive data (secrets, IP addresses) is not stored in plaintext
- Use `etcdctl` over TLS for all maintenance operations
- Backup etcd regularly and verify backup integrity