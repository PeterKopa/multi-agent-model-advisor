---
name: workflow-delegation
description: Delegate fresh, task-specific subagent work with single-writer coordination and bounded correction.
---

# Delegation

> Adapted from Superpowers `v7.0.2` skills `subagent-driven-development` and `dispatching-parallel-agents` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Proposal, not active configuration.

## Method

1. **Fresh context per task.** Dispatch a subagent with exactly the original relevant criteria, accepted ADRs, necessary repository context, constraints, expected evidence and a unique task ID. Never forward the full conversation history; hand artifacts over as files.
2. **One writer per path.** Record owner, task and canonical repository-relative write scope before delegating mutating work. Serialize overlapping writes; allow parallel read-only discovery only for bounded, independent questions. Ownership handover is recorded, not inferred from a session summary. This is instruction-level coordination, not filesystem sandboxing.
3. **Use one [delegation/report contract](../workflow.md#one-delegationreport-contract)** for every role. A report is not evidence of its own claims: executed checks carry outcome, exit status and artifact binding.
4. **Bounded correction (F-13).** Maximum five attempts per distinct finding or blocker; the first counts; counts survive agent, session and model changes. Stop earlier on no progress or materially equivalent outcomes. On a stall, request an independent recovery review in a fresh session with the original requirements and attempted approaches. Escalate with evidence and options; exhaustion is never a pass.
5. **On restart or model change**, inspect actual Git state and existing evidence rather than a summary; reconcile competing entries and active writers before resuming.
6. Request missing context rather than inventing it. Constructive feedback on the delegation is part of every report.

## Boundaries

- The Orchestrator selects the **role and task**, never the model, provider or variant. It omits model overrides and uses the operator's effective configuration. Record actual identity where observable, else `unknown`; report unavailability and escalate — no silent fallback, config edit or restart.
- Git writes belong to the [Git Manager](../agents/git-manager.md). Implementers do not commit, push, create worktrees or open PRs.
- Material scope/architecture decisions and unresolved required decisions go to the **human**. Continuous execution is for ordinary implementation only.

## Dropped from upstream

"Always specify the model explicitly when dispatching a subagent" (conflicts with F-24); "Rulings, not stalls" and "do not pause to check in with your human partner" (conflict with human authority); implementer self-commits and controller-created worktrees; the per-plan scratch ledger under `.superpowers/sdd/`.

## What this skill is not

Guidance, not a scheduler, service or enforced isolation.
