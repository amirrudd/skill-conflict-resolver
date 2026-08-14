---
name: skill-conflict-resolver
description: Find conflicting or overlapping Claude skills and resolve them. Use when the user asks to "check skill conflicts", "find duplicate skills", "why is Claude using the wrong skill", "audit my skills for overlap", or after installing new skills/plugins. Detects name conflicts AND trigger-description overlap, scores relevancy, and recommends which skill to keep.
---

# Skill Conflict Resolver

Skills conflict in two ways:
1. **Name conflicts** — same or similar names in different locations. The agent may load the wrong version.
2. **Trigger overlap** — different names, but descriptions match the same user requests. The agent picks one silently and inconsistently between sessions.

Both cause inconsistent output with no error. This skill finds them and resolves them.

## Step 1: Inventory

Collect every skill from all locations:

| Type | Path |
|------|------|
| Local | `~/.claude/skills/<name>/SKILL.md` |
| Plugin | `~/.claude/plugins/marketplaces/*/<plugin>/skills/<name>/SKILL.md` |
| Symlinked plugin | `~/.claude/plugins/<symlink>/*/skills/<name>/SKILL.md` |

For each skill, read the frontmatter `name` and `description`. Build a list: name, description, path, last modified date.

## Step 2: Detect name conflicts

Flag, in priority order:
- **Exact match** — same name in two locations (high priority: one shadows the other)
- **Case variation** — `Foo` vs `foo`
- **Similar name** — differ only by prefix/suffix (`ticket` vs `ticket-skill`, `pr-review` vs `review-pr`)

## Step 3: Detect trigger overlap

This catches what name checks miss. For each pair of skills, compare descriptions:
- Do they claim the same trigger phrases? ("create a ticket" in both)
- Would the same user request plausibly match both?

Flag a pair as overlapping if a single realistic user message could trigger either. Ignore pairs that share a domain but have distinct jobs (e.g. one creates tickets, one starts work on them).

## Step 4: Score relevancy per conflict

For each conflicting pair, compare on:

1. **Specificity** — mentions the user's actual repos, teams, tools, terminology? A skill tuned to the user's setup beats a generic one.
2. **Completeness** — has real instructions, edge cases, examples? Or a thin stub?
3. **Freshness** — last modified date. Newer usually reflects current workflow.
4. **Source intent** — a local skill the user wrote themselves usually encodes their preference better than an installed plugin copy of the same idea.

## Step 5: Resolve

For each conflict, give one verdict:

- **Clear winner** (one skill wins on 3+ of the 4 criteria): recommend removing the loser. State why in 1–2 sentences. Do NOT delete anything without confirmation — show the removal command and ask.
- **Close call** (mixed results, or both have unique value): show a short side-by-side (what each does, where each is stronger) and ask the user to choose. Offer a third option: **rename + narrow** — keep both, but rewrite one description so their triggers no longer overlap.
- **Complementary but colliding descriptions**: don't remove either. Rewrite both descriptions to draw a clean boundary ("use X for creating tickets; use Y for starting work on a ticket").

### Removal commands (show, don't run without confirmation)

```bash
# Remove a local skill
rm -r ~/.claude/skills/<skill-name>

# Uninstall a plugin (from Claude Code)
/plugin uninstall <plugin-name>

# Rename a local skill (then update the name field in its SKILL.md frontmatter)
mv ~/.claude/skills/<old-name> ~/.claude/skills/<new-name>
```

## Step 6: Report

End with a compact summary:

```
SKILL CONFLICT CHECK
Local: N skills | Plugin: M skills

NAME CONFLICTS
  <name> — exact match, 2 locations → verdict

TRIGGER OVERLAP
  <skill-a> ~ <skill-b> — both trigger on "..." → verdict

NO ACTION NEEDED
  <pairs reviewed and cleared>
```

If there are no conflicts, say so in one line and stop.

## Rules

- Never delete or uninstall without explicit user confirmation.
- Never resolve by guessing. If the winner isn't clear, ask.
- Run this check proactively when the user installs a new skill or plugin and the new skill's name or description resembles an existing one — mention the conflict at install time, before it causes inconsistent behavior.
- Keep the report short. List conflicts only; don't describe every skill that's fine.
