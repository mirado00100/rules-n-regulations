# workflow

Claude Code skills for everyday work.

## Begin and finish the day

- **`begin-day`**: run it when you start. It shows what the last day left open, your unfinished work and what changed in your projects, asks about today, then helps you choose one main task and up to two others.
- **`finish-day`**: run it when you stop for the day. It compares the day with the plan, gives everything unfinished a next step and a time, lists work that exists only on your computer, and picks what comes first next.

Both use one file, `day.md`, in the [workflow folder](#the-workflow-folder). It holds only the current day and is rewritten each time. They look at the projects in that file, those with a handoff or a work file, and the current one, so mention any other project you worked on.

## Do a piece of work

```
begin-work  →  handoff-work  ⇄  handon-work  →  finish-work
   plan            stop          continue        check and close
```

- **`begin-work`**: run it when you get a new task. Give a short brief, and it questions you until the work is clear. You then agree on finished criteria, steps, risks, resources and a time estimate. It proposes a split when the work is too big.
- **`handoff-work`**: run it when you stop, or pass the work to someone else. It updates the plan and writes a short handoff, about one screen: the next action, where the work is, and what isn't pushed.
- **`handon-work`**: run it in a new session. It finds your work from every project, compares it with the project, tells you what changed and what comes next, then waits for you.
- **`finish-work`**: run it when the work seems done. It checks every criterion, asks you about the rest, and cleans up the handoff and temporary files with your approval. Committing and pushing stay with you.

You can skip `begin-work` for small tasks: the other three work without it. You can also ask in plain words, such as "I'm stopping here, let's continue tomorrow".

## The workflow folder

Your day file, work files and handoffs from every project go in one folder on your computer:

```
<your folder>/day.md
<your folder>/<project>/work-<topic>.md         the plan, from beginning to finish
<your folder>/<project>/handoff-<topic>.md      where to restart, deleted when the work is finished
<your folder>/<project>/done/work-<topic>.md    finished work
```

The first time you run any of these skills, it asks which folder to use. Choose a private one outside your repositories, such as `~/workflow`. The files then need no Git ignore rule.

Your choice is saved in `~/.config/workflow/config.json`, a small settings file in your home folder that all your projects share:

```json
{ "workflowFolder": "/Users/you/workflow" }
```

To change the folder, move your files and edit that path. If you delete the config, the skills ask again; your files aren't affected.

Before 0.4.0 this setting was called `handoffFolder`. The skills rename it for you and keep using the same folder.

The folder is outside your projects, so Claude Code may ask for permission to use it. To avoid that, add it to `~/.claude/settings.json`, along with any settings already there:

```json
{ "permissions": { "additionalDirectories": ["~/workflow"] } }
```

If you used a version before 0.3.0, your handoffs are in your projects' root folders. The skills offer to move them when they find them. Keep any `handoff-*.md` Git ignore rule until all of them are moved.

Handoffs written before 0.5.0 are longer, because they held the whole plan. `handoff-work` splits them into a work file and a short handoff the next time you use it.

## Install

```
/plugin marketplace add mirado00100/rules-n-regulations
/plugin install workflow@rules-n-regulations
```

This installs the skills for all your projects. To get a newer version later, run this in a terminal, then restart Claude Code:

```
claude plugin marketplace update rules-n-regulations
claude plugin update workflow@rules-n-regulations
```
