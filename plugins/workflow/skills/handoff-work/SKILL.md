---
name: handoff-work
description: Save the current work to a handoff file so another session can continue it. Use when the user asks for a handoff, or is stopping and wants to continue this work later or pass it to someone else.
argument-hint: "[topic]"
---

# Hand off work

Write one handoff file per piece of work, for a reader who has none of this conversation. The `handon-work` skill reads it back.

## 1. Choose the file

The file is `handoff-<topic>.md` in the project root, with a short topic and no date in the name. If a handoff for this work exists, read it and update it.

Run `git check-ignore -v handoff-<topic>.md`:

- **A rule matches, or this isn't a Git repository:** go on.
- **No rule matches:** ask the user whether to add `handoff-*.md` to their global Git ignore file (`git config --global core.excludesfile`, or `~/.config/git/ignore` when that is unset). If they decline, ask where to save the handoff. Write it once this is settled.

## 2. Check the state

Look at the project: changed files, last commit, and the tests if they are quick to run. Every claim in the State section comes from this check or is marked "not checked".

## 3. Write one page

Use these sections, in this order. Leave out a section that would be empty.

1. **Goal**, in the user's own words.
2. **Next action:** one concrete step.
3. **State:** done, in progress, and tested, with today's date.
4. **Decisions**, each with its reason, in two lists: **Confirmed by the user** and **Proposed, not confirmed**. A decision is confirmed only when the user said so. A suggestion they didn't answer is proposed.
5. **Open questions**, in the order to answer them.
6. **Dead ends:** what was tried and why it failed.
7. **Links** to files, commits and documents, in place of copies, and the skills the next session needs.

Put detail that doesn't fit in `handoff-<topic>-notes.md`, and link to it.

Refer to secrets by name and location, and replace personal data with placeholders.

## 4. Hand over

If you have a persistent memory, save one line there pointing to the file, because search tools often skip ignored files.

Then tell the user:

- where the file is;
- the decisions you listed as confirmed, for them to correct;
- how to continue: run `handon-work` in a new session opened in this project.

The handoff stays uncommitted unless the user asks for it to be committed.
