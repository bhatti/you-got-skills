# Engineering Principles

Working rules that decide how to fix, build and check. They complement `design-principles.md` (SOLID, module depth, readability) and
do not repeat it. Each row is a rule, the signal that you are breaking it, and where it applies: **build** (writing code), **plan**
(breaking work down) or **review** (judging a diff). Apply the rows that fit the task and name the rule by its id when it changes
your answer.

**Reviewing:** a violation is a P2 by default. It is a P1 only with a reproduced failure (`review-proof.md`). Never invent another
severity label.

| Id | Rule | Signal you are breaking it | Used when |
|----|------|----------------------------|-----------|
| fix-root-causes | Fix where the system first went wrong. A guard is a fix only when the guarded state is legitimate; fix the pattern, not the instance, and propose the always-on signal that would have caught it. | A null check, retry or `try/except` that hides how the bad state arose; the same bug class fixed twice | build, review |
| attack-the-premise | After two failed fixes that share an assumption, write the assumption down and test it directly. | A third attempt that tweaks the same idea | build, review |
| explain-the-number | A measurement needs a limiter, a noise floor and what else it could be measuring: `empirical-method.md`. | A speedup or trend quoted without run count, spread or cause | review |
| prove-it-works | Run the real artifact end to end; a proxy (types compile, mock passes) is not proof. When the observation disagrees with the code, suspect the observation first. | "Should work" with no command and output | build, review |
| test-behavior-not-implementation | Break the behavior and a test must fail; change the internals and none should. | Tests that mirror the code, assert on mocks, or break on a pure refactor | build, review |
| boundary-discipline | Validate and convert external input once, at the edge, into a typed value; keep logic in pure functions and the I/O in a thin shell. | The same string re-checked in the middle; logic that cannot run without the framework or the network | build, review |
| type-system-discipline | Brand semantic primitives (two arguments of one primitive type that mean different things get different types, validated once at creation); make illegal states unrepresentable; handle every variant of a union; derive a type from the schema that owns the shape instead of hand-writing a parallel one. | Two ids both `str`; `any`, `Optional` everywhere or stringly-typed state; a default branch that swallows a new variant; a hand-copied schema | build, review |
| model-the-domain | A state machine, union or registry beats a pile of booleans and parallel flags. | Two flags that must stay in sync; combinations the types allow but the domain forbids | build, review |
| foundational-thinking | Settle the shape and ownership of the data first; the code follows. | Logic that shuttles data between ad hoc shapes; shared state with no ownership answer | plan, review |
| subtract-before-you-add | Remove first, then build: smallest diff, delete before extending. | A new option, wrapper or copy where deleting or reusing would do; stubs left behind | build, review |
| laziness-protocol | One source of truth per decision. Do the smallest thing that settles it, and do not thread a signal through five layers when one reader can derive it. | The same choice written in two places; a parameter added only to carry a value down | build, review |
| migrate-callers-then-delete-legacy-apis | Update the callers and delete the old API in one wave; delete the tests that protect old internals. | A compatibility layer with no external user; a deprecated path kept "just in case" | build, plan, review |
| minimize-reader-load | Few layers, no hidden state; a new reader grasps a function in 30 seconds. | Indirection that exists only to be indirected; behavior set far from where it is used | build, review |
| outcome-oriented-execution | Intermediate breakage is fine when planned, bounded and reversible; say where. Converge on the target and skip throwaway compat code. | A big-bang change that cannot be bisected; a temporary shim that turns into debt | plan, review |
| redesign-from-first-principles | A new requirement that fights the design means redesign as if it had been foundational, not another patch. | A special case added to dodge a design change | plan, review |
| exhaust-the-design-space | For a novel decision (a new module boundary, a UI, a protocol), sketch two or three real alternatives before choosing. | The first idea is the only one written down | plan |
| sequence-verifiable-units | Each step ends in something you can run and check. | A plan whose first checkpoint is its last step | plan, review |
| separate-before-serializing-shared-state | Give each concurrent actor its own file, key or branch; serialize only on a real invariant. | One lock, file or branch that every task waits on | plan, review |
| make-operations-idempotent | A rerun converges instead of duplicating or corrupting. | A script that fails or doubles its effect when run twice | build, review |
| build-the-lever | When a task will recur or is non-trivial, the rerunnable script is the artifact, not the one-off result. | A manual procedure repeated by hand a third time | build |
| encode-lessons-in-structure | A rule written twice becomes a check (see the ladder below). | The same review comment or instruction repeated | review, plan |
| experience-first | The user is whoever consumes the work, including the next maintainer. Name them and the end state they can check before building. | A change that satisfies the ticket words and not the person using it | plan, review |
| never-block-on-the-human | Reversible work proceeds with a recorded choice; irreversible or outward-facing actions still ask first. | Waiting on an answer the code, the docs or a safe default could give | build |
| guard-the-context-window | Delegate large reads and keep only conclusions. | Whole files or logs pasted into the working context | build |

## Encode lessons in structure (enforcement ladder)

When a mistake recurs, put the fix in the strongest rung that fits, and prefer the higher one:

1. **architecture**: make the wrong thing impossible by structure.
2. **types**: make it fail to compile or validate.
3. **lint**: a rule whose error message names the fix.
4. **test**: a test that fails on the mistake (property and fault-injection tests catch whole classes).
5. **docs**: last resort, and the weakest.

**Shift left.** A defect class that was caught in review or production gets a gate that runs before merge. Name the rung when you
report it. Before trusting a new check, prove it fails on a real past mistake; a check that has never failed is not known to work.

Judgment stays in skills; mechanics (formats, limits, parsing, thresholds) live in code, types and tests.

## Project goals

Goal-fit and the status check are defined once in `project-goals.md`.
