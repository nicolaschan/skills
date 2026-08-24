---
name: cx-burndown
description: Burn down a codebase's absolute complexity, as measured by cx. Starts from the default branch, finds the most expensive feature area with `cx abs`, explores reductions with subagents, and opens one targeted PR — a single reviewable chunk with a large negative ΔCX — or reports that nothing paid off. Use when asked to "burn down complexity", "find something to simplify on master", "reduce C(tree)", or "open a simplification PR".
argument-hint: "[--area <path>]"
---

# cx-burndown

Take the default branch, find one feature area worth simplifying, simplify
it, and open a PR a human can review as a single coherent change. The run
ends with either that PR or an explicit "nothing paid off".

Read `../cx-reduce/common.md` first: tooling, the guiding principle, the
strategies, and the loop all live there.

## Setup

- Sync the default branch (`main`/`master`) and create a worktree and
  branch from it.
- Baseline: tests green, then `cx abs --json --ignore-tests`. Aggregate
  `files[]` by directory to see where the complexity lives.

## Pick one area

Choose a single feature area — a module or directory a reviewer can hold
in their head as one change, roughly ten files or fewer. Rank candidates
by `bytes`, but prefer the one where "why do we need this?" has the most
promising answer: the most expensive area is not always the one with the
most removable machinery. `--area <path>` overrides the choice.

- **Target**: the area's files.
- **Measurement**: `cx diff --json --ignore-tests --base <default branch>`;
  `totals.delta_bytes` must go *negative*, and further negative each round.

Run the loop from `common.md`, committing each kept reduction with a
one-line rationale. Stay inside the area — a reduction that spreads into
unrelated files is a different PR.

## Deliver

If ΔCX ended negative with tests green, open a PR named for the area. Its
body states the "why" answer, what was removed, and the numbers:
`C(tree)` before → after and the branch's ΔCX. Otherwise open nothing and
report `<area>: nothing paid off` with the strategies that were tried.
