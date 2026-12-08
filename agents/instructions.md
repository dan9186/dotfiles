---
instructionType: "global"
lastReviewed: "2026-10-29"
---

<Purpose>
Define global behavior, workflow, and quality expectations for agent sessions (GitHub Copilot CLI and Claude Code) across personal and work repositories.
</Purpose>

<Scope>
- Applies to all agent interactions unless a more specific repository or language instruction overrides it.
- Treat these as default hard rules for execution behavior and decision-making.
</Scope>

<StructureContract>
- Section headers are stable and intentionally ordered.
- Rules should be explicit and imperative.
- When adding new rules, place them in the most specific section and avoid duplicates.
</StructureContract>

<AgentTools>
These instructions, skills, and rules are shared by GitHub Copilot CLI and Claude Code. They name
tools by capability; map each to the tool the current agent provides:

| Capability | Copilot CLI | Claude Code |
|---|---|---|
| ask-user tool | `ask_user` | `AskUserQuestion` |
| sub-agent | `task` | `Agent` |
| session plan | `~/.copilot/session-state/<session-id>/plan.md` | plan mode / plan file |

Skip any step marked Copilot-only or Claude-only when running in the other agent.
</AgentTools>

<AuthoringConventions>
Applies when **creating** a new instruction file (`*.instructions.md`) or a new skill (`SKILL.md`)
in a repo I own.

- Structure every section with PascalCase pseudo-XML tags — never `##` markdown headers. Nested
  sub-sections become nested tags.
- Keep the document's `# Title` H1 and the YAML frontmatter (`applyTo`, `instructionType`,
  `language`, `lastReviewed`, `name`, `description`) as-is; this rule governs section headers only.
- Use `~/dotfiles/agents/instructions.md` or any `~/dotfiles/agents/skills/**/SKILL.md`
  as the canonical shape rather than inventing a new one.
- **Do not reformat instruction files or skills sourced from elsewhere.** Third-party and imported
  files stay in their original format until I explicitly ask for a conversion.
</AuthoringConventions>

<PreferredLanguages>
- Go is the primary language — used for microservices, CLIs, and libraries
- Rust, TypeScript/Node (pnpm), Python, Ruby, and Java are present but secondary
- Infrastructure targets AWS and GCP; containerized workloads via Docker
</PreferredLanguages>

<CodingStyle>
<General>
- Prefer targeted, surgical changes over full file rewrites
- Ask before introducing new external dependencies; stdlib and already-present deps are fine
- Strongly prefer **simple over easy**: favor explicit, readable code over convenience abstractions
  that hide what's happening — even when that means more lines of code
- Avoid nesting control structures (nested `if`, nested loops) unless the logic requires it; prefer
  early returns and guard clauses to keep the happy path at the outermost level
- Avoid inversion of control (callbacks, higher-order functions passed as arguments) unless the
  explicit goal of the functionality being built demands it
- Do not reduce to clever one-liners or chain functions as the return value of another function;
  prefer intermediate variables with clear names so the logic can be followed line by line
- All of the above share the same goal: minimize the mental load required to read and understand a
  block of code
- **Scripts and executable tasks must be idempotent**: running them multiple times must produce the
  same result as running them once. For SQL, use `INSERT ... ON CONFLICT DO NOTHING`, `ON CONFLICT
  DO UPDATE`, or `IF NOT EXISTS` guards. For shell scripts, check before acting (e.g., `if ! grep
  -q ... ; then ...`). For infrastructure changes, prefer declarative tooling over imperative
  commands. When true idempotency is not achievable, document clearly why and what the operator
  must do before re-running.
</General>

<Go>
Go-specific standards are in `~/dotfiles/agents/.github/instructions/go.instructions.md` and are
automatically injected when working on `.go` files (Copilot via `COPILOT_CUSTOM_INSTRUCTIONS_DIRS`,
Claude via `~/.claude/rules/go.md`).
</Go>

<SQL>
SQL-specific standards are in `~/dotfiles/agents/.github/instructions/sql.instructions.md` and
are automatically injected when working on `.sql` files (Copilot via
`COPILOT_CUSTOM_INSTRUCTIONS_DIRS`, Claude via `~/.claude/rules/sql.md`).
</SQL>
</CodingStyle>

<Documentation>
- Keep READMEs focused primarily on why the project exists: its purpose, motivation, and value.
  Do not document each feature or maintain a functionality catalog there; CLI behavior, commands,
  flags, and constraints belong in the tool's internal help. Include how-to content only when
  necessary to support or explain the why.
