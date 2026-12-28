# Set up the workflow folder

Shared by all the skills in this plugin, for when `~/.config/workflow/config.json` gives no usable folder.

The config is one file per computer, used from every project:

```json
{ "workflowFolder": "/absolute/path/to/workflow" }
```

## The config has `handoffFolder` but no `workflowFolder`

The setting had that name before version 0.4.0. Rename the key to `workflowFolder`, keep its path and any other keys, and tell the user. The folder and its files stay where they are.

## No config, or neither key in it

1. Ask the user which folder to use, with this explanation: "This folder holds your day file, work files and handoffs from all your projects on this computer, so any session can find them and continue the work. Choose a private folder outside your repositories." Suggest `~/workflow`.
2. If the chosen folder is inside a Git repository (`git -C <folder or its nearest existing parent> rev-parse --show-toplevel`), tell the user that Git could publish these files, and confirm the choice.
3. Create the folder. Write its absolute path, with `~` expanded, to the config, keeping any other keys already there.

## The config names a folder that doesn't exist

Tell the user the path. It may be on a drive that isn't connected, or have been moved. Ask whether to create it or use another folder, then update the config if the path changes.

## The config isn't valid JSON

Show the user its content and ask before rewriting it.
