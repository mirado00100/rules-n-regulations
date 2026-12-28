# Session handoff

This policy covers how to stop work with an AI agent and continue it in another session, later or with someone else.

Leave a short handoff file when you stop, and start the next session by having the agent read it. Resuming the old conversation is fine for a short break. Long conversations get summarized, though, which loses details, and you can't easily correct or share them.

In Claude Code, two skills in this repository do this for you: `handoff-work` when you stop, and `handon-work` when you continue.

## What goes in the file

Only what you need to restart. Aim for about 25 lines, so that it fits on one screen:

- **Next:** one concrete action, and what follows it.
- **Where:** the date, the computer, the full path, and for code the branch and last commit.
- **Only on this computer:** anything not committed or pushed.
- **State:** what is half done, and the test result.
- **Waiting for:** a question or a person.
- **Careful:** what could go wrong in the next action.

Write it again from scratch at each stop. The goal, steps, decisions and warnings that last until the end belong in the [work file](piece-of-work.md#the-work-file), so update that file too.

If a small task has no work file, add the goal, the main decisions, and how to reach and run the project to the handoff. When that no longer fits on one screen, create a work file.

## Where to keep it

Keep the files from all your projects in one private folder on your computer, the workflow folder, outside your repositories, with a subfolder per project:

```
<your folder>/<project>/work-<topic>.md
<your folder>/<project>/handoff-<topic>.md
```

You can then find any unfinished work in one place, and Git can't publish it by accident.

The skills ask for this folder the first time and save your choice in `~/.config/workflow/config.json`, which applies to every project on the computer.

Know the limits:

- The folder is backed up only if you back it up. If you use a synced folder, treat the sync service as another outside company.
- The files describe your work but don't contain it. Commit and push code that someone needs on another computer.

To hand work to someone else, send them the handoff and the work file, and make sure they can reach the repository or documents named there. Paths on your computer won't work on theirs.

These files should contain no passwords, keys or personal data, because the agent reads them. See [Data privacy](data-privacy.md).

## When you stop

1. Run `handoff-work`, or ask for a handoff, while the session is still fresh, not when it is almost full.
2. Read it before you close. Only you can tell whether a decision is recorded correctly.
3. Check what isn't committed or pushed, and push it if you will continue on another computer.

## When you continue

1. Run `handon-work`, or start with: "Read `<full path to the handoff>`, check it against the project, and tell me the next step." The skill lists the work from all your projects, so you can run it from any folder.
2. Correct anything that changed since.
3. Hand off again when you stop, or [finish the work](piece-of-work.md#when-you-finish) when it is done.
