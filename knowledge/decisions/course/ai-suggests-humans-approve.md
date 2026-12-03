---
type: Decision
title: "AI suggests, humans approve"
description: "Every AI agent the course builds suggests or acts on low-risk tasks only, with a human approving changes."
status: stable
tags: [ai, safety]
sources:
  - { id: pr-13, resource: https://github.com/ntu-sctp-engineering/course/pull/13 }
  - { id: pr-14, resource: https://github.com/ntu-sctp-engineering/course/pull/14 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

Agents appear in Modules 2, 3 and 5, reviewing pull requests, triaging findings and summarising alerts.

# Decision

Lessons that put AI into the delivery pipeline or operations keep a human approval step: AI reviews and suggests, and only low-risk remediation runs automatically. Guardrails (least-privilege tools, Bedrock Guardrails, human approval) are taught in 2.14 before agents are used in pipelines.

# Consequences

- Applies to 2.14, 3.13, 3.14 and 5.13.
