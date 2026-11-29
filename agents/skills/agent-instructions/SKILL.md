---
name: agent-instructions
description: 'Creates or updates an AGENTS.md file for the current repository, or converts existing agent/copilot instruction files into AGENTS.md. Use when asked to "add agent instructions", "create an AGENTS.md", "set up agent context", "convert copilot instructions to AGENTS.md", "generate agent instructions", "initialize agent context for this repo", or "convert my instruction file". Analyzes the codebase thoroughly and writes concise, permanent instructions that help a cloud agent understand the repo at a glance: what it does, languages/frameworks, how to build and validate, and key layout/architecture facts.'
lastReviewed: "2026-09-29"
---

# Agent Instructions Skill

<Purpose>
Produce and maintain a concise, durable `AGENTS.md` that captures repository reality for coding agents — the permanent context file that helps any AI coding agent orient quickly and work efficiently in a repository.
</Purpose>

<Scope>
- Applies when creating, updating, or converting agent instruction files into `AGENTS.md`.
- Prioritizes stable codebase context over task-specific guidance.
- Any time this skill touches an `AGENTS.md` (create, convert, update, or review), the whole file
  must be brought into alignment with this skill, including sections outside the requested change.
</Scope>

<StructureContract>
- Keep instructions explicit, imperative, and short.
- Use fixed section ordering for predictable outputs.
- Resolve source conflicts with the user before writing.
</StructureContract>

<TriggerPhrases>
- User asks to create or update `AGENTS.md`
- User wants to convert an existing instruction file (`.github/copilot-instructions.md`, `CLAUDE.md`, `.cursorrules`, etc.) into `AGENTS.md`
- User wants to initialize agent context for a repository
- User asks to "add agent instructions" or "set up agent context"
- User wants to improve agent quality by providing standing codebase context
</TriggerPhrases>

<Constraints>
- **Length**: The finished file must fit within **two printed pages** — roughly 80–120 lines. Be ruthless about brevity. Every sentence must earn its place.
- **Not task-specific**: Do not include instructions about a current bug, feature, or PR. The file describes the codebase permanently, not a transient task.
- **No duplication of tool output**: Never reproduce what `--help`, `make help`, or a schema already provides authoritatively. Reference the command instead.
- **Structured sections**: Keep the `# Agent Instructions` H1, then wrap every section in PascalCase
  pseudo-XML tags (e.g. `<Overview>`…`</Overview>`) instead of `##` headers. Don't use frontmatter.
  Markdown lists, tables, and fenced code are still fine inside tags.
</Constraints>

<ResearchPhase>
Before writing a single line, gather the following. **Take your time here** — thorough research produces dramatically better instructions.

<RepoOverview>
Understand what the repo does.

- Read `README.md` (purpose, audience, key features)
- Read any top-level docs (`docs/`, `CONTRIBUTING.md`, `ARCHITECTURE.md`) if present
- Scan entry points (`main.*`, `cmd/`, `app/`, `src/index.*`, `lib/`) to confirm the README matches reality
</RepoOverview>

<TechStack>
Identify languages, frameworks, and tooling.

- Check for: `go.mod`, `package.json`, `Cargo.toml`, `pyproject.toml`/`setup.py`, `Gemfile`, `pom.xml`, `build.gradle`
- Note key frameworks, major libraries, and runtime versions where specified
- Identify infrastructure tooling: Docker, Terraform, Helm, etc.

**Go version handling**: When a `go.mod` is present, do not blindly surface the declared Go version
as the target in the generated file. First scan for an explicit reason for the pin — check CI
workflow files, `README`, `CONTRIBUTING`, `Makefile`, and any build constraint comments.
- If a clear reason is found (e.g., required by a provider SDK, platform limitation, build
  constraint), document the specific version **and the reason** in the Tech Stack section.
