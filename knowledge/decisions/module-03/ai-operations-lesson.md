---
type: Decision
title: "One AI Operations lesson"
description: "AIOps for alarms, security findings and pipeline failures is one lesson (3.17), after monitoring is taught in 3.13."
status: stable
tags: [ai, aiops, observability]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
---

# Context

AIOps was split between 3.14 (security findings and pipelines) and 5.13 (metrics and alerts), because monitoring was only taught in Module 5. Monitoring now comes first in Module 3 (3.13).

# Decision

3.17 AI Operations covers AIOps concepts, CloudWatch anomaly detection, and a Bedrock responder that triages alarms, Security Hub findings and failed pipeline runs, reads logs and runbooks through MCP, and remediates low-risk issues through EventBridge and Lambda.

# Consequences

- Follows [AI suggests, humans approve](../course/ai-suggests-humans-approve.md).
- The Module 3 assignment includes monitoring with AI-assisted alert triage.
