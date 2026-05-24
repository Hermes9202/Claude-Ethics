# Logins / Credentials

This folder is in `.gitignore` and must never be committed to git.

Store credentials here as plain text or CSV files for local reference only.

## Suggested format: credentials.csv

```
service,username,password_or_key,notes
AWS,your@email.com,,IAM console
Database,db_user,,RDS connection
Resend,,re_xxxxx,Transactional email API
Stripe/Paddle,,pk_live_xxxxx,Payments
```

## Never
- Commit this folder or any file in it
- Put credentials in source code files
- Share this folder contents over chat or email in plain text
