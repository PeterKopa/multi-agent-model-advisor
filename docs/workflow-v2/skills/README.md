# Adapted Superpowers skills — project-local, no plugin

**Evaluator's recommendation (issue #38; AC-07 owner approval outstanding):** adopt selected Superpowers working methods as concise, versioned, project-local skill definitions, and **do not install the Superpowers plugin**. The owner directed that the plugin not be installed, and the consolidated review of PR #39 supported the hybrid **in principle** while requesting changes. **This is not an owner-approved architecture decision (F-06):** the seven-role workflow, gates and permission matrix in the parent documents remain proposals.

Source: [obra/superpowers](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7) `v7.0.2`, immutable commit `22f0b463e7a5e579904dd6211a520321035526f7`, MIT. Inspected 2026-11-29; immutable references verified 2026-11-30. Every upstream file claim is pinned to that commit, not the moving `main` ref — see [superpowers-evaluation.md](../superpowers-evaluation.md#immutable-source-references). See [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md) for the required attribution.

## Why no plugin

Per `.opencode/INSTALL.md` and `docs/README.opencode.md`, installing on OpenCode V2 means adding a git-backed package to a `plugins` key in an `opencode.json`. **OpenCode supports project-local configuration** — `opencode.json(c)` in the project root or `.opencode/opencode.json(c)` (see the [OpenCode config docs, Locations](https://opencode.ai/docs/config/#locations)) — so this does **not** necessarily touch personal configuration. An earlier version of this evaluation wrongly claimed otherwise; it is corrected here (F-11).

```json
{ "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"] }
```

That would still:

- resolve a `git+https` package spec through OpenCode's plugin manager and **execute fetched repository JavaScript** (`index.js`) — a supply-chain trust boundary, wherever the config file lives;
- make an **outbound fetch** at install and optionally load a remote "visual companion" logo unless `SUPERPOWERS_DISABLE_TELEMETRY` is set;
- inject a bootstrap into model context, with host-contract behaviour verified upstream only for OpenCode 2.0.4 / 2.0.7, not the installed `v2.4.1`;
- be subject to package-cache pinning, so the effective version can silently diverge from the pinned tag;
- register *all* upstream skills, including ones we do not want, with a priority scheme we would have to work around.

None of that is needed to obtain the working methods. Copying small, adapted method notes into this repository gives versioned, reviewable, offline guidance with **no runtime plugin dependency, no fetched-JS execution, no outbound fetch, no telemetry and no version drift** — and it requires **no configuration change at all**, project-local or personal. MIT permits this with attribution, which is included. **The corrected basis for the recommendation is the trust / telemetry / version-drift costs plus the four conflicting assumptions — not a claim that a plugin install must edit personal configuration (F-11).**

## What we took and what we changed

Each file below is a **concise adaptation, not a verbatim copy**. The conflicting assumptions identified in [superpowers-evaluation.md](../superpowers-evaluation.md) are removed everywhere:

| Dropped from upstream | Why | v2 rule |
| --- | --- | --- |
| "Always specify the model explicitly when dispatching a subagent" (SDD Model Selection) | Violates F-24 and operator-controlled model assignment | Orchestrator selects role/task only; omit overrides — see [workflow.md](../workflow.md#model-assignment-and-provenance-f-24) |
| Local merge and force-delete options (`finishing-a-development-branch`) | No agent merge; human merges in GitHub | Only "push and create a PR" and "keep as-is" — see [git-handover.md](git-handover.md) |
| "Rulings, not stalls" / no human check-in | Human authority over material scope and architecture | Escalate material decisions and unresolved blockers |
| Reviewer receives `{PLAN_OR_REQUIREMENTS}` (the plan) | AC-05: independent Reviewer checks the original issue | Original issue + accepted ADRs are the authority — see [review.md](review.md) |
| Implementer commits, controller creates worktrees | Git Manager owns Git writes | Implementer writes files only — see [delegation.md](delegation.md) |
| "2–5 minute tasks with complete code" | Rigid quota, a #38 non-goal | Right-Sized Work Items — see [planning.md](planning.md) |
| `diagnosing-superpowers`, `writing-skills`, `using-superpowers`, bootstrap injection, telemetry | Need the plugin or add unneeded complexity | Not taken |

Skills are **guidance, not enforcement**. They do not restate the shared [delegation/report contract](../workflow.md#one-delegationreport-contract) or the [proposed permission matrix](../governance-and-evidence.md#proposed-permission-matrix-ac-04); they reference them. No skill duplicates a procedure already defined in the seven role prompts.

## Files and mapping

| File | Adapted from | Issue #38 area | Used by |
| --- | --- | --- | --- |
| [planning.md](planning.md) | `brainstorming`, `writing-plans` | Planning | Planner, Orchestrator |
| [delegation.md](delegation.md) | `subagent-driven-development`, `dispatching-parallel-agents` | Task delegation | Orchestrator, Explorer |
| [implementation.md](implementation.md) | `test-driven-development` | Implementation | Implementer |
| [review.md](review.md) | `requesting-code-review`, `receiving-code-review` | Review | Reviewer, Orchestrator |
| [debugging.md](debugging.md) | `systematic-debugging` | Debugging | Implementer, Orchestrator |
| [verification.md](verification.md) | `verification-before-completion` | Verification | Tester, Implementer |
| [git-handover.md](git-handover.md) | `using-git-worktrees`, `finishing-a-development-branch` | Git workflows | Git Manager |

`executing-plans` (inline execution) is not taken: the v2 workflow always uses the independent Reviewer/Tester path. The seven files above cover all seven areas named in #38.

## Activation (owner-approved, later)

These files are **proposals**, not active configuration. Activation is a production change and is **not** done here.

### Order: test repository first (F-05)

Activate **and verify** the seven agent prompts and these seven skills in the [designated test repository](https://github.com/PeterKopa/multi-agent-model-advisor-test) **before** the practical pilot and **before** any production migration. Confirm native `skill`/`subagent` discovery, that no `plugins` entry or plugin install is needed, and that the effective permissions hold on `opencode v2.4.1`. Only after that may the same configuration be proposed for production, as its own owner-approved PR (see [decision.md](../decision.md#if-implementation-is-approved-small-independently-reviewable-follow-ups)).

### Reference preservation (F-07)

The skill files use repo-relative links that assume they live in `docs/workflow-v2/skills/`: `../workflow.md#one-delegationreport-contract`, `../governance-and-evidence.md#proposed-permission-matrix-ac-04`, `../agents/*.md`, sibling skills, `../superpowers-evaluation.md`, and — in **every** skill — `[THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)` for the MIT attribution.

If the files are copied to `.opencode/skills/<name>/SKILL.md`, those links break. On activation, either (a) keep `docs/workflow-v2/` as the canonical source and rewrite each link to its new repo-relative target, or (b) copy the referenced documents alongside the skills and re-point every link. **Re-run the internal-link check and confirm the MIT notice is reachable from every activated skill.** Do not leave dangling references and do not silently drop the attribution.

Use distinct names so the skills never shadow upstream or project skills. No `plugins` entry, no plugin cache, no restart for a plugin (none is installed).

## Maintenance

Pinned to the immutable commit `22f0b463e7a5e579904dd6211a520321035526f7` (`v7.0.2`). Upstream changes are **not** pulled automatically — that is the point. Re-evaluate a specific upstream skill only when there is a concrete reason, record the new version/commit, and re-run the four conflict checks above. Adapted content does not inherit upstream fixes automatically; that is the accepted trade-off for reproducibility, privacy and the absence of a runtime dependency.
