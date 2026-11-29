---
name: change-brief
description: 'Prepares an evidence-backed change brief before implementation by identifying authoritative contracts, dependency versions, reference patterns, compatibility requirements, and research versus edit boundaries. Use when asked to "prepare a change brief", "map the context before changing this", "check related repos before planning", or "identify contracts and edge cases for this change". Saves findings and agreed acceptance criteria in the session plan without editing project files.'
---

# Change Brief

<Purpose>
Turn a change request into a compact, source-backed implementation brief in the session plan.
Use this for task-specific context; do not generate standing repository instructions.
</Purpose>

<Constraints>
- Perform read-only project research. Write only to the session plan or session artifacts.
  Do not fetch, switch branches, install dependencies, run generators, or start infrastructure.
- Follow applicable interview, planning, and approval rules. Reuse already confirmed answers;
  this skill adds a context artifact, not another approval gate or a fixed question quota.
- Never infer permission to edit a repository from permission to research it. Stop at the brief;
  implementation belongs to a separately approved execution step.
- Keep secrets, personal records, and private implementation details out of public artifacts.
  Cite source locations instead of copying large source blocks or reproducing CLI help.
- Leave model and reasoning-effort settings unchanged. Prompt text is not a runtime control.
</Constraints>

<TriggerPhrases>
- "Prepare a change brief before implementing this."
- "Check the related repos and contracts before planning."
- "Map the authoritative context and compatibility edge cases."
</TriggerPhrases>

<Workflow>
<Step1>
Establish boundaries. Read the current request, existing session plan, target repository
instructions, and local git status. Record each involved repository as research-only or an
intended edit target, with its purpose and available local revision. Do not fetch to establish
freshness: label remote freshness unverified unless current evidence establishes it.

Confirm scope, exclusions, constraints, and acceptance criteria through the ask-user tool under
the applicable workflow. Propose answers grounded in research, but distinguish proposals from
confirmed decisions. Do not ask again for decisions already confirmed in this task.
If another repository appears necessary, explain why and confirm its research/edit role before
expanding scope. If the user is unavailable, record unresolved decisions and continue only
within established read-only boundaries; do not manufacture approval.
</Step1>

<Step2>
Find the actual sources of truth. Trace the relevant entry point to its behavior, contract,
and data access. Use code intelligence or narrow searches within the confirmed scope.

- Identify where contracts are authored and where generated consumers live. Check both the
  contract and the target implementation; an existing field does not prove it is implemented.
- For dependency APIs, inspect the target's actual import and resolved dependency, including
  module replacements and vendored metadata when present. Do not substitute a similarly named
  upstream library or another checkout's version. If resolution is ambiguous, mark it blocked.
- Inspect the specific reference implementation supplied by the user before proposing a new
  mechanism. Confirm its version, calling context, and invariants fit the target.
- Verify high-impact claims from README or agent context against code. If sources disagree,
  state the discrepancy and ask about intended behavior rather than choosing silently.

Record a short source map: repository, role, file/symbol or line range, fact established, and
revision/freshness limitation. Separate verified behavior, user decisions, and open assumptions.
Stop researching when the remaining unknowns cannot materially change the proposed approach.
</Step2>

<Step3>
Build a behavioral compatibility matrix for the affected surface, not a feature catalog.
For each relevant case, record current behavior, proposed behavior, decision status, and
verification method. Use "unknown" when a source or user decision is missing.

Consider omitted versus explicit inputs, empty values, wildcard or sentinel values, create
versus update, unrelated fields that must remain editable, authorization boundaries,
pagination, retries, and older callers only where relevant. Do not decide these policies
yourself or treat an unmentioned case as approved.

Example: an omitted update field may preserve stored state while an omitted create field
selects a default. Verify each separately; do not apply one rule to both operations by analogy.
Name the established access/query pattern and invariants that implementation must preserve.
</Step3>

<Step4>
Convert the evidence into a bounded approach and acceptance criteria. Link each criterion to
a behavior and a concrete check, identifying which checks require later execution or approval.
Explicitly record criteria the user alters or skips. Include affected files/repositories,
exclusions, dependencies, risks, and a diagram only when it clarifies a meaningful boundary.

Update the existing session plan rather than replacing unrelated decisions or completed work.
Keep material unresolved choices visible and do not mark the plan ready for implementation
while they remain open. Present the plan through the active agent's normal review mechanism;
neither this brief nor its creation authorizes project edits.
</Step4>
</Workflow>

<OutputContract>
Save the brief in the session plan using these compact sections:
- Intent and boundaries: desired outcome, research-only/edit roles, and exclusions.
- Source map: authoritative contracts, actual dependency, and applicable reference patterns.
- Compatibility matrix: current/proposed behavior, confirmed/open status, and verification.
- Approach and acceptance: bounded steps, affected files, criteria, risks, and explicit skips.
- Open decisions: questions, missing evidence, and revision/freshness limitations.

Use "not applicable" for irrelevant sections rather than inventing content. Summarize the plan
location, key context corrections, and blockers without claiming tests ran or settings changed.
</OutputContract>

<UpdateProtocol>
If the user proposes a permanent change to this skill's research or brief requirements:
1. Show the exact proposed text and classify it as required or conditional.
2. Wait for explicit confirmation before modifying the skill.
3. Edit the source `agents/skills/change-brief/SKILL.md`, never an installed symlink target.
4. Remind the user to commit from the dotfiles repository and run `skills-sync` in their shell.
</UpdateProtocol>
