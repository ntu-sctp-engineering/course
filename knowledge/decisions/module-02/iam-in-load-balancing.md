---
type: Decision
title: "IAM as code in load balancing"
description: "IAM as code is folded into the load balancing and auto scaling lesson."
status: stable
tags: [iam, terraform]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

IAM as Code was a lesson of its own, repeating IAM basics from 1.4.

# Decision

2.7 Load Balancing and Auto Scaling builds least-privilege IAM roles and instance profiles in Terraform alongside the web tier.

# Consequences

- IAM is practised in context rather than retaught.
