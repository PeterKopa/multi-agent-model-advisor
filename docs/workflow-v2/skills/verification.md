---
name: workflow-verification
description: Verify before declaring done, and bind every claim to executed evidence on the current artifact.
---

# Verification

> Adapted from Superpowers `v7.0.2` skill `verification-before-completion` (MIT — see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)). Proposal, not active configuration.

## Method

1. **Run the checks on the tree you are about to hand over.** A green run only proves the tree it ran on; a result from an earlier head is stale, not passing.
2. Verify the specific claim: acceptance-criteria coverage, test results and applicable CI evidence bound to the **exact current PR base/head** from trusted GitHub PR context.
3. Report each check with its identity, outcome, exit status where applicable, artifact/context and a reproducible reference. A command string, a schema-valid record or a self-reported "done" is not evidence that a check executed successfully.
4. Classify checks honestly: `passed`, `failed`, `skipped`, `unavailable`, `blocked`, `contributor-reported`. A passing unrelated check does not satisfy a missing required one. Missing, stale, contradictory, skipped or blocked **mandatory** evidence keeps the applicable gate closed; optional gaps stay visible without automatically blocking.
5. **Independent verification is distinct from contributor assertions.** The Tester inspects real CI logs on the current head; it does not accept the Implementer's attestation as verification, and it does not claim human review.
6. State what was not inspected and what the evidence does **not** prove. CI green does not prove OS-level network isolation or absence of defects.
7. Use the shared [delegation/report contract](../workflow.md#one-delegationreport-contract); never silently relabel old evidence after the head moves.

## Boundaries

- Read-only with respect to product source and Git/GitHub state. Tests run in isolated scratch only.
- No commits, PR creation, merges, subagents, or configuration/model edits.
- Verification does not convert a failed or unverified requirement into a pass; a bounded retry limit never does either.

## Negative case

A deliberately unmet criterion or a CI result bound to a previous head must keep `merge_ready` closed with the specific item named. See [governance-and-evidence.md](../governance-and-evidence.md#negative-case-deliberately-unmet-criterion--stale-evidence).

## What this skill is not

Guidance, not a validator, schema, state store or CI system.
