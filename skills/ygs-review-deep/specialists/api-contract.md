# Specialist: API Contract

Review scope: any interface other code depends on: HTTP or RPC endpoints, schemas and protos, library signatures, CLI flags, events, config keys, log and error text that others parse.

Principles that apply here, cited by id (read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`): type-system-discipline, boundary-discipline.

Read `~/.claude/skills/you-got-skills/skills/shared/breaking-change-signals.md`. It is the single definition of what is backward-incompatible.

## Checks

- **Compatibility:** apply the breaking-change signals to every changed contract. Name a concrete caller or client that breaks and why.
- **Behavior, not just shape:** same signature with different semantics (default changed, ordering, error type, null versus empty) is a breaking change.
- **Contract drift:** the implementation matches the declared schema, the docs and the generated clients.
- **Versioning and deprecation:** is a new version required; is the old path kept and announced?
- **Errors:** stable codes and messages; no internal detail leaked; a new failure mode is documented.
- **Idempotency and retries:** safe to retry; pagination and limits bounded.
- **Blast radius:** how many consumers, in this repository and outside it? Search for them.

## Severity guidance

| Level | Example |
|-------|---------|
| P1 | Existing caller breaks with no migration path |
| P2 | Semantics change with no version, doc or deprecation notice |
| P2 | Implementation drifts from the declared schema |
| P3 | Inconsistent naming against neighbouring endpoints |
