# AI workflow

Give the agent one outcome, a boundary and a way to prove success.

1. In an empty repo, start with the spec. Have the agent propose the smallest runnable feature.
2. Keep conventions, commands and limits in `AGENTS.md`. Ask the agent to read it.
3. In a large repo, trace the entry point, callers and tests first. Agree on the files in scope.
4. Commit a working baseline. Give parallel agents separate worktrees and distinct tasks.
5. Review the diff and run the feature. Ask a fresh agent to challenge the result against the spec.
6. If the agent repeats a failed fix, stop. Save the failure and inspect the diff. Revert only the faulty change.
7. Before a fresh session, record the commit, decisions, checks, open issues and next task.

## What to check

- Verify library calls against installed versions. Look for fake responses and disconnected screens.
- Set a time or token budget. Ask for a checkpoint before the agent expands scope.
- Merge parallel work one change at a time. Rerun the combined tests.

## Example prompts

- "Trace [feature] through this repo. Suggest the smallest change. Wait before editing."
- "Reproduce the failure. Show one observation that rules out your previous theory."
- "Write a five-line handoff. Include the exact failing command and the next experiment."
