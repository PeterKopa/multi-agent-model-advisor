---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements
---

> **Project adaptation — native OpenCode V2, no plugin.** Adapted from
> Superpowers `v7.0.2` skill `requesting-code-review` (immutable commit
> `22f0b463e7a5e579904dd6211a520321035526f7`, MIT — see
> [THIRD-PARTY-NOTICE.md](../../../docs/workflow-v2/THIRD-PARTY-NOTICE.md)).
> The upstream body below is preserved with only the mechanical and governance
> edits recorded in [ADAPTATIONS.md](../../../docs/workflow-v2/ADAPTATIONS.md).
> Project rules that override any remaining upstream wording:
>
> - Load skills by plain ID with the `skill` tool (`@<id>`), never `superpowers:*`.
> - Models, providers and variants are operator-controlled; never select,
>   override or silently fall back to one.
> - Material scope, architecture decisions, conflicts and blockers escalate to
>   the human; autonomous "rulings, not stalls" execution does not apply.
> - No agent merge, no local merge to the base branch, no force-delete, no
>   direct writes to the protected default branch; integration is a human
>   decision recorded in the PR.
> - The Reviewer's authority is the original issue and its approved acceptance
>   criteria plus exact PR base/head, never a plan brief or `HEAD~1`.
> - OpenCode V2 has no todo tool; this project keeps no `.superpowers/sdd/`
>   ledger or scratch workspace. Use the versioned plan document and the PR
>   coverage record.
> - Git writes belong to the Git Manager; Implementers never commit, push,
>   create worktrees or open PRs.
> - Skills are guidance, not enforced security boundaries.
>
> **This skill:** Base/head SHAs come from trusted GitHub PR context and the reviewer's authority is the original issue, not a plan brief.
>

# Requesting Code Review

Dispatch the project-local `reviewer` agent to catch issues before they cascade. The reviewer gets precisely crafted context for evaluation — never your session's history, and never a plan brief as its authority.

**Core principle:** Review early, review often.

## When to Request Review

**Mandatory:**
- After each task in subagent-driven development
- After completing major feature
- Before PR handover (final merge is human-only)

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing complex bug

## How to Request

**1. Get the exact SHAs from trusted GitHub PR context:**
```bash
# Never HEAD~1 and never a contributor-supplied value. Read the current PR's
# base.sha and head.sha from GitHub (PR context / API) and bind evidence to
# those exact values.
BASE_SHA=<PR base.sha from GitHub PR context>
HEAD_SHA=<PR head.sha from GitHub PR context>
```

**2. Dispatch code reviewer subagent:**

Dispatch the `reviewer` agent, filling the template at [code-reviewer.md](code-reviewer.md)

**Placeholders:**
- `{DESCRIPTION}` - Brief summary of what you built
- `{ORIGINAL_ISSUE}` - The original issue and its approved acceptance criteria (the authority)
- `{BASE_SHA}` - Starting commit
- `{HEAD_SHA}` - Ending commit

**3. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if reviewer is wrong (with reasoning)

## Example

```
[Just completed Task 2: Add verification function]

You: Let me request code review before proceeding.

BASE_SHA=<PR base.sha from GitHub PR context>
HEAD_SHA=<PR head.sha from GitHub PR context>

[Dispatch code reviewer subagent]
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types
  ORIGINAL_ISSUE: #<number> and its approved acceptance criteria
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661

[Subagent returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to proceed

You: [Fix progress indicators]
[Continue to Task 3]
```

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I'll just review the diff myself instead of dispatching a reviewer" | You're the coordinator — reviewing the diff inline burns the context window you need to keep driving the work. Dispatch a reviewer subagent: the diff and the evaluation live in its context, and only the findings come back to you. |
| "The reviewer needs my whole session history to understand the change" | Hand it precisely crafted context, never your session's history. That keeps the reviewer on the work product, not your thought process. |

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback

**If reviewer wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification

See template at: [code-reviewer.md](code-reviewer.md)
