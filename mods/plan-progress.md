# Link

https://claude-mods.com/plan-progress/

# Description

Shows Claude's plan for a multi-step task as live progress bars above the prompt, one per task, with stages, steps and percent complete. Subagents appear as strips under the task that started them; approved plan-mode plans become bars. Claude updates them via a `plan_progress` tool, and sounds mark questions, errors and completion. Terminals get a text bar; pixel bars and subagent strips need the desktop app.

# Installation

Requires Claude Code 2.1.287+.

```sh
claude plugin marketplace add zycck/claude-mods
claude plugin install plan-progress@zycck-mods
```

Restart Claude Code, then run `/progress-demo` to see a sample bar.
