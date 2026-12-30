# Review Knowledge Format

Single definition of the categories and item format used by `ygs-pr-audit`'s review-learnings
pass, the `review_learnings.json` output, and the `review-knowledge` skill that the pipeline
writes into the audited repo (`.claude/skills/review-knowledge/`). Defined once here; the
specialist and the pipeline refer to it instead of repeating it.

## Categories

| Category | What belongs here |
|----------|-------------------|
| `architecture` | module boundaries, layering, dependency direction, abstractions, design fit |
| `spec` | requirements, acceptance criteria, scope, missing/unclear intent |
| `correctness` | logic errors, edge cases, error handling, concurrency, data integrity |
| `security` | authn/authz, tenant isolation, injection, secrets, input validation |
| `sre` | timeouts, retries, observability, rollout/rollback, failure modes, on-call impact |
| `testing` | coverage, flakiness, test design, what to assert |
| `api-compat` | public contracts, backward compatibility, versioning, migrations |
| `performance` | complexity, allocations, N+1, scale limits |
| `style` | naming, idioms, readability, conventions |
| `process` | PR size, descriptions, review practice (use sparingly) |

## Principle and gate

An item that stays in a category checklist may carry `Principle: <id>` (one of the rows in `engineering-principles.md`) and `Gate: <rung>` (the strongest of architecture,
types, lint, test, docs that would have caught the same class before merge). Leave both out rather than guess. The category list is
defined in the pipeline's `kb_writer.CATEGORIES`; a test keeps this table in step with it.

## System principles (one file: `principles.md`)

`.claude/skills/review-knowledge/principles.md` is the repository's core system principles: a short curated set (a run adds at most 12), grouped by concern
(types and boundaries, state and failure, verification, design, delivery and process; the concern follows from the principle id, defined once in the pipeline's
`principles.CONCERNS`). It is produced by its own pass over the review learnings, not by filing every tagged rule: the detailed rules stay in the category
checklists. The generic rule, signal and where it applies stay in `engineering-principles.md` and are not copied. An item is this repository's version, in the words
of the type-system rule where it applies: brand two ids that share a primitive type, parse an external payload once at the boundary into a typed model, make an
illegal state unrepresentable (an enum or union instead of a string and a flag), handle every variant, derive a type from the schema that owns it, each naming the
type, boundary or module. Evidence bar: 3+ PRs, or tribal. The file is merge-only: later runs add items and never rewrite or remove one. Review skills read it with the
checklists that match the change (`review-scaffold.md`).

## Checklist item

```
- [ ] <rule, imperative, generalized> — Why: <the reason, one sentence> — Look for: <code pattern that triggers it> (tribal)
```

- **Rule** is generic (no PR numbers, names or incident narrative). **Why** carries the reviewer's
  reasoning: it is what lets a junior apply the rule to a case the rule does not literally cover.
- `(tribal)` marks rules resting on history or system knowledge that is not written down elsewhere
  (past incidents, undocumented invariants, "we tried that and it broke X").
- One line per item. Files stay short: one file per category, merge-only (never rewrite existing items).

## What makes a learning worth keeping

Keep: a reviewer explained a reason, pointed at a recurring pattern, or encoded system knowledge.
Drop: taste without reasoning, one-off typos, approvals ("LGTM"), anything that restates a linter rule.
Evidence bar: 2+ PRs, or a requested senior reviewer, or flagged tribal. Never invent reasoning that is
not in the comments.
