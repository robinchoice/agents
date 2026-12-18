# Agents

A dashboard for keeping Claude Code, Codex and OpenCode in sync on one workstation. It shows which tools each agent can use, when scheduled jobs last ran and which configuration changes need attention.

![Dashboard overview showing a missing MCP server, two skills missing in Codex, automation schedules and recent changes](docs/overview.png)

*The screenshot uses synthetic data. The live dashboard and its snapshots are private.*

## Why a hook stopped firing

In the example above, `review.sh` should run when an agent creates an issue. Its trigger still matches `mcp__tracker__create_issue`, but the `tracker` server has been removed. The hook stays installed and silently stops running for that tool.

The [Python collector](collect.py) extracts the server name from each MCP trigger and checks it against the configured servers. When a name is missing, the dashboard shows the hook, the unmatched trigger and the settings file to inspect. After updating the trigger, the next snapshot confirms whether the warning has cleared.

## How it works

- **Collect.** Python 3.11+ reads JSON and TOML configuration, counts recent Claude Code and Codex sessions from local files, and queries OpenCode’s SQLite database in read-only mode. The collector uses only the Python standard library.
- **Combine.** The collector maps session paths back to projects, checks rules and skills across agents, and combines Savor workflows with systemd user jobs in a single JSON snapshot.
- **Display.** The [browser app](site/app.js) loads the snapshot and renders searchable views in English or German. A static web server is enough.

## Adapting the dashboard

The collector assumes a specific Linux workstation layout. Start with the directory definitions in [collect.py](collect.py) and adapt the configuration sources and project paths to your environment. The [systemd units](systemd/) show how to refresh the snapshot on a schedule or when files change.

Keep `site/data.json` private. It can contain local paths, project names, rules and notes. Git ignores the file, but anyone who can load the dashboard can also download its snapshot.
