# Workflow v2: lightweight multi-agent development workflow — evaluation

Status: **proposal / evaluation record**, dated 2026-11-29 and revised 2026-12-01 after the consolidated review of PR #39 (**Changes requested**). This deliverable implements issue #38 across `docs/workflow-v2/` (evaluation) and `.opencode/` (**proposed native V2 configuration**: seven agent prompts, seven skills). It adds no **plugin** (owner direction; not an owner-approved architecture decision), no validator, no CI change and no product code. **OpenCode V2 is the only supported target; no V1 compatibility or fallback is provided — a V1 fallback is a missed goal, not a compatibility feature.** Nothing here is merged to `main`, approved (AC-07) or runtime-enforced.

The **recommended** approach (the evaluator's proposal; AC-07 owner approval outstanding): **adopt selected Superpowers working methods as adapted, versioned, project-local skills in [skills/](../../.opencode/skills/) — and do not install the plugin** (owner direction). See [skills/README.md](skills/README.md) for the corrected reasoning (review F-06 / review F-11).

## What this is

Issue #38 asks whether [Superpowers](https://github.com/obra/superpowers), native OpenCode capabilities and GitHub can give the project a simpler, more reliable AI-first development workflow than the first attempt (#30 / PR #32). That attempt grew to 30 acceptance criteria, a 961-line hand-maintained ledger, a 5,640-line bespoke validator, 76 reviewed implementation paths and +13,604 lines in total, and did not reach merge readiness.

These documents are the evaluation and a **proposed** minimal target workflow. They are deliberately small. They are not a working framework, and they do not claim that the proposed workflow has been operated end to end.

## Honesty about evidence

Three kinds of statement are kept distinct throughout:

- **Observed / verified here** — read directly from GitHub, the official OpenCode docs or the local machine: OpenCode `v2.4.1`; PR #32's file inventory and review record (captured while it was still open); the F-01–F-24 review comments; the Superpowers `v7.0.2` sources at the **immutable commit** `22f0b463e7a5e579904dd6211a520321035526f7`; the [OpenCode config docs](https://opencode.ai/docs/config/#locations) (project-local configuration); the owner's later closures and the absence of branch protection on `main`. Each is cited where used.
- **Upstream-documented, not observed here** — behaviour Superpowers documents for its plugin (install, skill discovery, subagent mapping), cited only to document the **not-recommended** option. The plugin is deliberately **not** installed; no Superpowers skill was run. Selected methods were adapted into [skills/](../../.opencode/skills/) instead, with MIT attribution and a pinned source version.
- **Proposed / unresolved** — the v2 design, its permissions, its gates and the owner's approval of this proposal. These are instruction-level proposals, not demonstrated enforcement. The owner has since closed PR #32 / #33 / #34 / #36 / #37 (see the status note below), and PR #39 received **Changes requested**; corrections are applied here but **human review and owner approval are still outstanding**.

The practical pilot (AC-06) has **not been run**; see [pilot.md](pilot.md). Per the issue, an unavailable human review or capability makes the pilot incomplete rather than successful, and synthetic all-green fixtures or agent attestations are not counted as completion.

## Version target: V2 only (owner direction)

**OpenCode V2 is the only supported target for this deliverable. A V1 fallback is not wanted and counts as the goal being missed.** Accordingly:

- All seven agent prompts and seven skills use **native V2 syntax only**: `permissions` (ordered `{action, resource, effect}` list) with V2 actions (`shell`, `subagent`, `edit`, `webfetch`); no V1 frontmatter fields (`permission`, `tools`) and no V1 tool/action names (`bash`, `task`, `write`, `patch`), no `name` override on agents (IDs are path-derived), no mixed V1/V2 frontmatter. Per the [V2 migration docs](https://opencode.ai/docs/migrate-v1/#agent-files), a file using `permissions` is read as V2 — the deprecated V1 auto-translation is **not** relied upon.
- The seven skills keep their `name` frontmatter field because it is a native V2 **display label**; their IDs are path-derived from `.opencode/skills/*.md`. No V1 `SKILL.md` directory form is used.
- This is a **version-target decision by the owner**, not AC-07 approval of the workflow architecture, not a runtime-verification result and not a claim that V1 cannot read a Markdown file.
- Evidence of the current state (observed 2026-12-01 on `opencode v2.4.1`): `opencode debug agents` lists all seven roles under their names as `primary` agents. The six globally configured roles keep their operator-configured models and gain the project permission rules; `explorer` is newly added with no model set. The harness advertises all seven skills under their names, while `THIRD-PARTY-NOTICE.md` (no `description`) is registered but **not** advertised. These are **configuration/discovery observations**, not proof of effective permission enforcement (review F-03 / AC-04), runtime compatibility (AC-02) or an executed workflow (AC-06).

## Scope boundaries

- **By this work:** no issue or PR was closed, no branch protection changed, no model/provider or personal configuration edited, no plugin installed (per owner direction; the wider architecture is still a proposal), no live inference run, no merge performed.
- #30 and #35 remain open. PR #32 was closed **unmerged** by the owner and is preserved as a historical reference; #33/#34/#36/#37 were closed `not_planned` by the owner.
- No bespoke validator, schema, ledger or state store is added. Only native GitHub evidence and concise records are proposed.
- The seven roles are the initial target stated in #38 and are unchanged. They are invoked according to task needs, not as a mandatory seven-agent sequence — but the **independent Reviewer and Tester checks are never skipped** (review F-10).

## Owner actions observed after authoring (2026-11-29)

The evaluation below describes the repository as it was when written. Later the same day the owner (PeterKopa) acted on the old workflow line. These are **observed GitHub facts, not actions of this evaluation**:

| Item | Observed state | Timestamp (UTC) |
| --- | --- | --- |
| PR #32 | closed, **not merged** (`merged=false`, head `7d2f374`), no state reason, no closing comment | 2026-11-29T22:35:33Z |
| #37 | closed `not_planned`, no closing comment | 2026-11-29T22:39:19Z |
| #33 | closed `not_planned` | 2026-11-29T22:39:42Z |
| #34 | closed `not_planned` | 2026-11-29T22:39:54Z |
| #36 | closed `not_planned` | 2026-11-29T22:40:14Z |
| #30, #35, #38 | still open | — |
| `main` | head `532594b`; **no branch protection** configured (API 404) | 2026-11-29 |

No rationale or approval comment was recorded for any closure. **These closures are not interpreted here as approval of this proposal**: AC-07 owner approval, the independent human review and the human merge decision remain outstanding. Present-tense statements elsewhere in these documents describe the state at authoring time and are superseded by this note only where they conflict.

## Consolidated review (PR #39): disposition

A consolidated review of commit `ee85da11` returned **Changes requested**. It supported the lightweight hybrid **in principle** — seven roles, adapted skills, native OpenCode capabilities and GitHub governance, no new comprehensive validator — and required the corrections below. **This is review feedback, not an owner approval of the architecture (AC-07).** The review's F-01–F-11 are a **separate numbering** from the F-01–F-24 agreed findings recorded from PR #32 in `assessment.md`; they are not the same items. To keep them distinct outside the two disposition tables, an inline reference to this review's findings is written **`review F-xx`** and an explicit agreed finding **`PR #32 F-xx`**; any other bare `F-xx` denotes the PR #32 set (F-12–F-24 are unambiguous). Both disposition tables keep bare tokens under their own headings.

| Finding | Priority | Disposition in these documents |
| --- | --- | --- |
| F-01 | P1 | Pre-PR independent verification is separated from post-publication CI verification — [governance-and-evidence.md](governance-and-evidence.md#two-verification-phases), `workflow.md` steps 6/8, `pilot.md`, `skills/verification.md`. |
| F-02 | P1 | Isolated workspace and single-writer ownership are established **before the first writing agent** — [workflow.md](workflow.md#the-workflow) step 3, `skills/git-handover.md`, `skills/delegation.md`, `agents/git-manager.md`. |
| F-04 | P2 | Negative cases assigned to the correct gate: unmet criterion → `pr_ready`; stale CI evidence → `merge_ready` — [governance-and-evidence.md](governance-and-evidence.md#negative-case-deliberately-unmet-criterion--stale-evidence). |
| F-05 | P1 | Agents and skills now exist as **proposed native V2 config** in `.opencode/` on this branch (static discovery observed); they must still be **activated and verified in the test repository before the pilot and before production migration** — [decision.md](decision.md#if-implementation-is-approved-small-independently-reviewable-follow-ups), `skills/README.md`, `pilot.md`. |
| F-06 | Non-blocking | The recommendation is labelled as the evaluator's, not an owner-approved architecture decision — throughout, especially `decision.md`, `superpowers-evaluation.md` and `skills/README.md`. |
| F-07 | P2 | Internal references and the MIT notice are preserved by the **real `mv`** into `.opencode/` (0 broken links, notice reachable from all seven skills, 2026-12-01); the same check must be re-run on activation in the test repository — [skills/README.md](skills/README.md#reference-preservation-review-f-07). |
| F-08 | Non-blocking | Upstream sources referenced at the immutable commit `22f0b463` — [superpowers-evaluation.md](superpowers-evaluation.md#immutable-source-references). |
| F-09 | Withdrawn | Reviewer withdrew it: missing measurements from an explicitly unexecuted pilot are not a separate defect. No action. |
| F-10 | P2 | Trivial-task example no longer drops mandatory independent checks — [workflow.md](workflow.md#design-principles). |
| F-11 | P2 | Corrected the overclaim that a plugin install necessarily changes personal configuration; OpenCode supports project-local config — [superpowers-evaluation.md](superpowers-evaluation.md#installation-and-configuration-behaviour-not-recommended-not-executed). |
| F-03 | Open verification | Effective runtime permissions on `v2.4.1`; legacy configuration syntax alone does not establish a defect. |

## Open verification (still outstanding)

These are **not** satisfied by this evaluation and are not claimed as such:

- **review F-03 / AC-04** — verify effective runtime permissions on OpenCode `v2.4.1` (allowed versus technically denied operations), separately from voluntary refusals. The presence of legacy configuration syntax (e.g. PR #32's `opencode.jsonc`) is not by itself evidence of a defect.
- **AC-02** — runtime compatibility of the adapted skills and the native tool mapping on `v2.4.1` is upstream-documented, not observed here.
- **review F-05 / AC-06** — activate and verify agents and skills in the test repository, then run the practical end-to-end pilot: a real PR, inspected CI on the exact head, the negative cases at the correct gates and a named-human review.
- **AC-07** — owner approval. Issue #38 remains open; PR #39 is not merged.

## Contents

| File | Acceptance criteria | What it contains |
| --- | --- | --- |
| [assessment.md](assessment.md) | AC-01 | Lessons learned; Reuse / Adapt / Build / Drop assessment; F-01–F-24 dispositions; explicit scope reductions. |
| [superpowers-evaluation.md](superpowers-evaluation.md) | AC-02 | Pinned immutable sources, licensing, compatibility, the **not-recommended** plugin install, skill and subagent discovery, conflicting assumptions, limitations. |
| [skills/](../../.opencode/skills/) | AC-02, AC-03 | Seven native V2, adapted Superpowers skills (versioned, in-repo, MIT-attributed); no plugin. |
| [workflow.md](workflow.md) | AC-03 | Issue-to-PR workflow, seven roles, mapping to the adapted skills and native capabilities, one delegation/report contract, right-sized work, write ownership, escalation. |
| [agents/](../../.opencode/agents/) | AC-03 | Seven native V2 proposed role prompts under the seven role names, each within the flexible 100-line guideline. |
| [governance-and-evidence.md](governance-and-evidence.md) | AC-04, AC-05 | Human authority, permissions, privacy; minimal evidence and `pr_ready` / `merge_ready` gates. |
| [pilot.md](pilot.md) | AC-06 | Bounded pilot design and an honest "not executed / incomplete" status. |
| [decision.md](decision.md) | AC-07 | Comparison, recommendation, trade-offs, risks, disposition of #30/PR #32, follow-up work items, owner approval. |

## Acceptance-criteria status

| AC | Status |
| --- | --- |
| AC-01 | Documented in `assessment.md`. |
| AC-02 | Documented in `superpowers-evaluation.md`; version pinned to immutable commit `22f0b463`; selected methods **adapted** into `.opencode/skills/`; plugin **not** installed. **Static V2 syntax and discovery are observed on `v2.4.1`; effective runtime behaviour is unverified.** |
| AC-03 | Proposed native V2 configuration in `.opencode/agents/` and `.opencode/skills/`, under the seven role names and seven skill names. **Discovery on this branch was observed** (`opencode debug agents`: all seven roles present as `primary`; the six global models retained, `explorer` added; seven skills advertised by the harness). F-05 activation/verification in the **test repository** and runtime enforcement remain open pilot preconditions. |
| AC-04 | Proposed and analysed in `governance-and-evidence.md`; effective permissions **not verified** here. |
| AC-05 | Proposed in `governance-and-evidence.md`; no bespoke validator. |
| AC-06 | **Incomplete by design** — pilot not run; preconditions (activated/verified agents and skills) and human review unavailable in this session. See `pilot.md`. |
| AC-07 | Comparison and recommendation delivered as a **proposal**; **owner approval outstanding** (PR #39 returned *Changes requested*), no scope change, closure or migration performed **by this work**. |

No acceptance criterion is claimed satisfied by evidence of an executed workflow. "Independently reviewed" is **not** claimed for this deliverable: it is a single-agent authoring pass, corrected against the consolidated review but still awaiting an independent Reviewer/Tester review and a human review, as described in `pilot.md` and `decision.md`.
