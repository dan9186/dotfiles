---
name: staged-remediation
description: 'Maintains an evidence-backed findings ledger and fixes one approved issue per review round, preserving dependencies and user-controlled commits. Use when asked to "audit existing behavior then fix one finding at a time", "work through these findings in separate PRs", "resume finding N", or "continue the next remediation round". Reprints the full globally numbered list without staging, committing, or bundling unrelated fixes.'
---

# Staged Remediation

<Purpose>
Turn a bounded audit or existing findings into individually reviewable remediation rounds.
"Staged" refers to rounds of work, not Git staging.
</Purpose>

<Constraints>
- Follow applicable interview, plan, review, and approval rules. A findings list or selection
  is not execution approval; reuse decisions and approvals already established in this task.
- Never stage, commit, push, or publish. This is feature/bug work, not a mechanical fleet
  publishing exception. Preserve unrelated files and the user's intervening commits.
- Keep global finding numbers stable across categories and rounds. Do not delete resolved
  items, renumber the list, or infer dependencies from number order.
- Audit only the agreed existing behavior. Do not turn remediation into a feature roadmap
  or fix unrelated issues opportunistically.
- Keep runtime model/effort defaults. Do not promise settings changes through plan text.
</Constraints>

<TriggerPhrases>
- "Audit existing behavior, then fix one finding per review round."
- "Fix these issues in separate PR-sized changes."
- "Resume finding 4" or "continue the next remediation round."
</TriggerPhrases>

<Workflow>
<Step1>
Read repository instructions, the session plan and prior ledger, current HEAD, worktree/index,
and available verification evidence. Confirm audit boundaries, behavior to preserve, blockers,
and acceptance criteria through the ask-user tool when not already established.

For new findings, investigate scoped code and contracts; separate reproduced defects from
unverified risks and questions about intended behavior. If an explicit vulnerability review is
requested, use the applicable security-review workflow instead of replacing it with this audit.
For an existing ledger, verify only enough to reconcile stale evidence and changed code.
</Step1>

<Step2>
Save a compact ledger in the session plan or session artifacts. For every globally numbered item,
record title, source locations, impact, evidence/reproduction status, open behavior decisions,
actual prerequisites, acceptance checks, and round status.

Use statuses such as proposed, blocked, approved, implemented, verified, and user-committed.
These are separate facts: a fix may be verified locally but not yet committed by the user.
Present the complete list grouped by category, with stable global numbers and bold titles.
Resolve dependencies explicitly; do not require earlier unrelated items to finish first.
</Step2>

<Step3>
Select only the item the user requested. If "next" is ambiguous, propose one ready item and
confirm rather than choosing an unrelated scope. Check its prerequisites and current state.
If a prerequisite is unmerged or absent, explain whether the round can safely build on the
available branch; obtain approval for that dependency boundary instead of rebasing or merging.

Review a per-round plan with intended behavior, exact scope, affected files, acceptance checks,
and explicit skips. Obtain execution approval through the normal workflow. Do not require
another go-ahead once that reviewed round is approved.
</Step3>

<Step4>
Reproduce the chosen defect where safe and relevant, then make the smallest approved fix.
Add focused tests only for behavior introduced or repaired, using existing test patterns.
Keep tightly coupled consequences consistent; if a consequence materially expands scope,
pause, update the round plan, and obtain renewed approval.

Run the smallest existing checks covering the agreement. Verify that the defect is resolved
without weakening intended behavior. Record failed, blocked, or skipped checks explicitly;
do not call an implemented but unverified change resolved.
</Step4>

<Step5>
Review the exact diff against the starting state and update the ledger with evidence and paths.
Reprint the full original list, marking verified items with a check mark or strikethrough and
leaving remaining items visible. Keep implementation/verification/commit status distinct.

Stop after this round for the user's review and commit before beginning another round.
On resume, inspect the current HEAD and affected paths to verify what the user committed;
do not infer a commit from a clean worktree or erase remaining user changes. If prior work
was changed or removed, reconcile its status and evidence before proceeding.
</Step5>
</Workflow>

<OutputContract>
- Persist the findings ledger and round plan/evidence in the session workspace.
- Report the selected item, meaningful fix, actual verification status, and unstaged changes.
- Reprint the complete globally numbered list after each remediation round, with resolved
  items marked and unresolved items intact.
- State prerequisites, missing decisions, and unmet acceptance criteria rather than hiding them.
</OutputContract>

<UpdateProtocol>
If asked to change this skill's conventions, show the exact proposed text, classify it as required
or conditional, and wait for explicit confirmation. Edit only the source
`agents/skills/staged-remediation/SKILL.md`, not its installed link. Remind the user to commit
from the dotfiles repository and run `skills-sync` in their shell.
</UpdateProtocol>
