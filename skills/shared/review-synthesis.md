# Review Synthesis

How to turn specialist output into one report. Applies to any review that merges several passes (deep review, PR review domains).

## Discard rules

Drop a finding that fails any rule and log it in `reports/findings_discarded.md` with the rule number and one line of reason.

0. Already raised: a prior bot or human finding on this PR, or one the author dismissed, judged by meaning not wording
1. Unproven: no quoted evidence at the head commit (see `review-proof.md`); it may become a Question
2. Pre-existing: present on the base commit
3. Misread: contradicted by surrounding code or the spec
4. Disproportionate: severity above real impact; re-rate it
5. Style-only: a linter or formatter owns it
6. Duplicate: same root cause as another finding; keep the strongest and list every location

Same rule in the same file: merge into one finding that keeps all locations. Re-check that each P1 survives the full picture.

## Adjacent issues

Problems in files the PR does not touch go in a separate **Adjacent issues** section, each marked `not in this PR`, with the PR line the comment can be anchored to (or "file as a follow-up"). Never count them in the verdict.

## Unsure places

End with a short list of places the review was unsure about, so a human knows where to look.

## Routing across rounds

On a re-review, a dimension that already covered a file keeps covering it: the set only grows. Record routing in the report so the next round can union it.
