# 3. Keep a work file beside the handoff

Date: 2026-12-28. Status: accepted.

## Context

The handoff was the only file about a piece of work, so everything lasting collected in it: goal, decisions, warnings, plan and links. Handoffs meant to be one page reached 850 to 1,650 words, which made it slow to restart. Nothing defined when the work was finished.

## Decision

- `begin-work` writes `<workflowFolder>/<project>/work-<topic>.md`: goal, finished criteria, steps, risks, resources, estimate and decisions. It stays until the work is finished.
- The handoff holds only what is needed to restart, and is rewritten at each stop. About 25 lines is a recommendation, chosen because it fits on one screen.
- The separate notes file is dropped, because the work file takes what didn't fit.
- The work file is optional. Without one, the handoff also holds the goal and the main decisions.
- `finish-work` checks the criteria, deletes the handoff with the user's approval, and moves the work file to `done/`.
- The time taken is asked, not measured. Commit times and session lengths don't show the time spent deciding, reviewing or waiting.

## Alternatives

- **One file, with the restart point at the top:** simpler to send, but it grows long again.
- **Deleting the work file at the end:** leaves less behind, but the folder isn't in Git, so the checks and the time taken would be lost. `begin-work` uses past times for new estimates.

## Consequences

- Passing work to someone else means sending two files.
- `done/` grows until the user cleans it.
- Older, longer handoffs are split the next time `handoff-work` runs.
