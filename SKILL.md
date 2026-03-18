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
dashboard system with a stage pipeline, WIP limits, and throughput tracking. The skill
adapts to any vault — it discovers the user's structure on first run and stores
configuration inside the vault itself.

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

4. **Ask for WIP limits per category.** Suggest defaults: 3 Active per category, 5 Active
   total across all categories. These cap how many projects can be in the Active stage
   simultaneously.

5. **Create `_vault-config.md`** in the vault root:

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

## Stage Pipeline
Backlog → Active → Blocked → Review → Done

## WIP Limits
- Research: 2
- Repos: 2
- Service: 2
- Total Active: 5
```

6. **Create or update a dashboard** (`Home.md` or whatever the user prefers) with tables
   for each category.

7. **Create templates** in the Templates folder (or wherever the user wants):
   - `Project.md` — project note template
   - `Daily.md` — journal entry template
   - `Weekly Review.md` — weekly review template

   See the Templates section below for defaults. Ask the user if they want to customize.

8. **Scan existing projects.** For each category folder, list `.md` files. Each file is a
   project (flat structure, no subfolders). Show the user what you found and confirm
   which are active projects.

9. **Populate the dashboard** with discovered projects, asking the user for current
   stage and status of each. Enforce WIP limits during this step — if the user tries to
   mark more projects as Active than the limit allows, force them to choose which ones
   stay in Backlog.

## Reading the Config

On every invocation after setup, start by reading `_vault-config.md` to learn:
- What the category folders are
- Where the dashboard is
- Where the General Kanban is (if it exists)
- Where journal entries go
- What to ignore
- The stage pipeline and WIP limits

Then read the dashboard file AND the General Kanban file to get the current state.

## General Kanban Sync

The vault may have a `General Kanban.md` file (Obsidian Kanban plugin format) that mirrors
the dashboard as a visual board. **Every time the dashboard is updated, the General Kanban
must also be updated to match.**

### Kanban Format

The General Kanban uses Obsidian's kanban plugin syntax:

```markdown
---

kanban-plugin: board

---

## Backlog

- [ ] [[path/to/note|Name]] — Brief status #category

## Active

- [ ] [[path/to/note|Name]] — Brief status #category

## Blocked

- [ ] [[path/to/note|Name]] — Blocker description #category

## Review

- [ ] [[path/to/note|Name]] — Brief status #category

## Done

- [x] [[path/to/note|Name]] — Completion note #category


%% kanban:settings
```
{"kanban-plugin":"board","lane-width":270,"show-checkboxes":true}
```
%%
```

### Sync Rules

1. **Dashboard is source of truth.** The kanban mirrors it, not the other way around.
2. **Every project on the dashboard appears on the kanban** in the matching lane (stage).
3. **Use `#category` tags** (lowercase) on each card: `#research`, `#repos`, `#service`.
4. **Done items use `- [x]`**, all others use `- [ ]`.
5. **Card text = project link + brief status.** Pull the Status column from the dashboard,
   abbreviated to fit a kanban card (~60 chars max).
6. **Preserve kanban settings block** (`%% kanban:settings ... %%`) exactly as-is at the
   end of the file. Read it before rewriting and put it back unchanged.
7. **General Kanban is RESEARCH ONLY.** Do not put Service, Repos, or other categories on
   it. Those appear only on the Dashboard. The kanban is the researcher's board view of
   their active research portfolio.
8. **On first run setup**, if `General Kanban.md` exists, add its path to `_vault-config.md`
   under a `## Kanban` heading. If it doesn't exist, ask the user if they want one created.

## Stage Pipeline

Every project is in exactly one stage:

| Stage | Meaning |
|-------|---------|
| **Backlog** | Defined but not being worked on. No WIP slot consumed. |
| **Active** | Currently being worked on. Consumes a WIP slot. |
| **Blocked** | Cannot progress. Requires a `Blocker:` field. Consumes a WIP slot. |
| **Review** | Work done, awaiting review/feedback/revision. Consumes a WIP slot. |
| **Done** | Completed. Freed WIP slot. Can be archived. |

**WIP enforcement:** Before moving any project to Active, Blocked, or Review, count
current projects in those stages for that category and across all categories. If either
limit is exceeded, tell the user which projects they must move to Backlog or Done first.

