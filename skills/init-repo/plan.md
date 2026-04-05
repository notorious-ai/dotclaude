# Phase 2: Plan Adapted Issues

Using the synthesis from Phase 1, produce an issue plan adapted for the
current repository. The plan captures what infrastructure to establish, how
the issues relate to each other, and what order they should be implemented.

## Assess the current state

Before planning, check what the current repository already has:

- Existing workflows in `.github/workflows/`
- Module/package definition (`go.mod`, `package.json`, etc.)
- Linter configuration
- Dependabot configuration
- Documentation structure
- CLAUDE.md or `.claude/` directory
- Branch protection rules (`gh api repos/{owner}/{repo}/rulesets`)
- Security settings (`gh api repos/{owner}/{repo}` — check `security_and_analysis`)
- Existing issues that may already track some of this work

For each infrastructure concern from the reference, decide:

- **Create** — The concern is absent and applicable.
- **Skip** — Already in place, or not applicable to this project.
- **Adapt** — The concern exists in the reference but needs significant
  changes for this project (different language, different tooling, different
  org context).

## Adaptation heuristics

These are common reasons to diverge from the reference. Apply the ones that
are relevant:

- **Language/framework**: The reference may use Go-specific tooling
  (golangci-lint, govulncheck). Substitute the equivalent for this project's
  language.

- **Existing infrastructure**: If the current repo already has CI, don't
  create a CI issue. Instead, note what exists and whether it needs updates.

- **Org-level settings**: Check what the organization already provides
  (security policies, default labels, coding agents, branch protection).
  Document org-level settings in the parent issue rather than creating
  separate sub-issues.

- **First repo in org**: If this is the first repository, frame settings
  issues as establishing baselines rather than aligning with existing
  conventions.

- **Tool consolidation**: The reference may have separate issues for related
  concerns (e.g., Claude Code as its own issue). Consider folding tightly
  coupled concerns into a single issue (e.g., Claude-assisted review as part
  of Dependabot automation).

- **Dependency reordering**: If a concern unblocks others in this project
  differently than in the reference (e.g., security features needed before
  CI can upload scan results), reorder accordingly.

## Issue structure

The plan should follow this structure, observed in the reference:

### Parent issue

One umbrella issue that frames the entire initialization. It:
- Describes what this repository is for
- Explains why infrastructure matters before feature work
- References the reference repository (this is the only issue that does so)
- Stays open until all sub-issues close

### Sub-issues

Each sub-issue covers one infrastructure concern. The body contains:
- **Motivation**: Why this concern matters (the problem, not the tool)
- **Scope**: What this issue covers
- **Completion criteria**: A checklist or prose description of what "done"
  looks like

Implementation details (the "how") belong in a **first comment** on the
issue, not in the body. This keeps the body readable for stakeholders while
giving implementers the technical details. Skip the implementation comment
for trivially small issues.

### Living-record issues

Some concerns (like repository settings) track configuration that lives
outside version control. These issues serve as an audit trail: closed when
the initial batch is complete, reopened whenever subsequent changes are
made. Each open/close cycle leaves a comment thread documenting what changed.

## Dependency graph

Establish blocking relationships between issues. The graph follows from
technical dependencies:

- **Module/project init** is typically foundational (CI needs code to
  build/test)
- **CI** depends on init (and possibly security, if CI uploads scan results
  to a security feature)
- **Dependency automation** depends on CI (auto-merge gates require CI to
  exist)
- **Settings** and **housekeeping** (stale issues, release notes) are
  typically independent

Present the graph visually:

```
Parent (umbrella)
 |-- Concern A  (independent)
 |-- Concern B  (independent; unblocks D)
 |-- Concern C  (foundational; unblocks D)
 |-- Concern D  (blocked by B + C)
 |-- Concern E  (blocked by D)
 |-- Concern F  (independent)
```

## Plan output

Present a numbered list of issues. For each:

1. **Title**
2. **Body** (full draft, not a summary)
3. **Implementation notes** (full draft for the first comment, if applicable)
4. **Blocks / blocked by** (referencing other issues in this plan by number)
5. **Reference** — which issue and/or PR from the reference repo this adapts
6. **Adaptation notes** — what changed from the reference and why

Use the `/plan` mode if available, so the user can review and iterate before
committing to creation.

## Wait for approval

Present the plan to the user. They may:
- Approve as-is
- Request changes to individual issues
- Reorder or merge issues
- Drop issues
- Add issues not in the reference

Iterate until the user approves.

After approval, read `${CLAUDE_SKILL_DIR}/create.md` and begin Phase 3.
