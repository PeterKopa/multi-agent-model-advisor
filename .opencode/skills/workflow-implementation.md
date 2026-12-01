---
name: workflow-implementation
description: Implement agreed changes test-first with minimal, cohesive code.
---

# Implementation

> Adapted from Superpowers `v7.0.2` skill `test-driven-development` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Native V2 project-local skill definition in `.opencode/skills/`; proposed configuration on this branch, not merged to `main` and not owner-approved (AC-07). No V1 compatibility or fallback is provided.

## Method

1. **RED → GREEN → REFACTOR.** Write a failing test that expresses the required behaviour, watch it fail, write the minimal code to pass it, watch it pass, then clean up. Code written before a test exists does not count as implemented.
2. Keep changes cohesive and minimal: YAGNI and DRY over speculative generality. Do not expand the task's write scope.
3. Run tests and builds only in **isolated scratch**; never mutate shared state or another task's workspace.
4. Report executed checks through the shared [delegation/report contract](../../docs/workflow-v2/workflow.md#one-delegationreport-contract) with command/check identity, outcome, exit status and the artifact they ran on. A command string alone is not evidence.
5. Address findings within the Orchestrator's bounded correction budget. A repeated equivalent approach is not a new attempt; request a [recovery review](workflow-delegation.md) when progress stalls.
6. Verify that an edit was actually applied before reporting it as done. State `Partial` or `Blocked` honestly, with reasons.

## Boundaries

- Work from fresh, task-specific context; do not inherit or forward conversation histories.
- No commits, pushes, branch/worktree changes, PR creation or merges. No configuration or model/provider edits.
- Do not launch subagents, do not self-approve, and do not bypass the independent Reviewer/Tester gates. See [verification.md](workflow-verification.md) before declaring completion.

## Dropped from upstream

The upstream rule to delete code written before tests is kept as guidance, not as an automated enforcement. No Superpowers workspace, ledger or helper scripts are used.

## What this skill is not

Guidance, not a test framework, CI job or quality gate.
