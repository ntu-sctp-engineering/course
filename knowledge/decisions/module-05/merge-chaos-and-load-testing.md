---
type: Decision
title: "Merge chaos and load testing"
description: "Chaos engineering and load testing are one lesson (5.10)."
status: deprecated
superseded_by: merge-resilience-testing-and-dr.md
tags: [reliability, testing]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Chaos Engineering and Load Testing were separate lessons.

# Decision

5.10 Resilience Testing covers chaos experiments with AWS Fault Injection Service and load testing with k6.

# Consequences

- Teams run a game day against their own services in 5.12.
