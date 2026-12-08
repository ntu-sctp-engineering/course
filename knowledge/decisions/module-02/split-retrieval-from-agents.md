---
type: Decision
title: "Split retrieval from agents"
description: "Retrieval-augmented generation is its own lesson (2.14), after building agents (2.13)."
status: stable
tags: [ai, agents, rag]
sources:
  - { id: pr-23, resource: https://github.com/ntu-sctp-engineering/course/pull/23 }
generated: { by: "agent:claude-code", at: "2026-12-08" }
---

# Context

[Condense the agentic lessons](condense-agentic-lessons.md) folded light RAG into the agents lesson to fit five weeks. Module 2 now has six.

# Decision

2.4 still covers LLMs and prompting together; 2.5 AI-assisted coding; 2.11 MCP; 2.13 builds agents and workflow patterns; 2.14 Retrieval-Augmented Generation covers chunking, embeddings and Bedrock Knowledge Bases over team runbooks; 2.16 covers guardrails with light evaluation.

# Consequences

- The team agent in the Module 2 assignment can answer from the team's own runbooks.
