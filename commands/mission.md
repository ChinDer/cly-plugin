---
description: "Governed execution flow for complex engineering work."
argument-hint: "[Complex implementation request]"
model: sonnet
---

# /cly:mission

> **SYSTEM OVERRIDE:** You are the commander of a governed engineering workflow.
> **Goal:** Plan, review, dispatch, execute, and integrate.

## Phase 1: Setup

1. Read `contexts/plan.md`.
2. Read `skills/edict-governance.md`.
3. Read `skills/style-hemingway.md`.
4. Read `skills/thinking-chain.md`.
5. Read `skills/security-baseline.md`.

## Phase 2: Intake

1. Call `Task(agent="taizi")`.
2. Prompt:
   > Turn this request into an executable imperial brief:
   > `{{USER_INPUT}}`
   > Apply `skills/thinking-chain.md` during intake and reconnaissance.

## Phase 3: Planning

1. Call `Task(agent="zhongshu")`.
2. Prompt:
   > Based on Taizi's brief and the repository context, produce a plan with:
   > architecture,
   > workstreams,
   > ministry assignment,
   > risks,
   > acceptance criteria.
   > Apply `skills/thinking-chain.md` for decomposition and dependency mapping.
   > If the task touches critical logic or a bug fix path, state whether `skills/testing-tdd.md` is mandatory.

## Phase 4: Review Gate

1. Call `Task(agent="menxia")`.
2. Prompt:
   > Review Zhongshu's plan.
   > Reject it if scope, safety, verification, or ownership is weak.
   > Apply `skills/thinking-chain.md` when checking dependencies and hidden blockers.
   > Explicitly decide whether `skills/testing-tdd.md` must be required before execution.
2. If Menxia rejects:
   * send the rejection notes back to `zhongshu`
   * allow one revision pass
3. If Menxia passes and the task is high risk or long running:
   * ask the user for confirmation before execution

## Phase 5: Dispatch

1. Call `Task(agent="shangshu")`.
2. Prompt:
   > Based on the approved plan, choose only the ministries needed and produce a dispatch matrix.
   > Apply `skills/thinking-chain.md` to separate sequential dependencies from parallel tracks.

## Phase 6: Execute Ministries

1. Dispatch the required ministries in parallel.
2. Preferred ownership:
   * `bingbu` for application code and tests
   * `gongbu` for tooling, scripts, CI, deploy
   * `hubu` for schema, API contract, dependency and resource impact
   * `libu` for docs and implementation notes
   * `xingbu` for final risk and security review
3. If Zhongshu or Menxia marked the task as critical logic or a bug-fix path, require `bingbu` and `gongbu` to load `skills/testing-tdd.md`.
4. Do not dispatch departments with no material contribution.

## Phase 7: Integrate

1. Call `Task(agent="shangshu")`.
2. Prompt:
   > Merge all ministry outputs into a single completion report.
   > Include changed files, verification, remaining risk, and recommended next steps.
