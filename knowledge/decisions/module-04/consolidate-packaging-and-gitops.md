---
type: Decision
title: "Consolidate packaging and GitOps"
description: "Helm and Kustomize share one lesson, and Argo CD is one lesson."
status: stable
tags: [kubernetes, helm, gitops]
sources:
  - { id: pr-13, resource: https://github.com/ntu-sctp-engineering/course/pull/13 }
generated: { by: "agent:claude-code", at: "2026-11-30" }
---

# Context

Cloud Engineering spent two lessons on Helm and two on Argo CD.

# Decision

4.8 Application Packaging covers Helm and Kustomize; 4.10 GitOps covers Argo CD. Persistent volume coaching folded into 4.7.

# Consequences

- GitOps is Kubernetes delivery; general CI/CD stays in Module 3.
