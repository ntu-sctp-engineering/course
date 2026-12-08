---
type: Decision
title: "Merge SRE and SLO alerting"
description: "SRE principles, SLOs and burn-rate alerting are one lesson (4.14)."
status: stable
tags: [reliability, slo]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
---

# Context

Introduction to Site Reliability Engineering and SLO-Based Alerting were separate lessons in the SRE module.

# Decision

4.14 Site Reliability Engineering covers SRE principles, toil, SLIs, SLOs, SLAs and error budgets, then burn-rate alerts routed through Alertmanager.

# Consequences

- The Module 4 golden-path template ships services with dashboards and SLOs built in (4.18).
