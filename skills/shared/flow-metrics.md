# Flow Metrics: DORA Rows and Control Charts

One definition of how long changes take, how often they ship, and how to tell normal variation from a real problem. The tooling
(`scripts/common/flow/` in ai-dev-tools) computes every number; a skill quotes them and explains them. Never recompute, never
average durations, never show an unknown as 0.

## What is measured

| Row | From → to | Shown as |
|-----|-----------|----------|
| **Cycle Time** | ticket created → shipped | P50 · P85 · P95, n = changes with a ticket date / merged |
| **Change Lead Time** | PR opened → shipped | P50 · P85 · P95, plus the median of each stage: ticket wait, in review, merge to ship |
| **Deployment Frequency** | days with at least one ship, per whole ISO week | days/wk over N weeks; empty weeks count; the partial first week and the week in progress are dropped |
| **Change Failure Rate** | escaped defect fixes ÷ merged changes | % with how many are backed by evidence vs assumed (`merge-queue-metrics.md`, defect origin) |
| **Recovery Time** | defect ticket created → its fix shipped | percentiles; an upper bound, the ticket may be filed after the failure |

**Shipped** is the best date available, and the report says which it used ("shipped via: tag 4, fixversion 2, merge 31"):
1. the earliest release tag containing the merge commit (`RELEASE_TAG_PATTERN`, needs a clone);
2. the release date of the ticket's released fix version;
3. the merge date (the default branch is treated as continuously deployed). A source dated before the merge is rejected.

`SHIP_DATE_SOURCE=auto|tag|fixversion|merge` forces one. The **merge date** itself comes from the PR activity feed (GitHub `mergedAt`),
never from a last-updated field. A change missing a date is left out of that row and counted (`n=29/30`); a row that cannot be computed
says `n/a` and why.

**Bands** (DORA performance levels): lead time ≤1d elite, ≤7d high, ≤30d medium, else low; frequency ≥5 ship days/wk elite, ≥1 high,
≥0.25 medium; failure rate ≤5% elite, ≤10% high, ≤15% medium; recovery ≤1h elite, ≤1d high, ≤7d medium. Ticket-based cycle time is
longer than DORA's commit-to-deploy lead time by design: judge it against the team's own limits first and the bands second.

## Substance rows and landings

Speed alone rewards shipping junk, so every report also shows what landed (`scripts/common/flow/substance.py`; always present, `n/a` with the reason under 3 merged PRs):

| Row | Meaning |
|-----|---------|
| **Work Mix** | merged PRs by kind: bug/security, perf, refactor, test, feature, other |
| **Tests Carried** | share of merged PRs that touch a test file (≥60% is the bar) |
| **Clean Landings** | merged PRs with no revert or hotfix naming them within 7 days (≥95%); only changes inside the report are seen |
| **Reverts** | merged PRs whose title reverts or rolls back a change (target 0) |
| **Pre-merge Catches** | defect fixes found before release ÷ all defect fixes (evidence-backed vs assumed, as in Change Failure Rate) |
| **Self-approved PRs** | merged PRs approved by their own author (target 0; reviewer is not the author) |

Review rounds per PR are not reported: the fetched data does not carry them, and an unknown is never shown as 0.

**Landings** (`flow/velocity.py`): changes landed per day with the running total, reverts and declared change points marked on the
chart. Read it like the control charts: a flat stretch or a spike is a question about the system, not about a person.

## Reading a control chart (XmR / Shewhart)

A chart plots one value per change (or per week) in time order, with the mean and two limits: mean ± 2.66 × the average distance between
consecutive points. Roughly 99% of points from a stable system land inside. It separates two kinds of variation:

- **Common cause**: the normal spread of this system. Points inside the limits. Do not explain them one by one, and do not react to a
  bad week; if the spread itself is unacceptable, change the system (smaller batches, fewer hand-offs, faster review).
- **Special cause**: something specific happened. Investigate it, find the cause, and decide whether to repeat it (a fast outlier) or
  prevent it (a slow one). Three signals:
  1. a point **outside the limits**;
  2. a **cluster**: three of four consecutive points near the same limit (beyond two thirds of the way from the mean);
  3. a **run**: eight or more consecutive points on one side of the mean (a run is named once, at its first point).

Rules that keep the chart honest:
- Fewer than **8 points** gives no chart; 8–14 is provisional.
- **Never recalculate limits on a calendar** (monthly, quarterly): that hides the trend it is meant to show. Restart the limits only
  after a real change to the system (a new process, a re-org, a tooling change), declared with `FLOW_CHANGE_POINTS`. A run of eight is
  reported as a *possible* system change; confirm what changed before declaring it.
- Look back as well as forward: plot history around a change to see whether it moved the numbers, or whether the "before and after" both
  sit inside the same limits (then the change made no measurable difference).
- Durations are skewed: one very old ticket inflates the mean and the limits, which is why the rows use percentiles. A lower limit at or
  below zero is not a limit: small values are fast, not a signal.
- A PR size of 0 means the diffstat was unreadable; it is left out, not charted.
- An **open** PR older than the upper limit of merged PRs' open-to-merge time is special cause now, whatever the flat "stale" threshold says.

## What to say

For each report: the percentile rows with their coverage, the special-cause changes (linked), and one sentence per signal on what it
suggests (the PR title and size usually say). State the limits' basis ("N merged PRs since <date>"). Where a number rests on an
assumption (merge date as ship date, assumed escaped defects), say so next to it. Before quoting a trend or an improvement, read
`~/.claude/skills/you-got-skills/skills/shared/empirical-method.md`. A change inside the limits is not an improvement or a regression.

## Batch size and the queue

Large batches raise the chance that a batch contains a failure; failures bring more checks and slower, rarer release windows; slower
windows push people to batch more. When the merge-queue report shows long ship waits (merge to ship), rising batch sizes and a high or
rising failure rate together, name the loop and recommend the lever that breaks it: smaller, more frequent changes, not more review.
