# AC-02 — Superpowers evaluation

**Evaluator's recommendation: adopt selected working methods as adapted, versioned, project-local skills; do not install the Superpowers plugin.** This is a **recommendation, not an owner-approved architecture decision (review F-06/AC-07)**: the owner directed that the plugin not be installed, and the consolidated review of PR #39 supported the hybrid in principle while requesting changes. [skills/](../../.opencode/skills/) contains the seven concise **native V2** adaptations (MIT attribution in [THIRD-PARTY-NOTICE.md](../../.opencode/skills/THIRD-PARTY-NOTICE.md)); [skills/README.md](skills/README.md) records why the plugin is not used. No plugin was installed and no personal/global configuration was changed; **the deliverable itself is proposed native V2 project-local configuration** in `.opencode/` on this unmerged branch. **V2 is the only supported target — a V1 fallback would be a missed goal** (see [README.md](README.md#version-target-v2-only-owner-direction)); no V1 compatibility or auto-translation is relied upon.

## Pinned version and provenance

| Item | Value | How verified |
| --- | --- | --- |
| Repository | [obra/superpowers](https://github.com/obra/superpowers) | GitHub, 2026-11-29 |
| Pinned release | `v7.0.2` | `gh api repos/obra/superpowers/releases/latest` → `v7.0.2`, published 2026-11-03 |
| Pinned commit | `22f0b463e7a5e579904dd6211a520321035526f7` | resolved via `gh api .../releases/latest` → tag `v7.0.2` → commit `22f0b463…` ("Release v7.0.2"); every file-level citation pins that immutable commit, not `main` |
| `package.json` | `"version": "7.0.2"` | GitHub contents API |
| License | MIT, Copyright (c) 2025 Jesse Vincent | `LICENSE` fetched verbatim |
| Installed OpenCode | `opencode v2.4.1` | `opencode --version`, 2026-11-29 |

All file-level claims below cite raw files at the **immutable commit** `22f0b463e7a5e579904dd6211a520321035526f7` (`v7.0.2`), not the moving `main` ref — see [Immutable source references](#immutable-source-references). The pin records **what was adapted**, not a runtime dependency: no plugin, package spec or cache references this version at runtime.

## Immutable source references

Every upstream claim in this evaluation is anchored to commit `22f0b463e7a5e579904dd6211a520321035526f7` (release `v7.0.2`), not to the moving `main` ref. Verified to resolve on 2026-11-30. Repository tree: `https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7`.

Raw file prefix for the paths below: `https://raw.githubusercontent.com/obra/superpowers/22f0b463e7a5e579904dd6211a520321035526f7/`

| Path (appended to the prefix) | Used for |
| --- | --- |
| `.opencode/INSTALL.md` | V2 `plugins` syntax, V1→V2 mapping, pinning, cache behaviour |
| `docs/README.opencode.md` | skill priority, bootstrap, V2 host contracts |
| `LICENSE` | MIT notice reproduced in [THIRD-PARTY-NOTICE.md](../../.opencode/skills/THIRD-PARTY-NOTICE.md) |
| `package.json` | `"version": "7.0.2"` |
| `skills/brainstorming/SKILL.md`, `skills/writing-plans/SKILL.md` | [planning.md](../../.opencode/skills/workflow-planning.md) |
| `skills/subagent-driven-development/SKILL.md` | [delegation.md](../../.opencode/skills/workflow-delegation.md), model-selection conflict |
| `skills/dispatching-parallel-agents/SKILL.md` | [delegation.md](../../.opencode/skills/workflow-delegation.md) |
| `skills/test-driven-development/SKILL.md` | [implementation.md](../../.opencode/skills/workflow-implementation.md) |
| `skills/requesting-code-review/SKILL.md`, `skills/receiving-code-review/SKILL.md` | [review.md](../../.opencode/skills/workflow-review.md) |
| `skills/systematic-debugging/SKILL.md` | [debugging.md](../../.opencode/skills/workflow-debugging.md) |
| `skills/verification-before-completion/SKILL.md` | [verification.md](../../.opencode/skills/workflow-verification.md) |
| `skills/using-git-worktrees/SKILL.md`, `skills/finishing-a-development-branch/SKILL.md` | [git-handover.md](../../.opencode/skills/workflow-git-handover.md) |

The independent OpenCode reference for project-local configuration (review F-11) is `https://opencode.ai/docs/config/#locations` — official docs, not the Superpowers repository.

## Licensing

MIT permits use, copy, modify, merge and sublicense with attribution; it is compatible with adapting skill content into this repository. The required copyright and permission notices are included verbatim in [THIRD-PARTY-NOTICE.md](../../.opencode/skills/THIRD-PARTY-NOTICE.md). The upstream contributing policy (agent-written PRs fixing others' issues are not generally accepted) is irrelevant here: we are not contributing back. No plugin, JavaScript, binary or config file is vendored — only concise, rewritten method notes.

## Compatibility with the installed OpenCode version

- `.opencode/INSTALL.md` states: "OpenCode V2 requires version 2.0.4 or later" and "On V2, pin `v6.4.1` or later; `v6.3.0` and earlier releases load only on V1." Installed `v2.4.1` satisfies both.
- **Caveat, stated honestly:** the OpenCode docs say the V2 tool mapping was "verified against the OpenCode 2.0.4 and 2.0.7 host contracts" and the V1 mapping against "installed OpenCode 1.18.x". Behaviour on `v2.4.1` specifically is not claimed as verified by upstream.
- Because the plugin is **not** installed, this is not a runtime compatibility dependency. The adapted skills are plain markdown with no host hook, no bootstrap and no tool-mapping layer. Native **V2** OpenCode capabilities (`read`, `grep`, `glob`, `edit`, `shell`, `webfetch`, `websearch`, `skill`, `subagent`) are documented by the installed version itself; the adapted skills speak in those V2 terms. V2 consolidated `write`/`patch` into `edit` and renamed `bash`→`shell`, `task`→`subagent` — no V1 tool names or V1 fallback are used.

## Installation and configuration behaviour (not recommended, not executed)

This section records **why installation is not recommended**, from upstream and official documentation. It is not a setup guide.

- V2 would require the `plugins` key (V1 used `plugin`): `{"plugins": ["superpowers@git+https://github.com/obra/superpowers.git"]}` in an `opencode.json`, plus a restart. A tag/commit could be pinned: `...#v7.0.2`. **OpenCode supports project-local configuration** — `opencode.json(c)` in the project root or `.opencode/opencode.json(c)` ([config docs, Locations](https://opencode.ai/docs/config/#locations)) — so the `plugins` entry need **not** be written to personal configuration (`~/.config/opencode`). The V1→V2 migration instructions mention removing old symlinks under `~/.config/opencode`, but that describes the **legacy symlink-based install**, not a V2 plugin install. **An earlier version of this evaluation overstated this as an unavoidable personal-config change; that claim is corrected (review F-11).**
- The plugin installs through OpenCode's plugin manager from a `git+https` package spec and **executes fetched repository JavaScript (`index.js`)** — a supply-chain trust boundary that exists regardless of where the config file lives. The resolved package is cached outside the repository (INSTALL.md, "Updating"); that is a package cache, not a personal-configuration edit.
- The plugin registers *all* upstream skills and injects a bootstrap into transient model context with a host-specific tool mapping; controller sessions get the bootstrap, delegated child sessions do not. V2 skill priority is Project > Personal > Superpowers, which we would have to work around with distinct names.
- README documents an optional "visual companion" that loads a logo from the maintainer's website (carrying the Superpowers version) unless `SUPERPOWERS_DISABLE_TELEMETRY` is set; an install also makes an outbound fetch to GitHub. Neither was triggered here.
- Some OpenCode/Bun versions cache the resolved git dependency, so a restart may not pick up the pinned commit — the effective version can silently drift.

**Recommendation, not an owner-approved decision (review F-06):** the remaining costs (fetched-JS execution, outbound fetch / optional telemetry, bootstrap injection, cache-driven version drift, registration of all upstream skills) plus the four conflicting assumptions below are enough to **not recommend** the plugin. Adapting small method notes into **native V2 project-local definitions** under `.opencode/` needs **no plugin and no personal/global configuration edit** — project-local or otherwise — and no V1 fallback. The evaluation does **not** claim that installing Superpowers must modify personal configuration (review F-11).

**Observed vs documented:** only `opencode --version` was run locally; the official OpenCode config docs were read to verify project-local configuration (review F-11); the immutable upstream files above were fetched. No plugin was installed, no plugin skill run and no `opencode api get /api/plugin` performed. Everything in this section is upstream/official documentation about a path we deliberately did not take. (Separately, the proposed native V2 definitions in `.opencode/` were statically discovered on this branch — a configuration observation, not a plugin run.)

## Skill discovery and subagent support

- **With the plugin (not used):** skills are discovered through OpenCode's native `skill` tool, registered via V2 `ctx.skill.transform()`. Subagents map to the `subagent` tool with `agent: "general"` / `"explore"`; V2 renamed `task`→`subagent` and `bash`→`shell`, consolidated `write`/`patch`/`apply_patch` into `edit`, and dropped the todo tool entirely, so a plan is tracked in a markdown file. (The plugin's own INSTALL.md uses older V1-era tool names; the deliverable targets native V2 only.)
- **In v2 (proposed, observed discovery):** the seven native V2 project-local skill files now live in `.opencode/skills/` with distinct `workflow-*` IDs and are **statically discovered/advertised** by the harness on `v2.4.1` on this branch. That is a configuration observation, not an executed run. **Activation and verification must happen in the designated test repository before the practical pilot and before any production migration (review F-05)** — see [skills/README.md](skills/README.md#activation-owner-approved-later). Subagent delegation uses the native `subagent` tool with the seven operator-configured project agents, not `general`/`explore`. The V2 "no todo tool" fact is why the versioned plan is a markdown document in the PR.
- Subagent support is native OpenCode capability, not a scheduler — it fits "prefer native capabilities".

## Reusable skills assessed against project requirements

| Superpowers skill | Reuse value | Disposition in v2 |
| --- | --- | --- |
| `brainstorming` | Human sign-off on intent before building | Adapted → [planning.md](../../.opencode/skills/workflow-planning.md) |
| `writing-plans` (+ `executing-plans` idea) | Versioned plan as a markdown file | Adapted → [planning.md](../../.opencode/skills/workflow-planning.md); inline execution path not taken |
| `subagent-driven-development` (SDD) | Fresh subagent per task, isolated context, single-writer, bounded fix loop | Adapted → [delegation.md](../../.opencode/skills/workflow-delegation.md) |
| `dispatching-parallel-agents` | Parallel read-only discovery | Adapted → [delegation.md](../../.opencode/skills/workflow-delegation.md) (Explorer) |
| `test-driven-development` | RED/GREEN/REFACTOR, YAGNI/DRY | Adapted → [implementation.md](../../.opencode/skills/workflow-implementation.md) |
| `requesting-code-review` / `receiving-code-review` | Independent reviewer, severity findings, constructive feedback | Adapted → [review.md](../../.opencode/skills/workflow-review.md) |
| `systematic-debugging` | Root cause, evidence over guesses | Adapted → [debugging.md](../../.opencode/skills/workflow-debugging.md) |
| `verification-before-completion` | Verify before claiming done | Adapted → [verification.md](../../.opencode/skills/workflow-verification.md) |
| `using-git-worktrees` + `finishing-a-development-branch` | Isolated workspace, human integration decision | Adapted → [git-handover.md](../../.opencode/skills/workflow-git-handover.md), PR path only |
| `diagnosing-superpowers`, `writing-skills`, `using-superpowers`, bootstrap injection, telemetry | Need the plugin or add unneeded complexity | **Not taken** |

### Conflicting model assignment (F-24 / #38)

SDD's "Model Selection" section instructs: **"Always specify the model explicitly when dispatching a subagent. An omitted model inherits your session's model — often the most capable and most expensive — which silently defeats this section."** It also directs the controller to pick cheap/standard/most-capable tiers per role.

This directly conflicts with the agreed F-24 correction and #38's "Keep model, provider and variant assignments under operator control", "No unauthorized overrides, silent fallback or configuration edits on model unavailability". In v2 the Orchestrator selects the role/task and **omits** model/provider/variant overrides; distinct models are an operator recommendation, not an agent instruction. **This rule is dropped**, not imported. A superficial adoption would silently override operator configuration — exactly the failure F-24 recorded.

### Conflicting Git and write ownership

SDD has implementer subagents "implement, tests, **commits**, self-reviews" and the controller create worktrees; `finishing-a-development-branch` presents "**1. Merge back to `<base-branch>` locally**" and executes `git checkout <base> && git pull && git merge <feature>`, plus `git branch -D` on a discard request.

The project's governance is stricter: Git writes are coordinated by the Git Manager, **no agent merges**, no direct writes to the protected default branch. The human performs the final merge in GitHub. **Adaptation:** keep only the "push and create a PR" option, move all branch/worktree/commit/push actions under the Git Manager, and remove local-merge and force-delete paths. The upstream guard ("integration is your human partner's decision… wait") is kept and strengthened.

### Conflicting review independence

SDD dispatches its task reviewer from the same controller that planned and executed the work, and `requesting-code-review` hands the reviewer the plan/task brief rather than the original issue. #38 requires one accountable Orchestrator with **independent Reviewer and Tester** responsibilities, and AC-05 requires the Reviewer to check the original issue. **Adaptation:** [review.md](../../.opencode/skills/workflow-review.md) makes the original issue and accepted ADRs the reviewer's authority; the Tester independently checks acceptance criteria, test results and CI. A separate human review is a mandatory PR gate, which Superpowers does not model.

### Conflicting escalation and human authority

SDD states: "**Rulings, not stalls.** A running plan does not wait on a human. Conflicts, ambiguities, plan defects … decide them", with only four stops. #30/#38 require human authority over **material scope and architecture decisions** and escalation of conflicts and pending ADR decisions. **Adaptation:** keep continuous execution for ordinary implementation, but escalate material scope/architecture changes, unresolved required decisions and exhausted correction budgets to the human.

## Limitations and risks of the chosen path

- **Adapted content drifts from upstream.** It does not inherit upstream bug fixes or improvements automatically. Mitigation: pinned provenance (`v7.0.2`, commit above), deliberate re-evaluation only when there is a concrete reason, and a re-run of the four conflict checks before taking any newer version. This is an accepted, explicit trade-off for reproducibility and privacy.
- **Not runtime-verified.** No plugin was installed and no permission was technically tested. The adapted skills are **native V2 project-local definitions** whose static discovery on `v2.4.1` was **observed** on this branch, but no skill was loaded in an executed run; effective behaviour remains unverified until **activation and verification in the test repository (review F-05)** and the [pilot](pilot.md); runtime compatibility on `v2.4.1` is an open AC-02 item. No V1 fallback is provided.
- **Skills are guidance, not enforcement.** A skill cannot enforce a permission boundary; the [permission matrix](governance-and-evidence.md#proposed-permission-matrix-ac-04) and runtime checks are separate.
- **No governance primitives.** Superpowers supplies methods, not branch protection, required CI, PR review provenance, human merge authority or independent evidence binding. Those stay native GitHub responsibilities.
- **Upstream maintenance is not ours.** We take seven concise notes, not the framework; we do not track 211 upstream issues or its release cadence.

**Risks avoided by not installing:** fetched-JS execution, outbound fetch and optional telemetry, cache-driven version drift, bootstrap injection into model context, and registering all upstream skills including unwanted ones. **Not** on this list: a personal-config change — OpenCode supports project-local plugin configuration, so installing Superpowers does not inherently require one (review F-11).

## Verdict

**Evaluator's recommendation (AC-07 owner approval outstanding; review F-06):** reuse the **skills as adapted, versioned project-local content** and native OpenCode subagents; **adapt** the conflicts above (drop explicit model selection, narrow Git actions, widen escalation, re-anchor review on the original issue); **do not install the plugin** (owner direction) and **do not** adopt Superpowers as the workflow's governance or evidence layer. Runtime verification, activation in the test repository and the pilot remain [open verification items](README.md#open-verification-still-outstanding). The concrete adaptations are in [skills/](../../.opencode/skills/).
