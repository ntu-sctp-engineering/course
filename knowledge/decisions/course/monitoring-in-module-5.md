---
type: Decision
title: "Monitoring in Module 5"
description: "CloudWatch and CloudTrail are taught with observability in the SRE module."
status: deprecated
superseded_by: reliability-in-modules-3-and-4.md
tags: [observability, aws, modules]
sources:
  - { id: pr-11, resource: https://github.com/ntu-sctp-engineering/course/pull/11 }
  - { id: pr-13, resource: https://github.com/ntu-sctp-engineering/course/pull/13 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-11-23" }
---

# Context

Cloud Engineering Module 2 taught CloudWatch and CloudTrail monitoring with core infrastructure.

# Decision

CloudWatch and CloudTrail are taught in 5.2 Observability and Cloud Monitoring. Only cost monitoring stays in Module 2 (2.1).

# Consequences

- Module 5 owns all monitoring, alerting and incident content.
