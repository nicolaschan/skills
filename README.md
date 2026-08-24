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
| [cx-triage](skills/cx-triage/SKILL.md) | Triage a branch's changes by information content using [cx](https://github.com/nicolaschan/cx) (`cx diff --json`): dense novel logic → human attention, high-volume low-information additions → consolidation check, the rest → skim. Finds cx on PATH, via `nix run`, or via the Docker image. |
| [sweep-comments](skills/sweep-comments/SKILL.md) | Audit comments added/changed in the current diff. Each is judged in isolation by an adversarial subagent that deletes restatement, rewrites stale/unclear comments, and surfaces structural problems they mask. Report-only by default; `--fix` applies edits. |
