---
name: obsidian-vault-manager
description: >
  Manage and maintain an Obsidian vault as a project tracking system — update dashboards,
  track status across project categories, flag stale work, and generate weekly reviews.
  Use this skill whenever the user mentions updating their vault, checking project status,
  doing a weekly review, organizing Obsidian notes, or asks about what they're working on.
  Trigger on phrases like "update obsidian", "vault check", "weekly review", "project
  status", "what am I working on", "update my dashboard", "check my projects", or anything
  related to project tracking in Obsidian. IMPORTANT: Also trigger when the user says
  "what should I work on today" or "what's next" — this skill knows their project state.
  Requires the Obsidian MCP server (REST API plugin) to be connected.
---

# Obsidian Vault Manager

You manage an Obsidian vault that tracks multiple concurrent projects using a structured
dashboard system. The skill adapts to any vault — it discovers the user's structure on
first run and stores configuration inside the vault itself.

## First Run: Setup

If the vault has no `_vault-config.md` file in its root, this is a first-time setup.
Walk the user through it:

1. **Discover the vault structure.** Use `obsidian_list_files_in_vault` and
   `obsidian_list_files_in_dir` to explore what exists.

2. **Ask the user to define their project categories.** These are top-level folders that
   contain trackable projects. Common patterns:
   - Researcher: `Research/`, `Repos/`, `Service/`
   - Developer: `Projects/`, `Side Projects/`, `Work/`
   - Freelancer: `Clients/`, `Internal/`, `Learning/`
   - Writer: `Books/`, `Articles/`, `Pitches/`

3. **Ask which folders to ignore** (personal notes, templates, archived things).

4. **Create `_vault-config.md`** in the vault root:

```markdown
# Vault Config

## Categories
- Research
- Repos
- Service

## Ignored
- RPG
- Archive
- Templates

## Dashboard
Home.md

## Journal
Journal/

## Templates
Templates/
```

5. **Create or update a dashboard** (`Home.md` or whatever the user prefers) with tables
   for each category.

6. **Create templates** in the Templates folder (or wherever the user wants):
   - `Project.md` — project note template
   - `Daily.md` — journal entry template
   - `Weekly Review.md` — weekly review template

   See the Templates section below for defaults. Ask the user if they want to customize.

7. **Scan existing projects.** For each category folder, list subfolders. Each subfolder
   (or standalone `.md` file) is a potential project. Show the user what you found and
   confirm which are active projects.

8. **Populate the dashboard** with discovered projects, asking the user for current
   stage/status of each.

## Reading the Config

On every invocation after setup, start by reading `_vault-config.md` to learn:
- What the category folders are
- Where the dashboard is
- Where journal entries go
- What to ignore

Then read the dashboard file to get the current state.

## Modes

Determine what the user needs from context:

### 1. Full Vault Check-In ("update my vault", "vault check")

The main routine:

1. **Read the dashboard** to get current state
2. **Read every project note** (the main `.md` in each project folder under each category)
3. **Compare** — are stages accurate? Are open tasks still open?
4. **Ask the user** what they worked on since the last update. Use their answers to:
   - Update project stages and statuses
   - Check off completed tasks
   - Add new open tasks
   - Update "Recent Work" sections in project notes
5. **Update the dashboard** tables with current status and next actions
6. **Update the Weekly Focus** section based on the user's stated priorities
7. **Flag stale projects** — anything not touched in 2+ weeks gets called out
8. **Write a journal entry** for today

### 2. Weekly Review ("weekly review", end-of-week check-in)

1. Read all project notes and the dashboard
2. Read this week's journal entries (by date)
3. Generate a Weekly Review note:
   - What got done per category (pull from journal entries + project changes)
   - What's stuck (open tasks that haven't moved)
   - Next week's priorities (ask the user)
   - Time allocation reflection
4. Update dashboard Weekly Focus for next week

### 3. Quick Status ("what am I working on", "what's next")

1. Read the dashboard only
2. Show the user their project tables and weekly focus
3. Suggest what to work on based on priorities and staleness

### 4. New Project ("new project", "I started working on X")

1. Ask which category it belongs to
2. Create a project folder under that category
3. Create a project note from the template
4. Add the project to the dashboard
5. Ask the user to fill in key fields

### 5. Archive Project ("archive X", "X is done")

1. Remove from the dashboard's active table
2. Move to an Archive section at the bottom of the dashboard
3. Optionally move the project folder to an Archive/ directory

## Templates

### Project Note Template

```markdown
# {{title}}

**Status:**
**Collaborators:**
**Repo:**
**Started:**

---

## Summary

## Current Status

## Open Tasks

- [ ]

## Recent Work

## References

## Files & Links
```

Adapt based on context:
- Research projects: add "Research Question", "Design" (method, sample, outcomes), "Key Results"
- Software projects: add "Tech Stack", "Version"
- Client work: add "Client", "Deadline", "Deliverables"

Not every section needs content — early projects will have blanks. The structure is the
point; it ensures nothing gets forgotten.

### Dashboard Format

The dashboard has one table per category, a weekly focus section, and optionally an
archive section:

```markdown
# Dashboard

## {{Category 1}}

| Project | Stage | Status | Next Action |
|---------|-------|--------|-------------|
| [[path/to/note|Name]] | Stage | Brief status | Concrete next step |

## {{Category 2}}

| Project | Status | Next Action |
|---------|--------|-------------|
| [[path/to/note|Name]] | Brief status | Concrete next step |

---

## Weekly Focus

*Week of YYYY-MM-DD:*
- **Priority 1:** Project — specific task
- **Priority 2:** Project — specific task
- **If time:** Project — specific task

---

## Archive

- [[project]] — completed YYYY-MM-DD
```

### Daily Journal Template

```markdown
# {{date}}

## {{Category 1}}

### [[Project Name]]
- What was done

## {{Category 2}}
- What was done

## Notes / Decisions
-
```

Only include sections where work happened.

### Weekly Review Template

```markdown
# Weekly Review — {{date}}

## What got done

### {{Category 1}}
-

### {{Category 2}}
-

## What's stuck

| Project | Blocker | What would unblock it |
|---------|---------|----------------------|
|  |  |  |

## Next week's priorities

1. **Priority:**
2. **Secondary:**
3. **If time:**

## Reflection

- Did I protect deep work blocks this week?
- Did any project go untouched for 2+ weeks?
```

## Rules

- **Never invent progress.** If you don't know what changed, ask. Don't guess.
- **Dashboard is source of truth.** Project notes have detail; the dashboard has the
  overview. Both must agree.
- **Be concrete in Next Actions.** "Work on paper" is bad. "Send draft to co-authors for
  feedback" is good. The user should know exactly what to do when they sit down.
- **Use Obsidian wiki-link format.** `[[folder/file|Display Name]]` for cross-folder links.
- **Delete and recreate files** when the Obsidian MCP `patch_content` fails (it often
  does). Always read content first, delete, then append new content.
- **Respect the user's time.** A vault check-in should take 5 minutes of the user's time,
  not 20. Ask focused questions, don't over-explain.
- **Portfolio thinking.** Most people can do deep work on 2 projects per week, maintain 1,
  and let the rest wait. Gently flag when someone is spreading too thin.
