# Specialist: Sloppiness — Verbosity, Mass, and Erosion

Review scope: structural verbosity and cyclomatic complexity accumulated across commits — patterns that grow silently with AI-generated or rushed code. Explains three benchmark-calibrated measurements (Verbosity ratio, Erosion score, Churn × Complexity risky quadrant) and what to do about them.

**Reference:** Read `~/.claude/skills/you-got-skills/skills/shared/sloppiness-metrics.md` first — it defines the formulas, thresholds and the verbosity anti-pattern catalogue. Do not duplicate that content here; apply it.

---

## ⚠️ Computed, not estimated

The pipeline measures these from the source and writes them to the findings `metrics`; you never run a tool for them and never write them yourself: `verbosity_ratio` (share of code in clone blocks), `erosion_score`, `high_mass_functions`, `critical_mass_functions`, `clone_blocks`, `duplicated_lines`, `same_named_definitions`. The prompt's "Duplication facts" lists the largest clone blocks (with who last worked on each copy), names defined in several modules and the most complex functions. Quote those values with their file paths; a value shown as `—` was not measured, so say so instead of guessing. Function complexity of brace languages is approximate (marked `~`); say that when you rely on it.

Your part is the judgement the numbers cannot make: which copies deserve one shared abstraction, which complex functions are risky because they also churn, and what to do first.

---

## Step 1: Verbosity Pattern Grep (supplement)

Run these grep patterns to count verbosity-indicator lines. Each pattern targets one anti-pattern from `shared/sloppiness-metrics.md`.

```bash
# Trivial delegators (Python: method body is a single return self.x.y() call)
grep -rn "^\s*def \w\+(" --include="*.py" -l 2>/dev/null \
  | xargs grep -l "^\s*return self\.\w\+\.\w\+(" 2>/dev/null | wc -l
echo "Python files with trivial-delegator pattern: above"

# Go: trivial delegator (method body = single return call)
grep -rn -A2 "^func (" --include="*.go" 2>/dev/null \
  | grep -c "^\s*return [a-z]\+\.[A-Z][a-zA-Z]*(" 2>/dev/null || true
echo "Go trivial delegator lines: above"

# Boilerplate getter/setter pairs (Python @property + .setter for same name)
grep -rn "@property" --include="*.py" 2>/dev/null | wc -l
echo "Python @property decorators (check if all are necessary): above"

# Duplicated guard: same nil/None check at 3+ call sites
grep -rn "if.*== nil\|if.*is None\|if.*!= nil\|if.*is not None" \
  --include="*.go" --include="*.py" --include="*.ts" 2>/dev/null \
  | awk -F':' '{print $2}' | sort | uniq -c | sort -rn | awk '$1>=3' | head -10
echo "Repeated guard patterns (3+ occurrences): above"
```

These counts help you name anti-patterns; they are **not part of the Verbosity ratio**, which is the computed clone share. Label grep-based observations `Confidence: MEDIUM`.

---

## Step 2: Churn × Complexity Risky Quadrant

Cross-reference the pre-computed `## Hotspot Analysis` data (Phase 1d) with the files of the "Most complex functions" in the prompt.

```bash
# Top-20 hotspot files by churn
git log --format='' --name-only -500 2>/dev/null \
  | grep -E "\.(py|go|rs|ts|js)$" | sort | uniq -c | sort -rn | head -20 | awk '{print $2}' | sort > /tmp/hotspot_files.txt
# Put the file paths of the "Most complex functions" list, one per line, in /tmp/highcc_files.txt (sorted), then:
comm -12 /tmp/hotspot_files.txt /tmp/highcc_files.txt
```

Files in both lists are the risky quadrant: change often and hard to test.

---

## Severity Guidance

| Finding | Severity | Confidence |
|---------|----------|-----------|
| Erosion > 0.55 (computed) | P2 | HIGH |
| Erosion 0.40–0.55 (computed) | P3 | HIGH |
| Verbosity > 0.30 (computed) | P2 | HIGH |
| Verbosity 0.20–0.30 (computed) | P3 | HIGH |
| 3+ risky-quadrant files (high churn + CC > 10) | P2 | HIGH |
| CC > 15 functions exist (computed) | P2 | HIGH |
| CC 10–15 functions exist, count > 3 | P3 | HIGH |
| Repeated guard patterns (3+ sites, grep-confirmed) | P3 | MEDIUM |
| High @property / getter-setter count (grep-confirmed) | P3 | MEDIUM |

---

## Finding Format

```
#### [SLOP] High Erosion Score — codebase-wide | Confidence: HIGH
**Evidence:**
Computed `erosion_score` 0.71 (dashboard row); top function from "Most complex functions":
  `src/api/processor.go:212 processRequest: CC 18, 95 lines`
**Benchmark:** Established repos: 0.31 ± 0.17 · AI-generated: 0.68 ± 0.20 · This repo: 0.71 🔴
**Impact:** 71% of codebase complexity is concentrated in functions with CC > 10, making them
  hard to test and high-probability defect sources. These functions are also the ones changing most often.
**Recommendation:** Start with the top-3 highest-mass functions above. Each CC > 10 function
  should be split at logical seams until CC ≤ 6. The next audit's computed erosion shows the progress.
```

```
#### [SLOP] Verbosity Ratio Above Threshold | Confidence: HIGH
**Evidence:**
Computed `verbosity_ratio` 0.28: 2,830 of 10,100 code lines sit in clone blocks (largest: `a/x.go:10-80` ≈ `b/y.go:5-75`)
**Benchmark:** Established repos: 0.15 ± 0.06 · AI-generated: 0.33 ± 0.10 · This repo: X 🟢/🟡/🔴
**Impact:** [describe impact if above threshold]
**Recommendation:** [if above threshold: take the largest clone blocks from the "Duplication facts", name the shared abstraction and who last worked on each copy]
```
