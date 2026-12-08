---
type: Decision
title: "Merge logging and tracing"
description: "Loki logging and OpenTelemetry tracing are one lesson (5.5)."
status: deprecated
superseded_by: ../module-04/kubernetes-observability-lesson.md
tags: [observability, opentelemetry]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Logging with Loki and tracing with OpenTelemetry were separate lessons.

# Decision

5.5 Logging and Distributed Tracing covers Grafana Loki and OpenTelemetry with Grafana Tempo.

# Consequences

- Uses OpenTelemetry rather than X-Ray ([decision](opentelemetry-over-x-ray.md)).
