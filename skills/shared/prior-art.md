# Prior Art, Duplication and Stakeholders

Three questions to ask of the last 1000 commits before judging a change, and the one rule for answering them: **the tooling finds, you judge.**
A model reading a diff sees a slice of the problem and will happily write the same helper a colleague wrote last month. The facts below come from the
repository's history and source (`scripts/common/prior_art.py` in ai-dev-tools), so they are complete where a reading is not.

1. **Who would care about this change?** Recent authors of the touched files, CODEOWNERS, people who reviewed the area.
2. **Has anyone recently solved a similar problem?** Earlier commits on the same files or with the same words, and similar PRs in the same batch.
3. **Is this code, or the abstraction it adds, already somewhere else, and who worked on the other copy?** Clone blocks, names defined in several modules.

## Where the facts come from

- **Audits and the merge queue** put them in your prompt under "Prior art and stakeholders" or "Duplication facts". Use them; never recompute them.
- **A single PR or branch:** from the checkout, run `python3 -m scripts.common.prior_art --repo . --base <base sha> --head <head sha>` (add
  `--json prior-art.json` to keep it). It prints who knows the area, similar work, names defined twice, duplicated blocks with the last author of each copy,
  the share of added lines copied from existing code and the complex functions touched.
- **Without the tooling**, do it by hand and say so: `git log -1000 --name-only -- <files>` for people and similar work, `git grep -n -w <name>` for an
  abstraction that already exists. An unchecked claim ("probably nobody has done this") is not a finding.

## What to do with them

- **Stakeholders.** Name up to three people to ask or add as reviewers who are not already on the PR. If the top authors are all quiet (no change in a
  year) say the area has no active owner: that is a finding about ownership, not a person to ping.
- **Similar work.** Link the commit or PR and say what it does that this change does again. If the change could have used it, that is a reuse finding; if it
  deliberately differs, the description should say why.
- **Duplication.** A finding names both copies (`path:lines`), the abstraction that would unify them (name, signature, home module), who last worked on each
  copy (to involve in the design), the callers to migrate and the gate that keeps it from coming back (a lint rule, a clone threshold, a test). Two copies of a
  few lines are not worth an abstraction; three, or two large ones, are. Never propose the abstraction without the migration: a new helper beside the
  old copies is a third copy.
- **Over-engineering is the other half.** A new interface, factory, wrapper or option with one implementation and one caller, a configuration knob nothing
  sets, a layer that only forwards: report it when it is added, and say which simpler existing thing covers the case (`subtract-before-you-add`,
  `laziness-protocol`).
- **Complex functions touched** (CC above 10) need either a split or tests that pin every branch; the number is exact for Python and approximate for brace
  languages, and the fact line says which.

## The numbers

Computed from the source, deterministic, and `n/a` when nothing could be measured (never 0): **Clone Share** (code lines inside a clone block, healthy below
20%), **Erosion** (complexity mass held by functions above CC 10, healthy below 40%), **High-mass Functions**, **Copied from existing code**
(per PR: its added lines that repeat existing code), **PRs Touching Duplicated Code** and **PRs Defining a Name Twice** (per batch). Definitions and
bands: `shared/sloppiness-metrics.md`. Clones need the same identifiers, so a copy with every name changed is not found; say "not found" and never "none".

## Recording what you learn

A duplication or reuse gap that recurs is a learning: name the principle (`laziness-protocol`, `subtract-before-you-add`, `model-the-domain`) and the gate
that would catch it before merge (`shared/engineering-principles.md`, `shared/review-knowledge-format.md`).
