# skill-conflict-resolver

A Claude skill that finds conflicting or overlapping skills and helps you resolve them.

## Why

Skills conflict in two ways:

1. **Name conflicts** — the same or a similar name exists in two locations (local skills vs plugin skills). The agent may load the wrong one.
2. **Trigger overlap** — two skills with different names claim the same kind of request ("create a ticket" vs "file a Linear issue"). The agent picks one silently, and the pick can change between sessions.

Neither produces an error. You only see the symptom: inconsistent output. As you install more skills, the risk grows.

## What it does

- Scans all skill locations (local, plugins, symlinked plugins)
- Detects exact name matches, case variations, and similar names
- Detects trigger-description overlap — the conflicts name checks miss
- Scores each conflicting pair on 4 criteria: specificity to your setup, completeness, freshness, and whether you wrote it yourself
- Gives one verdict per conflict:
  - **Clear winner** → recommends removing the other (with the command, after your confirmation)
  - **Close call** → shows a side-by-side and asks you to choose
  - **Both useful** → suggests rewriting descriptions so their triggers no longer collide

It never deletes anything without your confirmation.

## Install

```bash
git clone https://github.com/amirrudd/skill-conflict-resolver ~/.claude/skills/skill-conflict-resolver
```

## Use

Ask Claude:

- "check skill conflicts"
- "find duplicate skills"
- "why is Claude using the wrong skill?"
- "audit my skills for overlap"

It also runs proactively when you install a new skill that resembles an existing one.

## How it runs

There is no script. The skill is a set of instructions Claude follows: it reads every `SKILL.md` in your skill locations, compares them, scores them, and reports back. All the intelligence is in the reasoning — that's what lets it catch trigger-description overlap, not just names.

## Example: real run against a small setup

**Setup** — 3 local skills, 3 plugin skills:

```
~/.claude/skills/
├── pr-review/         (blinq-android specific: AGENTS.md, Compose, Gradle)
├── make-ticket/       (create a ticket, log a bug, file an issue)
└── standup-notes/     (standup notes from yesterday's commits)

~/.claude/plugins/marketplaces/acme-plugins/devtools/skills/
├── pr-review/         (generic PR review)
├── linear-issue/      (create a ticket, make a Linear issue, log a bug)
└── deploy-check/      (pre-deploy checklist)
```

**Prompt to Claude:** `check skill conflicts`

**Output:**

```
SKILL CONFLICT CHECK
Local: 3 skills | Plugin: 3 skills

NAME CONFLICTS
  pr-review — exact match, 2 locations
    Local:  ~/.claude/skills/pr-review/
    Plugin: ~/.claude/plugins/marketplaces/acme-plugins/devtools/skills/pr-review/

  Verdict: Clear winner — keep local.
  Why: Local skill is tuned to your setup (mentions blinq-android,
  AGENTS.md, Compose, Gradle). Plugin version is generic.

  To remove the plugin copy:
    /plugin uninstall devtools
  Or, if you use other skills from that plugin, keep it and
  narrow the local skill's description so it wins on match.

  Confirm before I do anything.

TRIGGER OVERLAP
  make-ticket (local) ~ linear-issue (plugin)
  Both claim triggers: "create a ticket", "log a bug"

  Verdict: Close call — you choose.

  make-ticket   → generic wording, local, you wrote it
  linear-issue  → names Linear explicitly, plugin, more specific tool

  Options:
    A) Keep linear-issue, remove make-ticket
       (you use Linear, and the more specific description wins matches)
    B) Keep make-ticket, disable linear-issue
    C) Keep both — rewrite make-ticket's description to something
       distinct (e.g. "quick internal task note", not Linear)

  Which do you want?

NO ACTION NEEDED
  standup-notes, deploy-check — no overlap.
```

The user picks an option. Only then does the skill run the removal command.

## What you get

- Fewer surprises. When the agent uses the "wrong" skill, you'll know why.
- Skills that stay clean as your collection grows.
- Explicit boundaries between overlapping skills, instead of silent competition.
