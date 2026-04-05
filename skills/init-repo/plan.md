# Phase 2: Plan Adapted Issues

Using the synthesis from Phase 1, produce an issue plan adapted for this
repository.

## Goal

A set of issues — ready to create — that establish this repository's
infrastructure by adapting the reference's patterns. Each issue must make
sense on its own; a reader should not need access to the reference to
understand what needs to exist or why.

## Assess the current state

Before planning, compare what the reference provides against what this
repository already has. Check the repository itself (files, settings,
existing issues) and the organization (org-level security policies, default
labels, coding agents, etc.).

For each infrastructure concern from the reference, decide:

- **Create** — absent and applicable.
- **Skip** — already in place, or not applicable.
- **Adapt** — applicable but needs changes (different language, different
  org context, concerns that should be merged or split differently).

## Write the issues

### Structure

One parent issue frames the initialization. Every other issue is a sub-issue
of it. The parent is the only issue that references the reference repository.

Remember: **issues describe the problem space only.** Each issue body states
what needs to exist and why. Implementation details belong in a comment (the
first comment serves as implementation notes for the implementer). Skip the
comment for trivially small issues.

### Dependencies

Establish blocking relationships where one concern technically requires
another to be in place first. Derive these from the actual technical
dependencies, not from the reference's ordering (which may reflect historical
accident rather than necessity).

### Adaptations

Adaptation decisions should emerge from comparing the reference against this
repository's context. Common reasons to diverge include: different
language/tooling, infrastructure that already exists, org-level settings that
cover a concern, or reference issues that are better merged or split for this
project. Document what changed from the reference and why in the plan output.

## Plan output

Present a numbered list of issues. For each:

1. **Title**
2. **Body** (full draft, not a summary)
3. **Implementation notes** (full draft for the first comment, if applicable)
4. **Blocks / blocked by**
5. **Reference** — which issue and/or PR from the reference repo this adapts
6. **Adaptation notes** — what changed and why

## Wait for approval

Present the plan to the user. They may approve, request changes, reorder,
merge, drop, or add issues. Iterate until approved.

**Stop here** unless the user explicitly asks to continue to Phase 3.

If proceeding, read `${CLAUDE_SKILL_DIR}/create.md` and begin Phase 3.
