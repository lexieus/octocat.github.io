---
layout: post
title: "Terraform Workspaces and Directory Structures for Multi-Environment Infrastructure"
date: 2026-12-28 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [terraform, infrastructure-as-code, ci-cd, multi-environment, workspaces]
description: "A practical guide to organizing Terraform configurations across development, staging, and production environments using workspaces and directory structures."
---

# Terraform Workspaces and Directory Structures for Multi-Environment Infrastructure

Terraform is the de facto tool for infrastructure as code, but as teams grow and environments multiply, a single `main.tf` file quickly becomes unmanageable. The difference between a smooth multi-environment workflow and a state-merge crisis is how you organize your configuration. This article outlines practical patterns for Terraform workspaces and directory structures that scale from a small team to an enterprise fleet.

## 1. Choose Your Terraform Mode: Workspaces vs Directories

Terraform offers two built-in mechanisms for separating state across environments: **workspaces** and **directory-based configurations**. They serve different purposes and are not interchangeable.

| Feature | Workspaces | Directory-based |
|---|---|---|
| State isolation | Same config, different state | Different config, different state |
| Operation | `terraform workspace select` | `init` in each directory |
| CI/CD friendliness | Limited — state drift risk | High — explicit config per env |
| Recommended use | Temporary environments, testing | Production, long-lived environments |

**Workspaces** are useful for short-lived environments (feature branches, pull request environments) where you need quick state isolation without duplicating code. However, they share the same configuration, which can lead to subtle differences being missed.

**Directory-based configurations** (sometimes called "environments") give each environment its own Terraform working directory with its own `backend`, `variables`, and `terraform.lock.hcl`. This is the pattern recommended for production workloads.

> **Rule of thumb:** Use directory-based environments for production. Use workspaces sparingly for temporary isolation.

## 2. Standard Directory Layout

A proven layout that scales across environments follows this structure:

```
infra/
  base/
    main.tf      # shared resources (VPC, subnets, IAM)
    outputs.tf   # shared outputs
  dev/
    main.tf      # dev-specific resources
    variables.tf
    terraform.tf
  staging/
    main.tf
    variables.tf
    terraform.tf
  prod/
    main.tf
    variables.tf
    terraform.tf
  modules/
    vpc/
      main.tf
      variables.tf
    subnet/
      main.tf
      variables.tf
```

### Why this layout works

- **`base/`** contains resources that are shared or nearly shared across environments (networking, base IAM).
- **`dev/`, `staging/`, `prod/`** each have their own configuration that builds on top of `base/` via module references.
- **`modules/`** encapsulate reusable pieces so that the same VPC module can be called from any environment with different inputs.

## 3. Backend Configuration per Environment

Each environment directory should have its own `terraform.tf` that configures the remote backend. This is critical — without a remote backend, workspaces and environments share the same local state file, which causes collisions.

### Example: `dev/terraform.tf`

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "terraform/dev/state"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "my-terraform-locks"
  }
}
```

### Example: `prod/terraform.tf`

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "terraform/prod/state"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "my-terraform-locks"
  }
}
```

> **Important:** The `key` path must be unique per environment. The `dynamodb_table` is required for state locking in production. Never use the local backend (`backend "local"`) in shared or CI-driven workflows.

## 4. Environment-Specific Variables

Avoid passing `-var` or `-var-file` on every command. Instead, define defaults in `variables.tf` and override via `terraform.tfvars` or environment-specific files.

### `dev/variables.tf`

```hcl
variable "instance_type" {
  description = "EC2 instance type for dev environment"
  type        = string
  default     = "t3.micro"
}

variable "enable_logging" {
  description = "Enable detailed logging"
  type        = bool
  default     = true
}
```

### `prod/variables.tf`

```hcl
variable "instance_type" {
  description = "EC2 instance type for prod environment"
  type        = string
  default     = "t3.large"
}

variable "enable_logging" {
  description = "Enable detailed logging"
  type        = bool
  default     = true
}
```

### Using `terraform.tfvars` files

Create a `terraform.tfvars` file in each environment directory:

```hcl
# dev/terraform.tfvars
instance_type = "t3.micro"
enable_logging = true

# prod/terraform.tfvars
instance_type = "t3.large"
enable_logging = true
```

Apply with:

```bash
cd dev
terraform init
terraform apply
```

or

```bash
cd prod
terraform init
terraform apply
```

Terraform automatically picks up `terraform.tfvars` in the working directory.

