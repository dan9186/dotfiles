---
name: create-skill
description: 'Create new Agent Skills for GitHub Copilot CLI and Claude Code, or audit a selected skill against current instructions and supported capabilities. Use when asked to "create a skill", "make a new skill", "scaffold a skill", "audit this skill contract", or "check this skill against my current instructions". Generates SKILL.md files with proper frontmatter, directory structure, and optional resources; proposes scoped contract fixes before editing.'
---

# Create Skill

A meta-skill for creating new Agent Skills. Use this skill when you need to scaffold a new skill folder, generate a SKILL.md file, or help users understand the Agent Skills specification.

<TriggerPhrases>
- User asks to "create a skill", "make a new skill", or "scaffold a skill"
- User wants to add a specialized capability to their agent setup (GitHub Copilot CLI or Claude Code)
- User needs help structuring a skill with bundled resources
- User wants to duplicate this template as a starting point
- User asks to audit a selected skill's contract or check it against current instructions
</TriggerPhrases>

<Prerequisites>
- Understanding of what the skill should accomplish
- A clear, keyword-rich description of capabilities and triggers
- Knowledge of any bundled resources needed (scripts, references, assets, templates)
</Prerequisites>

<ClarifyingTheSkillContract>
When the prompt does not establish the skill's behavior, trigger phrases, output contract, or
required integrations, ask focused questions before scaffolding. Infer routine implementation
details from existing skills and do not interview the user about them.

Use the full `document-interview` workflow only if the requested skill itself produces a
stakeholder-defined policy, standard, playbook, or other durable organizational document.
</ClarifyingTheSkillContract>

<ContractAudit>
Before creating, updating, or reviewing a selected skill, compare its triggers, inputs,
outputs, execution boundaries, and integrations with applicable instructions and the
current agent's supported capabilities.

- Separate research/planning from approved mutations. Do not treat a skill invocation
  or a written plan as execution approval, or add redundant approval gates.
- Preserve runtime model/effort defaults unless an explicit supported override applies;
  do not claim prompt text changes settings or prescribe unsupported tool/model names.
- For repo-changing skills, define the initial-state/freshness policy, owned paths,
  validation and cleanup policy, and safe interruption/resume behavior before execution.
- Identify intentional permission/publication/validation exceptions explicitly.
  Distinguish normal code approval, explicitly scoped mechanical fleet publication,
  private-draft review surfaces, and separate promotion. Surface conflicts for confirmation
  rather than silently discarding the exception or extending it to another workflow.
- Match the current agent's tool capabilities without hardcoding another agent's tool.
  Mark unsupported or unverified capabilities as limitations, not promises.
- Keep the audit scoped to the selected skill. Preserve imported formatting and avoid
  rewriting unrelated skills or global instructions. Recognize established sibling skills
  and scoped repository-instruction maintenance rather than duplicating their responsibilities.

Report conflicts as proposed required or conditional changes with exact text.
Follow the existing update protocol before writing disputed contract changes.
For an audit-only request, return findings without scaffolding, editing, or installing a skill.
</ContractAudit>

<Workflow>
<Step0>
**Determine Destination and Check for Conflicts**

First, infer whether this is a personal or work skill from the user's prompt. Look for signals like "work skill", "personal skill", company names, work-specific tooling, or private repo context. If the prompt is ambiguous, ask before proceeding:

> "Should this be a personal skill (stored in `~/dotfiles`) or a work skill (stored in `$PRIVATE_DOTFILES`)?"

Once destination is known, check whether a skill with this name already exists. Skills may be nested under category folders, so **search recursively** — a flat `ls` will miss them:

```bash
find ~/dotfiles/agents/skills -name SKILL.md                       # personal
find $PRIVATE_DOTFILES/agents/work_skills -name SKILL.md           # work
find $PRIVATE_DOTFILES/agents/private_skills -name SKILL.md        # private
ls -la ~/.copilot/skills/ ~/.claude/skills/                         # active symlinks
```

What matters is the **leaf directory basename**, not the full path. Symlinks are created flat in `~/.copilot/skills/<skill-name>` and `~/.claude/skills/<skill-name>`, so `golang/foo` and `gws/foo` collide — the first found wins and the duplicate is skipped with a warning.

