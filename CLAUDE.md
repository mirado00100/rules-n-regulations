# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

How we work, written as rules that people and AI agents both follow. It is public, for anyone to adopt. The content comes in two forms:

- **Policies**: documents for people to read.
- **Agent instructions**: files for agents to load and follow (`CLAUDE.md`, `AGENTS.md`, skills), meant to be reused in other projects.

## Working on the content

- Write one file per topic, paired by filename: `policies/<topic>.md` for people, `agents/<topic>.md` for agents. When a rule changes in one, update its counterpart in the same change so both say the same thing.
- When the agent side is something to run rather than rules to load, write it as skills in a plugin, `plugins/<plugin>/skills/<name>/SKILL.md`, instead of an `agents/` file. Pairs, all in `plugins/workflow`: `policies/piece-of-work.md` with the `begin-work` and `finish-work` skills, `policies/session-handoff.md` with `handoff-work` and `handon-work`, and `policies/workday.md` with `begin-day` and `finish-day`. General work habits go in the `workflow` plugin; list each new skill in its `README.md`.
- `.claude-plugin/marketplace.json` lists the plugins so people can install them. After changing a skill, raise `version` in its `plugin.json` and run `claude plugin validate` on the plugin folder.
- Write for a public reader: use generic examples, and keep internal tools, people's names and company details out.
- Treat every agent instruction file except this one as content to edit. Only this root `CLAUDE.md` governs work in this repo.
