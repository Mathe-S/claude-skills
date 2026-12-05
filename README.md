# claude-skills

Personal Claude Code plugin marketplace.

## Install (once per machine)

```bash
claude plugin marketplace add Mathe-S/claude-skills
claude plugin install workflow@mathe-skills
```

## Enable in a project (teammates get prompted)

Add to the project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "mathe-skills": { "source": { "source": "github", "repo": "Mathe-S/claude-skills" } }
  },
  "enabledPlugins": { "workflow@mathe-skills": true }
}
```

## Adding a skill

Drop a folder with a `SKILL.md` into `plugins/workflow/skills/`, bump `version` in
`plugins/workflow/.claude-plugin/plugin.json`, push, then run
`claude plugin marketplace update mathe-skills`.
