---
name: handoff-work
description: Save the current work to a handoff file so another session can continue it. Use when the user asks for a handoff, or is stopping and wants to continue this work later or pass it to someone else.
argument-hint: "[topic]"
---

# Hand off work

Write one handoff file per piece of work, for a reader who has none of this conversation and may start in another folder. The `handon-work` skill reads it back.

## 1. Choose the file

Read `workflowFolder` from `~/.config/workflow/config.json`. If the file, the key or the folder is missing, follow [folder-setup.md](../../folder-setup.md) first.

The file is `<workflowFolder>/<project>/handoff-<topic>.md`:

- `<project>` is the repository name from the remote URL. Without a remote, it is the name of the main checkout's folder, listed first by `git worktree list`. Outside Git, it is the project folder's name, or a short subject when the work has no folder.
- `<topic>` is short, with no date.

If that project folder already holds handoffs from a different repository with the same name (compare the remote or path in them), use `<owner>-<project>` instead.

If a handoff for this work exists there, update it: keep the decisions that still hold, with their confirmed or proposed status, and remove what is finished or no longer true.

Handoffs used to live in the project itself. If the project root, the current worktree or the main checkout has a `handoff-*.md` for this work, offer to move it and its notes to the workflow folder. If both places have one, merge them and ask before deleting the old file. If the old file is tracked by Git (`git ls-files`), someone shared it on purpose: update it where it is instead of writing one in the workflow folder, and tell the user the change will show up in Git.

## 2. Check the state

Look at the checkout where the work happened, which in a linked worktree is the worktree: branch, changed files, last commit, commits not pushed, stashes, and the tests if they are quick to run. Every claim in the State section comes from this check or is marked "not checked".

## 3. Write one page

Use these sections, in this order. Leave out a section that would be empty.

1. **Goal**, in the user's own words.
2. **Next action:** one concrete step.
3. **Where the work is:** everything needed to reach it from any folder.
   - Always: today's date, the computer's name, and the absolute path of the project.
   - For code, each repository involved: remote URL with any username, password or token removed, main checkout path, worktree path if there is one, branch and the branch it started from, last commit (hash and subject), pull request or issue, and the commands to run and test it.
   - For code that exists only on this computer: uncommitted files, unpushed commits and stashes, or "everything is pushed".
   - For other work: full paths or URLs of the documents, and the tools or accounts needed, by name.
4. **State:** done, in progress, and tested.
5. **Decisions**, each with its reason, in two lists: **Confirmed by the user** and **Proposed, not confirmed**. A decision is confirmed only when the user said so. A suggestion they didn't answer is proposed.
6. **Open questions**, in the order to answer them.
7. **Dead ends:** what was tried and why it failed.
8. **Links** to files, commits and documents, in place of copies, and the skills the next session needs.

Write file paths as absolute, or relative to a repository path given in **Where the work is**.

Put detail that doesn't fit in `handoff-<topic>-notes.md` beside the handoff, and link to it.

Refer to secrets by name and location, and replace personal data with placeholders.

## 4. Hand over

Tell the user:

- where the file is;
- what exists only on this computer, because the handoff describes that work but doesn't contain it;
- the decisions you listed as confirmed, for them to correct;
- how to continue: run `handon-work` in a new session, best opened in the project or worktree where the work is.
