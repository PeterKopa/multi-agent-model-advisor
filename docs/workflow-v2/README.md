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
- Deny-by-default, role-specific permissions; operator-controlled models with
  **no `model` in any project file**.
- A project-level `opencode.jsonc` granting read-only Git inspection
  (`git status`/`git log`, plus RTK-rewritten forms) globally — the global
  layer for agents without their own deny-by-default policy.
- Lean evaluation, evidence and a pilot runbook here; [ADAPTATIONS.md](ADAPTATIONS.md),
  [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md) and a short [AGENTS.md](../../AGENTS.md).

Verified against installed `opencode v2.4.1` (2026-12-01; evidence re-captured
2026-12-03 after the explorer→`explore` switch and the `mode: subagent` change).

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
agent. OpenCode's built-in `build` remains the default primary unless the
operator selects otherwise. Discovery is delegated to the built-in read-only
`explore` agent; there is no project-local explorer role.

| Agent | Mode | Write scope | Key skills |
| --- | --- | --- | --- |
| `orchestrator` | primary | none (delegates) | `dispatching-parallel-agents`, `requesting-code-review`, `receiving-code-review` |
| `planner` | subagent | `docs/workflow-v2/{plans,specs}/*`, `docs/adr/*` | `brainstorming`, `writing-plans` |
| `reviewer` | subagent | none (read-only) | `requesting-code-review`, `receiving-code-review`, `verification-before-completion` |
| `implementer` | subagent | `cmd/*`, `internal/*` | `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `receiving-code-review` |
| `tester` | subagent | none (read-only) | `verification-before-completion` |
| `git-manager` | subagent | Git writes via a narrow `shell` allowlist | `using-git-worktrees`, `finishing-a-development-branch` |

Bodies are 52–67 lines each (well under the 100-line guideline); procedures live
in skills and this document, not in the prompts. All six roles may run read-only
Git inspection (`git status`, `git log` — pure read operations), mirrored for
the RTK rewrite. The built-in `explore` agent's
permissions and model resolution are OpenCode's, outside this repository's
deny-by-default rules.

### Deny-by-default permissions

Official V2 semantics (verified in [the permissions docs](https://opencode.ai/docs/permissions/)):
every agent starts with the ordered base policy `[{allow *,*}, {read .env ask},
{read .env.* ask}, {read .env.example allow}]`; **agent rules are appended last**,
and **the last matching rule wins**. Each project agent therefore begins with
`{action:"*", resource:"*", effect:"deny"}` (overriding the base allow-all) followed
by its explicit allows. MCP permissions are **per-tool** (`<server>_<tool>`, e.g.
`github-com_merge_pull_request`), with resource `*`.

Representative **effective** permissions, derived from the merged rule list in
`opencode debug agents` (last-match evaluation; see
[verification evidence](#verification-evidence-v241)):

| Check | orch | plan | rev | impl | test | git |
| --- | --- | --- | --- | --- | --- | --- |
| `read` · `foo.go` | allow | allow | allow | allow | allow | allow |
| `edit` · `internal/x.go` | deny | deny | deny | **allow** | deny | deny |
| `edit` · `README.md` | deny | deny | deny | deny | deny | deny |
| `edit` · `docs/workflow-v2/plans/x.md` | deny | **allow** | deny | deny | deny | deny |
| `shell` · `git status` | allow | allow | allow | allow | allow | allow |
| `shell` · `git log` | allow | allow | allow | allow | allow | allow |
| `shell` · `go test ./...` | deny | deny | deny | **allow** | **allow** | **allow** |
| `shell` · `git push origin feat` | deny | deny | deny | deny | deny | **allow** |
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

Read-only roles get an MCP **deny-all plus a read allowlist** (`get_*`, `list_*`,
`search_*`, `issue_read`, `pull_request_read`); write-capable roles get
`github-com_*` with specific high-risk writes denied. This is the mechanical part
of AC-04; the residual instruction-level limits are listed in
[governance and evidence](#governance-permissions-and-privacy). Caveat: in the
operator's current harness the `github-com_*` tools are **not exposed** to the
main session or subagents (verified 2026-12-03: no such tools in the tool
catalog), so those rules are configured but dormant today — `gh` is the live
path and is what the Git Manager's PR-handover allows cover.

**Environment note (RTK):** the operator's RTK plugin rewrites git subcommands
to `rtk git …` before the permission check, so literal `git <sub> *` allows do
not match the rewritten command. Mirrors therefore accompany every git allow:
all six roles carry `rtk git status *` / `rtk git log *` for read-only
inspection, the tester's read-only set also mirrors `git diff`, and the Git
Manager mirrors its full write path (status/diff/log/branch/checkout/worktree/
add/commit/push) — rtk proxies the same git call, so the boundary is not
widened. `rev-parse`/`remote`/`switch` are not rewritten (verified 2026-12-03).
A live probe on 2026-12-03 confirmed `go test` is likewise rewritten and denied
at runtime (`go test …` → `rtk go test …`); `go build` and `go vet` are
rewritten too, while `gofmt` is not (verified the same day). The affected
allows therefore carry `rtk go …` mirrors: `rtk go test/build *` for the
tester (owner-added), `rtk go test/build/vet *` for the implementer and
`rtk go test *` for the Git Manager. `go vet`/`gofmt` are deliberately
absent from the tester — static analysis and formatting are the
Implementer's surface, and `gofmt -w` would even write source files through
the shell, breaking the tester's read-only stance. The earlier follow-up
flag is resolved; the audit of further rewritten non-git tools stays open.
`rtk hook opencode` probes the same
day showed `gh pr edit`/`gh pr create`/`gh pr ready` and plain `gh pr view`
are rewritten too (`gh …` → `rtk gh …`; compact `--json` calls stay
untouched), so the Git Manager's PR-handover allows carry `rtk gh …`
mirrors by the same pattern. The probes also surfaced a caveat: rtk **warns it cannot parse the
permissions** in the operator's global config or the project
`opencode.jsonc` (JSONC comments), so the plugin's "a rewrite never changes
the verdict" safeguard runs on incomplete data — the mirrors, not that
safeguard, are what makes the allows reliable (observed live for git,
probed for gh).

**Project config layer (`opencode.jsonc`):** the repo root carries an
`opencode.jsonc` that allows read-only Git inspection (`git status`/`git log`,
plus their RTK forms) globally. Config rules are evaluated **before** agent
rules, so this covers agents without their own deny-by-default policy
(built-ins such as `explore`, future agents); the six project roles carry
their own allows because their deny-by-default would win over config allows.

### Operator-controlled models

No project agent file sets `model`, `provider` or `variant`. `opencode debug agents`
shows all six roles resolving to models supplied by the operator's global
`~/.config/opencode/opencode.json`; the built-in `explore` used for discovery
also resolves to an operator-supplied model. The concrete assignments are **intentionally not recorded in this repository**
(AC-04 privacy). Nothing here edits personal config, credentials or providers. On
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
- **Mechanical boundaries (verified as rules):** no `edit`/`subagent` for roles
  that do not need them; `shell` everywhere is limited to read-only Git
  inspection (`git status`/`git log`) plus each role's verification commands
  (`go test`/`go build`; the implementer additionally `go vet`/`gofmt`) —
  Git writes stay Git-Manager-only; `gh` is Git-Manager-only and limited to
  `gh pr edit`/`gh pr ready`/`gh pr view`/`gh pr create` — there is no
  `gh pr merge *` allow for any role, so the final merge stays human-only;
  the draft→ready transition is Git-Manager-only and instruction-gated on
  the recorded handover approval (not exercised for PR #40, which stays
  draft); `github-com_merge_pull_request` and
  `github-com_issue_write` denied for all six; `github-com_create_pull_request`
  allowed only for the Git Manager; read-only roles have MCP deny-all + read allowlist.
- **Instruction-level limits (explicitly labelled):** the no-default-branch-write
  rule is not mechanically enforced — `main` has no branch protection (PR #39
  reported API 404) and the Git Manager retains a `git push *` allow. Write
  ownership, “do not copy procedures”, and the non-use of remaining MCP write
  tools are instruction-level. Skill behaviour is guidance, not enforcement.
- **Runtime enforcement:** a live blocked call **was observed on 2026-12-03** —
  the delegated Git Manager's `git add/commit/push/status/diff/log` calls were
  denied at runtime (RTK rewrite matched no allow; see the RTK note under
  [permissions](#deny-by-default-permissions)), while `rev-parse`/`remote`/
  `switch` passed. A live **allowed** call was observed the same day: the Git
  Manager's `gh pr edit 40` passed through the owner-added `gh`/`rtk gh`
  allows ("ok edited #40"). This demonstrates deny-by-default and
  explicit-allow enforcement; the designed negative case and human authority
  remain unexercised. The effective table is derived from the merged rule
  list using the documented last-match-wins semantics. That distinction is
  deliberate (AC-04).
- **Privacy:** no model/provider/credential values in the repo; no personal config
  edits; no silent fallback or unauthorized override on model unavailability.

## Stages: `pr_ready` and `merge_ready` (AC-05)

Distinct, non-circular stages — a PR must be publishable **before** its CI and human
review can occur:

- **`pr_ready`** — versioned plan; independent plan review; implementation;
  independent requirements/code review **against the original issue**; independent
  pre-PR test verification; coverage reconciliation; no blocking findings; human
  handover approval recorded. Git Manager may then publish the PR.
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
→ each agent: base [allow *,*] first, then project-config allows
  (opencode.jsonc), then deny *,* , then explicit allows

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
→ warning on every call: rtk "failed to parse permissions" from the
  operator's global opencode.json and the project opencode.jsonc — its
  permission-aware rewrite safeguard runs on incomplete data; gh mirrors
  added to the Git Manager after these probes

$ delegated Git Manager gh-handover publication (2026-12-03, attempt 4)
→ commit 1c5a762 pushed (c8f7827..1c5a762), 2 files, +70/−11
→ `gh pr edit 40 --body-file …` ALLOWED at runtime via the owner-added
  gh/rtk-gh allows → "ok edited #40" — first live positive observation
  of a role allow (a live deny was observed earlier the same day)
→ PR read-back: OPEN, still draft, 7811-char body; no `gh pr ready` run
→ subagent toolset observation: no github-com_* MCP tools in the Git
  Manager's toolset — the MCP-exposure caveat is confirmed live
```

