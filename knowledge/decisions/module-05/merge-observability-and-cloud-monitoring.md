---
type: Decision
title: "Merge observability and cloud monitoring"
description: "Observability fundamentals and CloudWatch/CloudTrail are one lesson (5.2)."
status: stable
tags: [observability, aws]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Observability Fundamentals and CloudWatch/CloudTrail were separate lessons.

# Decision

5.2 Observability and Cloud Monitoring covers metrics, logs, traces, golden signals, RED and USE, then CloudWatch alarms and dashboards in Terraform and CloudTrail.

# Consequences

- See [Monitoring in Module 5](../course/monitoring-in-module-5.md).
