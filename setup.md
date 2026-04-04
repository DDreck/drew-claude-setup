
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
