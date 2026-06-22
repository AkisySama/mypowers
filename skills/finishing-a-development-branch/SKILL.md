---
name: finishing-a-development-branch
description: Use when branch-based implementation is complete and Akisy needs local merge, push, keep, or discard options
---

# Finishing A Development Branch

## Overview

Finish branch-based work for this personal fork. Default to local integration, not PR creation.

**Core principle:** verify proportionally, detect environment, present personal-repo options, execute only the chosen action.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

## Step 1: Verify Proportionally

Run verification appropriate to task tier:

| Tier | Verification before finishing |
|------|-------------------------------|
| Light | Diff inspection plus focused syntax/frontmatter/config check |
| Standard | Targeted tests or commands covering changed behavior |
| Strict | Targeted tests plus relevant full suite/build and requirements check |

If verification fails, stop and report the failures. Do not merge, push, or discard.

## Step 2: Detect Environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

Interpretation:

| State | Meaning |
|-------|---------|
| `GIT_DIR == GIT_COMMON` | Normal repo checkout |
| `GIT_DIR != GIT_COMMON`, named branch | Linked worktree |
| `GIT_DIR != GIT_COMMON`, detached HEAD | Externally managed workspace |

## Step 3: Determine Base Branch

Prefer this repo's personal `main` unless Akisy said otherwise:

```bash
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

Ask only if the base branch is genuinely unclear.

## Step 4: Present Options

For a normal repo or named-branch worktree, present:

```text
Work verified. What would you like to do?

1. Merge locally into <base-branch>
2. Keep the branch as-is
3. Push this branch to origin
4. Open a PR inside AkisySama/mypowers
5. Discard this work

Which option?
```

For detached HEAD, present:

```text
Work verified. This workspace is detached.

1. Create a branch here and keep it
2. Create a branch and push it to origin
3. Discard this work

Which option?
```

Do not include upstream `obra/superpowers` PR options unless Akisy explicitly asks for upstream contribution.

## Step 5: Execute Choice

### Merge Locally

```bash
git switch <base-branch>
git merge <feature-branch>
```

Run post-merge verification at the same tier. Only delete a branch after merge and verification succeed.

### Keep Branch

Report the branch name and current path. Do not clean up anything.

### Push Branch

```bash
git push -u origin <feature-branch>
```

Do not create a PR unless Akisy asks.

### Open Personal PR

Push the branch, then open a PR against `AkisySama/mypowers:<base-branch>`. Use the personal PR template. Do not target `obra/superpowers`.

### Discard Work

Confirm first:

```text
This will permanently delete:
- Branch <name>
- Commits <commit-range>
- Worktree <path> if this is a managed worktree

Type 'discard' to confirm.
```

Wait for exact confirmation. Then remove the worktree if it is under `.worktrees/` or `worktrees/`, and delete the branch.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Treating personal work as upstream PR prep | Default to local merge or personal repo PR only |
| Running full suites for Light tasks | Use proportional verification |
| Pushing without request | Push only when selected or explicitly requested |
| Removing harness-owned worktrees | Only clean up worktrees under `.worktrees/` or `worktrees/` |
| Discarding without confirmation | Require typed `discard` |

## Red Flags

- Upstream PR target appears without explicit request
- Push happens without Akisy asking or choosing a push option
- Merge happens before verification
- Branch/worktree deletion happens before merge success
- Light task gets turned into a heavyweight finish ceremony
