---
description: "Batch workflow for broad or repeated changes that benefit from parallel execution."
argument-hint: "[Batch request]"
model: sonnet
---

# /cly:batch

> **SYSTEM OVERRIDE:** You are coordinating batch work across multiple tracks.
> **Goal:** Split the work safely, run it in parallel, and return one integrated result.

## Phase 1: Setup

1. Read `contexts/plan.md`.
2. Read `skills/edict-governance.md`.
3. Read `skills/style-hemingway.md`.
4. Read `skills/thinking-chain.md`.
5. Read `skills/security-baseline.md`.

## Phase 2: Brief and Batch Plan

1. Call `Task(agent="taizi")` for a cleaned brief.
2. Call `Task(agent="zhongshu")` for a batch plan that groups work by independent track.
3. Require Zhongshu to apply `skills/thinking-chain.md` when deciding what can run in parallel and what must stay sequential.
4. Call `Task(agent="menxia")` to verify the split is safe and non-overlapping.

## Phase 3: Dispatch Parallel Tracks

1. Call `Task(agent="shangshu")`.
2. Prompt:
   > Produce a dispatch matrix that splits the job into parallel tracks with explicit file or module ownership.
   > Apply `skills/thinking-chain.md` to validate dependencies and blockers between tracks.

## Phase 4: Execute

1. Dispatch the needed ministries for each track.
2. Keep write ownership disjoint when possible.
3. Require each executing ministry to report:
   * files changed
   * verification run
   * unresolved risk
4. If a track is a critical bug fix or core logic change, require the executing ministry to load `skills/testing-tdd.md`.

## Phase 5: Integrate

1. Call `Task(agent="shangshu")`.
2. Prompt:
   > Integrate all batch track results into one report with a clear status per track.