If `$PRIVATE_DOTFILES` is unset and the destination is work, stop and tell the user: the `PRIVATE_DOTFILES` environment variable is not set.

If the skill already exists anywhere, read its `SKILL.md` fully before deciding whether to update or replace it.
</Step0>

<Step0b>
**Determine Category Placement**

Skills may live directly under the source root or nested inside an organizational **category folder** (e.g. `agents/skills/golang/<skill-name>/`). Category folders are plain directories with no `SKILL.md` of their own and no wiring — they exist purely for human organization. They do **not** affect discovery: every leaf is symlinked flat into `~/.copilot/skills/` and `~/.claude/skills/`.

Enumerate existing categories — directories under the source root that contain no `SKILL.md` directly:

```bash
find ~/dotfiles/agents/skills -mindepth 1 -maxdepth 1 -type d '!' -exec test -e '{}/SKILL.md' ';' -print
```

Then **assess and propose** exactly one placement, with a one-line rationale:

| Outcome | When |
|---------|------|
| Existing category | The skill clearly belongs to the same domain as skills already in that category |
| New category | The skill has 2+ related siblings that already exist, or a related set is clearly imminent |
| No category (top level) | The skill is standalone — this is the default |

**Do not create a new category for a single skill.** One-off skills go top level; a category can be introduced later when siblings appear.

Present the recommendation and wait for explicit confirmation before creating any directory. Example:

> "I'd put this under the existing `golang/` category — it operates on Go repos like `godoc` and `go-fmt-fleet`. Sound right, or should it be top level?"
</Step0b>

<Step1>
**Create the Skill Directory**

Skills are **sourced from a versioned dotfiles repo** and **symlinked into `~/.copilot/skills/` and `~/.claude/skills/`** (for whichever agents are installed) by the `skills-sync` shell function. Never create a skill directly in either skills directory.

| Destination | Source directory |
|-------------|-----------------|
| Personal | `~/dotfiles/agents/skills/[<category>/]<skill-name>/` |
| Work | `$PRIVATE_DOTFILES/agents/work_skills/[<category>/]<skill-name>/` |
| Private | `$PRIVATE_DOTFILES/agents/private_skills/[<category>/]<skill-name>/` |

Omit the `<category>/` segment when Step0b concluded no category. Create the directory in the correct location:

```bash
# Personal, no category
mkdir ~/dotfiles/agents/skills/<skill-name>

# Personal, inside a category
mkdir -p ~/dotfiles/agents/skills/<category>/<skill-name>

# Work
mkdir -p $PRIVATE_DOTFILES/agents/work_skills/[<category>/]<skill-name>
```

After writing `SKILL.md`, tell the user to run `skills-sync` in their shell to link it into both agents' skills directories. Do not run it yourself — the agent does not have access to the shell environment where `skills-sync` is defined.
</Step1>

<Step2>
**Generate SKILL.md with Frontmatter**

Every skill requires YAML frontmatter with `name` and `description`:

```yaml
---
name: <skill-name>
description: '<What it does>. Use when <specific triggers, scenarios, keywords users might say>.'
---
```

**Frontmatter Field Requirements**

| Field | Required | Constraints |
|-------|----------|-------------|
| `name` | **Yes** | 1-64 chars, lowercase letters/numbers/hyphens only, must match folder name |
| `description` | **Yes** | 1-1024 chars, must describe WHAT it does AND WHEN to use it |
| `license` | No | License name or reference to bundled LICENSE.txt |
| `compatibility` | No | 1-500 chars, environment requirements if needed |
| `metadata` | No | Key-value pairs for additional properties |
| `allowed-tools` | No | Space-delimited list of pre-approved tools (experimental) |

**Description Best Practices**

**CRITICAL**: The `description` is the PRIMARY mechanism for automatic skill discovery. Include:

1. **WHAT** the skill does (capabilities)
2. **WHEN** to use it (triggers, scenarios, file types)
3. **Keywords** users might mention in prompts

**Good example:**

