# linear-workflow-template

> **This repo is unfilled on purpose.** Every `{{PLACEHOLDER}}` you see in
> `.linear/` and `.github/` is expected here: it is the blank an adopter fills
> in. Do not replace them in this repo; replace them in the repo you copy this
> into. Because of that, links in the issue forms point to
> `github.com/{{REPO}}/…` and do not resolve here.
>
> The same goes for `.mcp.json`: in this repo Claude Code will offer to enable
> a server named `linear-{{SERVER_SLUG}}`. Decline it. It has no key here,
> so it can only fail with a 401.

A Linear contribution model and the GitHub templates that go with it, with no
project-specific content and no automation beyond Linear's own GitHub
integration.

The model in one line: **a Linear issue is a small PRD (what and why, for the
whole team) → a GitHub issue is the technical spec and proof plan (how) → the
PR is the change and the proof.**

## What is in it

| Path | What it is |
| --- | --- |
| [`.linear/README.md`](.linear/README.md) | Where the work lives, the Initiative → Project → Milestone → Issue hierarchy, rules for agents |
| [`.linear/initiatives.md`](.linear/initiatives.md) | Rules for each Linear level and how to pick one |
| [`.linear/issues.md`](.linear/issues.md) | How to write a Linear issue as a PRD, hand it off to GitHub, and prove the work in the PR |
| [`.linear/mcp.md`](.linear/mcp.md) | Setting up the Linear MCP server so agents in this repo always reach this workspace |
| [`.mcp.json`](.mcp.json) | The project-scoped Linear MCP server; reads the API key from an environment variable |
| [`.github/ISSUE_TEMPLATE/build-from-linear.yml`](.github/ISSUE_TEMPLATE/build-from-linear.yml) | **Build spec** form: the GitHub issue created from a Linear issue |
| [`.github/ISSUE_TEMPLATE/bug_report.yml`](.github/ISSUE_TEMPLATE/bug_report.yml) | Bug report form; sends security reports to a private channel |
| [`.github/ISSUE_TEMPLATE/feature_request.yml`](.github/ISSUE_TEMPLATE/feature_request.yml) | Feature request form |
| [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml) | Disables blank issues; links to private security reporting and the planning rules |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | PR body: Summary, Scope, Testing, Proof, Not covered, Docs |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) | Empty of owners; comments explain what it does and how to fill it in |
| [`.gitignore`](.gitignore) | Keeps `.claude/settings.local.json` (per-machine Claude Code settings) out of git |
| [`ADOPT.md`](ADOPT.md) | The checklist to follow after copying |

## Placeholders

| Placeholder | Meaning | Example |
| --- | --- | --- |
| `{{WORKSPACE}}` | Linear workspace name | `Acme` |
| `{{SERVER_SLUG}}` | short name for this workspace's MCP server, used as `linear-<slug>`; one per workspace, shared by all its repos | `acme` |
| `{{WORKSPACE_SLUG}}` | workspace slug as it appears in Linear URLs (`linear.app/<slug>/issue/…`); only used in URLs, may differ from `{{SERVER_SLUG}}` | `acme-corp` |
| `{{TEAM}}` | Linear team that owns this repo's work | `Platform` |
| `{{ISSUE_KEY}}` | that team's issue prefix | `PLT` |
| `{{INITIATIVE}}` | the long-running Linear initiative | `Developer Platform` |
| `{{REPO}}` | GitHub `owner/name` | `acme/platform` |
| `{{LINEAR_KEY_VAR}}` | environment variable holding a contributor's Linear API key for this workspace; one name per workspace | `LINEAR_API_KEY_ACME` |

The default branch is written as `main`; [`ADOPT.md`](ADOPT.md) lists where to
change it if yours differs. CODEOWNERS owners are not a
placeholder; you add them yourself.

## How to adopt it

**Starting a new repo.** Click **Use this template** on GitHub, or run
`gh repo create OWNER/NAME --private --template cris-achiardi/linear-workflow-template`
(replace `OWNER/NAME`).
Then follow [`ADOPT.md`](ADOPT.md) and replace this README with your own.

**Adding it to an existing repo.** Copy only these into it:
`.linear/`, `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`,
`.github/CODEOWNERS`, `.mcp.json` and `.gitignore`. If the repo already has
any of them, merge by hand rather than overwrite (the PR template, CODEOWNERS,
`.mcp.json` and `.gitignore` especially: add the `linear-…` entry to its
`mcpServers`, and the `.claude/settings.local.json` line to its ignores). Then follow
[`ADOPT.md`](ADOPT.md); do not copy it or this README into the repo.
