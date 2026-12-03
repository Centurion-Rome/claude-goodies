# Link

https://www.claudemod.com/mods/flightdeck

# Description

Live agent dashboard pane: context use, cost, rate-limit readings, an advisor timeline, and every permission check with its verdict. Subagents appear as cards or swimlanes. Observe-only: its hooks never deny, rewrite or delay a tool call, and it makes no network requests.

# Installation

Requires Claude Code 2.1.330+.

```sh
claude plugin marketplace add scasella/claude-flightdeck
claude plugin install flightdeck@claude-flightdeck
```

Then run `/flightdeck` inside Claude Code to open the pane.
