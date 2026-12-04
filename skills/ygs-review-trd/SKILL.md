---
name: ygs-review-trd
description: "Use when a TRD has just been created, to review it for architectural soundness, testability, operational readiness, and risk."
---

# Review TRD

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md` — you own the review quality.

## Step 1: Find the TRD

If the user specified a file, read it. Otherwise:

Read `~/.claude/skills/you-got-skills/skills/shared/docs-discovery.md`. Use it to locate the TRD and linked PRD.

Read `~/.claude/skills/you-got-skills/templates/trd.md` and `~/.claude/skills/you-got-skills/templates/design-doc.md` as structural references for completeness checking.

## Step 2: Alignment check

- Does the design satisfy all P0 requirements from the PRD?
- Are any P0 requirements unaddressed or deferred without justification?
- Does the design introduce scope not in the PRD?

## Step 3: Architecture review

### Proportionality
- Is complexity justified by the problem? (Over-engineering without data?)
- Could a simpler approach satisfy the same requirements?
- Is abstraction warranted or premature? (Multiple consumers, or just one?)

### Design principles
Read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md`. Rate each architectural finding P1, P2 or P3 on that scale; P1 covers security, data integrity and backwards-compat violations.

### Testability
- Can components be tested with real implementations (not mocks of internal code)?
- Are boundaries clean enough for dependency injection?
- Is stateful logic behind interfaces?
- Can the system be tested end-to-end without external paid services?

### Operational readiness
- Observability: logging, metrics, tracing for key operations?
- Failure modes: what happens when each component fails?
- Capacity: where does it break under 10x load?
- Rollback: can this be reversed without data loss?

### NFR traceability

Read `~/.claude/skills/you-got-skills/skills/shared/nfr-checklist.md`. For each NFR category in the linked PRD:

- Is there a named component, module, or design decision in the TRD that satisfies it?
- If the PRD NFR was vague ("must be fast"), does the TRD make it concrete and measurable?
- Are NFRs absent from the PRD but required by the design called out explicitly as TRD-level additions?

A TRD that cannot map each PRD NFR to a design decision is architecturally incomplete — it may describe a working system that does not satisfy its requirements.

## Step 4: Risk assessment

- Single points of failure?
- Data migration risks?
- Dependencies on external services without fallback?
- Deployment ordering constraints?

## Step 5: EARS traceability

The TRD should close the loop opened by the PRD's EARS requirements. For each P0/P1 requirement in the PRD:
- Is there a named component or module in the TRD that satisfies it?
- If the requirement is event-driven (When), does the design show what handles that event?
- If the requirement has an unwanted-behaviour counterpart (If/Then), does the design address the failure mode?

Missing traceability means the TRD may be architecturally complete but functionally incomplete — it doesn't prove the system will satisfy the requirements it was written to implement.

Read `~/.claude/skills/you-got-skills/skills/shared/ears-patterns.md`.

## Step 6: Report

- **Strengths** — Solid design choices
- **P1** — Blockers (blocks approval)
- **P2** — Strong recommendations
- **P3** — Suggestions
- **Questions** — Ambiguities needing resolution
- **Recommendation** — Approve / Revise / Rethink

Report **DONE** or **DONE_WITH_CONCERNS**.
