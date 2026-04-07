# Phase 3: Create Issues on GitHub

Create the issues approved in Phase 2.

## Goal

The approved plan exists as issues on GitHub: parent with sub-issues, linked
hierarchy, blocking relationships set, implementation-notes comments posted.

## Non-obvious mechanics

Do not fill paragraphs or wrap lines in issue and comment bodies. Write each
paragraph as a single long line; GitHub handles rendering. Hard-wrapped lines
produce unwanted line breaks on the website.

Link sub-issues to the parent via GraphQL (not available through `gh` CLI):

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

Set blocking relationships (this mutation name has changed before; fall back
to documenting in the parent issue if it fails):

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

Some actions (org-level settings, label management, rulesets) may require
admin access — this surfaces during execution, not issue creation.

## Present to user

Share the created issues. Stop here unless the user asks to continue.

If proceeding, read `${CLAUDE_SKILL_DIR}/execute.md` and begin Phase 4.
