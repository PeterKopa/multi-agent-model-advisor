# Project instructions — native OpenCode V2 multi-agent workflow

This repository ships a **functional, project-local** OpenCode V2 workflow (issue
#38, second attempt). Prefer native capabilities and proven methods; keep changes
small, cohesive and verifiable.

- Six roles: `.opencode/agents/` — `orchestrator` (`mode: primary`), `planner`,
  `reviewer`, `implementer`, `tester`, `git-manager` (all `mode: subagent`);
  discovery delegates to the built-in read-only `explore` agent.
- Ten adapted Superpowers skills: `.opencode/skills/<name>/SKILL.md` (MIT, no
  plugin). Load by plain ID (`@<id>`), never a `superpowers:*` namespace.
- Workflow, evaluation, evidence and pilot runbook: `docs/workflow-v2/README.md`.
- Adaptation log and licence: `docs/workflow-v2/ADAPTATIONS.md`,
  `docs/workflow-v2/THIRD-PARTY-NOTICE.md`.

Use roles as needed, not as a mandatory sequence. One Orchestrator is
accountable per issue; the independent Reviewer, independent Tester and human
final review are never skipped.

## Shared rules (full text in docs/workflow-v2/README.md)

- The GitHub issue and its approved comments are the authoritative requirements.
  Accepted ADRs on the default branch are authoritative; ADRs in open PRs are
  proposals until human-approved and merged.
- Model, provider and variant selection is **operator-controlled**. Never set,
  override or silently fall back to a model; report unavailability and escalate.
- Human authority covers goals, material scope/architecture decisions, independent
  final review and merge. Escalate conflicts and blockers — no autonomous
  “rulings, not stalls” execution.
- No agent merge, no local merge to the base branch, no force-delete, no direct
  writes to the protected default branch. Final merge is human-only, recorded in
  the PR outside the reviewed commit.
- Git writes belong to the Git Manager; Implementers never commit, push, create
  worktrees or open PRs. One writer per path; correction loops are bounded.
- Delegate with fresh, task-specific context using the one delegation/report
  contract; reconcile coverage against the original issue, not just the plan.
- Verify before claiming completion; distinguish executed evidence from command
  strings, contributor reports and documentation. Skills are guidance, not
  enforced security boundaries.

Model assignments, credentials and personal provider settings live only in the
operator's global config — never in this repository.
