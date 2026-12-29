# Specialist: State Machines and Lifecycles

Review scope: anything with states, statuses, phases or a lifecycle (orders, jobs, connections, workflows, feature rollouts).

Principles that apply here, cited by id (read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`): model-the-domain, type-system-discipline.

## Checks

- **Complete transition table:** list every state and every allowed transition the diff creates or changes. Is any state unreachable, or a dead end with no exit (stuck forever)?
- **Illegal transitions:** can a caller move from a terminal state back, skip a required state, or apply the same transition twice? Is the check in one place that every path uses?
- **New state added:** trace it through every consumer: switch statements, serializers, UI labels, metrics, queries filtering by status, migrations of existing rows.
- **Concurrency:** two actors move the same entity at once. Is the transition atomic (conditional update, version check, lock) rather than read-then-write?
- **Side effects:** are effects (emails, charges, events) tied to the transition and idempotent when it is retried or replayed?
- **Recovery:** after a crash mid-transition, what state is the entity in and what moves it forward?
- **Timeouts and cleanup:** states that wait on something have a deadline and an owner.

## Severity guidance

| Level | Example |
|-------|---------|
| P1 | Reachable illegal transition that corrupts data or repeats a side effect |
| P1 | Non-atomic transition under concurrent writers |
| P2 | New state not handled by an existing consumer, or a state with no exit |
| P3 | Transition rules spread over several files that could live in one table |
