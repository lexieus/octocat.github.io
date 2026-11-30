---
layout: post
title: "OPA Gatekeeper: Enforcing Policy as Code in Kubernetes"
date: 2026-11-30 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [kubernetes, opa, gatekeeper, policy-as-code, admission-controllers, devops, security]
description: "A practical guide to installing and using OPA Gatekeeper to enforce organizational policies and constraints in Kubernetes clusters via ConstraintTemplates and CRDs."
---

# OPA Gatekeeper: Enforcing Policy as Code in Kubernetes

When multiple teams share a Kubernetes cluster, resource quotas and limit ranges alone cannot enforce organizational policies — such as prohibiting privileged containers, requiring specific labels, or restricting CIDR ranges. OPA Gatekeeper extends the Kubernetes admission controller framework to validate and mutate resources against declarative policy definitions.

This article walks through installing Gatekeeper, writing policies with `ConstraintTemplate` and `Constraint`, and verifying enforcement in a live cluster.

## Why Gatekeeper?

- **Granular admission control**: Block or mutate resources at create/update time.
- **Reusable policy units**: `ConstraintTemplate`s define parameterized OPA rules; `Constraint`s bind them to namespaces.
- **Audit-friendly**: Every enforcement decision is logged by the API server, providing an audit trail.
- **No custom controller logic**: Policies are pure OPA/Rego, making them reviewable and version-controllable.

## Installing Gatekeeper

The easiest way to get started is via the official Helm chart:

```bash
helm repo add gatekeeper https://open-policy-agent.github.io/gatekeeper/charts
helm repo update gatekeeper
helm install gatekeeper gatekeeper/gatekeeper --namespace gatekeeper --create-namespace
```

Verify the installation:

```bash
kubectl get pods -n gatekeeper
```

## Writing Your First Policy

Gatekeeper policies consist of two custom resource definitions:

1. **`ConstraintTemplate`** — Rego code and parameter inputs.
2. **`Constraint`** — Binds the template to a namespace and enforces specific values.

### Example: Disallow Privileged Containers

This policy prevents any pod from running with `securityContext.privileged: true`.

**Step 1: Define the `ConstraintTemplate`**

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: templateSecurityContext
spec:
  crd:
    spec:
      names:
        kind: SecurityContextRule
      kind: ConstraintTemplate
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8sSecurityContext

        deny[reason] {
          input.review.object.kind == "Pod"
          some container in input.review.object.spec.containers
          container.privileged == true
        }
          reason := sprintf("Container %s is running with privileged security context", [container.name])
}
```

**Step 2: Create the `Constraint`**

```yaml
apiVersion: constraints.gatekeeper.sh/v1
kind: SecurityContextRule
metadata:
  name: privileged-containers-must-not-exist
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
  parameter:
    __comment: "Enforce no privileged containers"
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
```

Apply both manifests:

```bash
kubectl apply -f constrainttemplate.yaml
kubectl apply - constraint.yaml
```

Now any podspec with `securityContext.privileged: true` will be rejected by the API server.

## Common Policy Patterns

### 1. Require a Label on All Workloads

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: templateRequireLabel
spec:
  crd:
    names:
      kind: RequireLabelRule
    kind: ConstraintTemplate
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8sRequireLabel

        deny[reason] {
          input.review.object.metadata.labels[input.parameters.name] == null
          reason := sprintf("Label %s is required on %s/%s", [input.parameters.name, input.review.object.metadata.namespace, input.review.object.metadata.name])
        }
```

### 2. Restrict Allowed Container Images

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: templateAllowedImages
spec:
  crd:
    names:
      kind: AllowedImagesRule
    kind: ConstraintTemplate
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8sAllowedImages

        deny[reason] {
          image := input.review.object.spec.containers[_].image
          not startswith(image, input.parameters.allowedPrefix)
          reason := sprintf("Image %s does not match allowed prefix %s", [image, input.parameters.allowedPrefix])
        }
```

Apply the resulting Constraint with `allowedPrefix: "gcr.io/my-org/"` to only allow images from your internal registry.

## Debugging and Auditing

Gatekeeper emits audit annotations on admitted resources. To see why a resource was rejected:

```bash
kubectl get pod my-pod -o yaml
```

Look for the `gatekeeper.sh/auditAnnotations` field, which includes the Rego explanation and rule evaluation details.

You can also dry-run any resource against the admission webhook:

```bash
kubectl create dry-run -o yaml --dry-server=https://<gatekeeper-service> ...
```

## Best Practices

1. **Start with a `dry-run` or audit-only mode** — Gatekeeper can be configured to log violations without blocking, allowing you to validate policies before enforcing them.
2. **One ConstraintTemplate per logical concern** — Keeps Rego modules focused and easier to review.
3. **Use descriptive parameter names** — Makes Constraints readable and maintainable.
4. **Test policies in a staging namespace first** — Ensure they fire as expected before applying to production.
5. **Keep policies under version control** — Treat Gatekeeper manifests like any other infrastructure code: review, CI testing, and gradual rollout.

## Conclusion

OPA Gatekeeper provides a standardized, declarative way to embed organizational policies into the Kubernetes admission layer. By writing Rego policies as `ConstraintTemplate`s and binding them with `Constraint`s, you can prevent misconfigurations, enforce security standards, and maintain governance across clusters — all without deploying custom controllers.

Start with a single policy that addresses your most common compliance gap (e.g., disallowing privileged containers or requiring resource requests), then iterate toward a full policy suite that matches your SLOs and security requirements.

*Always test new Gatekeeper policies in a non-critical namespace or with the `--dry-run` flag before enforcing them cluster-wide. Misconfigured Rego rules can block legitimate workloads and cause unexpected outages.*