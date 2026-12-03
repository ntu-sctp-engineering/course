---
type: Decision
title: "Merge VPC and compute"
description: "VPC networking and EC2 compute are one lesson (1.5)."
status: stable
tags: [aws, networking, compute]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Module 1 had separate lessons for VPC and EC2.

# Decision

1.5 Cloud Networking and Compute designs a VPC and launches EC2 instances into it.

# Consequences

- The Module 1 assignment deploys a web server into the team's own VPC.
