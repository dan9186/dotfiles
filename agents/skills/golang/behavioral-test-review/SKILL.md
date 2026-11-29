---
name: behavioral-test-review
description: 'Reviews Go tests that fail after implementation or default changes, distinguishing real regressions from stale expectations, brittle coupling, and environment failures. Use when asked "this default changed and a test broke", "is this regression test meaningful", "rewrite this brittle test", or "should this test be removed". Recommends keep, rewrite, or remove, then makes only specifically approved behavioral test changes.'
---

# Behavioral Test Review

<Purpose>
Preserve useful regression coverage while removing accidental coupling to implementation details.
Review first; a failing test is not automatically wrong, and a green suite is not proof of value.
</Purpose>

<Constraints>
- Read the current applicable Go/testing instructions instead of copying their rules here.
  Respect the repository's framework, synchronization patterns, and validation commands.
- Follow interview, plan, review, and approval gates. Default to analysis; recommendations
  do not authorize deleting tests or editing production code.
- Do not stage, commit, push, install new dependencies, or perform broad test rewrites.
  Preserve user changes and runtime model/effort defaults.
- Never relax an assertion solely to make a test pass. State which behavior must still fail
  if the implementation regresses.
</Constraints>

<TriggerPhrases>
- "This default changed and a test broke."
- "Is this regression test meaningful, or coupled to the implementation?"
- "Rewrite this brittle test" or "should this test be removed?"
</TriggerPhrases>

<Workflow>
<Step1>
Read the failure/log, relevant test and implementation diff, current repository state,
and adjacent tests. Confirm intended behavior and compatibility constraints from code,
contracts, and the user; ask about unresolved policy instead of deciding it from an assertion.
Run a scoped reproduction only when permitted by the active workflow and safe test setup.
Distinguish supplied logs from checks actually run in this task.
</Step1>

<Step2>
Classify the failure with evidence:
- Real regression: implementation violates intended behavior; retain the detecting assertion.
- Stale expectation: a confirmed intentional behavior change invalidated the old expectation.
- Brittle coupling: the test observes an incidental value, ordering, timing, or internal shape.
- Environment/tool failure: setup, resources, dependencies, or runner failure prevents attribution.

Trace what the test protects and whether another test already covers it. Recommend keep,
rewrite, or remove, with the preserved behavioral invariant and any gap created by removal.
If implementation is defective, propose a bounded production fix separately; do not disguise
it as a test cleanup or broaden a test-only approval.
</Step2>

<Step3>
For concurrency/default changes, separate explicit-limit enforcement from default selection.
Use an explicit test limit to exercise scheduling without duplicating the production default.
Exercise omitted configuration through the real default-selection path and observe meaningful
behavior; a test that merely compares a constant to itself cannot detect a broken path.
Use existing deterministic barriers/channels or supported test helpers, not sleep-based races.
Preserve the repository's race-test semantics.

For context-related tests, trace the caller's context to the actual context-aware operation
or test double. Verify cancellation/error propagation where supported. Do not add unused
context parameters to pure functions or claim synchronous I/O becomes interruptible.
</Step3>

<Step4>
Present the recommendation and proposed focused cases, affected files, intended behavior,
acceptance checks, and explicit skips in the session plan. Obtain specific edit approval
through the normal workflow; reuse a matching approved plan without redundant approval.

After approval, change only the selected tests and approved tightly coupled implementation.
Prefer existing test files and dependencies. Retain important edge cases and use names that
state behavior. Avoid tests of constants, trivial accessors, or framework behavior.
</Step4>

<Step5>
Verify the new or retained test can detect the relevant defect where safe and practical.
Use existing evidence or a narrowly controlled check; never revert user work to recreate a
failure. Do not claim fail-before/pass-after evidence unless it was observed.

Run the smallest existing test/format/lint checks covering the approved change. Review the
diff for lost coverage, unrelated edits, and weakened assertions. Report actual outcomes
and limitations, distinguishing test quality review from live compatibility validation.
</Step5>
</Workflow>

<OutputContract>
Record a keep/rewrite/remove recommendation with source evidence, failure classification,
preserved behavior, proposed cases, and open decisions. If edits were approved, report changed
paths, regression evidence and check outcomes, leaving changes unstaged.
</OutputContract>

<UpdateProtocol>
For proposed standing changes, show exact text, classify it as required or conditional,
and wait for confirmation before editing the source
`agents/skills/golang/behavioral-test-review/SKILL.md`. Preserve unrelated conventions.
Remind the user to commit from dotfiles and run `skills-sync` in their shell.
</UpdateProtocol>
