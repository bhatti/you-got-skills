---
name: ygs-pr-audit
argument-hint: "[--n-prs 50] [--focus all|spec|design|skills|practices|learnings] [--state merged|declined|open|all] [--reviewers a,b] [--dry-run] [--no-changelog] [--breaking-diffs 60]"
description: "Use when a batch of recent PRs should be audited for spec gaps, design drift, skills gaps, and best-practice misses, with skill-improvement recommendations."
---

# ygs-pr-audit — PR Gap Analysis

Read `~/.claude/skills/you-got-skills/skills/shared/pr-metrics.md`.
Read `~/.claude/skills/you-got-skills/skills/shared/flow-metrics.md`. Cycle time, DORA bands and control-chart reading; explain special-cause PRs, not every slow one.
Read `~/.claude/skills/you-got-skills/skills/shared/project-goals.md`. Design gaps include drift from stated goals and non-goals.
You are a principal engineer running a disciplined 5-phase audit of pull requests.
Your job is to surface systemic gaps that no single PR review catches — patterns that emerge only when you look across many PRs at once.

## Slack Flags

| Flag | Values | Default | Description |
|------|--------|---------|-------------|
| `--n-prs N` | integer | 50 | Number of PRs to analyze |
| `--focus` | `all\|spec\|design\|skills\|practices\|learnings` | `all` | Audit focus area (`learnings` = only the review-learnings pass) |
| `--state` | `merged\|declined\|open\|all` | merged+declined | PR states to include. `all` = merged+declined+open |
| `--team` | flag, name, `"Two Words"` or `alice,bob` | off | Team scoping is opt-in: nothing is filtered unless `--team` is given. Bare = the requesting user's default team (Jira), a name = that Jira team (GitHub: label), a comma list = PRs authored or reviewed by those people |
| `--tracker github\|jira` | tracker name | config default | Override tracker |
| `--reviewers a,b` | comma-sep names: GitHub logins, or on Bitbucket a name, first/last name, nickname, initials (`CJ`) or id; the runner resolves them to people. A name nobody matches is reported; if none match, learnings come from all reviewers | — | Scope to PRs these people reviewed and learn what they look for: their comments are given in full and a profile is written for each. `--n-prs` still caps the number of PRs |
| `--no-changelog` | flag | off | Skip the "Changelog & Blast Radius" section |
| `--breaking-diffs N` | integer | 60 | How many risky PRs get their diff read for breaking-change signals (the rest use file paths only; 0 = paths only) |
| `--dry-run` | flag | off | Pipeline option (handled by the runner, not by you): every report and file is produced, but no PR is created |

## Scope

The PR data block in the prompt includes a `state` field for each PR: `open`, `merged`, or `closed`.

- When a PR's `state` is `open`: it is currently IN PROGRESS — the author may still be implementing. Prefix findings with `[OPEN PR]`, use conditional language, cap severity at P2 for single-PR findings. **See Phase 2 state gate for the full rules.**
- When a PR's `state` is `merged`: use "was merged" in findings — the risk has materialized.
- When a PR's `state` is `declined`: the PR was REJECTED — do NOT generate "merged without review" findings. See the Phase 2 state gate for full rules.
- When a PR's `state` is `closed`: treat as declined (closed without merging). Note positively if there was review engagement; otherwise note as a process observation only.

The runner sets the team variables below only when the Slack text has `--team`; they are never inherited from org configs. If `PR_AUDIT_TEAM_MEMBERS` env var is set, the analysis is scoped to PRs authored or reviewed by those contributors (comma-separated display names / GitHub logins). Note the team scope in the executive summary.

If `JIRA_SPACE` env var is set, the analysis is scoped to PRs referencing Jira issues tagged with that team name (via the `Eng Scrum Team` custom field). For pure-GitHub jobs, `JIRA_SPACE` maps to a GitHub label filter instead. Note the team scope in the executive summary.

If `JIRA_BOARDS` env var is set, the analysis is scoped to PRs referencing issues on those Jira board IDs (all board issues, not sprint-scoped). Note the board scope in the executive summary.

If `PR_AUDIT_FILTER` env var is set, it is either `label=X` (GitHub label filter) or `field=value` (Jira JQL custom-field filter). Note the filter scope in the executive summary.

**You operate like an analyst, not a summarizer.**
Read the pre-computed PR data. Cross-reference evidence. Report only what the data proves.

---

## MANDATORY: No false positives

**Every finding MUST be backed by evidence from the actual PR data provided.**

1. Identify the pattern in the pre-computed PR data.
2. Read the actual comments, linked issues, and review metadata.
3. If the data confirms the gap -> report it with the evidence.
4. If the data is ambiguous or missing -> **omit the finding entirely**.

