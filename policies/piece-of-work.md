# Beginning and finishing a piece of work

This policy covers how to define a task before starting it, and how to check that it is really finished.

In Claude Code, two skills in this repository guide you through it: `begin-work` and `finish-work`. Between the two, stop and continue as often as you need with a [session handoff](session-handoff.md).

## When you begin

1. Give a short brief: what the work is, why, and any deadline.
2. Let the agent question you until nothing important is assumed: who uses the result, what is not included, edge cases, and what could go wrong. A small, clear task may need one round of questions.
3. If the work is too big, split it into scopes that are each useful alone. Two scopes can run in parallel when neither needs the other's result and they don't change the same files. That finishes sooner, but takes you as many hours.
4. Agree on:
   - **finished criteria**, each with a way to check it;
   - **steps**, in order, each small enough for one session;
   - **risks**, and what to do about each;
   - **resources** you need, including those still missing;
   - **a time estimate**, as a range.

The agent proposes the plan. You decide it.

Estimate your own time with everything included: deciding, reviewing, testing and corrections. List waiting on other people separately.

## The work file

The plan goes in one file, `work-<topic>.md`, in your private [workflow folder](session-handoff.md#where-to-keep-it). Tick the steps and add decisions as the work goes on, so the file always shows the current plan. List the decisions you confirmed separately from the ones the agent proposed. Otherwise the agent may treat its own suggestions as your choices.

Keep passwords, keys and personal data out of it, because the agent reads it. See [Data privacy](data-privacy.md).

## When you finish

1. Check each finished criterion again, with evidence. A ticked step isn't proof.
2. For anything not met, choose: finish it now, drop it, or make it a new piece of work.
3. Commit, push and merge what is waiting.
4. Move lasting decisions to the project's own documents.
5. Note roughly how long the work took, next to the estimate. It makes the next estimate better.
6. Delete the handoff and the temporary files made for this work.
7. Move the work file to the `done` folder beside it.

Read the cleanup list before you approve it. The agent deletes only what you agree to.
