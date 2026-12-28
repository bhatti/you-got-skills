---
name: ygs-code-review
description: "Use when about to commit or working on a PR branch when the diff needs a code review for bugs and testing gaps. Best with reasoning model (Opus-class)."
---

# Code Review

Read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md`. It sets the stance, the P1/P2/P3 scale, the finding format and the verdict.
Read `~/.claude/skills/you-got-skills/skills/shared/review-intent.md`. Establish intent before judging code.
Read `~/.claude/skills/you-got-skills/skills/shared/review-feedback-loop.md`. Apply the knowledge base for the changed paths.
Read `~/.claude/skills/you-got-skills/skills/shared/functional-design.md`. Immutability, state machines, invalid-state prevention (Pass 2).
Read `~/.claude/skills/you-got-skills/skills/shared/testing-discipline.md`. Testing rules (Step 5).
Read `~/.claude/skills/you-got-skills/skills/shared/gate-integrity.md`. Does any hunk weaken its own proof? Report hits as ASK.
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Root cause, boundary and behavior-test rules.
Detailed principles: `references/code-quality.md` (cognitive load, deep modules, tidying, testing).

This skill reviews your own or a local branch's diff. It never posts anything; it writes `reports/review.md`.

## Step 1: Get the diff and intent

Follow the diff protocol in the scaffold, pin the base and head commits, and read each changed file in full with its surroundings. Follow `review-intent.md`: what is this change for, and does it meet the ticket's acceptance criteria?

## Step 2: Pass 0, is the approach right?

- Root cause or symptom? Is there a materially simpler way? Was this change needed at all?
- Does it conflict with how the system actually works (read the surrounding code)?
- Is the scope proportional: files touched, risk of those files, abstractions without a second consumer?

A wrong approach is the first finding; stop line-level review of code that should not exist.

## Step 3: Pass 1, correctness and architecture

- **Architecture:** new circular dependency, dependency in the wrong direction (domain importing infrastructure), a pattern with no precedent, an abstraction for one consumer
- **Correctness:** logic, off-by-one, null handling, enum values traced through all consumers
- **Security:** injection, SSRF, path traversal, hardcoded secrets, debug logs leaking data
- **Data loss and partial failure:** destructive operations, missing transactions, half-succeeded operations leaving inconsistent state
- **Races:** check-then-act, find-or-create without a lock, concurrent access at scale
- **Error swallowing:** empty catch, ignored returns, silent failures
- **Scale:** unbounded allocation, N+1, behavior at millions of requests or records
Read `~/.claude/skills/you-got-skills/skills/shared/review-env-matrix.md`. Check the deployment modes each changed behavior reaches.
Read `~/.claude/skills/you-got-skills/skills/shared/ai-failure-modes.md`. Apply all eight patterns.

## Step 4: Pass 2, design and maintainability

Testability without mocking internal code; tests that call real methods and assert on data; sum types and parse-don't-validate at boundaries (no `any`/`interface{}` where a type is feasible); naming; simplicity; duplication of existing code; dead code; unrelated changes; error handling with context and no interpolation in log messages.
Read `~/.claude/skills/you-got-skills/skills/shared/design-principles.md`. Apply SOLID, deep modules and the five readability sub-dimensions to changed functions.

## Step 5: Testing discipline and proof

Follow `testing-discipline.md`. For each new or changed test that guards the main behavior, prove it can fail: invert one condition in the code under test, run the test, restore and `diff` against the copy. A test that survives the mutation is a finding that names the missing case. Run the tests and record the counts.

Then apply `review-proof.md` to every candidate finding: reproduce or quote it, steelman the author, drop or downgrade to a Question what you cannot prove. Keep a claim ledger.

## Step 6: Metrics, fixes, report

Read `~/.claude/skills/you-got-skills/skills/shared/design-metrics-table.md`. Emit its canonical table using values gathered in Pass 1 and Pass 2.

Mechanical issues (typos, unused imports, formatting): fix them if the user asked for fixes, otherwise note them as auto-fixable. Judgment calls (architecture, naming, approach): present the concern with `file:line` and an alternative, mark it ASK, and do not auto-fix.

Write `reports/review.md` in the scaffold's finding format, most severe first, followed by the claim ledger, then print it. Report **DONE** or **DONE_WITH_CONCERNS**.

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "I'm confident enough to skip Pass 0" | Confidence correlates poorly with correctness. If the approach is wrong, line-level issues are irrelevant. |
| "The existing code does it this way so it must be right" | Existing patterns can be wrong. Check whether this change spreads one. |
| "I can't find an obvious bug, so the code is good" | Check the architecture, testability and error paths before saying so. |
| "I'll flag it just in case" | A finding you cannot prove is a Question or nothing; padding costs the reviewer's trust. |
