---
name: finish-day
description: Finish the workday by recording what was done and giving everything unfinished a next step. Use when the user ends their day or asks to wrap up today. For one piece of work only, use handoff-work to stop it or finish-work to close it.
---

# Finish the day

A five-minute conversation that leaves nothing to remember overnight. `begin-day` reads the result in the next session.

Read [day-file.md](../../day-file.md) for where the day file is, its format, and which projects to look at.

## 1. Collect the day

Read `day.md`, and check the current date and time. They decide which day to finish:

- **Dated today:** finish today. If it is already finished, add to its **Done** and update the rest.
- **Planned for yesterday, and it is before 5 in the morning:** finish yesterday.
- **Planned for an earlier day, at any other time:** ask whether to finish that day or today. For today, first settle the earlier plan with the user: done, still open, or dropped.
- **Planned for a later day:** finish today, and keep the later plan's tasks as **Open** items with that date.
- **Finished on an earlier day, or no file:** finish today without a plan, keeping any **Open** items and the **First next** action until they are settled.

Then look at the work of that day in:

- this conversation;
- in each project, the user's own commits since the start of that day, on all branches, plus uncommitted changes, unpushed commits and stashes.

Show the plan against what you found, then ask what is missing: calls, reviews, meetings and other work leave no trace here. An item is done when the user or the project shows it; otherwise ask.

## 2. Settle what is open

For each unfinished item, agree on one of:

- **a next step and when:** concrete enough to start without thinking, such as "Tuesday morning: write the failing test for expired tokens";
- **dropped**, by the user's choice.

Propose the next steps yourself so the user only has to correct them. This step is finished when every item from the plan, **Open** and the conversation is done, has a next step and a time, or is dropped.

## 3. Protect the work

- List what exists only on this computer: uncommitted files, unpushed commits and stashes, by project. Leave committing and pushing to the user.
- For work in this conversation that needs more than one line to continue, offer `handoff-work`. For work done in another session, tell the user to run it there, because that session has the details.

- For work that seems complete, offer `finish-work`, today or as a next step.

## 4. Choose what comes first

Propose one action for the start of the next working day, small and concrete, and let the user change it.

## 5. Save and close

Write `day.md` with status `finished`, replacing the plan. Then tell the user, in a few lines: what got done, what is still only on this computer, and what comes first next. End with "Day finished."; new tasks wait for `begin-day` unless the user asks.
