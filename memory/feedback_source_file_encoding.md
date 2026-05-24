---
name: Source File Encoding
description: How to safely edit source files without corrupting UTF-8 encoding
type: feedback
---

Never use PowerShell `Get-Content` / `Set-Content` to read or write source files. Always use the Edit tool or Python with explicit `encoding="utf-8"`.

**Why:** PowerShell defaults to UTF-16 LE with BOM, which silently corrupts source files — especially those containing non-ASCII characters (£, é, etc.). The corruption isn't always visible immediately but causes runtime errors.

**How to apply:** For any file edit: use Claude's Edit tool. For bulk file operations via script: use Python with `open(path, encoding="utf-8")`. Commit before running any bulk operation so changes are reversible.
