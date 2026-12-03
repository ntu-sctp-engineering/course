---
type: Decision
title: "Weekly coaching sessions"
description: "The third lesson of every week is a numbered coaching session for hands-on group work."
status: stable
tags: [structure, coaching]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The Cloud Engineering course interleaved unnumbered CO coaching sessions with lessons. Students need regular, structured time to practise team Git work and build their module assignment.

# Decision

The third lesson of every week is a coaching session. It has a unit number like any lesson (for example 1.3, 1.6) and a title that starts with `Coaching:`. Coaching is hands-on group work: teams collaborate through Git (branches, pull requests, reviews) and build the module assignment step by step. In Module 5, coaching carries the capstone; its last two sessions are 5.12 Capstone Project Review and Consultation and 5.15 Capstone Project Presentation, which keep their own titles.

# Consequences

- Former team-project lessons became module assignment coaching sessions.
- Each module's last coaching session is its assignment demonstration.
