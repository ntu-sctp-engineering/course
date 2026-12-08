---
type: Decision
title: "Cost management lesson"
description: "Cloud cost management is its own lesson (2.17), with pricing basics kept in 2.1."
status: stable
tags: [cost, finops]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
---

# Context

[Cost in the architecture lesson](cost-in-architecture.md) squeezed cost into 2.1. Cloud Engineering had a cost lesson, and the sixth week of Module 2 has room to restore it.

# Decision

2.1 keeps pricing basics and cost-aware tagging. 2.17 Cloud Cost Management covers FinOps, Cost Explorer, budgets and anomaly alerts, rightsizing and savings plans, Infracost on pull requests and model token costs.

# Consequences

- Teams still present a cost and architecture review in the Module 2 assignment (2.18).
