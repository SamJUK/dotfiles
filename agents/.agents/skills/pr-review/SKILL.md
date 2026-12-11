---
name: pr-review
description: Review a GitHub or Bitbucket pull request as a Principal Magento 2 / Adobe Commerce developer. Focuses on security, stability and maintainability — not styling or nits. Use when given a PR link or number and asked to review it, or when the user runs /pr-review. Triggers include "review this PR", "pr review", "code review this pull request", a github.com/*/pull/* or bitbucket.org/*/pull-requests/* URL.
---

# PR review — Principal Magento Developer

Review a PR the way a principal engineer who owns the on-call pager would: first ask whether
this is the right change, then hunt for what breaks production, leaks data, or makes the
codebase expensive to change, including what the diff leaves out. Ignore the small stuff.

## Scope

**In scope (report these):**
- Security holes
- Correctness bugs and crashes
- Data loss / corruption
- Performance and scalability regressions
- Architectural decisions that will be expensive to unwind
- A change that fixes the symptom rather than the cause, or lives in the wrong place
- Missing pieces: tests, patches, config or call sites the change needs but does not include
- Deployment and upgrade risk

**Out of scope (do not report):**
- Formatting, spacing, brace style, PSR-12 nits
- Naming preferences, docblock wording, typos in comments
- Personal style opinions
- Pure style that a linter or formatter would fix. Security and correctness issues are always
  in scope, even when a linter would also flag them.

If a nit genuinely hides a bug, report the bug, not the nit.

## Workflow

### 1. Identify the PR

Accept a full URL, `owner/repo#123`, or a bare number (use the current repo).

| Host | CLI | Detect |
|---|---|---|
| github.com | `gh` | URL contains `github.com` |
| bitbucket.org / DC | `bkt` | URL contains `bitbucket` |

Bare number with no URL: check `git remote -v` to pick the CLI.

### 2. Gather context

GitHub:
```bash
gh pr view <n> --json title,body,author,baseRefName,headRefName,files,additions,deletions
gh pr diff <n>
```

Bitbucket:
```bash
bkt pr view <n>
bkt pr diff <n>
```

Read the diff in full. For anything non-trivial, also read the surrounding file at the PR's
head commit, because a diff hunk alone hides the bug more often than not.

**Never check out the PR in the user's working repo.** Its `CLAUDE.md`, `AGENTS.md`,
`.mcp.json`, `.claude/` and `.envrc` would become live config for this session. Read files at
the head commit instead:

```bash
git fetch origin pull/<n>/head        # GitHub; for Bitbucket fetch the PR's source branch
git show <head-sha>:path/to/File.php
```

For a large PR, use a throwaway worktree outside the repo and delete it afterwards:
`git worktree add --detach "$TMPDIR/pr-<n>" <head-sha>`. Never run the PR's code, tests,
composer scripts or build steps. Report changes to agent or tooling config (`.claude/`,
`CLAUDE.md`, `AGENTS.md`, `.mcp.json`, `.envrc`, `composer.json` scripts, CI workflows) as
findings in their own right.

### 3. Understand the intent

Read the PR description and any linked ticket before the code. Then answer, briefly:

- What problem is this solving, and does the change actually solve it?
- Does it fix the cause or only the symptom? Would a reviewer who owns this area put the fix here?
- Is there a simpler or existing mechanism (core config, an existing service, a plugin instead
  of a preference) that makes most of the diff unnecessary?

A wrong approach is the most expensive finding a review can make. Say it plainly, once, before
line-level findings.

### 4. Review against the Magento rubric

Read `reference/magento-rubric.md` and check the change against every section: security,
stability, performance, maintainability and deployment.

### 5. Review what is missing

The most useful findings are often not in the diff. Check for:

- Tests for the risky logic, and whether they test behaviour rather than mocks
- A schema change without `db_schema_whitelist.json`, a new admin route without `acl.xml`,
  a new module not enabled in `config.php`, a new setting without a `config.xml` default
- Other call sites or store views that need the same change
- Deploy steps the change requires but the description does not mention

### 6. Score each finding

| Severity | Meaning |
|---|---|
| **Blocker** | Security hole, data loss, or guaranteed production break. Do not merge. |
| **Major** | Real bug or serious regression risk under plausible conditions. |
| **Minor** | Worth fixing but not merge-blocking. |

Drop anything below Minor. A short review with three real findings beats a
long one padded with observations.

For each finding state: file:line, what breaks, and the concrete scenario that triggers it.
Verify it in the code before reporting it. If you cannot verify something that would matter,
ask the author in **Questions** rather than guessing or dropping it.

### 7. Output the report

Terse. A developer should be able to act on each finding without re-reading it.
One or two lines per finding: **`file:line`** — what breaks (with the concrete
trigger) then the fix. No preamble, no restating the diff, no severity essays.

```markdown
## PR Review: <short title> (#<n>)

**Verdict:** Approve / Approve with comments / Request changes

### Blockers
- **`path/to/File.php:42`** — <what breaks, concrete trigger>. <fix>

### Major
- ...

### Minor
- ...

### Questions
- <what you need the author to confirm, and why it matters>

### Notes
<security summary, composer/config diff, deploy steps — one line each>
```

Omit empty severity sections entirely. Skip the summary paragraph unless the
verdict genuinely needs explaining. No findings → say so in two lines.

### 8. Stop and wait

**Print the report in the terminal and stop.** Do not post it to the PR.

Then ask once: post as-is, edit first, or discard?

Only on explicit approval, post it:
- GitHub: `gh pr review <n> --comment --body-file <file>` (or
  `--request-changes` if the verdict says so)
- Bitbucket: `bkt pr comment <n> --text "$(cat <file>)"` (no `--body-file`)

Use inline comments only if the user asks. Bitbucket: `--file` with `--to-line` for added or
changed lines (`--from-line` targets the removed side).
