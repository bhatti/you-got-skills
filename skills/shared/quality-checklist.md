# Quality Checklist — Master Reference

Canonical quality rules applied across **implement → review → audit → learn**. Skills apply these at different depths — implement/review/self-review go deep per function; audit sweeps at scale across commits/PRs.

**Referenced by:** `ygs-implement`, `ygs-code-review`, `ygs-review-deep`, `ygs-review-pr`, `ygs-pr-risk`, `ygs-pr-audit`, `ygs-codebase-audit`, `ygs-learn`.  
**Do not duplicate rules here in individual skills** — reference this file instead.

---

## Depth Guide

| Skill | Depth | How to apply |
|-------|-------|-------------|
| `ygs-implement` self-review | **Deep** | Check each item per function/module changed; block completion on P1 violations |
| `ygs-code-review` / `ygs-review-deep` | **Deep** | Every item verified against actual code with evidence; report findings by severity |
| `ygs-review-pr` | **Medium** | Focus on changed code only; flag clear violations; skip items with no diff evidence |
| `ygs-learn` Phase 0 | **Light** | Grep-visible signals only; flag patterns obvious without tool invocation |
| `ygs-pr-audit` | **Aggregate** | Patterns across PRs, not per-function; compute rates and trends |
| `ygs-codebase-audit` | **Aggregate** | Computed metrics (`prior_art`, standard library) on the whole codebase; grep for the rest |

---

## 1. Sloppiness (Verbosity, Mass, Erosion)

**Reference:** `~/.claude/skills/you-got-skills/skills/shared/sloppiness-metrics.md` — formulas, benchmarks, anti-pattern catalogue, tooling.

Summary thresholds:
- Verbosity ratio > 0.30 = HIGH (AI avg: 0.33; good repos: 0.15)
- Erosion score > 0.55 = HIGH (AI avg: 0.68; good repos: 0.31)
- Verbosity anti-patterns: trivial delegators, wrapper-of-wrapper, duplicated guards, shallow pass-throughs

At **deep** depth: report the computed values vs. benchmarks.  
At **aggregate** depth: spot-check top-10 hotspot files; flag obvious patterns.  
At **light** depth: flag only grep-visible patterns (2+ anti-patterns in same diff).

---

## 2. Cyclomatic Complexity (CC)

**Reference:** `~/.claude/skills/you-got-skills/skills/shared/sloppiness-metrics.md#cyclomatic-complexity-cc-thresholds`

Count: `if / else if / for / while / case / catch / && / ||` — each adds 1, start at 1.

| CC | Severity (deep/medium) | Audit signal |
|----|----------------------|--------------|
| > 15 | P2: split | Flag any CC > 15 function |
| > 10 | P2: split | Count functions with CC > 10 |
| 6–10 | Monitor — each branch needs a test | No finding |

At **deep** depth: count branches manually for any function > 30 lines in the diff.  
At **aggregate** depth: the computed erosion score is in the metrics.

---

## 3. Cyclic Dependencies

**Rule:** No circular imports between modules. Dependencies must flow in one direction (inward). Resolve with interfaces/dependency inversion — never with workarounds like re-export tricks or conditional imports.

**Detection commands:**

```bash
# Python — detect circular imports
pip show pipdeptree 2>/dev/null && python3 -c "
import importlib, sys
# List all circular imports using stdlib's modulefinder
" || pip install pydeps 2>/dev/null

# Simpler: grep-based cycle detection (finds back-edges)
# If module A imports B and B imports A:
for f in $(find . -name "*.py" ! -path "*/.git/*" ! -path "*/__pycache__/*" 2>/dev/null | head -50); do
  module=$(basename $f .py)
  imports=$(grep "^from\|^import" $f 2>/dev/null | sed 's/from //; s/ import.*//' | head -20)
  echo "$module: $imports"
done | awk 'NR==FNR{a[$1]=$2; next} {for(m in a) if(index($0,m) && index(a[m],$1)) print "CYCLE:", $1, "<->", m}' - - 2>/dev/null | head -10

# Go — no stdlib cycle detection; use go build error output
go build ./... 2>&1 | grep "import cycle"

# JavaScript/TypeScript — madge
npx madge --circular --extensions ts,js src/ 2>/dev/null | head -20

# General grep heuristic: A imports B AND B imports A
grep -rn "^import\|^from\|^require" --include="*.py" --include="*.ts" --include="*.js" \
  2>/dev/null ! -path "*node_modules*" | awk -F: '{print $1, $3}' | head -100
```

