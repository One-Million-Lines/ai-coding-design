# Delivery

Ask AI to automate the path from a clean checkout to production.

- Choose your hosting and database in [Infrastructure](../infrastructure/README.md).
- Generate setup instructions, build scripts and CI/CD.
- Connect the Git repo to your host or CI pipeline. Run checks on pull requests. Deploy approved releases.
- Separate development, staging and production. Version infrastructure and configuration.
- Set environment variables and secrets. Configure the domain, DNS and TLS.
- Gate releases on passing tests and security scans.
- Version release artifacts. Verify migrations, backups and rollback.
- Smoke test in staging and after deployment.
- Add structured logs, health checks, metrics and alerts.
- Monitor errors, latency and cost. Patch dependencies. Test data restoration.

Approve releases. Keep a short runbook for failures and recovery.

## What to check

- Start the app from a clean checkout using only the documented setup.
- Verify that staging and production use the same tested release artifact.
- Test backup restoration and rollback in staging. Check that alerts reach someone.

## Example prompts

- "Build from a clean checkout with only documented configuration. Find hidden local dependencies."
- "Simulate a failed migration on disposable data. Recover it and verify data consistency."
- "Trigger a test error in staging. Trace it through logs, metrics and the delivered alert."