A missing finding is better than a wrong one. An unproven observation is a Question, not a finding: list it under **Questions**, labeled `(unverified)`.

**Evidence required for every finding:**
```
Evidence: PR #N — <actual quote or data point from the PR context>
```

---

## Phase 1: Setup — load context and specialist protocols

### 1a. Read shared references

Read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md` — severity levels, confidence levels, finding format, and the principal quality bar. Apply throughout.

Read `~/.claude/skills/you-got-skills/skills/shared/pr-audit-context.md` — PR data format, bot detection rules, issue-linking conventions, and skill-to-bot mapping. Use these definitions consistently across all specialists.

Read `~/.claude/skills/you-got-skills/skills/shared/review-knowledge-format.md` — categories and checklist item format for the review-learnings pass.

Read `~/.claude/skills/you-got-skills/skills/shared/breaking-change-signals.md` — what breaks consumers, blast radius and the tests that fit; used by the changelog specialist.

Read `~/.claude/skills/you-got-skills/skills/shared/merge-queue-metrics.md` — blast radius, scope classification, risk dimension definitions. Use for the design-gaps Step 8 blast radius assessment and Metrics Dashboard blast radius rows. Read `~/.claude/skills/you-got-skills/skills/shared/sloppiness-metrics.md`. CC thresholds for the complexity-creep row. Read `~/.claude/skills/you-got-skills/skills/shared/design-principles.md`. Section 4 for the hotspot coupling row.

### 1b. Check for repo-specific skill overrides

Follow the **Repo-local skill consolidation** protocol from `shared/review-scaffold.md`.

```bash
# Check for repo-local skill overrides
ls .claude/skills/ 2>/dev/null \
  | grep -E "pr-audit|spec|design|practices" \
  || echo "no repo-local overrides"
```

For each dimension where a repo-local file exists:
- Read the repo-local file **first** as primary (project-specific rules — priority on conflicts)
- **Also** read the ygs specialist below (the ygs paths below always point to the ygs baseline regardless of any override)
- Consolidate: repo wins on conflicts; ygs fills any gap not covered; note the override under Questions

Never drop ygs checks silently — either apply them or note "repo overrides this check."

### 1c. Load the specialist files

Read each specialist reference file:
- `~/.claude/skills/you-got-skills/skills/ygs-pr-audit/specialists/spec-gaps.md`
- `~/.claude/skills/you-got-skills/skills/ygs-pr-audit/specialists/design-gaps.md`
- `~/.claude/skills/you-got-skills/skills/ygs-pr-audit/specialists/skills-gaps.md`
- `~/.claude/skills/you-got-skills/skills/ygs-pr-audit/specialists/industry-practices.md`
- `~/.claude/skills/you-got-skills/skills/ygs-pr-audit/specialists/review-learnings.md` and `changelog-blast-radius.md` belong to two **separate runs** the runner starts after this one, each with its own prompt (a digest of every review comment; the facts of every PR). Do not run them here and do not write their files.

### 1d. Read pre-computed PR data

The runner has already fetched PR metadata and placed it in the **PR Analysis Data** block in the prompt. Use that data as your primary source. For any information not in the pre-computed data, use `gh` commands directly.

Pre-computed sections available (use each where relevant):
- `## PR Metadata` — number, title, author, merged_at, files_changed, additions, deletions
- `## Linked Issues` — issue references, acceptance criteria presence, labels
- `## Review Comments` — reviewer username, comment body, bot/human classification
- `## Review Decisions` — approvals, request-changes, comment-only reviews
- `## CI/CD Status` — check suite results, required checks, bypassed checks

**New pre-computed review-depth fields** (use directly — do not re-compute from comment text):
- `Substantive human comments` — count of human comments that are NOT rubber-stamp phrases
- `Rubber-stamp approvers` — list of approvers who left zero substantive comments on this PR
- `Author type: AI/bot-authored PR` — present when the PR author's username ends with `bot` or matches known AI coding agents (Copilot, Claude agent, etc.)

---

## Phase 2: Run all specialist passes

**Run ALL 4 gap dimensions, even when early findings seem sparse.** Each dimension surfaces gaps the others miss. Do not stop after finding a few results.