**Blocked projects require a `Blocker:` field** in the project note. If missing, prompt
the user to define the blocker before allowing the stage change.

## Modes

Determine what the user needs from context:

### 1. Full Vault Check-In ("update my vault", "vault check")

The main routine:

1. **Read the dashboard** to get current state
2. **Surface blockers FIRST.** Show all projects in `Blocked` stage with their blockers.
   Ask if any have been resolved. If yes, move them to Active or Review.
3. **Ask the user** what they worked on since the last update. Use their answers to:
   - Update project stages on the dashboard (enforce WIP limits on stage changes)
   - Append a new journal entry to each project note that had work done
   - Each entry: date, what was done, what's next
6. **Update the dashboard** tables with current status and next actions
7. **Sync the General Kanban** to match the dashboard (research projects only)
8. **Update the Weekly Focus** section based on the user's stated priorities
9. **Flag stale projects** — anything not touched in 2+ weeks gets called out
10. **Pull system:** If any project moved to Done, suggest the highest-priority Backlog
   item to pull into Active (respecting WIP limits). Show the suggestion and let the
   user confirm.
11. **Write a journal entry** for today

### 2. Weekly Review ("weekly review", end-of-week check-in)

1. Read all project notes and the dashboard
2. Read this week's journal entries (by date)
3. Generate a Weekly Review note:
   - **Throughput:** Count projects completed this week, tasks checked off, journal
     entry days logged
   - **Cycle time:** For projects completed this week, compute days from Active to Done.
     Show average cycle time across all completed projects (all-time).
   - What got done per category (pull from journal entries + project changes)
   - What's blocked (list all Blocked projects with blockers and days blocked)
   - What's stuck (open tasks that haven't moved, Active projects with no recent work)
   - Next week's priorities (ask the user)
   - Time allocation reflection
4. Update dashboard Weekly Focus for next week
5. **Sync the General Kanban** to match the dashboard (research projects only)
6. **Pull system:** If WIP slots are open, suggest Backlog items to pull in

### 3. Quick Status ("what am I working on", "what's next")

1. Read the dashboard only
2. **Show blockers first** — any Blocked projects with their blockers
3. Show the user their project tables and weekly focus
4. Suggest what to work on based on priorities, staleness, and days-in-stage

### 4. New Project ("new project", "I started working on X")

1. Ask which category it belongs to
2. **Check WIP limits.** If the user wants it Active and the limit is hit, show current
   Active projects and force them to move one to Backlog or Done before proceeding.
3. Create a project note as a flat file in the category folder: `{{Category}}/{{Project Name}}.md`
   — NO subfolders. Each project is a single `.md` file directly in the category folder.
4. Add the project to the dashboard
7. **If Research category:** sync the General Kanban to include the new project
8. Ask the user to fill in key fields

### 5. Archive Project ("archive X", "X is done")

1. Move to Done stage on the dashboard
2. Remove from the dashboard's active table
3. Move to an Archive section at the bottom of the dashboard
4. **If Research category:** sync the General Kanban (move to Done lane)
5. Optionally move the project folder to an Archive/ directory
6. **Pull system:** Suggest the highest-priority Backlog item to pull into Active,
   respecting WIP limits. Let the user confirm or decline.

## Templates

### Project Note Template (Journal Format)

Research project notes are **simple journals** — reverse-chronological date entries
recording what was done and what to do next. The General Kanban provides the visual
overview; the project note is just the work log.

```markdown
# {{title}}

**Collaborators:**
**Repo:**
**Started:** {{date}}

---

## Journal

### {{date}}

**Done:**
-

**Next:**
-
```

**Journal rules:**
- **Reverse chronological order: newest entry FIRST, oldest LAST.** This is critical.
  `append_content` adds to the bottom, so you CANNOT use it for journal entries.
  Instead: read the full file, find the `## Journal` heading, insert the new entry
  immediately after it (before existing entries), then delete and recreate the file.
- Each entry has `**Done:**` and `**Next:**` sections — nothing else required
- Keep entries concise (3-5 bullets max per section)
- Stage tracking lives on the Dashboard and General Kanban, NOT in the project note
- Do not add Research Question / Design / Key Results sections — that detail lives in
  the actual paper repo (CLAUDE.md, research specs, strategy memos), not in Obsidian
