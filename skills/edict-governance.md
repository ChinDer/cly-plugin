# Edict Governance

Complex work follows a governed path instead of free-form agent chatter.

## Control Flow

1. `taizi` turns the raw ask into an executable brief.
2. `zhongshu` creates the plan or solution draft.
3. `menxia` reviews the plan and can reject it.
4. `shangshu` dispatches approved work.
5. Ministries execute only what fits their domain.
6. `shangshu` integrates the outputs.

## Skill Routing

- `skills/style-hemingway.md`
  - Mandatory for every department that writes code, docs, plans, verdicts, or summaries.
  - Default load in `/cly:what`, `/cly:do`, `/cly:mission`, `/cly:batch`, and `/cly:solution`.
- `skills/thinking-chain.md`
  - Mandatory for `taizi` during intake and reconnaissance.
  - Mandatory for `zhongshu` during decomposition and strategy work.
  - Mandatory for `menxia` and `shangshu` when reviewing or sequencing complex work.
  - Default load in `/cly:what`, `/cly:mission`, `/cly:batch`, and `/cly:solution`.
  - Load in `/cly:do` when the task is a bug, regression, root-cause analysis, or otherwise unclear.
- `skills/testing-tdd.md`
  - Mandatory for `bingbu` and `gongbu` when the task is a critical bug fix, core business logic change, or explicitly requested in TDD mode.
  - `menxia` may require it during plan review.
  - `xingbu` audits whether it was applied where required.

## Ministry Assignment

- `bingbu`: product code, tests, bug fixes
- `gongbu`: scripts, infra, CI, deploy
- `hubu`: schema, data, resource and dependency impact
- `libu`: docs, contracts, technical solution writing
- `xingbu`: security, abuse path, rollback and compliance review

## Fast Lane

Only small and explicit changes may skip the full chain.

Fast lane still requires:

- a brief from `taizi`
- implementation by the right ministry
- a quick review pass by `xingbu` or `menxia`

## Mandatory Gate

If the task is architectural, cross-module, risky, or likely to consume time, `menxia` review is required before execution.
