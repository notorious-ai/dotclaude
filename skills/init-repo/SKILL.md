---
name: init-repo
description: >-
  Initialize a repository with infrastructure by studying a reference repo's
  issues, PRs, and file structure, then creating adapted issues and PRs.
argument-hint: "<reference-owner/repo>"
disable-model-invocation: true
effort: high
---

# Initialize Repository Infrastructure

Initialize this repository by studying a reference repo and replicating its
infrastructure patterns, adapted to the current project.

## Reference repository

The user must provide a reference repository as the argument to this command.
If `$ARGUMENTS` is empty or missing, **stop and ask the user** which
repository to use as the reference before proceeding. Do not assume a default.

The reference repository must be specified as `owner/repo`
(e.g., `acme-corp/service-template`).

**Reference:** `$ARGUMENTS`

## Current repository

```!
gh repo view --json nameWithOwner,description,isPrivate,defaultBranchRef 2>/dev/null || echo "Not a GitHub repo or gh not authenticated"
```

```!
ls -1 2>/dev/null | head -30
```

```!
gh issue list --state all --limit 20 2>/dev/null || echo "No issues found"
```

## Detecting prior progress

If issues already exist on this repository that match the initialization
pattern (parent issue with infrastructure sub-issues), phases 1-3 may already
be complete. In that case, summarize what exists and ask the user which phase
to resume from.

---

## Workflow

The core of this skill is **Study** and **Plan**: deeply understanding the
reference repo's infrastructure, then producing an adapted plan for this
repository. These two phases are where the value is. Creating issues and
executing PRs are mechanical follow-through that the user drives when ready.

Each phase has detailed instructions in a standalone file within
`${CLAUDE_SKILL_DIR}/`. Read the relevant file when entering each phase.

### Core phases

| Phase | File | Purpose |
|-------|------|---------|
| 1. **Study** | `study.md` | Explore the reference repo's issues, PRs, files, and git history |
| 2. **Plan** | `plan.md` | Produce an adapted issue plan for this repository |

These two phases always run. Invest the effort here: thorough exploration,
careful synthesis, and iterative refinement of the plan with the user.

### Follow-through phases (user-driven)

| Phase | File | Purpose |
|-------|------|---------|
| 3. Create | `create.md` | Create issues on GitHub with linking and dependencies |
| 4. Execute | `execute.md` | Implement the issues as PRs (often a separate session) |

These phases proceed only when the user asks. Do not advance into them
automatically after completing the plan.

### Phase transitions

- **After Phase 1**: Present the synthesis. Wait for the user to confirm the
  patterns are correct.
- **After Phase 2**: Present the issue plan. Wait for the user to approve it
  (they may request revisions). **Stop here** unless the user explicitly
  asks to continue.
- **After Phase 3**: Present the created issues. Stop. Phase 4 is typically
  a separate Claude Code session.
- **During Phase 4**: Approve each PR merge individually.

## Style and conventions

This skill provides the process and infrastructure patterns as a baseline.
For all stylistic decisions (commit messages, PR titles, issue formatting,
linting, formatting tools), defer to the executing user's own preferences,
skills, and project configuration. Where the user has no stated preference,
follow the conventions observed in the reference repository.

---

## Begin

Read `${CLAUDE_SKILL_DIR}/study.md` and begin Phase 1.
