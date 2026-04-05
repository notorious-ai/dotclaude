# Phase 4: Execute PRs

Implement the initialization issues as pull requests. This phase is often
run in a separate Claude Code session from phases 1-3.

## Orientation (if new session)

1. Read the open issues (`gh issue list`).
2. Read the parent issue body and comments — the body contains a link to the
   reference repository. Extract the `owner/repo` from it.
3. Read each sub-issue to understand the plan and what remains open.
4. Study the reference repo's corresponding PRs
   (`gh pr list -R <ref> --state all`). If the reference is cloned locally,
   prefer reading files directly.

## Goal

Each open issue becomes either a PR (for code/config changes) or an audit
comment (for manual settings). By the end, all sub-issues are closed and
the parent issue reflects completion.

## Execution strategy

Group PRs by their blocking dependencies: independent PRs can run in
parallel (use the Agent tool with `isolation: "worktree"` to avoid
conflicts), dependent PRs wait for their blockers to merge. Rebase between
merges.

For each PR agent, provide the issue it closes, the reference PR to follow,
and the adaptations needed. The agent should study the reference PR's actual
diff and adapt it for this project.

Some issues (repo settings, security) require manual configuration via
`gh api` rather than PRs. These can proceed in parallel with any wave.
Settings that require admin access may need `gh auth switch`.

Present the execution plan to the user before starting.

## Merging

Merge PRs in dependency order. Each merge requires user approval. Rebase
remaining branches onto `origin/main` between merges and wait for CI before
proceeding.

## Completion

Verify all sub-issues are closed, then close the parent issue (or leave it
open if it serves as a living index). Summarize what was accomplished.
