---
type: Decision
title: "OpenTelemetry over X-Ray"
description: "Distributed tracing is taught with OpenTelemetry instead of the AWS X-Ray sidecar."
status: stable
tags: [observability, opentelemetry, tools]
sources:
  - { id: pr-13, resource: https://github.com/ntu-sctp-engineering/course/pull/13 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

Cloud Engineering traced containers with an X-Ray sidecar.

# Decision

Tracing uses OpenTelemetry instrumentation, which is vendor-neutral and works with Grafana Tempo and AWS backends.

# Consequences

- Students learn a standard that carries across clouds.
