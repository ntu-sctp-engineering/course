---
type: Decision
title: "Merge observability and cloud monitoring"
description: "Observability fundamentals and CloudWatch/CloudTrail are one lesson (3.13)."
status: stable
tags: [observability, aws]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Observability Fundamentals and CloudWatch/CloudTrail were separate lessons.

# Decision

3.13 Observability and Cloud Monitoring covers metrics, logs, traces, golden signals, RED and USE, then CloudWatch alarms, dashboards and Logs Insights in Terraform and CloudTrail.

# Consequences

- See [Reliability in Modules 3 and 4](../course/reliability-in-modules-3-and-4.md).
