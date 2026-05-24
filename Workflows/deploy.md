# Deploy Workflow

<!-- Fill this in during your first deployment session. -->
<!-- Claude should update this file if the deployment process changes. -->

## Before deploying — always check
- [ ] All tests pass locally
- [ ] No uncommitted changes that shouldn't go out
- [ ] User has confirmed the deploy

## Frontend deploy
```
# Steps to deploy frontend
```

Environment variables managed at: <!-- e.g. Vercel dashboard, .env.local -->

## Backend / API deploy
```
# Steps to deploy backend
# e.g. docker build → push to ECR → update ECS service
```

Environment variables managed at: <!-- e.g. ECS task definition, Railway dashboard -->

## After deploying — verify
- [ ] Health check URL returns 200
- [ ] Auth flow works
- [ ] Key feature works end-to-end
- [ ] No error spike in monitoring

## Rollback
```
# How to roll back if something goes wrong
```

## Notes
<!-- Anything fragile, order-dependent, or non-obvious about the deploy -->
