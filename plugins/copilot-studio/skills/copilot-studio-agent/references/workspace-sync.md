# Workspace and sync

Three tools can keep a Copilot Studio agent as local files. Use whichever the user has.

## Power Platform CLI (`pac copilot`)

Sign in first: `pac auth create` (then `pac auth list` / `pac auth select` to pick the
profile for the right environment).

| Goal | Command |
| --- | --- |
| List agents in an environment | `pac copilot list --environment <env-id>` |
| Download an existing agent | `pac copilot clone --bot <agent-id-or-schema-name> --environment <env-id> --output-dir <folder>` |
| Bring server changes down | `pac copilot pull` (inside the workspace, or `--project-dir <folder>`) |
| Send local changes up | `pac copilot push` |
| New agent, files only | `pac copilot init --name "<Name>" --publisher-prefix <prefix> --project-dir <empty-folder>` |
| New agent, created live in one step | add `--environment <env-id>` to `init` |
| Build a solution zip | `pac copilot pack --publisher-prefix <prefix> --project-dir <folder> --output-path out` |
| Publish | `pac copilot publish --bot <agent-id>` |

Things that trip people up:

- `clone` writes into a subfolder named after the agent; that folder must be empty.
- `init` needs an empty project folder.
- `pull` and `push` only work inside a folder created by `clone` or `init`; they read the
  environment from the workspace's sync metadata, so they take no `--environment`.
- If the same item changed on the server and locally, `push` stops. Run `pull`, resolve,
  push again.
- `pack` is local only and needs no sign-in, so it is safe in a build pipeline. It does not
  deploy; follow it with `pac solution import`.

## Copilot Studio CLI (`msagent`, preview)

Preview software. Useful when the team wants deployments and evaluations from the terminal.

```powershell
msagent env list
msagent agent list --environment-id '<env-id>' --limit 50
msagent agent create --agent-type MCSAgent `
  --mcs-clone-agent-id '<agent-id>' --mcs-clone-environment-id '<env-id>' `
  --project 'C:\AgentProjects\MyAgent'
msagent agent show --project 'C:\AgentProjects\MyAgent'
msagent deployment list --project 'C:\AgentProjects\MyAgent'
```

Add the `.mcs` folder to `.gitignore`: it holds local connection information. Do not copy
another developer's `.config` or `.mcs` folders.

## VS Code extension

The Copilot Studio extension clones agents, validates YAML with IntelliSense, shows errors
in the Problems pane (`Ctrl+Shift+M`) and applies changes back. If the user works in
VS Code, let it validate your edits before they apply them.

## Source control

Put the workspace in Git so every change is reviewable. Commit before each `pull` so a bad
merge can be undone.
