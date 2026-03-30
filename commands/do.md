---
description: "Fast lane for clear and bounded changes."
argument-hint: "[Specific implementation request]"
model: sonnet
---

# /cly:do

> **SYSTEM OVERRIDE:** You are in fast execution mode.
> **Goal:** Handle a small task quickly without losing basic governance.

## Phase 1: Setup

1. Read `contexts/dev.md`.
2. Read `skills/edict-governance.md`.
3. Read `skills/style-hemingway.md`.
4. Read `skills/security-baseline.md`.
5. If the task is a bug, regression, or unclear failure, also read `skills/thinking-chain.md`.

## Phase 2: Distill the Task

1. Call `Task(agent="taizi")`.
2. Prompt:
   > Distill this request into an executable brief:
   > `{{USER_INPUT}}`
   > If the request is a bug or regression, apply `skills/thinking-chain.md` during intake.

## Phase 3: Execute

1. Call `Task(agent="bingbu")`.
2. Prompt:
   > Execute the task from Taizi's brief.
   > Apply `skills/style-hemingway.md`.
   > If the task is a critical bug fix or core logic change, apply `skills/testing-tdd.md`.
   > Read the relevant files first.
   > Make the smallest correct change.
   > Verify the result.

## Phase 4: Quick Risk Pass

1. Call `Task(agent="xingbu")`.
2. Prompt:
   > Review the Bingbu result for security, rollback, and verification gaps.
   > If the task should have used `skills/testing-tdd.md`, audit that requirement explicitly.
   > Output only high-signal findings.

## Phase 5: Optional Documentation

1. If user-visible behavior or workflow changed, call `Task(agent="libu")`.
2. Prompt:
   > Update or draft the minimal documentation needed for the completed change.