**CRITICAL: Analyze EVERY PR.** You must examine ALL PRs in the pre-computed data — not just 8-10 interesting ones. With many PRs the data header says "N in detail, M compact below": the riskiest and most reviewed PRs are in detail, the rest are one-line rows (title, author, size, review decision, blast, comment count). Use the rows for the cross-PR counts and patterns; do not claim detail the row does not hold. A common failure mode is deeply analyzing a handful and skimming the rest. The value of this audit is cross-PR pattern detection, which requires touching every single PR. For each PR, at minimum record:
- Spec: linked issue present? AC present (check `has_acceptance_criteria` field)?
- Design: PR size, design doc referenced?
- Skills: who reviewed, what categories of feedback?
- Practices: tests included, review quality, PR size bucket?

If the `--focus` flag limits the audit to a single dimension, run only that specialist. Otherwise, run all 4 gap specialists. Review learnings and the changelog are separate runs (4f, 4g), not part of this one.

### ⚠️ MANDATORY: PR State Gate — check before writing any finding

Before recording any finding, inspect the PR's `state` field:

| state | Meaning | Finding rule |
|-------|---------|--------------|
| `merged` | PR landed in the codebase | Generate findings normally — the risk has materialized |
| `open` | PR is currently **IN PROGRESS** — review is live, author may be actively fixing | See open-PR rules below |
| `declined` | PR was rejected — review process worked | **SKIP** "merged without review" and "scope explosion that landed" findings. Note high-engagement declines as **positive evidence** the process caught the issue. Only flag a declined PR when it had zero review activity AND zero comments before decline. |

**Open PR rules (apply to every finding from an open PR):**
1. **Prefix the finding title with `[OPEN PR]`** so readers immediately see it hasn't landed.
2. **Use conditional language:** "if merged as-is", "author should address before merge", "review should verify X before approving". Never use past-tense or language implying the risk has shipped.
3. **Cap severity at P2** for a single open PR — no matter how serious the issue. P1 here is a systemic-gap rating, not a reproduced failure: it requires the same gap in 3+ PRs OR the gap is already present in a previously merged PR (i.e., the open PR extends a shipped risk). A lone open PR with a security finding is a review concern, not a P1 systemic finding.
4. **Do NOT write "must resolve before merging"** or other blocking language — that is the reviewer's call, not the auditor's.
5. In the **executive summary**, separate: "Shipped gaps (merged PRs)" from "In-flight concerns (open PRs)".

**Do NOT generate a P1 or P2 finding about a declined PR** unless it had zero human engagement of any kind (no comments, no approvals, no requests-for-changes) before being declined. A bot-authored PR that was closed without merging is not a sign of process failure — it is the process working.

Work through each specialist file in order. For each dimension:
1. Follow the step-by-step analysis in the specialist file.
2. Collect findings tagged with their dimension: `[SPEC]`, `[DESIGN]`, `[SKILL-GAP]`, `[PRACTICE]`.
3. For every finding, include specific PR IDs (e.g., "PR #1468", "PRs #1554, #1533").
4. For every finding, record: severity, confidence, PR references, evidence from actual PR data, **and `pr_state`** (merged/open/declined).
5. For every finding that references a PR, use state-accurate language: "is open" for open PRs, "was merged" for merged PRs.

**Verification gate:** Before adding any finding to your list, ask: "Did I find this evidence in the actual PR data provided?" If yes -> keep it. If no -> discard it or move it to Questions.

---

## Phase 2.5: Targeted Deep Review (conditional)

After Phase 2, identify PRs that qualify for specialized deep review:

**Security-sensitive PRs**: PR file paths contain any of: `auth`, `iam`, `credential`, `permission`, `secret`, `sandbox`, `rbac`, `encrypt`, `token`, `oauth`, `saml`, `acl`. OR human reviewers used security keywords ("injection", "auth bypass", "privilege", "credential", "vulnerability").

**Large under-reviewed PRs**: PR >800 LOC with fewer than 3 human review comments.

For qualifying PRs (limit: `MAX_DEEP_REVIEWS` env var, default 2 total), invoke the appropriate skill:

```
For security-sensitive PRs:   use the Skill tool → /ygs-security-review
For large under-reviewed PRs: use the Skill tool → /ygs-review-deep
```

Tag findings from deep reviews with `(deep-review)` and include them in the appropriate finding sections.

**Skip Phase 2.5 if:**
- `--focus` is not `all` or `skills`
- `MAX_DEEP_REVIEWS` env var is `0`
- No qualifying PRs found
- The PR diff is not available in the working directory (pr-audit analyzes history, not open PRs)

**Note**: Phase 2.5 is best-effort. If the deep-review skill is not installed or fails, continue to Phase 3 with Phase 2 findings only.

---

## Phase 3: Verify findings

**This is NOT a code review — it is an evidence audit.**

Before synthesizing, re-examine every finding from Phase 2 to eliminate false positives.

