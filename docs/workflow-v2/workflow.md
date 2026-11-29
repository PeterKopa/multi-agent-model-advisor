# AC-03 — Minimal workflow and agent design

This is a **proposal** for a cohesive issue-to-PR workflow. It is not active configuration. The seven role prompts live in [agents/](agents/); each is within the flexible 100-line guideline, uses positive/actionable language, and references the shared contract below instead of copying procedures.

## Design principles

- One accountable Orchestrator per issue. Independent Reviewer and Tester responsibilities are preserved; roles are invoked **according to task needs**, not as a mandatory seven-agent sequence. A trivial documentation fix may need only Implementer, Reviewer and Git Manager.
- Required checks are not bypassed by pruning roles: independent plan review before implementation, independent code review against the original issue, independent test/CI verification, and human final review before merge.
- Fresh, task-specific context: each delegation gets the original relevant acceptance criteria, applicable accepted ADRs and proposals, necessary repository context, constraints, expected evidence and a task identity. Conversation histories are not forwarded.
- Skills are guidance, not enforced boundaries. We use the seven **adapted, project-local** skills in [skills/](skills/) — Superpowers methods taken as versioned content, **no plugin installed**. Native OpenCode tools and GitHub are preferred for mechanical operations.
- No rigid numerical quotas (role count, AC count, file/test/rule/ADR counts, readiness-formula size). Justified exceptions are recorded in the PR, not enforced by a counter.

## Seven roles

| Agent | Primary responsibility | Adapted skills ([skills/](skills/), optional) | Native capabilities |
| --- | --- | --- | --- |
| [Orchestrator](agents/orchestrator.md) | Issue-level coordination, delegation, coverage reconciliation, escalation. | [planning](skills/planning.md), [delegation](skills/delegation.md), [review](skills/review.md) | `subagent` (delegate), `read`, GitHub via PR |
| [Explorer](agents/explorer.md) | Read-only research, repository exploration, context discovery. | [delegation](skills/delegation.md) (parallel read-only discovery) | `read`, `grep`, `glob`, `webfetch` |
| [Planner](agents/planner.md) | Right-sized work items, design, implementation planning, delegated ADR proposals. | [planning](skills/planning.md) | `read`, `write` (plan docs only) |
| [Reviewer](agents/reviewer.md) | Independent plan review; independent requirements/code review against the original issue. | [review](skills/review.md) | `read`, `grep`, `glob` |
| [Implementer](agents/implementer.md) | Implement agreed changes, write appropriate tests, address findings. | [implementation](skills/implementation.md), [debugging](skills/debugging.md), [verification](skills/verification.md) | `write`, `edit`, `patch`, `shell` (tests) |
| [Tester](agents/tester.md) | Independently verify acceptance criteria, test results and applicable CI evidence. | [verification](skills/verification.md) | `read`, `shell` (isolated), GitHub Actions logs |
| [Git Manager](agents/git-manager.md) | Coordinate authorized Git writes, branches, worktrees, commits and PR handover. | [git-handover](skills/git-handover.md) | `shell` (`git`), GitHub PR creation |

The "Adapted skills" column maps each role to the seven in-repo skills; the exact upstream sources and the four removed conflicting assumptions are recorded in [skills/README.md](skills/README.md). No role depends on the Superpowers plugin or on any skill being registered by it.

### Model assignment and provenance (F-24)

The Orchestrator selects the **role and task**, never the model, provider or reasoning variant. Delegations omit explicit `model`/`provider`/`variant` overrides and use the operator's effective configuration; an override is allowed only on an explicit operator instruction, scoped to that delegation. Historical model information is provenance, never configuration. Prefer distinct model families for Orchestrator/Planner/Implementer/Reviewer/Tester and inexpensive models for Explorer/Git Manager — as **operator recommendations**, not gates. Record actual model/provider where observable, otherwise `unknown`; do not claim reload/session semantics without verification. No silent fallback, no configuration edit and no automatic restart on model unavailability; report and escalate.

## The workflow

1. **Intake (Orchestrator).** Read the issue and its comments as the authoritative requirements. Reconcile accepted default-branch ADRs; treat open-PR ADRs as proposals. Right-size the work (below). Establish the human review mechanism early: identify who performs the independent human code review and the merge, and record it in the PR plan.
2. **Discovery (optional Explorer).** Delegate bounded, read-only questions only when discovery is worth its cost. Output is evidence with repository-relative file/line references, uncertainties and missing information; it is not a plan, review or test attestation.
3. **Plan (Planner → Reviewer).** Planner produces one versioned, right-sized plan (criterion IDs, task identities, write scopes, expected evidence, ADR proposals). The Reviewer independently reviews that plan **against the original issue and accepted ADRs**, not only the plan's own text. Material plan changes are recorded in the PR and trigger affected independent review (F-06).
4. **Implement (Implementer).** Fresh, task-specific context. Write product code and appropriate tests; run tests locally in isolated scratch. Address findings in bounded rounds. The Implementer does not commit, push, merge or open PRs.
5. **Independent verification (Reviewer + Tester).** Reviewer independently reviews the code against the original issue and all acceptance criteria; Tester independently verifies test results and inspects applicable CI evidence bound to the current PR base/head. Both are read-only with respect to product source.
6. **PR preparation — `pr_ready`** (Orchestrator → Git Manager). With a reviewed plan, complete implementation, passing local tests and an independent AI review with no blocking findings, the Orchestrator reconciles coverage and requests the human handover approval. Git Manager then creates the branch, commits the reviewed changes and publishes the PR. `pr_ready` does **not** require PR CI or human PR review, so there is no circular dependency (F-01).
7. **Merge readiness — `merge_ready`** (Orchestrator, human). On the published PR head, all required criteria have current, artifact-bound evidence; required CI is inspected; the independent human code review is recorded in the PR; no blocking findings or unresolved required decisions remain. A human merges — no agent does. Details in [governance-and-evidence.md](governance-and-evidence.md).

