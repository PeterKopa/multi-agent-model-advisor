# AC-01 — Lessons learned and reuse assessment

## Sources reviewed

- Issue [#30](https://github.com/PeterKopa/multi-agent-model-advisor/issues/30): the original 21 acceptance criteria plus the nine added by the 2026-11-26 scope comments (30 in total), including AI-first development, Right-Sized Work Items, independent AI/human review, version-bound plan and commit-bound evidence, model provenance, CI validation, Context Isolation, Fail-Closed Quality Gates and Single Writer.
- [PR #32](https://github.com/PeterKopa/multi-agent-model-advisor/pull/32): the first implementation, reviewed at head `7d2f374634110abcddfd4a4e9264c6efde313dd5` while open; the owner closed it **unmerged** on 2026-11-29T22:35:33Z ([status note](README.md#owner-actions-observed-after-authoring-2026-11-29)). Its description records 76 reviewed implementation paths and a reviewed-artifact identity; the PR as a whole is +13,604/−10 lines.
- The nine PR #32 review comment threads recording the agreed findings **F-01–F-24** (all dated 2026-11-28, plus the F-17 scope note). Each thread states that its findings are agreed in principle, not implemented, independently verified, or merge-approved.
- The PR #32 status comment of 2026-11-29: an independent Reviewer audit matrix of `2 implemented / 3 partial / 1 deferred / 18 not implemented`, all 30 criteria still open, `merge_ready = false`, five open `OD-*` decisions, and the named-human review still pending.
- The retrospective themes quoted in issue #38. Per the issue, the retrospective is a source of lessons, **not** a binding replacement specification; its suggested two-to-three-role limit, fixed file/test/rule/ADR counts, single readiness boolean and mandatory custom validator are explicitly not adopted.

Related but out of scope for this evaluation: #33 (bounded recovery), #34 (evidence/model comparison), #35 (remote E2E infrastructure), #36 (Explorer). #33/#34/#36 were closed `not_planned` by the owner on 2026-11-29; #35 remains open — see the [status note](README.md#owner-actions-observed-after-authoring-2026-11-29).

## Demonstrated facts, historical claims and unresolved decisions

**Observed on 2026-11-29 (verifiable).**

- The installed OpenCode CLI reports `opencode v2.4.1`, matching the version previously documented for #30.
- PR #32 was `OPEN` and not merged when the review record was captured; the owner closed it **unmerged** later the same day. Its head, file inventory and the +13,604/−10 totals come from `gh pr view 32`; the 76-path reviewed identity and the `release_ready=false` / `merge_ready=false` statements come from its description and status comment.
- `tools/workflow_check.py` is 5,640 added lines; `tools/audit_validator.py` 657; `docs/workflow/ledgers/issue-30.md` 961; `docs/workflow/development-workflow.md` 487; `docs/workflow/feedback-contract.md` 292; `opencode.jsonc` 290; 68 fixture files under `docs/validation/fixtures/`.
- All 24 findings carry an "agreed in principle, pending implementation and independent verification" status; none is a named-human review attestation.
- Superpowers is at release `v7.0.2` (commit `22f0b463e7a5e579904dd6211a520321035526f7`, 2026-11-03) and is MIT licensed.

**Historical claims treated as claims, not re-proven here.** That the first attempt "did not reach merge readiness" is consistent with PR #32 being closed **unmerged** and the status comment above. The retrospective's counts and its account of why the attempt stalled are not independently re-derived; they are used only as lessons. Where the retrospective contradicts agreed governance (e.g. a single readiness boolean, a mandatory validator), #38 and the agreed PR #32 F-01/F-09 decisions govern.

**Unresolved decisions.** `OD-ROLE` (per-role tool/MCP lockdown), `OD-BRANCH` (branch protection), `OD-ADR-LIVE` (live ADR baseline), `OD-PR-INVENTORY` (baseline/proposal inventory), `OD-SCOPE-R3` (Revision 5 scope); and the accepted-ADR baseline versus open-PR proposals. The owner has since closed PR #32 unmerged and #33/#34/#36/#37 as `not_planned`; that resolves the *disposition of those items* but **not** the `OD-*` decisions, #30's criteria or #35. #30 and #35 remain open; none of the above is resolved by this document. Note also that `main` currently has no branch protection configured (observed 2026-11-29), so `OD-BRANCH` is an open, owner-owned change. This assessment is the evaluator's reconciliation, **not an owner-approved decision (review F-06)**; effective permissions on `v2.4.1` are unverified and legacy configuration syntax alone does not establish a defect (review F-03).

## The lessons applied here

| Lesson from #38 | Applied as |
| --- | --- |
| Outcome before assurance machinery | The deliverable is a short workflow and a decision, not a passing validator suite. No validator is built. |
| Mechanisms before promises | Permissions, gates and provenance are labelled proposed/instruction-only, never "enforced"; effective runtime checks are deferred to the pilot. |
| Independent evidence | Observed GitHub/CI/PR evidence is separated from contributor reports and unknowns; agent-generated comments are distinguished from human review. |
| Avoid complexity feedback | Each defect is corrected at its cause once; no new rule, ledger entry or plan revision is added per defect. |
| Keep governance achievable | `pr_ready` (a PR can be published) is separated from `merge_ready` (a PR may be merged), with no circular dependency. |
| Respect configuration and privacy | **No plugin install, by owner direction / recommended design** — selected Superpowers methods are adapted into native V2 project-local definitions under `.opencode/`. No **plugin** configuration and no **personal/global** configuration was edited; the deliverable itself is proposed V2 configuration. The evaluation does **not** claim that a plugin install must edit personal configuration: OpenCode supports project-local `opencode.json` (review F-11). No model/provider override, no silent fallback, **no V1 fallback**. |
| Control scope | The deliverable is 23 markdown files / 1,329 lines across `docs/workflow-v2/` (8) and `.opencode/` (15: 7 agents, 7 skills, 1 notice); #33/#34/#36 were closed `not_planned` by the owner and #35 remains open — none is duplicated here. |

## Reuse / Adapt / Build / Drop assessment

### Reuse — agreed requirements and principles (not incidental machinery)

Retained unchanged: the seven role responsibilities from #38; human authority over goals, material scope/architecture decisions, independent final code review and merge; independent AI review and testing; the ADR lifecycle (accepted default-branch ADRs authoritative, open-PR ADRs are proposals); Right-Sized Work Items; Context Isolation with fresh task-specific context; Single Writer / explicit write ownership; model provenance with explicit unknowns (F-24); Fail-Closed Quality Gates; bounded correction and escalation (F-13 / #33); the optional low-cost Explorer (#36); and operator-controlled model assignment.

### Adapt — proven mechanisms simplified

| Existing mechanism | v2 form |
| --- | --- |
| 292-line feedback contract + 487-line development workflow + 170-line `AGENTS.md` | One [concise delegation/report contract](workflow.md#one-delegationreport-contract) and one workflow document; shared procedures are referenced, not copied into seven prompts. |
| Six `.opencode/agents/*.md` prompts + 290-line `opencode.jsonc` permission matrices | Seven concise prompts in [agents/](../../.opencode/agents/) plus a single [proposed permission matrix](governance-and-evidence.md#proposed-permission-matrix-ac-04). Each prompt stays within the flexible 100-line guideline. |
| Hand-maintained 961-line ledger and structural coverage tables | The GitHub issue/PR is the authoritative inventory; coverage is recorded once in the PR description, with stable criterion IDs. |
| Plan-section SHA bookkeeping and a frozen reviewed artifact | One versioned plan document in the PR; material changes are recorded in the PR and trigger affected independent review. |
| `release_ready`, `ci`/`all` modes, a separate live release record | Two PR-scoped gates, `pr_ready` and `merge_ready`; software release is out of scope (PR #32 F-01). |
| Superpowers `v7.0.2` skills (installed via the git-backed plugin) | **Take the content, not the plugin:** seven concise, adapted, versioned files in [skills/](../../.opencode/skills/) with MIT attribution, covering the seven areas named in #38. Conflicting assumptions (explicit model selection, local merge, "rulings", plan-scoped review) are removed — see [superpowers-evaluation.md](superpowers-evaluation.md). |

### Build — the minimal new artifacts

Only: this evaluation directory, seven concise proposed role prompts, seven concise adapted skill files, one shared delegation/report format, and one proposed permission/evidence matrix. No **installed** plugin, no scheduler, service, schema, state store, CLI or validator. A bespoke check would need a demonstrated need first; none is demonstrated here.

### Drop — explicit proposed scope reductions

These are **proposals**, listed so that no requirement is silently discarded. They drop *machinery*, while the agreed *principles* above are preserved through native GitHub evidence and concise records:

- `tools/workflow_check.py` (5,640 lines) and `tools/audit_validator.py` (657 lines).
- The 68 synthetic fixture files under `docs/validation/fixtures/`, `docs/validation/README.md` (772 lines) and the byte-captured `workflow-check-output.txt`.
- The hand-maintained 961-line ledger, its structural coverage tables and the plan-section hash identity.
- The separate live release record and `release_ready` semantics, and the `ci`/`all` trusted-mode split.
- `opencode.jsonc`'s per-command push allowlist matrices and mutation-tested deny samples.
- Fixed numerical quotas (role count, AC count, file/test/rule/ADR counts, readiness-formula size) as quality proxies — a #38 non-goal.

This is a reduction from 76 reviewed paths and +13,604 lines to 23 files / 1,329 lines across `docs/workflow-v2/` and `.opencode/`, including seven adapted skills. It is not a claim that #30's requirements were wrong; it is a claim that their first *implementation* carried assurance machinery disproportionate to the outcome.

### Defer — explicitly, not omitted

- Full #33/#34/#36 follow-ups (closed `not_planned` by the owner on 2026-11-29 — see the [status note](README.md#owner-actions-observed-after-authoring-2026-11-29)) and the still-open #35 remote E2E harness. Their independent deliverables are not turned into prerequisites here.
- Runtime verification of effective permissions, and the practical pilot: see [pilot.md](pilot.md).
- Any production migration, ADR acceptance, or change to #30 / #35 scope (PR #32 is closed): owner decision, see [decision.md](decision.md).

## F-01–F-24 disposition traceability

No **PR #32** agreed finding is dropped silently; every `F-xx` token in this table belongs to that set. "Keep" preserves the principle in the v2 design; "Adapt" changes the mechanism; "Defer" points to a named follow-up; "Drop" removes only the bespoke mechanism while the principle is kept by other means.

| Finding | Disposition | Where in v2 |
| --- | --- | --- |
| F-01 | Keep | Two PR-scoped gates, release out of scope — [governance-and-evidence.md](governance-and-evidence.md#two-gates-no-circular-dependency-ac-05). |
| F-02 | Keep | Open-PR ADRs are proposals; a reviewed proposal is not a blocker — same file. |
| F-03 | Adapt | GitHub issue + PR comments are the authoritative inventory; no second ledger; Reviewer checks completeness against the issue — [workflow.md](workflow.md). |
| F-04 | Adapt | Base/head taken from trusted GitHub PR context; evidence bound in the PR — [governance-and-evidence.md](governance-and-evidence.md). |
| F-05 | Keep + Defer verification | Permission matrix proposed and explicitly labelled instruction-only; effective checks belong to the pilot / #35 — same file. |
| F-06 | Adapt | One versioned plan in the PR; material changes recorded and re-reviewed; no hash bookkeeping — [workflow.md](workflow.md#the-workflow). |
| F-07 | Adapt | ADR classification by PR base/head diff through human PR review, not branch-name heuristics. |
| F-08 | Keep | Unresolved required blockers keep the applicable gate closed; partial valid evidence preserved — [governance-and-evidence.md](governance-and-evidence.md). |
| F-09 | Drop mechanism / Keep principle | No bespoke validator; native GitHub checks instead; no per-issue validator or CI rewrites. |
| F-10 | Adapt | Unique task IDs and explicit read-only scopes in the delegation packet — [workflow.md](workflow.md#one-delegationreport-contract). |
| F-11 | Keep | Single-writer coordination before dispatch; overlapping writes serialized — [workflow.md](workflow.md#write-ownership-and-correction). |
| F-12 | Drop mechanism / Keep principle | One report format; no separate fixture/live reconciliation paths. |
| F-13 | Keep | Maximum five attempts per distinct blocker, early stop on no progress, escalation — [workflow.md](workflow.md#write-ownership-and-correction); continuity records would have been a #33 follow-up (since closed `not_planned`). |
| F-14 | Adapt | Readiness bound to the actual current PR base/head via GitHub context, inspected in the PR. |
| F-15 | Drop mechanism / Keep principle | No bespoke schema; native PR/CI evidence and human inspection instead. |
| F-16 | Keep | Human merge approval in the PR, outside the reviewed commit; no agent merge. |
| F-17 | Defer | To #35; no new test infrastructure here. |
| F-18 | Keep | Evidence must match the claim; executed checks distinguished from command strings via CI logs. |
| F-19 | Keep | Optional gaps visible, blocking only when they affect mandatory obligations. |
| F-20 | Keep | Stable finding IDs; blocking findings stay open until independently verified or validly accepted. |
| F-21 | Adapt | Canonical repository-relative write scopes in the delegation packet; instruction-level. |
| F-22 | Adapt | Task-level criterion assignment in the delegation packet; missing required reports block. |
| F-23 | Adapt | Ownership handover recorded in the packet/PR; no event store. |
| F-24 | Keep | Orchestrator selects role/task, never model/provider/variant; no override, no silent fallback; provenance recorded where observable — [workflow.md](workflow.md#model-assignment-and-provenance-f-24). |

## What this assessment does not prove

It is a document-level reconciliation, not an independently verified inventory of PR #32. It does not demonstrate that a single criterion is satisfied, that effective permissions hold, or that the proposed workflow operates. Those belong to the pilot and to the PR review process.
