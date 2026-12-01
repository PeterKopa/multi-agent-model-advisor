---
name: workflow-planning
description: Draw out intent, get human sign-off, and write one versioned right-sized plan before implementation.
---

# Planning

> Adapted from Superpowers `v7.0.2` skills `brainstorming` and `writing-plans` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Native V2 project-local skill definition in `.opencode/skills/`; proposed configuration on this branch, not merged to `main` and not owner-approved (AC-07). No V1 compatibility or fallback is provided.

## Method

1. **Establish intent first.** Ask what the change is really for, and play the understanding back for correction before designing anything. Small changes can be agreed in the PR discussion; larger ones get a short written design.
2. **Get human sign-off** on the design and on any material scope or architecture decision before implementation starts. The issue and its approved comments remain the authoritative requirements.
3. **Write one versioned plan** as a markdown file in the PR. OpenCode V2 has no todo tool, so the plan document — not a task list — is the shared record.
4. The plan carries: stable criterion IDs, task identities, explicit write scopes, dependencies, expected evidence, and the accepted default-branch ADR baseline. New or changed ADRs are **proposals** until human approval and merge.
5. **Right-size the work.** Weigh cohesion, dependencies, complexity, side effects, testability, agent context, coordination overhead and review effort. Keep related work together; split only when it yields an independently verifiable outcome. No fixed task size or count.
6. Record the reason and impact of material plan changes in the PR. A material change triggers affected independent review; it does not silently replace the reviewed plan.

## Boundaries

- Reports use the shared [delegation/report contract](../../docs/workflow-v2/workflow.md#one-delegationreport-contract); do not duplicate it here.
- The Planner writes plan and ADR-proposal documents only. It does not implement, test, commit, merge or approve its own plan.
- Dropped from upstream: the "2–5 minute tasks with complete code" default (a rigid quota) and any assumption that a plan is approved by virtue of being written.

## What this skill is not

Guidance, not a gate or enforcement. A plan is not a completion claim.