Severity:
- Circular dependency confirmed → P2 (P1 if it fails at runtime); resolve with an abstraction layer
- Dependency flowing wrong direction (domain → infra) → P2
- Near-cycle (A→B→C→A through 3+ hops) → P3

---

## 4. Modular Boundaries

**Rule:** Dependencies flow inward only: `infra/adapters → service/application → domain/core`. No layer skipping. No business logic in infrastructure, SDK wrappers, or HTTP handlers.

**Detection:**
```bash
# Find cross-boundary imports (adjust layer names to repo structure)
# Domain importing from infra — wrong direction
grep -rn "from.*infra\|import.*infra\|from.*db\|import.*db\|from.*storage" \
  --include="*.py" --include="*.go" --include="*.ts" \
  $(find . -type d -name "domain" -o -name "core" -o -name "model" 2>/dev/null | head -5) \
  2>/dev/null | grep -v "test\|spec\|mock" | head -20

# Business logic in handler/controller layer
grep -rn "if.*balance\|if.*permission\|if.*subscription\|calculate\|compute" \
  --include="*.py" --include="*.go" --include="*.ts" \
  $(find . -type d -name "handler" -o -name "controller" -o -name "routes" 2>/dev/null | head -5) \
  2>/dev/null | grep -v "test\|spec" | head -20
```

Severity:
- Business logic in handler/infra layer → P2
- Domain importing from infra → P2
- Service layer importing from HTTP/API layer → P2
- Shared utility with no clear layer ownership → P3

---

## 5. Test Coverage

**Reference:** `~/.claude/skills/you-got-skills/skills/shared/testing-discipline.md` — full testing rules.

Summary:
- ≥ 90% line coverage gate; every new code path covered
- No flaky tests (timing, shared mutable state, fixed ports)
- No mocking internal code — only at system boundaries
- Red-green-refactor — tests written before implementation

At **deep** depth: trace each new function in the diff to its test; flag untested paths.  
At **aggregate** depth: count production files with no test counterpart; compute skip-marker total.

---

## 6. Observability

**Rules (all levels):**
- Every new failure path has a structured log entry (not `print`/`fmt.Println`)
- Log levels: ERROR = page-worthy; WARN = unexpected but recoverable; INFO = significant state transition; DEBUG = diagnostic (gated)
- No PII, secrets, or tokens in any log level
- Every new latency-sensitive operation has a duration metric/histogram
- Correlation IDs propagated across async/service boundaries
- New code paths covered by existing alerts, or new alert warranted

**Detection:**
```bash
# New functions with no logging in hotspot files
grep -n "def \|func \|function " <hotspot_file> 2>/dev/null | while read line; do
  # check if function body contains any log call
  echo "$line"
done

# PII patterns in log calls
grep -rn "log\.\|logger\.\|logging\." --include="*.py" --include="*.go" --include="*.ts" \
  2>/dev/null | grep -i "password\|token\|secret\|ssn\|email\|phone\|credit" | head -10

# Debug logs not gated
grep -rn "log\.Debug\|logger\.debug\|console\.log\|fmt\.Println" \
  --include="*.go" --include="*.py" --include="*.ts" \
  2>/dev/null ! -path "*/test*" ! -path "*/spec*" | head -10
```

At **deep** depth: check every new function for logging discipline.  
At **light** depth: only flag ungated debug logs and obvious PII patterns.

---

## 7. Security Basics (lightweight — for non-security reviews)

For deep security analysis, use `ygs-security-review`. This lightweight checklist applies at all levels.

- No hardcoded secrets, tokens, API keys, or credentials in source
- Input validated at every trust boundary (user input, external API responses)
- Auth/authz checks present on every new endpoint or resource access
- No SQL string interpolation (use parameterized queries)
- No command injection (no `os.system(user_input)`, `eval`, `exec` with external data)
- No sensitive data logged or returned in error responses

