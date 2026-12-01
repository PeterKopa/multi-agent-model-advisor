---
name: workflow-debugging
description: Find root causes with evidence, and prefer deterministic guards for repeated mechanical errors.
---

# Debugging

> Adapted from Superpowers `v7.0.2` skill `systematic-debugging` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Native V2 project-local skill definition in `.opencode/skills/`; proposed configuration on this branch, not merged to `main` and not owner-approved (AC-07). No V1 compatibility or fallback is provided.

## Method

1. **Reproduce first.** Establish a deterministic failing case and the exact conditions before changing anything.
2. **Trace the root cause** through the code and evidence, not by guessing. Distinguish symptoms from causes; note what was actually verified versus inferred.
3. **Fix the cause once**, add a regression test, and verify the fix on the tree about to be handed over.
4. **Prefer a deterministic guard for repeated mechanical errors** — malformed entries, stale counts, claimed-but-unapplied edits — rather than repeated prompting or another round of delegation (aligns with #33). A deterministic guard is a small native check with a demonstrated need, not a new framework.
5. Do not equate every error with insufficient model capability, and do not add a rule, ledger entry or plan revision for every defect. Address the root cause, keep the correction bounded, and escalate recurring blockers with evidence.
6. Record findings through the shared [delegation/report contract](../../docs/workflow-v2/workflow.md#one-delegationreport-contract); never silently discard a finding.

## Boundaries

- Debugging stays inside the task's write scope and the single-writer rule. It does not bypass the independent Reviewer/Tester gates.
- No subagents, no Git/GitHub writes, no configuration or model/provider edits.

## Not taken from upstream

`diagnosing-superpowers` inspects Superpowers session transcripts and is only useful with the plugin installed. It is deliberately not adopted. Root-cause tracing, condition-based waiting and defence-in-depth are kept as general method notes, not as required techniques for every task.

## What this skill is not

Guidance, not a debugging tool, telemetry system or automatic recovery loop.
