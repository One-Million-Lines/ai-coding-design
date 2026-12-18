# Delivery

Ask AI to automate the path from a clean checkout to production.

- Choose your hosting and database in [Infrastructure](../infrastructure/README.md).
- Generate setup instructions, build scripts and CI/CD.
- Connect the repo to your host or CI pipeline. Run checks on pull requests. Deploy the candidate to staging.
- Separate development, staging and production. Version infrastructure and configuration.
- Set environment variables and secrets. Configure the domain, DNS and TLS.
- Gate releases on passing tests and security scans.
- Tag the build with its commit. Write release notes. Verify migrations, backups and rollback.
- Put risky changes behind feature flags. Test both settings. Assign a removal date.
- Smoke test in staging and after deployment.
- Add structured logs, health checks, metrics and alerts.
- Monitor errors, latency and cost. Patch dependencies. Test data restoration.

Run the [production checklist](../production-ready/README.md) before [launch](../launch/README.md). Keep a short recovery runbook.

## What to check

- Start the app from a clean checkout using only the documented setup.
- Verify that staging and production use the same tested release artifact.
- Test backup restoration and rollback in staging. Check that alerts reach someone.

## Example prompts

- "Build from a clean checkout with only documented configuration. Find hidden local dependencies."
- "Simulate a failed migration on disposable data. Recover it and verify data consistency."
- "Trigger a test error in staging. Trace it through logs, metrics and the delivered alert."
