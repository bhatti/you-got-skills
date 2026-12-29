# Review Intent

Code review exists to protect architecture, delivery speed and the team's mental model. Give the reviewer what they used to learn by reading the code, then let them judge.

## Discover intent before reading code

Gather, in order: the PR description, the linked ticket and its acceptance criteria, related design or product documents (follow `shared/docs-discovery.md` when present), and existing PR comments. When the PR text and the code disagree, say which one the other documents support. Do not suggest a fix that undoes the PR's goal.

## Open the report with

- **Intent:** what the change is for, in plain words
- **How it works:** the mechanism, in a few sentences
- **Architecture:** what is new or affected (data, services, contracts, migrations) and whether it matches the need
- **Design verdict:** Solid, or what is wrong with the shape (use a small diagram or a class/function outline when it helps)

## Check against intent

- Every acceptance criterion, bug and feature in the ticket: addressed correctly, partly, or not at all (a short matrix)
- Proportionality: how many files and how risky are they? Is each file necessary? Does it touch high-risk or long-stable code without a reason in the description?
- Goal-fit: Read `~/.claude/skills/you-got-skills/skills/shared/project-goals.md`. Serves a goal, order, conflicts with in-flight work, verification bar met.
- Concrete verification evidence: tests that claim what matters, logs, traces or screenshots
- Rollout: does a migration or config change need to ship before the code, or separately?
- Orientation: does the description say what changed and why, which parts are riskiest or mechanical, open questions, and what review and verification already happened? Does the PR mix a refactor with a behavior change, or several concerns? A missing orientation or an oversized PR is a P3 that asks the author to split or explain, not a reason to skim
- LLM-assisted code: look for unread output (restated-code comments, speculative options, unused helpers) and tests derived from the implementation instead of the spec

Things the team handles by convention or another bot (listed in `.ygs/review-rules.md` or the review knowledge base) are not findings.
