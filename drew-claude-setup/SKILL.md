---
name: drew-claude-setup
description: "Set up drew's preferred Claude Code environment on a fresh or existing machine: shell aliases, statusline, plugins, global CLAUDE.md, settings.json, and a bundled set of additional skills. Detects current state, presents a plan, then merges rather than overwrites. Use this skill whenever drew asks to set up Claude Code, configure a new machine, sync his Claude config, bootstrap his dev environment, install his skills, or check whether his setup is current."
---

# drew-claude-setup

This skill provisions drew's preferred Claude Code environment. The target machine might have nothing in place, a partial setup, or an unrelated config — so the workflow is always: detect what exists, show drew what would change, then apply.

This skill does **not** install OS-level tools (no brew, no apt, no npm globals). It only touches Claude Code config files, drew's shell rc, and `~/.claude/skills/`. If any external CLI is missing (e.g., `jq`, `git`), flag it; don't try to install it.

## Workflow

### Phase 1: Audit

Before changing anything, gather state. Build a summary of what's present vs missing:

**Shell rc** — check `~/.bashrc`:
- Is the `claude-yolo` alias present? (`alias claude-yolo='claude --dangerously-skip-permissions'`)

**Claude Code config** — check:
- `~/.claude/settings.json` exists and its contents
- `~/.claude/CLAUDE.md` exists and its contents
- `~/.claude/statusline.sh` exists

**Plugins** — read `~/.claude/plugins/installed_plugins.json` (or `enabledPlugins` in `~/.claude/settings.json`) to see what's currently enabled.

**Bundled skills** — for each entry in `skills.json` (next to this `SKILL.md`), check whether `~/.claude/skills/<name>/` exists.

### Phase 2: Present the plan

Show drew a categorized summary:

```
## Setup Plan

### Shell aliases (~/.bashrc)
- [x] claude-yolo (already configured)

### Claude Code config
- settings.json: will merge 2 new keys (statusLine, model)
- CLAUDE.md: will install (no existing file)
- statusline.sh: will install

### Plugins
- [ ] agent-browser (will enable)
- [x] skill-creator (already enabled)
- [ ] frontend-design (will enable)
- [ ] superpowers (will enable)

### Additional skills
- [x] some-skill (already installed)
- [ ] another-skill (will copy from skills/another-skill)
- [ ] third-skill (will clone from github:owner/repo)
```

**Wait for drew to confirm** before applying. He may want to skip parts.

### Phase 3: Apply

Work through each category. For anything that modifies existing files (bashrc, settings.json, CLAUDE.md), show the diff before applying.

#### Shell aliases

Append missing aliases to `~/.bashrc`. Don't duplicate. Current target:

```bash
alias claude-yolo='claude --dangerously-skip-permissions'
```

If drew already has a `claude-yolo` alias pointing somewhere else, ask before overwriting.

#### Statusline

```bash
cp <skill-dir>/references/statusline.sh ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh
```

The script reads JSON from stdin and needs `jq` and `git` on PATH. If either is missing, flag it but still install the script.

#### settings.json

Desired settings are in `references/settings.json`. **Merge, don't replace.**

Read both files yourself — existing `~/.claude/settings.json` and the desired `references/settings.json` — and produce the merged result directly. Do not use `jq` or any external tool; you have the JSON in front of you and can reason about it.

Merge rules:
1. For object-valued keys (`enabledPlugins`, `extraKnownMarketplaces`): add missing entries from the desired config, keep all existing entries intact
2. For scalar keys (`effortLevel`, `model`, `skipDangerousModePermissionPrompt`): set to desired value
3. For `statusLine`: set to desired value
4. Never remove keys that exist in current settings but aren't in desired

Show drew a diff and confirm before writing.

If no `~/.claude/settings.json` exists, just write the reference file directly.

#### CLAUDE.md

The desired global CLAUDE.md is in `references/claude-md.md`. Target: `~/.claude/CLAUDE.md`.

- If no `~/.claude/CLAUDE.md` exists: copy it in.
- If one exists: read both files, produce a merged version, present a diff of what would change from the existing file. Use judgment to merge intelligently (deduplicate equivalent rules, keep the more specific version when both cover the same topic, preserve custom content drew already has). Apply only after drew approves.

#### Plugins

Desired plugins (all enabled by default in `references/settings.json`):

| Plugin | Marketplace |
|---|---|
| `agent-browser` | `vercel-labs/agent-browser` |
| `skill-creator` | `anthropics/claude-plugins-official` |
| `frontend-design` | `anthropics/claude-plugins-official` |
| `superpowers` | `anthropics/claude-plugins-official` |

The marketplaces are already declared in `references/settings.json` under `extraKnownMarketplaces` (so the settings.json merge handles registration). For each plugin not yet installed, install it via Claude Code's `/plugin` system. If running from inside a Claude Code session, execute the commands directly. If not, tell drew which commands to run.

#### Additional skills

This is how drew extends his setup with skills beyond what Claude Code provides built-in.

Skills are declared in `skills.json` next to this `SKILL.md`. Each entry says where to get the skill and what to name it under `~/.claude/skills/`.

Schema:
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

Field reference:
- `name` (required) — directory name under `~/.claude/skills/`
- `type` — `"local"` or `"github"`
- `path` (local only) — path relative to this skill's directory
- `repo` (github only) — `owner/repo`
- `ref` (github only, optional) — branch/tag/sha, defaults to `main`
- `subdir` (github only, optional) — subdirectory inside the repo that contains the skill (omit for repos that *are* the skill at the root)

Install procedure for each entry:
1. If `~/.claude/skills/<name>/` already exists, ask drew before overwriting (offer skip / overwrite / overwrite-if-different).
2. For `type: "local"`: copy `<skill-dir>/<path>/` to `~/.claude/skills/<name>/`.
3. For `type: "github"`: do a shallow clone of `repo` at `ref` to a tempdir, then copy `subdir` (or the whole repo if no `subdir`) to `~/.claude/skills/<name>/`. Clean up the tempdir.
4. Verify the destination has a `SKILL.md` (otherwise it's not a valid skill — warn).

### Phase 4: Verify

Re-run the Phase 1 audit. Report any failures.

## Adding a new skill to drew's setup

When drew says "add skill X to my setup" or similar, edit `skills.json`:

- **Local skill (bundled in this repo):** drop the skill folder into `skills/` and add an entry with `type: "local"` and `path: "skills/<folder-name>"`.
- **GitHub skill:** add an entry with `type: "github"`, the `repo`, optional `ref`, and `subdir` if the skill lives in a subdirectory of the repo.

Then either re-run this skill to install just that addition, or copy/clone it manually. After updating `skills.json`, commit the change so future setups pick it up.

## Important notes

- This skill is Linux-first (drew's environment is Linux with bash). It does not assume macOS or zsh.
- Never overwrite existing config without showing drew what will change.
- If drew says to skip a section, skip it without complaint.
- The statusline needs `jq` and `git` to render; flag if either is missing.
- This skill does not install OS packages. If drew needs `jq`, `git`, or other CLIs, he installs them himself (or asks separately).
