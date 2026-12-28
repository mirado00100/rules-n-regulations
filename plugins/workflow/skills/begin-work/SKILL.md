---
name: begin-work
description: Begin a new piece of work by questioning the user about it, then agreeing on finished criteria, steps, risks and a time estimate, saved in a work file. Use when the user brings a new task to define or plan before starting it.
argument-hint: "[brief]"
---

# Begin a piece of work

Turn a short brief into a plan the user agrees with, saved in a work file that any later session can follow.

Read [work-files.md](../../work-files.md) for where the file goes and its format.

## 1. Get the brief

Use the brief given, or ask for one: what is the work, why, and is there a deadline?

If a work file or handoff already covers it, show it and ask whether to continue that one with `handon-work`.

Then look at the project, documents and links the brief concerns, so that your questions start from what is already there.

## 2. Question the user

Ask in rounds, until you share one understanding of the work. In each round:

- ask every question that can be answered now, and keep those that depend on an answer for the next round;
- number the questions, and give each a recommended answer that "yes" accepts;
- look up facts yourself, and leave the decisions to the user.

Cover what applies: the result and who uses it, what is not included, edge cases and failures, constraints, what already exists, who else is involved, and how to tell that it works. Challenge the brief when something contradicts it or a simpler way exists.

Fit the depth to the work: one round may be enough for a small, clear task.

This step is finished when you can fill in the work file without assuming anything that would change the plan.

## 3. Check the size

When the work holds several results that are each useful alone, or would take more than about a week, propose splitting it into scopes. Each scope has its own work file and its own finished criteria.

- Give the order, with **Needs first** in each file that depends on another.
- Scopes can run in parallel when neither needs the other's result and they don't change the same files. For code, give each its own branch and worktree. Parallel scopes finish sooner, but take the user as many hours.
- Plan the first scope in full. For the others, write the goal and the criteria, and plan them when they begin.

## 4. Plan it

Propose:

- **finished criteria**, each with a way to check it;
- **steps** in order, each ending in a result that can be checked and small enough for one session. Put the step most likely to change the plan first;
- **risks**, each with what to do about it;
- **resources:** everything needed, marking what is missing;
- **an estimate** for each step, as a range of the user's own time with everything included: deciding, reviewing, testing and corrections. List waiting on other people separately. Compare with similar work in `done/`, and say what makes the range wide.

If the estimate doesn't fit the deadline, say so and propose what to leave out.

## 5. Agree, save and start

Change the plan until the user approves it, then write the work file with status `planned`.

Offer to start step 1. When the work starts, set the status to `in progress`. As it goes on, tick each step when its result is checked, and record new decisions in the file. Use `handoff-work` to stop, and `finish-work` when every step is ticked.
