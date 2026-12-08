---
type: Decision
title: "Merge resilience testing and disaster recovery"
description: "Chaos experiments, load testing and disaster recovery are one lesson (5.2)."
status: stable
tags: [reliability, testing, dr]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
---

# Context

Resilience testing and backup and disaster recovery were separate lessons in the SRE module.

# Decision

5.2 Resilience and Disaster Recovery compares DR strategies against RTO, RPO and cost, backs up with Velero and AWS Backup, and tests with AWS Fault Injection Service and k6.

# Consequences

- Teams run a game day against their own services in 5.3.
