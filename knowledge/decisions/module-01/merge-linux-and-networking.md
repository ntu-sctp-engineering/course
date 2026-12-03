---
type: Decision
title: "Merge Linux and Networking Essentials"
description: "Linux and networking essentials are one lesson (1.2)."
status: stable
tags: [linux, networking]
sources:
  - { id: pr-9, resource: https://github.com/ntu-sctp-engineering/course/pull/9 }
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---

# Context

Module 1 shrank to two weeks with two taught lessons each.

# Decision

1.2 Linux and Networking Essentials covers the Linux command line (file system, permissions, processes, systemctl) and IP addressing, CIDR, ports, DNS, HTTP, TLS and SSH.

# Consequences

- Deeper networking is learned through VPC design in 1.5.
