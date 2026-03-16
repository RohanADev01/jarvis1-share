# JARVIS - AI Task Management for Claude Code

A personal AI productivity assistant that runs entirely in your terminal. No apps, no servers, no databases — just markdown files and [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

JARVIS helps you:
- Plan your day with a morning standup
- Track tasks with deadlines and priorities
- Review your day and carry forward incomplete work
- Spot patterns in your productivity over time
- Optionally pull in Linear tickets for a unified work view

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed (`npm install -g @anthropic-ai/claude-code`)
- An Anthropic API key configured for Claude Code

## Setup

1. **Clone this repo:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/jarvis.git
   cd jarvis
   ```

2. **Personalize your config:**
   Edit `tasks/config.md` with your role and preferences.

3. **Add your recurring tasks:**
   Edit `tasks/recurring.md` with tasks you do daily/weekly.

4. **Start using JARVIS:**
   ```bash
   claude
   ```
   Then type `/jarvis` to open your dashboard.

## Slash Commands

| Command | What it does |
|---------|-------------|
| `/jarvis` | Open the full dashboard — see tasks, priorities, Linear tickets |
| `/standup` | Quick morning standup — yesterday's recap + today's plan |
| `/eod` | End of day review — mark tasks done, generate summary, plan tomorrow |
| `/add <task>` | Quick-add a task (e.g., `/add fix login bug by Friday`) |
| `/week` | Weekly review — completion rates, patterns, suggestions |
| `/learn <pattern>` | Teach JARVIS a preference (e.g., `/learn I do code reviews first thing`) |

## How It Works

JARVIS is powered by a `CLAUDE.md` file that tells Claude Code how to behave as a task manager, plus custom slash commands in `.claude/commands/`. All your task data is stored as plain markdown in the `tasks/` directory.

```
jarvis/
  CLAUDE.md                    # System instructions (the "brain")
  .claude/commands/            # Slash commands
    jarvis.md, standup.md, eod.md, add.md, week.md, learn.md
  tasks/
    recurring.md               # Repeating tasks
    backlog.md                 # Unscheduled tasks and ideas
    config.md                  # Your preferences
    2026/                      # Auto-created year folders
      W12/                     # Auto-created week folders
        2026-03-16.md          # Daily task files
        weekly-summary.md
```

Daily files are created automatically when you run `/standup` or `/jarvis`. They pull in your recurring tasks and any carried-forward items from the previous day.

## Linear Integration (Optional)

JARVIS can pull your assigned Linear tickets into the dashboard for a unified view of all your work.

To enable it:
1. Set up the [Linear MCP server](https://github.com/anthropics/linear-mcp-server) for Claude Code
2. That's it — JARVIS will automatically detect it and show your tickets

## Task Format

```markdown
- [ ] Task description                          # To do
- [x] Completed task                            # Done
- [~] Partially done (note progress %)          # In progress
- [>] Moved to tomorrow                         # Deferred

# Tags
- [deadline: 2026-03-20]                        # Has a deadline
- [recurring]                                    # From recurring.md
- [blocked]                                      # Blocked
- [quick]                                        # Takes < 15 min
```

## Tips

- **Be casual** — say "done with PRs" instead of formally checking off tasks
- **Use `/add`** for quick captures — `/add backlog: investigate caching`
- **Run `/eod` daily** — it builds your history and makes weekly reviews useful
- **Teach it** — `/learn I prefer to batch meetings on Tuesdays`

## License

MIT
