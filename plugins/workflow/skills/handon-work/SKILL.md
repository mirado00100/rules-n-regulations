---
name: handon-work
description: Continue work from a handoff file left by an earlier session. Use when the user wants to pick up or continue earlier work that isn't in this conversation, or points to a handoff file.
argument-hint: "[topic]"
---

# Take work back on

Continue from the file that `handoff-work` wrote. Built-in `/resume` reopens an old conversation; this starts fresh from the file.

## 1. Find the handoff

If the user points to a file, read that one. Otherwise read `workflowFolder` from `~/.config/workflow/config.json`. If the file, the key or the folder is missing, follow [folder-setup.md](../../folder-setup.md) first.

Find every `handoff-*.md` under that folder, in all project subfolders. Files ending in `-notes.md` are detail for the handoff they belong to. Also look in the current project's root and main checkout, where older handoffs were saved.

- **One matches the topic given, or there is only one:** read it.
- **Several:** list each with its project, goal and date, those of the current project first, and ask which one.
- **None:** say where you looked, and ask the user where the work is.

If the chosen handoff is in a project and not tracked by Git, offer to move it and its notes to `<workflowFolder>/<project>/`, where `<project>` is the repository name from the remote URL, or the main checkout's folder name without a remote. When moving:

- If that folder holds handoffs from a different repository with the same name, use `<owner>-<project>`.
- If a file with the same name is already there, keep both until the user agrees on a merged version.
- If the handoff has no **Where the work is** section, add one with the computer, project path, remote, branch and worktree, since its location will no longer show them.

Read the linked notes only when the next action needs them.

## 2. Compare it with the project

First compare the computer named in the handoff with this one. If they differ, a copy of the project here may lack work that was never pushed: report that work as still on the other computer, to be pushed or copied from there, rather than as missing or undone.

Go to the place named in **Where the work is**, even when this session was opened elsewhere, and tell the user the work continues there. Check each claim the project can answer: remote, branch, last commit, changed files, unpushed commits, files it names, tests if they are quick. The project is right when they differ.

An older handoff may have no **Where the work is** section. Use the project it was found in, and the branch and worktree named in its State section.

If the place is missing:

- **Worktree gone:** look for its branch in the main checkout before calling the work missing.
- **Repository not at that path:** look for a local copy with the same remote. If there is none, give the user the remote and branch, and ask before cloning.

## 3. Report, then wait

Tell the user, briefly:

- the goal, and where the work is;
- what differs from the handoff, or that nothing does;
- decisions still proposed, which stay open until the user confirms them;
- the next action. If it is a question for the user, ask it.

Start the work when the user agrees.

## 4. Close the handoff

When the work is stopping again, use `handoff-work` to update the file.

When the work is finished, propose moving lasting decisions to the project's decision records or agent instructions. Then ask before deleting the handoff, its notes and any memory line that points to them.
