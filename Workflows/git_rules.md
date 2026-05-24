# Git Rules

## Branches

- Main branch:  <!-- e.g. main -->
- Staging branch: <!-- if applicable -->
- Branch naming: <!-- e.g. feature/task-id-description -->

## Commit style

<!-- e.g. conventional commits, imperative mood, ticket prefix -->
-

Always include at the end of commit messages:
```
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

## Rules

- Never push without user confirmation
- Never force push to `main` or `master`
- Never use `--no-verify` to skip hooks — fix the hook failure instead
- Prefer creating a new commit over amending a published one
- Stage specific files by name — never `git add .` unless certain nothing sensitive is included

## Sensitive files — never commit

- `.env` files
- Files in `Reference/Logins/`
- Any file containing API keys, passwords, or tokens
- Private keys or certificates

## Pre-push checklist

- [ ] No secrets in staged files
- [ ] Commit message is clear and describes the why
- [ ] User has confirmed the push
