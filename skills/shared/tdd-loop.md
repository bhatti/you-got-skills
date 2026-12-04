# TDD Loop

The executable loop behind `testing-discipline.md` (which holds the rules). One failing test at a time, in this order, every time.

## The loop, per behavior

1. **RED.** Write one test for one observable behavior (name it as a sentence). Run it. It must fail, and for the right reason: read the failure message. A test that passes immediately proves nothing; fix the test or the premise.
2. **GREEN.** Write the least code that makes that test pass. Run the test, then the surrounding suite. Do not add behavior no test asks for.
3. **REFACTOR.** With everything green, remove duplication and clarify names. Re-run after each change. Never refactor on red.
4. **Repeat** for the next behavior. Commit points are green states only.

## Order of behaviors

Start with the simplest case that proves the wiring, then the main path, then boundaries (empty, max, duplicate), then error paths and failure handling, then concurrency or ordering where it matters. A bug fix starts with a test that reproduces the bug and fails on the unfixed code.

## Test rules in the loop

- Call the real code through its production entry point; mock only at system boundaries.
- No sleeps, no real clocks, no shared state between tests; use condition waits and injected clocks.
- Assert on specific values and effects, not "not null" or call counts of your own code.
- Before declaring a test done, prove it can fail (the mutation experiment in `testing-discipline.md`) for tests that guard the main behavior.
- Check for hollow tests: empty bodies, assertions that cannot fail, unused variables.

## Stuck signals

- You cannot write the test: the design is hard to test; change the design (smaller unit, injectable boundary), not the rule.
- The test needs many mocks: the unit does too much or sits at the wrong layer.
- Code exists before its test: delete it and redo it test-first.

Finish by running the full suite (`test-runner.md`) and reporting the counts; a run that executed zero tests is a failure.
