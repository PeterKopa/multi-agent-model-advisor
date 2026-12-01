---
name: workflow-review
description: Independent plan and code review against the original issue, with stable findings and constructive feedback.
---

# Review

> Adapted from Superpowers `v7.0.2` skills `requesting-code-review` and `receiving-code-review` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Native V2 project-local skill definition in `.opencode/skills/`; proposed configuration on this branch, not merged to `main` and not owner-approved (AC-07). No V1 compatibility or fallback is provided.

## Method

1. **Dispatch a reviewer with crafted context, not session history.** Give it the artifact to review (plan, or exact PR base/head and diff) plus its authority — see below.
2. **Authority is the original issue and its approved acceptance criteria, plus accepted default-branch ADRs.** The implementation plan is context, not the requirements. This is AC-05 and is the key difference from the upstream skill, which hands the reviewer `{PLAN_OR_REQUIREMENTS}`.
3. Give each finding a stable ID, severity, affected scope and evidence. Distinguish genuinely blocking defects from suggestions and already-resolved findings. A blocking finding stays open until independently verified as resolved or validly accepted by the authorized party.
4. **Never pre-judge.** Do not instruct a reviewer to ignore, downgrade or avoid flagging something. If a finding looks like a false positive, let it be raised and adjudicate it with evidence in the review loop.
5. Check completeness: omitted required criteria, missing required reports, stale or contradictory evidence, and evidence bound to the wrong issue/task/artifact are findings. Optional gaps stay visible without automatically blocking.
6. Verify that evidence matches the claim: distinguish executed checks (outcome, exit status, artifact binding) from command strings, contributor assertions and documentation references. Schema validity is not authenticity.
7. After each fix round, run a **scoped re-review** of the changed scope; do not re-review untouched code. Fix loops are bounded by [delegation.md](workflow-delegation.md).
8. Include constructive feedback on the plan, delegation and instructions through the shared [delegation/report contract](../../docs/workflow-v2/workflow.md#one-delegationreport-contract).

## Boundaries

- Read-only with respect to product source. No edits, no state-mutating tests, no Git/GitHub writes, no subagents, no merges.
- The Reviewer does not verify its own fixes and does not claim human review. An AI review is not an independent human review.
- A correctly reviewed ADR proposal is not a merge blocker; unresolved conflicts and missing mandatory review/evidence are.

## Dropped from upstream

The plan-scoped `{PLAN_OR_REQUIREMENTS}` template, `HEAD~1`-style SHAs (use exact PR base/head), and any "review before merge to main" wording that implies an agent performs the merge.

## What this skill is not

Guidance, not an enforced gate. GitHub PR reviews and CI remain the authoritative evidence.
