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

## Proof of work

An issue is not done until there is verifiable evidence it is done. Before
closing an issue, post a proof comment demonstrating that each completion
criterion is satisfied. For trivial PRs the PR itself is sufficient proof,
but non-trivial or manual work requires explicit evidence.

Techniques:

- **API queries**: `gh api` outputs that confirm settings are applied,
  scanning is active, rulesets are in place, etc.
- **Workflow run links**: links to passing CI runs that cover the relevant
  checks.
- **Screenshots**: valuable for settings UIs and dashboards. If browsing
  tools are available, capture screenshots directly. Otherwise, ask the user
  to open a link and take a picture.
- **Post-merge verification**: some issues cannot be fully verified until
  their PR merges (e.g., branch protection rules that require status checks
  to exist). Plan a follow-up pass after merge to complete the proof.

Maintain a single proof comment per issue — edit it as evidence accumulates
rather than posting new comments.