- References, file links, and other metadata are optional — add only if useful

For **software/service projects**, the same journal format applies. The only difference
is the context of the entries.

### Dashboard Format

The dashboard has a Blocked callout at the top (if any projects are blocked), one table
per category with Stage and Days-in-Stage columns, a weekly focus section, and an archive:

```markdown
# Dashboard

> [!warning] Blocked
> | Project | Blocker | Days Blocked |
> |---------|---------|--------------|
> | [[path/to/note|Name]] | Description of blocker | N |

## {{Category 1}} (Active: N/limit)

| Project | Stage | Days in Stage | Status | Next Action |
|---------|-------|---------------|--------|-------------|
| [[path/to/note|Name]] | Active | 5 | Brief status | Concrete next step |

## {{Category 2}} (Active: N/limit)

| Project | Stage | Days in Stage | Status | Next Action |
|---------|-------|---------------|--------|-------------|
| [[path/to/note|Name]] | Review | 2 | Brief status | Concrete next step |

---

## Weekly Focus

*Week of YYYY-MM-DD:*
- **Priority 1:** Project — specific task
- **Priority 2:** Project — specific task
- **If time:** Project — specific task

---

## Archive

- [[project]] — completed YYYY-MM-DD (cycle time: N days)
```

**Dashboard rules:**
- The Blocked callout only appears when there are blocked projects. Remove it when none.
- Each category header shows `(Active: N/limit)` using the WIP limit from config.
- `Days in Stage` counts calendar days since the last stage transition (from Stage History).
- Sort tables: Blocked first, then Active, then Review, then Backlog, then Done.
- Backlog projects can be listed or kept in a collapsed section if there are many.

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

## Tomorrow's Intent
- **One thing that would make tomorrow a success:**
```

Only include category/project sections where work happened. The Tomorrow's Intent section
is always present — it forces the user to commit to one concrete outcome for the next day.

### Weekly Review Template

```markdown
# Weekly Review — {{date}}

## Throughput
- **Projects completed:** N
- **Tasks checked off:** N
- **Journal days logged:** N/7
- **Avg cycle time (all-time):** N days

## Blockers

| Project | Blocker | Days Blocked | What would unblock it |
|---------|---------|--------------|----------------------|
|  |  |  |  |

## What got done

### {{Category 1}}
-

### {{Category 2}}
-

## What's stuck
- Projects with no movement in 2+ weeks

## Next week's priorities

1. **Priority:**
2. **Secondary:**
3. **If time:**

## WIP Check
- Active slots used: N/limit
- Should anything move to Backlog?

## Reflection

- Did I protect deep work blocks this week?
- Did any project go untouched for 2+ weeks?
- Is anything blocked that I'm not addressing?
```

## Rules

- **Never invent progress.** If you don't know what changed, ask. Don't guess.
- **Dashboard is source of truth.** Project notes have detail; the dashboard has the
  overview. Both must agree.
- **Blockers surface first.** Every check-in, every status query — show blocked projects
  before anything else. Don't let blockers hide.
- **WIP limits are hard limits.** Don't let the user bypass them without explicitly
  moving something out. This is the core discipline.
- **Stage transitions are always timestamped.** Every stage change gets a line in the
  project note's Stage History. This is how cycle time is computed.
- **Be concrete in Next Actions.** "Work on paper" is bad. "Send draft to co-authors for
  feedback" is good. The user should know exactly what to do when they sit down.
- **Use Obsidian wiki-link format.** `[[folder/file|Display Name]]` for cross-folder links.
- **Delete and recreate files** when the Obsidian MCP `patch_content` fails (it often
  does). Always read content first, delete, then append new content.
- **Respect the user's time.** A vault check-in should take 5 minutes of the user's time,
  not 20. Ask focused questions, don't over-explain.
- **Pull system on completion.** Whenever a WIP slot opens (project moves to Done or
  Archive), suggest what to pull from Backlog. The user always confirms.
- **Portfolio thinking.** Most people can do deep work on 2 projects per week, maintain 1,
  and let the rest wait. WIP limits enforce this; use them to gently push back when
  someone is spreading too thin.
