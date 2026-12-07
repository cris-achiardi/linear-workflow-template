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

**Steps 1–3 are for the human, in their own terminal, never through an
agent.** They handle the key itself, and anything an agent runs or reads ends
up in its session transcript. An agent that finds the server disconnected
points its human to this section and stops; it does not ask for the key or
run these commands.

### 1. Create a key

In Linear, in the `{{WORKSPACE}}` workspace: **Settings → Security & access →
Personal API keys → New key**. Linear shows the key once; it cannot be
retrieved later. Create a separate key per machine, so a lost machine can be
revoked without touching the others. For read-only agents, enable only the
`Read` permission.

### 2. Put it in the environment

Do not type the key into a command line: shells save command lines to a
history file in plain text.

**Windows** (PowerShell, user scope, persists). The command prompts for the
key, so only the prompt, not the key, is saved in history:

```powershell
$k = Read-Host 'Paste your Linear key'; setx {{LINEAR_KEY_VAR}} $k; Remove-Variable k
```

**macOS / Linux** (zsh): open `~/.zshenv` in a text editor and add the line
below. `~/.zshenv` is read by every zsh, including non-interactive shells and
shells started by terminal apps:

```sh
export {{LINEAR_KEY_VAR}}="lin_api_..."
```

If your shell is bash, put the same line in `~/.bash_profile` (macOS) or
`~/.profile` (Linux) instead. If you keep your dotfiles in a git repo, put the
line in an untracked file and `source` it from there, so the key is never
committed.

### 3. Restart whatever launches Claude Code

A process inherits its environment when it starts; nothing already running
sees the new variable.

- **Windows:** `setx` only affects processes started afterwards. Restarting
  the terminal tab is not enough if the terminal app keeps background helper
  processes alive (Herdr's `herdr-core` does; check Task Manager for
  processes older than the `setx`). When in doubt, sign out and in, or
  restart.
- **macOS:** quit the terminal app fully (Cmd+Q) and reopen it, so it and any
  helper processes start fresh.
- **Linux:** for bash with `~/.profile`, log out and back in. For zsh, a new
  terminal is enough.

### 4. Approve and verify

Run `claude` in the repo. Claude Code asks once whether to trust the servers
in `.mcp.json`; approve `linear-{{WORKSPACE_SLUG}}`. The approval is stored in
`.claude/settings.local.json` (`enabledMcpjsonServers`), which must be
gitignored (the template's `.gitignore` does this). Then run `/mcp`:
`linear-{{WORKSPACE_SLUG}}` should show as connected. Ask the agent to call
`whoami` and check the workspace it reports.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `/mcp` shows `AUTH_HEADER_REJECTED` / HTTP 401 `invalid_token` | The variable is missing or empty in Claude Code's process, so no valid key was sent | Run **Is the key set?** below. If it says `False` / `empty`, redo step 2; if it says `True` / `set` in a new terminal, restart the launching app per step 3 |
| Same 401, variable is set | Wrong or revoked key | Run **Does the key work?** below. Create a new key if it fails |
| Variable never appears, even after restart | Name typo when it was saved (e.g. an extra `S`) | Run **Which variables exist?** below. The name must match `.mcp.json` exactly |
| Connected, but the agent sees another workspace's data | It is calling a global Linear connector, not this repo's server | Use the `linear-{{WORKSPACE_SLUG}}` tools. Optionally disable the global connector in `/mcp` |

None of these commands print the key. Do not swap them for `echo`,
`printenv`, `env` without `cut`, or `curl -v` / `--trace`: each of those
prints the key.

**Is the key set?** Prints `True`/`False` or `set`/`empty`.

```powershell
[bool]$env:{{LINEAR_KEY_VAR}}
```

```sh
[ -n "${{{LINEAR_KEY_VAR}}}" ] && echo set || echo empty
```

**Which variables exist?** Prints names only.

```powershell
[Environment]::GetEnvironmentVariables('User').Keys
```

```sh
env | cut -d= -f1 | grep LINEAR
```

**Does the key work?** Tests it without Claude Code. Prints the workspace name
and slug on success, or `Authentication required` on failure. Linear's GraphQL
API takes a personal key as the bare header value, with no `Bearer` (unlike
`.mcp.json`, where the MCP server accepts `Bearer`); do not add one.

Windows PowerShell (5.1 or 7). Do not use `curl` here: in Windows PowerShell
5.1 it is a different command, and its error message prints the header,
key included.

```powershell
(Invoke-RestMethod https://api.linear.app/graphql -Method Post -ContentType 'application/json' -Headers @{ Authorization = $env:{{LINEAR_KEY_VAR}} } -Body '{"query":"{ organization { name urlKey } }"}').data.organization
```

macOS, Linux, Git Bash:

```sh
curl -s https://api.linear.app/graphql \
  -H "Authorization: ${{{LINEAR_KEY_VAR}}}" -H "Content-Type: application/json" \
  -d '{"query":"{ organization { name urlKey } }"}'
```

## Rules

- Never commit a key, and never paste one into `.mcp.json`, an issue, a PR or
  a chat with an agent. Only the variable name is committed.
- Agents must not print key values, or run any command that contains one. To
  check a variable, use the commands under Troubleshooting, which print only
  `set`/`empty` or names.
- **If a key was exposed, revoke it.** If a key was ever printed in a terminal
  or an agent session, pasted anywhere, or committed, revoke it in Linear
  (**Settings → Security & access → Personal API keys**) and create a new one.
  Deleting the text afterwards does not undo the leak.
- If you work across several Linear workspaces, give each its own variable
  name (one per workspace, not per repo) and keep them all in the same place
  (`setx` / `~/.zshenv`).
