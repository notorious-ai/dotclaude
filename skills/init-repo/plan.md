# Phase 2: Plan Adapted Issues

Using the synthesis from Phase 1, produce an issue plan adapted for this
repository.

## Goal

A set of issues, ready to create, that establish this repository's
infrastructure by adapting the reference's patterns. Each issue must make
sense on its own; a reader should not need access to the reference to
understand what needs to exist or why.

## Assess the current state

Compare what the reference provides against what this repository already has.
For each infrastructure concern, decide: **Create**, **Skip**, or **Adapt**.

## Write the issues

One parent issue frames the initialization. Every other issue is a sub-issue
of it. The parent is the only issue that references the reference repository.

Issue bodies describe the problem space only: what needs to exist and why.
Implementation details belong in a first comment (the implementation notes),
not in the body. Skip the comment for trivially small issues.

Derive blocking relationships from actual technical dependencies, not from
the reference's ordering (which may reflect historical accident rather than
necessity).

## Plan output

Each issue in the plan must include a full draft body and implementation
notes (if applicable), trace back to its reference-repo source, and explain
any adaptations.

## Wait for approval

Present the plan in a format that invites refinement — the user will likely
iterate several rounds before approving. Expect feedback on individual
issues, ordering, scope, and phrasing.

**Stop here** unless the user explicitly asks to continue to Phase 3.

If proceeding, read `${CLAUDE_SKILL_DIR}/create.md` and begin Phase 3.