- If no clear reason is found, ask the user: "Your `go.mod` declares Go `<version>`. Is there a
  specific reason to target this version, or should I use latest?" If the user confirms no reason,
  document **"latest Go"** in the Tech Stack section. If the user provides a reason, document the
  specific version and note the reason.
</TechStack>

<BuildWorkflow>
Map the build and validation workflow.

- Look for `Makefile`, `Taskfile`, `justfile`, `.github/workflows/`, `scripts/`
- Identify the commands used in CI for: building, testing, linting, formatting
- Note any required env vars or one-time setup steps documented in the README or CONTRIBUTING

**Database testing**: When discovering test patterns that involve databases, never suggest running
tests directly against a live or production database. If the codebase has integration or
data-dependent tests that require real data, the correct workflow is:
1. Restore a snapshot/dump of the live database to a local database instance
2. Run tests against that local copy only

Document this workflow in the generated `AGENTS.md` under **Build & Validate** only when the
codebase has tests that actually touch a database. Do not include this section for projects without
database-touching tests.
</BuildWorkflow>

<Layout>
Map the layout and architecture.

- Note top-level directory purposes (a single sentence each is enough)
- Identify where the main entry points live
- Note any non-obvious conventions: generated code directories, vendored code, monorepo structure
- Identify where configuration lives (env files, config packages, infrastructure definitions)
- Note where tests live and how they are organized (unit vs integration, co-located vs separate)
</Layout>

<ExistingAIContext>
Check for existing AI context files. Other AI tools often have their own context files that may already contain accurate, well-considered descriptions of the codebase. **Read all of these before writing** — they are high-signal sources and should be mined heavily. When the user asks to convert one of these files, it becomes the primary source. If `AGENTS.md` already exists in the repo, treat it as the primary source and update it rather than recreating it from scratch.

| File | Tool | What it typically contains |
|------|------|---------------------------|
| `CLAUDE.md` | Anthropic Claude | Architecture, conventions, build commands, gotchas |
| `AGENTS.md` | OpenAI Codex / custom agents | Agent-specific workflow instructions |
| `GEMINI.md` | Google Gemini | Repo context and task guidance |
| `.cursor/rules` or `.cursorrules` | Cursor | Coding style, conventions, file structure |
| `.github/copilot-instructions.md` | GitHub Copilot | Repo instructions to consolidate into AGENTS.md |

For each file found: extract facts about purpose, tech stack, conventions, build steps, and architecture. Prefer information from these files over your own inference — they were written by someone who knows the repo.

When updating or converting, identify maintenance and update guidance in `AGENTS.md` and the
converted sources. Consolidate equivalent guidance into the required repository `<UpdateProtocol>`,
preserving distinct applicable rules without duplication.

Where sources conflict: **stop and surface each conflict to the user before writing**. Present the differing values, which files they came from, and ask the user which one is correct. Do not resolve conflicts by assumption.
</ExistingAIContext>

<RepositoryInterview>
Treat repository evidence as the primary source. If that research still leaves a durable,
high-impact fact unknown, ask focused questions before writing. Prioritize the repository's
purpose and audience, ownership or service boundaries, non-obvious operating constraints, and
how maintainers should validate changes.

Do not run a minimum-question stakeholder interview for a well-documented repository or to resolve
low-impact implementation details. Use the `document-interview` workflow only when the user also
requests a stakeholder-defined policy, standard, playbook, or other organizational document.
</RepositoryInterview>
</ResearchPhase>

<AlignmentPass>
Treat source content (existing `AGENTS.md`, converted files) as facts to mine, never as final text.
Before writing, audit every line against this skill and rewrite anything non-conforming:

- Structure: pseudo-XML tags, required sections present and in `<OutputSpec>` order, optional
  sections only when justified.
- Constraints: length, task-specific content, and duplicated `--help`/schema output.
- Tech Stack: runtime versions verified against `<TechStack>` rules (e.g. Go version pin reasoning).
- Build & Validate: commands match CI and the language instruction files' validation order, with
  the database-snapshot workflow only when applicable.
