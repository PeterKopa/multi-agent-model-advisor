# Native OpenCode V2 multi-agent workflow — evaluation (issue #38, second attempt)

> **Status: handover for independent human review. Not merge-ready.**
> This is the second attempt at issue #38. The first, [PR #39](https://github.com/PeterKopa/multi-agent-model-advisor/pull/39),
> was a **documentation-only** evaluation, closed unmerged on 2026-12-01. This
> change ships **functional project-local OpenCode V2 configuration**, not proposals.
> The practical pilot (AC-06), independent human review, post-publication CI
> inspection and owner approval (AC-07) are **not done** and are reported as
> incomplete — not as success. No merge, no default-branch write, no owner decision
> is claimed.

## What this delivers

- Six functional native V2 agents in `.opencode/agents/` — `.md` frontmatter with
  `description`, `mode` and a `permissions` list of `{action, resource, effect}`.
  No V1 fields (`permission`, `tools`, `bash`, `task`, `prompt`, `temperature` …).
- Ten adapted Superpowers skills in `.opencode/skills/<name>/SKILL.md`, with the
  Superpowers **plugin not installed, activated or depended on**.
- One global deny-by-default policy in `opencode.json` (pure JSON — deliberately,
  so the operator's RTK plugin can parse it): the deny-all comes first, then the
  shared read baseline, credential hygiene (with the home-wide `external_directory
  ~/*` ask placed before the external-directory credential denies), shared shell
  allows and danger denies. It also sets `default_agent: "orchestrator"`.
- Role files carry **role-specific grants and a few operator gates** (the
  implementer's broad `edit *` allow is review-governed, followed by `ask`
  gates on permission/instruction-bearing paths, a `*.env*` deny with the
  `*.env.example` template allowed, and final credential-pattern denies
  mirroring the config's hygiene); operator-controlled models with **no
  `model` in any project file**.
- Lean evaluation, evidence and a pilot runbook here; [ADAPTATIONS.md](ADAPTATIONS.md),
  [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md) and a short [AGENTS.md](AGENTS.md).

Verified against installed `opencode v2.4.1` (2026-12-01; evidence re-captured
2026-12-03 after the explorer→`explore` switch, the `mode: subagent` change and
the Option C permission-layer migration — see
[verification evidence](#verification-evidence-v241)).

## Architecture

| Layer | Provides |
| --- | --- |
| OpenCode V2 (`v2.4.1`) | Execution, native agents/skills/subagents, permissions, operator-controlled model/provider/variant assignment |
| GitHub | Authoritative issues, PRs, CI, review evidence, human merge governance |
| Adapted Superpowers skills | Reusable working methods (guidance, not enforcement) |
| Project instructions / ADRs | Only necessary shared rules and architecture decisions |

Skills are guidance, not enforced security boundaries. Mechanical operations use
native capabilities and deterministic tools.

### The six roles

Defined in `.opencode/agents/`. `mode: primary` = selectable as a main agent;
`mode: subagent` = invocable as a subagent only, not selectable as a main
agent. The project config sets `default_agent: "orchestrator"`, so new sessions
start as the Orchestrator (previously the permissive built-in `build`).
Discovery is delegated to the built-in read-only `explore` agent; there is no
project-local explorer role, and the config deny-all now binds `explore` (and
the other built-ins) to the shared baseline.

| Agent | Mode | Write scope | Key skills |
| --- | --- | --- | --- |
| `orchestrator` | primary | none (delegates) | `dispatching-parallel-agents`, `requesting-code-review`, `receiving-code-review` |
| `planner` | subagent | `tmp/*`, `docs/adr/*` | `brainstorming`, `writing-plans` |
| `reviewer` | subagent | none (read-only) | `requesting-code-review`, `receiving-code-review`, `verification-before-completion` |
| `implementer` | subagent | broad `edit *` allow (normal review/PR governs it; covers product code in `cmd/` and `internal/`); `ask`: `AGENTS.md`, `opencode.json*`, `.opencode/*`; `deny`: `*.env*` (except `*.env.example`) and in-worktree credential patterns (`.ssh/*`, `.gnupg/*`, `.aws/*`, `.kube/*`, `.config/gh/*`, `.docker/config.json`, `*kubeconfig*`) | `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `receiving-code-review` |
| `tester` | subagent | none (read-only); `opencode debug *` verification command is `ask`-gated | `verification-before-completion` |
| `git-manager` | subagent | Git writes via a narrow `shell` allowlist; branch/checkout are `ask`; force/mirror pushes denied | `using-git-worktrees`, `finishing-a-development-branch` |

Bodies are 52–67 lines each (well under the 100-line guideline); procedures live
in skills and this document, not in the prompts. All six roles inherit read-only
Git inspection (`git status`, `git log` — pure read operations) and the
`head`/`tail`/`wc -l` inspection variants from `opencode.json`, mirrored for
the RTK rewrite; role files add only their own commands. The built-in `explore`
agent's permissions are now bound by the config deny-all (it ends on the shared
read baseline rather than OpenCode's permissive defaults); its model resolution
is still the operator's.

### Deny-by-default permissions

Official V2 semantics (verified in [the permissions docs](https://opencode.ai/docs/permissions/)):
every agent starts with the ordered base policy `[{allow *,*}, {read .env ask},
{read .env.* ask}, {read .env.example allow}]`. The observed merge order is
**base policy → built-in agent rules → project config → project agent rules**,
and **the last matching rule wins**. The global deny-all therefore lives in
`opencode.json`, not in each role file:

- The config starts with `{action:"*", resource:"*", effect:"deny"}`. Because
  config rules come after the built-in rules, this deny-all also overrides the
  built-ins' own policies: `build` loses its allow-all and `explore` loses
  `shell *`, websearch and external-directory access, ending on the config
  baseline (verified live via `opencode debug agents`, PERM-VER-C1, 2026-12-03).
- After the deny-all the config carries the shared baseline: `read`/`glob`/
  `grep`/`webfetch` allow; `*.env*` read deny with `*.env.example` read allow;
  credential-path denies for `read`/`edit`/`external_directory` (`~/.ssh`,
  `~/.gnupg`, `~/.aws`, `~/.kube`, `~/.config/gh`, `~/.docker/config.json`,
  `*kubeconfig*`), with the home-wide `external_directory ~/*` **ask** rule
  placed before the external-directory credential denies (so home artifacts are
  requestable while `~/.ssh` & Co. stay hard-denied); `skill browser` deny;
  shared shell allows (`git status`/`git log` plus RTK
  mirrors, `head`/`tail`/`wc -l` variants plus RTK mirrors); danger shell
  denies (`sudo`, `rm -rf`, `killall`, `chmod -R`, `dd`, `mkfs`, `kubectl
  exec`/secrets, `docker push`, `gh release`/`api`/`pr merge`/`pr checkout`/
  `repo delete`/`issue delete`/`auth token`, `git filter-branch`/`-C`/`-c`,
  `git push` plus its RTK mirror); `subagent *` and `subagent general` deny;
  and the `*automation*`/`*session*`/`*worktree*` action denies.
- The six role files carry **only role-specific grants and operator gates** — no
  per-role deny-all, no shared read/shell baseline. (The implementer adds the
  in-role edit overlay: broad `edit *` allow → `ask` gates (`AGENTS.md`,
  `opencode.json*`, `.opencode/*`) → `*.env*` deny → `*.env.example` allow →
  credential-pattern denies; the read-side env rules stay in the config.) Their
  rules are appended after the config, so they re-grant surface on top of it
  (the implementer's broad `edit *` allow, the Git Manager's `git push` and `gh`
  handover, the tester's `opencode debug *` ask, role skills, the Orchestrator's
  `subagent` allows).

The `~/*` ask rule is deliberately placed **before** the credential denies: the
later `~/.ssh/*`, `~/.gnupg/*`, … denies still win (last match), so home-stored
artifacts (e.g. a saved `opencode debug agents` dump) are requestable while
credentials stay hard-denied. Answer "once", never "always" — an "always" would
persist a durable allow for all of `~/*`. MCP permissions remain **per-tool**
(`<server>_<tool>`, e.g. `github-com_merge_pull_request`), with resource `*`.

Representative **effective** permissions — a **static derivation** from the
merged rule list in `opencode debug agents` (last-match evaluation; see
[verification evidence](#verification-evidence-v241)), not a set of freshly
observed Dec-4 events. The planner `edit tmp/*` row (new in `a381de3`) is a
static derivation from the committed configuration only: `PERM-VER-C2`'s
captured merged-rule list predates the restructure and remains bound to the
`e40e6ba` artifact.

| Check | orch | plan | rev | impl | test | git |
| --- | --- | --- | --- | --- | --- | --- |
| `read` · `foo.go` | allow | allow | allow | allow | allow | allow |
| `read` · `.env` | deny | deny | deny | deny | deny | deny |
| `read` · `~/.ssh/config` | deny | deny | deny | deny | deny | deny |
| `read` · `~/artifact.txt` (home, non-credential) | ask | ask | ask | ask | ask | **allow** |
| `edit` · arbitrary repo path (e.g. `internal/x.go`, `README.md`, `LICENSE`) | deny | deny | deny | **allow** | deny | deny |
| `edit` · `tmp/x.md` | deny | **allow** | deny | **allow** | deny | deny |
| `edit` · `*.env*` (e.g. `.env.local`) | deny | deny | deny | deny | deny | deny |
| `edit` · `*.env.example` | deny | deny | deny | **allow** | deny | deny |
| `edit` · `~/.ssh/config` | deny | deny | deny | deny | deny | deny |
| `edit` · `.opencode/agents/implementer.md` | deny | deny | deny | **ask** | deny | deny |
| `edit` · `AGENTS.md` / `opencode.json*` | deny | deny | deny | **ask** | deny | deny |
| `shell` · `git status` | allow | allow | allow | allow | allow | allow |
| `shell` · `git log` | allow | allow | allow | allow | allow | allow |
| `shell` · `opencode debug agents` | deny | deny | deny | deny | **ask** | deny |
| `shell` · `go test ./...` | deny | deny | deny | **allow** | **allow** | **allow** |
| `shell` · `git push origin feat` (force/mirror variants → deny for Git Manager) | deny | deny | deny | deny | deny | **allow** |
| `shell` · `git branch feat` / `git checkout feat` (literal and `rtk`) | deny | deny | deny | deny | deny | **ask** |
| `shell` · `gh pr view 40` | deny | deny | deny | deny | deny | **allow** |
| `shell` · `gh pr create --title t` | deny | deny | deny | deny | deny | **allow** |
| `shell` · `gh pr edit 40 --body-file f` | deny | deny | deny | deny | deny | **allow** |
| `shell` · `gh pr merge 40` | deny | deny | deny | deny | deny | deny |
| `shell` · `gh pr ready 40` | deny | deny | deny | deny | deny | **allow** |
| `subagent` · `explore` | **allow** | deny | deny | deny | deny | deny |
| `github-com_merge_pull_request` | deny | deny | deny | deny | deny | deny |
| `github-com_create_pull_request` | deny | deny | deny | deny | deny | **allow** |
| `github-com_issue_write` | deny | deny | deny | deny | deny | deny |
| `github-com_issue_read` | allow | deny | allow | deny | allow | allow |

The table is a static derivation of the corrected rules; the 2026-12-03
`PERM-VER-C1` round stays historical, and the tester round `PERM-VER-C2`
(2026-12-04) completed full merged-rule verification of all 14 agents, the
probes with exact denial types and the smoke checks on the bound artifact. It
did **not** establish approval observability: saved project approvals may
satisfy `ask` silently (OpenCode-documented behaviour; the operator reports
having clicked “always” earlier), so configured `ask` is not an observed
prompt, and fresh-scratch verification without saved approvals is a named
deferred follow-up. “Every edit operator-approved” is attributed only to
`PERM-MIG-C1`; no Dec-4 approval event is claimed.

Mechanical grants can overlap instruction-level ownership: the implementer's
broad `edit *` allow also matches plan/spec documents, and its `.opencode/*`
ask covers every role file. The delegation's single-writer scope, not the glob,
decides who actually writes. The implementer's `edit *` allow would also match
out-of-repo credential paths, but for the five non-Git-Manager roles the config's
`external_directory` credential denies are the denying stage (no matching
`external_directory` allow exists). The Git Manager's `external_directory *`
allow (needed for out-of-repo worktrees) passes that stage and overrides the
config `~/*` ask, so home access is `allow` for that role only; the config's
`read`/`edit` credential rules are what deny `edit ~/.ssh/config` & Co. there.

Read-only roles get an MCP **deny-all plus a read allowlist** (`get_*`, `list_*`,
`search_*`, `issue_read`, `pull_request_read`); write-capable roles get
`github-com_*` with specific high-risk writes denied. This is the mechanical part
of AC-04; the residual instruction-level limits are listed in
[governance and evidence](#governance-permissions-and-privacy). Caveat: in the
operator's current harness the `github-com_*` tools are **not exposed** to the
main session or subagents (verified 2026-12-03: no such tools in the tool
catalog), so those rules are configured but dormant today — `gh` is the live
path and is what the Git Manager's PR-handover allows cover.

**Environment note (RTK):** the operator's RTK plugin rewrites shell commands
before the permission check. The shared mirrors for `git status`/`git log` now
live in `opencode.json`; role files carry only role-specific mirrors — the
tester's `git diff`, the Git Manager's full write/`gh` set, and the `go …`
mirrors. `rtk` proxies the same call, so mirrors do not widen a boundary.
`rev-parse`/`remote`/`switch` are not rewritten (verified 2026-12-03). A live
probe that day confirmed `go test` is rewritten and was denied without a mirror
(`go test …` → `rtk go test …`); `go build`/`go vet` are rewritten too while
`gofmt` is not. The affected allows carry `rtk go …` mirrors (`rtk go
test/build *` for the tester, `rtk go test/build/vet *` for the implementer,
`rtk go test *` for the Git Manager). `go vet`/`gofmt` stay absent from the
tester — static analysis and formatting are the Implementer's surface, and
`gofmt -w` would write source files through the shell. `gh pr edit`/`gh pr
create`/`gh pr ready` and plain `gh pr view` are rewritten to `rtk gh …`
(compact `--json` calls stay untouched), so the Git Manager's PR-handover
allows carry `rtk gh …` mirrors.

Three changes since the earlier capture:

- **Parseability:** `opencode.json` is now pure JSON, so the plugin **can** parse
  the project-layer permissions. Its "a rewrite never changes the verdict"
  safeguard therefore runs on complete data for the project layer; the remaining
  parse warning applies only to the operator's **global** config, which stays
  unparseable. The mirrors remain deliberate.
- **Compound commands:** the permission check extracts and evaluates each
  segment of a compound shell command (`a && b`); every extracted subcommand
  needs an allow, so one command per call is the reliable form.
- **`opencode debug` is unrewritten (PERM-VER-C1):** `opencode debug agents` ran
  as written — the literal `opencode debug *` ask rule matched. The
  `rtk opencode debug *` mirror is dead-but-harmless insurance.

The audit of further rewritten non-git tools stays open.

**Project config layer (`opencode.json`):** the repo root carries a single
**pure-JSON** (comment-free, RTK-parseable) `opencode.json`. It holds the
global deny-all and the shared baseline described above, so it is the policy
for every agent — built-ins included. The merge-slot asymmetry matters: config
rules sit **before** role rules, so the config deny-all catches the built-ins
(`build`, `explore`, future agents) that have no project role file, while the
six roles re-grant their specific surface after the config. A per-role deny-all
inside an agent file would be redundant for the config-bound set and is no
longer used. The home-wide `external_directory ~/*` ask is placed before the
credential denies so requestable home access never widens to credentials.

**Config discovery and the implementer's edit order (F-REV-01/02):** config
discovery walks **upward** from the current directory, with no downward scan, so
the in-repo config surfaces are root `opencode.json`/`opencode.jsonc` and
`.opencode/opencode.json`/`.opencode/opencode.jsonc`; parent-directory configs
are external (home paths ask-gated through `~/*`, with its credential
exceptions). The implementer's edit rules stand in this exact order (last match
wins): broad `edit *` allow → `ask` gates (`AGENTS.md`, `opencode.json*`,
`.opencode/*`) → `*.env*` deny → `*.env.example` allow → credential-pattern
denies (`.ssh/*`, `.gnupg/*`, `.aws/*`, `.kube/*`, `.config/gh/*`,
`.docker/config.json`, `*kubeconfig*`). The env deny therefore beats the ask
gates, the template allow is last among the env rules, and the credential denies
stay final; their over-matching of ordinary in-worktree paths is deliberately
conservative (fail-closed).

### Operator-controlled models

No project agent file sets `model`, `provider` or `variant`, and none selects a
default model. The config sets only `default_agent: "orchestrator"` (a role, not
a model); `opencode debug agents` shows all six roles resolving to models
supplied by the operator's global `~/.config/opencode/opencode.json`, and the
built-in `explore` used for discovery also resolves to an operator-supplied
model. The concrete assignments are **intentionally not recorded in this
repository** (AC-04 privacy), including the operator's 2026-12-04 update to the
role assignments — that change lives only in their global config and changed
nothing here. Nothing here edits personal config, credentials or providers. On
model unavailability an agent reports and escalates — no silent fallback.

### Native subagent support

V2's `subagent` action takes a target agent ID, and a custom subagent uses **its
own permissions**, not a subset of the parent's — giving isolated contexts. The
Orchestrator allows exactly the five project roles plus the built-in `explore`
agent. `opencode debug agents` confirms
the rules; the harness's own subagent dispatch confirms native support.

## One delegation/report contract

One concise format for every handoff. Delegation packet:

- `task_id` (unique), `role`, `issue_ref` (original issue + approved criteria).
- `scope`: read-only or a canonical repository-relative write scope; one writer per
  path recorded **before** mutating work.
- `context`: fresh, task-specific — relevant criteria, reviewed plan, accepted ADRs,
  dependencies, constraints. Never forwarded conversation histories.
- `expected_evidence` and the bounded correction budget.

Report: `task_id`, `status` (`done` / `partial` / `blocked`), `summary`, `evidence`
(outcome, exit status, artifact binding), `findings` (stable ID + severity),
`provenance` (actual model/provider where observable, else `unknown`) and
constructive `feedback` on the delegation.

Shared rules: right-size work with the Planner; reconcile coverage against the
**original issue**, not just the plan; bound corrections (≤5 attempts per distinct
finding, stop earlier on no progress, exhaustion is not a pass); escalate unresolved
decisions, conflicts and blockers to the human with evidence and options. The
upstream “rulings, not stalls” autonomy was dropped (see [ADAPTATIONS.md](ADAPTATIONS.md)).

**Plan convention (owner decision, 2026-12-04):** plans and scratch live in
`tmp/`, which is fully ignored via the root `.gitignore`; the authoritative plan
version lives in the GitHub issue. Those files are not repository artifacts.

## Reuse / Adapt / Build / Drop (AC-01)

- **Reuse:** ten Superpowers skills (verbatim bodies + compatible resources, pinned
  in [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)); GitHub issues/PRs/CI/review;
  native V2 agents, skills, permissions and subagents; accepted default-branch
  ADRs; the existing Go code and CI.
- **Adapt:** skill content (mechanical ID/path fixes + governance edits); the six
  roles into native V2 agents; deny-by-default permissions; model assignment left to
  the operator. Full edit log in [ADAPTATIONS.md](ADAPTATIONS.md).
- **Build:** six thin agent prompts, the one delegation/report contract, this lean
  evaluation, the licence notice and adaptation log. Glue only.
- **Drop:** the Superpowers plugin; `subagent-driven-development`; the Visual
  Companion HTTP server; `.superpowers/sdd/` ledger/todo; model-tier wording;
  `HEAD~1` / plan-scoped review; local merge / force-delete; the bespoke validator,
  hand-maintained ledger, 30-criterion scope and fixed quotas from PR #32.

**Facts vs claims:** discovery, modes, models and merged permission rules below are
demonstrated by captured command output on v2.4.1. Claims about PR #32's history
and the earlier findings are taken from [PR #39](https://github.com/PeterKopa/multi-agent-model-advisor/pull/39)
and are treated as historical, not re-verified here. Unresolved decisions (owner
approval, disposition of #30/#32, production migration) remain open.

**Scope reductions, stated explicitly:** no bespoke validator/ledger/quotas; no
full pilot; no independent human review yet; no CI inspection of a published PR;
no merge. None of these is silently discarded — each is listed as incomplete below.

**Preserved references:** [PR #39](https://github.com/PeterKopa/multi-agent-model-advisor/pull/39),
[PR #32](https://github.com/PeterKopa/multi-agent-model-advisor/pull/32) and
[issue #30](https://github.com/PeterKopa/multi-agent-model-advisor/issues/30) are
left **untouched** pending an explicit owner decision (AC-01 / AC-07).

## Governance, permissions and privacy

- **Human authority** over goals, material scope/architecture decisions, independent
  final code review and merge. Agent-generated PR comments are **not** human review.
  Final merge is human-only, recorded in the PR outside the reviewed commit.
- **ADRs:** accepted ADRs on the default branch are authoritative; new/changed ADRs
  in open PRs are proposals until human-approved and merged. A correctly reviewed
  proposal is not itself a merge blocker; unresolved required decisions are.
- **Mechanical boundaries (verified as rules):** the shared baseline lives in
  `opencode.json` — `read`/`glob`/`grep`/`webfetch`, read-only Git inspection
  (`git status`/`git log`) and `head`/`tail`/`wc -l`, plus the danger and
  credential denies. Role files add only their own surface: verification
  commands (`go test`/`go build`; the implementer additionally `go vet`/
  `gofmt`), the implementer's broad `edit` surface, the Git Manager's Git/`gh`
  writes, and skills/subagent targets. `gh` is Git-Manager-only and limited to
  `gh pr edit`/`gh pr ready`/`gh pr view`/`gh pr create`; there is no
  `gh pr merge *` allow for any role, so the final merge stays human-only. The
  draft→ready transition is Git-Manager-only and instruction-gated on the
  recorded handover approval (not exercised for PR #40, which stays draft).
  `github-com_merge_pull_request` and `github-com_issue_write` are denied for
  all six; `github-com_create_pull_request` is allowed only for the Git Manager;
  read-only roles have MCP deny-all + read allowlist.
- **Push is Git-Manager-only (owner decision, 2026-12-03; matched force and
  mirror forms mechanically denied, 2026-12-04):** the config denies `git push *`
  and `rtk git push *` for everyone; the Git Manager's role allow is the
  deliberate, owner-confirmed exception needed to publish the feature branch.
  Its role file additionally denies the named matched forms `git push --force*`,
  `git push * --force*`, `git push -f *`, `git push * -f *`,
  `git push * +*`, `git push --mirror*`, `git push * --mirror*` and their `rtk`
  mirrors, placed after the broad push allows so last-match-wins makes them
  mechanical denies for the Git Manager too. This is not an exhaustive parser:
  flag abbreviations remain instruction-level. Agent-side the rule binds agents
  only; the owner later published the migration themselves as commit `a2a51ad`
  — an owner action outside the agent permission system.
- **Branch/checkout are configured `ask` in both spellings (owner decision,
  2026-12-04):** the Git Manager's literal `git branch *` and `git checkout *`
  rules and the mirrored `rtk git branch *` and `rtk git checkout *` rules are
  all `ask`. The operator's RTK plugin rewrites these subcommands before the
  permission check, so both the literal and the rewritten paths reach the same
  `ask` rule; an observed operator prompt is not established for this project
  (saved approvals may satisfy `ask` silently). `git switch *` remains a plain,
  unrewritten allow.
- **Repo-content maintenance (owner decision, 2026-12-04; broad edit allow with
  exceptions, replacing the earlier per-path enumeration):** the implementer
  holds a broad `edit *` allow, governed by the normal review/PR process.
  Operator-gated exceptions cover permission- or instruction-bearing surfaces:
  `edit AGENTS.md`, `edit opencode.json*` and `edit .opencode/*` are `ask`
  (`PERM-MIG-C1` ran through this gate on 2026-12-03 — every edit
  operator-approved, zero rejections; no 2026-12-04 approval event is claimed).
  Env hygiene is mechanical: `edit *.env*` is `deny` with `edit *.env.example`
  allowed, mirroring the config's read-side `*.env*` deny/template-allow; after
  the broad allow and ask gates, last-match-wins keeps `.env.local` & Co.
  denied. Final in-worktree credential-pattern denies (`.ssh/*`, `.gnupg/*`,
  `.aws/*`, `.kube/*`, `.config/gh/*`, `.docker/config.json`, `*kubeconfig*`)
  are deliberately conservative; out-of-repo credential paths remain denied for
  every role (see the stage note above).
- **Credential hygiene is mechanical for all roles:** config `read`, `edit` and
  `external_directory` denies cover `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube`,
  `~/.config/gh`, `~/.docker/config.json` and `*kubeconfig*`; the implementer's
  broad `edit *` allow does not lift them (no matching `external_directory`
  allow), and its in-worktree credential-pattern denies mirror the same
  patterns. For the Git Manager the `external_directory *` allow passes that
  stage, so the config `read`/`edit` credential rules are the denying stage.
  `*.env*` reads and implementer edits are denied except `*.env.example`, which
  is allowed in both cases.
- **Instruction-level limits (explicitly labelled):** the no-default-branch-write
  rule is not mechanically enforced. GitHub's active rules on `main` block
  **non-fast-forward updates and deletion**, but no PR-requirement rule exists,
  so ordinary fast-forward pushes to `main` remain the instruction-level gap;
  the Git Manager retains its owner-confirmed `git push *` allow (non-force).
  The separate “no force or mirror push” boundary is mechanical for the
  `--force`/`-f`/`+refspec`/`--mirror` forms in the specified positions and
  their `rtk` mirrors, while exotic flag abbreviations remain instruction-level.
  Write ownership, “do not copy procedures”, and the non-use of remaining MCP
  write tools are instruction-level. Skill behaviour is guidance, not
  enforcement.
- **Runtime enforcement:** live blocked and allowed calls were observed on
  2026-12-03. (1) The delegated Git Manager's `git add/commit/push/status/diff/
  log` calls were denied (RTK rewrite matched no allow; see the RTK note under
  [permissions](#deny-by-default-permissions)), while `rev-parse`/`remote`/
  `switch` passed; a later `gh pr edit 40` passed through the owner-added
  `gh`/`rtk gh` allows ("ok edited #40"). (2) During the migration the
  Orchestrator's own session was locked out mid-swap: 14 consecutive
  `Permission denied: edit` rejections as the config deny-all overrode the
  built-in allow-all — the designed boundary catching even the coordinator (the
  sequencing lesson: swap the config last). (3) The role-file migration
  (PERM-MIG-C1, 2026-12-03) then ran through the implementer's `ask` gate —
  every edit operator-approved, zero rejections, no workarounds; no Dec-4
  approval event is claimed. (4) Tester probes:
  `read ~/.ssh/config` → denied (`permission.rejected: external_directory`),
  `read .env` → denied (`permission.rejected: read`), `read README.md` →
  allowed. This demonstrates deny-by-default and explicit-allow enforcement;
  the designed negative case and human authority remain unexercised. The
  effective table is a **static derivation** from the merged rule list using the
  documented last-match-wins semantics. The 2026-12-04 `PERM-VER-C2` round
  completed full merged-rule verification (all 14 agents), the probes with exact
  denial types and the go test/build smoke checks on the bound artifact; that
  runtime capture is bound to its pre-restructure (`e40e6ba`) artifact, and the
  restructure's new planner `edit tmp/*` rule is static-derived until fresh
  evidence. It did not establish approval observability: saved approvals may
  satisfy `ask` silently, and fresh-scratch verification is a named deferred
  follow-up. No Dec-4 approval event is claimed (approvals are attributed only to
  `PERM-MIG-C1`); the static-versus-observed distinction is deliberate (AC-04).
- **Privacy:** no model/provider/credential values in the repo; no personal config
  edits; no silent fallback or unauthorized override on model unavailability.

## Stages: `pr_ready` and `merge_ready` (AC-05)

Distinct, non-circular stages — a PR must be publishable **before** its CI and human
review can occur:

- **`pr_ready`** — versioned plan (authoritative version in the GitHub issue;
  `tmp/` files are temporary scratch per the plan convention); independent
  plan review; implementation; independent requirements/code review **against
  the original issue**; independent pre-PR test verification; coverage
  reconciliation; no blocking findings; human handover approval recorded. Git
  Manager may then publish the PR.
- **`merge_ready`** — published PR; required CI inspected on the **exact current**
  PR `base.sha`/`head.sha` from trusted GitHub context; independent
  post-publication verification; independent human review/approval in the PR; no
  blocking findings. Merge stays human-only.

Missing, stale, contradictory, skipped or blocked **mandatory** evidence closes
the applicable gate; optional gaps stay visible without auto-blocking. Evidence is
bound to issue/task/artifact; a stale run after a head move does not count.

**Negative case (designed, not executed):** deliberately leave one required
criterion unmet, or present test evidence bound to the previous head SHA, and
confirm the gate stays closed. This is part of AC-06, which is incomplete below.

**What the evidence does not prove:** that agents follow their prompts; that skills
are used correctly in practice; that the designed negative case is executed and
blocked (the 2026-12-03 live deny was an environment interaction, not the
designed case); that CI on a
published PR passed; that any human independently reviewed this change; that
time/token/cost data exists (none was collected); or that owner approval / merge
was obtained. A green Go CI run on docs/config changes is not workflow evidence.

## Verification evidence (v2.4.1)

Captured 2026-12-01; re-captured 2026-12-03 after the explorer→`explore`
switch, the `mode: subagent` change, the read-only Git inspection allows and
the operator's removal of five global custom agents from their own config
(agent counts depend on the operator environment; the six project roles are
stable):

```
$ opencode --version
opencode v2.4.1

$ opencode debug agents
→ 14 agents parsed; all 6 project roles discovered
→ orchestrator mode=primary; planner, reviewer, implementer, tester,
  git-manager mode=subagent
→ all 6 roles and the built-in explore resolve to operator-supplied
  models (values intentionally not recorded, AC-04 privacy)
→ orchestrator subagent rules: explore, planner, reviewer, implementer,
  tester, git-manager — all allow
→ each agent (pre-Option-C): base [allow *,*] first, then project-config
  allows (opencode.jsonc), then per-role deny *,*, then explicit allows —
  superseded by the PERM-VER-C1 layering below

$ opencode api get "/api/agent?location[directory]=<repo>"
→ { location, data: 14 agents } — includes orchestrator, planner,
  reviewer, implementer, tester, git-manager

$ opencode api get "/api/skill?location[directory]=<repo>"
→ { location, data: 14 skills } — includes all 10 project skills:
  brainstorming, writing-plans, dispatching-parallel-agents,
  test-driven-development, systematic-debugging,
  verification-before-completion, requesting-code-review,
  receiving-code-review, using-git-worktrees, finishing-a-development-branch

$ delegated Git Manager publication attempt (2026-12-03, first run)
→ git status/diff/log/branch/worktree/add/commit/push denied at runtime:
  the RTK plugin rewrites them to `rtk git …`, matching no allow — live
  deny-by-default enforcement observed for the first time
→ git rev-parse/remote/switch allowed (not rewritten); no write executed,
  nothing published in that attempt; mirrors added to the Git Manager after
→ retry with the mirrors: probes pass, reviewed set staged, committed and
  pushed (73f3272..6d5e0ac) — first real delegation round exercised
→ go test probe denied as well (`rtk go test …`, no mirror): the
  tester/implementer/git-manager `go *` allows are flagged for the AC-04
  follow-up

$ rtk hook opencode "<command>" (2026-12-03, registry probes)
→ controls: "git add file.txt" → rewritten; "git rev-parse HEAD" → {}
→ "gh pr edit 40 --body-file /tmp/f", "gh pr create …" and "gh pr ready 40"
  → rewritten to `rtk gh …`; plain "gh pr view 40" → rewritten; compact
  "gh pr view 40 --json number" → {} (registry leaves it untouched);
  "gh pr merge 40" → rewritten as well, but no merge allow exists in any
  form, so merge stays mechanically denied
→ "go build ./…" and "go vet ./…" → rewritten to `rtk go …`; "gofmt -l ."
  → {} (not rewritten) — go mirrors accompany the literals afterwards
→ warning on every call (pre-migration): rtk "failed to parse permissions"
  from the operator's global opencode.json and the then-project
  opencode.jsonc — its permission-aware rewrite safeguard ran on incomplete
  data; gh mirrors added to the Git Manager after these probes

$ delegated Git Manager gh-handover publication (2026-12-03, attempt 4)
→ commit 1c5a762 pushed (c8f7827..1c5a762), 2 files, +70/−11
→ `gh pr edit 40 --body-file …` ALLOWED at runtime via the owner-added
  gh/rtk-gh allows → "ok edited #40" — first live positive observation
  of a role allow (a live deny was observed earlier the same day)
→ PR read-back: OPEN, still draft, 7811-char body; no `gh pr ready` run
→ subagent toolset observation: no github-com_* MCP tools in the Git
  Manager's toolset — the MCP-exposure caveat is confirmed live
```

### Permission-layer verification (PERM-VER-C1, 2026-12-03)

Independent tester verification of the Option C migration, base `16a2c62`
(working tree at that moment; the owner then published it as commit `a2a51ad`):

```
$ opencode debug agents (2026-12-03)
→ 7,862 lines; only the tail was directly inspectable by the tester (the dump
  lives outside the readable scope — the new `external_directory ~/*` ask rule
  exists precisely to lift that limitation for future runs)
→ merge order observed: base policy → built-in rules → project config →
  project agent rules; last match wins
→ config deny-all overrides built-ins: `build` loses allow-all; `explore`
  loses `shell *`/websearch/external_directory and ends on the config baseline
→ `opencode debug agents` ran UNREWRITTEN: the literal `opencode debug *` ask
  rule matched; the `rtk opencode debug *` mirror is dead-but-harmless insurance

$ tester permission probes
→ read /Users/work/.ssh/config → denied (`permission.rejected: external_directory`)
→ read .env → denied (`permission.rejected: read`)
→ read README.md → allowed

$ go test ./...
→ "Go test: 22 passed in 3 packages" (exit 0)

$ go build ./...
→ exit 0

$ changeset at verification (base 16a2c62)
→ 7 files, +62 / −236
→ published by the owner as commit a2a51ad: 8 files (the 6 role files plus
  opencode.json +101 and the deleted opencode.jsonc), +163 / −236 — consistent
  with 62 role-file changes + 101 config lines
```

The provider-limit incident: three dispatches of this documentation task failed
on 2026-12-03 with the operator's provider-account session usage limit; the
chain parked with no silent model fallback (the report-and-escalate rule held),
and the operator then updated the role model assignments in their global config
on 2026-12-04 (operator-controlled, no repository change).

Project-scoped calls use `location[directory]`; unscoped calls default to the
operator's home directory and miss project config. `git diff --check`, a
repository-wide link check and `go test ./...` were also run (see the PR).

## AC-01 – AC-07 status (honest)

| AC | Status | Evidence / gap |
| --- | --- | --- |
| AC-01 | drafted, review pending | Reuse/Adapt/Build/Drop above; #39/#32/#30 preserved; **not independently reviewed**. |
| AC-02 | demonstrated (discovery) / configured (practical use pending) | 10 skills pinned, attributed, adapted, discovered on v2.4.1; no plugin; **practical use in a pilot not exercised**. |
| AC-03 | demonstrated (discovery + publication delegations) / configured (broader delegation pending) | 6 functional V2 agents, modes + permissions verified; four delegation rounds exercised (one blocked-diagnosed, three successful Git Manager publications incl. the gh PR handover, 2026-12-03); **broader delegation exercise in a pilot not done**. |
| AC-04 | configured + partially demonstrated | Option C permission layer (global deny-all in `opencode.json`, role files role-specific only) independently verified 2026-12-03 (PERM-VER-C1), including built-ins bound by the config; merged rules + static effective derivation; per-tool MCP denies; live runtime deny **and** a live allow observed 2026-12-03; `gh` and `go test/build/vet` rewrites probe-verified and mirrored (`gofmt` not rewritten; `go vet`/`gofmt` implementer-only); **designed negative case and human authority not exercised**; instruction-level limits labelled. |
| AC-05 | drafted | `pr_ready` / `merge_ready`, negative-case design and “what evidence does not prove” written; **not exercised**. |
| AC-06 | **incomplete — not run** | No end-to-end pilot, no published-PR CI inspection, no human review/handover, no executed negative case, no cost data. Reported as required. |
| AC-07 | **incomplete — owner-gated** | Evaluation drafted, **not independently reviewed**; no owner approval; #30/#32 untouched; no merge; follow-ups proposed below. |

## AC-06 — practical pilot (incomplete)

Not executed. Required to complete before any completion claim (runbook for the
human / a follow-up task):

1. In the designated test repository, with this `.opencode/` active, confirm
   `opencode debug agents` / `/api/agent` / `/api/skill` discovery (done here).
2. Take one small real issue through: intake → right-sized plan → implementation →
   independent Reviewer (vs original issue) → independent Tester →
   `pr_ready` → published PR → inspect CI on exact base/head → human review.
3. Include the designed negative case and record observed outcomes, human
   interventions, correction loops and time/token/cost **only where reliably
   available**.
4. Establish the human review mechanism early; do not count agent attestations or
   synthetic all-green fixtures as completion. No automatic merge.

If human review or a necessary capability is unavailable, the pilot stays
**incomplete** — as it is here.

## AC-07 — decision and next steps

**Recommendation:** keep this minimal native V2 target — six thin agents, ten
reused/adapted Superpowers skills without the plugin, deny-by-default permissions,
operator-controlled models, GitHub for authority and human merge. It directly
answers PR #39's “documentation-only” failure with working config and is
proportionate to the issue's KISS/YAGNI goals. There is no bespoke validator, ledger
or quota.

**Remaining risks:** the pilot, independent human review, CI inspection and owner
approval are outstanding; the no-default-branch-write rule is instruction-level;
`using-git-worktrees` retains host-CLI wording; MCP read allowlists assume tool
naming conventions; the config deny-all now binds the built-in `explore` to the
shared baseline (verified 2026-12-03), though deeper built-in behaviour remains
OpenCode's; the RTK rewrite audit beyond the mirrored git/gh/go set stays open.

**Disposition:** #30 / PR #32 / PR #39 are left open or as references **pending an
explicit owner decision** — no closing, merging, discarding or scope change without
it. Production migration is a separate, owner-approved step.

**Proposed small follow-up items** (independently reviewable, not one large PR):

1. Execute and record the AC-06 pilot on the test repository.
2. Verify runtime enforcement of the deny rules with a live negative call and
   tighten/refine permissions from that experience (AC-04 expects iteration).
3. Independently review this evaluation and obtain owner approval (AC-07).
4. Reassess whether deterministic, permission-controlled Git tools can reduce the
   Git Manager role.

## References

- Issue [#38](https://github.com/PeterKopa/multi-agent-model-advisor/issues/38) ·
  [PR #39](https://github.com/PeterKopa/multi-agent-model-advisor/pull/39) (first attempt) ·
  [PR #32](https://github.com/PeterKopa/multi-agent-model-advisor/pull/32) ·
  [#30](https://github.com/PeterKopa/multi-agent-model-advisor/issues/30)
- [OpenCode V2 docs](https://opencode.ai/docs/) — agents, skills, permissions.
- [Superpowers](https://github.com/obra/superpowers) pinned at
  `22f0b463e7a5e579904dd6211a520321035526f7` (see [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)).