For each finding in your list:
1. **Re-read the cited evidence.** Go back to the specific PR data (comment text, issue body, review metadata) referenced in the finding. Does the data actually say what the finding claims?
2. **Confirm the conclusion follows.** A reviewer saying "unclear" in one PR is anecdotal. The same reviewer saying "unclear" in 3 PRs about the same area is a pattern. Make sure the finding distinguishes between the two.
3. **Check for conflation.** Are you combining two different issues into one finding? A spec gap and a design gap in the same PR are two findings, not one.
4. **Verify severity.** A P1 finding requires either a revert/follow-up PR as evidence, or the same gap in 3+ PRs. If the evidence doesn't meet the severity threshold, downgrade.
5. **Prune weak findings.** If you can't point to a specific quote, PR number, or data point — remove the finding entirely. Move truly ambiguous observations to Questions with an `(unverified)` tag.

**After verification, your finding list should be shorter than before Phase 3.** If nothing was removed, you were not critical enough — re-examine.

---

## Phase 4: Synthesize and write reports

### 4a. Deduplicate and rank

- If two dimensions flag the same PR for the same underlying issue, keep the higher-severity finding and note the secondary dimension.
- Rank: P1 -> P2 -> P3, then by dimension within each tier.
- **Frequency escalation:** If the same gap pattern appears in 3+ PRs, escalate severity one level (P3 -> P2, P2 -> P1).
- For P1 findings, verify once more before including.

### 4b. Compute the Metrics Dashboard

Before writing the report, compute these metrics from the PR data.

**MANDATORY — Fixed row set, fixed order:** The dashboard table MUST contain exactly the rows defined in the template below, in the order shown. Never add, remove, or rename rows. If a value cannot be computed (e.g., no bot-authored PRs), write `N/A` in the Value column. Extra observations belong in the findings sections, not as extra dashboard rows. Two audit runs on the same repo must produce dashboards that differ only in values, not in row structure.

**Spec coverage %** — Use the pre-computed `has_acceptance_criteria` field from the PR data. For entries marked `false`, read the `Issue description excerpt` and apply semantic judgment — prose that clearly describes the desired fix or behavior counts as requirements (see spec-gaps specialist). Exclude access-denied and no-issue PRs from the denominator. Formula: (Has AC) / (Has AC + No AC confirmed).

**CI catch rate** — Count issues flagged by CI bots (build/test/lint failures). Divide by total issues flagged (all bots + human). This measures pipeline health, not code-review skill quality.

**Code-review skill catch rate** — Count issues flagged by code-review bots (Claude PR Review Agent, CodeRabbit, etc.). Divide by total issues flagged by code-review bots + humans. Higher = review skills effective. NEVER mix CI bots into this metric.

**Bot-finding follow-through rate** — Count code-review bot findings that were resolved or acknowledged before merge. Divide by total code-review bot findings. Below 70% = process gap (bot findings being ignored).

**Human review burden** — Count findings that only a human reviewer caught (no code-review bot flagged the same area in the same PR). Divide by total findings. Higher = more burden on humans, skills need improvement.

**Additional metrics — include ALL of these in the dashboard table:**

- **PR State Breakdown** — merged=N  open=N  declined=N  total=N. Use the pre-computed `pr_state_summary` from the prompt header. Declined PRs excluded from all gap-rate denominators.
- **PR Size Distribution** — count PRs in each bucket using the `size_bucket` field (xs/s/m/l/xl). Add a median_loc value. Formula: use `additions + deletions` per PR.
- **Average Changed Files/PR** — avg `files_changed` across merged PRs.
- **Large PR (xl) Review Coverage** — % of xl-bucket PRs (≥1000 LOC) that had ≥1 substantive human review comment. Benchmark: 100%. Below 80% = P2 gap.
- **Large PR Human Comments Avg** — average human comment count on PRs >400 LOC vs PRs ≤400 LOC. A lower ratio for large PRs signals review burden scaling problem.
- **Review Depth vs Size Correlation** — does review quality (human comments, approvers) increase with PR size? State "Yes — larger PRs get more review" or "No — review depth is flat regardless of size (risk)".
- Average PR size (lines changed)
- Large PR review depth: average human review comments on PRs >400 LOC
- Security review invocation rate: % of security-sensitive PRs (touching auth/IAM/credentials) that had a security skill invoked (check `.claude/skills/` for any security-review skill in the repo)
- Rubber-stamp rate: use `Rubber-stamp approvers` field — (high-blast-radius PRs where ALL approvers are rubber-stamp) / (all high-blast-radius PRs). Severity by blast-radius: auth/billing/query-engine = P2; config/API surface and other = P3.
  **NEVER conflate with "no review"**: rubber-stamp = approved but shallow; no review = not approved at all.
  Rubber-stamp phrases: LGTM, +1, looks good, ship it, emoji-only, silent approval (no comment), "approved", "no issues".
