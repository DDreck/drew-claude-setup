# claude-setup

My preferred Claude Code environment, packaged as a skill.

## Install

```bash
git clone https://github.com/dloffredo/claude-setup /tmp/claude-setup \
  && cp -r /tmp/claude-setup/dloffre-claude-setup \
     ~/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/ \
  && rm -rf /tmp/claude-setup
```

Then restart Claude Code and run `/dloffre-claude-setup`.

## What it does

The skill audits your machine, shows you a plan, and applies only what's missing:

- **CLI tools** — ghostty, jq, ripgrep, fd, ast-grep, shellcheck, shfmt, actionlint, zizmor, macos-trash, node, pnpm, uv, oxlint
- **Shell aliases** — `claude-yolo`, `claude-tele`, `less` -> `bat`
- **Statusline** — custom status bar showing model, branch, context usage, session time
- **Settings.json** — merges preferred keys (statusLine, model, plugins, marketplaces) with existing config
- **CLAUDE.md** — global development standards (philosophy, code quality, workflow rules)
- **Plugins** — agent-browser, skill-creator, telegram, frontend-design, superpowers

It handles fresh installs, partial setups, and merging with existing config. Never overwrites without showing you the diff first.

## Initial seed

The raw setup notes this skill was built from:

```
# zshrc:

alias claude-yolo="claude --dangerously-skip-permissions"
alias less='bat'
alias claude-yolo="claude --dangerously-skip-permissions"
alias claude-tele="claude --dangerously-skip-permissions --channels plugin:telegram@claude-plugins-official"

# installs:

brew install --cask ghostty
brew install jq ripgrep fd ast-grep shellcheck shfmt \
  actionlint zizmor macos-trash node@22 pnpm uv

npm install -g oxlint agent-browser


# status line:

mkdir -p ~/.claude
cp scripts/statusline.sh ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh

# plugins:

/plugin marketplace add vercel-labs/agent-browser
/plugin install agent-browser@agent-browser

/plugin install superpowers@claude-plugins-official


# settings files:

(these should be MERGED with what already exists)

* @CLAUDE.md -> ~/.claude/CLAUDE.md
* @settings.json -> ~/.claude/settings.json
```
