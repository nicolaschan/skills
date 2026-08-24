---
name: cx-triage
description: Triage a branch's changes by information content before reviewing them. Runs `cx diff --json` (compression-based marginal complexity) and routes each file — dense novel logic to human attention, high-volume low-information additions to a consolidation check, the rest to skim. Use when asked to "triage this PR", "what needs review here", "where's the complexity in this diff", "route this branch", or before a full review of a large change.
argument-hint: "[--base <ref>] [--staged] [--ignore-tests] [--fix]"
---

# cx-triage

Route review attention by *marginal description length*: what `cx diff`
measures each file as newly adding, conditioned on the codebase. cx does the
measuring; you do the routing.

## Step 1 — Find or fetch cx

Resolve a runner, in this order, and use it for every invocation below:

1. `cx` on PATH (`command -v cx`) → run it directly.
2. Nix available (`command -v nix`) → `nix run github:nicolaschan/cx -- <args>`.
3. Otherwise Docker → `docker run --rm -v "$PWD:/repo" ghcr.io/nicolaschan/cx:latest <args>`
   (the image works in `/repo`; run it from the repository root).

If none of the three exists, stop and say so — do not estimate complexity by
hand; the whole point is a measurement.

## Step 2 — Measure

```sh
cx diff --json [--base <ref>] [--staged] [--ignore-tests]
```

Pass through the arguments you were given. `--base` defaults to the merge-base
with `main`/`master`; `--staged` scores the index instead of HEAD;
`--ignore-tests` drops test files from the universe (they then appear under
`skipped` with reason `test`). `CX_BASE` / `CX_IGNORE_TESTS` / `CX_TOP` in the
environment pin defaults; respect them.

The fields you route on, per entry of `files[]`:

| field | meaning |
| --- | --- |
| `review_bytes` | REVIEW — what a reviewer who knows this codebase must newly absorb. Repo-conventional plumbing compresses to ≈0 even across hundreds of lines. |
| `delta_bytes` | ΔC — complexity the change adds to (+) or refunds from (−) the codebase, against the tree minus all touched content. |
| `new_lines`, `bytes_per_line` | Volume and density. Density is only defined for added files. |
| `density_outlier` | True when density is far off this run's median: probable generated content no filter caught. |
| `status` | `added`, `modified`, `deleted`, or `renamed from <path>`. |

Also read `totals`, `scales`, `skipped[]`, and `version`.

**Trust gate.** If the worst of `scales.review`, `scales.delta_new`,
`scales.delta_old` is outside 0.7–1.1, per-file attribution is noisy: triage
on totals and rank order only, and say so in the output.

## Step 3 — Route

Work down `files[]` by `review_bytes`. Caps are hard: at most **8** files to
human attention and **5** consolidation candidates per run; everything else is
skim. Files under 256 review bytes are skim unless `delta_bytes` is strongly
negative — a large refund (deleted unique complexity) deserves a human glance.

**→ Human attention** — top of the ranking (roughly ≥ 1 KB) or high density
(≥ ~20 B/line): dense novel logic. For each, summarize what the change
appears to do, why it scored dense, and the one or two regions to read
line-by-line. Never edit these; density is not a defect.

**→ Consolidation check** — added files with many lines but little
information (`new_lines` ≥ ~80 and `bytes_per_line` ≤ ~5, or review ≈ 0 on a
large addition): the content is nearly derivable from what the repo already
contains. Read the file and the existing code it echoes, then judge which kind
of repetition it is:

- *Incidental*: sameness by copy-paste — the shared shape could live in one
  helper without distorting any caller. Propose the consolidation, scoped to
  exactly these files.
- *Interface-imposed*: the cost of a framework, protocol, or convention
  (trait impls, view boilerplate, FFI shims). Consolidating would add
  indirection without removing the pattern. Leave it; mark it conventional.

cx reports *that* a file is low-information, not *which* code it matches. If
you cannot find the echoed code quickly, say "conventional per cx, provenance
unverified" rather than guessing.

**→ Skim** — everything else, one line each, no analysis.

## Step 4 — Fix (only with `--fix`)

Only act on consolidation candidates when `--fix` was passed. Tests must pass
before and after. Re-run `cx diff --json` afterward and show the ΔC delta — a
real consolidation lowers it; if it doesn't, revert and say so. Never modify
files routed to human attention.

## Output

Lead with the PR totals (`review`, `ΔC`) and the trust-gate verdict. Then one
triage table — path, route, one-line reason — followed by the human-attention
summaries and the consolidation findings. Report `skipped[]` as-is: cx already
excluded those for a stated reason.

## Limits

Information ≠ verification effort: twenty one-character `<`→`<=` flips score
tiny and still need careful eyes — density flags don't replace reading the
diff. Scores compare within one repo and compressor version (`version.zstd`)
only; never quote them across repos.
