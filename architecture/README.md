# Architecture

Keep it simple. Ask AI to draw the system and explain the trade-offs.

- Choose the stack, runtime, storage and hosting.
- Define frontend, backend, service and module boundaries.
- Design the data model, constraints, indexes and migrations.
- Define API contracts, versions and error responses.
- List third-party APIs, quotas and fallback behavior. Estimate the work to switch providers.
- Set cache expiry rules. Decide which jobs need a queue or schedule. Handle missed runs.
- Decide how state, concurrent writes, timeouts and retries work. Handle duplicate requests.
- Plan for load, failure and recovery.

Approve the design. Record major decisions and keep the architecture current.

## What to check

- Compare the diagram with the actual modules and their dependencies.
- Trace a real request from the interface to storage and back.
- Ask where state lives and how the system recovers after a partial failure.

## Example prompts

- "Draw the architecture from the current repo. Flag deviations from the approved design."
- "Simulate concurrent writes and a retry after a timeout. Where can data become inconsistent?"
- "Check whether old and new app versions can use the database during a migration."
