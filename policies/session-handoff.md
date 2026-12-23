# Session handoff

This policy covers how to stop work with an AI agent and continue it in another session, later or with someone else.

Keep one short handoff file per piece of work, and start the next session by having the agent read it. Resuming the old conversation is fine for a short break. Long conversations get summarized, though, which loses details, and you can't easily correct or share them.

In Claude Code, two skills in this repository do this for you: `handoff-work` when you stop, and `handon-work` when you continue.

## What goes in the file

Aim for one page, in this order:

1. **Goal**, in your own words.
2. **Next action:** one concrete step.
3. **Where the work is:** the date, the computer and the full path of the project. For code, add the repository's address, the branch, the last commit, the worktree if there is one, how to run and test it, and any changes that aren't committed or pushed. For other work, add the documents and links needed.
4. **State:** what is done, what is in progress, and what was tested.
5. **Decisions**, each with its reason. List the ones you confirmed separately from the ones the agent proposed. Otherwise the agent may treat its own suggestions as your choices.
6. **Open questions**, in the order to answer them.
7. **Dead ends:** what was tried and why it failed.
8. **Links** to files, commits and documents, rather than copies that go out of date.

The file is stored away from the project, so it must be enough on its own to find the work and continue.

If you have more detail than fits, put it in a second file, `handoff-<topic>-notes.md`, and link to it.

## Where to keep it

Keep the handoffs from all your projects in one private folder on your computer, the workflow folder, outside your repositories, with a subfolder per project: `<your folder>/<project>/handoff-<topic>.md`. You can then find any unfinished work in one place, and Git can't publish a handoff by accident. Leave the date out of the name, because you update the same file.

The skills ask for this folder the first time and save your choice in `~/.config/workflow/config.json`, which applies to every project on the computer.

Know the limits:

- The folder is backed up only if you back it up. If you use a synced folder, treat the sync service as another outside company.
- The handoff describes your work but doesn't contain it. Commit and push code that someone needs on another computer.

To hand work to someone else, send them the file and make sure they can reach the repository or documents it names. Paths on your computer won't work on theirs.

A handoff should contain no passwords, keys or personal data, because the agent reads it. See [Data privacy](data-privacy.md).

Keep permanent information elsewhere: rules in the project's agent instructions, such as `CLAUDE.md`, and lasting decisions in its decision records.

## When you stop

1. Run `handoff-work`, or ask for a handoff, while the session is still fresh, not when it is almost full.
2. Read it before you close. Only you can tell whether a decision is recorded correctly.
3. Check what isn't committed or pushed, and push it if you will continue on another computer.

## When you continue

1. Run `handon-work`, or start with: "Read `<full path to the handoff>`, check it against the project, and tell me the next step." The skill lists the handoffs from all your projects, so you can run it from any folder.
2. Correct anything that changed since.
3. Update the same file when you stop again.
4. Delete it when the work is done, after moving lasting decisions to their permanent place.
