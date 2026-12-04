# Skill adaptations (AC-02)

## Upstream pin

- **Source:** [obra/superpowers](https://github.com/obra/superpowers)
- **Release:** `v7.0.2` / immutable commit
  `22f0b463e7a5e579904dd6211a520321035526f7`
- **License:** MIT, `Copyright (c) 2025 Jesse Vincent` — see
  [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md)
- 39 upstream skill files were reviewed for the six-role workflow. Eleven
  skills were selected; **ten were installed**, one was dropped.
- **No plugin.** All files use native V2 discovery at
  `.opencode/skills/<name>/SKILL.md`; verification on `opencode v2.4.1` is in
  [WORKFLOW.md](WORKFLOW.md#verification-evidence-v241).

## Reuse / Adapt / Build / Drop (skills)

| Decision | Items |
| --- | --- |
| **Reuse** (verbatim body + compatible supporting files) | `dispatching-parallel-agents`, `test-driven-development` (+ `writing-good-tests.md`), `systematic-debugging` (+ `root-cause-tracing.md`, `defense-in-depth.md`, `condition-based-waiting.md`, `condition-based-waiting-example.ts`, `find-polluter.sh`), `verification-before-completion`, `receiving-code-review` |
| **Adapt** (targeted in-place edits) | `brainstorming` (+ `builder-check-prompt.md`), `writing-plans`, `requesting-code-review` (+ `code-reviewer.md`), `using-git-worktrees`, `finishing-a-development-branch` |
| **Build** (thin glue only) | 6 agent prompts, one delegation/report contract, this evaluation, `THIRD-PARTY-NOTICE.md`, `AGENTS.md` |
| **Drop** | `subagent-driven-development` (structural conflicts), the brainstorming `visual-companion.md` + `scripts/` server, `.superpowers/sdd/` ledger/todo machinery, model-tier wording, `HEAD~1` / plan-scoped review, local merge / force-delete, the Superpowers plugin |

## Why `subagent-driven-development` was dropped

Its conflicts are structural, not incidental, and run through the `SKILL.md`, all
four prompt templates, all seven `references/` files and all four `scripts/sdd-*`:

- **Continuous “rulings, not stalls” execution** — no human check-ins, contradicting
  required human authority and escalation.
- **Explicit model-tier selection** (“least powerful”, “most capable”, “always
  specify the model explicitly”) — contradicting operator-only model control.
- **A `.superpowers/sdd/` ledger, `scripts/sdd-*` workspace and one todo per task** —
  OpenCode V2 has no todo tool and the project forbids a bespoke ledger.

A compliant version would be a near-total rewrite, which AC-02 forbids (“do not
rewrite skills from scratch or replace them with shortened summaries merely for
convenience”). Its generic `batching.md` / `cannot-verify.md` snippets are therefore
not vendored. The fresh-context / single-writer / bounded-correction delegation
method it embodied is instead a short shared instruction:
[one delegation/report contract](WORKFLOW.md#one-delegationreport-contract).

## Mechanical edits (all selected skills)

- `superpowers:<id>` → `<id>` (plain native V2 skill IDs; load with `@<id>`,
  never a plugin namespace).
- `docs/superpowers/{plans,specs}/` → `tmp/`.
- A uniform project-adaptation header on every `SKILL.md` (license/attribution
  pointer + the project rules that override any remaining upstream wording).
- `test-driven-development/writing-good-tests.md`: `(superpowers:writing-skills)` →
  `(a project-local skill method)`.

## Governance edits (per skill, in place)

| Skill | Edit |
| --- | --- |
| `brainstorming` | Remap `writing-plans` references and the design-doc path to `tmp/`. Keep the `<HARD-GATE>` (human approval before building). Remove the Visual Companion section; replace with a “not included in this adaptation” note. |
| `writing-plans` | Remove the required external sub-skill (`subagent-driven-development` / `executing-plans`); replace execution-method menu with **Delegated** / **Direct** and strip model-tier language; keep the human plan-review gate. |
| `writing-plans` (2026-12-04) | Wording-only insertions in the preserved upstream body (the save-location bullet and both plan-complete/handoff quotes): the `tmp/` plan file is labelled local scratch (git-ignored), the authoritative versioned plan is stated to live in the GitHub issue per the plan convention in [WORKFLOW.md](WORKFLOW.md), and reviewers/delegations are handed the issue version. Reason: the 2026-12-04 restructure (scratch moved to the ignored `tmp/`) and the owner's plan convention. No other upstream content in this skill was changed. |
| `requesting-code-review` + `code-reviewer.md` | Replace `HEAD~1` and contributor-supplied SHAs with the **exact PR `base.sha` / `head.sha` from trusted GitHub PR context**. Replace `{PLAN_OR_REQUIREMENTS}` with the **original issue and its approved acceptance criteria** as the reviewer's authority. Dispatch the project-local `reviewer` agent instead of `general-purpose`. Change “before merge to main” → “before PR handover (final merge is human-only)”. |
| `using-git-worktrees` | Adaptation header states native V2 tools (`opencode.worktree_create` / `worktree_list` / `worktree_remove`) and that upstream `EnterWorktree` / `WorktreeCreate` / `/worktree` host-CLI wording is to be ignored. The human consent gate is retained. |
| `finishing-a-development-branch` | Remove the “Merge back locally” and force-delete (`git branch -D` / `git worktree remove --force`) options. Only **push + create PR** and **keep as-is** remain; discard is human-only. Keep the human integration-decision gate. Step 5, the Step 6 cleanup note and the quick-reference table were rewritten accordingly. |

## Dropped supporting resources

- `brainstorming/visual-companion.md` and `brainstorming/scripts/*` (`server.cjs`,
  `helper.js`, `frame-template.html`, `start-server.sh`, `stop-server.sh`) — a
  plugin-local HTTP/WebSocket server with host-specific launch recipes.
- All of `subagent-driven-development/*`: the `SKILL.md`, four prompt templates
  (`implementer-prompt.md`, `task-reviewer-prompt.md`, `re-review-prompt.md`),
  seven `references/` files and four `scripts/sdd-*` ledger scripts — dropped
  together with the skill.
- `brainstorming/builder-check-prompt.md` is kept (generic, no model/ledger).

## Limitations and honest notes

- `using-git-worktrees` still contains host-CLI wording in its body; the header
  overrides it rather than rewriting the skill, to honour “preserve original
  content … adapting only what is necessary” (AC-02).
- The read-only MCP allowlists use action wildcards (`github-com_get_*`,
  `github-com_list_*`, `github-com_search_*`) that assume the GitHub MCP tool naming
  convention; see [governance and evidence](WORKFLOW.md#governance-permissions-and-privacy).
- Skills are guidance, not enforced security boundaries. Discovery and the merged
  permission rules were verified; skill **practical use** during an end-to-end pilot
  was not (AC-06 incomplete).
- The upstream bodies were checked for conflicts with the pinned commit; no upstream
  file was edited in place — all changes are in this project's copies.
