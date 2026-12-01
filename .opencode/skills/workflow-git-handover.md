---
name: workflow-git-handover
description: Isolated workspace, PR-only handover, and a human integration decision — no agent merge.
---

# Git handover

> Adapted from Superpowers `v7.0.2` skills `using-git-worktrees` and `finishing-a-development-branch` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Native V2 project-local skill definition in `.opencode/skills/`; proposed configuration on this branch, not merged to `main` and not owner-approved (AC-07). No V1 compatibility or fallback is provided.

## Method

1. **Establish the isolated workspace before the first writing agent starts (review F-02).** The Git Manager creates the branch/worktree from the agreed base, confirms it is not the default branch, and records single-writer ownership and canonical repo-relative write scopes. No Planner, Implementer or other writing agent begins until that record exists; a write that started first is a blocker, not something to clean up afterwards. Confirm the base branch before integrating.
2. Verify the test suite on the tree about to be handed over. A failing suite stops the handover; it does not get explained away as flaky.
3. At `pr_ready`, present only these integration options and **wait for the human's choice**:
   - **Push the feature branch and create a PR** against the agreed base, following the repository's PR template; report the URL.
   - **Keep the branch as-is** for later.
4. Record the resulting branch, commit SHA and PR URL through the shared [delegation/report contract](../../docs/workflow-v2/workflow.md#one-delegationreport-contract), and read the PR back to confirm what was published.
5. Keep the worktree through PR feedback; clean up only workspaces this workflow created, and never force-delete a worktree holding uncommitted work without an explicit human decision.
6. Final human approval is recorded **in the PR, outside the reviewed commit**, so recording it does not change the reviewed SHA.

## Boundaries

- Git writes are the [Git Manager](../agents/workflow-git-manager.md)'s responsibility. It has no independent quality verdict and no final merge.
- **No agent merges**, no local merge to the base branch, no direct or force push to the protected default branch, no branch-protection changes. A rejected push means investigate; it never means force-push.
- No product-code edits, no subagents, no configuration or model/provider edits, no credentials in commits.

## Dropped from upstream

The "merge back to `<base-branch>` locally" option and its `git checkout`/`git merge` steps, the force-delete `git branch -D` discard path, and any wording implying an agent performs the integration. The upstream guard "integration is your human partner's decision — present the menu and wait" is kept and strengthened: the menu no longer contains a merge option.

## What this skill is not

Guidance, not branch protection, CI, or an enforced permission boundary.
