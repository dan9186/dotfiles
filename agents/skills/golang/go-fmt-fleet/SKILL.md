---
name: go-fmt-fleet
description: 'Runs `go fmt ./...` across every Go repo in the current org directory. Leaves changes unstaged unless the user explicitly authorizes commit + push + PR and approves the complete batch plan. Produces a summary table of results. Use when asked to "fmt all repos", "run go fmt across the org", "run go fmt for my org", "run go fmt for the org", "format all services", "go fmt everything", "format all my Go repos", "I want to run go fmt", "I''d like to run go fmt", "let''s run go fmt", or any phrasing combining "go fmt" with org-level scope. Skips repos where nothing changed — no branch, no commit, no PR.'
---

# Go Fmt Fleet

Run `go fmt ./...` across every Go repo in a multi-repo org directory and produce a final table of
results. Leave changes unstaged unless publishing is explicitly authorized for the approved batch.

<TriggerPhrases>
- User asks to "run go fmt across the org" or "run go fmt for my org"
- User says "fmt all repos", "go fmt everything", or "format all services"
- User says "I'd like to run go fmt", "I want to run go fmt", or "let's run go fmt"
- Any request to apply `go fmt ./...` in bulk across a multi-repo root
</TriggerPhrases>

<Constraints>
- **Publishing is opt-in per batch** — follow the global `<GitPractices>` rule. The user must
  explicitly request commit + push + PR in this invocation or select it during the interview,
  then approve the complete batch plan. Skill invocation, action-only approval, and earlier runs
  are not publishing authorization. Otherwise use apply-only and leave changes unstaged.
- **Mechanical scope only** — authorization covers only the approved repos, `go fmt ./...`,
  preparation and publishing steps, and scoped sub-agents in this batch. It does not cover feature
  development, unrelated fixes, later batches, merging, or force-pushing.
- **Stop the affected repo on failure** — including checkout/update, formatter, signing, push, or
  PR creation failure. Report the actual state without continuing or improvising fixes.
- **Preserve signing and runtime permissions** — never bypass signing or permission checks.
- **Skip cleanly** — if `go fmt` produces no diff in a repo, do not create a branch, commit, or PR. Record it as "no changes" in the report.
- **Fixed PR title** — `chore: go fmt ./...`, identical across every repo in the batch.
- **Same publishing branch everywhere** — use one branch name in every publishing repo. If it
  already exists locally or remotely, report an error rather than reusing it or force-pushing.
- **No build/test/lint** — this is a formatting pass only. Do not run `go build`, `go test`, or any linter.
- **Autonomous execution** — use runtime sub-agent model and effort defaults unless the user
  explicitly requests a supported override. Run sub-agents in background mode, capped at 10
  concurrent. No redundant policy approval is needed; runtime permissions still apply.
</Constraints>

<Workflow>
<Step0>
**Resolve Repo List**

1. Confirm the cwd is a multi-repo root: it should contain multiple subdirectories each with a `.git` directory. If it does not, stop and tell the user.
2. Enumerate all git-repo subdirectories and filter to only those containing Go files:
   ```sh
   for d in */; do
     [ -d "$d/.git" ] || continue
     find "$d" -name '*.go' -not -path '*/vendor/*' -quit 2>/dev/null | grep -q . && echo "$d"
   done
   ```
   Repos with no `.go` files outside `vendor/` are silently omitted — they are not Go projects and this skill does not apply to them.
3. Present the resolved list (names + count) to the user before proceeding. If it looks wrong, stop and clarify.
4. Resolve the mode in Step1, then present one complete batch plan before any repo mutation:
   - Resolved repo names and count
   - Execution mode and exact per-repo operations, including default-branch preparation
   - Shared branch name and exact commit/PR messages if publishing
   - Explicit no-build/test/lint policy and dirty/existing-branch/no-change/failure rules

   Wait for explicit approval of the complete plan. An action-only approval is not publishing
   authorization. Material scope changes require renewed approval.
</Step0>

<Step1>
**Determine Execution Mode and Branch Name**

- Use an explicit commit + push + PR request from this invocation; otherwise ask via the ask-user
  tool whether to publish or apply-only, defaulting to apply-only. Without an explicit publishing
  choice, use apply-only: no staging, commit, push, or PR. Never inherit a prior choice.
- Only publishing requires a shared branch and commit/PR messages; apply-only skips those steps.
- When publishing, use the user's branch name or default to `go-fmt`. Announce it in the batch
  plan. The same branch name is used in every publishing repo.
</Step1>

<Step2>
**Fan Out via Parallel Sub-Agents**

After approval of the complete batch plan, launch one sub-agent per repo, capped at **10 concurrent**.
Publishing additionally requires the explicit choice in Step1. Approval covers only the listed
operations in the selected mode, not later batches. Preserve runtime permission checks; approval
does not disable permission prompts or require broader permissions.

