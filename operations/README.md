# Operations and maintenance

Assign someone to handle alerts, support and recovery before the first user arrives.

- Track successful tasks, errors, latency and cost per completed task. Set alert thresholds.
- Give each alert an owner and a recovery procedure. Define when to escalate.
- During an incident, record impact, limit damage, restore service and verify the user flow.
- Update affected users. Record the cause and add a regression test or prevention task.
- Review support tickets, usage, dependency updates and technical debt regularly.
- Feed recurring problems into [requirements](../requirements/README.md). Measure the result after each fix.

## What to check

- Have someone else follow the recovery instructions in staging. Time the result.
- Check that alerts still reach the current owner.
- Compare task completion before and after a release. Investigate unexpected drops.

## Example prompts

- "Group these anonymized tickets by failed task. Rank by impact and frequency."
- "Build a timeline from these redacted logs and releases. Label guesses clearly."
- "Which maintenance task would prevent the most repeat incidents? Show the evidence."
