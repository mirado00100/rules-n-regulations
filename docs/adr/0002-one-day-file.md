# 2. Keep the current day in one file

Date: 2026-12-23. Status: accepted.

## Context

`begin-day` and `finish-day` run in different sessions, so they need a way to pass on the plan, the open items and the first task. Handoffs and Git don't hold these: they miss the order across projects, work outside code, and small items.

## Decision

- One file, `<workflowFolder>/day.md`, holds the current day. Both skills rewrite it.
- It shares the handoffs' folder. Since that folder now holds more than handoffs, it becomes the workflow folder, and its setting `handoffFolder` becomes `workflowFolder`. The skills rename the old key and keep its path.
- The skills look at the projects named in the day file, those with a handoff, and the current one.

## Alternatives

- **One file per day:** gives a history, but neither skill needs one.
- **No file:** `begin-day` could show only handoffs and Git activity.
- **Scanning the computer for repositories:** slow, and shows projects the user isn't working on.

## Consequences

- Past days are lost. Weekly or monthly reviews and habit tracking would need a history, to be decided with those features.
- A project with no handoff and no place in the day file is missed unless the user mentions it.
