# Workflow v2: lightweight multi-agent development workflow — evaluation

Status: **proposal / evaluation record**, dated 2026-11-29. This directory implements issue #38. It is documentation only: it adds no active OpenCode configuration, **no Superpowers plugin (by decision)**, no validator, no CI change and no product code. Nothing here is merged, approved or enforced.

The chosen approach: **adopt selected Superpowers working methods as adapted, versioned, project-local skills in [skills/](skills/) — and do not install the plugin.** See [skills/README.md](skills/README.md) for why.

## What this is

Issue #38 asks whether [Superpowers](https://github.com/obra/superpowers), native OpenCode capabilities and GitHub can give the project a simpler, more reliable AI-first development workflow than the first attempt (#30 / PR #32). That attempt grew to 30 acceptance criteria, a 961-line hand-maintained ledger, a 5,640-line bespoke validator, 76 reviewed implementation paths and +13,604 lines in total, and did not reach merge readiness.

These documents are the evaluation and a **proposed** minimal target workflow. They are deliberately small. They are not a working framework, and they do not claim that the proposed workflow has been operated end to end.

## Honesty about evidence

Three kinds of statement are kept distinct throughout:

- **Observed / verified here** — read directly from GitHub or the local machine on 2026-11-29: OpenCode `v2.4.1`; PR #32's state and file inventory; the F-01–F-24 review comments; the Superpowers `v7.0.2` release, MIT `LICENSE`, `.opencode/INSTALL.md` and OpenCode docs. Each is cited where used.
- **Upstream-documented, not observed here** — behaviour Superpowers documents for its plugin (install, skill discovery, subagent mapping), cited only to document the **rejected** option. The plugin is deliberately **not** installed; no Superpowers skill was run. Selected methods were adapted into [skills/](skills/) instead, with MIT attribution and a pinned source version.
- **Proposed / unresolved** — the v2 design, its permissions, its gates and all owner decisions. These are instruction-level proposals, not demonstrated enforcement.

The practical pilot (AC-06) has **not been run**; see [pilot.md](pilot.md). Per the issue, an unavailable human review or capability makes the pilot incomplete rather than successful, and synthetic all-green fixtures or agent attestations are not counted as completion.

## Scope boundaries

- PR #32, #30 and #33–#37 are unchanged and left open. PR #32 is preserved as a historical reference pending an owner decision; it was not merged, closed, reset or overwritten.
- No issue or PR was closed, no branch protection changed, no model/provider or personal configuration edited, no plugin installed (by decision, not as a temporary limitation), no live inference run, no merge performed.
- No bespoke validator, schema, ledger or state store is added. Only native GitHub evidence and concise records are proposed.
- The seven roles are the initial target stated in #38 and are unchanged. They are invoked according to task needs, not as a mandatory seven-agent sequence.

## Contents

| File | Acceptance criteria | What it contains |
| --- | --- | --- |
| [assessment.md](assessment.md) | AC-01 | Lessons learned; Reuse / Adapt / Build / Drop assessment; F-01–F-24 dispositions; explicit scope reductions. |
| [superpowers-evaluation.md](superpowers-evaluation.md) | AC-02 | Pinned version, licensing, compatibility, the **rejected** plugin install, skill and subagent discovery, conflicting assumptions, limitations. |
| [skills/](skills/) | AC-02, AC-03 | Seven concise, adapted Superpowers skills (versioned, in-repo, MIT-attributed); no plugin. |
| [workflow.md](workflow.md) | AC-03 | Issue-to-PR workflow, seven roles, mapping to the adapted skills and native capabilities, one delegation/report contract, right-sized work, write ownership, escalation. |
| [agents/](agents/) | AC-03 | Seven concise proposed role prompts, each within the flexible 100-line guideline. |
| [governance-and-evidence.md](governance-and-evidence.md) | AC-04, AC-05 | Human authority, permissions, privacy; minimal evidence and `pr_ready` / `merge_ready` gates. |
| [pilot.md](pilot.md) | AC-06 | Bounded pilot design and an honest "not executed / incomplete" status. |
| [decision.md](decision.md) | AC-07 | Comparison, recommendation, trade-offs, risks, disposition of #30/PR #32, follow-up work items, owner approval. |

## Acceptance-criteria status

| AC | Status |
| --- | --- |
| AC-01 | Documented in `assessment.md`. |
| AC-02 | Documented in `superpowers-evaluation.md`; version pinned; selected methods **adapted** into `skills/`; plugin **not** installed. |
| AC-03 | Proposed in `workflow.md` and `agents/`; not activated as configuration. |
| AC-04 | Proposed and analysed in `governance-and-evidence.md`; effective permissions **not verified** here. |
| AC-05 | Proposed in `governance-and-evidence.md`; no bespoke validator. |
| AC-06 | **Incomplete by design** — pilot not run; human review unavailable in this session. See `pilot.md`. |
| AC-07 | Comparison and recommendation delivered as a proposal; **owner approval outstanding**, no scope change, closure or migration performed. |

No acceptance criterion is claimed satisfied by evidence of an executed workflow. "Independently reviewed" is **not** claimed for this deliverable: it is a single-agent authoring pass, and independent Reviewer/Tester and human review belong to the pilot and PR process described in `pilot.md` and `decision.md`.
