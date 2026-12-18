# Testing

Make AI turn the acceptance criteria into executable tests. Define expected results before implementation.

- Unit tests for business rules and edge cases.
- Integration tests for APIs, databases and dependencies.
- End-to-end tests for critical user journeys.
- Test invalid input, denied access, concurrent operations and failure recovery.
- Add regression tests for fixed bugs. Use repeatable test data.
- Check performance and accessibility against the requirements.
- Run the main flow on supported browsers, phones and desktops. Test keyboard access.
- Load test staging at expected peak traffic. Compare latency and errors with the spec.
- Ask a target user to complete a real task unaided. Record where they get stuck.
- For AI features, replay representative inputs. Track answer quality, latency and cost across model changes.

Review the assertions and coverage. Run all checks in CI. Demand actual test results, commands and known gaps.

## What to check

- Run a critical user journey yourself. Check the actual side effects and stored data.
- Check skipped tests, excessive mocks and assertions that barely verify behavior.
- Ask the agent to prove that a real regression causes a test failure.

## Example prompts

- "Temporarily break a critical rule in an isolated branch. Show the failing test, restore the code and rerun."
- "Find tests that would still pass if the feature returned an empty result. Strengthen them."
- "Run tests with existing data, a fresh database and slow or unavailable external services."
