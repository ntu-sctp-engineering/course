---
type: Decision
title: "Add Kubernetes workloads and troubleshooting"
description: "A lesson on workload types and debugging follows Kubernetes fundamentals (4.2)."
status: stable
tags: [kubernetes]
sources:
  - { id: pr-14, resource: https://github.com/ntu-sctp-engineering/course/pull/14 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

Moving Docker to Module 3 freed a slot at the start of the orchestration module.

# Decision

4.2 Kubernetes Workloads and Troubleshooting covers Jobs, CronJobs, DaemonSets, StatefulSets, probes, rolling updates and debugging with kubectl.

# Consequences

- Students can debug their own deployments before moving to EKS.
