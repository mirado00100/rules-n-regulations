# Rules & regulations

[![Validate plugins](https://github.com/mirado00100/rules-n-regulations/actions/workflows/validate.yml/badge.svg)](https://github.com/mirado00100/rules-n-regulations/actions/workflows/validate.yml)

How we work, written as rules that people and AI agents both follow. Free for anyone to adopt.

Each topic comes in two matching parts: a policy for people to read, and instructions or skills that make AI agents work the same way.

| Topic | For people | For agents |
| --- | --- | --- |
| **Data privacy:** what you can share with AI tools | [Policy](policies/data-privacy.md) | [Instructions](agents/data-privacy.md) |
| **Workday:** beginning and finishing the day | [Policy](policies/workday.md) | [`workflow` plugin](plugins/workflow/README.md) |
| **Piece of work:** planning a task, then checking that it is finished | [Policy](policies/piece-of-work.md) | [`workflow` plugin](plugins/workflow/README.md) |
| **Session handoff:** stopping work with an agent and continuing it later | [Policy](policies/session-handoff.md) | [`workflow` plugin](plugins/workflow/README.md) |

## Use the policies

Read them as they are, or copy them and adapt them to your team. For data privacy, decide which tools are approved for which data.

## Use the agent instructions

Copy the file you need from `agents/` into your project, then have your agent load it:

- **Claude Code:** add a line to your project's `CLAUDE.md` with the path to your copy, such as `@docs/data-privacy.md`.
- **Other agents:** paste the content into the instructions file they read, such as `AGENTS.md`.

## Install the skills

In Claude Code:

```
/plugin marketplace add mirado00100/rules-n-regulations
/plugin install workflow@rules-n-regulations
```

Then run `/workflow:begin-day` and `/workflow:finish-day` around your workday. For a piece of work, run `/workflow:begin-work` to plan it, `/workflow:handoff-work` and `/workflow:handon-work` to stop and continue it, and `/workflow:finish-work` to check and close it. The [plugin's README](plugins/workflow/README.md) explains the skills and how to update them.

## License

[MIT](LICENSE)
