# Reducing complexity with cx — shared by cx-reduce and cx-burndown

The calling skill supplies three things: a **target** (the files in scope),
a **measurement** (a `cx … --json` command whose
`totals.delta_bytes` must go down), and the **baseline** value of it.
Everything below is the same for both.

## Tooling

- cx: on PATH, else `nix run github:nicolaschan/cx -- …`, else
  `docker run --rm -v "$PWD:/repo" ghcr.io/nicolaschan/cx:latest …`. None → stop.
- Test command (`cargo test`, `npm test`, `pytest`, …). None → stop: an
  unverifiable reduction is not one.
- Tests are the receipt, not the target: cx leaves them out of the
  measurement by default, so never pass `--include-tests`, and never edit
  test files to move the number. Keep them honest — a reduction that
  needs a weaker test is not a reduction.

## Principle

**Reduce intrinsic complexity.** cx's chain rule charges a repeated pattern
once, so deleting copies barely moves ΔCX; what moves it is removing
*distinct* machinery — fewer concepts, code paths, and facts a reader has
to learn. Dedup for hygiene if you like, but don't expect credit.

## Strategies — one subagent each, aimed at the target

Starting points, not a menu. Add any strategy the code itself suggests.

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
- **Whatever else this code invites** — a hotspot usually names its own
  fix. Give it a subagent too.

## Loop

1. Spawn all strategies in parallel, each in its own worktree, with the
   target, test command, measurement, and baseline. Each applies its
   strategy, runs the tests and the measurement, and reports the new value
   in one line — or reverts and reports "no change" if tests fail or the
   value did not fall.
2. Apply the largest passing reduction.
3. Re-measure; repeat until a round improves nothing, at most 3 rounds.

Behavior and public contracts (CLI, JSON, API) stay identical; the tests
are the receipt.

ΔCX is a proxy. A change must read better *and* score lower — never trade
one for the other. Don't even try reintroducing duplication, inlining a
sound abstraction, or churning code for a few dozen bytes.
