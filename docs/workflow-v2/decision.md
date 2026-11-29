# AC-07 — Decision and next steps

**Status: proposal awaiting owner approval.** This comparison is a single-agent authoring pass; it is **not** independently reviewed. An independent Reviewer/Tester review and a human decision belong to the process described below. No issue, PR or branch has been closed, merged, discarded or re-scoped, and no production migration has started.

## Comparison

| Option | What it means | Strengths | Weaknesses / risks |
| --- | --- | --- | --- |
| **A. Reuse / adapt the existing #30 / PR #32 implementation** | Continue with the six-agent config, the 30-criterion ledger, the 961-line working ledger and the 5,640-line validator, applying F-01–F-24. | All agreed findings have a place; no migration. | 18 of 24 findings still unimplemented; `merge_ready=false`; all 30 criteria open; the assurance machinery is the root cause of the complexity #38 was opened to escape; high maintenance and review overhead. |
| **B. Adopt Superpowers** | Install the `v7.0.2` plugin and run its skills as the workflow. | Proven, maintained skills; strong TDD/planning/review/debugging methods; native `skill` and `subagent` integration; MIT. | Conflicts with operator-controlled model assignment (SDD's "always specify the model explicitly" = F-24), with no-agent-merge Git governance (local merge option), with human authority over scope/architecture ("rulings, not stalls"), and with review against the **original issue** rather than the plan. No governance, branch protection, PR provenance or independent-human-review primitives. Runtime behaviour unverified on `v2.4.1`. |
| **C. Lean hybrid (recommended)** | Keep native OpenCode agents/permissions + GitHub for governance and evidence; reuse Superpowers skills selectively as **optional working methods**; drop the bespoke validator and hand-maintained ledger; use the seven concise role prompts from [AC-03](workflow.md). | Smallest foundation; proven methods without another framework; native, inspectable evidence; no circular gates; respects F-01–F-24 principles; keeps model assignment with the operator. | Permissions are instruction-only until verified; skill guidance is not enforcement; the pilot is incomplete; adoption of any plugin still needs owner approval; some #33–#36 obligations remain deferred. |

### Recommendation

Adopt **C, the lean hybrid**, as the minimal target workflow, with these explicit trade-offs:

- **Trade-off accepted:** give up the deterministic, mutation-tested bespoke validator and the exhaustive synthetic fixture suite in exchange for native GitHub evidence (PR, required CI, branch protection, human review). This is safe only because the gates are re-expressed as two non-circular PR stages and because missing/stale evidence fails closed (AC-05). It is a scope reduction, recorded openly in [assessment.md](assessment.md).
- **Trade-off accepted:** Superpowers is **not** installed or adopted as governance. Its conflicting rules (explicit model selection, local merge, autonomous "rulings", plan-scoped review) are dropped; its useful skills are referenced as optional guidance. Installing it at all remains a separate owner decision about personal configuration and privacy.
- **Not traded:** human merge authority, independent AI and human review, accepted-ADR baseline, fail-closed mandatory gates, operator-controlled models, and single-writer ownership.

### Remaining risks

1. **Instruction-only permissions.** The proposed permission matrix has not been verified on the installed `v2.4.1`; a skill or prompt could still attempt a denied operation. Mitigation: runtime allowed/denied checks in the pilot / #35, branch protection as defence in depth, and an explicit "instruction-only" label until then.
2. **Evidence over-trust.** Native GitHub evidence is authoritative but must be inspected on the current base/head; a green check on a stale head or an agent comment masquerading as human review would be a regression. Mitigation: the fail-closed rules and the negative cases in [pilot.md](pilot.md).
3. **Pilot incomplete.** No end-to-end demonstration, human review, CI inspection or cost data exists yet. This is the largest open risk; it is reported as incomplete, not success.
4. **Hoist from Superpowers.** If later adopted, the plugin's model-selection and Git rules must be overridden by project instructions; a version bump may reintroduce them. Mitigation: pin `#v7.0.2`, use distinct project skill names, re-check on upgrades.
5. **Deferred obligations.** #33/#34/#35/#36 are not satisfied by this evaluation; they remain open and must not be silently dropped or turned into prerequisites for unrelated product work.

## Disposition of #30 and PR #32

- Keep **#30** and **PR #32** open and unchanged, with PR #32 preserved as a historical reference. It was not reset, discarded, overwritten, merged or closed.
- Do **not** change their scope, close them or start a production migration without an **explicit owner decision**. The F-01–F-24 dispositions in [assessment.md](assessment.md#f-01f-24-disposition-traceability) are a reconciliation of principles, not a claim that the PR's obligations are satisfied.
- The accepted default-branch ADR baseline remains authoritative; the ADRs in PR #32 remain proposals. This document adds no ADR and changes none.

## Owner approval required

Before any of the following: changing #30 / PR #32 / #37 scope or closing them; installing the Superpowers plugin or editing personal configuration; activating the seven prompts as real `.opencode/` configuration; changing branch protection or CI contracts; live inference; any merge. This deliverable is **authorization to evaluate and propose**, not approval of implementation, deletion, spending or merge.

## If implementation is approved: small, independently reviewable follow-ups

Not one large replacement PR. Each item has its own acceptance boundary and can be reviewed and delivered independently; unresolved requirements stay explicit.

1. **Owner decision** — approve/reject the recommendation and the disposition of #30 / PR #32; record the human reviewer and merge authority for the pilot. No code change.
2. **Runtime permission verification** — on `opencode v2.4.1`, test allowed and technically denied operations per role (write/patch, shell, GitHub/MCP, subagents), separately from voluntary refusals; label instruction-only limits. Reuse #35 infrastructure where available.
3. **Land the minimal workflow config** — if approved, convert the seven [agent prompts](agents/) and the shared [contract](workflow.md#one-delegationreport-contract) into real OpenCode agent configuration in one small PR, with operator-controlled model assignments and no hardcoded IDs.
4. **Practical pilot** — run [pilot.md](pilot.md) in the designated test repository with a real PR, inspected CI, the negative cases and an actual human review; record measured outcomes only. Continue to report incompleteness honestly if the human review is unavailable.
5. **Selective skills** — decide per skill whether to reference Superpowers methods (pinned tag, telemetry disabled) or rely on native instructions; keep distinct project skill names.
6. **Deferred work** — schedule #33/#34/#35/#36 as their own items; do not fold them into a single workflow PR or make them prerequisites for unrelated product development (#27–#29).

## What this decision does not prove

It does not demonstrate the workflow, verify permissions, satisfy any outstanding acceptance criterion of #30, or substitute for the independent review and human approval that AC-07 itself requires. Those remain open by design.