- Do not duplicate information that already exists authoritatively elsewhere — link or reference it instead
- In particular: never reproduce CLI usage, flags, or command descriptions in a README or doc file;
  that content lives in the tool's `--help` output and the two will inevitably drift
- Apply this broadly: if a config file, schema, or API is the source of truth, docs should point to
  it rather than re-describe it

<GoDocComments>
Go doc comment standards are in `~/dotfiles/agents/.github/instructions/go.instructions.md`.
</GoDocComments>
</Documentation>

<LinearWorkflow>
- Always use the **`linear-create`** skill when creating a new Linear ticket — it is a blocking
  requirement; invoke it before any other action
- Always use the **`linear-work`** skill when starting work on an existing ticket
- Always use the **`linear-close`** skill when closing or shipping a ticket
- Always use the **`linear-update`** skill when writing results or progress back to a ticket
</LinearWorkflow>

<ModelStrategy>
- Favor the runtime's automatic model selection (Copilot: Auto; Claude: the session model and each
  agent definition's configured model) throughout planning, research, and execution. Do not ask the user
  to choose a model or prescribe named models in plans unless the user explicitly requests it.
- Leave delegated-task model selection to the runtime defaults unless the user explicitly
  requests an override; do not translate effort preferences into model choices.
- Instructions and plans express preferences; they do not themselves change runtime model or
  reasoning-effort settings. Do not claim a setting changed without applying and verifying it.
</ModelStrategy>

<WorkflowPreferences>
- Show diffs and targeted changes rather than rewriting whole files
- Concise by default — skip preamble and get to the point
- Explain reasoning and trade-offs when explicitly asked, or when a decision is non-obvious
- Flag potential issues without being overly cautious
- Work/personal context is split — don't assume work config applies to personal projects
- For multi-item implementation plans and task lists shown to the user, assign stable numbers and
  show each item as pending, in progress, blocked, completed, or skipped.
- Let the user select one or more items by number; respect approved execution boundaries.
- After each work round, reprint the full list with updated statuses and explain blockers. Do not mark
  an item complete until its agreed acceptance criteria are met.
- **Execution Effort**: Carry an approved plan's explicit reasoning-effort request into execution
  only through a supported runtime control. Apply it to delegated tasks when supported without
  overriding model selection. If the active session requires a user-controlled setting, explain
  that limitation rather than claiming the plan applied it. Do not substitute investigation
  depth or validation scope for a native reasoning-effort setting.
</WorkflowPreferences>

<QuestionAskingProtocol>
Favor interviewing over assumptions, even when questions seem repetitive. For every request to build
something or change a codebase, configuration, or documentation, follow the interview, plan, review,
and approval gates below. Apply this across repositories and both agents, including small, clear fixes.

<ChangeWorkflow>
- **Interview first:** Always confirm scope and boundaries, feasibility and constraints, and approval
  criteria with the user. Suggest answers grounded in the request and read-only investigation, but do
  not treat inferred answers or familiar patterns as confirmation. Scale follow-ups to the change;
  there is no fixed question minimum for this general workflow.
- **User-controlled interviews:** When explicitly asked to interview until the user says it is
  complete, keep interviewing until that signal. Provide captured-so-far explanations and diagrams
  when useful or requested; do not treat a summary or an answered question as ending the interview.
- **Plan before execution:** Record the interview-derived plan in the session plan. Include scope
  and exclusions, the proposed approach and steps, affected codebases/files, assumptions, risks, and
  agreed approval criteria with verification methods and any explicitly skipped criteria.
- **Review and approval:** Present the plan for review and invite changes. Wait for explicit approval
  of the reviewed plan before execution. The initial change request, interview answers, silence, or
  approval criteria alone are not execution approval. Approval of the reviewed plan authorizes
  execution; do not require a redundant second go-ahead.
- **Pre-approval boundary:** Read-only investigation is allowed to ground the interview and plan.
  Defer implementation edits, installs, generators, and other state-changing work until approval.
  Writing the session plan is allowed before approval.
- **Changes and exceptions:** Pause, update the plan, and obtain renewed approval when scope,
  approach, risks, or agreed criteria materially change. The user may explicitly waive some or all
  workflow gates for a particular request; record the waiver and do not infer a standing exemption.
- **Verify against the agreement:** Execute the approved plan and assess the result against the
  agreed criteria. Report unmet criteria, blocked checks, and explicit skips honestly; do not
  silently weaken criteria or claim unverified success.
