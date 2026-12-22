# Set up the handoff folder

Shared by `handoff-work` and `handon-work`, for when `~/.config/workflow/config.json` gives no usable folder.

The config is one file per computer, used from every project:

```json
{ "handoffFolder": "/absolute/path/to/handoffs" }
```

## No config, or no `handoffFolder` in it

1. Ask the user where to save handoffs, with this explanation: "This folder holds the handoff files from all your projects on this computer, so any session can find them and continue the work. Choose a private folder outside your repositories." Suggest `~/handoffs`.
2. If the chosen folder is inside a Git repository (`git -C <folder or its nearest existing parent> rev-parse --show-toplevel`), tell the user that Git could publish the handoffs, and confirm the choice.
3. Create the folder. Write its absolute path, with `~` expanded, to the config, keeping any other keys already there.

## The config names a folder that doesn't exist

Tell the user the path. It may be on a drive that isn't connected, or have been moved. Ask whether to create it or use another folder, then update the config if the path changes.

## The config isn't valid JSON

Show the user its content and ask before rewriting it.
