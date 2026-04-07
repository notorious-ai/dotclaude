# Phase 4: Execute PRs

Implement the initialization issues as pull requests. This phase is often
run in a separate Claude Code session from phases 1-3.

## Goal

Each open issue becomes either a PR (for code/config changes) or an audit
comment (for manual configuration that lives outside version control). Not
all issues produce PRs. By the end, all sub-issues are closed and the parent
issue reflects completion.

If this is a new session, orient by reading the open issues — the parent
issue links to the reference repository.

## Non-obvious mechanics

Use the Agent tool with `isolation: "worktree"` for parallel PR work to
avoid conflicts between agents.

Some settings require admin access. The agent operates under the current
`gh` credentials but cannot switch accounts itself. Check current permissions
with `gh api repos/OWNER/REPO --jq '.permissions'` and discover who has
admin with `gh api repos/OWNER/REPO/collaborators`. If the current user
lacks the required permissions, ask the user to switch credentials.

Each merge requires user approval.
