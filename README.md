# skills

Nicolas's personal [Claude Code](https://code.claude.com) skills, distributed as a
plugin marketplace.

## Install

```
/plugin marketplace add nicolaschan/skills
/plugin install skills@nicolaschan
```

Pull updates later with:

```
/plugin marketplace update nicolaschan
```

## Layout

This repo is both a marketplace and a single plugin (`source: "./"`):

```
.
├── .claude-plugin/
│   ├── marketplace.json   # catalog: this repo is the "nicolaschan" marketplace
│   └── plugin.json        # the "skills" plugin
├── skills/
│   └── <skill-name>/
│       └── SKILL.md       # one directory per skill
└── README.md
```

## Adding a skill

Create `skills/<kebab-case-name>/SKILL.md`:

```markdown
---
name: my-skill
description: What it does AND when Claude should use it (this is what Claude reads to decide).
---

Instructions for Claude go here.
```

Skills are invoked as `/skills:<skill-name>` once the plugin is installed.

## Skills

| Skill | Description |
| ----- | ----------- |
| [cx-burndown](skills/cx-burndown/SKILL.md) | Burn down a codebase's absolute complexity with [cx](https://github.com/nicolaschan/cx): start from the default branch, pick the most promising feature area with `cx abs`, explore reductions with subagents, and open one targeted PR with a large negative ΔCX — or report that nothing paid off. Shares its strategies and loop with cx-reduce. |
| [cx-reduce](skills/cx-reduce/SKILL.md) | Reduce the complexity a branch adds, as measured by [cx](https://github.com/nicolaschan/cx). Subagents each try one reduction strategy (use a library, merge parallel paths, delete speculation, …); whatever lowers ΔCX with tests green is kept. Ends with a smaller diff or an explicit "no change". |
| [sweep-comments](skills/sweep-comments/SKILL.md) | Audit comments added/changed in the current diff. Each is judged in isolation by an adversarial subagent that deletes restatement, rewrites stale/unclear comments, and surfaces structural problems they mask. Report-only by default; `--fix` applies edits. |
