# Review Proof Standard

Reviews fail when a plausible claim is reported as fact. Hold every claim to this standard. If a claim cannot meet it, report it as a **Question**, not a P1 or P2.

1. **Pin the commits.** At the start, record the base and head SHAs. Re-fetch them before finishing: PRs move and get split. Check every `file:line` you cite against the head commit with a script, not by eye.
2. **Reproduce before you accuse.** Report a defect as proven only if you reproduced it on the real, unmodified base and head files; show the command and its output. A stub or a replica that forces the state is a hypothesis. Race, performance, data-integrity and "this crashes" claims need a test or benchmark: write a small unit test, and for scale claims run it against large data (hundreds of thousands of records) on both base and head.
3. **Steelman first.** Before each finding read the PR description, the ticket, existing PR comments and how the code is used elsewhere. Write one sentence on why the author may be right, then try to falsify your own finding. Argue against your recommendation too; drop it if it does not survive.
4. **Numbers.** Run any benchmark at least 3 times and drop numbers that vary. Do not write "many", "common" or "slow" unless you counted or measured.
5. **Run the PR's own tests first** and report the pass, fail and skip counts. A test run that executed zero tests is a failed run.
6. **Do not ask what the code can answer.** Read the code or run it; ask the author only about intent and missing business context.
7. **Check the author's work.** What did they miss, not verify, or assume? Look for concrete verification evidence (tests, logs, traces, screenshots); a claim "tested manually" with none is unverified.
8. **Claim ledger.** End the report with every claim that carries weight, yours, the author's and other reviewers', each marked exactly one of:
   - Proven by test (name the test or command)
   - Proven by reading `file:line`
   - Not verified

A fix you suggest must not undo the PR's stated goal.

## Proof ladder for "this is safe"

Rank the evidence you rely on, strongest first: a test or run that exercises the changed path > a type or compiler guarantee > a grep of every caller > reading the code > the author's statement. Name the **one fact it is safe because of**; if you cannot, it is a Question. Keep a **checked and cleared** list of what you examined and ruled out, so the author does not redo it. Look where grep stops: reflection, config, generated code, other repos and runtime dispatch.
