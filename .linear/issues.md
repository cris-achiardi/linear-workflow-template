# Writing a Linear issue

See [`README.md`](README.md) for the overview.

A Linear issue is a **small PRD**: it says what we need, who it is for, and why.
Anyone on the team (designer, engineer, PM, or an agent) should be able to
read it and understand the intent without opening the code.

Technical depth lives one step later, in the **GitHub issue** created from it.
The proof that it was built right lives in the **PR**.

## Three places, three jobs

| | Linear issue | GitHub issue | PR |
| --- | --- | --- | --- |
| Answers | *What* do we need, and *why*? | *How* do we build it, and how will we show it works? | *Here it is*: does it match? |
| Written for | the whole team | whoever implements and reviews it | the reviewers |
| Evidence | links to the decision, if any | the decision to match, and the list of proof the PR must show | the proof itself |
| Lives in | Linear (`{{ISSUE_KEY}}-123`) | GitHub (`#123`) | GitHub |

```
Decision  (design file, doc or thread; optional)
└─ Linear issue  {{ISSUE_KEY}}-123   the PRD: intent, link to the decision
   └─ GitHub issue  #123            technical spec + the proof plan
      └─ PR                         the change + the proof; closes #123, mentions {{ISSUE_KEY}}-123
```

A Linear issue usually produces one GitHub issue. It may produce several when
the intent is one thing but the build is several independent PRs.

## Link the decision

If the work follows a decision made elsewhere (a design file such as Figma, a
doc, a meeting note, a thread), the Linear issue links to it. If the decision
has not been made yet, the Linear issue says so under *Open questions* rather
than guessing.

Link to the specific place (a frame, a section, a comment), not to the whole
file. Those get deleted or moved; if a linked decision no longer exists, say so
in the issue and write down the decision in words.

## The Linear issue

Write it so that someone who has never seen the repo understands it. Plain
words; if a technical term is unavoidable, explain it the first time it
appears. If it needs more than a screen, it is probably a project, or the
detail belongs in the GitHub issue.

### Template

```markdown
## What it is
One or two sentences.

## Why we need it / where it's used
Who needs it and where it shows up, labelled as an example if it is one.

## What it must do
What a person sees and does, or what the system does, as bullets.
- …

## Accessibility
Optional: delete if the work has no user interface.
- What a screen reader announces.
- Keyboard use and touch target sizes.
- What happens when the "reduce motion" setting is on.

## Done when
- [ ] Short checklist of things someone could check without reading code.
- [ ] It can be seen or tried, and it matches the decision.

## Decision
- <link to the frame, doc section or thread> (remove if none)

## Open questions
Decisions still to make, and who makes them. Remove if none.

+++ Agent notes

File names, interfaces, related decision records or issues.
This is the seed for the detailed GitHub spec later.

+++
```

Technical content is **allowed, not required**. It goes in the collapsed
**Agent notes** section at the bottom, so it does not crowd the part the whole
team reads. What does **not** belong in a Linear issue: file-by-file
implementation plans, interface tables, test plans, reproduction logs. Those go
in the GitHub issue.

### Example

