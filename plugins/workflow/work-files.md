# Work files and handoffs

Shared by `begin-work`, `handoff-work`, `handon-work` and `finish-work`.

## Where they are

Read `workflowFolder` from `~/.config/workflow/config.json`. If the file, the key or the folder is missing, follow [folder-setup.md](folder-setup.md) first.

```
<workflowFolder>/<project>/work-<topic>.md        the piece of work, from beginning to finish
<workflowFolder>/<project>/handoff-<topic>.md     where to restart, rewritten at each stop
<workflowFolder>/<project>/done/work-<topic>.md   finished work
```

- `<project>` is the repository name from the remote URL. Without a remote, it is the name of the main checkout's folder, listed first by `git worktree list`. Outside Git, it is the project folder's name, or a short subject when the work has no folder. If that name is already used for a different repository, use `<owner>-<project>`.
- `<topic>` is short, has no date, and is the same in both files.

## What goes where

Each fact has one place:

- **Work file:** what stays true until the work is finished.
- **Handoff:** what will be different at the next stop.
- **The project's own documents:** what stays true after the work is finished. Link to it.
- **Nowhere:** history, such as finished sessions and old test results.

Refer to secrets by name and location, and replace personal data with placeholders.

## Work file format

```markdown
# Work: <title>

Status: planned | in progress | finished
Started: YYYY-MM-DD
Estimate: <low> to <high> hours of the user's time, plus <waiting on others>
Needs first: <other work file>

## Goal

<the result and why it matters, in the user's own words>

## Finished when

- [ ] <criterion>: <how to check it>

Not included: <what was left out on purpose>

## Steps

1. [ ] <result> (<low> to <high> h)

## Risks

- <what could go wrong>: <what to do about it>

## Resources

- <paths, remote URL, commands to run and test, documents, tools and accounts by name, people>

## Decisions

Confirmed by the user:
- <decision>: <reason>

Proposed, not confirmed:
- <decision>: <reason>

## Open questions

1. <question>

## Watch out for

- <trap, or what was tried and why it failed>
```

Leave out lines and sections that would be empty. A small task may need only the goal, the criteria and the steps.

A decision is confirmed only when the user said so. A suggestion they didn't answer is proposed.
