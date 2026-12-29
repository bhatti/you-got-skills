# Specialist: Logic & Correctness

Review scope: does the code do what it claims? Are there failure paths the author did not consider?

Principles that apply here, cited by id (read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`): fix-root-causes, make-operations-idempotent, type-system-discipline.

## Checks

**Logic errors**
- Off-by-one in loops and slices
- Null/nil dereference without guard
- Integer overflow or underflow on arithmetic
- Wrong operator precedence or short-circuit evaluation assumption

**Error path handling**
- Every error is propagated or explicitly handled — no silent ignoring
- Error messages include context (which operation, which input, which ID)
- No swallowed errors in catch blocks, `.unwrap()` without justification, `? `discarded

**Partial failure**
- If step N of M fails, what is the system state? Can it be retried safely?
- Idempotency: does re-running the operation produce correct results?
- Are transactions scoped correctly — no partial commits visible to readers

**Edge cases**
- Empty inputs (empty string, empty list, zero)
- Maximum-size inputs (large payloads, max integer)
- Concurrent duplicate operations (create-or-find races)
- Time boundary conditions (midnight, end-of-month, timezone edges)

**Control flow**
- Unreachable branches that could actually be reached
- Missing `else` branches that leave variables uninitialized
- Early returns that skip cleanup (deferred calls, lock releases)

## Severity guidance

| Severity | Example |
|----------|---------|
| P1 | Logic error that produces wrong results or data corruption; swallowed error on a critical path |
| P2 | Missing edge case test for a boundary condition |
| P3 | Stylistic improvement to error message content |
