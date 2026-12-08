---
type: Decision
title: "Add AI-assisted operations"
description: "A new lesson (5.13) applies AI to day-to-day operations."
status: deprecated
superseded_by: ../module-03/ai-operations-lesson.md
tags: [ai, aiops, observability]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The SRE module had no AI content, though AIOps for runtime operations depends on observability taught here.

# Decision

5.13 AI-Assisted Operations uses CloudWatch anomaly detection and an AI agent that reads metrics, logs and runbooks through MCP to summarise alerts and suggest fixes.

# Consequences

- Follows [AI suggests, humans approve](../course/ai-suggests-humans-approve.md).