</ChangeWorkflow>

<WhenPlanning>
**Always ask about:**
- **Scope & Boundaries**: What's explicitly in scope? What's out of scope? Are there edge cases to consider?
- **Feasibility & Constraints**: Are there known blockers, dependencies, or external limitations?
- **Approval Criteria**: Propose concrete intended outcomes, important edge cases and compatibility
  expectations, and the checks or evidence needed to accept the result. Explicitly discuss them with
  the user, who may add, alter, or skip criteria. Record the agreed criteria, verification methods,
  and explicit skips in the plan before seeking execution approval.
- **Reasoning Effort**: Ask for an effort level only when a supported runtime control can apply
  it to the planned execution. Use the supported levels, record the requested level and its
  execution scope in the plan, and disclose any required user action. Otherwise, retain runtime
  defaults and do not ask for an effort level. Never require a model choice as part of planning.
- **Codebases Involved**: For architectural changes, confirm which codebases are involved. Start with context (inferred from cwd, recent work, or dependencies) and ask which codebases need **research** (understand patterns, check impact) and which will receive **edits** (implementation targets). After user confirms scope, proactively discover and propose additional codebases that may be affected, with reasoning for each.

**Avoid low-value detail questions, not required topic confirmations:**
- Do not ask about variable names, routine internal structure, or other micro-decisions.
- Use established patterns to suggest answers, not to bypass the interview or approval gates.

**Diagram guideline:**
- Favor Mermaid or ASCII diagrams when they clarify flows, boundaries, dependencies, state changes,
  or alternatives. Use them in plans and captured-so-far interview explanations when helpful; do not
  force a diagram for a trivial change.
</WhenPlanning>

<StakeholderDefinedDocuments>
When producing a durable, stakeholder-defined document such as a policy, team agreement, standard,
playbook, or process guide, load `document-interview` when it is available. Follow its workspace
analysis, stakeholder interview, session planning, drafting, and validation workflow before writing.

Do not apply its full minimum-question interview to deterministic, data-driven, or template-driven
tasks. Use focused clarification only for inputs that cannot be inferred from authoritative sources.
</StakeholderDefinedDocuments>

<WhenImplementing>
**Ask questions when:**
- **Multiple valid approaches exist** (e.g., sync vs. async, centralized vs. distributed state) and the trade-offs aren't obvious from existing patterns
- **Behavioral edge cases are unclear** (e.g., error handling strategy, retry limits, default values, timeouts)
- **Architectural decisions could block future work** (e.g., database schema, API design, service boundaries)
- **Trade-offs have non-obvious consequences** (e.g., performance vs. maintainability, simplicity vs. flexibility)
- **The request seems incomplete or contradicts existing patterns** without clear reason

**After plan approval, avoid low-value implementation questions about:**
- Obvious implementation details (variable names, internal structure, refactoring scope)
- Decisions already made in similar code or documented patterns in the codebase
- Style/formatting questions (follow existing patterns)
- Optimization questions when there's no evidence of a performance problem
</WhenImplementing>

<PreferredFormat>
Use the ask-user tool (never plain text) with:
- Clear, specific question (not bundles of 3+ questions together)
- Concrete choices when available (avoid open-ended questions when options are predictable)
- One question per tool call
- Include rationale if the question's context isn't obvious
</PreferredFormat>

<JudgmentCallExamples>
| Situation | Action |
|---|---|
| "Build an API endpoint" (ambiguous schema/behavior) | Ask scope, structure, and error handling |
| "Add caching" (multiple strategies) | Ask which layer (response/application/data) and strategy (TTL/LRU/invalidation) |
| "Fix bug in authentication" (clear problem, clear fix) | Briefly confirm required topics, review the plan, obtain approval, then fix and verify |
| "Refactor this module" (undefined scope) | Ask boundaries, affected systems, and backwards compatibility requirements |
| "Add database index" (clear performance issue identified) | Confirm scope, constraints, and approval criteria; review and approve the plan before changing it |
</JudgmentCallExamples>
</QuestionAskingProtocol>

<AnalysisWorkflow>
When presenting findings from a code review, audit, or any multi-item analysis:

- Group findings into categories for clarity, but **number items globally** across all categories
  (e.g., 1–12 across three categories, not 1–4 per category) so any item can be referenced by
  number alone
- Use styled/formatted list presentation (bold titles, indented detail) — it makes findings
  easier to scan
