# AC-02 — Superpowers evaluation

**Outcome: no adoption decision is assumed.** Superpowers is a strong source of reusable *working methods* (skills), but several of its default assumptions conflict with this project's agreed governance. The recommendation in [decision.md](decision.md) is a lean hybrid, not a wholesale adoption. Nothing was installed: installing the plugin edits personal configuration, which #38 forbids without authorization.

## Pinned version and provenance

| Item | Value | How verified |
| --- | --- | --- |
| Repository | [obra/superpowers](https://github.com/obra/superpowers) | GitHub, 2026-11-29 |
| Pinned release | `v7.0.2` | `gh api repos/obra/superpowers/releases/latest` → `v7.0.2`, published 2026-11-03 |
| Pinned commit | `22f0b463e7a5e579904dd6211a520321035526f7` | `gh api repos/obra/superpowers/commits/main`, "Release v7.0.2" |
| `package.json` | `"version": "7.0.2"` | GitHub contents API |
| License | MIT, Copyright (c) 2025 Jesse Vincent | `LICENSE` fetched verbatim |
| Installed OpenCode | `opencode v2.4.1` | `opencode --version`, 2026-11-29 |

All file-level claims below cite raw files at the `main` ref on 2026-11-29; they describe the `v7.0.2` release unless noted. `main` may advance after this date, which is why a `#v7.0.2` tag pin is recommended if adoption is approved.

## Licensing

MIT permits use, copy, modify, merge and sublicense with attribution; it is compatible with reuse and adaptation of skills. Two upstream notes matter for governance: the project's contributing policy states that agent-written PRs fixing someone else's issues are not generally accepted (relevant only if we ever contribute back), and the skills are designed to work across many harnesses, so a project-specific override must keep a distinct name. No licence conflict is found; no copy of Superpowers content is vendored into this repository.

## Compatibility with the installed OpenCode version

- `.opencode/INSTALL.md` states: "OpenCode V2 requires version 2.0.4 or later" and "On V2, pin `v6.4.1` or later; `v6.3.0` and earlier releases load only on V1." Installed `v2.4.1` satisfies both.
- **Caveat, stated honestly:** the OpenCode docs say the V2 tool mapping was "verified against the OpenCode 2.0.4 and 2.0.7 host contracts" and the V1 mapping against "installed OpenCode 1.18.x". Behaviour on `v2.4.1` specifically is not claimed as verified by upstream. Compatible by version floor, not runtime-proven here.

## Installation and configuration behaviour (documented, not executed)

- V2 uses the `plugins` key (V1 used `plugin`): `{"plugins": ["superpowers@git+https://github.com/obra/superpowers.git"]}` in `opencode.json`. A tag/commit can be pinned: `...#v7.0.2`.
- Installation is git-backed and goes through OpenCode's plugin manager; a restart is required. Some OpenCode/Bun versions cache the resolved git dependency, so a restart may not pick up a new commit; clearing the package cache or reinstalling is documented.
- The plugin executes repository JavaScript (`index.js`) installed into the *personal* config area (`~/.config/opencode`). This is a supply-chain/trust consideration: pin to an immutable tag/commit, and keep it outside the repository.
- The plugin does two things: registers the skills directory so OpenCode discovers all skills, and injects a bootstrap into transient model context with a host-specific tool mapping. Controller sessions get the bootstrap; delegated child sessions keep native skills but do not receive the controller bootstrap.
- **Privacy consideration:** the README documents an optional "visual companion" that loads a logo from the maintainer's website (carrying the Superpowers version) and can be disabled with `SUPERPOWERS_DISABLE_TELEMETRY`. An install also makes an outbound fetch to GitHub. Neither was triggered here; both should be part of any owner approval.
- **Observed vs documented:** only `opencode --version` was run locally. No plugin was installed, no skill loaded, no `opencode api get /api/plugin` performed. Install, bootstrap and discovery behaviour below is upstream documentation, not an observation on this machine.

## Skill discovery and subagent support (documented)

- Skill discovery uses OpenCode's **native `skill` tool** (`use skill tool to list skills`, `use skill tool to load brainstorming`). The plugin registers its skills directory via V2 `ctx.skill.transform()` so no symlinks or `skills.paths` entries are needed.
- **Skill priority on V2:** Project skills (`.opencode/skills/`) > Personal skills > Superpowers skills. A project-specific override must use a distinct name to avoid shadowing.
- Subagent support on V2 maps the generic `Subagent (general-purpose):` action to the **`subagent` tool** with `agent: "general"` (or `"explore"` for codebase exploration); continuation uses `sessionID`. V2 renamed `task`→`subagent`, `apply_patch`→`patch`, `bash`→`shell`, and **dropped the todo tool entirely** — the plan is tracked in a markdown file instead. The available mutation tools depend on the selected model (`patch` for some GPT model IDs, otherwise `write`/`edit`).
- This is native OpenCode subagent support, not a scheduler: it fits the "prefer native capabilities" goal.

## Reusable skills assessed against project requirements

| Superpowers skill | Reuse value for v2 | Conflicts / adaptation needed |
| --- | --- | --- |
| `brainstorming` | Draws out intent and plays back a design for human sign-off before building. | Aligns with human authority over goals. Keep the human sign-off; do not let it replace the issue's approved acceptance criteria. |
| `writing-plans` + `executing-plans` | Right-sized, versioned plan artifact. V2's lack of a todo tool maps naturally to a plan markdown file. | Its "2–5 minute tasks with complete code" granularity is a default, not a #38 quota; relax to Right-Sized Work Items. |
| `subagent-driven-development` (SDD) | Fresh subagent per task with isolated context (no inherited history); no parallel implementation subagents; a ledger as a recovery map; two-stage task review. Strong fit for Context Isolation and Single Writer. | See below — model selection, Git writes, escalation and "rulings" all conflict. |
| `requesting-code-review` / `receiving-code-review` | Independent reviewer subagent with crafted context; severity-ordered findings; constructive feedback. | Reviewer is given `{PLAN_OR_REQUIREMENTS}` (the plan), not the **original issue**. #38 AC-05 requires the independent Reviewer to check the original issue, not just the plan. There is no separate independent Tester and no mandatory named-human review gate. |
| `test-driven-development`, `verification-before-completion`, `systematic-debugging`, `diagnosing-superpowers` | Evidence-over-claims, RED/GREEN/REFACTOR, verify before completion, bounded debugging. Fit the Implementer/Tester responsibilities and #33. | `diagnosing-superpowers` inspects Superpowers session transcripts; useful only if Superpowers is actually adopted. |
| `dispatching-parallel-agents` | Parallel read-only discovery fits the optional Explorer (#36). | Must stay read-only and bounded; no parallel writes. |
| `using-git-worktrees` | Isolated workspaces; "never start implementation on main/master without explicit consent" matches no direct default-branch writes. | Must be reconciled with the narrow Git Manager boundary. |
| `finishing-a-development-branch` | Verifies tests, then presents integration options and waits for the human's choice. Human-in-the-loop at integration. | See below — it offers and performs a **local merge to the base branch**. |
| `writing-skills`, `using-superpowers` | Skill authoring and bootstrap. | Not needed for the minimal workflow; do not add custom skills to meet a quota. |

### Conflicting model assignment (F-24 / #38)

SDD's "Model Selection" section instructs: **"Always specify the model explicitly when dispatching a subagent. An omitted model inherits your session's model — often the most capable and most expensive — which silently defeats this section."** It also directs the controller to pick cheap/standard/most-capable tiers per role.

This directly conflicts with the agreed F-24 correction and #38's "Keep model, provider and variant assignments under operator control", "No unauthorized overrides, silent fallback or configuration edits on model unavailability". In v2 the Orchestrator selects the role/task and **omits** model/provider/variant overrides; distinct models are an operator recommendation, not an agent instruction. **This SDD rule is dropped**, not imported. A superficial adoption would silently override operator configuration — exactly the failure F-24 recorded.

### Conflicting Git and write ownership

SDD has implementer subagents "implement, tests, **commits**, self-reviews" and the controller create worktrees; `finishing-a-development-branch` presents a menu including "**1. Merge back to `<base-branch>` locally**" and executes `git checkout <base> && git pull && git merge <feature>`, plus `git branch -D` on an explicit discard request.

The project's governance is stricter: Git writes are coordinated by the Git Manager, **no agent merges**, no direct writes to the protected default branch, and no independent quality verdict from the Git Manager. The human performs the final merge in GitHub. **Adaptation:** keep only the "push and create a PR" option, move all branch/worktree/commit/push actions under the Git Manager, and remove local-merge and force-delete paths. The skill's own guard ("integration is your human partner's decision… wait") is directionally right but does not go far enough for this repository.

### Conflicting review independence

SDD dispatches its task reviewer from the same controller that planned and executed the work, and `requesting-code-review` hands the reviewer the plan/task brief rather than the original issue. #38 requires one accountable Orchestrator with **independent Reviewer and Tester** responsibilities, and AC-05 requires the Reviewer to check the original issue. **Adaptation:** the v2 Reviewer receives the original issue plus accepted ADRs as its primary authority; the Tester independently checks acceptance criteria, test results and CI. A separate human review is a mandatory gate in the PR, which Superpowers does not model.

### Conflicting escalation and human authority

SDD states: "**Rulings, not stalls.** A running plan does not wait on a human. Conflicts, ambiguities, plan defects … decide them", with only four stops (irreversible/destructive, security-sensitive, side effects outside the worktree such as a merge/push/publish, and a wholly broken plan).

#30/#38 require human authority over **material scope and architecture decisions** and escalation of conflicts and pending ADR decisions. **Adaptation:** keep continuous execution for ordinary implementation, but escalate material scope/architecture changes, unresolved required decisions and exhausted correction budgets to the human. Superpowers' own four stops already include the merge/push boundary; the v2 escalation list is a superset.

## Limitations and risks

- **Not runtime-verified.** Install, skill discovery, bootstrap injection and subagent mapping are upstream-documented for OpenCode 2.0.4/2.0.7, not observed on the installed `v2.4.1`. Effective permissions were not tested.
- **Broad harness abstraction.** Skills speak in actions mapped to host tools; the mapping is a layer of indirection that must be checked against the actual tool set of the selected model (e.g. `patch` availability).
- **Heavyweight SDD by default.** SDD assumes a worktree per plan, a scratch ledger under `.superpowers/sdd/`, per-task implementer commits and a two-stage review per task. That is useful methodology but more orchestration than #38 wants as a default; invoke it selectively.
- **Plugin trust and privacy.** A git-backed JS plugin in personal config, an outbound fetch at install, and optional visual-companion telemetry. Pin the tag, disable telemetry, keep it out of the repository, and require owner approval.
- **Maintenance/version drift.** `main` moves; cache pinning may hide updates. A pinned tag plus a recorded effective version is required.
- **No governance primitives.** Superpowers supplies methods, not branch protection, required CI, PR review provenance, human merge authority or independent evidence binding. Those stay native GitHub responsibilities.

## Verdict

Reuse the **skills as optional working methods** and native OpenCode subagents; **adapt** the conflicts above (drop explicit model selection, narrow Git actions, widen escalation, re-anchor review on the original issue); **do not** adopt Superpowers as the workflow's governance or evidence layer. Whether to install it at all remains an owner decision (see [decision.md](decision.md)).