Sub-agents run in **background mode** using the model and effort policy in `<Constraints>`.

Each sub-agent receives:

- Absolute repo path
- Approved operation, preparation steps, execution mode, and stop conditions
- Explicit publishing choice and approved batch-plan scope, or an explicit prohibition on staging,
  committing, pushing, and PR creation. Authority is limited to this repo's generated changes
- If publishing: branch name, commit message and PR title `chore: go fmt ./...`,
  PR body `Automated formatting pass via \`go fmt ./...\`.`
- Preserve existing work, signing, and runtime permission checks. Never stash, overwrite branches,
  force-push, or merge. Stop this repo on operation failure or if unrelated work appears; do not
  improvise fixes. In apply-only mode leave all generated changes unstaged

**Per-repo sub-agent steps:**

1. `cd` into the repo directory.
2. Check whether the working tree is dirty:
   ```sh
   git status --porcelain
   ```
   - If output is non-empty: report **"dirty"** and stop. Do not stash, checkout, run the tool, or open a PR.
   - If output is empty: continue.
   - If publishing, check for the shared branch locally and on the remote before mutations.
     If either exists, report **"branch exists"** and stop. Never reuse or overwrite it.
3. Determine the default branch:
   ```sh
   git remote show origin | grep 'HEAD branch' | awk '{print $NF}'
   ```
4. Checkout and pull the latest default branch:
   ```sh
   git checkout <default-branch>
   git pull --ff-only origin <default-branch>
   ```
   Before publishing, verify the local default-branch HEAD matches `origin/<default-branch>`.
   If it contains unpublished local commits, stop and report rather than including them or resetting.
5. Run the formatter:
   ```sh
   go fmt ./...
   ```
6. Check whether anything changed:
   ```sh
   git status --porcelain
   ```
   - Empty output: report **"no changes"** and stop. No branch, commit, push, or PR.
   - Otherwise inspect tracked and untracked changes to confirm they belong to the approved action.
   - In apply-only mode: report **"applied-unstaged"** and stop. Do not stage or publish.
7. Create a branch from the current default branch HEAD:
   ```sh
   git switch -c <branch>
   ```
8. Stage and commit:
   ```sh
   git add -- <approved-generated-paths>
   git diff --cached
   git commit -S -m "chore: go fmt ./..."
   ```
   Inspect the staged diff before committing; stop if it includes unrelated changes.
9. Push:
   ```sh
   git push -u origin <branch>
   ```
10. Open the PR:
    ```sh
    gh pr create \
      --title "chore: go fmt ./..." \
      --body "Automated formatting pass via \`go fmt ./...\`." \
      --base <default-branch> \
      --head <branch>
    ```
11. Report back: repo name, outcome (`pr-opened`, `applied-unstaged`, `no-changes`, `dirty`, or
    error), actual git state, and PR URL if applicable. Report batch-owned changes separately as
    `Yes`, `No`, or `Unknown`, supported by the observed diff or recorded staged/committed paths,
    including partial failures; use `Unknown` for skipped or unestablished results.
    Run steps sequentially and stop on the first
    failed operation. If publishing fails midway, report whether changes were staged, committed,
    or pushed; do not continue to subsequent steps.
</Step2>

<Step3>
**Aggregate and Report**

After all sub-agents complete, reconcile their change evidence, outcomes, partial publication
states, and verified PR links. Present the summary and complete table specified in
`<OutputContract>`, including when every repository reports no changes.
Report actionable failures, dirty-skip names, and partial publication states to the user.
</Step3>
</Workflow>

<UpdateProtocol>
If at any point the user proposes a new convention or behavioral change for this skill:

1. Acknowledge the suggestion.
2. Show exactly what the change would look like in this `SKILL.md`.
3. Wait for explicit confirmation before modifying the file.
4. After confirmation, update `~/dotfiles/agents/skills/golang/go-fmt-fleet/SKILL.md`.
5. Tell the user to commit the change to `~/dotfiles` and run `skills-sync` to persist it.
</UpdateProtocol>

<OutputContract>
Start user-facing result reports with a brief summary of applicable outcome counts.
Then print one alphabetically sorted table: Repository | Changes? | PR.
Include every in-scope repo, including unchanged, failed, dirty, and skipped repos.
Use Yes for evidenced batch-owned changes (even after partial failure), No for
verified absence of such changes, and Unknown when skipped or not established.
Link every known, verified batch PR, including manually created, merged, or closed
PRs; use - when no PR is recorded. Never invent links.
After the table, identify dirty skips and report actionable failures and partial publication
states, including the affected repository and actual git state. Keep detailed logs, commands,
file counts, and dependency diffs in separate evidence artifacts unless requested.
Keep operation/publication counts distinct from CI or validation; not run is not passing.
For PR-only follow-ups, reuse the batch's code-change evidence, not metadata changes.
This format does not replace approval plans or detailed internal operation records.
</OutputContract>

