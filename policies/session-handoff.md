# Session handoff

This policy covers how to stop work with an AI agent and continue it in another session, later or with someone else.

Keep one short handoff file per piece of work, and start the next session by having the agent read it. Resuming the old conversation is fine for a short break. Long conversations get summarized, though, which loses details, and you can't easily correct or share them.

In Claude Code, two skills in this repository do this for you: `handoff-work` when you stop, and `handon-work` when you continue.

## What goes in the file

Aim for one page, in this order:

1. **Goal**, in your own words.
2. **Next action:** one concrete step.
3. **State:** what is done, what is in progress, and what was tested, with the date and the branch.
4. **Decisions**, each with its reason. List the ones you confirmed separately from the ones the agent proposed. Otherwise the agent may treat its own suggestions as your choices.
5. **Open questions**, in the order to answer them.
6. **Dead ends:** what was tried and why it failed.
7. **Links** to files, commits and documents, rather than copies that go out of date.

If you have more detail than fits, put it in a second file, `handoff-<topic>-notes.md`, and link to it.

## Where to keep it

Name it `handoff-<topic>.md` and put it in the project's root folder. Leave the date out of the name, because you update the same file. If you use Git worktrees, put it in the main checkout, because a file in a worktree is lost when you remove the worktree.

Make Git ignore these files in every repository on your computer, so that none is published by accident:

1. Run `git config --global core.excludesfile` to find your global ignore file. If it prints nothing, use `~/.config/git/ignore`, and create it if needed.
2. Add this line to it: `handoff-*.md`
3. In a repository, run `git check-ignore -v handoff-test.md`. It should print the rule.

Know the limits:

- Git doesn't back up an ignored file. It exists only on your computer.
- `git clean -fdx` deletes ignored files.
- The rule has no effect on a file Git already tracks.

To hand work to someone else, send them the file or, in a private repository, commit it on purpose with `git add -f`. Even an ignored file should contain no passwords, keys or personal data, because the agent reads it. See [Data privacy](data-privacy.md).

Keep permanent information elsewhere: rules in the project's agent instructions, such as `CLAUDE.md`, and lasting decisions in its decision records.

## When you stop

1. Run `handoff-work`, or ask for a handoff, while the session is still fresh, not when it is almost full.
2. Read it before you close. Only you can tell whether a decision is recorded correctly.
3. If your agent has a memory, have it save one line saying where the file is.

## When you continue

1. Run `handon-work`, or start with: "Read `handoff-<topic>.md`, check it against the project, and tell me the next step." If you work in a Git worktree, give the full path to the file in the main checkout.
2. Correct anything that changed since.
3. Update the same file when you stop again.
4. Delete it when the work is done, after moving lasting decisions to their permanent place.
