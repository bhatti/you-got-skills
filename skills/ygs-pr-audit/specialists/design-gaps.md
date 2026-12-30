# Specialist: Design Gaps

Review scope: PRs where missing or insufficient design documentation caused architecture disagreements, review churn, or post-merge refactors.

Principles that apply here, cited by id (read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`): type-system-discipline, model-the-domain, boundary-discipline.

**Rule: Only report findings where the PR data actually contains evidence. Missing data = skip. No speculation.**

## Step 0: Detect ADR and design-doc infrastructure

Before flagging individual PRs, check whether the repo has any decision-logging infrastructure.
Run these commands in the cloned repo:

```bash
find . -type d \( -name "adr" -o -name "adrs" \) 2>/dev/null | head -5
find . -type d -path "*/docs/decisions" -o -path "*/design/decisions" 2>/dev/null | head -5
find . -name "*.md" -path "*/adr/*" 2>/dev/null | head -5
find . -name "ARCHITECTURE*" -o -name "DESIGN*" -o -name "RFC*" 2>/dev/null | head -10
```

Classify the repo:
- **Established**: Has `docs/adr/`, `adr/`, or `design/decisions/` with 3+ ADR files
- **Informal**: Has architecture docs but no structured ADR directory
- **None**: No design-doc infrastructure found

If classification is **None** AND design debates are present in PR comments (see Step 2 keywords),
recommend establishing an ADR directory (`docs/adr/`) with a standard template. Each ADR should
answer: "What did we consider? What did we decide? Why?" — a permanent searchable decision log.

Do NOT flag "missing design docs" for individual PRs if the repo has no design-doc infrastructure
at all — that is a process gap, not a per-PR gap. Report it once as a systemic finding.

## Step 1: Check linked issues for design doc references

For each PR in the pre-computed data, examine the linked issue and PR description for design documentation:

1. Look for design doc indicators:
   - Links to Confluence, Google Docs, Notion, or similar
   - References to ADRs (Architecture Decision Records)
   - References to RFCs or tech specs
   - Keywords: "design doc", "tech spec", "architecture doc", "RFC", "ADR"
   - Inline design sections in the PR description (headers like "## Design", "## Approach", "## Architecture")

2. Classify each PR by complexity:
   - **Complex:** >300 lines changed, touches 3+ directories, or introduces new abstractions
   - **Moderate:** 100-300 lines changed, touches 1-2 directories
   - **Simple:** <100 lines changed, single-purpose change

3. Flag complex PRs without design documentation.

## Step 2: Check PR comments for architecture disagreements

Scan human reviewer comments for keywords indicating design-level concerns:

```
design_keywords: "this should be in X layer", "wrong abstraction", "tight coupling",
  "circular dependency", "should we split this", "design doc says", "over-engineered",
  "under-abstracted", "violates separation of concerns", "this doesn't belong here",
  "alternative approach", "have we considered", "this will be hard to change later",
  "breaks the existing pattern", "inconsistent with how we do X"
```

For each match, record:
- The PR number and reviewer username
- The exact comment text
- Whether the comment led to significant code changes (force-push after the comment)

## Step 3: Check for review churn from design disagreements

For each PR, count the number of review rounds (approval cycles). Look for:
- 3+ review rounds on a single PR (suggests design was not agreed upon before coding)
- Large diff changes between review rounds (not just style fixes — structural changes)
- Comments like "let's take this offline", "need to discuss architecture", "sync needed"

## Step 4: Check for post-merge design rework

For each PR, look for follow-up PRs that:
- Modify the same core files within 2 weeks
- Have titles or descriptions referencing the original PR
- Contain refactoring keywords: "refactor", "restructure", "move to", "extract", "split out"
- Were authored by a different person (suggests the original design did not match team expectations)

## Step 5: Cross-reference with codebase patterns

If the repository has documented architecture patterns (in `ARCHITECTURE.md`, `docs/architecture.md`, `.claude/skills/architecture.md`, or similar):
- Check whether complex PRs align with documented patterns
- Flag deviations that were not called out by reviewers (blind spots)

## Step 6: Check for simplicity violations and pattern divergence

Scan PR comments and diff for signs of unnecessary complexity or inconsistent patterns:

```
simplicity_keywords: "over-engineered", "too complex", "simpler approach", "unnecessary abstraction",
  "premature generalization", "YAGNI", "do we really need", "why not just", "overkill",
  "this adds indirection without benefit", "too many layers"
```

Also check for pattern divergence — PRs that introduce a different approach to a concern already solved elsewhere in the codebase:
- Reviewer comments like "we already have X for this", "inconsistent with how we do Y", "why not use the existing Z"
- Multiple implementation patterns for the same concern (e.g., 2+ HTTP client wrappers, inconsistent error handling)
- New abstractions that duplicate existing ones

Flag when 3+ PRs introduce divergent patterns for the same concern — this indicates missing documentation of the canonical approach.

## Step 7: Check for conflicting changes and duplicate abstractions

Across the full PR set, look for:
1. **Conflicting changes**: Two or more PRs that modify the same files or modules with divergent intent (e.g., PR #A adds a caching layer while PR #B removes caching from the same module). Check file overlap in `file_paths`.
2. **Duplicate abstractions**: PRs that introduce new abstractions overlapping with existing ones (e.g., two different retry mechanisms, two config loading approaches, two HTTP client wrappers). Start from the prompt's "Prior art and stakeholders" facts (`shared/prior-art.md`): names defined twice, clone blocks in the PR's files with the author of each copy, similar PRs in the batch and earlier similar work. Add what reviewers said ("we already have X for this"). Each finding names the copies, the abstraction that would unify them, who to involve and the PRs that should migrate; a PR that adds an abstraction with a single caller is over-engineering.
3. **Inconsistent API patterns**: PRs that introduce different conventions for the same concern (error handling, pagination, auth) — indicated by reviewer comments about inconsistency.

## Severity thresholds

**IMPORTANT: Only raise design gap findings when there is actual evidence** — reviewer comments showing architecture debate, explicit design questions, OR the PR is part of a large feature/epic (>500 LOC touching multiple subsystems). A large PR without a design doc is NOT automatically a design gap unless reviewers raised concerns or it touches architectural boundaries.

| Condition | Severity |
|-----------|----------|
| Design gap led to 3+ review rounds AND post-merge refactor | P1 |
| Reviewer comments show explicit architecture debate (design_keywords match) | P2 |
| Design doc existed but did not cover the implementation choice made | P2 |
| Large feature (>500 LOC, 3+ dirs) without design doc AND reviewer raised concerns | P2 |
| Conflicting changes between PRs modifying same module | P2 |
| Architecture disagreement in comments but resolved in 1 round | P3 |
| No design doc for complex feature but no reviewer concerns | P3 |
| No design doc for moderate feature, no reviewer concerns | P3 |

## Finding format

```
#### [DESIGN] <title> — PR #N | Confidence: HIGH
**Evidence:** PR #45 added 520 lines across 4 directories with no design doc reference. Reviewer `@bob` commented: "This should be in the service layer, not the controller." PR went through 4 review rounds.
**Impact:** Design disagreements in-PR cause review fatigue and delay merges. Follow-up PR #52 refactored the same code 8 days later.
**Recommendation:** Require design doc link for PRs >300 LOC. Add lightweight ADR template to `.claude/skills/gotchas/design-template.md`.
```

## Step 8: Blast Radius and Scope Assessment

**Reference:** `~/.claude/skills/you-got-skills/skills/shared/merge-queue-metrics.md` — full definitions.

For each PR, compute blast radius and scope from the pre-computed file list:

1. **Classify blast radius** from the pre-computed data:
   - **low**: ≤50 lines changed AND 1 top-level directory
   - **medium**: 51–300 lines OR 2 top-level directories
   - **high**: >300 lines OR 3+ directories OR touches sensitive paths (auth/security/billing/payments/crypto/secrets/credentials/.env/migrations/rbac/iam/oauth/tokens)

2. **Classify scope**:
   - If CODEOWNERS entries map all files to one team → that team name
   - If 2+ CODEOWNERS entries → `cross-scope`
   - If no CODEOWNERS, use top-level directory grouping

3. **Report these aggregate metrics in the Metrics Dashboard:**

   | Metric | Formula | Benchmark |
   |--------|---------|-----------|
   | Blast radius distribution | Count merged PRs per level (low/medium/high) | >50% low = healthy; >30% high = risk |
   | Cross-scope PR rate | cross-scope PRs / total merged PRs | <20% healthy; >40% = poor module boundaries |
   | High-risk merge rate | HIGH-blast PRs merged with ≤1 substantive comment / total HIGH-blast PRs | 0% target |
   | Sensitive path coverage | sensitive-path PRs with security review / total sensitive PRs | 100% target |

4. **Flag these as findings:**
   - HIGH-blast-radius PR merged with rubber-stamp (all approvers left 0 substantive comments) → **P1**
   - >30% of merged PRs are high blast radius → **P2** (systemic: PRs are too large or cross too many boundaries)
   - >40% cross-scope rate → **P3** (suggests poor module boundaries or monolith coupling)
   - Sensitive paths changed without security skill invocation → **P2** per PR

## Aggregation

After processing all PRs, summarize:
- Complex PRs with design docs vs without (design coverage %)
- Average review rounds for PRs with design docs vs without
- Top 3 architecture disagreement patterns across all PRs
- Time-to-merge difference between design-documented and undocumented complex PRs
- Blast radius distribution (low/medium/high counts and percentages)
- Cross-scope PR rate and whether it indicates coupling problems
