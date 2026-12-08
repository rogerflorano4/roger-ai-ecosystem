# Deployment Runbook

**Status:** Template; no application deployed | **Date:** 2026-12-08

## Current status
No ROGER application has been built or deployed as part of this repository scaffold.

## Pre-deployment checklist
- [ ] MVP requirements and architecture approved.
- [ ] Hosting provider and account eligibility verified.
- [ ] Current pricing, free-tier limits and quotas checked.
- [ ] Data classification and access model reviewed.
- [ ] Secrets configured outside source control.
- [ ] Tests and quality checks completed.
- [ ] Backup/export and recovery plan documented.
- [ ] Deployment and rollback steps tested.

## Deployment record
| Field | Value |
|---|---|
| Release/version | TBD |
| Environment | TBD |
| Hosting provider | TBD |
| Deployment date | TBD |
| Commit SHA | TBD |
| Application URL | TBD |
| Smoke-test result | Not run |
| Rollback reference | TBD |

## Generic release procedure
1. Review changes and acceptance criteria.
2. Confirm target environment and configuration.
3. Verify secrets are stored by the host and absent from Git.
4. Deploy using provider-specific documented steps.
5. Run smoke tests on critical user journeys.
6. Check logs and persistence/integrations.
7. Record release commit, outcome and known limitations.
8. If critical checks fail, follow the documented rollback/recovery plan.

## Rollback plan
Provider-specific steps cannot be written until hosting and deployment are selected. Before first release, define rollback triggers, application restoration, data recovery, approval owner and verification steps.

Do not provision paid resources or change production data without explaining cost/impact and receiving explicit approval. Never call a deployment successful until the live application and critical flows are verified.