- Key Conventions: 3–8 imperative, one-to-two-line bullets. Tone and style follow `<ToneAndStyle>`.
- Update Protocol: include the required directive from `<OutputSpec>` and consolidate equivalent
  maintenance and update guidance from existing `AGENTS.md` and converted sources into it.
- Facts: re-verify stale claims against the code (versions, paths, packages that no longer exist).
</AlignmentPass>

<OutputSpec>
<RequiredSections>
Required sections, in order:

```markdown
# Agent Instructions

<Overview>
One to three sentences: what this project does and who uses it.
</Overview>

<TechStack>
Bullet list: language(s) + version, primary framework(s), key libraries, infra tooling.
</TechStack>

<BuildValidate>
Shell commands only — no prose duplication of what `--help` says.
Format each step as a fenced code block with the shell command.
</BuildValidate>

<RepositoryLayout>
Short table or bullet list mapping top-level directories to their purpose.
Only list directories that are non-obvious. Skip `README.md`, `LICENSE`, etc.
</RepositoryLayout>

<ArchitectureNotes>
A few sentences or bullets on non-obvious design decisions, patterns, or constraints
an agent should know before making changes. Examples:
- "All database queries go through the repository layer in internal/store/"
- "Proto definitions live in api/; generated code in gen/ — never edit gen/ directly"
- "Config is loaded once at startup from environment variables; no config files at runtime"
</ArchitectureNotes>

<KeyConventions>
Bullet list of 3–8 hard rules or patterns the agent must follow.
Focus on things that are easy to get wrong and costly to fix.
</KeyConventions>

<UpdateProtocol>
When changes or conversations suggest durable repository-wide facts or conventions, propose the
exact addition, update, or removal. Classify proposed conventions as hard rules or guidelines.
Wait for explicit approval before editing this file, and remove stale guidance only within the
approved scope.
</UpdateProtocol>
```
</RequiredSections>

<OptionalSections>
Include only if genuinely useful.

```markdown
<ExternalDependencies>
Services, APIs, or credentials an agent needs to know about (not secrets — just names/roles).
</ExternalDependencies>

<KnownLandmines>
Specific files, directories, or patterns to avoid touching or to treat with extra care.
</KnownLandmines>
```
</OptionalSections>

<ToneAndStyle>
<Rules>
- Write for a capable software engineer reading for the first time, not a beginner
- Use imperative voice for conventions: "Always wrap errors", not "Errors should be wrapped"
- Prefer concrete examples over abstract descriptions when space allows
- Use backticks for all file paths, commands, directory names, and symbol names
- Keep each bullet to one line where possible; two lines maximum
</Rules>
</ToneAndStyle>
</OutputSpec>

<UpdateProtocol>
If at any point the user says something like:
- "every AGENTS.md should have a X section"
- "add Y to the required sections"
- "we should always include Z"

**Do not update `SKILL.md` immediately.** Instead:

1. Acknowledge the suggestion
2. Propose the addition: show exactly what it would look like in `SKILL.md`
3. Note whether it should be required or optional (and if optional, the qualifying condition)
4. Wait for explicit confirmation before modifying
5. After confirmation, update `SKILL.md` at `~/dotfiles/agents/skills/agent-instructions/SKILL.md`
6. Tell the user to commit the change to `~/dotfiles` and run `skills-sync` to persist it
</UpdateProtocol>

<OutputContract>
1. Write the file to `AGENTS.md` at the repository root (create it if it does not exist)
2. If `.github/copilot-instructions.md` was the source of a conversion, delete it automatically after writing `AGENTS.md`. For any other converted instruction file, note which file was converted and offer to delete or archive it.
3. When updating or converting, summarize both the content changes and every alignment fix from
   `<AlignmentPass>` (structure, versions, conventions, removed or stale facts).
4. Tell the user: length (line count), what was included, and any gaps you could not fill due to missing documentation
</OutputContract>
