# Obsidian Vault Manager

A Claude Code skill that turns your Obsidian vault into a project tracking system. It maintains a dashboard, tracks status across projects, flags stale work, and generates weekly reviews — all through natural language.

## What it does

| You say | It does |
|---------|---------|
| "update my vault" | Reads all projects, asks what changed, updates your dashboard and project notes |
| "weekly review" | Summarizes the week, identifies blockers, asks for next week's priorities |
| "what am I working on" | Shows your current project status and suggests what to focus on |
| "new project about X" | Creates a project folder, note from template, and adds it to the dashboard |

On first run, it walks you through a setup: discovers your vault structure, asks how you organize projects, creates a dashboard and templates, then adapts to your workflow.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Obsidian](https://obsidian.md/) with the [Local REST API plugin](https://github.com/coddingtonbear/obsidian-local-rest-api) installed and running
- The Obsidian MCP server connected to Claude Code

### Connecting Obsidian to Claude Code

1. Install the **Local REST API** community plugin in Obsidian
2. Enable it and note the API key from its settings
3. Add the Obsidian MCP server to your Claude Code config:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["-y", "obsidian-mcp"],
      "env": {
        "OBSIDIAN_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

## Installation

### Option A: Clone the repo

```bash
git clone https://github.com/hugosantanna/obsidian-vault-manager.git ~/.claude/skills/obsidian-vault-manager
```

### Option B: Manual

Copy `SKILL.md` to `~/.claude/skills/obsidian-vault-manager/SKILL.md`.

## How it works

### Setup (first run)

The first time you say "update my vault", the skill:

1. Scans your vault to understand its structure
2. Asks you to define project categories (e.g., `Research/`, `Projects/`, `Clients/`)
3. Creates a `_vault-config.md` in your vault root (tells the skill where things are)
4. Creates a dashboard (`Home.md`) with tables for each category
5. Creates templates for project notes, daily journals, and weekly reviews
6. Discovers existing projects and populates the dashboard

### Daily use

After setup, just talk to Claude naturally:

- **"Update my vault"** — the main routine. Reads everything, asks what changed, updates dashboard + project notes + writes a journal entry.
- **"What should I work on today?"** — reads your dashboard and weekly priorities, suggests focus areas.
- **"I finished the client proposal"** — updates that project's status, checks off tasks, updates the dashboard.
- **"New project: build a CLI tool for data cleaning"** — creates the folder, note, and dashboard entry.

### Weekly

- **"Weekly review"** — pulls from your journal entries, summarizes progress, identifies stuck projects, generates a review note, asks for next week's priorities.

## Vault structure it creates

```
your-vault/
├── _vault-config.md          <- Skill configuration
├── Home.md                    <- Project dashboard
├── Journal/
│   ├── 2026-03-07.md
│   └── 2026-03-14.md
├── Templates/
│   ├── Project.md
│   ├── Daily.md
│   └── Weekly Review.md
├── Research/                  <- Your category
│   ├── Project A/
│   │   └── Project A.md      <- Uniform project note
│   └── Project B/
│       └── Project B.md
├── Clients/                   <- Another category
│   └── Client X/
│       └── Client X.md
└── Archive/                   <- Completed projects
```

You define the categories. The skill adapts.

## Project note format

Every project note follows a uniform template so you never forget what to track:

```markdown
# Project Title

**Status:**
**Collaborators:**
**Repo:**
**Started:**

---

## Summary
## Current Status
## Open Tasks
- [ ] ...
## Recent Work
## References
## Files & Links
```

The skill adds domain-specific sections based on context (research projects get "Design" and "Key Results"; software gets "Tech Stack"; client work gets "Deadline" and "Deliverables").

## Philosophy

This skill is built around a few ideas from how productive researchers and makers manage multiple projects:

- **Dashboard as source of truth.** One page that shows everything at a glance — status, next action, priorities. If it's not on the dashboard, it's invisible.
- **Uniform project notes.** Every project looks the same. When you open any project after 3 weeks away, the structure tells you where you left off.
- **Portfolio thinking.** You can do deep work on 2 projects per week, maintain 1, and let the rest wait. The skill gently flags when you're spreading too thin.
- **Weekly reviews.** The one habit that holds multi-project work together. 20 minutes every Friday to reflect, reprioritize, and update.
- **Never invent progress.** The skill always asks you what changed — it never guesses.

## License

MIT
