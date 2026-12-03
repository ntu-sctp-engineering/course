---
type: Decision
title: "Split CI and CD"
description: "Continuous integration and continuous delivery are separate lessons, after a DevOps and DevSecOps introduction."
status: stable
tags: [cicd]
sources:
  - { id: pr-14, resource: https://github.com/ntu-sctp-engineering/course/pull/14 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

Cloud Engineering covered CI/CD in two lessons mixed with GitHub features.

# Decision

3.1 introduces DevOps and DevSecOps, 3.2 teaches CI with GitHub Actions, and 3.4 teaches CD to AWS through OIDC. GitHub Environments, rulesets and reusable workflows are folded into these lessons.

# Consequences

- See [No long-lived credentials](../course/no-long-lived-credentials.md).
