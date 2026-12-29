# Specialist: Simplification

Review scope: is this the least code and the fewest moving parts that solve the stated problem? Complexity is paid for on every later change.

Principles that apply here, cited by id (read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`): subtract-before-you-add, laziness-protocol, migrate-callers-then-delete-legacy-apis.

## Checks

- **Necessity:** could a config change, an existing feature or a smaller edit do the job? Is any part of the diff not needed for the stated goal?
- **Reuse:** does an equivalent helper, type or pattern already exist in the repository? Search before accepting a new one; point to the existing code.
- **Abstraction without a second use:** an interface, factory, option or layer with one implementation and one caller is indirection. Three similar lines are cheaper than a premature abstraction.
- **Dead and speculative code:** unused parameters, flags, branches "for later", compatibility shims nobody needs.
- **Shape:** deep, narrow-interface modules over thin pass-through wrappers; one place for each decision.
- **Size and spread:** how many files and layers does the change touch for what it does? Could it be split into a smaller first change?
- **Readability:** can a new reader predict behavior from names and structure?

A simpler design must be shown, not asserted: say what to delete or merge and what stays correct. Do not propose a rewrite that changes behavior.

## Severity guidance

| Level | Example |
|-------|---------|
| P2 | Duplicate of an existing abstraction; a layer that only forwards calls; large speculative surface |
| P3 | A smaller equivalent expression, naming, a removable parameter |