### Right-Sized Work Items

Before detailed planning, the Orchestrator and Planner weigh cohesion, dependencies, complexity, architectural impact, side effects, testability, agent context, coordination overhead and AI/human review effort. Keep closely related work together when splitting would fragment verification; recommend a split when it yields meaningful, independently verifiable outcomes. Present material scope changes and trade-offs for human approval. No rigid size thresholds and no fixed number of work packages.

## One delegation/report contract

A single, concise format. It is deliberately one format, reused by every role; procedures are not copied into the seven prompts.

**Delegation packet (Orchestrator → role).**

```
task_id:        <stable unique id>
issue:          <owner/repo#number and relevant criterion IDs>
role / expected: <role>, <one-line outcome>
authority:      <original issue excerpt>, <accepted ADRs>, <relevant proposals>
context:        <minimal repository context; file/line references>
scope:          <canonical repo-relative write scope; "read-only" if none>
constraints:    <dependencies, privacy/permission limits, assumptions>
evidence:       <what must be returned and to which artifact/base/head it binds>
```

**Report (role → Orchestrator).**

```
task_id / issue:  <same identity as the delegation>
status:           Completed | Partial | Blocked | Needs Decision
completed:        <what was done, with artifact references>
criteria:          <criterion IDs covered, with evidence per ID>
evidence:         <executed checks: command/check identity, outcome, exit status,
                   artifact/base/head binding; or static references for docs>
missing:          <skipped / deferred / unverified / not-applicable, with reasons>
findings:         <stable id, severity, affected scope, blocking?, evidence>
provenance:       <actual model/provider where observable; else unknown>
assumptions:      <explicitly stated; request missing context rather than invent it>
next:             <recommended next actions; escalation reason if Blocked>
feedback:         <constructive note on the delegation, plan or collaboration>
```

Unknowns are stated as unknowns. Self-reported success is not evidence: executed checks carry an outcome and a reference (F-18). Findings use stable identities and stay open until independently verified or validly accepted (F-20). Constructive feedback is part of every report, not a separate process.

## Write ownership and correction

- Only one writer owns a given path at a time. The Orchestrator records owner, task, scope and dependencies before delegating mutating work; overlapping writes are serialized; disjoint read-only analysis may run in parallel. This is instruction-level coordination, **not** filesystem sandboxing — the distinction is stated explicitly, as required by #30.
- Product-code writes belong to the Implementer; plan/ADR documents to the Planner; Git operations to the Git Manager; the Orchestrator owns the coverage record in the PR; Reviewer and Tester are read-only with respect to product source. Ownership handover is recorded in the packet, not inferred from a session summary.
- **Bounded correction (F-13).** Maximum five resolution attempts per distinct finding or blocker, configurable downward; the first attempt counts; counts survive agent/session/model changes. Stop earlier on no progress or materially equivalent outcomes; escalate with evidence, attempted approaches and options. Exhaustion is never a pass and never converts a failed requirement into a covered one.
- On restart or model change, inspect actual Git state and existing evidence, not a summary; reconcile competing entries and active writers before resuming.

## Git Manager versus permission-controlled deterministic tools

The Git Manager is kept initially as a **narrow permission boundary**: it is the only role with authorized Git/GitHub writes, and it has no independent quality verdict and no final merge. This is a responsibility boundary expressed in the prompt and (proposed) permission matrix, not yet a demonstrated technical sandbox.

Assessment against deterministic, permission-controlled tools: OpenCode's native agent `permission` configuration (allow/deny per tool), the `subagent` tool and GitHub branch protection (currently **not configured** on `main`, observed 2026-11-29) could mechanically enforce much of the boundary — no direct pushes to the default branch, no agent merges, scoped shell commands. If those are verified to be effective on the installed `v2.4.1` (a pilot / #35 task), the Git Manager's responsibilities could be reduced to a thin, permission-controlled operator step, or its distinct role could eventually be dropped in favour of deterministic tools. **This is a proposal, not a claim of enforcement.** Effective runtime permissions were not tested here, so the role is retained now and any reduction requires owner approval and independent verification.

## Justified exceptions

- The seven-role target is retained unchanged (AC-03); no exception taken.
- No dedicated line-count validator is added. Prompt length is checked by reading the seven files, not by a gate.
- No separate scheduler, service, ledger, schema or state store. The GitHub PR is the shared record.
- The Explorer is optional and may be skipped for trivial tasks; this is a design choice, not a quota.

## What this design does not prove

It is a written proposal. It does not demonstrate effective permissions, an independently reviewed plan, passing CI, a published PR, a human review or a working multi-agent run. Those are the subject of [pilot.md](pilot.md); until then, no readiness is claimed.
