---
type: Decision
title: "No long-lived credentials"
description: "Pipelines and workloads get AWS access through short-lived roles, never stored access keys."
status: stable
tags: [security, iam]
sources:
  - { id: pr-14, resource: https://github.com/ntu-sctp-engineering/course/pull/14 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

Access keys stored in CI or pods are a common source of leaks.

# Decision

GitHub Actions deploys to AWS through OIDC roles (3.4), pods use EKS Pod Identity (4.4), and secrets live in Secrets Manager or Parameter Store (2.8) and reach Kubernetes through External Secrets Operator (4.7).

# Consequences

- Lessons and labs never ask students to create IAM access keys for automation.
