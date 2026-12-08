---
type: Decision
title: "Five modules over 22 weeks"
description: "The course runs five modules over 22 weeks, with two taught lessons and one coaching session each week."
status: deprecated
superseded_by: six-week-modules.md
tags: [structure, modules]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
  - { id: pr-17, resource: https://github.com/ntu-sctp-engineering/course/pull/17 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The first plan had seven modules over 24 weeks, with agentic workflows as a module of its own and a separate two-week capstone module. That left topics spread thin and the capstone cut off from the reliability work it depends on.

# Decision

The course has five modules over 22 weeks:

| Module | Name | Weeks |
| ------ | ---- | ----- |
| 1 | Cloud Computing Foundations | 1-2 |
| 2 | Building Cloud Infrastructure with AI | 3-7 |
| 3 | DevSecOps, CI/CD and AI Operations | 8-12 |
| 4 | Container Orchestration and Platform Engineering | 13-17 |
| 5 | Site Reliability Engineering and Capstone | 18-22 |

Each week has two taught lessons and one [coaching session](weekly-coaching-sessions.md), so the course has 44 taught lessons and 22 coaching sessions. Units are numbered within each module (1.1-1.6, 2.1-2.15 and so on).

# Consequences

- Agentic workflows are taught inside Module 2 ([decision](agentic-ai-in-module-2.md)).
- The capstone runs through Module 5's coaching sessions rather than a module of its own.
- The outline's overview table counts must change whenever a module's weeks change.
