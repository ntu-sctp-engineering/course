---
type: Decision
title: "AIOps for security findings and pipelines"
description: "Module 3's AIOps lesson triages security findings and failed pipeline runs; metrics-based AIOps is in Module 5."
status: deprecated
superseded_by: ai-operations-lesson.md
tags: [ai, aiops]
sources:
  - { id: pr-14, resource: https://github.com/ntu-sctp-engineering/course/pull/14 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

AIOps could target security, delivery or runtime operations. Runtime metrics and incidents are only taught in Module 5.

# Decision

3.14 Introduction to AI Operations triages Security Hub findings and failed pipeline runs with Bedrock and remediates low-risk issues through EventBridge and Lambda. Anomaly detection on metrics and an observability agent are in 5.13.

# Consequences

- Follows [AI suggests, humans approve](../course/ai-suggests-humans-approve.md).
