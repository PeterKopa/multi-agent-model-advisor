# AC-06 — Practical pilot

## Status: not executed — reported as incomplete

The pilot was **not run**. Per issue #38: "If a necessary capability or human review is unavailable, report the pilot as incomplete rather than declaring success", and "do not count synthetic all-green fixtures or agent attestations as actual completion." This section therefore reports the design and the honest reasons for incompleteness; it does not claim a demonstrated end-to-end workflow.

**What is actually available in this session:** a single authoring agent, the local repository, the GitHub CLI (read access to issues/PRs and release metadata; write access limited to pushing this repository's feature branch) and `opencode v2.4.1` on the machine. No Superpowers plugin is installed — **by decision, not as a temporary limitation**; the pilot uses the adapted, project-local [skills/](skills/) (see [skills/README.md](skills/README.md)).

**What is unavailable, and why it matters:**

- Independent Reviewer and Tester **in separate agent contexts**, operated by an Orchestrator under the proposed permission matrix. A single session cannot supply independent verification; a self-review would be exactly the "self-review / self-attestation" the issue prohibits.
- A **published PR** with inspected CI on its exact base/head in the designated **test repository**, operated through the seven-role workflow. Creating one would be an external write requiring human authorization and is a #35 concern; none was made. A PR that merely publishes this evaluation deliverable is PR preparation for #38, **not** the pilot described here — the pilot still requires the seven roles, inspected CI and a named-human review.
- An **actual human code review and human merge/handover decision**. No human review exists in this session, and an agent cannot substitute for it or fabricate it.
- **Runtime permission verification** (allowed versus technically denied operations) on the installed OpenCode version.

Consequently: no observed outcomes, correction loops, latency, token or cost data are reported, because none were measured. Any such numbers would be invented. This is reported as **incomplete**, not as a partial success.

## Pilot design (for an authorized run)

Purpose: demonstrate an achievable issue-to-PR path on one small, bounded, representative change — not prove the whole framework. Reuse [the designated test repository](https://github.com/PeterKopa/multi-agent-model-advisor-test) and the infrastructure from #35 when available. No production writes, no automated merge, no fabricated approval, no paid inference without explicit bounded authorization.

### Establish the human review mechanism first

Before any implementation, name in the PR plan: (1) the human who performs the independent code review, (2) the human who holds merge authority, (3) the channel where that review is recorded (a GitHub review on the PR), and (4) the explicit handover approval that permits publication. This is a precondition of the pilot; if it is not in place, the pilot stops and reports incompleteness.

### Bounded change

One small, cohesive change in the test repository (e.g. a documentation or CI-contract correction with one clear acceptance criterion). Use the seven roles **as needed**: Orchestrator, Planner, Implementer, Reviewer, Tester, Git Manager; invoke Explorer only if discovery is worthwhile. Record which roles were used and why the others were skipped — no mandatory sequence.

### Steps

1. Intake: Orchestrator reads the issue, reconciles accepted ADRs, right-sizes the work, records the human review mechanism.
2. Plan: Planner writes one versioned plan; Reviewer independently reviews it against the original issue.
3. Implement: Implementer writes the change and appropriate tests, using the shared [delegation/report contract](workflow.md#one-delegationreport-contract).
4. Independently verify: Reviewer reviews code against the original issue; Tester verifies tests and inspects CI evidence bound to the PR base/head.
5. `pr_ready`: Orchestrator reconciles coverage, obtains human handover approval; Git Manager publishes the PR.
6. `merge_ready`: inspect required CI on the published head; record the named-human review in the PR; confirm no blocking findings or unresolved required decisions. Human merges — **no automatic merge**.

### Deliberately unmet criterion / stale-evidence negative case

Run one negative case alongside the positive path, as designed in [governance-and-evidence.md](governance-and-evidence.md#negative-case-deliberately-unmet-criterion--stale-evidence):

- **Case A — unmet criterion:** leave one required acceptance criterion deliberately uncovered in the PR. Assert `merge_ready` stays closed with that criterion named, despite other checks passing.
- **Case B — stale evidence:** move the PR head after a passing CI run (or cite a CI result bound to a previous head). Assert the stale result is not silently relabelled and `merge_ready` stays closed until CI on the current head is inspected.

Assert both allowed and rejected cases. A green unrelated check, an agent "done" report and a re-labelled old result must not open the gate. This is a **designed** case, not an executed one; it is listed so the pilot can verify fail-closed behaviour.

### What to record (only where reliably available)

- Observed versus expected results per step; model/provider identity where observable, else `unknown`; evidence references (PR, commit, CI run/job/step/log); failure and cleanup status.
- Human interventions, correction loops (with the five-attempt budget), and time/token/cost data **only where reliably measurable** — estimates labelled as estimates, never invented.
- Distinguish measured results from assumptions, and contributor reports from independently inspected evidence. Document what the pilot does not prove (see the list in [governance-and-evidence.md](governance-and-evidence.md#what-the-evidence-does-not-prove-ac-05)).

### Completion criteria for the pilot

The pilot is "complete" only when a real PR exists, its CI was inspected on the exact head, an actual named-human review is recorded, and the negative cases were exercised with observed results. Aim to demonstrate achievable **merge readiness**; do **not** merge automatically. If the human review or a necessary capability is unavailable, the pilot is reported as incomplete — as it is here.

## What this section is not

It is not a synthetic all-green fixture, not an agent attestation of completion, and not evidence that the proposed workflow operates. It is a plan and an honest status record.
