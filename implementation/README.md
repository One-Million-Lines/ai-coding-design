# Implementation

Use the [AI workflow](../ai-workflow/README.md). Give the agent the goal, constraints and acceptance criteria.

- Keep project instructions in `AGENTS.md`. Include conventions, structure and build/test commands.
- Use one Git branch per task. Ask for a plan before large changes.
- Reuse existing code. Verify dependencies and licenses. Lock versions.
- Generate code, tests, migrations and docs together.
- Run the build, formatter, linter and type checker. Fix failures.
- Review the diff for correctness, readability and compatibility. Use a fresh agent for review.
- Reproduce bugs with a failing test. Ask the agent to trace the cause, fix it and rerun the test.
- Keep refactors and dependency upgrades in separate changes. Check callers and read migration notes.

A task can be this simple.

> Read the repo. Implement the requirement. Run the checks. Show the changes and remaining issues.

## What to check

- Review the Git diff for unrelated changes and duplicated logic.
- Exercise the feature through its real entry point. Verify the result and any saved data.
- Ask the agent to flag placeholders, unused code and unchecked errors.

## Example prompts

- "Trace each requirement to the actual code path. Find any feature that was built but never wired up."
- "Review this diff for hidden side effects and broken compatibility. Give file and line references."
- "Find hardcoded values, dummy data and silently swallowed errors in production paths."