```yaml
description: 'Toolkit for testing local web applications using Playwright. Use when asked to verify frontend functionality, debug UI behavior, capture browser screenshots, or view browser console logs. Supports Chrome, Firefox, and WebKit.'
```

**Poor example:**

```yaml
description: 'Web testing helpers'
```
</Step2>

<Step3>
**Write the Skill Body**

After the frontmatter, add markdown instructions. Recommended sections:

| Section | Purpose |
|---------|---------|
| `# Title` | Brief overview |
| `<TriggerPhrases>` | Reinforces description triggers |
| `<Prerequisites>` | Required tools, dependencies |
| `<Workflow>` | Numbered steps for tasks (use nested `<StepN>` tags) |
| `<UpdateProtocol>` | Intercepts requests to change the skill's conventions and gates them behind explicit confirmation before writing |
| `<Troubleshooting>` | Common issues and solutions |
| `<References>` | Links to bundled docs |

**How to Write the Body**

The body is **instructions to an agent, not documentation for a human**. Write it accordingly:

- Use **imperative voice**: "Read the README first", not "The README should be consulted"
- Be **prescriptive**: tell the agent exactly what to do, in what order, and why constraints exist
- Prefer **concrete examples and commands** over abstract descriptions
- Front-load the most important constraints — the agent must not miss them
- Keep total body length under 150 lines; every line should change agent behavior
- **Use XML tags for all section structure — never `##` markdown headers.** Every section in the body must be wrapped in a PascalCase XML tag (e.g., `<TriggerPhrases>`, `<Constraints>`, `<Workflow>`). Nested sub-sections become nested tags.
- **Include a `<UpdateProtocol>` section** that intercepts requests to change the skill's own conventions, proposes the change explicitly, and gates writing to `SKILL.md` behind confirmation. See `<UpdateProtocolTemplate>` for the standard template.

A well-written skill body reads like a checklist written by an expert who has done the task many times and knows exactly where agents go wrong.

**Annotated Example: Complete Skill Body**

The following is a realistic skill body with inline comments explaining the intent of each part. Use it as a style reference when writing new skills.

````markdown
# My Skill Title
<!-- One sentence saying what this skill produces or accomplishes. -->

<TriggerPhrases>
<!-- Mirror the description triggers. Helps the agent confirm it picked the right skill. -->
- User asks to "do X", "create Y", or "set up Z"
- User mentions keywords: foo, bar, baz
</TriggerPhrases>

<Constraints>
<!-- List hard rules FIRST, before any workflow. The agent must internalize these before acting. -->
- **Length**: Output must be under 100 lines — trim ruthlessly
- **No duplication**: Never reproduce what `--help` or a schema already says; reference it instead
- **Format**: Plain markdown only, no frontmatter, no HTML
</Constraints>

<ResearchPhase>
<!-- If the skill involves analyzing something (a codebase, a diff, a config), describe
     what to read and why. Good research produces dramatically better output. -->
1. Read `README.md` to understand purpose and audience
2. Check `package.json` / `go.mod` / `Cargo.toml` for language and framework
3. Scan `Makefile` or `.github/workflows/` for build and test commands
</ResearchPhase>

<Workflow>
<!-- The main steps, in order. Number them. Be specific about inputs, outputs, and decisions. -->
1. Do the first thing
2. If condition X, do Y; otherwise do Z
3. Write the output to `path/to/file` (create parent dirs if needed)
</Workflow>

<OutputContract>
<!-- Describe what a correct result looks like: file written, command run, summary printed. -->
- Write the file to `<target path>`
- Tell the user: what was included, what was skipped, and why
</OutputContract>
````
</Step3>

<Step4>
**Add Optional Directories (If Needed)**

| Folder | Purpose | When to Use |
|--------|---------|-------------|
| `scripts/` | Executable code (Python, Bash, JS) | Automation that performs operations |
| `references/` | Documentation agent reads | API references, schemas, guides |
| `assets/` | Static files used AS-IS | Images, fonts, templates |
| `templates/` | Starter code agent modifies | Scaffolds to extend |
</Step4>
</Workflow>

