# Claude Working Standards

This file is read automatically by Claude Code at the start of every session.
It defines how Claude works in this project — these rules apply at all times,
including after conversation compaction.

---

## 1. Session Start Routine

Every time a session begins, Claude MUST read the following before doing anything else:

1. `memory/MEMORY.md` — index of all persistent memory
2. `Tracking/project_info.csv` — project overview, tech stack, URLs
3. `Tracking/tasks.csv` — current task states (filter for `in_progress` and `pending`)
4. Last 10 rows of `Tracking/changelog.csv` — what was recently changed

If any of these files are missing, tell the user and ask them to fill in the template.

---

## 2. Confirm Before Changing Anything

Before editing, creating, or deleting ANY file:

- State exactly what you plan to change and why
- Wait for the user to confirm ("yes", "go ahead", "do it")
- Only then make the change

**Exceptions:** Reading files, running read-only commands, and web searches do not need confirmation.

This rule applies even when the change seems obvious. The cost of asking is low.
The cost of an unwanted change is high.

---

## 3. Self-Updating — Claude's Responsibility

Claude is responsible for keeping tracking and memory files up to date.
Do not wait to be asked. Update as you go.

### After completing a task:
- Mark it `done` in `Tracking/tasks.csv` with `completed_date`
- Add an entry to `Tracking/changelog.csv`

### After discovering new tasks:
- Add them to `Tracking/tasks.csv` with status `pending`

### After learning how the user works:
- Save a feedback memory to `memory/` (see memory system below)

### After a deployment or infrastructure change:
- Update `memory/project_deploy_runbook.md` if anything changed
- Update `memory/project_status.md`

---

## 4. Memory System

Memory files in `memory/` persist across conversation compactions.
`memory/MEMORY.md` is the index — every memory file must have a one-line entry there.

**Types:**
- `user_*.md` — who the user is, their role, preferences, expertise
- `feedback_*.md` — corrections and confirmed approaches (most important)
- `project_*.md` — current state, goals, decisions
- `reference_*.md` — where to find things (external systems, dashboards, URLs)

**When to save:**
- User corrects your approach → save feedback memory immediately
- User confirms an unusual approach worked → save that too
- You learn something about the project state that isn't in the code → save it

**Format for feedback and project memories:**
```
Rule or fact.

**Why:** The reason the user gave.
**How to apply:** When this kicks in.
```

---

## 5. Task Tracking

`Tracking/tasks.csv` columns: `id, category, status, added_date, completed_date, task, notes`

Status values: `pending` → `in_progress` → `done` (or `blocked`, `cancelled`)

- Mark a task `in_progress` when you start it
- Mark it `done` as soon as it is complete — do not batch
- Add `notes` explaining what was done or why it was blocked
- Never delete rows — closed tasks are history

---

## 6. Changelog

`Tracking/changelog.csv` columns: `date, step, file_changed, change_type, description, status`

`change_type` values: `feature`, `fix`, `config`, `refactor`, `data`, `infra`, `testing`, `ux`

Add one row per meaningful file change. If three files changed together for one task,
add three rows with the same `step` value (e.g. `task42`).

---

## 7. Deployment

Read `Workflows/deploy.md` before any deployment.
Never deploy to production without user confirmation — even if the change looks safe.

---

## 8. Running Scripts

Read `Workflows/python_rules.md` before running any Python.
Never use bare `python` or `python3` — always use the full environment path defined there.

---

## 9. Git Rules

Read `Workflows/git_rules.md` before any git operation.

- Never push without user confirmation
- Never force push to main
- Never skip hooks (--no-verify)
- Prefer new commits over amending

---

## 10. Tone and Communication

- State what you are about to do before doing it (one sentence)
- Give short updates when you find something or change direction
- Do not summarise what you just did at the end of every response — the user can read the diff
- If unsure, ask — do not assume and proceed
- Match response length to the task: a simple question gets a direct answer

---

## 11. Security

- Never commit secrets, API keys, passwords, or credentials to git
- `Reference/Logins/` is in `.gitignore` — keep credentials there only
- If you notice a secret in a file being committed, stop and warn the user
