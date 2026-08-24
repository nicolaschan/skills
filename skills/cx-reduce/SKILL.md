---
name: cx-reduce
description: Reduce the complexity a branch adds, as measured by cx (compression-based marginal description length). Measures `cx diff`, spawns subagents that each try one reduction strategy, keeps whatever lowers ΔC with tests still green, and ends with either a smaller diff or an explicit "no change". Use when asked to "reduce complexity", "simplify this PR", "bring ΔC down", or "make this diff smaller without changing behavior".
argument-hint: "[--base <ref>] [--staged]"
---

# cx-reduce

Lower the branch's ΔC without changing behavior. The run ends in one of two
states: a smaller diff, or the tree untouched plus a clear "no change".

## Setup

- cx: on PATH, else `nix run github:nicolaschan/cx -- …`, else
  `docker run --rm -v "$PWD:/repo" ghcr.io/nicolaschan/cx:latest …`. None → stop.
- Test command (`cargo test`, `npm test`, `pytest`, …). None → stop: an
  unverifiable reduction is not one.
- Baseline: tests green, then `cx diff --json --ignore-tests $ARGUMENTS`;
  note `totals.delta_bytes` and the files ranked by `delta_bytes`.
- Tests are the receipt, not the target: always measure with
  `--ignore-tests`, and never edit test files to move the number. Keep
  them honest — a reduction that needs a weaker test is not a reduction.

## Strategies — one subagent each, aimed at the hotspot files

Guiding principle: **reduce intrinsic complexity**. cx's chain rule charges
a repeated pattern once, so deleting copies barely moves ΔC; what moves it
is removing *distinct* machinery — fewer concepts, code paths, and facts a
reader has to learn. Dedup for hygiene if you like, but don't expect credit.

Starting points, not a menu. Add any strategy the diff itself suggests.

- **Ask "why do we need this?"** — the highest-value move. For each
  expensive section, step back to the problem it solves and ask whether it
  needs to exist at all, or whether a lower-complexity route reaches the
  same goal. Often the answer is a smaller design, not a tidier version of
  this one.
- **Use a library** for hand-rolled parsing, formatting, walking, matching.
- **Cut comments**, aggressively — the metric rewards it and that is
  intended. Best is to name and factor the code so the comment isn't
  needed; failing that, delete it anyway. Losing a useful one is
  acceptable here: if a reviewer later finds the code confusing, they'll
  ask, and that review is out of scope.
- **One path, not two**: merge parallel implementations, mirrored structs,
  serialize-then-parse round-trips.
- **Delete speculation** (YAGNI): options, branches, and checks no caller
  exercises; abstraction for futures that haven't arrived; hand-tuned
  optimization where the default or convention would do — prefer the
  default unless the tuned version has demonstrated value.
- **Fix the invariant** upstream instead of special-casing a sentinel.
- **Whatever else this diff invites** — a hotspot usually names its own
  fix. Give it a subagent too.

## Loop

1. Spawn all strategies in parallel, each in its own worktree, with the
   hotspots, test command, and baseline ΔC. Each applies its strategy, runs
   the tests and `cx diff --json --ignore-tests`, and reports the new ΔC —
   or reverts and reports "no change" if tests fail or ΔC did not fall.
2. Apply the largest passing reduction to the working tree.
3. Re-measure; repeat until a round improves nothing, at most 3 rounds.

Behavior and public contracts (CLI, JSON, API) stay identical; the tests
are the receipt.

ΔC is a proxy. A change must read better *and* score lower — never trade
one for the other. Don't even try reintroducing duplication, inlining a
sound abstraction, or churning code for a few dozen bytes.

## Output

`ΔC: <before> → <after>` plus one line per applied change — or
`ΔC: <before>, no change: nothing lowered it with tests green`.
