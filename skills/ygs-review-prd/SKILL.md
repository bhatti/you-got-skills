---
name: ygs-review-prd
description: "Use when a PRD has just been created or received, to critique it for completeness, clarity, and feasibility."
---

# Review PRD

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md` — you own the review quality.

## Step 1: Find the PRD

If the user specified a file, read it. Otherwise:

Read `~/.claude/skills/you-got-skills/skills/shared/docs-discovery.md`. Use it to locate the PRD.

Ask the user which PRD to review if multiple exist.

## Step 2: Review against criteria

Evaluate the PRD on:

1. **Problem clarity** — Is the problem statement specific and compelling?
2. **User definition** — Is the target user well-defined (not "everyone")?
3. **Success criteria** — Are they measurable and time-bound?
4. **Requirements** — Are P0/P1/P2 clearly prioritized? Any P0 that should be P1?
5. **EARS compliance** — Do behavioral requirements use a named EARS pattern? Read `~/.claude/skills/you-got-skills/skills/shared/ears-patterns.md`.
   - Are `WHEN` (event-driven) and `WHILE` (state-driven) requirements present where expected?
   - Are `IF/THEN` (unwanted behaviour) requirements present for every MUST? Missing failure modes = incomplete.
   - Are optional features marked `WHERE`, not buried as inline conditionals?
   - Does any requirement match two patterns? If so, flag it to split.
6. **Scope** — Are non-goals explicit? Is scope creep visible?
7. **Feasibility** — Are there technical or resource blockers?
8. **Dependencies** — Are external dependencies identified?
9. **Gaps** — Missing user stories? Unasked questions?
10. **Non-functional requirements** — Read `~/.claude/skills/you-got-skills/skills/shared/nfr-checklist.md`. A PRD is incomplete if any of the following is absent AND not explicitly scoped out with justification:
    - Performance target (response time or throughput with a concrete number)
    - Reliability/SLO (availability percentage or error budget)
    - Security model (who can call this, what data is sensitive)
    - Scalability limit (expected max load before next capacity review)
    - Observability requirement (which operations must be monitored and alerted on)
    Missing NFRs at PRD stage produce vague acceptance criteria, untestable TRDs, and incidents that "nobody saw coming."

## Step 3: Report

Produce a structured review with:
- **Strengths** — What's well done
- **Issues** — Problems to fix, each rated P1 (blocks approval), P2 or P3. Read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md`. It defines the scale.
- **Questions** — Things that need answers before proceeding
- **Recommendation** — Approve / Revise / Rethink

Report **DONE** or **DONE_WITH_CONCERNS** based on findings.

**Suggest next steps:**
- If P1 issues found → suggest `/ygs-refine-prd` to resolve them before approval
- If approved → suggest `/ygs-wbs` to decompose into tasks, or `/ygs-estimate` for timeline
