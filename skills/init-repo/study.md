# Phase 1: Study the Reference Repository

Explore the reference repository to understand its infrastructure patterns.
The reference was provided as an argument to `/init-repo` and is referred to
below as `<ref>`.

## Parallel exploration

Launch four agents simultaneously to gather information. Each agent focuses
on one dimension of the reference repo.

### Agent 1 — Issues and comments

Fetch all issues, prioritizing infrastructure-related ones (settings, CI,
security, dependency management, housekeeping, documentation).

```
gh issue list -R <ref> --state all --limit 50
gh issue view <N> -R <ref> --comments
```

For each infrastructure issue, extract:
- Title and body (motivation, scope, definition of done)
- Comments (implementation notes, proof of completion, audit trail)
- Parent/child relationships (sub-issues)
- Labels and assignees
- Open/closed state and the reason (PR, manual, superseded)

### Agent 2 — Pull requests and diffs

```
gh pr list -R <ref> --state all --limit 50
gh pr view <N> -R <ref>
gh pr diff <N> -R <ref>
```

For each PR that relates to infrastructure:
- Which issue it closes or relates to
- The files it creates or modifies
- How the implementation evolved across commits (incremental vs. monolithic)
- The PR description structure (title style, body content)

### Agent 3 — File structure and contents

Read the reference repo's infrastructure files. If the reference is cloned
locally, read files directly (faster and more reliable). Otherwise use
`gh api` to fetch contents.

Priority files:
- `.github/workflows/*.yml` — CI, automation, security scanning
- `.github/dependabot.yml` — dependency monitoring configuration
- `.github/release.yml` — release notes categories
- Linter configuration (`.golangci.yml`, `.eslintrc`, etc.)
- Module/package definition (`go.mod`, `package.json`, etc.)
- `CLAUDE.md` and `.claude/` — Claude Code configuration
- `README.md` — badges, structure, links
- `docs/` — documentation framework, ADRs

For each file, note its purpose and how it relates to the issues/PRs.

### Agent 4 — Git history

```
git log --oneline --graph --all
```

If the reference is not cloned locally, use `gh api` to fetch recent commits.

Understand:
- The chronological order in which infrastructure was added
- How PRs layered onto each other
- Whether infrastructure was built incrementally or in bulk
- Branch naming conventions

## Synthesis

After all agents return, produce a structured summary covering:

1. **Infrastructure concerns** — Each concern the reference repo addresses,
   with a one-line description of what it does and why.

2. **Issue structure** — How the reference organizes its issues:
   - Parent/umbrella issue pattern
   - Sub-issue bodies: what goes in the body vs. comments
   - Definition-of-done patterns
   - Living-record issues (closed and reopened as an audit trail)

3. **Dependency graph** — Which issues block which, and the rationale for
   each dependency (e.g., "CI depends on module init because it needs code
   to build").

4. **PR mapping** — Which PR implements which issue, the merge order, and
   how many commits each PR contains.

5. **File inventory** — Every infrastructure file with its purpose, noting
   which issue/PR introduced it.

6. **Conventions** — Patterns observed in the reference repo's commit
   messages, PR titles, branch names, and tool choices. These serve as a
   fallback when the executing user has no stated preference.

## Present to user

Share the synthesis and wait for confirmation before proceeding to Phase 2.
The user may correct misunderstandings or highlight patterns to prioritize
or skip.

After approval, read `${CLAUDE_SKILL_DIR}/plan.md` and begin Phase 2.
