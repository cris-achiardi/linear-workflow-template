# Adopt checklist

Run this in the repo you copied the template into, not in the template repo.

- [ ] Replace every `{{…}}` placeholder (table in the template's
      [`README.md`](README.md)). Check none are left:
      `grep -rn "{{" .linear .github .mcp.json` prints nothing.
- [ ] Edit the `Area` dropdown options in `bug_report.yml` and
      `feature_request.yml` to match your project.
- [ ] Fill in `.github/CODEOWNERS`, or leave it with no owner lines on purpose.
- [ ] Delete the optional parts you do not need: the Accessibility section and
      the Proof table in `.linear/issues.md`, the Accessibility field in the
      Build spec form, the Proof section in the PR template, the
      `Ticket` / `Task` label rule in `.linear/initiatives.md`.
- [ ] In Linear: create the initiative, and connect Linear's GitHub
      integration to the repo.
- [ ] If you are moving from another way of organising Linear, add a short
      section to `.linear/README.md` describing the old structure and how it
      maps to this one.
- [ ] Make sure `.claude/settings.local.json` is gitignored, then set up the
      Linear MCP server on your machine and check `/mcp` shows it connected
      ([`.linear/mcp.md`](.linear/mcp.md)). Tell each contributor to do the same.
- [ ] Open **New issue** on GitHub and check all three forms and the planning
      link appear.
- [ ] New repo only: delete this file and replace `README.md` with your own.
