---
type: Decision
title: "Outline format"
description: "Outlines are Markdown tables: an overview table, then a heading, summary and table per week."
status: stable
tags: [outline, format]
sources:
  - { id: pr-4, resource: https://github.com/ntu-sctp-engineering/course/pull/4 }
  - { id: pr-5, resource: https://github.com/ntu-sctp-engineering/course/pull/5 }
  - { id: pr-6, resource: https://github.com/ntu-sctp-engineering/course/pull/6 }
  - { id: pr-9, resource: https://github.com/ntu-sctp-engineering/course/pull/9 }
  - { id: pr-12, resource: https://github.com/ntu-sctp-engineering/course/pull/12 }
  - { id: pr-15, resource: https://github.com/ntu-sctp-engineering/course/pull/15 }
  - { id: pr-17, resource: https://github.com/ntu-sctp-engineering/course/pull/17 }
  - { id: pr-18, resource: https://github.com/ntu-sctp-engineering/course/pull/18 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The format was settled over several requests: tables rather than bullets (PR 4), the "Lesson" column name (PR 5), weeks numbered across the course (PR 6), a Summary column (PR 9), a section per week (PR 12) and an overview table (PRs 15, 17, 18).

# Decision

`outline/platform-engineering.md` opens with a `## Overview` table (`Module | Name | Weeks | Lessons | Coaching`, with a Total row; Weeks is a count, Lessons counts taught lessons only). Each module is a `## Module N - Name (X weeks)` heading with title-case names. Under it, each week has a `### Week N` heading (weeks numbered 1-22 across the course), a one or two sentence summary, and a `Unit | Lesson | Summary` table. The Summary is one short sentence on what the lesson teaches.

# Consequences

- Renaming a module means updating both its heading and the overview table.
- The Cloud Engineering outline keeps one `Week | Unit | Lesson | Summary` table per module, with weeks restarting per module.
