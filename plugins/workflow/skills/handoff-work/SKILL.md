---
name: handoff-work
description: Save where the current work stopped in a short handoff file, so another session can continue it. Use when the user asks for a handoff, or is stopping and wants to continue this work later or pass it to someone else.
argument-hint: "[topic]"
---

# Hand off work

Write a handoff that lets someone with none of this conversation restart in two minutes. `handon-work` reads it back.

Read [work-files.md](../../work-files.md) for where the files are and what belongs in each.

If this work has a handoff in the project itself, a notes file, or a handoff much longer than one screen, follow [older-handoffs.md](../../older-handoffs.md).

## 1. Check the state

Look at the checkout where the work happened, which may be a linked worktree: branch, last commit, uncommitted files, unpushed commits, stashes, and the tests if they are quick. What you write about the state comes from this check, or is marked "not checked".

## 2. Update the work file

Tick the steps whose result is checked. Add new decisions, risks, open questions and traps, and remove what is no longer true. Correct the remaining steps and their estimates if the plan changed.

**Without a work file**, put the goal and the main decisions in the handoff. If that makes it longer than one screen, create the work file from what is known and move them there.

## 3. Write the handoff

Write it again from scratch each time. Aim for about 25 lines, so that it fits on one screen.

```markdown
# Handoff: <title>

YYYY-MM-DD, on <computer name>. Work file: `work-<topic>.md`, step <n> of <total>.

**Next:** <one concrete action>
**Then:** <what follows, in a line or two>

**Where:** <absolute path of the checkout>, branch `<branch>` at <hash>
**Only on this computer:** <uncommitted files, unpushed commits, stashes, or "nothing">
**State:** <what is half done, and the test result>
**Waiting for:** <question or person>
**Careful:** <what could go wrong in the next action>
```

Leave out lines that would be empty. For work without code, **Where** gives the paths or URLs of the documents.

Without a work file, replace its mention with:

- **Goal:** in the user's own words;
- **Decisions:** confirmed by the user, then proposed;
- **Project:** the remote URL with any username, password or token removed, and the commands to run and test it.

## 4. Hand over

Tell the user:

- where the file is;
- what exists only on this computer, because the handoff doesn't contain it;
- the decisions newly recorded as confirmed, for them to correct;
- how to continue: `handon-work` in a new session. To pass the work to someone else, send them both files, and push the code first.
