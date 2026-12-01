# AC-06 — Practical pilot

## Status: not executed — reported as incomplete

The pilot was **not run**. Per issue #38: "If a necessary capability or human review is unavailable, report the pilot as incomplete rather than declaring success", and "do not count synthetic all-green fixtures or agent attestations as actual completion." This section therefore reports the design and the honest reasons for incompleteness; it does not claim a demonstrated end-to-end workflow.

**What is actually available in this session:** a single authoring agent, the local repository, the GitHub CLI (read access to issues/PRs and release metadata; write access limited to pushing this repository's feature branch) and `opencode v2.4.1` on the machine. No Superpowers plugin is installed — **per owner direction; the wider architecture is still a proposal (AC-07)**; the pilot would use the adapted, project-local [skills/](../../.opencode/skills/) (see [skills/README.md](skills/README.md)). The seven agent prompts and seven skills also exist on this branch as **proposed native V2 configuration** in `.opencode/` (V2 only, no V1 fallback); their static discovery on `v2.4.1` was observed, but **no agent was invoked and no workflow was executed**, so this remains a configuration observation, not a pilot result.

**What is unavailable, and why it matters:**

- Independent Reviewer and Tester **in separate agent contexts**, operated by an Orchestrator under the proposed permission matrix. A single session cannot supply independent verification; a self-review would be exactly the "self-review / self-attestation" the issue prohibits.
- A **published PR** with inspected CI on its exact base/head in the designated **test repository**, operated through the seven-role workflow. Creating one would be an external write requiring human authorization and is a #35 concern; none was made. A PR that merely publishes this evaluation deliverable is PR preparation for #38, **not** the pilot described here — the pilot still requires the seven roles, inspected CI and a named-human review.
- An **actual human code review and human merge/handover decision**. No human review exists in this session, and an agent cannot substitute for it or fabricate it.
- **Runtime permission verification** (allowed versus technically denied operations) on the installed OpenCode version.

Consequently: no observed outcomes, correction loops, latency, token or cost data are reported, because none were measured. Any such numbers would be invented. This is reported as **incomplete**, not as a partial success.

## Pilot design (for an authorized run)

Purpose: demonstrate an achievable issue-to-PR path on one small, bounded, representative change — not prove the whole framework. Reuse [the designated test repository](https://github.com/PeterKopa/multi-agent-model-advisor-test) and the infrastructure from #35 when available. **Activation and verification of the agents and skills in that test repository are preconditions of the pilot, not part of the pilot run itself (review F-05).** No production writes, no automated merge, no fabricated approval, no paid inference without explicit bounded authorization.

### Establish the human review mechanism first

Before any implementation, name in the PR plan: (1) the human who performs the independent code review, (2) the human who holds merge authority, (3) the channel where that review is recorded (a GitHub review on the PR), and (4) the explicit handover approval that permits publication. This is a precondition of the pilot; if it is not in place, the pilot stops and reports incompleteness.

### Preconditions (must hold before the pilot starts)

- The seven agent prompts and the seven adapted skills have been **activated and verified in the designated test repository** — native `skill`/`subagent` discovery confirmed, internal links and the MIT notice preserved, no `plugins` entry needed (review F-05 / review F-07). This happens **before** the pilot and **before** any production migration.
- Effective permissions have been verified on `opencode v2.4.1` (allowed versus technically denied), separately from voluntary refusals (review F-03 / AC-04). Legacy configuration syntax alone does not establish a defect.
- The human review mechanism above is named and recorded, and the isolated workspace with its single-writer ownership map is in place before the first writing agent (review F-02).

If any precondition is missing, the pilot stops and reports incompleteness.

### Bounded change

One small, cohesive change in the test repository (e.g. a documentation or CI-contract correction with one clear acceptance criterion). Use the seven roles **as needed**: Orchestrator, Planner, Implementer, Reviewer, Tester, Git Manager; invoke Explorer only if discovery is worthwhile. Record which roles were used and why the others were skipped — no mandatory sequence. **Independent Reviewer and Tester checks are never skipped; a minimal scoped check is still an independent check (review F-10).**

### Steps

1. Intake: Orchestrator reads the issue, reconciles accepted ADRs, right-sizes the work, records the human review mechanism.
2. Workspace (review F-02): Git Manager creates the isolated branch/worktree from the agreed base and records the single-writer ownership map — **before any writing agent starts**.
3. Plan: Planner writes one versioned plan in that workspace; Reviewer independently reviews it against the original issue.
4. Implement: Implementer writes the change and appropriate tests within the recorded scope, using the shared [delegation/report contract](workflow.md#one-delegationreport-contract).
5. Pre-PR independent verification (review F-01): Reviewer reviews code against the original issue; Tester verifies local test results and acceptance-criteria coverage. No CI is claimed.
6. `pr_ready`: Orchestrator reconciles coverage, obtains human handover approval; Git Manager publishes the PR.
7. `merge_ready` (post-publication): Tester inspects required CI on the published head; independent review is re-scoped; record the named-human review; confirm no blocking findings or unresolved required decisions. Human merges — **no automatic merge**.

### Deliberately unmet criterion / stale-evidence negative case

Run one negative case alongside the positive path, as designed in [governance-and-evidence.md](governance-and-evidence.md#negative-case-deliberately-unmet-criterion--stale-evidence):

- **Case A — unmet criterion (pre-PR gate):** leave one required acceptance criterion deliberately uncovered. Assert **pre-PR independent verification names it and `pr_ready` stays closed** — publication is blocked and `merge_ready` is never reached — despite other checks passing (review F-04).
- **Case B — stale evidence (post-publication gate):** move the PR head after a passing CI run (or cite a CI result bound to a previous head). Assert `pr_ready` is **not** retroactively voided, the stale result is not silently relabelled, and **`merge_ready` stays closed** until CI on the current head is inspected (review F-04).

Assert each case closes its **own** gate. A green unrelated check, an agent "done" report and a re-labelled old result must not open either gate. This is a **designed** case, not an executed one; it is listed so the pilot can verify fail-closed behaviour.

### What to record (only where reliably available)

- Observed versus expected results per step; model/provider identity where observable, else `unknown`; evidence references (PR, commit, CI run/job/step/log); failure and cleanup status.
- Human interventions, correction loops (with the five-attempt budget), and time/token/cost data **only where reliably measurable** — estimates labelled as estimates, never invented.
- Distinguish measured results from assumptions, and contributor reports from independently inspected evidence. Document what the pilot does not prove (see the list in [governance-and-evidence.md](governance-and-evidence.md#what-the-evidence-does-not-prove-ac-05)).

### Completion criteria for the pilot

The pilot is "complete" only when the preconditions above held (agents/skills activated and verified, permissions verified), a real PR exists, its CI was inspected on the exact head, an actual named-human review is recorded, and the negative cases were exercised with observed results at the correct gates. Aim to demonstrate achievable **merge readiness**; do **not** merge automatically. If the human review or a necessary capability is unavailable, the pilot is reported as incomplete — as it is here.

## What this section is not

It is not a synthetic all-green fixture, not an agent attestation of completion, and not evidence that the proposed workflow operates. It is a plan and an honest status record.
