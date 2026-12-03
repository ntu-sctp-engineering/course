---
type: Decision
title: "Cut enterprise and legacy services"
description: "Elastic Beanstalk, CodeDeploy, CloudFormation, advanced networking and self-hosted databases are cut."
status: stable
tags: [cuts]
sources:
  - { id: pr-11, resource: https://github.com/ntu-sctp-engineering/course/pull/11 }
generated: { by: "agent:claude-code", at: "2026-11-23" }
---

# Context

Cloud Engineering Module 2 covered deployment services and enterprise networking that the new course does not need.

# Decision

Cut: Deployment as a Service (Elastic Beanstalk, CodeDeploy, CloudFormation); Networking 2 (VPC peering, Transit Gateway, VPN, Direct Connect) and Global Accelerator as enterprise-scale topics; self-hosted MariaDB and MongoDB activities in favour of RDS and DynamoDB.

# Consequences

- Deployment is taught through CI/CD in Module 3 and Kubernetes in Module 4.
