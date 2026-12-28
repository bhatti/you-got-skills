---
name: ygs-investigate
description: "Use when a bug or failure has an unknown cause and nothing should be fixed without a reproduced root cause."
---

# Investigate

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md` — you own the diagnosis.
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Attack the premise after two failed fixes; suspect the observation.

## When NOT to use

- The cause is obvious from the error message alone (missing import, config typo, wrong env var) — fix it directly without building a hypothesis pipeline
- The "bug" is actually a feature request or expected behavior mismatch — confirm with user before treating it as a bug; investigation effort is wasted if the premise is wrong
- No feedback loop can be built and user cannot provide one — surface as BLOCKED immediately rather than guessing at fixes

**Iron law: No fixes without root cause. No hypotheses without a feedback loop.**

**Corollary: The user's description of the bug may be wrong.** They may be reporting a symptom, misidentifying the component, or describing expected behavior as broken. Verify the premise before investigating.

## Phase 1: Build a feedback loop

**This is the skill.** Everything else is mechanical. A fast, deterministic pass/fail signal is the leverage point. Spend disproportionate effort here.

Ways to construct one (try in order, escalating effort):
1. **Failing test** at whatever seam reaches the bug
2. **CLI invocation** with fixture input, diffing output against known-good
3. **HTTP script** (curl/httpie) against a running dev server
4. **Headless browser** — Playwright/Puppeteer script for UI-visible bugs
5. **Replay captured trace** — save real request/event, replay through the code path
6. **Throwaway harness** — minimal subset of system exercising the bug path
7. **Property/fuzz loop** — 1000 random inputs looking for failure mode
8. **Bisection harness** — automate "build at commit X, check" for `git bisect run`
9. **Differential testing** — same input through old version vs new, diff outputs
10. **HITL (Human-in-the-loop)** — when the signal requires human judgment (visual glitch, timing-sensitive), script the setup and have user confirm pass/fail

### Iterate on the loop
- Can you make it faster? (Cache setup, narrow scope)
- Can you make the signal sharper? (Assert on specific symptom, not "didn't crash")
- Can you make it more deterministic? (Pin time, seed RNG, isolate filesystem)

### When you cannot build a loop
Stop and say so explicitly. List what you tried. Ask user for: captured artifact (logs, HAR file, recording), access to reproducing environment, or permission to add instrumentation. **Do not proceed without a loop.**

## Phase 2: Reproduce

Run the loop. Confirm:
- The failure matches what the **user** described (not a different nearby failure)
- Reproducible across multiple runs
- Exact symptom captured (error message, wrong output, timing)

---

## Phase 2.5: Minimise the reproduction

Before hypothesising, reduce the reproducing case to its smallest form. A minimal repro:
- Eliminates noise that might be masking the true cause
- Makes hypotheses sharper (fewer variables to explain)
- Becomes the regression test in Phase 5

**Minimisation techniques:**
1. **Remove inputs** — strip the reproducing input to the fewest fields/bytes that still fail
2. **Remove setup** — cut initialisation steps; the bug often reproduces from a cold start
3. **Remove components** — isolate to a single module; does it still fail without the surrounding system?
4. **Binary search through time** — if it worked at some prior state, find the minimal code diff that introduced it

**Done when:** The failure is reproducible with the smallest input and the fewest moving parts you could achieve in the time available. Perfect minimisation is not required — diminishing returns apply.

---

## Phase 2.75: Async and timing conditions

If the feedback loop involves waiting for a process, polling state, or async behavior: read `~/.claude/skills/you-got-skills/skills/shared/condition-based-waiting.md`.

Never use `sleep()` to synchronize — use condition polling with explicit timeout. A sleep-based loop that passes today is a flaky test tomorrow.

## Phase 3: Hypothesize

Generate **3-5 ranked hypotheses** before testing any of them. Single-hypothesis thinking anchors on the first plausible idea.

Each hypothesis must be **falsifiable**:
> "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

If you cannot state the prediction, the hypothesis is a vibe — discard or sharpen it.

Show the ranked list to the user before testing. They often have domain knowledge that re-ranks instantly.

## Phase 4: Instrument

Each probe maps to a specific prediction from Phase 3. **Change one variable at a time.**

Preference:
1. Debugger/REPL inspection (one breakpoint beats ten logs)
2. Targeted logs at boundaries that distinguish hypotheses
3. Never "log everything and grep"

Tag every debug artifact with unique prefix (e.g. `[DEBUG-x7k2]`) for cleanup.

## Phase 4.5: Architecture signal

If you have made **3 or more distinct fix attempts** and the bug persists or resurfaces: stop fixing.

The bug is not a bug — it is a symptom of an architectural constraint. Surface this explicitly:

> "Three fix attempts have not resolved this. The root cause appears to be [X]. This likely requires a design change rather than a targeted fix."

Then run `/ygs-brainstorm` on the architectural concern before attempting another fix. More attempts without a design change will produce the same outcome.

### Backward tracing

When the root cause is not obvious from the symptom: trace backward through the call stack.

Start at the observable symptom (error message, wrong output, crash). For each frame, ask: "What called this, and with what input?" Continue upward until you find the origin — the point where incorrect data was introduced or a contract was violated. **The bug is at the origin, not at the symptom.** Fixing the symptom produces a different error at the same origin.

## Phase 5: Fix + regression test

1. Write regression test at the correct seam **before** the fix
2. Watch it fail. If you had to force the red (mutate code, inject a delay), `diff` the file against a pristine copy to prove the mutation was reverted and landed where you meant. Read `~/.claude/skills/you-got-skills/skills/shared/testing-discipline.md`. Apply "Prove the test can fail".
3. Apply minimal fix addressing root cause
4. Watch it pass
5. Re-run the Phase 1 feedback loop against original scenario
6. Check for same bug class elsewhere in codebase

If no correct test seam exists, **that itself is a finding** — flag the architectural gap.

## Phase 6: Cleanup

- [ ] Original feedback loop no longer reproduces the bug
- [ ] Regression test passes
- [ ] All `[DEBUG-...]` instrumentation removed
- [ ] Throwaway harnesses deleted
- [ ] Root cause stated in commit message

## Phase 7: Architectural handoff

If the bug revealed structural problems, flag them explicitly:

- **Missing test seam** — the correct place to assert wasn't reachable through any public interface
- **Tangled callers** — N callers cross-cutting through the bug's module suggest the module is too shallow
- **Implicit coupling** — the bug existed because two modules shared assumptions not enforced by an interface
- **Missing invariant** — a state that should be impossible was representable

These are not things to fix now — they are findings for architecture review. Suggest `/ygs-refine-architecture` if any apply.

## Completion

Report **DONE** with:
- **Root cause:** One sentence explaining why
- **Fix:** What was changed
- **Regression test:** Where it lives
- **Prevention:** What would have caught this earlier (architectural gap? missing test seam?)
- **Architectural findings:** (if any) Structural issues revealed by this bug

Or **BLOCKED** if root cause cannot be determined (explain what was tried and what would unblock).

---

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "The root cause is obvious, let me just fix it" | Single-hypothesis thinking anchors on the first plausible idea. Rank 3-5 before testing any. |
| "I can't build a feedback loop for this one" | Building the loop IS the skill. List what you tried and what would unblock before giving up. |
| "The user's description is accurate" | They may be reporting a symptom, misidentifying the component, or describing expected behavior as broken. Verify the premise. |
| "A quick patch now, proper fix later" | Patches without root cause analysis introduce second-order bugs. "Later" rarely comes. |
| "It passed in CI once, so it's a flaky test" | One result proves nothing either way. Run `/ygs-flaky-test` to measure it. |
| "I need to understand all the code before building a loop" | Build the smallest possible loop first; understanding follows from running it. |

---

## CI/Pipeline failure specifics

When the bug is a CI/pipeline failure rather than a code bug, apply the same phases above with these additional heuristics:

**Phase 1 adaptation — identify the root cause stage:**
- Find the **earliest** failing stage — downstream failures are cascade effects, not root causes
- Differentiate signal from noise: test names containing "failed", expected error output in logs, property dumps are NOT failures

**Log noise filtering:**
- Ignore lines that are test names referencing failure scenarios (e.g., `"should fail when..."`)
- Ignore expected error output from negative test cases
- Ignore framework stack traces from passing assertion libraries
- Focus on: unexpected exit codes, assertion failures with actual vs expected, timeout messages, OOM kills

**Flaky test detection:**
- Do not conclude from one retry: measure with `/ygs-flaky-test` (repeated runs, failure rate, likely causes)
- Common flaky causes: timing dependencies, shared mutable test state, network calls in unit tests, filesystem ordering assumptions
- Flag as flaky, don't chase as a real bug unless user confirms it's consistent