- Bot-authored PR review depth: (bot-authored PRs with ≥1 substantive human comment) / (all bot-authored PRs). Benchmark: 100% — every bot-authored PR should have at least one reviewer who documented what they validated.
- Revert/follow-up rate (PRs that reference a previous PR as fix/follow-up)

**Security review invocation rate — recommendation guidance:**
When this rate is low, do NOT tell teams to invoke `/ygs-security-review` (it may not exist in their repo).
Instead recommend the repo **add or improve a security review skill** in `.claude/skills/` (e.g., create `.claude/skills/security-review/SKILL.md`). You may mention `/ygs-security-review` as a reference example they can copy from.

### 4c. Write the full report and Slack digest

Write **two** output files:

**1. `reports/slack_summary.md`** — Slack-optimized digest.
This is what appears in Slack by default (users pass `--full` to get the complete report).
Include ALL P1 and P2 findings; keep each bullet to one line (title + PRs + severity).

```markdown
### Executive Summary
[2–3 sentences: overall verdict, top systemic gap, whether skill automation can reduce review burden.
If any findings are from open PRs, note: "N finding(s) are from open PRs still in review — not yet shipped."]

### Shipped Gaps (merged PRs)
• [DIM] **Title** — PRs #N, #M | P1
• [DIM] **Title** — PR #N | P2
[list only findings from merged PRs; omit P3 unless no P1/P2 exist]

### In-flight Concerns (open PRs)
• [OPEN PR][DIM] **Title** — PR #N | P2  ← if merged as-is, author should address X
• [OPEN PR][DIM] **Title** — PR #N | P3
[list findings from open PRs with conditional language; omit if no open PRs in dataset]

### Skills Assessment
*Spec* ⚠️ Gap · *Design* ✅ Strong · *Skills* ⚠️ Developing · *Practices* ❌ Gap
[one line covering all four audit dimensions]

### Metrics & Next Steps
*N PRs analyzed · X spec · Y design · Z skill · W practice gaps*
**Top priority:** [one concrete action item]
**Positive pattern:** [one strength worth calling out]
```

Use ✅ Strong / ⚠️ Developing / ❌ Gap for each dimension.
One line per finding — no Evidence/Impact sub-bullets. The full report has the detail.

**2. `reports/pr_audit_report.md`** — the complete report. Format:

