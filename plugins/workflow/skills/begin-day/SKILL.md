---
name: begin-day
description: Begin the workday by choosing what to work on, from what the last day left open. Use when the user starts their day or asks to plan today.
---

# Begin the day

A five-minute conversation that ends with one main task and a saved plan. `finish-day` closes the day in the evening.

Read [day-file.md](../../day-file.md) for where the day file is, its format, and which projects to look at.

## 1. Pick up the last day

Read `day.md`. What it shows decides the start:

- **Finished on an earlier day:** start from its **First next** and **Open** items.
- **Planned on an earlier day, never finished:** go through its plan and **Open** items with the user: done, still open, or dropped. Continue with the open ones.
- **Already planned today:** show the plan and ask what changed. Update it instead of starting over.
- **Finished today:** ask whether the user is starting again today, which keeps today's **Done**, or planning the next working day. Date the plan accordingly.
- **Planned for a later day:** show the plan and ask whether to change it or to work on it today, which changes its date to today.
- **No file:** say this is the first day, and start from the handoffs, the work files and the user's answers.

## 2. See what is waiting

- List every handoff with its project and next action, and every work file not in `done/` that has no handoff, with its first step not ticked.
- In each project, check for uncommitted changes, unpushed commits, and commits by others since the last day. Use what is already on this computer, and say that remote changes may be missing unless the user has you fetch.
- If a calendar tool is connected, read today's events. Otherwise ask in step 3.

Report only what could change today's choice.

## 3. Ask about today

Ask in one message:

- what must happen today, including work outside these projects;
- fixed times, if the calendar didn't give them;
- what is likely to interrupt the day.

## 4. Agree on the plan

Propose, with a short reason for the order:

- **one main task**, stated as a result the user can check by the evening;
- **up to two others**;
- **a fallback** for a disrupted day: the smallest result on the main task that still counts.

Fit the plan to the time left between fixed commitments. On a day with many interruptions, propose the main task alone, in pieces that survive being interrupted. When an item has been open for more than one earlier working day, ask whether to split it, schedule it or drop it.

Every open item ends up in the plan, kept in **Open** with a date, or dropped by the user. The user decides the plan; change it until they agree.

## 5. Save and start

Write `day.md` with status `planned`, then show the plan. Offer to start the main task: with `handon-work` if it has a handoff or a work file, or with `begin-work` if it still needs to be defined.
