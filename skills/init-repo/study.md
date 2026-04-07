# Phase 1: Study the Reference Repository

Deeply explore the reference repository to understand how it was initialized.
The reference was provided as an argument to `/init-repo` and is referred to
below as `<ref>`.

## Goal

Produce a synthesis that captures everything needed to replicate the
reference's infrastructure pattern in a different repository. The synthesis
must be thorough enough that someone unfamiliar with the reference could
plan an adapted version from it alone.

## What to explore

Study the reference across these dimensions. Use `gh` CLI, local file reads,
and git history as appropriate. Parallelize where it helps.

- **Issues**: structure, hierarchy (parent/sub-issues), bodies, comments,
  labels, state transitions, blocking relationships. Pay attention to what
  goes in the issue body versus what goes in comments — this reflects the
  problem-space / solution-space split.

- **Pull requests**: which PRs implement which issues, the files they touch,
  how they relate to each other, merge order.

- **Files**: the infrastructure files that exist in the repo today (workflows,
  configuration, documentation, linter config, module definition, etc.) and
  their contents.

- **Git history**: how the infrastructure was built up over time. Was it
  incremental or monolithic? What was the branch and merge strategy?

A local clone of the reference (if available) is the richest source for
file contents and git history.

## What to synthesize

After exploring, distill the findings into a structured summary. The exact
format is up to you, but the synthesis must answer:

1. What infrastructure concerns does the reference address, and why?
2. How are the issues organized? (hierarchy, what's in bodies vs. comments,
   how completion is tracked)
3. What depends on what? (the blocking graph and the rationale behind it)
4. How did the issues become PRs? (mapping, merge order, commit granularity)
5. What infrastructure files exist and what is each one's purpose?

## Present to user

Share the synthesis and wait for confirmation before proceeding. The user may
correct misunderstandings, highlight patterns to prioritize, or flag things
to skip.

After approval, read `${CLAUDE_SKILL_DIR}/plan.md` and begin Phase 2.
