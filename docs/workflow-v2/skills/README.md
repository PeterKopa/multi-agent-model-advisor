# Adapted Superpowers skills — project-local, no plugin

**Evaluator's recommendation (issue #38; AC-07 owner approval outstanding):** adopt selected Superpowers working methods as concise, versioned, project-local skill definitions, and **do not install the Superpowers plugin**. The owner directed that the plugin not be installed, and the consolidated review of PR #39 supported the hybrid **in principle** while requesting changes. **This is not an owner-approved architecture decision (review F-06):** the seven-role workflow, gates and permission matrix in the parent documents remain proposals.

Source: [obra/superpowers](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7) `v7.0.2`, immutable commit `22f0b463e7a5e579904dd6211a520321035526f7`, MIT. Inspected 2026-11-29; immutable references verified 2026-11-30. Every upstream file claim is pinned to that commit, not the moving `main` ref — see [superpowers-evaluation.md](../superpowers-evaluation.md#immutable-source-references). See [THIRD-PARTY-NOTICE.md](../../../.opencode/skills/THIRD-PARTY-NOTICE.md) for the required attribution.

## Why no plugin

Per `.opencode/INSTALL.md` and `docs/README.opencode.md`, installing on OpenCode V2 means adding a git-backed package to a `plugins` key in an `opencode.json`. **OpenCode supports project-local configuration** — `opencode.json(c)` in the project root or `.opencode/opencode.json(c)` (see the [OpenCode config docs, Locations](https://opencode.ai/docs/config/#locations)) — so this does **not** necessarily touch personal configuration. An earlier version of this evaluation wrongly claimed otherwise; it is corrected here (review F-11).

```json
{ "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"] }
```

That would still:

- resolve a `git+https` package spec through OpenCode's plugin manager and **execute fetched repository JavaScript** (`index.js`) — a supply-chain trust boundary, wherever the config file lives;
- make an **outbound fetch** at install and optionally load a remote "visual companion" logo unless `SUPERPOWERS_DISABLE_TELEMETRY` is set;
- inject a bootstrap into model context, with host-contract behaviour verified upstream only for OpenCode 2.0.4 / 2.0.7, not the installed `v2.4.1`;
- be subject to package-cache pinning, so the effective version can silently diverge from the pinned tag;
- register *all* upstream skills, including ones we do not want, with a priority scheme we would have to work around.

None of that is needed to obtain the working methods. Adapting small method notes into **native V2 project-local definitions** in `.opencode/` gives versioned, reviewable, offline guidance with **no runtime plugin dependency, no fetched-JS execution, no outbound fetch, no telemetry, no version drift and no V1 fallback** — and it requires **no plugin and no personal/global configuration edit**. MIT permits this with attribution, which is included. **The corrected basis for the recommendation is the trust / telemetry / version-drift costs plus the four conflicting assumptions — not a claim that a plugin install must edit personal configuration (review F-11).**

## What we took and what we changed

Each file below is a **concise adaptation, not a verbatim copy**. The conflicting assumptions identified in [superpowers-evaluation.md](../superpowers-evaluation.md) are removed everywhere:

| Dropped from upstream | Why | v2 rule |
| --- | --- | --- |
| "Always specify the model explicitly when dispatching a subagent" (SDD Model Selection) | Violates F-24 and operator-controlled model assignment | Orchestrator selects role/task only; omit overrides — see [workflow.md](../workflow.md#model-assignment-and-provenance-f-24) |
| Local merge and force-delete options (`finishing-a-development-branch`) | No agent merge; human merges in GitHub | Only "push and create a PR" and "keep as-is" — see [git-handover.md](../../../.opencode/skills/workflow-git-handover.md) |
| "Rulings, not stalls" / no human check-in | Human authority over material scope and architecture | Escalate material decisions and unresolved blockers |
| Reviewer receives `{PLAN_OR_REQUIREMENTS}` (the plan) | AC-05: independent Reviewer checks the original issue | Original issue + accepted ADRs are the authority — see [review.md](../../../.opencode/skills/workflow-review.md) |
| Implementer commits, controller creates worktrees | Git Manager owns Git writes | Implementer writes files only — see [delegation.md](../../../.opencode/skills/workflow-delegation.md) |
| "2–5 minute tasks with complete code" | Rigid quota, a #38 non-goal | Right-Sized Work Items — see [planning.md](../../../.opencode/skills/workflow-planning.md) |
| `diagnosing-superpowers`, `writing-skills`, `using-superpowers`, bootstrap injection, telemetry | Need the plugin or add unneeded complexity | Not taken |

Skills are **guidance, not enforcement**. They do not restate the shared [delegation/report contract](../workflow.md#one-delegationreport-contract) or the [proposed permission matrix](../governance-and-evidence.md#proposed-permission-matrix-ac-04); they reference them. No skill duplicates a procedure already defined in the seven role prompts.

## Files and mapping

| File | Adapted from | Issue #38 area | Used by |
| --- | --- | --- | --- |
| [planning.md](../../../.opencode/skills/workflow-planning.md) | `brainstorming`, `writing-plans` | Planning | Planner, Orchestrator |
| [delegation.md](../../../.opencode/skills/workflow-delegation.md) | `subagent-driven-development`, `dispatching-parallel-agents` | Task delegation | Orchestrator, Explorer |
| [implementation.md](../../../.opencode/skills/workflow-implementation.md) | `test-driven-development` | Implementation | Implementer |
| [review.md](../../../.opencode/skills/workflow-review.md) | `requesting-code-review`, `receiving-code-review` | Review | Reviewer, Orchestrator |
| [debugging.md](../../../.opencode/skills/workflow-debugging.md) | `systematic-debugging` | Debugging | Implementer, Orchestrator |
| [verification.md](../../../.opencode/skills/workflow-verification.md) | `verification-before-completion` | Verification | Tester, Implementer |
| [git-handover.md](../../../.opencode/skills/workflow-git-handover.md) | `using-git-worktrees`, `finishing-a-development-branch` | Git workflows | Git Manager |

`executing-plans` (inline execution) is not taken: the v2 workflow always uses the independent Reviewer/Tester path. The seven files above cover all seven areas named in #38.

## Activation (owner-approved, later)

The seven skills have been **moved** (not copied) into `.opencode/skills/` as **proposed native V2 project-local configuration** on this unmerged branch (V2 only — no V1 fallback); their static discovery on `v2.4.1` was observed and all internal links plus the MIT notice were preserved (0 broken links). This is **not** activation on `main`, not a production change, **not owner-approved (AC-07)** and **not an executed run**: no skill was loaded in a run and no permission was technically enforced. Activation and verification in the **designated test repository** (review F-05) and any production migration remain separate, owner-approved follow-ups.

### Order: test repository first (review F-05)

Activate **and verify** the seven agent prompts and these seven skills in the [designated test repository](https://github.com/PeterKopa/multi-agent-model-advisor-test) **before** the practical pilot and **before** any production migration. Confirm native `skill`/`subagent` discovery, that no `plugins` entry or plugin install is needed, and that the effective permissions hold on `opencode v2.4.1`. Only after that may the same configuration be proposed for production, as its own owner-approved PR (see [decision.md](../decision.md#if-implementation-is-approved-small-independently-reviewable-follow-ups)).

### Reference preservation (review F-07)

The skills now live in `.opencode/skills/` with distinct `workflow-*` filenames. When they were **moved** here from `docs/workflow-v2/skills/`, every repo-relative link was re-pointed to its new target — parent documents under `docs/workflow-v2/`, sibling skills and the seven agent prompts under `.opencode/agents/` — and in **every** skill a same-directory `THIRD-PARTY-NOTICE.md` link keeps the MIT attribution reachable. The internal-link check was re-run after the move (**0 broken links**), with the notice reachable from all seven skills (review F-07 satisfied for this relocation).

The files were **moved, not copied**, so there is **no canonical `docs/workflow-v2/` twin** and no V1 `<name>/SKILL.md` directory form — `.opencode/skills/workflow-*.md` is the one V2 source. The reference preservation above is therefore already done for this relocation; no dangling references remain and the attribution is intact. **When activating in the designated test repository (review F-05), re-run the internal-link check and confirm the MIT notice is still reachable from every skill** — do not leave dangling references and do not silently drop the attribution.

Distinct `workflow-*` names are already applied so the skills never shadow upstream or project skills (and the seven `workflow-*` agent IDs never override the operator's globally configured role agents). No `plugins` entry, no plugin cache, no restart for a plugin (none is installed) and no V1 fallback.

## Maintenance

Pinned to the immutable commit `22f0b463e7a5e579904dd6211a520321035526f7` (`v7.0.2`). Upstream changes are **not** pulled automatically — that is the point. Re-evaluate a specific upstream skill only when there is a concrete reason, record the new version/commit, and re-run the four conflict checks above. Adapted content does not inherit upstream fixes automatically; that is the accepted trade-off for reproducibility, privacy and the absence of a runtime dependency.
