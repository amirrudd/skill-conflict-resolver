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

## Example output

```
SKILL CONFLICT CHECK
Local: 14 skills | Plugin: 6 skills

NAME CONFLICTS
  pr-review — exact match, 2 locations → keep local (tuned to your repo), remove plugin copy

TRIGGER OVERLAP
  make-ticket ~ linear-issue — both trigger on "create a ticket" → close call, choose one

NO ACTION NEEDED
  ticket-creator ~ start-ticket — different jobs, cleared
```

## License

MIT — see [LICENSE](LICENSE).
