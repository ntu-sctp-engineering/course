---
type: Decision
title: "Terraform for Infrastructure as Code"
description: "Terraform is the only Infrastructure as Code tool taught, introduced early so later infrastructure is built as code."
status: stable
tags: [iac, terraform, tools]
sources:
  - { id: pr-11, resource: https://github.com/ntu-sctp-engineering/course/pull/11 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-11-23" }
---

# Context

Cloud Engineering taught CloudFormation alongside console work. Teaching two IaC tools costs time, and Terraform works across clouds.

# Decision

Terraform is the course's IaC tool. It is introduced in 2.2, and every later lesson that builds AWS infrastructure does so in Terraform. CloudFormation is not taught. The lesson title stays tool-neutral ([decision](tool-neutral-lesson-titles.md)), so OpenTofu could replace Terraform.

# Consequences

- Module 1 uses the console; from Module 2 on, infrastructure is reviewed as code in pull requests.
