# AC-04 / AC-05 — Governance, permissions, privacy, evidence and gates

Everything in this file is a **proposal**, except the observed facts about the installed OpenCode version, PR #32, the repository's branch-protection state, OpenCode's project-local configuration support and the **static native-V2 discovery** of the `.opencode/` definitions on `v2.4.1`. Effective permissions were **not** tested on this machine; discovery is not enforcement, and instruction-only limits are labelled as such. This deliverable targets **V2 only — no V1 fallback**.

## Human authority (AC-04)

- The human defines and approves **goals**, **material scope and architecture decisions**, performs the **independent final code review**, and alone performs the **merge**. AI agents own planning, implementation, automated verification, independent technical review and PR preparation.
- **ADR baseline.** Accepted ADRs merged into the default branch are the authoritative architecture baseline. New or changed ADRs in an open PR are **proposals** regardless of declared status; they take effect only after human approval and merge (PR #32 F-02). A correctly reviewed proposal is **not** itself a merge blocker; unresolved required decisions, conflicts, invalid ADR changes and missing mandatory review/evidence are.
- Final approval is recorded **in the PR**, outside the reviewed commit, so that recording it does not change the reviewed SHA (F-16). No agent merges; no self-referential approval commit.
- **Agent-generated comments are not human review.** An actual human review is a GitHub review by the human owner, distinguished from agent-authored status comments and AI review reports (a distinction the PR #32 record itself makes repeatedly).

## Proposed permission matrix (AC-04)

Proposed effective **native V2** tool permissions per role, across the applicable `edit`, `shell`, `subagent` and GitHub/MCP action paths. These are **instruction-level proposals**, not verified enforcement; the verification plan is in [pilot.md](pilot.md). The frontmatter uses V2 `permissions` rules only — no V1 fields and no V1 fallback.

| Role | File `edit` | `shell` | GitHub / MCP writes | `subagent` | Default-branch writes |
| --- | --- | --- | --- | --- | --- |
| Orchestrator | plan/PR record only | read-only | none (delegates) | allowed (the only delegator) | denied |
| Explorer | **none** (read-only scope) | read-only commands only | none | **denied** | denied |
| Planner | plan/ADR proposal docs | read-only | none | denied | denied |
| Reviewer | **none** | read-only | none | denied | denied |
| Implementer | product code + tests, within task scope | tests/builds in isolated scratch | none | denied | denied |
| Tester | **none** | test execution in isolated scratch | none (reads CI) | denied | denied |
| Git Manager | none (Git objects only) | `git` within an allowlist | branch/commit/push/PR creation | denied | **denied** |

Boundaries to be verified separately from instructions: that denied operations are technically refused (not merely voluntarily declined), that allowed operations work, that no agent can push or merge to the default branch, and that skill guidance cannot override permissions. Branch protection is human-owned and was **not** changed here; `main` currently has **no branch protection** configured (GitHub API 404, observed 2026-11-29), so none of the default-branch-write denials above are mechanically enforced today. Instruction-only limits are explicitly labelled: the matrix is a prompt/config proposal until a runtime check demonstrates it.

## Privacy and configuration (AC-04)

- Personal provider/model settings, credentials and tokens stay in their existing authorized locations outside the repository. No agent edits them, no silent fallback, no unauthorized override, no restart on model unavailability — report and escalate (F-24).
- No provider/model identifier is hardcoded in repository agent definitions.
- Keep credentials, private prompts, source content and personal configuration out of repository evidence; use minimized or synthetic references. No live inference, paid fallback or external transfer without explicit authorization.
- **No Superpowers plugin is installed.** The adopted methods are versioned, MIT-attributed **native V2** definitions in [skills/](../../.opencode/skills/), so there is **no plugin configuration** (no `plugins` entry) and **no personal/global configuration edit** — no fetched-JS execution, no outbound fetch and no telemetry. **The deliverable itself is proposed native V2 project-local configuration** in `.opencode/` on this unmerged branch (V2 only — no V1 fallback); it is not merged to `main`, not activated in production and not owner-approved (AC-07). The recommendation to avoid the plugin is the evaluator's, with the owner's direction not to install it; it is **not** based on a claim that a plugin install must edit personal configuration — OpenCode supports project-local `opencode.json` (review F-11) — and it is **not** an owner-approved architecture decision (review F-06). See [superpowers-evaluation.md](superpowers-evaluation.md).

## Two gates, no circular dependency (AC-05)

`pr_ready` and `merge_ready` are **distinct PR-scoped stages**, backed by two distinct verification phases (below). Software release readiness is out of scope (PR #32 F-01).

### Two verification phases

Verification is split by **when the evidence can exist**; the split is what removes the circular dependency (review F-01).

| Phase | When | Independent checks | Evidence available | Gate it feeds |
| --- | --- | --- | --- | --- |
| **Pre-PR independent verification** | Before publication, in the isolated workspace | Reviewer: plan and code against the original issue and approved criteria. Tester: local test results, acceptance-criteria coverage and expected-evidence reconciliation. | Local test runs, static references, the versioned plan, the delegation/report records. **No PR CI exists yet** — no PR has been published. | `pr_ready` |
| **Post-publication CI verification** | After the PR exists, on the exact published head | Tester: inspect required CI logs bound to that base/head; independent review re-scoped to changed scope; named-human review recorded in the PR. | GitHub Actions runs, PR review records, human approval. | `merge_ready` |

Local test execution is **not** CI and is never reported as CI evidence. Post-publication CI cannot be an input to `pr_ready`, because a PR must be published before CI can run on its head; conversely `pr_ready` never claims CI results. A head that moves after publication invalidates post-publication CI evidence for the new head, but does not retroactively void `pr_ready` — see the negative case below.

### `pr_ready` — PR preparation (a PR may be published)

- A versioned plan exists (written by the Planner, or by the Orchestrator when the Planner is skipped) and was independently reviewed against the original issue; material changes were recorded and affected review repeated.
- **Pre-PR independent verification is complete (review F-01):** implementation is complete, local tests pass in the isolated workspace, the independent AI plan review and independent AI code review against the original issue have no blocking findings, and the independent Tester has reconciled acceptance-criteria coverage and expected evidence (recorded in the PR description at publication).
- Write ownership was honored; no unresolved required decision remains **that is not owned by the PR process itself**.
- Human handover approval is recorded (the human authorizes publishing the reviewed change).
- **Does not require** PR CI results or the human PR code review — those are **post-publication** evidence. This is what removes the circular dependency (review F-01). After the human handover approval, the Git Manager publishes the PR.

### `merge_ready` — merge readiness (a PR may be merged by a human)

- All **required** acceptance criteria have **current** evidence bound to the exact PR base/head; base/head come from trusted GitHub PR context, not contributor-supplied values (PR #32 F-04/F-14).
- **Post-publication CI verification (review F-01):** required CI checks on that exact head are **inspected** by the Tester — distinguish `passed`, `failed`, `skipped`, `unavailable`, `blocked` and `contributor-reported`; a green unrelated check does not satisfy a missing required one (F-18). CI on a previous head is stale, not passing.
- The independent AI review (original issue, not just the plan) and the independent Tester evidence are **re-scoped to changes since publication** and current for this head; the **named-human code review** is recorded in the PR.
- No blocking finding, unresolved required decision, contradictory report, stale verification or skipped mandatory evidence remains; optional criteria remain visible but do not automatically block (F-19).
- ADR proposals in the PR are correctly reviewed; the accepted default-branch baseline remains authoritative.

`merge_ready` permits but never requires a human merge. It is not a release signal.

### Fail-closed rules

Missing, stale, contradictory, skipped, blocked or unverified **mandatory** evidence prevents the **applicable** gate: a gap in `pr_ready` evidence blocks publication; a gap in `merge_ready` evidence blocks merge, not publication. Optional gaps are visible and block only when they affect a mandatory obligation. A retry limit, a passing validator or an agent attestation never converts an unverified requirement into a pass (F-13/F-20).

## Minimal evidence — native mechanisms only (AC-05)

Use, in order of preference:

1. **GitHub as the authoritative store** — the issue and its comments for approved criteria (stable IDs), the PR for the versioned plan, coverage record, review comments and human approval, and the PR's base/head as the artifact identity.
2. **Native CI evidence** — required workflow checks bound to the PR head, inspected with job/step/log references. No per-issue CI rewrite.
3. **Branch protection / repository rules** — human-owned required review, no direct/force push, no agent merge.
4. **One concise record** — the PR description carries the coverage reconciliation, findings, provenance and the human approval; no second ledger, release record or hash bookkeeping.

**No bespoke validator, schema or state store is added.** The demonstrated need that would justify one is absent after switching to native GitHub evidence; this is the explicit scope reduction recorded in [assessment.md](assessment.md). If a future gap genuinely requires a deterministic check, it should be added as a small native check with a demonstrated need, not a framework.

### Negative case (deliberately unmet criterion / stale evidence)

Designed for the pilot, **not executed here**. The two cases deliberately target **different** gates (review F-04):

- **Case A — deliberately unmet required criterion (pre-PR gate):** leave one required criterion uncovered. Pre-PR independent verification must name it and **`pr_ready` stays closed** — publication is blocked, and `merge_ready` is never reached. A green unrelated check, an agent "done" report or a self-attestation must not open it. If the defect is only discovered after publication, `merge_ready` also stays closed with the item named.
- **Case B — stale CI evidence (post-publication gate):** publish a PR whose CI passed, then move the head (or cite a CI result bound to a previous head). `pr_ready` was legitimately satisfied at publication and is **not** retroactively voided; **`merge_ready` stays closed** with the stale item named until CI on the current head is inspected. The old result must not be silently relabelled.

This is described here so the pilot can assert fail-closed behaviour at the correct gate without inventing an all-green fixture.

## What the evidence does not prove (AC-05)

Stated explicitly, because the first attempt's record was weakened by over-claiming:

- **CI green does not prove OS-level network isolation** or absence of vulnerabilities; it proves the configured checks passed on that head. (The current README makes the same distinction for the application.)
- **An AI review is not a human review**, and an agent-generated PR comment is not a named-human approval.
- **Passing tests do not prove the absence of defects**; they prove the executed checks passed on the tested artifact with the recorded exit status.
- **A reviewed ADR proposal is not an accepted ADR**; only the human-approved merge establishes the baseline.
- **A permission prompt is not an enforced sandbox**; until runtime checks are done, the matrix is instruction-only.
- **A versioned plan is not a completion claim**, and a report's `Completed` status is not independent verification.
- **Provenance is not authenticity**: schema validity and recorded identities do not establish that evidence is genuine or current.

## Open items

- Verify effective permissions on the installed `opencode v2.4.1` (review F-03 / AC-04), including allowed and denied operations separately from voluntary refusals; legacy configuration syntax alone does not establish a defect.
- Enable branch protection on `main` (owner-approved change); until then the no-direct-write / no-agent-merge boundary is instruction-only.
- Activate and verify the seven agents and seven adapted skills in the designated **test repository** before the pilot and before any production migration (review F-05); preserve internal references and the MIT notice (review F-07).
- Verify runtime compatibility of the adapted skills on `v2.4.1` (AC-02).
- The owner has already decided the disposition of PR #32 / #33 / #34 / #36 / #37 (closed 2026-11-29). The outstanding owner decision is on **this proposal**, on #30 / #35, and on any production migration (AC-07).
- Run the practical pilot with a real PR, inspected CI on the exact head and an actual named-human review (AC-06).
