# Phase 3: Create Issues on GitHub

Create the issues approved in Phase 2.

## Goal

The approved plan exists as issues on GitHub: parent with sub-issues, linked
hierarchy, blocking relationships set, implementation-notes comments posted.

## Issue creation

Create issues with `gh issue create`. Use HEREDOC for bodies to avoid shell
interpolation issues:

```bash
gh issue create --title "<title>" --body "$(cat <<'EOF'
<body>
EOF
)"
```

For issues with implementation notes, post them as the first comment
immediately after creation:

```bash
gh issue comment <N> --body "$(cat <<'EOF'
<implementation notes>
EOF
)"
```

## Hierarchy and dependencies

Link sub-issues to the parent using the GraphQL `addSubIssue` mutation:

```bash
PARENT_ID=$(gh issue view <parent> --json id -q .id)
CHILD_ID=$(gh issue view <child> --json id -q .id)
gh api graphql -f query="
  mutation {
    addSubIssue(input: {
      issueId: \"$PARENT_ID\",
      subIssueId: \"$CHILD_ID\"
    }) {
      issue { number }
      subIssue { number }
    }
  }
"
```

For blocking relationships, try:

```bash
BLOCKED_ID=$(gh issue view <blocked> --json id -q .id)
BLOCKER_ID=$(gh issue view <blocker> --json id -q .id)
gh api graphql -f query="
  mutation {
    addBlockedBy(input: {
      issueId: \"$BLOCKED_ID\",
      blockingIssueId: \"$BLOCKER_ID\"
    }) {
      issue { number }
      blockingIssue { number }
    }
  }
"
```

The blocking mutation name has changed before. If it fails, document the
intended relationships in a comment on the parent issue and note which need
to be set in the GitHub UI.

## Org-admin tasks

Some actions (org-level settings comments, label management, rulesets) may
require a different GitHub user with admin access. If so, ask the user how
to handle it — `gh auth switch` is an option.

## Present to user

Share the created issues. Stop here unless the user asks to continue.

If proceeding, read `${CLAUDE_SKILL_DIR}/execute.md` and begin Phase 4.