## 5. Workspace Flow for Feature Branches

When you need environment isolation for a feature branch or temporary testing, combine workspaces with a dedicated workspace:

```bash
# Create a workspace for this feature
terraform workspace create feature-xyz

# Switch to it
terraform workspace select feature-xyz

# The state now isolates from main/Dev
terraform plan -out=plan.out

# When done, destroy and remove the workspace
terraform destroy
terraform workspace delete feature-xyz
```

**Caution:** In CI/CD, avoid relying on Terraform workspaces for per-PR isolation. Instead, use directory-based environments with a unique key path (e.g., `terraform/pr-123/state`) and ephemeral infrastructure. This avoids state-share bugs and makes cleanup deterministic.

## 6. Common Pitfalls and How to Avoid Them

| Pitfall | Result | Fix |
|---|---|---|
| Shared backend key across environments | State corruption, accidental overwrites | Unique `key` per environment in `terraform.tf` |
| Forgetting `terraform init` after adding modules | `Module not found` errors | Run `terraform init` after any config change |
| Using `default` in variables without documenting intent | Confusion when overriding | Add descriptive `description` to every `variable` block |
| `terraform apply` without `-auto-approve` in CI | Blocked pipelines | Use `-auto-approve` with a CI guard or OIDC-verified approval |
| Drift between `terraform.tfvars` and actual resources | Unexpected costs, security gaps | Run `terraform plan` in CI on every PR; treat plan reviews as gate checks |

## 7. Example: Complete `prod` Configuration

Here is a minimal but complete `prod` directory that you can adapt:

### `prod/main.tf`

```hcl
module "vpc" {
  source = "../modules/vpc"

  cidr_block = "10.0.0.0/16"
  azs        = ["us-east-1a", "us-east-1b"]
  tags = {
    Name = "prod-vpc"
  }
}

module "ec2" {
  source = "../modules/ec2"

  instance_type = var.instance_type
  key_name      = var.ssh_key_name
  vpc_id        = module.vpc.vpc_id
  subnet_ids    = module.vpc.private_subnet_ids
}
```

### `prod/variables.tf`

```hcl
variable "instance_type" {
  description = "EC2 instance type for production"
  type        = string
  default     = "t3.large"
}

variable "ssh_key_name" {
  description = "SSH key name for instance access"
  type        = string
}
```

### `prod/terraform.tf`

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "terraform/prod/state"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "my-terraform-locks"
  }
}
```

### `prod/terraform.tfvars`

```hcl
instance_type = "t3.large"
ssh_key_name = "prod-admin-key"
```

Run:

```bash
cd prod
terraform init       # provisions the S3 backend
terraform plan       # reviews changes
terraform apply      # creates the infrastructure
```

## 8. CI/CD Integration

In a GitHub Actions or GitLab CI pipeline, Terraform operations are typically gated behind pull requests and triggered on merge to environment branches.

### GitHub Actions example (plan on PR, apply on merge)

```yaml
name: Terraform

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  terraform_init:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - hashicorp/setup-terraform@v2
        with:
          terraform_version: 1.9.0
      - run: terraform init -backend=true

  terraform_plan:
    needs: terraform_init
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - hashicorp/setup-terraform@v2
      - run: terraform plan -out=tfplan

  terraform_apply:
    needs: terraform_plan
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - hashicorp/setup-terraform@v2
      - run: terraform apply -auto-approve
```

> **Security note:** Never store Terraform state secrets or cloud credentials in plain `terraform.tfvars`. Use cloud IAM roles, OpenID Connect (OIDC) federation, or a dedicated secrets manager to provide credentials at runtime.

## Conclusion

A well-organized Terraform configuration is the foundation of reliable infrastructure as code. By separating environments into directories with dedicated backends, documenting variables, and using modules for shared resources, you reduce state collisions, make drift detection easier, and create a clear path for CI/CD integration. Start with the layout shown here, adapt it to your team's needs, and iterate as your infrastructure grows.

*Always test Terraform changes in a non-production workspace or environment before applying to production. Infrastructure changes can have wide-ranging effects — review plans carefully, especially when modifying shared resources in the `base/` directory. Consult your organization's runbooks and change management processes for production deployments.*

*This article reflects common Terraform patterns and production experience. Actual directory layouts, backend configurations, and workflows vary by organization, cloud provider, and team structure. Consult your team's Terraform governance guidelines and hashicorp's official documentation for distribution-specific guidance.*