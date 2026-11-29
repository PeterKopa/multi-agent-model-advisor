# AC-04 / AC-05 — Governance, permissions, privacy, evidence and gates

Everything in this file is a **proposal**, except the observed facts about the installed OpenCode version, PR #32 and the repository's branch-protection state. Effective permissions were not tested on this machine; instruction-only limits are labelled as such.

## Human authority (AC-04)

- The human defines and approves **goals**, **material scope and architecture decisions**, performs the **independent final code review**, and alone performs the **merge**. AI agents own planning, implementation, automated verification, independent technical review and PR preparation.
- **ADR baseline.** Accepted ADRs merged into the default branch are the authoritative architecture baseline. New or changed ADRs in an open PR are **proposals** regardless of declared status; they take effect only after human approval and merge (F-02). A correctly reviewed proposal is **not** itself a merge blocker; unresolved required decisions, conflicts, invalid ADR changes and missing mandatory review/evidence are.
- Final approval is recorded **in the PR**, outside the reviewed commit, so that recording it does not change the reviewed SHA (F-16). No agent merges; no self-referential approval commit.
- **Agent-generated comments are not human review.** An actual human review is a GitHub review by the human owner, distinguished from agent-authored status comments and AI review reports (a distinction the PR #32 record itself makes repeatedly).

## Proposed permission matrix (AC-04)

Proposed effective tool permissions per role, across the applicable write/patch, shell and GitHub/MCP paths. These are **instruction-level proposals**, not verified enforcement; the verification plan is in [pilot.md](pilot.md).

| Role | File write / patch | Shell | GitHub / MCP writes | Subagents | Default-branch writes |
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
- **No Superpowers plugin is installed.** The adopted methods are versioned, MIT-attributed files in [skills/](skills/), so there is no personal-config change, no outbound fetch, no telemetry and no git-backed plugin execution to approve. Installing the plugin is a rejected design option, not a pending one (see [superpowers-evaluation.md](superpowers-evaluation.md)).

## Two gates, no circular dependency (AC-05)

`pr_ready` and `merge_ready` are **distinct PR-scoped stages**. Software release readiness is out of scope (F-01).

### `pr_ready` — PR preparation (a PR may be published)

- A versioned plan exists and was independently reviewed against the original issue; material changes were recorded and affected review repeated.
- Implementation is complete; appropriate tests pass locally; the independent AI code review against the original issue has no blocking findings; coverage of approved criteria is reconciled once in the PR description.
- Write ownership was honored; no unresolved required decision remains **that is not owned by the PR process itself**.
- Human handover approval is recorded (the human authorizes publishing the reviewed change).
- **Does not require** PR CI results or the human PR code review — this is what removes the circular dependency. After approval, the Git Manager publishes the PR.

### `merge_ready` — merge readiness (a PR may be merged by a human)

- All **required** acceptance criteria have **current** evidence bound to the exact PR base/head; base/head come from trusted GitHub PR context, not contributor-supplied values (F-04/F-14).
- Required CI checks on that head are **inspected** — distinguish `passed`, `failed`, `skipped`, `unavailable`, `blocked` and `contributor-reported`; a green unrelated check does not satisfy a missing required one (F-18).
- The independent AI review (original issue, not just the plan) and the independent Tester evidence are current for this head; the **named-human code review** is recorded in the PR.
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

Designed for the pilot, **not executed here**: publish a PR where one required criterion is deliberately left unmet, or where a passing CI result is bound to a **previous** head while the current head has moved. Expected gate behaviour: `pr_ready` may hold for publication, but `merge_ready` stays closed with the specific missing/stale item named; a green unrelated check, an agent "done" report or a re-labelled old result must not open it. The case is described here so the pilot can assert the fail-closed behaviour without inventing an all-green fixture.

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

- Verify effective permissions on the installed `opencode v2.4.1` (pilot / #35), including allowed and denied operations separately from voluntary refusals.
- Enable branch protection on `main` (owner-approved change); until then the no-direct-write / no-agent-merge boundary is instruction-only.
- The owner has already decided the disposition of PR #32 / #33 / #34 / #36 / #37 (closed 2026-11-29). The outstanding owner decision is on **this proposal**, on #30 / #35, and on any production migration (AC-07).
- Run the practical pilot with a real PR, inspected CI and an actual human review (AC-06).
