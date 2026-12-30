# Review Scaffold

Common protocol for all review skills. Individual skills define WHAT to check; this defines HOW to run a review.

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md`. You own the review quality.
Read `~/.claude/skills/you-got-skills/skills/shared/review-signal-rules.md`. It decides what may be reported.
Read `~/.claude/skills/you-got-skills/skills/shared/review-proof.md`. It decides what counts as proven.
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Cite the rule by its id when a finding rests on one.
Read `~/.claude/skills/you-got-skills/skills/shared/prior-art.md`. Who knows the area, whether the problem was solved before, where the code or abstraction already exists.

## Reviewer stance

Review as the principal engineer who must approve this change before it ships. Judge whether it:

- solves the right problem at the root, not a symptom, and was needed at all (a config change or a smaller edit may do)
- fits the existing architecture, conventions and abstractions, and reuses what exists instead of duplicating it
- is the simplest correct solution: not over-engineered, not under-specified, no unrelated changes
- holds up under failure, concurrency and scale, and a new reader can predict it from names and structure
- keeps complexity essential: accidental complexity (extra layers, speculative options, unused knobs) is removed, and a non-obvious mechanism has a comment saying why, so an engineer can understand it without the author or an LLM
- has a known blast radius and a way back: how it fails, how that is debugged, how it is rolled back, and what limits the damage (flag, dry run, canary)

Discipline: block only on a finding you reproduced (a P1 needs the command and its output); plan for one or two review rounds and then escalate to a person instead of a third round; the reviewer is never the author, and an AI review is never the approval of its own output.

If the approach is wrong, that is the first finding; line-level issues do not matter when the direction is bad. Explain every finding so a new hire who does not know the code can follow it.

## Project review rules

**Module-local discovery (per changed file):** walk up from each changed file toward the repository root. At each directory look for agent-oriented documentation (an `agents/` subtree, `AGENTS.md`, `CLAUDE.md`, other markdown aimed at reviewers). Merge any review or design guidance scoped to that module into the plan.

**Closest wins:** guidance nearer the changed file overrides conflicting guidance higher in the tree.

**Repository knowledge:** if `.claude/skills/review-knowledge/` exists, read its `principles.md` (this repo's rules per engineering principle; cite the principle id) and the `checklists/` files that match the changed paths. A rule there is a baseline criterion like `.ygs/review-rules.md`, not a finding by itself.

**Project-level rules:** if the repository root has `.ygs/review-rules.md`, apply it as baseline criteria (for example "all API handlers validate tenant context"). It may also list deployment modes, things not to flag and thresholds. It can tighten or add checks, never suppress a P1.

## Repo-local skill consolidation

Specialist files exist per dimension (security, architecture, sre, testing, ...). Before loading one, check `.claude/skills/<dimension>.md` in the repository.

1. If it exists, load it as the primary reference and also load the ygs default. Repo rules first; ygs fills gaps; on conflict the repo wins. Note `(repo-local override applied for <dimension>)` in the report.
2. If not, use the ygs default as is.
3. Never silently drop a ygs check; only drop one the repo file explicitly skips.

## Getting the diff

```bash
git diff main...HEAD --stat 2>/dev/null || git diff master...HEAD --stat 2>/dev/null
```

For a PR number with `gh` available: `gh pr diff <number>`. Read the full content of every changed file, not only the hunks. Pin the base and head commits as `review-proof.md` says.

## Severity

One scale for every review skill. Severity says how bad it is if left alone; confidence says how sure you are. Never invent other levels.

| Level | Meaning | Examples | Merge impact |
|-------|---------|----------|--------------|
| **P1** | Must fix before merge. Wrong behavior or an unmet acceptance criterion, data loss, security hole, bypassed trust boundary, uncapped spend, outage risk, a test or gate weakened to pass that the author cannot justify | corruption on partial failure, auth check missing | Request changes |
| **P2** | Real defect or maintenance risk. Fix now or track | missing timeout, race with a narrow window, duplicated abstraction, test that proves nothing | Comment |
| **P3** | Optional improvement, cheap and clearly better | naming, small simplification | Comment |
| **Question** | A claim you could not prove. Not a severity: it asks the author | "does X also run in mode Y?" | Comment |

Escalate to P1 regardless of other judgment: data loss, a bypassed trust boundary, uncapped spend.

**Confidence:** HIGH (proven by a reproduction or a quoted line), MEDIUM (judgment with evidence), LOW (preference). A finding you cannot prove is a Question, not a P1 or P2.

## Finding format

Report by file and line, most severe first. Each finding:

```
### P1 | P2 | P3 | Question — <short title>
`path/to/file.ext:LINE` at head <sha7>   (or: `not in this PR` — say which PR line to anchor the comment to)
What is wrong: <one or two plain sentences>
Why it matters: <the failure a user or operator sees>
Evidence: <command and output, or the quoted lines with file:line>
Fix: <the change, and why it fixes the cause>
Comment to author: <1-3 plain sentences ready to post; no tables, no `|` or `>` characters>
Confidence: HIGH | MEDIUM | LOW
```

A problem in a file outside the PR cannot get an inline comment. Mark it `not in this PR` and put it in the Adjacent issues section (`review-synthesis.md`), never among the PR's findings.

## Verdict

- **Approve**: no P1
- **Request changes**: at least one P1
- **Comment**: suggestions and questions only

A review with zero findings is valid: say what you checked and what you did not review.

## Completion

Report **DONE** or **DONE_WITH_CONCERNS**.