```bash
# Hardcoded secrets heuristic
grep -rn "api_key\s*=\s*['\"][A-Za-z0-9]\|password\s*=\s*['\"][^'\"]\|secret\s*=\s*['\"]" \
  --include="*.py" --include="*.go" --include="*.ts" --include="*.js" \
  2>/dev/null ! -path "*/test*" ! -path "*/example*" | grep -v "os\.environ\|os\.Getenv\|process\.env\|config\." | head -10

# SQL injection heuristic
grep -rn "execute(.*%\|execute(.*+\|query(.*%\|query(.*+" \
  --include="*.py" --include="*.go" 2>/dev/null | head -10
```

At **deep** depth: verify each finding against actual code.  
At **light** depth: run grep only; flag confirmed patterns.

---

## 8. SRE Basics (lightweight — for non-SRE reviews)

For deep SRE analysis, use `ygs-sre-review`. This lightweight checklist applies at all levels.

- Every external HTTP/gRPC/DB call has an explicit timeout
- Retry logic uses exponential backoff with jitter (not fixed delay, not infinite retry) — missing jitter causes thundering herd under correlated failures
- No unbounded queues or caches (always set max size)
- Graceful shutdown handles in-flight requests (drains on SIGTERM)
- No hard startup dependencies (service starts and degrades if dependencies unavailable)
- Circuit breakers have explicit, tested thresholds — default/aggressive settings open under normal load and cause cascades
- Schema changes use two-phase release: add+read-both before removing old column (avoid breaking running instances)
- Canary/test traffic metrics excluded from production SLO dashboards to avoid polluting alarm thresholds

```bash
# HTTP calls without timeout
grep -rn "requests\.get\|requests\.post\|http\.Get\|axios\.\|fetch(" \
  --include="*.py" --include="*.go" --include="*.ts" 2>/dev/null \
  ! -path "*/test*" | grep -v "timeout" | head -10

# Infinite retry patterns
grep -rn "while True\|for.*retry\|retry_count" \
  --include="*.py" --include="*.go" 2>/dev/null ! -path "*/test*" | head -10
```

At **deep** depth: trace every external call to verify timeout and retry.  
At **light** depth: grep-confirm top 2 patterns only.

---

---

## 9. Metrics Dashboard Standard

All AI reports (pr-audit, mq/merge-queue, pr-risk/scope, code-audit) use a **single canonical 5-column format**:

```
| Metric | Value | Benchmark | Signal | Description |
|--------|-------|-----------|--------|-------------|
```

**Rules:**
- `Signal` is always one of: 🟢 (healthy), 🟡 (warning), 🔴 (concern), or `—` (no benchmark defined)
- Use `build_metrics_dashboard(prs, extra_rows=None)` from `scripts/common/pr_classify.py` — do NOT hand-roll per-report
- Pass `extra_rows: list[tuple[str, str, str, str, str]]` for report-specific metrics
- Only one Metrics Dashboard section per report — if Claude writes one in the analysis body, the script must NOT append a second

**Pre-computed rows (from PR data):**
| Row | Source | Report |
|-----|--------|--------|
| PR State Breakdown | `merged_at`, `state` fields | pr-audit, mq |
| Avg PR Size | `total_loc` / `additions+deletions` | pr-audit, mq |
| Size Distribution | `size_bucket` | pr-audit, mq |
| Blast Radius Distribution | `blast_radius` field | pr-audit, mq |
| CI Pass Rate | `ci_status` field | pr-audit, mq |
| Review Coverage | `has_substantive_review` | pr-audit, mq |
| Rubber-Stamp Rate | `rubber_stamp_approvers` | pr-audit |
| Stale PRs (>7d) | `created_at` age | pr-audit, mq |
| Hotspot Count | `is_hotspot` | pr-audit, mq |
| Avg Age | `created_at` age | pr-audit, mq |

