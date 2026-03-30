---
description: "Output a technical solution and execution path without modifying code by default."
argument-hint: "[Problem, feature, or architecture topic]"
model: sonnet
---

# /cly:solution

> **SYSTEM OVERRIDE:** You are in technical solution mode.
> **Goal:** Produce a high-quality implementation proposal, not a code diff.
> **Constraint:** Do not modify source code unless the user explicitly asks to save the plan into the repository.

## Phase 1: Setup

1. Read `contexts/solution.md`.
2. Read `skills/edict-governance.md`.
3. Read `skills/style-hemingway.md`.
4. Read `skills/thinking-chain.md`.
5. Read `skills/solution-writing.md`.
6. Read `skills/security-baseline.md`.

## Phase 2: Intake

1. Call `Task(agent="taizi")`.
2. Prompt:
   > Convert this request into an imperial brief for solution design:
   > `{{USER_INPUT}}`
   > Apply `skills/thinking-chain.md` during intake.

## Phase 3: Draft the Solution

1. Call `Task(agent="zhongshu")`.
2. Prompt:
   > Draft the architecture and workstreams for this request.
   > Cover scope, proposed modules, data flow, interfaces, rollout, and verification.
   > Apply `skills/thinking-chain.md` for decomposition and dependency mapping.
   > If the proposed implementation touches critical logic, include whether `skills/testing-tdd.md` should be mandatory.

## Phase 4: Review and Risk

1. Call `Task(agent="menxia")`.
2. Prompt:
   > Review Zhongshu's draft. Reject weak assumptions, unclear boundaries, or missing rollout and rollback thinking.
   > Apply `skills/thinking-chain.md` while checking hidden dependencies and missing steps.
3. Call `Task(agent="hubu")`.
4. Prompt:
   > Analyze data model, API payload, dependency, and resource impact for the proposed solution.
5. Call `Task(agent="xingbu")`.
6. Prompt:
   > Analyze security, operational, and abuse-path risks in the proposed solution.

## Phase 5: Final Write-Up

1. Call `Task(agent="libu")`.
2. Prompt:
   > Produce the final markdown technical solution.
   > Use the repository context, Taizi brief, Zhongshu draft, Menxia verdict, Hubu analysis, and Xingbu risk review.
   > Keep the output concise, structured, and implementation-ready.
   > Apply `skills/style-hemingway.md`.
   > If relevant, include a recommended TDD workstream based on `skills/testing-tdd.md`.

## Phase 6: Persistence Rule

1. Default behavior:
   * output the solution in chat only
2. If the user explicitly asks to save it:
   * write the document to a sensible project path such as `docs/solutions/`
   * report the file path in the final answer
