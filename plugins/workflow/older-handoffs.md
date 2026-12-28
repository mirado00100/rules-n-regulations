# Older handoffs

For handoffs written before version 0.5.0.

## Saved in a project

Before 0.3.0, handoffs were saved in the project's root folder.

- **Tracked by Git** (`git ls-files`): someone shared it on purpose. Update it where it is, and tell the user the change will show up in Git.
- **Not tracked:** offer to move it, with its `-notes.md` file, to `<workflowFolder>/<project>/`. If a handoff with that name is already there, agree on a merged version with the user before deleting either.

If it doesn't say where the work is, use the project it was found in, and add that when moving it.

## Long, or with a notes file

Before 0.5.0, a handoff held everything about the work, with extra detail in `handoff-<topic>-notes.md`. Split it at the next `handoff-work`:

1. Create the work file from the handoff and its notes, sorted as in **What goes where** in [work-files.md](work-files.md). Turn what is left to do into steps. Leave the estimate out unless the user gives one.
2. Write the short handoff.
3. Tell the user what you left out and why, then ask before deleting the notes file.
