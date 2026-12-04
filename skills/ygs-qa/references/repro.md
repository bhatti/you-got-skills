# Repro mode: prove a reported bug on one baseline

`--repro` takes an issue and **one** baseline (`--baseline-url`, `--baseline-image` or `--baseline-ref`). There is no candidate and no diff. The question is "does the bug really happen, and can I show it?", answered with evidence a maintainer can check.

## Plan

Same `plan.json` as verify mode (`test-plan.md`), with these case fields:

| Field | Meaning |
|-------|---------|
| `repro_phase` | `setup` (reach the precondition), `control` (prove the system works before the trigger), `upgrade` (the step that triggers the bug), `defect` (the symptom) |
| `repro_gating` | `true` on a setup, control or upgrade case whose failure makes the defect result meaningless (a control that fails means the environment is broken, not the product) |
| `correct_behavior`, `defect_behavior`, `how_to_check` | plain language for the report: what should happen, what the bug does instead, how a reader repeats the check |

A case asserts the **correct** behavior, so the defect case FAILS when the bug is present. Give the plan a `summary` (problem, solution = what correct looks like), and `evidence_apis` on API cases. `python3 -m scripts.qa.model plan.json --url <baseline> --repro --tests ...` is NO-GO without a defect case or without the three story fields on each repro case.

## Flow

```bash
python3 -m scripts.qa.run_common begin --out-dir qa-out
# plan, tests, gate (see SKILL.md steps 2 and 4), then once, on the baseline:
python3 -m scripts.qa.env_manager run --kind <k> <baseline flags> --side baseline --out-dir qa-out -- bash qa-out/run-all.sh
python3 -m scripts.qa.report --mode repro --plan qa-out/plan.json --candidate qa-out/baseline/results.jsonl \
  --env-failure qa-out/baseline/env-failure.json --target-url <baseline url> --out-dir reports
python3 -m scripts.qa.run_common end --out-dir qa-out
```

Here `--candidate` is the results of the single (baseline) run. A baseline that cannot start is BLOCKED.

## Verdict (`scripts.qa.delta.repro_verdict`)

| Verdict | When |
|---------|------|
| **REPRODUCED** | every gating case passed (each with recorded evidence) and every defect case failed with evidence |
| **NOT REPRODUCED** | every defect case passed with evidence: the bug did not show on this baseline (a concern; say which version and data) |
| **INCONCLUSIVE** | a gating case failed, did not run or has no evidence; a defect case did not run or has no evidence; defect cases disagree; there is no defect case. Never REPRODUCED |

The report shows the story per case (phase, gating, correct and defect behavior, how to check), the verdict and its reason, and states that it is a local report. **Never post it to the tracker or the PR**: hand `reports/` to the user, who decides.

## After a fix exists

Run regression mode with the same plan: a defect case that FAILS on the baseline and PASSES on the candidate is **FIX VERIFIED**; one that still fails is **FIX NOT VERIFIED**; one that passes on the baseline proves nothing (UNVERIFIED). A baseline that cannot reproduce for a reason the team accepts is documented on the case as `baseline_expect` (text): the delta becomes **BASELINE GAP** (a concern) instead of UNVERIFIED, and only when the candidate passes.
