# Linear MCP: one workspace per repo

How agents in this repo reach Linear, and how each contributor sets it up on
each machine they work from.

## Why a project-scoped server

Linear's hosted MCP server (`https://mcp.linear.app/mcp`) authenticates each
connection with OAuth, and one OAuth login is bound to one workspace. A
connector configured globally (for example the claude.ai Linear connector)
therefore follows whichever workspace was logged into last, in every repo.
Linear's docs acknowledge this and state that "each workspace needs its own
separate authentication context" ([docs](https://linear.app/docs/mcp), FAQ
"Can I authenticate with multiple Linear workspaces?").

This repo avoids that by committing a project-scoped server in
[`../.mcp.json`](../.mcp.json):

```json
{
  "mcpServers": {
    "linear-{{WORKSPACE_SLUG}}": {
      "type": "http",
      "url": "https://mcp.linear.app/mcp",
      "headers": { "Authorization": "Bearer ${{{LINEAR_KEY_VAR}}}" }
    }
  }
}
```

- The server authenticates with a **personal API key**, sent as
  `Authorization: Bearer <key>` (supported per the same docs page). A Linear
  API key is created inside one workspace and only reaches that workspace, so
  the repo is pinned to `{{WORKSPACE}}` regardless of any other Linear login.
- The key is **not** in the repo. Claude Code expands `${{{LINEAR_KEY_VAR}}}`
  from the environment of the process that launched it. Each contributor
  supplies their own key.
- When `headers.Authorization` is set, Claude Code does not fall back to
  OAuth. A missing or empty variable produces a 401, not a login prompt.
- Repos in the same workspace share one variable name, so one key per
  workspace per machine covers all of them.

## Setup, per machine

### 1. Create a key

In Linear, in the `{{WORKSPACE}}` workspace: **Settings → Security & access →
Personal API keys → New key**. Linear shows the key once; it cannot be
retrieved later. Create a separate key per machine, so a lost machine can be
revoked without touching the others. For read-only agents, enable only the
`Read` permission.

### 2. Put it in the environment

**Windows** (user scope, persists):

```powershell
setx {{LINEAR_KEY_VAR}} "lin_api_..."
```

**macOS / Linux** (zsh): add to `~/.zshenv`, which every zsh reads, including
non-interactive shells and shells started by terminal apps:

```sh
export {{LINEAR_KEY_VAR}}="lin_api_..."
```

Use `~/.bashrc` or `~/.profile` instead if your shell is bash.

### 3. Restart whatever launches Claude Code

A process inherits its environment when it starts; nothing already running
sees the new variable.

- **Windows:** `setx` only affects processes started afterwards. Restarting
  the terminal tab is not enough if the terminal app keeps background helper
  processes alive (Herdr's `herdr-core` does; check Task Manager for
  processes older than the `setx`). When in doubt, sign out and in, or
  restart.
- **macOS:** quit the terminal app fully (Cmd+Q) and reopen it.

### 4. Approve and verify

Run `claude` in the repo. Claude Code asks once whether to trust the servers
in `.mcp.json`; approve `linear-{{WORKSPACE_SLUG}}`. The approval is stored in
`.claude/settings.local.json` (`enabledMcpjsonServers`), which must stay
gitignored. Then run `/mcp`: `linear-{{WORKSPACE_SLUG}}` should show as
connected. Ask the agent to call `whoami` and check the workspace it reports.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `/mcp` shows `AUTH_HEADER_REJECTED` / HTTP 401 `invalid_token` | The variable is empty in Claude Code's process, so `Bearer ` was sent with no key | Check the shell without printing the key: `[bool]$env:{{LINEAR_KEY_VAR}}` (PowerShell) prints `False`, or `test -n "${{LINEAR_KEY_VAR}}" && echo set \|\| echo empty` (sh) prints `empty`. Restart the launching app per step 3 |
| Same 401, variable is set | Wrong or revoked key | Test it outside Claude (below). Create a new key if it fails |
| Variable never appears, even after restart | Name typo when it was saved (e.g. an extra `S`) | List variables: `[Environment]::GetEnvironmentVariables('User').Keys` (PowerShell) or `env \| cut -d= -f1 \| grep LINEAR` (sh, names only). The name must match `.mcp.json` exactly |
| Connected, but the agent sees another workspace's data | It is calling a global Linear connector, not this repo's server | Use the `linear-{{WORKSPACE_SLUG}}` tools. Optionally disable the global connector in `/mcp` |

Test a key without Claude Code (prints the workspace name only, never the
key):

```sh
curl -s https://api.linear.app/graphql \
  -H "Authorization: ${{LINEAR_KEY_VAR}}" -H "Content-Type: application/json" \
  -d '{"query":"{ organization { name urlKey } }"}'
```

## Rules

- Never commit a key, and never paste one into `.mcp.json`, an issue, a PR or
  a chat with an agent. Only the variable name is committed.
- Agents must not print key values. To check a variable exists, report its
  length or prefix (`lin_api_`), not the value.
- If you work across several Linear workspaces, give each its own variable
  name (one per workspace, not per repo) and keep them all in the same place
  (`setx` / `~/.zshenv`).
