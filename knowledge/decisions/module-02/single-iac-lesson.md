---
type: Decision
title: "One Infrastructure as Code lesson"
description: "Terraform basics, variables and state are one lesson; modules are taught through AI-assisted coding."
status: stable
tags: [iac, terraform]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The earlier plan spent three lessons on Terraform basics, variables and state, and modules.

# Decision

2.2 Infrastructure as Code covers the workflow, variables, outputs, state and remote backends. Terraform modules are taught in 2.5 AI-Assisted Infrastructure Coding, where an AI agent refactors code into modules.

# Consequences

- Terraform is practised in every later infrastructure lesson.
