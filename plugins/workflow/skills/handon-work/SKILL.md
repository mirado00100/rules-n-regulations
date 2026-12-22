---
name: handon-work
description: Continue work from a handoff file left by an earlier session. Use when the user wants to pick up or continue earlier work that isn't in this conversation, or points to a handoff file.
argument-hint: "[topic]"
---

# Take work back on

Continue from the file that `handoff-work` wrote. Built-in `/resume` reopens an old conversation; this starts fresh from the file.

## 1. Find the handoff

List `handoff-*.md` in the project root with `ls`, because search tools often skip ignored files. In a linked Git worktree, list the main checkout too, which `git worktree list` shows first. Files ending in `-notes.md` are detail for the handoff they belong to.

- **One handoff, or one that matches the topic given:** read it.
- **Several:** list each with its goal, and ask which one.
- **None:** check your persistent memory for a pointer. If there is none, say so and ask the user where the work is.

Read the linked notes only when the next action needs them.

## 2. Compare it with the project

Check each claim in the State section that the project can answer: branch, last commit, changed files, files it names, tests if they are quick. The project is right when they differ.

When the State section names a worktree, run these checks there, and tell the user the work continues there. If that worktree is gone, say so, and look for its branch before calling the work missing.

## 3. Report, then wait

Tell the user, briefly:

- the goal;
- what differs from the handoff, or that nothing does;
- decisions still proposed, which stay open until the user confirms them;
- the next action. If it is a question for the user, ask it.

Start the work when the user agrees.

## 4. Close the handoff

When the work is stopping again, use `handoff-work` to update the file.

When the work is finished, propose moving lasting decisions to the project's decision records or agent instructions. Then ask before deleting the handoff, its notes and the memory line that points to them.
