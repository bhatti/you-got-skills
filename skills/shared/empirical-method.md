# Empirical Method: Trust a Number, Run an Experiment

For every claim that rests on a measurement ("2x faster", "regression since Tuesday", "the new skill text helps", "cycle time
improved") and every experiment that tests one. Write the decision down first, find what limits the number, rule out what else it
could be measuring, then keep only changes that beat the noise.

## 1. Before you measure

- **Write the decision and the noise floor.** Which result would change what you do, and how much does the number move between
  identical runs? If run-to-run spread is larger than the effect, you cannot see the effect: stop or fix the harness.
- **State the claim first** (metric, direction, size, workload). Judge the result against the claim, not the other way round.
- **Ground the workload.** Name the data size, history, state and concurrency that move the result, and pick a case that reproduces
  the complaint. If no case reproduces it, fix the repro before optimizing anything.

## 2. Explain the number

Ask "why not double?" Name the resource or code path that bounds the result, from a profile or counters taken during a run; a guess from
reading code is not a limiter. Then list what else the number could be measuring and rule each out with evidence:

| Check | Question |
|-------|----------|
| Limiter | What caps it: CPU, I/O, a lock, the harness, the network, the client? |
| Tuned | Are both sides equally tuned (same config, warm caches, same data)? |
| Limits | Did a quota, timeout, rate limit or cap clip the run? |
| Errors | Count errors, skips and retries; a fast run that failed is not fast |
| Did the work happen | Cached, skipped or dead code paths? Print a count of the work done |
| Repeatability | At least 3 runs, alternating A and B; report median and range, not best |
| Relevance | Is this piece large enough, and this workload real enough, to matter? |

Keep the run count, the spread and the limiter with the number. A gap smaller than the run-to-run spread is **inconclusive**, never a win.

## 3. Experiments (comparing two variants)

- **Preregister**: freeze the variants, the tasks, the deterministic checks, the exclusion rule and the promote threshold before running.
- **Control arm**: always run the unmodified variant on identical cells; add a negative-control task when the change could over-trigger
  or bloat unrelated work.
- **Ablate**: for a multi-part change run the smallest subset or leave-one-out so dead clauses do not ride along.
- **Repeat**: at least 2 independent trials per cell when the process is stochastic; report spread, or "passes k of k"; gaps inside the
  noise are inconclusive.
- **Blind the grading**: candidates see an ordinary request, never the words experiment, test, judge, rubric or benchmark; the judge sees
  outputs under neutral labels, never a model or variant name. Grade deterministic checks first, a judge only for what they cannot decide.
  For pairwise judging swap the order across two passes (an order flip is a tie) and check whether the winner is simply longer.
- **Read the outputs yourself**; a disagreement with the judge means a biased judge or an ambiguous rubric.
- Verify from transcripts that the treatment actually used the variant and the control never saw it.

## 4. Hill-climbing one metric

One change, one measurement, keep or revert. Never stack untested changes and never claim a win from reading the diff.
1. Fix the metric, the direction that counts as better and a checkable stop predicate that pairs a target with a floor on attempts.
2. Build the harness, show it can tell a slow case from a fast one, then freeze it. It prints its error count and the work done.
3. Keep a decision log in the working directory, one row per attempt (tab-separated: id, hypothesis, change, before, after, delta,
   tests, verdict kept/reverted, note). Read it before the next attempt. Cells starting with `=`, `+`, `-` or `@` get a leading `'`.
4. Accept only when the metric moves past the noise **and** the regression gate stays green; otherwise revert in full.
5. On a plateau change category rather than stopping at the first stall; do not relax the predicate to meet it.

## 5. Report

The claim, the result with run count and spread, the limiter, what was ruled out, and a verdict: **confirmed**, **not confirmed** or
**inconclusive** (say what would settle it). Never write "no difference" when the honest answer is "could not measure one".
