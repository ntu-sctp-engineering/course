---
type: Decision
title: "Drop ECS for EKS"
description: "The course teaches Kubernetes on EKS and does not teach ECS."
status: stable
tags: [containers, kubernetes, aws]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

The earlier plan taught ECS before Kubernetes. With a shorter course, two container orchestrators was one too many.

# Decision

ECS is dropped. Kubernetes goes straight from a local cluster (4.1-4.2) to Amazon EKS (4.4).

# Consequences

- Containers are built and pushed to ECR in Module 3, then run on Kubernetes in Module 4.
