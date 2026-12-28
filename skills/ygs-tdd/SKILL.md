---
name: ygs-tdd
description: "Use when implementing a feature or fixing a bug and the work should be driven test-first: one failing test, minimal code, refactor on green."
argument-hint: "[behavior or bug to build test-first]"
---

# TDD

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md`. You own the result.
Read `~/.claude/skills/you-got-skills/skills/shared/testing-discipline.md`. The rules and the iron law.
Read `~/.claude/skills/you-got-skills/skills/shared/tdd-loop.md`. The loop you run.
Read `~/.claude/skills/you-got-skills/skills/shared/test-runner.md`. How to run the suite and read the result.
Read `~/.claude/skills/you-got-skills/skills/shared/verification-gate.md`. No completion claim without fresh output.
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Test behavior, not implementation.

## Step 1: Pin the behavior

Restate the behavior or bug as observable outcomes. For a bug, find or write the smallest reproduction first. If the outcome is unclear, ask one question or stop and use `/ygs-interview`.

## Step 2: List the behaviors in order

Write the ordered list from `tdd-loop.md` (wiring, main path, boundaries, errors, concurrency) as a checklist. Tick each when its test is green.

## Step 3: Run the loop

For each behavior: RED (see it fail for the right reason), GREEN (minimal code), REFACTOR (only on green). Show the failing output and the passing output for each. If code already exists for a behavior without a test, delete it and redo it test-first.

## Step 4: Prove and report

Run the mutation experiment on the tests that guard the main behavior. Run the full suite and report pass, fail and skip counts. Report **DONE** with the evidence, or **DONE_WITH_CONCERNS** with what could not be verified.

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "I know the implementation, I'll write the test after" | Tests written after verify what you typed, not what is required. Delete and redo. |
| "The test passed the first time" | Then it proves nothing yet. Make it fail first. |
| "Mocking everything is faster" | Mocks of your own code pass when the code is broken. |
