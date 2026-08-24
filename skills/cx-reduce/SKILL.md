---
name: cx-reduce
description: Reduce the complexity a branch adds, as measured by cx (compression-based marginal description length). Measures `cx diff`, spawns subagents that each try one reduction strategy, keeps whatever lowers ΔCX with tests still green, and ends with either a smaller diff or an explicit "no change". Use when asked to "reduce complexity", "simplify this PR", "bring ΔCX down", or "make this diff smaller without changing behavior".
argument-hint: "[--base <ref>] [--staged]"
---

# cx-reduce

Lower the branch's ΔCX without changing behavior. The run ends in one of two
states: a smaller diff, or the tree untouched plus a clear "no change".

Read `common.md` in this skill's directory first: tooling, the guiding
principle, the strategies, and the loop all live there.

## Setup

- Baseline: tests green, then `cx diff --json --ignore-tests $ARGUMENTS`.
- **Target**: the changed files, ranked by `delta_bytes`.
- **Measurement**: that same command; `totals.delta_bytes` must fall.

Run the loop from `common.md`, applying each kept reduction to the working
tree.

## Output

`ΔCX: <before> → <after>` plus one line per applied change — or
`ΔCX: <before>, no change: nothing lowered it with tests green`.
