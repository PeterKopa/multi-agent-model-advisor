# Adapted Superpowers skills — project-local, no plugin

**Decision (issue #38): we adopt selected Superpowers working methods as concise, versioned, project-local skill definitions. We do not install the Superpowers plugin.** This is not a temporary omission or a pending owner decision; it is the chosen design.

Source: [obra/superpowers](https://github.com/obra/superpowers) `v7.0.2`, commit `22f0b463e7a5e579904dd6211a520321035526f7`, MIT. Inspected 2026-11-29. See [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md) for the required attribution.

## Why no plugin

Per `.opencode/INSTALL.md` and `docs/README.opencode.md`, installing on OpenCode V2 means adding a git-backed package to `opencode.json`:

```json
{ "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"] }
```

That would:

- write to **personal configuration** (`~/.config/opencode`), outside the repository — exactly what #38's "Respect configuration and privacy" rule prohibits without authorization;
- execute repository JavaScript (`index.js`) fetched from a git ref — a supply-chain trust boundary;
- make an **outbound fetch** at install and optionally load a remote "visual companion" logo unless `SUPERPOWERS_DISABLE_TELEMETRY` is set;
- inject a bootstrap into model context, with host-contract behaviour verified upstream only for OpenCode 2.0.4 / 2.0.7, not the installed `v2.4.1`;
- be subject to package-cache pinning, so the effective version can silently diverge from the pinned tag;
- register *all* upstream skills, including ones we do not want, with a priority scheme we would have to work around.

None of that is needed to obtain the working methods. Copying small, adapted method notes into this repository gives versioned, reviewable, offline guidance with **no personal-config change, no runtime dependency, no telemetry and no supply-chain execution**. MIT permits this with attribution, which is included.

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

These files are **proposals**, not active configuration. If the owner approves, copy each to `.opencode/skills/<name>/SKILL.md` (or reference it from the seven role prompts). OpenCode V2 discovers project skills with the native `skill` tool; use distinct names so they never shadow anything. No `plugins` entry, no `skills.paths` edit, no restart, no plugin cache. Activation is a production change and is **not** done here.

## Maintenance

Pinned to `v7.0.2`. Upstream changes are **not** pulled automatically — that is the point. Re-evaluate a specific upstream skill only when there is a concrete reason, record the new version/commit, and re-run the conflict checks above. Adapted content does not inherit upstream fixes automatically; that is the accepted trade-off for reproducibility, privacy and the absence of a runtime dependency.