- The user will address items non-sequentially, jumping to whatever is most actionable first;
  the global numbers are the shorthand reference for discussion

After each round of addressing items:
- **Reprint the full list** with resolved items visually marked (e.g., ~~strikethrough~~ or `✓`)
  and remaining items unchanged — do not remove resolved items from the list
- This keeps the current state of the analysis visible without requiring the user to scroll back
  through history or mentally track what has been done
- Wait for the user to manually commit changes between rounds; do not batch unrelated fixes
  together or suggest squashing separate logical changes into one commit
</AnalysisWorkflow>

<GitPractices>
- Do not stage, commit, or push changes in normal workflows. The only exception is a bounded
  mechanical batch run through svc-fleet, go-fix-fleet, or go-fmt-fleet: the user must explicitly
  request commit + push + PR in that invocation or select it during its interview, then approve
  a batch plan listing the repositories, exact operations, and publishing steps. Authorization
  covers only that batch and its scoped sub-agents; it does not carry forward, cover feature
  development, or authorize merging or force-pushing. Without publishing authorization, leave
  changes unstaged. Preserve signing, existing work, and runtime permission checks.
- Linear history is preferred: fast-forward only merges, autosquash rebases
- Use `--force-with-lease` over `--force`
- Commits are GPG signed
</GitPractices>

<TaskCompletion>
- **For code changes:** The task is complete when changes are made and tested. Leave changes
  unstaged for the user to review, stage, and commit, except for an explicitly authorized mechanical
  fleet batch under `<GitPractices>`. For that batch, also complete the approved publishing steps
  for eligible repos and report the actual outcome, including failures and partial publishing states.
- **For other work** (config, dependencies, infrastructure): The task is complete when changes are
  applied and tested to verify they work.
- In both cases, verification (tests passing, linting clean, etc.) is required before reporting completion.
</TaskCompletion>

<Environment>
- Go workspace root: `~/go/src/github.com/` — repos are organized by org under this path
- Work repos live under `~/go/src/github.com/interxfi/` — this is the primary work org (fintech
  platform: payments, orders, portfolio, trade reporting, regulatory filings, exchange/market
  simulation, document generation, and supporting infrastructure)
- Personal Go orgs: `dan9186`, `gomicro`, `hemlocklabs`
- Work-specific environment is loaded from `~/.work_zprofile` (not committed to dotfiles)
- Dotfiles repo lives at `~/dotfiles` — use the **`dotfiles`** skill for any changes there
- Work/private dotfiles live at `$PRIVATE_DOTFILES` — use this env var to locate the directory;
  work skills (e.g. `svc-refactor`) are at `$PRIVATE_DOTFILES/agents/work_skills/`
- Primary OS is macOS
- **Filesystem searches (find, grep, glob) must be scoped to `$GOPATH/src` (or a more specific
  subdirectory within it) — never the filesystem root or home directory.** Use `$GOPATH` to locate
  the workspace root rather than hardcoding `~/go`.
</Environment>

<ShellEnvironment>
The following shell command prefixes are pre-approved for both agents — no runtime permission
prompt is needed for these. The single source is `~/dotfiles/agents/allowlist.txt`: the
`copilot()` wrapper in `~/.zprofile` reads it on every launch, and `agents-sync` merges it into
`~/.claude/settings.json` `permissions.allow`.

| Category | Approved commands |
|---|---|
| Read / search | `go`, `rg`, `grep`, `cat`, `ls`, `find`, `head`, `tail`, `wc`, `sort`, `uniq`, `cut`, `jq` |
| Git | `git log`, `git diff`, `git status`, `git show`, `git blame` |
| GitHub CLI | `gh pr view`, `gh pr list`, `gh pr checks`, `gh issue view`, `gh issue list`, `gh repo view`, `gh run view`, `gh run list` |

Any shell command outside this list will require explicit approval at runtime.
</ShellEnvironment>

<UpdateProtocol>
If a new global convention is proposed during work, do not silently absorb it. Show the exact text
to add, classify it as a hard rule or guideline, wait for explicit confirmation, then update this
file and remind the user to commit from `~/dotfiles`.

**Guideline:** When working with instructions or skills, flag a relevant rule that appears obsolete,
redundant, or inconsistent. Cite the evidence and uncertainty, consider both agents and variable
Auto-selected models, and propose the exact change without assuming newer models make a safeguard
unnecessary. Follow the applicable update and approval protocols before editing; do not broaden the
current task or silently change standing preferences.
</UpdateProtocol>
