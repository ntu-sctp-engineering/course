---
type: Decision
title: "Merge storage, databases and secrets"
description: "Storage, managed databases and secrets are one lesson (2.8)."
status: stable
tags: [storage, databases, secrets]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Storage, Managed Databases, and Secrets and Configuration were three lessons.

# Decision

2.8 Storage and Databases covers S3, EBS, EFS, CloudFront, RDS, DynamoDB, Secrets Manager and Parameter Store.

# Consequences

- Self-hosted databases are not taught; managed services only.
