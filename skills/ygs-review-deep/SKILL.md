---
name: ygs-review-deep
description: "Use when a high-risk PR or large diff needs a deep review by parallel specialists with ranked, synthesized findings."
argument-hint: "<pr-url-or-number>"
---

# Deep PR Review

Read `~/.claude/skills/you-got-skills/skills/shared/pr-metrics.md`.
Read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md`. It sets the stance, the P1/P2/P3 scale, the finding format and the verdict.
Read `~/.claude/skills/you-got-skills/skills/shared/review-intent.md`. Establish intent and check the acceptance criteria first.
Read `~/.claude/skills/you-got-skills/skills/shared/review-synthesis.md`. It governs discarding, merging and adjacent issues.
Read `~/.claude/skills/you-got-skills/skills/shared/review-feedback-loop.md`. Apply the knowledge base and record decisions.
Read `~/.claude/skills/you-got-skills/skills/shared/review-env-matrix.md`. Specialists check the deployment modes a change reaches.
Read `~/.claude/skills/you-got-skills/skills/shared/design-principles.md`. The architecture specialist uses it.
Read `~/.claude/skills/you-got-skills/skills/shared/findings-schema.md`. The shape of `findings.json`.
Read `~/.claude/skills/you-got-skills/skills/shared/design-metrics-table.md`. The canonical metrics table for the report.
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Root cause, boundary and behavior-test rules for specialists.

This skill runs specialist passes in parallel, then synthesizes. For a standard five-domain review use `ygs-review-pr`. It never posts anything.

## Phase 0: Repo-local overrides

Per the scaffold's consolidation rule, check `.claude/skills/` for files named after a dimension (security, architecture, sre, testing, performance, maintainability, logic, observability, state-machines, data-migration, api-contract, red-team, simplification). A repo file is read first and wins on conflict; the ygs specialist fills the gaps.

## Phase 1: Diff, intent and routing

Follow the diff protocol in the scaffold and pin the base and head commits. Follow `review-intent.md`. Read `~/.claude/skills/you-got-skills/skills/shared/gate-integrity.md`: the testing specialist applies it to the whole diff whatever the routing says. Run the PR's tests and record the counts.

Classify each changed file across the dimensions. Mark a dimension SKIP only when the diff clearly has no bearing on it.

| Dimension | Specialist file | ACTIVE when |
|-----------|----------------|-------------|
| Logic | `specialists/logic.md` | New logic, conditionals, error paths |
| Security | `specialists/security.md` | Auth, data handling, external input, new endpoints |
| Red team | `specialists/red-team.md` | Trust boundaries, tenancy, spend, fail-open risk |
| Architecture | `specialists/architecture.md` | New modules, imports, abstractions, cross-module change |
| Simplification | `specialists/simplification.md` | Always (necessity, reuse, speculative code) |
| Performance | `specialists/performance.md` | Loops, queries, network calls, caches, hot paths |
| Testing | `specialists/testing.md` | Test files changed, or logic without test changes |
| Observability | `specialists/observability.md` | Logging, metrics, tracing, new code paths |
| Maintainability | `specialists/maintainability.md` | Always |
| Conventions | `specialists/conventions.md` | Always (naming, async style, AI failure modes) |
| API contract | `specialists/api-contract.md` | Public interfaces, schemas, protos, events, CLI, config keys |
| State machines | `specialists/state-machines.md` | Statuses, phases, lifecycles, workflows |
| Data migration | `specialists/data-migration.md` | Schema, backfill, stored or wire format changes |

## Phase 2: Specialist passes

Read each ACTIVE specialist file from `~/.claude/skills/you-got-skills/skills/ygs-review-deep/specialists/` and review the diff through that lens in parallel. Do not repeat another dimension's finding. Tag each finding with its dimension, for example `[SECURITY]`.

Routing is monotonic across rounds: when re-reviewing, a dimension that covered a file keeps covering it. Record the routing in the report.

## Phase 3: Synthesize

1. Merge all findings and apply the discard rules in `review-synthesis.md`, logging every discard to `reports/findings_discarded.md`.
2. Apply `review-proof.md` to what remains: reproduce or quote it, steelman the author, turn the unprovable into Questions. A performance or race claim needs a test or a benchmark on both commits.
3. Answer the approach question first: right problem, root cause or symptom, simpler alternative, was it needed.
4. Check each acceptance criterion and build the claim ledger.
5. Write `reports/review.md`: approach-level verdict first; a table of findings per dimension and severity; the canonical design metrics table filled from the architecture pass; findings by severity in the scaffold format; acceptance-criteria matrix; Adjacent issues; claim ledger; unsure places.
6. Write `findings.json` per the schema.

Output ONLY this JSON on the last line:
`{"status":"DONE","findings_count":<N>,"verdict":"<APPROVE|REQUEST_CHANGES|COMMENT>","summary":"<one sentence>"}`
