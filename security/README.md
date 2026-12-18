# Security

Ask AI to identify assets, trust boundaries and attack paths before implementation.

- Use proven auth and crypto. Enforce permissions on the server for every protected action.
- Isolate data by user or tenant. Validate inputs, parameterize queries and encode outputs.
- Apply rate limits. Keep secrets out of code, prompts and logs.
- Encrypt sensitive data in transit and at rest. Set retention rules. Use synthetic test data.
- Review [data collection and deletion](../data/README.md). Audit access changes and exports. Redact sensitive values.
- Test single-use, expiring recovery links. Practice rotating and revoking service keys in staging. [Account recovery](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) and [secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).
- Restrict agent file, tool and network access. Treat external content as untrusted.
- Scan code, dependencies and secrets. Fix findings and review sensitive paths yourself.

Use [OWASP ASVS](https://asvs.owasp.org/) for web apps and [Secure Coding with AI](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html) for coding agents.

## What to check

- Use two test accounts. Try reading and changing each other's private records through direct API calls. Verify denial.
- Test expired sessions and restricted roles. Inspect logs and error responses for leaked data.
- Check scan results and review the agent's actual permissions.

## Example prompts

- "List protected endpoints and their server-side authorization checks. Prove access is denied with tests."
- "Trace untrusted input into SQL, HTML, file paths and shell commands. Show each security control."
- "What could a malicious instruction in an issue or fetched document trigger with your current permissions?"
