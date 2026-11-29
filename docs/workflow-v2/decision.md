# AC-07 — Decision and next steps

**Status: proposal awaiting owner approval.** This comparison is a single-agent authoring pass; it is **not** independently reviewed. An independent Reviewer/Tester review and a human decision belong to the process described below. **By this work** no issue, PR or branch has been closed, merged, discarded or re-scoped, and no production migration has started. The owner separately closed PR #32 (unmerged) and #33/#34/#36/#37 (`not_planned`) on 2026-11-29; see the [status note](README.md#owner-actions-observed-after-authoring-2026-11-29). Those closures carry no recorded rationale and are **not** treated here as approval of this proposal.

**Settled design decision: we adopt selected Superpowers working methods as adapted, versioned, project-local skills in [skills/](skills/). We do not install the Superpowers plugin.** This is a decision, not an open option: the plugin's personal-config change, git-backed JS execution, outbound fetch/optional telemetry, bootstrap injection and cache-driven version drift are avoided entirely (see [superpowers-evaluation.md](superpowers-evaluation.md)).

## Comparison

| Option | What it means | Strengths | Weaknesses / risks |
| --- | --- | --- | --- |
| **A. Reuse / adapt the existing #30 / PR #32 implementation** | Continue with the six-agent config, the 30-criterion ledger, the 961-line working ledger and the 5,640-line validator, applying F-01–F-24. | All agreed findings have a place; no migration. | 18 of 24 findings unimplemented, `merge_ready=false` and all 30 criteria open as of the 2026-11-29 status comment (PR #32 was closed unmerged that evening); the assurance machinery is the root cause of the complexity #38 was opened to escape; high maintenance and review overhead. |
| **B. Install the Superpowers plugin (`v7.0.2`)** | Add the git-backed plugin to `opencode.json` and run its skills as the workflow. | Proven, maintained skills; strong TDD/planning/review/debugging methods; native `skill` and `subagent` integration; MIT. | Conflicts with operator-controlled model assignment (SDD's "always specify the model explicitly" = F-24), with no-agent-merge Git governance (local merge option), with human authority over scope/architecture ("rulings, not stalls"), and with review against the **original issue** rather than the plan. **Rejected additionally** because it edits personal configuration, executes fetched JavaScript, fetches outbound / optionally phones home, injects a bootstrap, registers all upstream skills, and can silently drift via the package cache. No governance, branch protection, PR provenance or independent-human-review primitives. Runtime behaviour unverified on `v2.4.1`. |
| **C. Adopt adapted skill content, no plugin (recommended)** | Keep native OpenCode agents/permissions + GitHub for governance and evidence; adapt seven Superpowers skills into concise, versioned in-repo files with MIT attribution, dropping conflicting assumptions; drop the bespoke validator and hand-maintained ledger; use the seven concise role prompts from [AC-03](workflow.md). | Smallest foundation; proven methods without another framework or runtime dependency; versioned and reviewable in-repo; no personal-config change, no telemetry, no supply-chain execution; native, inspectable evidence; no circular gates; respects F-01–F-24 principles; keeps model assignment with the operator. | Permissions are instruction-only until verified; skill guidance is not enforcement; adapted skills do not inherit upstream fixes automatically; the pilot is incomplete; `main` currently has no branch protection; #35 remains open. |

### Recommendation

Adopt **C**, with these explicit trade-offs:

- **Trade-off accepted:** give up the deterministic, mutation-tested bespoke validator and the exhaustive synthetic fixture suite in exchange for native GitHub evidence (PR, required CI, branch protection, human review). This is safe only because the gates are re-expressed as two non-circular PR stages and because missing/stale evidence fails closed (AC-05). It is a scope reduction, recorded openly in [assessment.md](assessment.md).
- **Trade-off accepted:** **no plugin**. Its conflicting rules (explicit model selection, local merge, autonomous "rulings", plan-scoped review) are removed in the [adapted skills](skills/), and its install/privacy costs are avoided rather than managed. The cost is that upstream fixes are not inherited automatically; we re-evaluate deliberately from the pinned `v7.0.2` when there is a concrete reason.
- **Not traded:** human merge authority, independent AI and human review, accepted-ADR baseline, fail-closed mandatory gates, operator-controlled models, and single-writer ownership.

### Remaining risks

1. **Instruction-only permissions.** The proposed permission matrix has not been verified on the installed `v2.4.1`; a skill or prompt could still attempt a denied operation. `main` currently has **no branch protection** (GitHub API 404, observed 2026-11-29), so default-branch-write denials are not mechanically enforced. Mitigation: runtime allowed/denied checks in the pilot / #35, an owner-approved branch-protection change as defence in depth, and an explicit "instruction-only" label until then.
2. **Evidence over-trust.** Native GitHub evidence is authoritative but must be inspected on the current base/head; a green check on a stale head or an agent comment masquerading as human review would be a regression. Mitigation: the fail-closed rules and the negative cases in [pilot.md](pilot.md).
3. **Pilot incomplete.** No end-to-end demonstration, human review, CI inspection or cost data exists yet. This is the largest open risk; it is reported as incomplete, not success.
4. **Adapted-skill drift.** The seven adapted notes are pinned to `v7.0.2` and do not inherit upstream fixes. Mitigation: recorded provenance, deliberate re-evaluation with the four conflict checks before taking any newer version, and no automatic sync. This replaces the plugin-hoist risk, which no longer exists.
5. **Deferred obligations.** #33/#34/#36 were closed `not_planned` by the owner on 2026-11-29 and #35 remains open. None is satisfied by this evaluation; the closures are recorded as owner actions, not as this evaluation's doing or as approval to drop the underlying requirements (#30 remains open).

## Disposition of #30 and PR #32

- **Observed owner action (2026-11-29):** PR #32 was closed **unmerged** (`merged=false`, head `7d2f374`) and #33/#34/#36/#37 were closed `not_planned`. #30 and #35 remain open. See the [status note](README.md#owner-actions-observed-after-authoring-2026-11-29).
- This evaluation did **not** close, merge, reset, discard or re-scope anything. It preserves PR #32 as a historical reference. No rationale or approval comment accompanied the closures, so they are recorded as owner actions only — **not** as approval of this proposal or as resolution of #30's criteria.
- **#30 remains open**: do not change its scope, close it, or start a production migration without an explicit owner decision. The F-01–F-24 dispositions in [assessment.md](assessment.md#f-01f-24-disposition-traceability) are a reconciliation of principles, not a claim that #30's obligations are satisfied.
- The accepted default-branch ADR baseline remains authoritative; the ADRs in the closed, unmerged PR #32 were never accepted. This document adds no ADR and changes none.

## Owner approval required

**Installing the Superpowers plugin is out of scope by decision, not merely pending approval.** The owner's instruction to push this branch and continue through PR preparation authorizes **publication only** — it is not approval of the design, of activation, or of a merge. Before any of the following, an explicit owner decision is still required: changing #30 / #35 scope or closing them (PR #32, #33, #34, #36 and #37 are already closed by the owner); **activating** the adapted skills and the seven prompts as real `.opencode/` configuration; enabling branch protection or changing CI contracts; live inference; any merge. This deliverable is **authorization to evaluate and propose**, not approval of implementation, deletion, spending or merge.

## If implementation is approved: small, independently reviewable follow-ups

Not one large replacement PR. Each item has its own acceptance boundary and can be reviewed and delivered independently; unresolved requirements stay explicit.

1. **Owner decision** — approve/reject the recommendation, decide #30 and the still-open #35 (the other old items are closed), and record the human reviewer and merge authority for the pilot. No code change.
2. **Runtime permission verification** — on `opencode v2.4.1`, test allowed and technically denied operations per role (write/patch, shell, GitHub/MCP, subagents), separately from voluntary refusals; label instruction-only limits. Reuse #35 infrastructure where available.
3. **Land the minimal workflow config** — if approved, convert the seven [agent prompts](agents/) and the shared [contract](workflow.md#one-delegationreport-contract) into real OpenCode agent configuration in one small PR, with operator-controlled model assignments and no hardcoded IDs.
4. **Practical pilot** — run [pilot.md](pilot.md) in the designated test repository with a real PR, inspected CI, the negative cases and an actual human review; record measured outcomes only. Continue to report incompleteness honestly if the human review is unavailable.
5. **Activate the adapted skills** — if approved, copy [skills/*.md](skills/) into `.opencode/skills/<name>/SKILL.md` with distinct names; no `plugins` entry, no `skills.paths` edit, no restart, no plugin cache. Re-check the four upstream conflicts only when deliberately taking a newer version; do not enable an automatic upstream sync.
6. **Deferred work** — #33/#34/#36 are closed `not_planned`; if the owner wants them revived, do so as their own items. #35 remains open. Do not fold any into a single workflow PR or make them prerequisites for unrelated product development (#27–#29).

## What this decision does not prove

It does not demonstrate the workflow, verify permissions, satisfy any outstanding acceptance criterion of #30, or substitute for the independent review and human approval that AC-07 itself requires. Those remain open by design.
