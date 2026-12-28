# The day file

Shared by `begin-day` and `finish-day`. One file, `<workflowFolder>/day.md`, holds the current day only: each skill rewrites it, so it never becomes a log.

Read `workflowFolder` from `~/.config/workflow/config.json`. If the file, the key or the folder is missing, follow [folder-setup.md](folder-setup.md) first.

## Format

```markdown
# Day: YYYY-MM-DD

Status: planned | finished

## Plan

1. Main: <task> (<project path, link or "no project">)
2. <task> (<where>), open since YYYY-MM-DD if carried over

If the day is disrupted: <the smallest result that still counts>
Fixed times and likely interruptions: <list>

## Done

- <result> (<where>)

## Open

- <item> (<where>): <next step>, <when>, open since YYYY-MM-DD

## First next

<one concrete action> (<where, and its handoff or work file if it has one>)
```

Leave out a section that would be empty. A planned day has **Plan**, and **Open** for items kept for later. It also has **Done** when the user already finished once that day and started again: carry those results forward, since some have no trace anywhere else. A finished day has **Done**, **Open** and **First next**.

**Open since** is the date of the day that first left the item open; keep it when the item is carried over or moved into a plan and back.

Keep each item to one line. Detail needed to continue a piece of work belongs in its handoff or work file. Refer to secrets by name and location, and replace personal data with placeholders.

## Projects to look at

- those named in `day.md`;
- those with a handoff or an unfinished work file under `<workflowFolder>`, at the path given in that file;
- the current project.

Report a path that can't be reached and carry on with the others.