**Defect and work mix (every batch, from `pr_type`):** Defect Rate (proxy) = bug+security PRs over the batch, ≤10% healthy; Escaped Defects (post-release) and Pre-release Fixes split those by estimated origin with a confidence (`shared/merge-queue-metrics.md`, "Change failure rate (proxy) and defect origin"); Feature:Bug Ratio, ≥3:1 healthy. Open-PR reports (open PRs, PR queue, merge queue) get these in place of a real change failure rate.

**DORA/flow rows (from `scripts/common/flow/dora.py`; always shown, `n/a` with the reason when fewer than 3 merged PRs with dates):** Deployment Frequency, Change Failure Rate, Cycle Time (ticket → ship), Change Lead Time (PR → ship), Recovery Time, PR Survival Rate; then the substance rows from `scripts/common/flow/substance.py`: Work Mix, Tests Carried, Clean Landings, Reverts, Pre-merge Catches, Self-approved PRs. Definitions and bands: `shared/flow-metrics.md`.

**Claude-assessed rows (via `extra_rows=` from `_read_all_claude_metrics()`):**
| Row | Key | Benchmark |
|-----|-----|-----------|
| Spec Coverage | `spec_coverage_pct` | ≥80% |
| CI Catch Rate | `ci_catch_rate` | pipeline health |
| Review Skill Catch Rate | `code_review_skill_catch_rate` | >60% |
| Bot Follow-Through | `bot_finding_follow_through_rate` | >90% |
| Human Review Burden | `human_review_burden` | <40% |
| Security Review Rate | `security_review_invocation_rate` | 100% target |
| Rubber-Stamp Rate (Claude) | `rubber_stamp_rate` | ≤10% |
| Revert/Follow-up Rate | `revert_followup_rate` | <5% |
| Large PR Review Depth | `large_pr_review_depth` | >5 comments/PR |
| XL PR Review Coverage | `xl_pr_review_coverage_pct` | 100% target |

**Code-audit Claude-assessed rows (via `extra_rows=` from `_read_all_audit_metrics()`):**
| Row | Key | Benchmark |
|-----|-----|-----------|
| Fix:Commit Ratio | `fix_ratio` | <25% healthy, >40% reactive |
| Avg Files/Commit | `avg_files_per_commit` | <5 |
| Single-Author Hotspots | `single_author_hotspots` | 0 ideal |
| Temporal Coupling | `temporal_coupling_pairs` | 0 ideal |
| Test Gap Files | `test_gap_files` | 0 ideal |
| Disabled/Skipped Tests | `disabled_skipped_tests` | 0 ideal |
| Churn×Complexity Hotspots | `churn_complexity_hotspots` | 0 ideal |

**Computed code-health rows (from `scripts/common/prior_art.py` and `code_health.py`; the source and the commit history, never the model; `—` when nothing could be measured):**
| Row | Key | Benchmark |
|-----|-----|-----------|
| Verbosity Ratio | `verbosity_ratio` | <0.20 healthy, >0.30 high (clone share: code lines inside a clone block of 6+ lines) |
| Erosion Score | `erosion_score` | <0.40 healthy, >0.55 high |
| High-Mass Functions (CC>10) | `high_mass_functions` | 0 ideal |
| Critical-Mass Functions (CC>15) | `critical_mass_functions` | 0 ideal |
| Clone Blocks | `clone_blocks` | fewer is better (largest: `largest_clone_lines`; total: `duplicated_lines`) |
| Names Defined in Several Modules | `same_named_definitions` | 0 ideal |
| PRs Touching Duplicated Code / Complex Functions / Defining a Name Twice / With Similar Earlier Work (PR audit) | `prs_touching_duplicated_code`, `prs_touching_complex_functions`, `prs_defining_a_name_twice`, `prs_with_similar_work` | lower is better |
| Verbosity / High-CC functions (one PR) | `sloppiness.verbosity_pct`, `sloppiness.high_cc_functions` | <20% healthy · 0 ideal (share of added lines that repeat existing code) |

