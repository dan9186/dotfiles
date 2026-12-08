---
name: session-insights
description: 'Analyzes past agent sessions and usage for recurring friction and repeated actions, then recommends evidence-backed instruction, skill, configuration, or workflow improvements. Use when asked to analyze my sessions, review my Copilot usage for improvements, find recurring agent issues, or identify skills that would make repeated work easier.'
---

# Session Insights

<Purpose>
Review session history for actionable improvements and present findings the user can address one
at a time. Research and recommendations do not authorize changes.
</Purpose>

<Constraints>
- Default to all accessible local history and the most recent 90 days of remote history, across
  personal, work, and non-repository sessions. Respect an explicitly requested different scope;
  never search outside the approved boundaries.
- Minimize sensitive details in queries, artifacts, and responses. Do not copy secrets or
  unnecessary personal or work content into findings. Never export, publish, share, or write
  transcripts to an external service.
- Use only history and usage capabilities available to the current agent. Report unavailable
  sources and partial coverage; never claim an exhaustive review or invent access.
- Do not edit instructions, skills, configuration, or repositories during the analysis. Retain
  runtime model and effort defaults.
</Constraints>

<TriggerPhrases>
- "Analyze my sessions for recurring issues or improvements."
- "Review my Copilot usage for ways to improve instructions or skills."
- "What repeated agent actions could a skill or workflow make easier?"
</TriggerPhrases>

<Workflow>
<Step1>
Establish scope and access. Apply the default history boundaries unless the user specifies
different ones. Confirm any exclusions or constraints needed to avoid accessing unintended
sources. Use the current agent's available history search and usage tools; in Copilot, use
`session_store_sql` when available. Do not assume Claude or another host has that tool.

Query local and remote sources separately when possible. Keep remote queries time-bounded;
start narrowly and expand only within the approved window. Record sources, date coverage,
missing records, and any limits or errors. Attribute returned rows to their actual source where
available. If requested history is unavailable, proceed with available sources and disclose the gap.
</Step1>

<Step2>
Inventory available session metadata within scope, then inspect representative turns,
checkpoints, tool outcomes, and usage data for candidate patterns. Distinguish separate sessions
from repeated mentions or sub-agent calls in one session. Deduplicate local and remote records
only when identifiers or other evidence reliably match; disclose uncertain overlap and sampling.

Treat tool failure counts and usage aggregates as signals for investigation, not proof of wasted
effort, root cause, or model behavior. Session/model usage rows can span the whole session even
when selected by a recent timestamp; do not present them as usage within the filter window.
</Step2>

<Step3>
For each candidate, examine evidence from distinct sessions and check whether it remains relevant
now. Compare it with current instructions, existing skills, and available capability documentation.
Check whether an existing skill was actually invoked before proposing a new one or claiming it was
missed. Exclude stale or unverified problems; distinguish a currently supported latent risk from an
observed failure. Do not assume an issue affects every Auto-selected model or both agents.

Prefer an existing instruction, skill, configuration, or workflow when it already addresses the
need. Identify a genuine gap before recommending a change; if none is supported, say so.
</Step3>

<Step4>
Present a prioritized list grouped by category with globally unique, stable numbers. For each
finding, include concise distinct-session evidence, current applicability, a suggested resolution,
and its benefit and trade-off. Report actual coverage, sampling, overlap uncertainty, and missing
sources. Store a compact findings ledger in session artifacts when needed for follow-up, without
copying sensitive content or transcripts.
</Step4>

<Step5>
Let the user select one finding at a time; do not infer execution approval from selection.
Recheck the selected finding against current sources and follow the applicable interview, plan,
review, and approval workflow. Use `staged-remediation` when its contract applies; otherwise use
the normal change workflow. Invoke other relevant skills as required.

After each round, reprint the complete globally numbered list, marking resolved items and retaining
unresolved items unchanged. Keep verification and user-commit status distinct. Stop for the
user's review and commit before beginning another unrelated round; do not stage, commit, or push.
</Step5>
</Workflow>

<OutputContract>
- Provide actionable findings with evidence and current relevance, or explicitly report that no
  supported improvement was found.
- Identify data limitations and avoid presenting usage totals as causal conclusions.
- Preserve finding numbers and status across follow-ups; report blocked or unverified work honestly.
</OutputContract>

<UpdateProtocol>
If asked to change this skill's conventions, show the exact proposed text, classify it as required
or conditional, and wait for explicit confirmation; approval of a reviewed plan containing that
text satisfies this confirmation. Edit only the source
`agents/skills/session-insights/SKILL.md`, not its installed link. Remind the user to commit from
the dotfiles repository and run `skills-sync` in their shell.
</UpdateProtocol>