Project-scoped calls use `location[directory]`; unscoped calls default to the
operator's home directory and miss project config. `git diff --check`, a
repository-wide link check and `go test ./...` were also run (see the PR).

## AC-01 – AC-07 status (honest)

| AC | Status | Evidence / gap |
| --- | --- | --- |
| AC-01 | drafted, review pending | Reuse/Adapt/Build/Drop above; #39/#32/#30 preserved; **not independently reviewed**. |
| AC-02 | demonstrated (discovery) / configured (practical use pending) | 10 skills pinned, attributed, adapted, discovered on v2.4.1; no plugin; **practical use in a pilot not exercised**. |
| AC-03 | demonstrated (discovery + publication delegations) / configured (broader delegation pending) | 6 functional V2 agents, modes + permissions verified; four delegation rounds exercised (one blocked-diagnosed, three successful Git Manager publications incl. the gh PR handover, 2026-12-03); **broader delegation exercise in a pilot not done**. |
| AC-04 | configured + partially demonstrated | Merged rules + effective table captured; per-tool MCP denies; live runtime deny **and** a live allow observed 2026-12-03 (RTK interaction); `gh` and `go test/build/vet` rewrites probe-verified and mirrored (`gofmt` not rewritten; `go vet`/`gofmt` implementer-only); **designed negative case and human authority not exercised**; instruction-level limits labelled. |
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
naming conventions; the built-in `explore` agent's read-only behaviour is
OpenCode's, not enforced by project-local permission rules; the RTK rewrite
audit beyond the mirrored git/gh/go set stays open.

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
