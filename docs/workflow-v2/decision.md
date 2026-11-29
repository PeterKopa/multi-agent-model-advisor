# AC-07 — Decision and next steps

**Status: proposal awaiting owner approval.** This comparison is a single-agent authoring pass; it is **not** independently reviewed. An independent Reviewer/Tester review and a human decision belong to the process described below. No issue, PR or branch has been closed, merged, discarded or re-scoped, and no production migration has started.

**Settled design decision: we adopt selected Superpowers working methods as adapted, versioned, project-local skills in [skills/](skills/). We do not install the Superpowers plugin.** This is a decision, not an open option: the plugin's personal-config change, git-backed JS execution, outbound fetch/optional telemetry, bootstrap injection and cache-driven version drift are avoided entirely (see [superpowers-evaluation.md](superpowers-evaluation.md)).

## Comparison

| Option | What it means | Strengths | Weaknesses / risks |
| --- | --- | --- | --- |
| **A. Reuse / adapt the existing #30 / PR #32 implementation** | Continue with the six-agent config, the 30-criterion ledger, the 961-line working ledger and the 5,640-line validator, applying F-01–F-24. | All agreed findings have a place; no migration. | 18 of 24 findings still unimplemented; `merge_ready=false`; all 30 criteria open; the assurance machinery is the root cause of the complexity #38 was opened to escape; high maintenance and review overhead. |
| **B. Install the Superpowers plugin (`v7.0.2`)** | Add the git-backed plugin to `opencode.json` and run its skills as the workflow. | Proven, maintained skills; strong TDD/planning/review/debugging methods; native `skill` and `subagent` integration; MIT. | Conflicts with operator-controlled model assignment (SDD's "always specify the model explicitly" = F-24), with no-agent-merge Git governance (local merge option), with human authority over scope/architecture ("rulings, not stalls"), and with review against the **original issue** rather than the plan. **Rejected additionally** because it edits personal configuration, executes fetched JavaScript, fetches outbound / optionally phones home, injects a bootstrap, registers all upstream skills, and can silently drift via the package cache. No governance, branch protection, PR provenance or independent-human-review primitives. Runtime behaviour unverified on `v2.4.1`. |
| **C. Adopt adapted skill content, no plugin (recommended)** | Keep native OpenCode agents/permissions + GitHub for governance and evidence; adapt seven Superpowers skills into concise, versioned in-repo files with MIT attribution, dropping conflicting assumptions; drop the bespoke validator and hand-maintained ledger; use the seven concise role prompts from [AC-03](workflow.md). | Smallest foundation; proven methods without another framework or runtime dependency; versioned and reviewable in-repo; no personal-config change, no telemetry, no supply-chain execution; native, inspectable evidence; no circular gates; respects F-01–F-24 principles; keeps model assignment with the operator. | Permissions are instruction-only until verified; skill guidance is not enforcement; adapted skills do not inherit upstream fixes automatically; the pilot is incomplete; some #33–#36 obligations remain deferred. |

### Recommendation

Adopt **C**, with these explicit trade-offs:

- **Trade-off accepted:** give up the deterministic, mutation-tested bespoke validator and the exhaustive synthetic fixture suite in exchange for native GitHub evidence (PR, required CI, branch protection, human review). This is safe only because the gates are re-expressed as two non-circular PR stages and because missing/stale evidence fails closed (AC-05). It is a scope reduction, recorded openly in [assessment.md](assessment.md).
- **Trade-off accepted:** **no plugin**. Its conflicting rules (explicit model selection, local merge, autonomous "rulings", plan-scoped review) are removed in the [adapted skills](skills/), and its install/privacy costs are avoided rather than managed. The cost is that upstream fixes are not inherited automatically; we re-evaluate deliberately from the pinned `v7.0.2` when there is a concrete reason.
- **Not traded:** human merge authority, independent AI and human review, accepted-ADR baseline, fail-closed mandatory gates, operator-controlled models, and single-writer ownership.

### Remaining risks

1. **Instruction-only permissions.** The proposed permission matrix has not been verified on the installed `v2.4.1`; a skill or prompt could still attempt a denied operation. Mitigation: runtime allowed/denied checks in the pilot / #35, branch protection as defence in depth, and an explicit "instruction-only" label until then.
2. **Evidence over-trust.** Native GitHub evidence is authoritative but must be inspected on the current base/head; a green check on a stale head or an agent comment masquerading as human review would be a regression. Mitigation: the fail-closed rules and the negative cases in [pilot.md](pilot.md).
3. **Pilot incomplete.** No end-to-end demonstration, human review, CI inspection or cost data exists yet. This is the largest open risk; it is reported as incomplete, not success.
4. **Adapted-skill drift.** The seven adapted notes are pinned to `v7.0.2` and do not inherit upstream fixes. Mitigation: recorded provenance, deliberate re-evaluation with the four conflict checks before taking any newer version, and no automatic sync. This replaces the plugin-hoist risk, which no longer exists.
5. **Deferred obligations.** #33/#34/#35/#36 are not satisfied by this evaluation; they remain open and must not be silently dropped or turned into prerequisites for unrelated product work.

## Disposition of #30 and PR #32

- Keep **#30** and **PR #32** open and unchanged, with PR #32 preserved as a historical reference. It was not reset, discarded, overwritten, merged or closed.
- Do **not** change their scope, close them or start a production migration without an **explicit owner decision**. The F-01–F-24 dispositions in [assessment.md](assessment.md#f-01f-24-disposition-traceability) are a reconciliation of principles, not a claim that the PR's obligations are satisfied.
- The accepted default-branch ADR baseline remains authoritative; the ADRs in PR #32 remain proposals. This document adds no ADR and changes none.

## Owner approval required

**Installing the Superpowers plugin is out of scope by decision, not merely pending approval.** Before any of the following, an explicit owner decision is still required: changing #30 / PR #32 / #37 scope or closing them; **activating** the adapted skills and the seven prompts as real `.opencode/` configuration; changing branch protection or CI contracts; live inference; any merge. This deliverable is **authorization to evaluate and propose**, not approval of implementation, deletion, spending or merge.

## If implementation is approved: small, independently reviewable follow-ups

Not one large replacement PR. Each item has its own acceptance boundary and can be reviewed and delivered independently; unresolved requirements stay explicit.

1. **Owner decision** — approve/reject the recommendation and the disposition of #30 / PR #32; record the human reviewer and merge authority for the pilot. No code change.
2. **Runtime permission verification** — on `opencode v2.4.1`, test allowed and technically denied operations per role (write/patch, shell, GitHub/MCP, subagents), separately from voluntary refusals; label instruction-only limits. Reuse #35 infrastructure where available.
3. **Land the minimal workflow config** — if approved, convert the seven [agent prompts](agents/) and the shared [contract](workflow.md#one-delegationreport-contract) into real OpenCode agent configuration in one small PR, with operator-controlled model assignments and no hardcoded IDs.
4. **Practical pilot** — run [pilot.md](pilot.md) in the designated test repository with a real PR, inspected CI, the negative cases and an actual human review; record measured outcomes only. Continue to report incompleteness honestly if the human review is unavailable.
5. **Activate the adapted skills** — if approved, copy [skills/*.md](skills/) into `.opencode/skills/<name>/SKILL.md` with distinct names; no `plugins` entry, no `skills.paths` edit, no restart, no plugin cache. Re-check the four upstream conflicts only when deliberately taking a newer version; do not enable an automatic upstream sync.
6. **Deferred work** — schedule #33/#34/#35/#36 as their own items; do not fold them into a single workflow PR or make them prerequisites for unrelated product development (#27–#29).

## What this decision does not prove

It does not demonstrate the workflow, verify permissions, satisfy any outstanding acceptance criterion of #30, or substitute for the independent review and human approval that AC-07 itself requires. Those remain open by design.
