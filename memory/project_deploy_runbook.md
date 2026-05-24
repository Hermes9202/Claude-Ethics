---
name: Deploy Runbook
description: Step-by-step instructions for deploying each component — update whenever the deploy process changes
type: project
---

<!-- Fill this in during your first deployment. Claude should update it if the process changes. -->

## Frontend
<!-- e.g. Vercel, Netlify, S3 -->
- Platform:
- How to deploy: <!-- e.g. git push origin main triggers auto-deploy -->
- URL:
- Environment variables location:

## Backend / API
<!-- e.g. AWS ECS, Railway, Fly.io, Heroku -->
- Platform:
- How to deploy:
- URL:
- Environment variables location:

## Database
<!-- e.g. RDS, Supabase, PlanetScale -->
- Platform:
- How to connect: <!-- e.g. dBeaver, psql, web console -->
- Migrations: <!-- how schema changes are applied -->

## Background jobs / scripts
<!-- e.g. cron jobs, ECS tasks, GitHub Actions -->
- How to run manually:
- Schedule:
- Logs location:

## Post-deploy checks
<!-- What to verify after every deploy -->
- [ ] Health endpoint returns 200
- [ ] Login flow works
- [ ] Key feature works end-to-end

## What NOT to touch in production
<!-- List anything fragile or that requires care -->
-

**Why:** Deployment steps are easy to forget after compaction and mistakes here are hard to reverse.
**How to apply:** Read this before any deploy. Update it whenever a step changes.
