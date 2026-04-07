# Phase 4: Execute PRs

Implement the initialization issues as pull requests. This phase is often
run in a separate Claude Code session from phases 1-3.

## Goal

Each open issue becomes either a PR (for code/config changes) or an audit
comment (for manual settings). By the end, all sub-issues are closed and
the parent issue reflects completion.

If this is a new session, orient by reading the open issues — the parent
issue links to the reference repository.

## Non-obvious mechanics

Use the Agent tool with `isolation: "worktree"` for parallel PR work to
avoid conflicts between agents.

Settings that require admin access may need `gh auth switch`.

Each merge requires user approval.
