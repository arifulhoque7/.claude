# .claude

Personal [Claude Code](https://code.claude.com) configuration.

## Files

- **`statusline.sh`** — two-line Nerd Font statusline. Line 1: model, version, session, effort (⚡), thinking (💡), workspace dir, git worktree, branch + staged/modified, PR badge (color by review state). Line 2: context-usage bar, token in/out, cost, duration, lines changed, rate limits with reset countdown.
- **`settings.json`** — Claude Code settings incl. the `statusLine` block wiring the script with `refreshInterval` (keeps rate-limit reset countdowns live when idle).

## Install

```sh
cp statusline.sh ~/.claude/statusline.sh && chmod +x ~/.claude/statusline.sh
# merge settings.json into ~/.claude/settings.json (at least the statusLine block)
```

Requires `jq`, `bc`, and a [Nerd Font](https://www.nerdfonts.com/) in your terminal for icons.

Statusline based on [itsrafsanjani/.claude](https://github.com/itsrafsanjani/.claude), extended with effort, thinking, PR, worktree, and rate-limit reset segments.
