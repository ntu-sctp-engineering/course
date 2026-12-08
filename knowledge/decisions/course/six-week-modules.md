---
type: Decision
title: "Six-week core modules"
description: "Modules 2-4 run six weeks each and Module 5 is a two-week Solutions Architecture and Capstone Project module, over 22 weeks."
status: stable
tags: [structure, modules]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
verified: { by: "human:jsstrn", at: "2026-12-08" }
---

# Context

The [five-module plan](five-module-structure.md) gave Modules 2-5 five weeks each, with Site Reliability Engineering and the capstone sharing Module 5. Jesstern asked for more time in the core modules and a short closing module on solutions architecture.

# Decision

The course still runs 22 weeks:

| Module | Name | Weeks |
| ------ | ---- | ----- |
| 1 | Cloud Computing Foundations | 1-2 |
| 2 | Building Cloud Infrastructure with AI | 3-8 |
| 3 | DevSecOps, CI/CD and AI Operations | 9-14 |
| 4 | Container Orchestration and Platform Engineering | 15-20 |
| 5 | Solutions Architecture and Capstone Project | 21-22 |

Each week keeps two taught lessons and one [coaching session](weekly-coaching-sessions.md): 44 taught lessons and 22 coaching sessions. Units are numbered within each module (1.1-1.6, 2.1-2.18, 3.1-3.18, 4.1-4.18, 5.1-5.6).

# Consequences

- The SRE module is gone; its lessons move into Modules 3, 4 and 5 ([decision](reliability-in-modules-3-and-4.md)).
- The capstone has two coaching sessions in Module 5 ([decision](../module-05/capstone-review-and-presentation.md)).
- Records dated before 2026-12-08 that were not updated use the five-module unit numbers.
