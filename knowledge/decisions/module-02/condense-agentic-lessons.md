---
type: Decision
title: "Condense the agentic lessons"
description: "LLMs and prompting are one lesson, agents include light RAG and workflow patterns, and guardrails include light evals."
status: deprecated
superseded_by: split-retrieval-from-agents.md
tags: [ai, agents]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The old Agentic Workflows module had twelve lessons; Module 2 has room for five.

# Decision

2.4 covers LLMs and prompting together; 2.5 covers AI-assisted coding with agent instructions and skills; 2.11 covers MCP; 2.13 builds agents with light RAG and workflow patterns; 2.14 covers guardrails with light evaluation.

# Consequences

- RAG and evals are introduced, not taught in depth.
