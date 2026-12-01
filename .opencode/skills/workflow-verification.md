---
name: workflow-verification
description: Verify before declaring done, and bind every claim to executed evidence on the current artifact.
---

# Verification

> Adapted from Superpowers `v7.0.2` skill `verification-before-completion` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Native V2 project-local skill definition in `.opencode/skills/`; proposed configuration on this branch, not merged to `main` and not owner-approved (AC-07). No V1 compatibility or fallback is provided.

## Method

1. **Know which phase you are in (review F-01).** Pre-PR verification happens in the isolated workspace before any PR exists; post-publication CI verification happens after the PR is published, on the exact head. They are separate evidence sets and are never conflated.
2. **Pre-PR:** run the local checks on the tree about to be handed over; verify acceptance-criteria coverage, local test results and expected-evidence reconciliation against the original issue. A green local run is **not** CI evidence; no CI result exists or is claimed at this point.
3. **Post-publication:** verify the specific claim — acceptance-criteria coverage and required **CI evidence bound to the exact current PR base/head** from trusted GitHub PR context; inspect real CI logs rather than contributor assertions. A result from an earlier head is stale, not passing.
4. Report each check with its identity, outcome, exit status where applicable, artifact/context and a reproducible reference. A command string, a schema-valid record or a self-reported "done" is not evidence that a check executed successfully.
5. Classify checks honestly: `passed`, `failed`, `skipped`, `unavailable`, `blocked`, `contributor-reported`. A passing unrelated check does not satisfy a missing required one. Missing, stale, contradictory, skipped or blocked **mandatory** evidence keeps the **applicable gate** closed; optional gaps stay visible without automatically blocking.
6. **Independent verification is distinct from contributor assertions.** The Tester does not accept the Implementer's attestation as verification, and does not claim human review.
7. State what was not inspected and what the evidence does **not** prove. CI green does not prove OS-level network isolation or absence of defects.
8. Use the shared [delegation/report contract](../../docs/workflow-v2/workflow.md#one-delegationreport-contract); never silently relabel old evidence after the head moves.

## Boundaries

- Read-only with respect to product source and Git/GitHub state. Tests run in isolated scratch only.
- No commits, PR creation, merges, subagents, or configuration/model edits.
- Verification does not convert a failed or unverified requirement into a pass; a bounded retry limit never does either.

## Negative case

Two negative cases, each targeting its **own** gate (review F-04). See [governance-and-evidence.md](../../docs/workflow-v2/governance-and-evidence.md#negative-case-deliberately-unmet-criterion--stale-evidence):

- A **deliberately unmet required criterion** is caught by pre-PR independent verification and keeps **`pr_ready` closed** (publication blocked); `merge_ready` is never reached.
- A **CI result bound to a previous head** keeps **`merge_ready` closed** with the stale item named until CI on the current head is inspected; `pr_ready` is not retroactively voided.

## What this skill is not

Guidance, not a validator, schema, state store or CI system.
