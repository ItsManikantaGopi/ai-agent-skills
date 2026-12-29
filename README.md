# AI agent skills

Skills that teach an AI agent how I build, decide, research, experiment, write and review. Each one is a folder in `skills/` with a single `SKILL.md`.

| Skill | Use it to |
| --- | --- |
| [my-feature-build](skills/my-feature-build/SKILL.md) | Take a feature or infra change from a rough ask to measured in production |
| [my-decisions](skills/my-decisions/SKILL.md) | Choose between options, tools, models or vendors |
| [my-research](skills/my-research/SKILL.md) | Investigate a problem, incident, cost jump or new technology |
| [my-experiments](skills/my-experiments/SKILL.md) | Design, run and report a benchmark or comparison |
| [my-writeups](skills/my-writeups/SKILL.md) | Write Slack updates, design docs, PR descriptions and reports |
| [my-pr-review](skills/my-pr-review/SKILL.md) | Review a pull request |

## Use them in Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

Each skill's `description` tells the agent when to use it.
