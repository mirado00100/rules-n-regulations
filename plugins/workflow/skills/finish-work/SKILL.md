---
name: finish-work
description: Finish a piece of work by checking it against its finished criteria, settling what is left and cleaning up its handoff and temporary files. Use when the user says a piece of work is done, or asks whether it is. To close the workday, use finish-day.
argument-hint: "[topic]"
---

# Finish a piece of work

Prove that the work is done, settle what isn't, then leave nothing behind.

Read [work-files.md](../../work-files.md) for where the files are and their format.

## 1. Find what was agreed

Read the work file and the handoff for this work. If several could match, ask which one. Without a work file, propose finished criteria from the handoff or the conversation, and agree on them with the user before checking.

## 2. Check everything

Check now, whatever the files say. For each finished criterion, run the test, open the result or look at the live system, and give it one verdict:

- **met**, with the evidence;
- **not met**, with what is missing;
- **needs the user**, when only they can tell.

Then look for loose ends: steps not ticked, open questions, decisions never confirmed, checks the project requires, and work that is uncommitted, unpushed or not merged.

## 3. Settle it with the user

Show the whole list, those that are met in one line each, and ask your questions about the rest. Each item that isn't met becomes one of:

- **finished now:** do it, then check it again. If it needs another session, add it to the steps, use `handoff-work` and stop here;
- **dropped**, by the user's choice;
- **follow-up:** a new piece of work for `begin-work`, or a line under **Open** in `day.md` ([day-file.md](../../day-file.md)).

Committing, pushing and merging are the user's: list what is waiting and let them do it.

Continue when every item is met, dropped or a follow-up, and the user agrees that the work is finished.

## 4. Keep what lasts

Propose moving lasting decisions and traps to the project's own documents, such as its decision records, README or agent instructions.

Show the estimate and the start date, and ask roughly how much time the work took. The user can skip this.

## 5. Clean up

List what this work left behind, then delete what the user approves:

- the handoff, and any older notes file;
- temporary files, test data, containers and other things made only for this work;
- worktrees and local branches that are fully merged. Keep any that hold work found nowhere else, and say so;
- memory lines that point to a deleted file.

If you can't tell whether this work created something, ask about it separately.

## 6. Close

In the work file, set the status to `finished` with the date, record each criterion's result, and add the time taken next to the estimate. Move the file to `done/`.

Tell the user, in a few lines: the result, what was dropped, the follow-ups, and anything still waiting for them.
