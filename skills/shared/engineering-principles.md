# Engineering Principles

Working rules that decide how to fix, build and check. They complement `design-principles.md` (SOLID, module depth, readability) and
do not repeat it. Each row is a rule and the signal that you are breaking it. Apply the ones that fit the task; name the rule when it
changes your answer.

| Rule | Signal you are breaking it |
|------|----------------------------|
| **Fix the root cause.** Add a guard only where the guarded state is legitimate. Fix the pattern, not the one instance, and propose the always-on signal that would have caught it. | A null check, retry or `try/except` that hides how the bad state arose; the same bug class fixed twice |
| **Attack the premise.** After two failed fixes that share an assumption, write the assumption down and test it directly. | A third attempt that tweaks the same idea |
| **Explain the number.** A measurement needs a limiter, a noise floor and what else it could be measuring: `empirical-method.md`. | A speedup or trend quoted without run count, spread or cause |
| **Prove it works.** Run the real artifact end to end; a proxy (types compile, mock passes) is not proof. When the observation disagrees with the code, suspect the observation first. | "Should work" with no command and output |
| **Test behavior, not implementation.** Break the behavior and a test must fail; change the internals and none should. | Tests that mirror the code line by line, assert on mocks, or break on a pure refactor |
| **Parse once at the edge.** Validate and convert external input into a typed value at the boundary; brand primitives (ids, units); handle every variant of a union. | The same string re-checked in the middle; `any`, stringly-typed state, a default branch that swallows a new variant |
| **Model the domain.** A state machine or registry beats a pile of booleans and parallel flags. | Two flags that must stay in sync; impossible combinations that the types allow |
| **Think data-first.** Settle the shape and ownership of the data, and the code follows. | Logic that shuttles data between ad hoc shapes |
| **Subtract before you add.** Prefer the smallest diff and one source of truth. Delete before extending; do not add a compatibility layer for callers you can migrate. | New option, wrapper or copy where deleting or reusing would do |
| **Migrate callers, then delete the legacy API.** | A deprecated path kept "just in case" with no remaining caller |
| **Minimize reader load.** Few layers, no hidden state; a new reader grasps a function in 30 seconds. | Indirection that exists only to be indirected; behavior set far from where it is used |
| **Plan intermediate breakage.** Breakage between steps is fine when planned, reversible and bounded; say where. | A big-bang change that cannot be bisected |
| **Redesign when a requirement lands.** A new requirement that fights the design means redesign from first principles, not another patch. | A special case added to dodge a design change |
| **Sequence verifiable units.** Each step ends in something you can run and check. | A plan whose first checkpoint is the last step |
| **Separate before you serialize.** Split shared mutable state so work can proceed in parallel; serialize only what truly conflicts. | One lock, file or branch that every task waits on |
| **Make operations idempotent.** A rerun converges instead of duplicating or corrupting. | A script that fails or doubles its effect when run twice |
| **Build the lever.** When a task will recur, the rerunnable script is the artifact, not the one-off result. | A manual procedure repeated by hand a third time |
| **Never block on a human for reversible work.** Choose, record the choice, continue. Irreversible or outward-facing actions still ask first. | Waiting on an answer the code, the docs or a safe default could give |
| **Guard the context window.** Delegate large reads, keep only conclusions, do not paste what a path can point to. | Whole files or logs pasted into the working context |
| **Experience first.** The user is whoever consumes the work, including the next maintainer. Name them and the end state they can check before building. | A change that satisfies the ticket words and not the person using it |

## Encode lessons in structure (enforcement ladder)

When a mistake recurs, put the fix in the strongest layer that fits, and prefer the higher rung:

1. **Architecture**: make the wrong thing impossible by structure.
2. **Types**: make it fail to compile.
3. **Lint rule** whose error message names the fix.
4. **Test** that fails on the mistake.
5. **Docs**: last resort, and the weakest.

Before trusting a new check, prove it fails on a real past mistake. A check that has never failed is not known to work.

## Project goals

Before building, restate the goal and the problem in your own words, name who consumes the result, and write the checkable end state.
If the restatement disagrees with the ask, resolve it now. State where temporary breakage is acceptable and where it is not.
