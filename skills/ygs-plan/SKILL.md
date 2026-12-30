---
name: ygs-plan
description: "Use when a task or design is approved and needs an ordered, verifiable implementation plan with scope lockdown, before any code is written, or an existing plan needs executing step by step."
argument-hint: "[task file, ticket, or design doc] [--execute]"
---

# Plan

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md`. You own the result.
Read `~/.claude/skills/you-got-skills/skills/shared/task-plan.md`. The plan format and the execution rules.
Read `~/.claude/skills/you-got-skills/skills/shared/tdd-loop.md`. Each step's test is written first.
Read `~/.claude/skills/you-got-skills/skills/shared/docs-discovery.md`. Find the design documents and invariants first.
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Sequence verifiable units; plan where breakage is allowed.
Read `~/.claude/skills/you-got-skills/skills/shared/prior-art.md`. Before planning a new helper, find who already solved this and what already exists.
Read `~/.claude/skills/you-got-skills/skills/shared/project-goals.md`. Order steps by goal priority; the bar is the goal's verification bar.

Use `/ygs-wbs` to break a PRD or TRD into tasks and `/ygs-brainstorm` when the approach is not decided. This skill turns one decided task into steps.

## Step 1: Ground the plan in the code

Read the task, its acceptance criteria and the design documents. Read the code the change will touch. Search for existing helpers and patterns to reuse. Challenge the premise: if the problem can be solved with configuration, a smaller edit or no code, say so before planning.

## Step 2: Write the plan

Write it in the `task-plan.md` format, including Out of scope. Save it next to the task (`tasks/in-progress/task-NNN.md` when the project uses it, otherwise `docs/plans/YYYY-MM-DD-<slug>.md`). Show it to the user and get approval before executing; for autonomous runs record the approval basis.

## Step 3: Execute (`--execute`, or after approval)

Follow the execution rules in `task-plan.md`. Run each step through the TDD loop. For independent steps in disjoint files, `/ygs-parallel` subagent mode may run them concurrently. After each step: the verification command, its output, a tick on the list, and a deviation entry for anything not in the plan.

## Step 4: Close

Run the full suite and exercise the behavior, then check each acceptance criterion against the code. Report **DONE** with the evidence, or **DONE_WITH_CONCERNS** listing deviations and unverified items.
