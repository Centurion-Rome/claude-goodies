# claude-goodies

A collection of goodies for [Claude Code](https://claude.com/claude-code): custom themes, recommended mods and other small extras.

## Contents

| Path | What |
|------|------|
| `themes/monokai.json` | Monokai color theme |
| `mods/cc-intelligent-ui.md` | CC Intelligent UI: answers rendered as typeset images (tables, math, charts) |
| `mods/flightdeck.md` | Flightdeck: live agent dashboard pane (context, cost, permissions, subagents) |
| `mods/plan-progress.md` | plan-progress: Claude's plan as live progress bars |

## Mods

Each file in `mods/` has a link, a description and install commands for the Claude Code CLI.

## Installing a theme

Claude Code loads custom themes from `~/.claude/themes/`.

1. Copy the theme JSON into that folder:

   ```sh
   # macOS / Linux
   mkdir -p ~/.claude/themes
   cp themes/monokai.json ~/.claude/themes/
   ```

   ```powershell
   # Windows (PowerShell)
   New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\themes"
   Copy-Item themes\monokai.json "$env:USERPROFILE\.claude\themes\"
   ```

2. In Claude Code, run `/theme` and pick the theme by its `name` (e.g. **Monokai**).

## Theme file format

```json
{
  "name": "Monokai",
  "base": "dark",
  "overrides": {
    "claude": "#66d9ef",
    "text": "#f8f8f2"
  }
}
```

- `name` – shown in the `/theme` picker
- `base` – built-in theme to start from (`dark` or `light`)
- `overrides` – color keys to replace; anything not listed falls back to `base`
