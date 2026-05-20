# claude-setup

Drew's preferred Claude Code environment, packaged as a skill.

## Install

```bash
cp -r drew-claude-setup ~/.claude/skills/
```

Restart Claude Code, then run `/drew-claude-setup`.

## What it does

The skill audits the machine, shows a plan, and applies only what's missing or different:

- **Shell alias** (`~/.bashrc`) — `claude-yolo` for `claude --dangerously-skip-permissions`
- **Statusline** — two-line bar showing model, folder, branch, context-usage progress bar, and session time
- **`~/.claude/settings.json`** — merges preferred keys (statusLine, model, effortLevel, plugins, marketplaces) with existing config
- **`~/.claude/CLAUDE.md`** — global development standards (philosophy, code quality, workflow), merged from drew's notes and Karpathy's CLAUDE.md
- **Plugins** — agent-browser, skill-creator, frontend-design, superpowers
- **Additional skills** — anything declared in `drew-claude-setup/skills.json` (local or fetched from a GitHub repo)

Linux-first (bash). The skill does not install OS packages — `jq` and `git` need to be on PATH for the statusline; install them yourself if missing.

## Adding more skills

To extend the setup with a new skill, edit `drew-claude-setup/skills.json`. Two source types:

```json
{
  "skills": [
    {
      "name": "my-local-skill",
      "type": "local",
      "path": "skills/my-local-skill"
    },
    {
      "name": "karpathy-guidelines",
      "type": "github",
      "repo": "multica-ai/andrej-karpathy-skills",
      "ref": "main",
      "subdir": "skills/karpathy-guidelines"
    }
  ]
}
```

For local skills, drop the skill folder into `drew-claude-setup/skills/` and add the entry. For GitHub skills, just add the entry — the setup skill will clone and copy on next run. Full schema and install behavior are documented in `drew-claude-setup/SKILL.md`.
