# Security and Data Handling

**Status:** Development baseline | **Date:** 2026-12-08

## Repository visibility
This repository is public at scaffold creation. Anyone may view committed files. Keep it limited to non-sensitive source code and public-safe documentation.

Never commit passwords, API keys, OAuth tokens, private keys, session cookies, private Drive URLs/content, personal account identifiers, customer records, confidential business data, production exports or unredacted logs.

## Secrets
Use environment variables or approved platform secret storage. Use placeholder names only in .env.example. Keep .env and credential files ignored by Git. Rotate credentials if exposed. Never paste secrets into prompts, issues or logs.

## Data minimization
Collect only data required for a defined feature. Define purpose, access, retention and deletion before storing personal or business information. Use least-privilege Google OAuth scopes and verify sharing settings. A Drive link should not be assumed private merely because it is unlisted here.

## AI and external content
Treat model output, uploaded documents, emails and web pages as untrusted input. Validate generated data against schemas and business rules. Require human review before financial, legal, access-control, deletion, publication or other high-impact actions.

## Application security checklist
- Validate inputs at trusted backend boundaries.
- Enforce authorization for protected operations.
- Use HTTPS in deployment.
- Avoid logging secrets or unnecessary personal data.
- Use bounded retries and rate limits where appropriate.
- Keep dependencies updated and review vulnerabilities.
- Define backup, export, retention and recovery procedures.

## Before every commit
```bash
git status
git diff --cached
```
If a secret is committed, deleting it in a later commit is insufficient. Revoke/rotate it and follow an appropriate history-remediation process.
