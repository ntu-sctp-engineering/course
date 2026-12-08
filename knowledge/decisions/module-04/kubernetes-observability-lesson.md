---
type: Decision
title: "Kubernetes observability lesson"
description: "Prometheus and Grafana metrics, Loki logs and OpenTelemetry traces are one lesson (4.13)."
status: stable
tags: [observability, kubernetes, opentelemetry]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
---

# Context

The SRE module taught metrics and dashboards, and logging and tracing, as two lessons. Module 4 has one extra week for observability and SLOs.

# Decision

4.13 Kubernetes Observability installs Prometheus and Grafana with Helm, writes PromQL and dashboards, collects logs with Loki and traces with OpenTelemetry and Tempo. Observability concepts are already taught in 3.13.

# Consequences

- Uses OpenTelemetry rather than X-Ray ([decision](opentelemetry-over-x-ray.md)).
