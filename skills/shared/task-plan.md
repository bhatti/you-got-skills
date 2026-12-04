# Task Plan Format

A plan is the todo list and the contract. Each step is small enough that if it goes wrong you redo one step, not the task.

## Structure

```
Goal: <one sentence, observable outcome>
Out of scope: <what must NOT change: files, behavior, APIs, formatting-only edits>
Acceptance: <the criteria, each checkable by a command or a visible behavior>

Step 1: <what> | files: <paths> | test first: <the failing test> | verify: <command and expected result>
Step 2: ...
```

## Rules

- 3 to 7 steps, ordered so the system builds and the suite is green after every step.
- Every step names its test (written first, see `tdd-loop.md`) and a verification command with its expected output.
- **Spec lockdown:** Out of scope is mandatory. List the collateral changes an agent might be tempted to make (refactors, renames, dependency bumps, reformatting, quality bar or threshold changes). Anything not in the plan is a deviation to log and justify, not to slip in.
- Name decision points: where the approach may change depending on what the code shows, and what evidence decides.
- Name the risks: high-risk or long-stable files the plan touches, and why that is needed.
- Reuse first: for each new helper, state the existing code searched and why it does not fit.
- The quality bar never moves to make a step pass: no loosened assertions, skipped tests or relaxed thresholds (`gate-integrity.md`).

## Execution

Execute step by step. After each step: run its verification command, record the result, and only then start the next. When a step fails twice, stop and re-plan; do not push through. Log every deviation with the reason. Report each claim of completion with its command output (`verification-gate.md`).
