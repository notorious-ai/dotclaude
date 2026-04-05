# Phase 4: Execute PRs

Implement the initialization issues as pull requests. This phase is often run
in a separate Claude Code session from phases 1-3.

If entering this phase in a new session, first orient yourself:

1. Read the open issues on this repository (`gh issue list`)
2. Read the parent issue (`gh issue view <N> --comments`). The parent issue's
   body contains a link to the reference repository — extract the `owner/repo`
   identifier from that link.
3. Read each sub-issue to understand the plan and identify which are already
   closed (implemented) and which remain open.
4. Read the reference repository's corresponding PRs to understand the
   implementation pattern (`gh pr list -R <ref> --state all`).
5. Check whether the reference repo is cloned locally (the user may have
   placed it at a known path). If so, prefer reading files directly over
   `gh api` calls.

## 4.1 — Plan PR waves

Map each open issue to a PR. Group PRs into waves based on the blocking
relationships between their issues. PRs within a wave can execute in
parallel; waves execute sequentially.

Example wave structure:

```
Wave 1 (parallel):  Module init, Stale+Release, Docs
Wave 2 (sequential): CI workflows (needs module init merged)
Wave 3 (sequential): Dependabot (needs CI merged)
Manual (any time):   Repo settings, Security audit
```

Some issues (repo settings, security) may not produce PRs at all. They
require manual configuration via the GitHub UI or API, documented as
comments on the issue.

Present the wave plan to the user for approval before spawning agents.

### Wave coordination

Within a wave, all PRs launch simultaneously as parallel agents. Each agent
works in its own isolated git worktree, so there are no merge conflicts
between agents in the same wave. Do not merge any PR from a wave until all
agents in that wave have completed and been reviewed.

Between waves:
1. Merge all approved PRs from the previous wave
2. Rebase the next wave's branches onto the updated `origin/main`
3. Launch the next wave's agents

## 4.2 — Spawn agents per PR

For each PR, use the Agent tool with `isolation: "worktree"` so that each
agent gets its own copy of the repository without conflicts. Each agent
runs independently, creates its branch, commits, and opens a PR.

### Agent prompt structure

Each agent prompt should contain:

1. **Issue context**: The issue number, title, body, and implementation-notes
   comment. The agent's job is to close this issue.

2. **Reference PR**: The corresponding PR from the reference repository.
   Include the PR number, title, and either:
   - The diff (`gh pr diff <N> -R <ref>`), or
   - Paths to local files if the reference is cloned

   Instruct the agent to follow the reference PR's implementation closely,
   adapting for the current project (module path, tool versions, org-specific
   details).

3. **Branch name**: Specify the branch name to use.

4. **Commit guidance**: Instruct the agent to build the implementation
   incrementally across multiple commits rather than a single monolithic
   commit. Each commit should represent a logical step (e.g., "add test job",
   "add lint job", "add vulnerability scanning job" for a CI workflow).

5. **Verification commands**: What the agent should run to confirm the
   implementation works before creating the PR. Examples:
   - Build/test commands for the project's language
   - Linter checks
   - Workflow validation tools (e.g., `actionlint` for GitHub Actions)
   - Formatting checks

6. **PR creation**: Instruct the agent to create the PR using `gh pr create`,
   closing the relevant issue.

### Example agent prompt skeleton

```
You are implementing issue #<N> for <owner>/<repo>.

## Issue
<title>
<body>

## Implementation notes
<first comment content>

## Reference
Follow PR #<M> from <ref-owner>/<ref-repo>. Read the reference files at:
<paths or gh commands>

Adapt for this project:
- Module path: <current module>
- <other adaptation notes>

## Branch
Create branch: <branch-name>

## Commits
Build the implementation incrementally:
1. <first logical step>
2. <second logical step>
...

## Verify
Before creating the PR, run:
- <verification commands>

## PR
Create the PR with `gh pr create`, closing issue #<N>.
```

## 4.3 — Manual tasks

Some issues require manual configuration rather than code changes:

### Repository settings (if applicable)

Use `gh api` to configure settings where possible:
- General settings: `gh api repos/{owner}/{repo} -X PATCH -F <field>=<value>`
- Branch protection rulesets: `gh api repos/{owner}/{repo}/rulesets -X POST ...`
- Labels: `gh api repos/{owner}/{repo}/labels -X POST/DELETE ...`

Document each change as a comment on the settings issue.

Some settings require admin access. If the current user lacks permissions,
ask the user how to proceed. Options:
- Switch GitHub auth: `gh auth switch -u <admin-user>`, apply settings,
  then switch back: `gh auth switch -u <original-user>`
- Document the settings for the admin to apply later

### Security audit (if applicable)

Query current security settings and document the state:
- `gh api repos/{owner}/{repo}` (check `security_and_analysis` fields)
- `gh api repos/{owner}/{repo}/code-scanning/default-setup`
- `gh api repos/{owner}/{repo}/code-scanning/analyses`

Post a verification comment on the security issue with evidence that each
checklist item is satisfied.

## 4.4 — Review cycle

After agents complete their PRs, spawn a review agent for each PR (can be
parallel). Each review agent compares the PR against its reference
counterpart and reports discrepancies.

### Review agent prompt skeleton

```
Review PR #<N> on <owner>/<repo> against reference PR #<M> on <ref>.

## This PR
gh pr view <N>
gh pr diff <N>

## Reference PR
gh pr view <M> -R <ref>
gh pr diff <M> -R <ref>

If the reference repo is cloned locally, also read the final state of each
file at: <paths>

## Comparison criteria
1. File-by-file: are the generated files functionally equivalent to the
   reference? Note intentional adaptations vs. accidental omissions.
2. Commit structure: are commits incremental and logically scoped?
3. PR metadata: does the title and body follow the project's conventions?

## Output
For each file, report: MATCH, INTENTIONAL DIVERGENCE (explain), or
DISCREPANCY (explain what's wrong and how to fix it).
```

If review agents find discrepancies, spawn fix agents (with
`isolation: "worktree"`) to correct the PRs. Fix agents should amend or
add commits, then force-push the branch.

## 4.5 — Merge sequence

Merge PRs in dependency order. Between each merge:

1. Rebase all remaining open PR branches onto `origin/main`:
   ```bash
   git fetch origin
   git rebase origin/main
   git push --force-with-lease
   ```

2. Resolve any conflicts. For infrastructure files, prefer the incoming
   changes (the PR being rebased) and manually integrate any additions from
   the recently merged PR (e.g., README badges or sections).

3. Wait for CI to pass on the rebased PR before merging.

4. Close the corresponding issue if the PR's closing keyword doesn't
   auto-close it.

### Merge checklist

Before each merge:
- [ ] CI passes
- [ ] PR has been reviewed (by review agent or user)
- [ ] Branch is rebased on latest `origin/main`
- [ ] User approves the merge

## Completion

After all PRs are merged and manual tasks are complete:

1. Verify the parent issue's sub-issue checklist shows all items resolved.
2. Confirm all blocking relationships are satisfied.
3. Close the parent issue (or leave it open if it serves as a living index).
4. Summarize what was accomplished: issues closed, PRs merged, manual
   settings applied, anything remaining.
