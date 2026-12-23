# 1. Keep all handoffs in one folder per computer

Date: 2026-12-22. Status: accepted. The setting was renamed to `workflowFolder` in [ADR 2](0002-one-day-file.md).

## Context

Handoff files were saved in each project's root folder. They needed a global Git ignore rule, `git clean -fdx` could delete them, worktrees needed special handling, and a session could only find the handoffs of the project it was opened in.

## Decision

- All handoffs go in one folder that the user chooses, as `<folder>/<project>/handoff-<topic>.md`.
- The folder's path is stored in `~/.config/workflow/config.json`, as `handoffFolder`. The skills ask for it when it is missing.
- Each handoff says where the work is, because its own location no longer does.

## Alternatives for the setting

- **Plugin `userConfig`:** Claude Code does the prompting, so the skill can't ask and explain when the folder is first needed, and other agents can't use the setting.
- **The plugin's data folder:** deleted by default when the plugin is uninstalled.
- **`~/.claude/CLAUDE.md`:** loads in every conversation, even when unused.

## Consequences

- The skills no longer change or need Git ignore rules.
- The folder is outside the projects, so Claude Code may ask for permission to use it.
- A handoff isn't backed up unless the user's chosen folder is.
