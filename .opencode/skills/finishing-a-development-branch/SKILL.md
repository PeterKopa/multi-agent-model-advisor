---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work
---

> **Project adaptation — native OpenCode V2, no plugin.** Adapted from
> Superpowers `v7.0.2` skill `finishing-a-development-branch` (immutable commit
> `22f0b463e7a5e579904dd6211a520321035526f7`, MIT — see
> [THIRD-PARTY-NOTICE.md](../../../docs/workflow-v2/THIRD-PARTY-NOTICE.md)).
> The upstream body below is preserved with only the mechanical and governance
> edits recorded in [ADAPTATIONS.md](../../../docs/workflow-v2/ADAPTATIONS.md).
> Project rules that override any remaining upstream wording:
>
> - Load skills by plain ID with the `skill` tool (`@<id>`), never `superpowers:*`.
> - Models, providers and variants are operator-controlled; never select,
>   override or silently fall back to one.
> - Material scope, architecture decisions, conflicts and blockers escalate to
>   the human; autonomous "rulings, not stalls" execution does not apply.
> - No agent merge, no local merge to the base branch, no force-delete, no
>   direct writes to the protected default branch; integration is a human
>   decision recorded in the PR.
> - The Reviewer's authority is the original issue and its approved acceptance
>   criteria plus exact PR base/head, never a plan brief or `HEAD~1`.
> - OpenCode V2 has no todo tool; this project keeps no `.superpowers/sdd/`
>   ledger or scratch workspace. Use the versioned plan document and the PR
>   coverage record.
> - Git writes belong to the Git Manager; Implementers never commit, push,
>   create worktrees or open PRs.
> - Skills are guidance, not enforced security boundaries.
>
> **This skill:** The local-merge and force-delete options were removed; only PR publication and keep-as-is remain, with a human integration decision.
>

# Finishing a Development Branch

## Overview

**Core principle:** Verify tests → Detect environment → Present options → Execute choice → Clean up.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

## Step 1: Verify Tests

Run the project's full test suite (`npm test` / `cargo test` / `pytest` / `go test ./...`).

**If tests fail**, report the failures and stop — the menu comes after a green suite:

```
Tests failing (<N> failures). Must fix before completing:

[Show failures]
```

**If tests pass:** continue to Step 2.

## Step 2: Detect Environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# Capture now, while still inside the workspace — Step 5 changes directory
# before cleanup (Step 6) needs this value
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

This determines which menu to show and how cleanup works:

| State | Menu | Cleanup |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON` (normal repo) | Standard 2 options | No worktree to clean up |
| `GIT_DIR != GIT_COMMON`, named branch | Standard 2 options | Provenance-based (see Step 6) |
| `GIT_DIR != GIT_COMMON`, detached HEAD | Reduced 2 options (no merge) | Externally managed — leave in place |

## Step 3: Determine Base Branch

The base branch is whatever this work forked from — usually named in the
plan, the conversation, or the branch's upstream. If it is not already
known, ask: "This branch split from <your best guess> - is that correct?"
Confirm the base before publishing: a PR against the wrong base is expensive to undo. Never merge locally; integration is a human decision.

## Step 4: Present Options

**Normal repo and named-branch worktree — present exactly these 2 options:**

```
Implementation complete. What would you like to do?

1. Push and create a Pull Request
2. Keep the branch as-is (I'll handle it later)

Which option?
```

**Detached HEAD — present exactly these 2 options:**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)

Which option?
```

Present the menu exactly as written — concise, with every option coming
from the list above. **There is no agent-performed merge option** and no
force-delete option. Wait for their answer; the integration decision is
theirs, and the final merge is recorded by a human in the PR, outside the
reviewed commit. Discarding the work happens only in response to your human
partner explicitly asking for it (see below).

## Step 5: Execute Choice

### Option 1: Push and Create PR

```bash
git push -u origin <feature-branch>
# From a detached HEAD, name the new branch on the remote:
# git push origin HEAD:refs/heads/<new-branch>
```

Then create the pull/merge request against <base-branch> with the forge's
tooling — its CLI if one is available, or the creation URL most forges
print when you push — following the repo's PR template and conventions if
present, and report the URL to your human partner.

Keep the worktree — your human partner iterates on PR feedback there.

### Option 2: Keep As-Is

Report: "Keeping branch <name>. Worktree preserved at <path>."

### If your human partner asks to discard the work

This path exists only as a response to an explicit request to throw the
work away. Confirm first, then stop: permanently deleting branches, commits
or worktrees is a human operation, not an agent one. Report what would be
at stake and hand the decision back. Never run `git branch -D` or
`git worktree remove --force` on your own initiative.

## Step 6: Cleanup Workspace

**Runs only for confirmed discards.** Options 1 and 2 always preserve
the worktree. Worktree removal must run from outside the worktree and use
the `GIT_DIR`/`GIT_COMMON`/`WORKTREE_PATH` values captured in Step 2, from
before any directory change.

**If `GIT_DIR == GIT_COMMON`:** Normal repo, no worktree to clean up. Done.

**If `WORKTREE_PATH` is under `.worktrees/` or `worktrees/`:** this workflow
created this worktree — we own cleanup:

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # Self-healing: clean up any stale registrations
```

**If removal is refused** (`contains modified or untracked files`): the
worktree holds files that exist nowhere else — uncommitted plans, notes,
or scratch work. Never `--force` on your own initiative. Show your human
partner what is at stake and ask:

```bash
git -C "$WORKTREE_PATH" status --porcelain -uall
```

```
Worktree removal refused — these files were never committed:

<file list>

1. Commit them to <branch> before cleanup
2. Move them into <main repo root>
3. Leave them in place (no deletion by an agent)

Which?
```

Carry out the choice, then remove the worktree.

**Otherwise:** The host environment owns this workspace — leave it in
place. If your platform provides a workspace-exit tool, use it.

## Quick Reference

| Option | Merge | Push | Keep Worktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Create PR | - | yes | yes | - |
| 2. Keep as-is | - | - | yes | - |
| Discard (explicit request only) | - | - | - | human-only |

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Tests passed earlier this session" | Run the suite on the tree you are about to integrate. A green run only proves the tree it ran on. |
| "They obviously want it merged" | Integration is your human partner's decision. Present the menu and wait. |
| "They seem done with this feature — I'll offer to discard it" | The menu is complete as written. Discard happens only when your human partner asks for it in so many words. |
| "'Yeah, get rid of it' counts as confirmation" | Only the typed word `discard` authorizes deletion. |
| "The PR is up, so the worktree is clutter now" | PR feedback gets fixed in that worktree. It stays until the work lands. |
| "This other worktree looks stale — I'll clean it too" | Clean up only worktrees under `.worktrees/` or `worktrees/`. Everything else belongs to the host. |
| "Removal refused — `--force` is just finishing the cleanup" | The refusal means files exist only in that worktree. `--force` destroys them permanently. Show your human partner and ask. |
| "The merged-result failure is probably flaky" | A failing merged result stops everything. Branch and worktree stay put while you investigate. |
| "The base branch is obviously main" | Confirm the fork point or ask. Merging into the wrong base is expensive to undo. |
| "The push was rejected — force-push will fix it" | A rejected push means the remote moved. Investigate; force-push only on your human partner's explicit request. |
