---
type: Decision
title: "Containers in Module 3"
description: "Docker is taught in Module 3 because image building and scanning in the pipeline need containers."
status: stable
tags: [containers, modules]
sources:
  - { id: pr-14, resource: https://github.com/ntu-sctp-engineering/course/pull/14 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

Docker first sat at the start of the orchestration module, but the DevSecOps module scans and signs images.

# Decision

Containerisation is taught in 3.5, before code and image scanning (3.7-3.8). Module 4 starts directly with Kubernetes.

# Consequences

- Module 4 assumes students can build and push images to ECR.