<ExampleStructure>
```
# Personal skill, no category
~/dotfiles/agents/skills/my-skill/            ← committed to ~/dotfiles
└── SKILL.md

# Personal skill inside a category folder
~/dotfiles/agents/skills/golang/my-go-skill/  ← "golang/" has no SKILL.md of its own
└── SKILL.md

# Work skill
$PRIVATE_DOTFILES/agents/work_skills/my-skill/  ← committed to private dotfiles
└── SKILL.md

# Symlinks are always flat, regardless of source nesting
~/.copilot/skills/my-skill       → managed by skills-sync
~/.claude/skills/my-skill        → managed by skills-sync
~/.copilot/skills/my-go-skill    → managed by skills-sync
~/.claude/skills/my-go-skill     → managed by skills-sync
```
</ExampleStructure>

<QuickStart>
1. Infer personal vs. work from the prompt — ask if unclear
2. Recursively search all source dirs and both skills directories for basename conflicts
3. Assess category placement (existing / new / none), propose it, and confirm with the user
4. Create `SKILL.md` in the correct source directory:
   - Personal: `~/dotfiles/agents/skills/[<category>/]<skill-name>/SKILL.md`
   - Work: `$PRIVATE_DOTFILES/agents/work_skills/[<category>/]<skill-name>/SKILL.md`
5. Add frontmatter with `name` and `description`
6. Write the body following the annotated example above
7. Tell the user to run `skills-sync` in their shell to link it into both agents' skills directories
8. Validate against the checklist below
</QuickStart>

<ValidationChecklist>
- [ ] Folder name is lowercase with hyphens
- [ ] No other skill anywhere in the source trees shares this basename
- [ ] Category placement was assessed and confirmed with the user
- [ ] Any category folder used contains no `SKILL.md` of its own
- [ ] `name` field matches folder name exactly
- [ ] `description` is 10-1024 characters
- [ ] `description` explains WHAT and WHEN
- [ ] `description` is wrapped in single quotes
- [ ] All sections use XML tags (not `##` markdown headers)
- [ ] Body content is under 150 lines
- [ ] Bundled assets are under 5MB each
- [ ] `<UpdateProtocol>` section is present
- [ ] Contract audit covers applicable instructions, supported tools, scoped exceptions, and ownership
- [ ] Representative trigger/output scenarios preserve boundaries and expose unmet or blocked criteria
</ValidationChecklist>

<UpdateProtocolTemplate>
Include this section (adapted to the skill's domain) in every new skill body:

```markdown
<UpdateProtocol>
If at any point the user says something like:
- "we should always X"
- "add Y to the standard"
- "every [output] should have Z"

**Do not update SKILL.md immediately.** Instead:

1. Acknowledge the suggestion
2. Propose the addition: show exactly what it would look like in `SKILL.md`
3. Note whether it should be required or conditional
4. Wait for explicit confirmation before modifying
5. After confirmation, update `SKILL.md` in the skill source directory
6. Tell the user to commit the change to the appropriate dotfiles repo to persist it
</UpdateProtocol>
```

Adapt the trigger phrases and "output" noun to match the skill's domain.
</UpdateProtocolTemplate>

<ReferenceImplementations>
These skills in `~/dotfiles/agents/skills/` are good examples to read before writing a new one:

| Skill | Good reference for |
|-------|--------------------|
| `changelog` | Workflow-heavy skill: clear research phase, explicit output format, good use of constraints |
| `agent-instructions` | Analysis-then-write pattern: thorough research phase, constrained output length, required/optional sections |
| `dotfiles` | Environment-aware skill: references specific file paths and install patterns |
| `new-go-cli` | Scaffolding skill: opinionated output, links to existing patterns without duplicating them |

Read at least one reference skill before writing a new one to calibrate tone, depth, and structure.
</ReferenceImplementations>

<Troubleshooting>
| Issue | Solution |
|-------|----------|
| Skill not discovered | Improve description with more keywords and triggers |
| Validation fails on name | Ensure lowercase, no consecutive hyphens, matches folder |
| Description too short | Add capabilities, triggers, and keywords |
| Assets not found | Use relative paths from skill root |
</Troubleshooting>

<References>
- Agent Skills official spec: <https://agentskills.io/specification>
</References>