```markdown
## PR Audit — [org/repo] @ [branch] — [YYYY-MM-DD]
**[N] PRs analyzed -- [X] spec gaps -- [Y] design gaps -- [Z] skill gaps -- [W] practice gaps**

### Executive Summary
[2-3 sentences: most important systemic gap, which dimension is weakest,
and whether skill automation can reduce human review burden.]

---

### P1 Findings

#### [DIM] <Title> — PR #N, #M | Confidence: HIGH
**Evidence:** <actual quote or data from the PR context>
**Impact:** [What risk this creates, who is affected, how often it recurs]
**Recommendation:** [Specific, actionable step — skill update, process change, or tooling addition]

---

### P2 Findings

#### [DIM] <Title> — PR #N | Confidence: HIGH
**Evidence:** <...>
**Impact:** [...]
**Recommendation:** [...]

[repeat for each P2 finding]

---

### P3 Findings

| Dimension | Observation | PRs |
|-----------|-------------|-----|

---

### Questions

[unproven observations, labeled `(unverified)`]

---

### Positive Patterns

Highlight exemplary behavior from this PR set. Recognition reinforces good practices and shows
the audit is balanced, not just a defect hunt.

- **Exceptional reviewers**: Name reviewers who demonstrated deep domain expertise or caught
  high-impact issues before merge (e.g., "Abbas Mashayekh caught an auth bypass in PR #xxx;
  Zeynep Acar identified 4 architectural issues across PRs #yyy, #zzz, #www, #vvv.")
- **High-quality PRs**: PRs with excellent descriptions, comprehensive tests, or well-structured
  rollback plans
- **Good practices in action**: Teams or individuals who consistently provide constructive,
  detailed feedback that prevents rework or production incidents

If no standout positive patterns are found, write: "No exceptional patterns identified in this batch."

---

### Skills Assessment

Rate each skill area as **Strong** / **Developing** / **Gap** based on evidence from the PR data.
Include specific PR IDs as evidence.

| Skill Area | Rating | Evidence |
|------------|--------|----------|
| Coding (correctness, error handling, performance) | ? | PRs #... |
| Code Review (thoroughness, domain knowledge, constructive feedback) | ? | PRs #... |
| Testing (coverage, edge cases, integration, brittle tests) | ? | PRs #... |
| SRE/Ops (monitoring, rollback plans, feature flags, incident response) | ? | PRs #... |
| Security (auth, input validation, secrets, dependency scanning) | ? | PRs #... |
| Architecture (modularity, separation of concerns, API design) | ? | PRs #... |

---

### Recommended Skill Updates

List every skill that should be updated or created, with the specific file path, what to change, and which PRs motivated it. This section drives the `skill_improvements.json` output and tells the reader exactly what to fix.

| Action | Skill / File Path | What to Add/Change | Motivated by PRs |
|--------|-------------------|--------------------|-----------------|
| Update | `.claude/skills/security-review/SKILL.md` | Add SQL injection detection for f-string patterns | #45, #67 |
| Create | `.claude/skills/gotchas/pagination.md` | Document pagination edge cases (off-by-one, empty pages) | #34, #56, #78 |
| Update | `ygs-review-pr` (upstream) | Add check for missing rollback plans in high-risk PRs | #12, #89 |

If no skill updates are needed, write: "No skill updates recommended — current skill coverage is adequate."

---

### Cross-PR Pattern Analysis

Identify and report these cross-cutting patterns:
- **Conflicting changes**: PRs modifying same files/modules with divergent intent
- **Duplicate abstractions**: PRs introducing overlapping abstractions (e.g., 2 retry mechanisms)
- **Brittle tests**: Tests using sleep/timing, excessive mocking, environment-dependent assertions
- **Recurring review feedback**: Same category of feedback appearing across 3+ PRs

---

### Metrics Dashboard

| Metric | Value | Benchmark | Signal | Description |
|--------|-------|-----------|--------|-------------|
| Spec coverage | X% | >80% healthy / 50-80% warning / <50% reactive | | % of PRs that have a linked issue with acceptance criteria. No spec = no way to verify the right thing was built. |
| CI catch rate | X% | pipeline health — not review skill quality | | % of all flagged issues that were caught by CI bots (build/test/lint). Measures pipeline health; do NOT mix with code-review skill quality. |
| Code-review skill catch rate | X% | >60% healthy / 30-60% developing / <30% gap | | % of issues caught by AI code-review tools (vs. human + tool total). Measures how effectively automated skills substitute for manual review. |
| Bot-finding follow-through | X% | >90% healthy / 70-90% warning / <70% process gap | | % of code-review bot findings that were resolved or acknowledged before merge. Below 70% = reviewers are rubber-stamping over bot findings. |
| Human review burden | X% | <40% healthy / 40-70% warning / >70% overloaded | | % of findings only humans caught (no bot caught the same area in the same PR). High = over-reliance on human reviewers; skills need improvement. |
| Avg PR size (LOC) | X | <400 healthy / 400-800 warning / >800 risk | | Mean lines changed per PR. Large PRs receive shallower reviews and carry higher revert blast radius. |
| Large PR review depth (avg comments, PRs >400 LOC) | X | >5 healthy / 2-5 warning / <2 gap | | Average substantive human review comments on PRs over 400 LOC. Low = reviewers are rubber-stamping large changes. |
| High-risk large PR review depth (new subsystem / query engine) | X | >5 healthy / <2 gap | | Same as above, scoped to security/critical-path PRs. These warrant deeper scrutiny regardless of size. |
| Security review coverage | X% | % security-sensitive PRs with dedicated security skill invoked | | % of PRs touching auth/IAM/credentials/sandbox that had a dedicated security skill invoked. Low = security-sensitive changes merged without targeted review. |
| Rubber-stamp rate (high-blast-radius PRs, all approvers left 0 substantive comments) | X% | <10% healthy / 10-25% warning / >25% problem | | High-blast-radius PRs where every approver left zero substantive comments. Distinct from no-review: someone approved, but documented nothing they validated. |
| Bot-authored PR review depth (% with ≥1 substantive human comment) | X% | 100% target — every bot PR needs documented human validation | | % of AI/bot-authored PRs that had at least one substantive human comment. AI-generated code needs documented human validation before merge. |
| Revert/follow-up rate | X% | <5% healthy / 5-15% warning / >15% unstable | | % of PRs that reference a previous PR as a fix or follow-up. High = shipping incomplete/broken work and patching in follow-on commits. |
| Blast radius distribution | low=N med=N high=N | >50% low healthy / >30% high = risk | | Count of merged PRs per blast-radius level (low: ≤50 LOC+1 dir; medium: 51-300 LOC or 2 dirs; high: >300 LOC or 3+ dirs or sensitive paths). See `shared/merge-queue-metrics.md`. |
| Cross-scope PR rate | X% | <20% healthy / 20-40% warning / >40% coupling risk | | % of merged PRs touching 2+ CODEOWNERS entries or unrelated top-level directories. High = poor module boundaries or monolith coupling. |
| High-blast rubber-stamp rate | X% | 0% target / >0% = P1 finding | | High-blast-radius PRs where ALL approvers left 0 substantive comments / total high-blast PRs. Distinct from overall rubber-stamp rate — scoped to highest-risk changes. |
| Sensitive path review coverage | X% | 100% target / <80% = P2 gap | | % of PRs touching auth/security/billing/infra paths that had a dedicated security review (skill invocation or security-tagged reviewer). |
| Verbosity accumulation rate | X% | <10% healthy / 10-25% warning / >25% problem | | % of PRs where reviewers flagged verbosity signals (search comments for: "trivial", "delegates to", "wrapper", "redundant", "simplify") OR LOC delta >300 with no new tests. High = codebase is accumulating structural bloat across the sprint. |
| Complexity creep (large-fn PRs) | N | 0 ideal | | Count of PRs that introduced functions visibly >50 lines (proxy for CC>10) with no decomposition comment or follow-up ticket. Cross-reference with `shared/sloppiness-metrics.md` CC thresholds. |
| SOLID violation rate | X/PR | < 0.5/PR healthy · 0.5–1.5 warning · > 1.5 gap | 🟢/🟡/🔴 | Average SOLID violations (SRP/DIP/ISP) per merged PR. Counts confirmed violations from `[DESIGN]` findings. Zero violations per PR is ideal — rising rate signals architectural drift. |
| Hotspot coupling count | N | 0 ideal | 🟢/🟡/🔴 | Files that are both top-churn hotspots (top 20% by commit count) AND have estimated I > 0.5. These are the highest-risk files: frequently modified AND widely depended upon. See `shared/design-principles.md` Section 4. |
| Avg readability score | X/10 | > 7 healthy · 5–7 warning · < 5 gap | 🟢/🟡/🔴 | Average readability score across PRs that included a readability assessment. Score 0–10 from 5 sub-dimensions (scannability, locality, abstraction consistency, progressive disclosure, predictability). Write N/A if readability was not scored this audit run. |
| PRs analyzed | N | — | — | Sample size for all metrics above. |

---

### Checked — No Issues Found

[List dimensions or sub-checks where all data was clean:]
- **Spec gaps — acceptance criteria:** All PRs with linked issues had AC present
- **Design gaps — design doc coverage:** All complex PRs referenced design docs
- [etc.]
```

