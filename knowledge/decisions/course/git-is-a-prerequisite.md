---
type: Decision
title: "Git is a prerequisite"
description: "Students arrive knowing Git basics; the course practises team Git workflows in coaching rather than teaching Git."
status: stable
tags: [prerequisites, git]
sources:
  - { id: pr-11, resource: https://github.com/ntu-sctp-engineering/course/pull/11 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-11-23" }
---

# Context

Cloud Engineering spent coaching sessions teaching Git.

# Decision

Git basics are a course prerequisite. Coaching sessions practise team Git work (branches, pull requests, code review, merge conflicts) from 1.3 onward, and no lesson teaches Git from scratch.

# Consequences

- The admissions assessment must check Git basics.
