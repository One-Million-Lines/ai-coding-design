# Requirements

Write a spec before the agent writes code. Keep it in the repo.

- Define the problem, users and scope.
- Set the deadline and budget. Rank features. List what you will skip in the first release.
- List features, business rules and expected behavior.
- Describe screens, user flows, error states and accessibility needs. Add design references.
- Give examples of valid and invalid inputs and expected outputs.
- Set measurable performance, reliability and cost targets.
- Write acceptance criteria for each feature.

Ask AI to find gaps and break the spec into small tasks. Approve the requirements. [Prototype the main flow](../design/README.md).

## What to check

- Walk through the product as a first-time and a returning user.
- Check empty, loading, error and cancelled states.
- Look for vague acceptance criteria, missing defaults and conflicting rules.

## Example prompts

- "Find every assumption you had to make. Which ones change product behavior?"
- "What should happen if the user clicks twice, loses connection or abandons a flow halfway?"
- "Find rules that need precise limits, units, time zones or rounding. Give concrete examples."