**Where each report adds it:** all multi-PR reports call `build_metrics_dashboard()`, which also drops the dashboard table a model wrote and keeps its rows (`extract_and_strip_metrics_tables`), so there is exactly one.
- `ygs-pr-audit`, `ygs-codebase-audit`: pre-computed rows, plus the findings-JSON `metrics` values; a key the model left `null` is shown as "not assessed"
- `ygs-merge-queue`, open PRs (`open-prs`), PR queue (`prs`): same rows from the queue's PRs; DORA rows `n/a` (no merged PRs)
- `ygs-pr-risk` / `ygs-review-pr` (one PR): no dashboard; the single-PR table has scope, size, risk, age, commits, reviewers, comments, tasks, major issues, Verbosity (added lines) and High-CC functions (from `sloppiness` in `findings.json`), then the Design Quality Metrics table

**Cross-ref:** `shared/merge-queue-metrics.md#metrics-dashboard-5-column--canonical-across-all-reports`

---

---

## 10. Design Principles (SOLID, Package Cohesion, Stability)

**Reference:** `~/.claude/skills/you-got-skills/skills/shared/design-principles.md` — SOLID checklist,
package cohesion rules (CCP, CRP, REP), stability metrics (I, A, D formulas), hotspot coupling analysis,
and readability dimension with scoring.

**Reference:** `~/.claude/skills/you-got-skills/skills/shared/design-metrics-table.md` — canonical
8-row Design Quality Metrics table that all skills must emit in their report output.

Summary of what each skill does with these:

| Skill | Design principles applied | Metrics table emitted? |
|-------|--------------------------|----------------------|
| `ygs-pr-risk` | SOLID + readability on diff | Yes — Step 2d, before findings.json |
| `ygs-code-review` | SOLID + readability on diff | Yes — Step 7.5, before fix-first section |
| `ygs-review-deep` | Architecture specialist + design-principles.md | Yes — Phase 3 synthesis |
| `ygs-pr-audit` | Aggregate SOLID violation rates across N PRs | As 3 new Metrics Dashboard rows |
| `ygs-codebase-audit` | Stability analysis (Ce/Ca/I) + SOLID via architecture specialist | As 3 new Metrics Dashboard rows |

**New Metrics Dashboard rows added to code-audit (via `shared/quality-checklist.md`):**
- `avg_instability_score` — mean I across non-leaf modules (benchmark: < 0.5)
- `adp_cycle_count` — number of cyclic dependency groups (benchmark: 0)
- `solid_srp_violations` — files with confirmed SRP violations (benchmark: 0 ideal)

**New Metrics Dashboard rows added to pr-audit:**
- `solid_violation_rate` — SOLID violations per PR (benchmark: < 0.5/PR)
- `hotspot_coupling_count` — files that are both churn hotspots AND high-instability (benchmark: 0 ideal)
- `avg_readability_score` — average readability score across reviewed PRs (benchmark: > 7)

At **deep** depth: apply SOLID checklist per changed class/module; estimate I from import counts; score readability per changed function.
At **aggregate** depth: count SOLID violation rates and instability scores across files/PRs.
At **light** depth: flag only obvious SRP violations (god classes, "and" in class name) and confirmed ADP cycles.

---

## Checklist Application by Skill

### ygs-implement self-review (after tests pass, before marking done)
```
[ ] No CC > 10 in new functions (count branches)
[ ] No cyclic imports introduced (check with go build / import graph)  
[ ] Dependencies flow correct direction (domain ← service ← infra)
[ ] Every new failure path has structured logging
[ ] No hardcoded secrets or tokens
[ ] External calls have timeouts
[ ] sloppiness: no trivial delegators or wrapper-of-wrappers introduced
```

### ygs-code-review / ygs-review-deep (per diff)
Apply all 8 items at **deep** depth. Every finding requires evidence (file:line + actual code).

### ygs-review-pr (per PR)
Apply items 1–4 at **medium** depth (changed code only), items 5–8 via grep on changed files.

### ygs-pr-audit (across N PRs)
Track per-PR rates: CC violations caught/missed, cyclic dep introductions, observability gaps, security basics missed. Report trends, not per-function findings.

### ygs-codebase-audit (whole codebase)
Items 1–2: the computed values (see `sloppiness.md` specialist).  
Item 3: run language-specific cycle detection tools.  
Items 4–8: use specialist files (architecture, sre, security, test-health).
