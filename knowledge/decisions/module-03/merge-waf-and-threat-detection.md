---
type: Decision
title: "Merge WAF and threat detection"
description: "AWS WAF and threat detection services are one lesson (3.11)."
status: stable
tags: [security, aws]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

WAF and threat detection were separate lessons.

# Decision

3.11 Threat Protection and Detection covers AWS WAF and rate limiting, then GuardDuty, Inspector and Security Hub with findings routed through EventBridge.

# Consequences

- 3.17 builds on these findings for AI triage.
