---
name: implementation-decision
description: 'Produces a source-backed keep, change, or replace assessment of an implementation or proposed design against agreed behavior and constraints. Use when asked "right idea, wrong implementation", "should we accept this agent-written branch", "keep, change, or replace this implementation", or "compare implementation alternatives". Separates confirmed defects from untested risks and does not implement the recommendation.'
---

# Implementation Decision

<Purpose>
Evaluate whether a mechanism satisfies the intended behavior, not whether it resembles a favorite
pattern. Produce a bounded decision brief rather than another implementation or feature catalog.
</Purpose>

<Constraints>
- Default to read-only project research. Write only the session plan or session artifacts.
  Do not change branches, fetch, install dependencies, generate code, or start infrastructure.
- Follow applicable interview and review gates. Confirm decision criteria and research/edit
  boundaries; a recommendation or review approval never authorizes implementation.
- Separate intended requirements, actual behavior, confirmed defects, and untested risks.
  Another agent's summary is a lead, not proof.
- Preserve runtime model/effort defaults and user work. Do not stage, commit, push, publish,
  or turn an evaluation into automatic fixes.
</Constraints>

<TriggerPhrases>
- "Is this the right idea but the wrong implementation?"
- "Assess this branch: keep, change, or replace."
- "Should we accept this agent-written implementation?"
- "Compare realistic implementation alternatives."
</TriggerPhrases>

<Workflow>
<Step1>
Read the request, session plan, repository instructions, and local HEAD/worktree/index state.
Identify exact base/head revisions and any uncommitted changes included in the assessment;
do not assume an old diff or remote-tracking ref is fresh.

Confirm intended behavior, scope/exclusions, operating constraints, and decision criteria
through the ask-user tool when not already settled. Distinguish research-only repos from
potential later edit targets. If authoritative context is unclear, use the source-mapping
approach of `change-brief`; do not generate permanent repository guidance.
</Step1>

<Step2>
Trace high-impact behavior through scoped contracts, entry points, dependency definitions,
and relevant tests. Check actual resolved imports and supplied reference patterns rather than
substituting another version or library. Inspect relevant callers and compatibility surfaces.

Record sources and revisions for each material claim. Cite observations separately from user
intent. If a defect can only be established by execution, label it unverified; propose the
smallest safe check with its prerequisites instead of claiming it occurred.
Perform verification only under explicit approval where required. Do not initiate production,
external writes, or new infrastructure to strengthen a read-only review.
</Step2>

<Step3>
Describe the current mechanism and realistic alternatives, including a bounded repair when
appropriate. Do not invent alternatives solely to fill a table or propose a rewrite by default.
Compare them against agreed correctness, compatibility, complexity, operating impact,
reversibility, and migration criteria only where relevant.

Apply the repository's current context/cancellation and architectural invariants; a context
parameter alone is not proof of propagated cancellation or interruptible synchronous work.
For GitHub workflow concerns, use the existing `github-workflow-create` or
`github-workflow-update` contracts as context; do not duplicate their version/trust rules
or invoke them to perform unapproved changes.
</Step3>

<Step4>
Recommend keep, change, or replace, with evidence and the strongest counterargument.
State what would change the recommendation and which material unknowns remain. Distinguish
the validity of the goal from the validity of this implementation.

Save the brief in the session plan. Include exact assessment scope/revisions, agreed criteria,
verified findings, untested risks, comparison, recommended disposition, and open decisions.
For multi-item findings use stable global numbers under the applicable analysis convention.
Do not mark a design accepted merely because the brief is complete.
</Step4>
</Workflow>

<OutputContract>
Return the session brief location and recommended disposition with the meaningful trade-off
and supporting evidence. Name blocked checks and unresolved decisions plainly. Stop after
the assessment; implementation needs its own reviewed and approved change plan.
</OutputContract>

<UpdateProtocol>
If asked to change this skill's conventions, show exact proposed text, classify it as required
or conditional, and wait for confirmation. Edit only the source
`agents/skills/implementation-decision/SKILL.md`, not an installed link. Remind the user to
commit from dotfiles and run `skills-sync` in their shell.
</UpdateProtocol>