**Weak** (a GitHub issue wearing a Linear issue's clothes):

> Add a `comment_drafts` table and save to it from `CommentForm#onChange`,
> debounced by 500 ms.

**Better:**

> **What it is:** A half-written comment is still there when you come back.
>
> **Why we need it:** Today a comment is lost if the page reloads or the
> person leaves to check something. People who write long comments have to
> start again.
>
> **What it must do:** Coming back to the page within 7 days shows the
> unfinished comment with the label "Draft restored" and a button to discard
> it.
>
> **Done when:** a reload keeps the text; discarding empties the box; posting
> the comment removes the draft.
>
> **Decision:** (link to the comment box frame)
>
> +++ Agent notes
>
> The comment box keeps its text only in memory today. Check whether drafts
> should follow the person across devices or stay in one browser.
>
> +++

## From Linear issue to GitHub issue

Security-sensitive work in a public repo does not follow these steps; see
[Security-sensitive work](#security-sensitive-work).

When work is ready to build, create the GitHub issue in `{{REPO}}` with the
**Build spec** form:

1. **Link back first.** The form's first field is the Linear issue:
   `{{ISSUE_KEY}}-123: <url>`. The Intent field is one sentence; do not
   restate the PRD.
2. **Technical spec.** Start from the Linear issue's Agent notes: what changes
   where, interfaces, test plan, risks, and the decision each choice comes
   from.
3. **Proof plan.** List the proof the PR must show, so the reviewer knows what
   to look for before the code exists (see below).
4. **Link it from Linear** (Linear's GitHub integration or a link
   attachment).

Agents creating the issue with `gh issue create` cannot fill in the form.
Write a body with the same headings, in the form's order, and delete the
optional ones that do not apply:

```markdown
### Linear issue
{{ISSUE_KEY}}-123: https://linear.app/{{WORKSPACE_SLUG}}/issue/{{ISSUE_KEY}}-123

### Intent
One sentence.

### Decision to match
(optional)

### Technical spec
…

### Accessibility facts
(optional)

### Proof the PR must show
- [ ] Before / after
- [ ] Every decided state
- [ ] In context
- [ ] Measured table
- [ ] Accessibility
- [ ] Test output

### Not checkable here
(optional)

### Out of scope
(optional)
```

If writing the GitHub issue shows the Linear issue was wrong (the need is
different, or bigger than it looked), fix the Linear issue first. The PRD
stays the source of truth for intent; the linked decision stays the source of
truth for the look or behaviour that was decided.

## Security-sensitive work

A Linear issue is seen by the workspace. An issue or PR in a public repo is
seen by everyone, including whoever would use the weakness before it is fixed.
So if this repo is public and the work fixes a security problem:

- **Nothing about it goes on public GitHub until the fix ships.** That covers
  issues, PRs, branches, commit messages, comments and follow-up issues, and
  the content of the Linear issue: its title, description and Agent notes.
- **Write the technical spec and the proof plan in a private place:** a draft
  [security advisory](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/fix-reported-vulnerabilities/create-repository-advisory)
  in this repo, or the Linear issue itself.
- **Build and review the fix in private too**, for example in the advisory's
  [temporary private fork](https://docs.github.com/en/code-security/tutorials/fix-reported-vulnerabilities/collaborate-in-a-fork).
- **After the fix ships**, publish the advisory, and then link it from Linear.
- **Agents: if you are not sure** whether the repo is public or the work is
  security-sensitive, ask the human before creating anything on GitHub.

In a private repo the normal steps apply. If it may become public later, keep
unfixed security problems out of its issues and PRs as well: they become
public with it.

## Proof: planned in the GitHub issue, shown in the PR

Trim this table once, when adopting the template: delete the rows that never
apply to this repo, and the matching options in the Build spec form and the PR
template (see the template's `ADOPT.md`). Per issue, the GitHub issue ticks the
rows that apply.

Reviewers judge work by seeing it. Every PR shows evidence that it does what
the GitHub issue asked, embedded in the PR body (not only attached to CI). The
GitHub issue says up front which of these apply:

| Proof | What it shows |
| --- | --- |
| **Before / after** | what changed, for any change to existing behaviour or appearance: the same thing on `main` and on the branch |
| **Every state** | each decided state (default, empty, loading, error, disabled…) |
| **In context** | the change inside a real screen or flow, nothing clipped or broken around it |
| **Measured** | a table of expected vs. actual values (size, timing, output, counts) |
| **Accessibility** | contrast, focus, what assistive technology is given, target sizes |
| **Test output** | tests or commands run and their result, for work with nothing to look at |

Rules for the proof:

- **Say what was not checked.** Anything the PR could not verify (a device, an
  environment, a tool it had no access to) is listed under *Not covered* in
  the PR, and becomes its own follow-up GitHub issue: the Build spec form if
  it belongs to the same Linear issue, otherwise the Bug report or Feature
  request form.
- **No secrets in proof.** Remove API keys, tokens and `Authorization`
  headers from any output before pasting it.
- **A known gap is written down, not hidden**: what was measured, who accepted
  it, and where it is recorded.
- **Findings from automated checks** (tests, linters, accessibility reports)
  are either fixed or explained in the PR.

## Example flow

1. A designer and an engineer decide how a restored comment draft should look
   and what its label says. The decision is recorded in a design file.
2. Linear issue `{{ISSUE_KEY}}-140` (example number): *"A half-written
   comment is still there when you come back"*. It says what a person sees,
   why (long comments are lost on reload), and links the decision. Agent
   notes: the text is kept only in memory today.
3. GitHub issue `#116`: where drafts are stored, the restored state, the
   discard button, and the proof plan: every state (no draft, draft restored,
   draft discarded), before / after of a reload, test output for the 7-day
   rule.
4. PR: the code, that proof, `Closes #116`, mentions `{{ISSUE_KEY}}-140`.