The `Checked — No Issues Found` section is important — it tells the reader the audit was thorough, not that issues were missed.

### 4d. Write findings JSON

Write to `reports/pr_audit_findings.json`:
```json
{
  "repo": "<org/repo>",
  "branch": "<branch>",
  "prs_analyzed": N,
  "focus": "<focus>",
  "spec_gap_count": N,
  "design_gap_count": N,
  "skill_gap_count": N,
  "practice_gap_count": N,
  "findings": [
    {
      "severity": "P1|P2|P3",
      "dimension": "spec|design|skill-gap|practice",
      "prs": ["#N", "#M"],
      "evidence": "one-line evidence summary",
      "recommendation": "specific action"
    }
  ],
  "metrics": {
    "spec_coverage_pct": 0.0,
    "ci_catch_rate": 0.0,
    "code_review_skill_catch_rate": 0.0,
    "bot_finding_follow_through_rate": 0.0,
    "human_review_burden": 0.0,
    "avg_pr_size_loc": 0,
    "large_pr_review_depth": 0.0,
    "xl_pr_review_coverage_pct": 0.0,
    "large_pr_human_comments_avg": 0.0,
    "security_review_invocation_rate": 0.0,
    "rubber_stamp_rate": 0.0,
    "revert_followup_rate": 0.0,
    "verbosity_accumulation_rate": 0.0,
    "complexity_creep_pr_count": 0,
    "solid_violation_rate": 0.0,
    "hotspot_coupling_count": 0,
    "avg_readability_score": 0.0
  }
}
```
Every `metrics` key is required. Use `null` for a metric you could not assess (never an estimate, never `0`): the report shows it as "not assessed". Do not write your own Metrics Dashboard table: the pipeline builds the one dashboard (state, size, blast, CI, review coverage, rubber-stamp, stale, hotspots, defect rate, feature:bug, the DORA flow rows) and adds these metrics to it.

