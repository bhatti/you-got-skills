# Shared Reference: Sloppiness Metrics

Single source of truth for verbosity, mass, erosion, and cyclomatic complexity thresholds.
Referenced by: `ygs-codebase-audit/specialists/sloppiness.md`, `ygs-review-deep/specialists/maintainability.md`, `ygs-code-review/references/code-quality.md`, `ygs-learn/SKILL.md`.

---

## Metric Definitions and Benchmarks

| Metric | Formula | Established repos | AI agent code | Vibe-coded |
|--------|---------|-------------------|---------------|------------|
| Verbosity (clone share) | lines inside a clone block of 6+ lines / code lines | 0.15 ± 0.06 | 0.33 ± 0.10 | up to 0.40 |
| Mass(f) | CC(f) × √SLOC(f) per function | — | — | — |
| Erosion | Σ(f: CC(f)>10) mass(f) / Σ(f) mass(f) | 0.31 ± 0.17 | 0.68 ± 0.20 | up to 0.75 |

**Computed, not estimated:** the audits calculate clone share, erosion and high-mass functions from the source (`scripts/common/code_health.py`, definitions as above, the flagged-pattern half of verbosity is a reviewer judgment) and give them to you; never estimate them and never report a different number. Per PR the same code gives the share of added lines that repeat existing code (`shared/prior-art.md`). The tooling section below is for running them by hand.

Source: ["Measuring Code Sloppiness"](https://earendil.com/posts/measuring-code-sloppiness/). AI agent code is on average **2× more verbose** and has **2× the erosion** of established repos. Vibe-coded (user-directed, minimal review) projects are worse still.

---

## Cyclomatic Complexity (CC) Thresholds

CC = number of linearly independent paths through a function. Count: `if / else if / for / while / case / catch / && / ||` — each adds 1, start at 1.

| CC Range | Risk | Action |
|----------|------|--------|
| 1–5 | Low — simple, easy to test | No action |
| 6–10 | Medium — each branch needs a test | Monitor |
| > 10 | High — hard to test, high defect probability | P2: split |
| > 15 | Very high — virtually untestable | P2: split |

---

## Metric Thresholds (for reporting)

| Metric | Healthy | Warning | High |
|--------|---------|---------|------|
| Verbosity | < 0.20 🟢 | 0.20–0.30 🟡 | > 0.30 🔴 |
| Erosion | < 0.40 🟢 | 0.40–0.55 🟡 | > 0.55 🔴 |
| High-mass functions (CC > 10) | 0 🟢 | 1–3 🟡 | 4+ 🔴 |
| Churn × CC hotspots | 0 🟢 | 1–2 🟡 | 3+ 🔴 |

**False positive guard**: Only flag Verbosity or Erosion when **tool output confirms the value**. Do not estimate or interpolate.

---

## Verbosity Anti-Pattern Catalogue

These patterns are the primary contributors to high verbosity ratios. Flag only when clearly present in code — never infer.

### 1. Trivial Delegators
A method whose entire body is a single forwarding call with no transformation, validation, or side effect.
```python
# BAD — trivial delegator
def get_user_name(self):
    return self.user_service.get_user_name()

# OK — adds validation or transforms
def get_user_name(self):
    name = self.user_service.get_user_name()
    return name.strip() if name else "unknown"
```

### 2. Wrapper-of-Wrapper
A class that wraps a class that wraps a class, adding no logic at any layer.
```python
# BAD — no value added at MyApiClient layer
class MyApiClient:
    def __init__(self): self.inner = ApiClientWrapper()
    def fetch(self, url): return self.inner.fetch(url)
```

### 3. Boilerplate Getters/Setters
Auto-generated or manually written getter/setter for every field, including fields that are never accessed externally.

### 4. Duplicated Guard Blocks
The same `if x is None: raise ValueError(...)` or `if not authorized: return 403` pattern repeated at multiple call sites instead of centralizing in the callee.

### 5. Shallow Pass-Through Functions
A function that only renames or reorders arguments to call one other function — adds indirection without depth.

### 6. Redundant Type Casts / Assertions
The same `str(x)`, `int(x)`, or `assert isinstance(x, T)` repeated across multiple callers when the callee could enforce the type itself.

---

## Tooling

No external tool is needed. `python3 -m scripts.common.prior_art` (ai-dev-tools) measures everything above from the source and the git history: clone share (`--repo-wide`), complexity per function and the per-PR values (`--base <sha> --head <sha>`). Python is measured exactly from the syntax tree; brace languages (Go, TypeScript, Java, Rust, C) by their braces, so their numbers are approximate and marked `~`. Identifier names must match for two blocks to be clones, so a copy with every name changed is not found: say "not found", never "none".

The audits and the merge queue run it for you. Outside them, run it yourself and quote its output; do not substitute an estimate. If it cannot run, say the metric was not measured.

## Churn × Complexity Hotspot (Risky Quadrant)

Files that are both **frequently changed** (top hotspots by commit count) AND **complex** (contain CC>10 functions, from the computed "Most complex functions") are the highest-defect-risk files.

```bash
git log --format='' --name-only -500 2>/dev/null | sort | uniq -c | sort -rn | head -20 | awk '{print $2}' | sort > /tmp/hotspots.txt
# complex files: the paths of the computed complex functions, sorted, one per line, in /tmp/highcc_files.txt
comm -12 /tmp/hotspots.txt /tmp/highcc_files.txt
```

---

## Health score and low-value tests

Track one weighted code-health score per run (0-100): start at 100, subtract for each CC>10 function, each risky-quadrant file, each duplicate block, and each low-value test. Chart the score over time with the XmR rules in `shared/flow-metrics.md`: a single drop inside the limits is noise; a point below the lower limit or a run of 8 below the mean is a real change.

Low-value tests: no assertion, an assertion on a constant or a mock's own return value, a test that duplicates another's setup and assertions, or one that stays green when the behavior it names is removed. Report them as a count with `file:line`; never delete them without the author's say.
