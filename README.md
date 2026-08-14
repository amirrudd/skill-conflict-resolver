# skill-conflict-resolver
Find conflicting or overlapping Claude skills and resolve them.

## Install

Copy the skill into your Claude Code skills directory:

```bash
cp -r skills/skill-conflict-resolver ~/.claude/skills/skill-conflict-resolver
```

## Usage

Trigger it by asking Claude to check skill conflicts, e.g. "check skill conflicts" or "audit my skills for overlap" — or after installing a new skill/plugin. It inventories every skill across local and plugin locations, flags name conflicts and trigger-description overlap, scores relevancy, and recommends which skill to keep. See [skills/skill-conflict-resolver/SKILL.md](skills/skill-conflict-resolver/SKILL.md) for the full logic.

## License

MIT — see [LICENSE](LICENSE).
