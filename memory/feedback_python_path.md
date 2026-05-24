---
name: Python Path
description: Which Python executable to use — never use bare python or python3
type: feedback
---

Always use the full path to the project's Python executable. Never use bare `python` or `python3`.

**Why:** On many machines `python` and `python3` are not in PATH, or point to the wrong environment. Using the full path ensures the correct packages and version are always used.

**How to apply:** Before running any Python command, check `Workflows/python_rules.md` for the correct executable path on this machine. Update that file if the environment changes.
