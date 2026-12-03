---
type: Decision
title: "Tool-neutral lesson titles"
description: "Lesson titles never name a vendor or tool; tool names belong in the lesson summary."
status: stable
tags: [naming, outline]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Tools change faster than the concepts they teach. A title such as "Infrastructure as Code with Terraform" would have to change if the course moved to OpenTofu.

# Decision

Lesson titles are vendor- and tool-neutral ("Infrastructure as Code", not "Infrastructure as Code with Terraform"). Tool and service names appear only in the Summary column.

# Consequences

- Swapping a tool changes a summary, not the course structure.
- Lesson planners take the tool choice from the summary.
