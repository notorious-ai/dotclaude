# Phase 3: Create Issues on GitHub

Execute the approved plan from Phase 2. Create each issue, add implementation
notes, link the hierarchy, and establish blocking relationships.

## 3.1 — Create the parent issue

```bash
gh issue create --title "<title>" --body "$(cat <<'EOF'
<body>
EOF
)"
```

The parent issue is the only one that references the reference repository.
Include a link to the reference repo's equivalent parent issue.

If the plan calls for an org-level settings comment on the parent issue
(documenting what the organization already provides), this comment may need
to be posted by a different GitHub user with org admin visibility. Ask the
user how to handle this. If they want to switch users:

```bash
gh auth switch -u <admin-username>
gh issue comment <parent-number> --body "$(cat <<'EOF'
<org-level settings documentation>
EOF
)"
gh auth switch -u <original-username>
```

## 3.2 — Create sub-issues

For each sub-issue in the approved plan:

1. Create the issue:

```bash
gh issue create --title "<title>" --body "$(cat <<'EOF'
<body>
EOF
)"
```

2. If the plan includes implementation notes for this issue, add them as the
   first comment:

```bash
gh issue comment <N> --body "$(cat <<'EOF'
<implementation notes>
EOF
)"
```

Create issues in dependency order (foundational issues first) so that issue
numbers are predictable for cross-references.

## 3.3 — Link sub-issues to parent

Use the GraphQL `addSubIssue` mutation to establish the parent/child
hierarchy:

```bash
PARENT_ID=$(gh issue view <parent-number> --json id -q .id)

CHILD_ID=$(gh issue view <child-number> --json id -q .id)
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

Run this for each sub-issue. Execute the commands individually (not chained)
so that failures are visible.

## 3.4 — Set blocking relationships

GitHub supports issue dependencies via the `addSubIssueToIssue` type
mutations, but the blocking/dependency mutations are less stable. Try:

```bash
# Make issue <blocked> blocked by issue <blocker>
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

If the mutation fails (the blocking API has changed names before), fall back
to documenting the intended blocking relationships in a comment on the
parent issue and note which must be set manually in the GitHub UI.

## 3.5 — Verify

After all issues are created:

1. List the issues to confirm they exist:
   ```bash
   gh issue list --state open --limit 20
   ```

2. Verify the parent issue shows sub-issues:
   ```bash
   gh issue view <parent-number>
   ```

3. Spot-check one or two issue bodies on GitHub to confirm formatting
   renders correctly (paragraph breaks, checkboxes, links).

## Present to user

Share the list of created issues with their URLs. Summarize:
- How many issues created
- The dependency graph
- Any manual steps remaining (blocking relationships, org settings, etc.)

Ask whether to proceed with Phase 4 (execution) or stop here. Phase 4 is
often run in a separate Claude Code session, particularly if the user wants
to review the issues first or coordinate with a team.

If proceeding, read `${CLAUDE_SKILL_DIR}/execute.md` and begin Phase 4.
