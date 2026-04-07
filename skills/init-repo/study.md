# Phase 1: Study the Reference Repository

Deeply explore the reference repository to understand how it was initialized.

## Goal

Produce a synthesis that captures everything needed to replicate the
reference's infrastructure pattern in a different repository. The synthesis
must be thorough enough that someone unfamiliar with the reference could
plan an adapted version from it alone.

Explore the reference's issues, pull requests, files, and git history.

Things the model might overlook:

- **Body vs. comments**: issue bodies describe the problem space; comments
  serve multiple roles (implementation notes, proof of completion, audit
  trail for settings changes). Don't treat comments as just discussion.
- **Proof of completion**: issues may require evidence before closing —
  screenshots, API query results, links to passing workflow runs. Study how
  the reference establishes proof.
- **What's not in version control**: some concerns (repo settings, security
  toggles, branch protection) are tracked as issues but resolved through API
  calls documented as comments, not through PRs.
- **What's not in the repo at all**: some infrastructure may be inherited
  from the organization rather than configured per-repo. Notice what's
  absent.

Make sure the synthesis captures:

- **The blocking graph with rationale.** Not just what blocks what, but why.
  Blocking is often partial: an issue may be workable in stages where early
  steps are independent but later steps depend on another issue (e.g., repo
  settings can start immediately, but some branch protection rules require
  CI status checks to exist, and some require code scanning to be enabled).
  The rationale matters because it may not apply to the new repo.
- **The issue-to-PR mapping, especially the exceptions.** Issues closed
  without PRs, issues that spawned multiple PRs, PRs not tied to any issue.
  The 1:1 assumption breaks often.

## Present to user

Share the synthesis and wait for confirmation before proceeding. The user
may correct misunderstandings, highlight patterns to prioritize, or flag
things to skip.

After approval, read `${CLAUDE_SKILL_DIR}/plan.md` and begin Phase 2.
