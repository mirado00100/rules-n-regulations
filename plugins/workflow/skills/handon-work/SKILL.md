---
name: handon-work
description: Continue work from the handoff or work file left by an earlier session. Use when the user wants to pick up or continue earlier work that isn't in this conversation, or points to one of these files.
argument-hint: "[topic]"
---

# Take work back on

Continue from the files that `handoff-work` and `begin-work` wrote. Built-in `/resume` reopens an old conversation; this starts fresh.

## 1. Find the work

If the user points to a file, read that one. Otherwise find the folder with [work-files.md](../../work-files.md), and list every `handoff-*.md` and `work-*.md` in its project subfolders, leaving out `done/`. Files with the same topic are one piece of work. Also look for a `handoff-*.md` in the current project's root and main checkout.

- **One matches the topic given, or there is only one:** use it.
- **Several:** list each with its project, next action and date, those of the current project first, and ask which one.
- **None:** say where you looked, and ask the user where the work is.

Read the handoff first, then the work file. A work file without a handoff continues at its first step not ticked.

If the handoff is in a project or has a notes file, follow [older-handoffs.md](../../older-handoffs.md).

## 2. Compare with the project

Go to the place named in the handoff, even when this session was opened elsewhere. Check the branch, last commit, uncommitted files, unpushed commits, and the tests if they are quick. The project is right when they differ.

- **Another computer is named:** the copy here may lack work that was never pushed. Report that work as still on the other computer, not as missing.
- **The worktree is gone:** look for its branch in the main checkout.
- **The repository isn't at that path:** look for a copy with the same remote. If there is none, ask before cloning.

## 3. Report, then wait

In about ten lines, tell the user:

- the goal, and the step reached;
- where the work continues;
- what differs from the handoff, or that nothing does;
- decisions still proposed that affect the next action;
- the next action. If it is a question for the user, ask it.

Start when the user agrees. Then keep the work file up to date: tick each step when its result is checked, and record new decisions.

Use `handoff-work` to stop again, and `finish-work` when the work seems done.
