---
type: Decision
title: "Agentic AI in Module 2"
description: "Generative AI, AI-assisted coding, MCP and agents are taught in Module 2 alongside infrastructure, not as a module of their own."
status: stable
tags: [ai, agents, modules]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The seven-module plan had a separate Module 3 Agentic Workflows. Teaching AI apart from infrastructure delayed its use and lengthened the course.

# Decision

The old Agentic Workflows module is folded into Module 2, Building Cloud Infrastructure with AI: generative AI for engineers (2.4), AI-assisted infrastructure coding (2.5), MCP (2.11), building agents (2.13), retrieval-augmented generation (2.14) and guardrails and evaluation (2.16).

# Consequences

- Students use AI coding agents on their Terraform from week 4.
- Later modules build on these skills: AI in the pipeline (3.16) and AI operations (3.17).
