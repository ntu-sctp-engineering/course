---
type: Decision
title: "Trim Cloud Engineering foundations"
description: "Windows servers, the OSI model in depth, RAID and cloud migration are cut; HA, load balancing and databases move to Module 2."
status: stable
tags: [cuts]
sources:
  - { id: pr-9, resource: https://github.com/ntu-sctp-engineering/course/pull/9 }
generated: { by: "agent:claude-code", at: "2026-11-23" }
---

# Context

Cloud Engineering Module 1 covered six weeks of on-premise and general IT topics.

# Decision

Cut: Windows servers (Linux only), the OSI model in depth, RAID, and Cloud Migration. Moved to Module 2: high availability and DR, load balancing, and databases. Server administration lessons merged into Linux essentials. IAM basics are taught here (1.4) so Module 2 practises IAM as code rather than reintroducing it.

# Consequences

- Module 1 is two weeks instead of six.
