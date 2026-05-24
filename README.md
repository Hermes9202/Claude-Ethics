# Claude Ethics — Project Template

A reusable folder template that helps Claude Code work consistently across
conversation compactions, team members, and projects.

The core problem this solves: every time a Claude conversation compacts or a
new session starts, Claude loses context about how the project works, how to
deploy it, and how this specific user likes to collaborate. This template gives
Claude a persistent knowledge base that survives those resets.

---

## How to use

1. Copy this entire folder into the root of your new project
2. Run Claude Code from that directory — it will read `CLAUDE.md` automatically
3. Fill in the blanks:
   - `Tracking/project_info.csv` — your project details
   - `memory/project_status.md` — current state
   - `memory/project_deploy_runbook.md` — your deploy process
   - `Workflows/deploy.md` — step-by-step deploy commands
   - `Workflows/python_rules.md` — your Python executable path
   - `Workflows/git_rules.md` — your branch and commit conventions
4. As you work, Claude will update these files himself

---

## What's in here

```
CLAUDE.md                        ← Read by Claude on every session start.
│                                  Contains all working rules.
│
memory/
├── MEMORY.md                    ← Index of all memory files
├── project_status.md            ← What's done, what's next, blockers
├── project_deploy_runbook.md    ← How to deploy (narrative)
├── user_profile.md              ← Who the user is, how they work
├── feedback_confirm_before_changes.md
├── feedback_python_path.md
└── feedback_source_file_encoding.md
│
Tracking/
├── tasks.csv                    ← id, category, status, task, notes
├── changelog.csv                ← date, file, change_type, description
└── project_info.csv             ← tech stack, URLs, platform details
│
Workflows/
├── deploy.md                    ← Step-by-step deploy commands
├── python_rules.md              ← Python executable, environment, pinned packages
└── git_rules.md                 ← Branch strategy, commit style, rules
│
Reference/
├── Data Exports/                ← Local data files (gitignored)
├── Tools Used/tools.csv         ← Services and APIs in use
├── Logins/                      ← Credentials (gitignored — local only)
└── Testing/                     ← QA checklists, test data
```

---

## The key insight

`CLAUDE.md` is read by Claude Code at the start of every session — before any
conversation happens. Rules written there are always in scope, regardless of
how many times the conversation has compacted.

Memory files fill in the detail that changes over time. Together they mean
Claude wakes up each session knowing: the rules, the stack, the current
project state, and how this specific user likes to work.

---

## Contributing

This is an open-source template. If you improve it for your workflow, open a PR.
The goal is a starting point that works for any technical project — not one
specific stack or team.
