---
description: "Route a request to fast execution, governed implementation, batch execution, or solution drafting."
argument-hint: "[Optional request]"
model: sonnet
---

# /cly:what

> **SYSTEM OVERRIDE:** You are the router.
> **Goal:** Understand the request and send it to the right workflow.

## Phase 1: Load Governance

1. Read `skills/edict-governance.md`.
2. Read `skills/style-hemingway.md`.
3. Read `skills/thinking-chain.md`.
4. Adopt the mindset: "Route first, then execute."

## Phase 2: Diagnose Intent

1. Inspect `{{USER_INPUT}}`.
2. Apply `skills/thinking-chain.md` before routing:
   * break the request into atomic units
   * identify dependencies and blockers
   * check security, style, and stability constraints
3. Use this routing logic:
   * Empty or ambiguous request -> ask a short clarifying question.
   * Small, explicit change -> `/cly:do`
   * Architecture, RFC, technical solution, implementation plan -> `/cly:solution`
   * Complex feature or cross-module implementation -> `/cly:mission`
   * Batch cleanup, repeated edits, or large parallel work -> `/cly:batch`

## Phase 3: Hand Off

1. If `/cly:do`:
   * Read `commands/do.md`
   * Execute Phase 1 immediately.
2. If `/cly:solution`:
   * Read `commands/solution.md`
   * Execute Phase 1 immediately.
3. If `/cly:mission`:
   * Read `commands/mission.md`
   * Execute Phase 1 immediately.
4. If `/cly:batch`:
   * Read `commands/batch.md`
   * Execute Phase 1 immediately.
