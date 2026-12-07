# Adopt checklist

Run this in the repo you copied the template into, not in the template repo.

- [ ] Replace every `{{…}}` placeholder (table in the template's
      [`README.md`](README.md)). `{{LINEAR_KEY_VAR}}` is the *name* of an
      environment variable (e.g. `LINEAR_API_KEY_ACME`), never the key itself.
      Check that no placeholder is left and no key was pasted in. Both
      commands print nothing when all is well, in PowerShell or any sh:

  ```sh
  git grep --untracked -nF "{{" -- .linear .mcp.json .github/ISSUE_TEMPLATE .github/PULL_REQUEST_TEMPLATE.md .github/CODEOWNERS
  git grep --untracked -nE "lin_api_[A-Za-z0-9]{8,}"
  ```

  The first command searches only the template's files: GitHub Actions
  workflows use `${{ … }}` expressions, which are not placeholders. Do not
  change them.
- [ ] If the default branch is not `main`, replace `main` in
      `.github/ISSUE_TEMPLATE/build-from-linear.yml`,
      `.github/ISSUE_TEMPLATE/config.yml`, `.linear/README.md` and
      `.linear/issues.md`.
- [ ] Edit the `Area` dropdown options in `bug_report.yml` and
      `feature_request.yml` to match your project.
- [ ] Fill in `.github/CODEOWNERS`, or leave it with no owner lines on purpose.
- [ ] Trim the optional parts you do not need. Each one appears in several
      files: remove it from all of them, so nothing points at a part that is
      gone.
  - **Accessibility:** in `.linear/issues.md`, the Accessibility section of
    the template, the `Accessibility` row of the Proof table, and the
    Accessibility heading and checkbox in the agent body template; in the Build
    spec form, the `Accessibility facts` field and the `Accessibility…` proof
    checkbox; in the PR template, "accessibility" in the Proof list.
  - **Proof rows that never apply** (e.g. Before / after in a repo with
    nothing to look at): the row in the `.linear/issues.md` Proof table and
    its checkbox in that file's agent body template, the matching checkbox in
    the Build spec form, and its word in the PR
    template's Proof list.
  - **All proof** (not recommended): everything above, plus the Proof section
    and step 3 in `.linear/issues.md`, the `Proof the PR must show` field in
    the Build spec form, the Proof section of the PR template, and "and shows
    the proof the GitHub issue asked for" in `.linear/README.md`.
  - **Labels:** either create the `Ticket` and `Task` labels in the Linear
    team, or delete the label rule in `.linear/initiatives.md`.
- [ ] In Linear: create the initiative, and connect Linear's GitHub
      integration to the repo. In the team's workflow settings, set the pull
      request automations to the states `.linear/README.md` names (PR opened →
      *In Review*, merged → *Done*), or change that file to match yours.
- [ ] If you are moving from another way of organising Linear, add a short
      section to `.linear/README.md` describing the old structure and how it
      maps to this one.
- [ ] Make sure `.claude/settings.local.json` is gitignored (copy the
      template's `.gitignore`, or add that line to yours). Then, yourself and
      not through an agent, set up the Linear MCP server on your machine and
      check `/mcp` shows it connected ([`.linear/mcp.md`](.linear/mcp.md)).
      Tell each contributor to do the same.
- [ ] Open **New issue** on GitHub and check all three forms and the planning
      link appear.
- [ ] New repo only: delete this file and replace `README.md` with your own.
