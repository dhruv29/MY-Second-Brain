---
title: Agent SDK
created: 2026-04-19
updated: 2026-04-19
tags: [concepts, agent-sdk, claude, anthropic]
related: [[RAG]], [[Prompt Injection]]
sources: []
---

## Summary
Claude Agent SDK (Anthropic) — the SDK used to build background agent scripts
(memory_flush.py, heartbeat) in this second brain.

## Key Details
(to be filled on first ingest)

## Patterns Used in This System
- memory_flush.py: no tools, pure reasoning agent for session summarisation
- heartbeat: tool-enabled agent for monitoring and wiki updates
- CLAUDE_INVOKED_BY env var: recursion prevention pattern

## Changelog
- 2026-04-19: Stub page created
