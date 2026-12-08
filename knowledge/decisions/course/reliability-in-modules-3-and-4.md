---
type: Decision
title: "Reliability in Modules 3 and 4"
description: "SRE content is split: AWS monitoring and incidents in Module 3, Kubernetes observability and SLOs in Module 4, resilience and DR in Module 5."
status: stable
tags: [observability, reliability, modules]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
---

# Context

[Six-week core modules](six-week-modules.md) removed the SRE module. Its ten taught lessons had to fit into the extra weeks of Modules 3 and 4 and the two-week Module 5.

# Decision

- Module 3, week 13: 3.13 Observability and Cloud Monitoring (CloudWatch, CloudTrail) and 3.14 Incident Management and Postmortems, so the pipeline and application are monitored before AI operations.
- Module 3, week 14: AI-assisted operations merges into 3.17 AI Operations ([decision](../module-03/ai-operations-lesson.md)).
- Module 4, week 19: 4.13 Kubernetes Observability (Prometheus, Grafana, Loki, OpenTelemetry), and 4.14 Site Reliability Engineering (SLOs, error budgets, burn-rate alerting).
- Module 5: chaos, load testing and disaster recovery become 5.2 Resilience and Disaster Recovery, and 5.5 Production Readiness stays.

# Consequences

- Module names are unchanged; "AI Operations" in Module 3 already covers monitoring and incidents.
- Nothing from the SRE module is cut; four pairs of lessons are merged.
