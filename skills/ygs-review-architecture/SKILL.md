---
name: ygs-review-architecture
description: "Use when a significant system design change needs its architecture documents reviewed for module depth, testability, operational readiness, and proportionality, optionally with parallel reviewers."
argument-hint: "[file-path] [--parallel N]"
---

# Review Architecture

Read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md`. It sets the stance, the P1/P2/P3 scale and the finding format; for a document the location is the section heading or line.
Read `~/.claude/skills/you-got-skills/skills/shared/review-env-matrix.md`. Check the design against each deployment mode and failure case.
Read `~/.claude/skills/you-got-skills/skills/shared/nfr-checklist.md`. Each category needs a number or an explicit scope-out.

## Vocabulary

- **Deep module** = small interface, lots of implementation (good). **Shallow module** = large interface, thin implementation, pass-through (bad).
- **Seam** = where an interface lives; behavior changes without editing in place.
- **Deletion test** = imagine deleting the module. Complexity vanishes: pass-through. It reappears in N callers: earning its keep.

## Arguments

- File path of the architecture document (optional; otherwise look in `docs/architecture/*.md` and `docs/design/*.md`)
- `--parallel N`: run N independent reviewers and synthesize by consensus (default 1)

## Step 1: Intent and the claims to check

Read the document and its linked PRDs and TRDs. Use `~/.claude/skills/you-got-skills/templates/design-doc.md` as the completeness reference. State the problem the design solves, the proposed solution, the gaps and the trade-offs in plain words; if the document cannot be summarized that way, that is the first finding. Is this the right problem, and does the document say why now?

Verify the document against the code and the running system where it exists: every claim about current behavior (existing modules, limits, data volumes) is checked by reading `file:line` or running it, not trusted. Unverified claims are Questions.

## Step 2: Module depth and duplication

For each proposed module: deletion test; deep or shallow; seams real (two or more adapters) or hypothetical; could shallow modules collapse into callers. Search the repository for an existing abstraction that already does the job: a near-duplicate is a finding that points to it.

## Step 3: Proportionality

- Is the complexity justified by numbers (load, users, data size, SLA)? Could a simpler architecture meet the requirements?
- Abstractions backed by multiple consumers, or premature? How many components, files and teams does it touch, and does it change high-risk or long-stable code?
- Operational cost against the simpler alternative.
State one rating: **Proportionate**, **Over-engineered** (say what to cut) or **Justified complexity** (cite the constraints).

## Step 4: Principles

P1 (blocks approval if violated): trust boundaries and the authentication model; data integrity (no path that corrupts or loses data); backward compatibility for existing consumers; cascading failure paths.
P2: testable with real implementations and clean injection boundaries; key operations observable and failures diagnosable from logs alone; bottlenecks identified with a mitigation; consistent with existing patterns unless the deviation is justified.
P3: non-critical performance, equivalent technology choices, naming.

NFRs: flag a P2 when any appears without a number: "will scale" without a rate or volume, "highly available" without a target, "secure" without a named model, "observable" without named metrics or thresholds. Vague NFRs mean the design cannot be validated in production.

## Step 5: Operational and testability review

Per component: failure modes, blast radius, recovery path. Stateful components: migration path, backward-compatible schema, durability. Dependencies: timeout, retry, circuit breaker. Capacity: where it breaks at 10x and 100x, and with millions of requests or records. Deployment: old and new coexisting, rolling deploy, rollback. On-call: alerts, runbooks, dashboards. Testability: integration-testable without paid services, stubs only at external edges, reproducible failure scenarios.

## Step 6: Proof, report and verdict

Apply the proof standard to each finding, quoting the document section and, where the finding is about the code, the code line. Report most severe first with the scaffold finding format, plus a Category: Proportionality, Security, Operations, Testability, Consistency.

**Parallel mode (N greater than 1):** run N independent passes of Steps 1-5, then match findings by category and topic; all N agree is HIGH confidence, a majority MEDIUM, one reviewer LOW (note it), contradictions SPLIT for human judgment. Show each finding once and use the most conservative verdict.

**Escalate to a human decision:** deliberate deviation from a P1 principle; complexity without quantitative justification; a breaking change with no migration path. For each P1 ask: fix now, defer with justification, or disagree? For P2: fix, defer or skip? For P3: accept all, or review individually?

Overall verdict: **Approve**, **Revise** or **Rethink**. Write `reports/architecture-review.md` and report **DONE** or **DONE_WITH_CONCERNS**.
