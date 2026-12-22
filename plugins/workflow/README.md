# workflow

Claude Code skills for everyday work.

## Stop and continue work

- **`handoff-work`**: run it when you stop. It checks the state of the project and writes a one-page `handoff-<topic>.md`, with the decisions you confirmed kept apart from the ones Claude only proposed.
- **`handon-work`**: run it in a new session. It reads the handoff, compares it with the project, tells you what changed and what comes next, then waits for you.

You can also ask in plain words, such as "I'm stopping here, let's continue tomorrow".

The handoff files are meant to stay out of Git. If they aren't ignored yet, `handoff-work` asks before adding a rule to your global Git ignore file.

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
