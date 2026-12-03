---
type: Decision
title: "AWS security services in Module 3"
description: "WAF, GuardDuty, Inspector, Config and Security Hub are taught in the DevSecOps module, not with core infrastructure."
status: stable
tags: [security, aws, modules]
sources:
  - { id: pr-11, resource: https://github.com/ntu-sctp-engineering/course/pull/11 }
  - { id: pr-14, resource: https://github.com/ntu-sctp-engineering/course/pull/14 }
generated: { by: "agent:claude-code", at: "2026-11-23" }
---

# Context

Cloud Engineering Module 2 taught AWS security services alongside infrastructure.

# Decision

AWS security services move to Module 3: Config with policy as code (3.10) and WAF, GuardDuty, Inspector and Security Hub in threat protection and detection (3.11).

# Consequences

- Module 2 covers IAM, security groups and secrets only.
