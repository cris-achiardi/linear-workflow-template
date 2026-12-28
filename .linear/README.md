# Linear contribution model

How people and their agents plan and track work on this repo in Linear.
This folder is the source of truth for **how we use Linear**; Linear itself is
the source of truth for **what the work is**.

## Where the work lives

| | |
| --- | --- |
| Workspace | `{{WORKSPACE}}` |
| Team | `{{TEAM}}` (issue key `{{ISSUE_KEY}}`) |
| Long-running work | the **{{INITIATIVE}}** initiative (see [`initiatives.md`](initiatives.md)) |

Code, review and merge stay on GitHub (`{{REPO}}`).
Linear holds the plan, the intent and the status; GitHub holds the technical
spec and the change.

**Linear issues are PRDs.** They explain what is needed and why, in words the
whole team understands. Each one links to wherever the decision behind it was
made (a design file, a doc, a thread), if there is one, and is turned into one
or more GitHub issues, which carry the technical depth and the plan for the
proof the PR must show. See [`issues.md`](issues.md).

## The hierarchy

Linear has four levels. Each one has a single job; do not use one level to
stand in for another.

```
Initiative   {{INITIATIVE}}                ongoing, no end date
└─ Project   e.g. Public API v2            finite: an outcome and a target date
   └─ Milestone  e.g. "Read endpoints"     a stage inside one project
      └─ Issue   {{ISSUE_KEY}}-123          one need, written as a PRD (sub-issues if needed)
         └─ GitHub issue  #123             the technical spec for building it
            └─ PR                          the change
```

The rules for each level, and how to decide which level a piece of work
belongs to, are in [`initiatives.md`](initiatives.md).

### Why not "milestones as epics"

Linear has no epic type. Its own Jira sync maps a Jira **epic to a Linear
project**, not to a milestone ([docs](https://linear.app/docs/jira)). A
milestone has only a name, optional date, description and completion
percentage: no lead, no status, no project updates, and it cannot be shared
across projects or teams. Using milestones as epics would also force all the
long-running work into one project that never closes, which Linear advises
against ("we encourage projects to have a clear start and end",
[docs](https://linear.app/docs/projects)).

## Rules for agents

- **Use this repo's Linear server.** Call the `linear-{{SERVER_SLUG}}` tools,
  not a global Linear connector, which may be logged into another workspace.
  If the server is not connected, point the human to the setup in
  [`mcp.md`](mcp.md) and stop: those steps are theirs to run. Never ask for,
  print, or run a command containing an API key. To diagnose, use only the
  checks under Troubleshooting in `mcp.md`.
- **Read, then write.** Check the issue, its project and milestone before
  starting. Do not create projects, milestones or initiatives on your own:
  propose them to the human you are working for.
- **Write Linear issues for people, not for the compiler.** Follow
  [`issues.md`](issues.md): problem, who it is for, why now, what done looks
  like. Technical notes go in a collapsible `Agent notes` section; the full
  technical spec goes in the GitHub issue.
- **Linear issue → GitHub issue → PR.** Before building, create the GitHub
  issue (the "Build spec" form) that links back to `{{ISSUE_KEY}}-123`. The PR
  closes the GitHub issue, mentions `{{ISSUE_KEY}}-123` so Linear links them,
  and shows the proof the GitHub issue asked for.
- **Security-sensitive work stays private until the fix ships.** In a public
  repo, do not create the GitHub issue or a public PR for it. Follow
  [Security-sensitive work](issues.md#security-sensitive-work).
- **Not everything starts in Linear.** Bug reports and feature requests can
  live only on GitHub: their PR closes the GitHub issue and writes
  `Linear: none`. If one turns out to need planning, create the Linear issue
  then and link both ways. Never invent a Linear key.
- **Status moves with the PR.** Linear's GitHub integration moves a Linear
  issue to *In Review* when a PR that mentions its key opens, and to *Done*
  when it merges. Do not also move it by hand. If the integration is not
  connected, move it by hand at those same two moments. Never mark work Done
  that has not merged to `main`.
- **No other automation.** Linear's GitHub integration is the only link
  between Linear and GitHub in this model. Adding webhooks, bots or sync jobs
  is a team decision; record it wherever the team keeps its decisions before
  adding any.
- **Permissions.** Some contributors may be workspace guests and cannot create
  labels, projects or initiatives (the API returns 403). Ask a workspace admin;
  do not work around it.

## Files

| File | What it covers |
| --- | --- |
| [`README.md`](README.md) | This overview: where work lives, the hierarchy, agent rules |
| [`initiatives.md`](initiatives.md) | Rules for initiatives, projects, milestones and issues |
| [`issues.md`](issues.md) | How to write a Linear issue as a PRD, hand it off to a GitHub issue, and prove the work in the PR |
| [`mcp.md`](mcp.md) | Connecting agents to this workspace through the Linear MCP server, per machine |