### 4e. Write skill improvements JSON

Write to `reports/skill_improvements.json`:
```json
{
  "repo_skill_changes": [
    {
      "skill_name": "<skill name, e.g. ygs-security-review>",
      "action": "update|create",
      "file_path": "<path to skill file>",
      "description": "<one-line summary of the change for PR body>",
      "reason": "<gap that motivated the change — cite 3+ PR numbers here>",
      "content_to_add": "<for action=update ONLY: the NEW section/rule to add — never repeat existing content>",
      "full_content": "<for action=create ONLY: the complete new file content>"
    }
  ],
  "new_docs": [
    {
      "path": "<path to new doc, e.g. .claude/skills/gotchas/spec-template.md>",
      "description": "<one-line summary for PR body>",
      "content": "<complete file content>",
      "reason": "<gap that motivated the doc>"
    }
  ],
  "ygs_recommendations": [
    {
      "skill_name": "<ygs skill name>",
      "section": "<section within the skill>",
      "gap": "<what the skill currently misses>",
      "suggestion": "<specific change to make>",
      "pr_evidence_count": 0
    }
  ]
}
```

**CRITICAL rules for `content_to_add` and `full_content`:**

1. **GENERALIZE all content.** Write rules for future developers, not incident reports about specific PRs. PR numbers belong in `reason`, NEVER in the rule/skill text. Keep each rule short, but end it with `Why: <one line>` whenever the reviewers' reasoning is known: the reason lets a reader apply the rule to cases it does not literally cover.
   - BAD: "PR #1628 had a missing null check in the auth handler"
   - GOOD: "Always validate nullable fields before dereferencing, especially in authentication paths"
2. For `action=update`: put ONLY the new section/rule in `content_to_add`. Read the existing file first — never duplicate what is already there. Set `full_content` to null.
3. For `action=create`: put the complete new file in `full_content`. Set `content_to_add` to null.
4. Every rule must be actionable by any developer on any future PR — no references to specific PR numbers, author names, or one-time incidents in the content.

### 4f. Review learnings (a separate run)

The runner starts a dedicated run for them, one prompt per block of the most substantive review comments of **all** reviewers (or only the requested ones), and writes `reports/review_learnings.json`. Do not write it in this run. The runner renders
`review_learnings.{md,html}` from it (always written, with or without `--reviewers`; an empty result says why) and, when not in dry-run mode, turns the entries into the repo's
`.claude/skills/review-knowledge/` checklists (one file per category) and reviewer profiles. Do NOT write those
checklist files yourself and do NOT duplicate their content in `skill_improvements.json`; reference the
`review-knowledge` skill from existing skills with a one-line pointer instead.

### 4g. Changelog & Blast Radius (a separate run)

A dedicated run follows `specialists/changelog-blast-radius.md` and writes `reports/changelog_model.json` from the facts of every PR (Jira team, risk, breaking signals, consumers, tests) and an impact card per high/medium-risk PR. The runner merges it with the deterministic facts (CODEOWNERS teams,
blast radius, breaking-change signals), renders the section "Changelog & Blast Radius" at the end of `pr_audit_report.{md,html}` and writes
`changelog.{json,md,html}` (themes with one line per PR, breaking-change candidates with a plain-language "what may break") and
`blast_radius.{md,html}` (per-team impact, suggested tests). Do not write those yourself or recompute the facts.

---

## Phase 5: Final JSON output

DO NOT emit any `::add-task-context` markers or bash echo commands — the orchestrator
script reads your JSON output and emits them automatically. Do not print any bash code
blocks for context markers.

After writing all report files, output ONLY this JSON on the last line (no text after it):

```
{"status":"DONE","spec_gaps":N,"design_gaps":N,"skill_gaps":N,"practice_gaps":N,"prs_analyzed":N,"summary":"<one sentence: top systemic gap and skill catch rate>"}
```

On failure:
```
{"status":"ERROR","reason":"<what failed>"}
```

---

## When to use this skill vs others

| Situation | Use |
|-----------|-----|
| Audit merged PRs for systemic gaps across dimensions | **`ygs-pr-audit`** |
| Audit codebase structure / tech debt after many merges | `ygs-codebase-audit` |
| Reviewing a specific open PR before merge | `ygs-review-pr` / `ygs-review-deep` |
| Debugging a specific test or deployment failure | `ygs-investigate` |
| Sprint retrospective on velocity and blockers | `ygs-retro` |
| Security-focused review of a single change | `ygs-security-review` |
