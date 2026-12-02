# Initiative rules

See [`README.md`](README.md) for the overview.

Definitions are quoted from Linear's docs so the rules here do not drift from
what the tool is built for. Where a rule is our own choice, it says so.

## Initiative — the long-running goal

> "Use initiatives to group projects around company objectives… across multiple
> projects and long timelines." — [linear.app/docs/initiatives](https://linear.app/docs/initiatives)

- **{{INITIATIVE}}** is our initiative. It has no end date; it is not
  "completed" while the work it stands for continues.
- An initiative owns **projects**, not issues. If you are about to add an
  issue directly to the initiative, it belongs in a project.
- Initiative status follows Linear's set: `Proposed`, `Planned`, `Active`,
  `Completed`, `Canceled`. {{INITIATIVE}} stays `Active`.
- New initiatives are rare and are a team decision (our rule). A second
  long-running goal, not a big feature, is the bar.
- Initiatives are available on all Linear plans; team-level initiatives need
  Business or Enterprise.
- Whether a project can sit under more than one initiative is not confirmed
  in Linear's docs. Do not rely on it.

## Project — the "epic"

> "A project is a grouping of issues that have a clear outcome or planned
> completion date." — [linear.app/docs/projects](https://linear.app/docs/projects)

A project is what other tools call an epic. Linear's Jira sync maps Jira epics
to projects ([linear.app/docs/jira](https://linear.app/docs/jira)).

- **It must be able to finish.** Every project states its outcome in one
  sentence in the description, and has a target date.
- **Size.** Linear recommends projects that "can be completed in 1–3 weeks with
  a team of 1–3 people" ([Linear Method](https://linear.app/method/scope-projects)).
  Larger work is split into milestones; if the milestones themselves are large
  and independent, split the project (a milestone can be converted to a
  project).
- **One lead.** The lead is accountable for status and project updates.
- **Linked to the initiative.** Every project sits under {{INITIATIVE}}.
- **Linked to the repo.** If the repo keeps plans or decision records for a
  project, link them from the project description, and link the Linear project
  back from them.
- **Naming** (our rule): the outcome, not the activity. `Public API v2`, not
  `Work on the API`.

## Milestone — a stage inside one project

> "Project milestones represent different stages in a project's lifecycle." —
> [linear.app/docs/project-milestones](https://linear.app/docs/project-milestones)

- A milestone belongs to **one** project; it cannot be shared.
- Use milestones for ordered stages where the next one depends on the
  previous (e.g. `Read endpoints` → `Write endpoints` → `Retire v1`).
- A target date is optional; set one if the stage has a real deadline.
- Do **not** use milestones as epics or as categories. If two milestones could
  ship in either order and by different people, they are probably two
  projects.

## Issue — one need, written as a PRD

- An issue belongs to a project, and to a milestone when the project has them.
- It describes **what** is needed and **why**, for the whole team. The
  technical **how** goes in the GitHub issue created from it. How to write
  one, and the handoff to GitHub, are in [`issues.md`](issues.md) (our rule).
- Aim for one GitHub issue, and one PR, per Linear issue. Split into several
  GitHub issues when the build is several independent PRs.
- Use **sub-issues** when work is "too large to be a single issue but too small
  to be a project" ([linear.app/docs/parent-and-sub-issues](https://linear.app/docs/parent-and-sub-issues)).
  Keep nesting to one level (our rule).
- **Labels (optional; rename or delete this rule):** `Ticket` (touches code)
  or `Task` (does not).

## Which level is this?

| The work… | Level |
| --- | --- |
| never ends; it is why the team exists | Initiative |
| has an outcome you could demo and a date it should be done by | Project |
| is a step that must finish before the next step of the same project | Milestone |
| is one need you can explain in a few sentences | Issue (→ GitHub issue → PR) |
| is several needs, but too small to be its own project | Issue with sub-issues |
