# Production readiness

Give this checklist to the agent with the release commit, spec and staging URL.

> Audit every item below. Run checks on staging with test accounts and synthetic data. Use existing evidence for production. Report PASS, FAIL, UNKNOWN or N/A per item. Cite the command, report or observation. Redact secrets. List blockers first. Stop before deployment.

- [ ] Match the staged build to the commit. Review CI results, skipped tests and security findings.
- [ ] Complete the main user journey from a clean start. Verify the saved result after reload.
- [ ] Check supported devices, accessibility and performance against acceptance criteria.
- [ ] Verify permissions with separate test accounts. Check recovery and session expiry.
- [ ] Check secrets, logs and environment isolation. Confirm staging uses test integrations.
- [ ] Verify migrations on data from the previous version. Check retries and duplicate requests.
- [ ] Review evidence of a backup restore and rollback. Can the previous build read the migrated data?
- [ ] Verify domain, TLS, alerts, cost limits and the release owner.
- [ ] Confirm onboarding, support, success metrics and conditions for stopping the rollout.

## What to check

- Require evidence from this release. Flag stale reports and untested assumptions.
- Resolve blockers. Assign an owner to each remaining risk.
- A human decides whether to [launch](../launch/README.md).

## Example prompts

- "Which passing checks used mocks where the live app calls a real service?"
- "Justify every N/A. Give one verification step for each UNKNOWN."
- "Compare this commit with the last release. Which changes could make rollback unsafe?"
