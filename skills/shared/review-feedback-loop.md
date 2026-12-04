# Review Feedback Loop

A review skill gets better by learning from the human's decisions. Record all three signals, not only rejections: if you track only rejections, a misunderstood reason makes the skill stop raising things that matter.

## Signals, per finding

- **Agreed:** the human kept it (possibly reworded)
- **Dismissed:** the human dropped it; record the reason in their words
- **Missed:** the human raised something the review did not

## Store

Append one entry per decision to `.claude/skills/review-knowledge/` using `shared/review-knowledge-format.md`: category, the situation in one line, the decision, the reason, the PR. Never store names, secrets or one-off wording fixes.

## Promote

When the same pattern appears 3 or more times, a subagent proposes a rule (a check to add, a thing not to flag, or a threshold) and a human approves it. A rule that is obviously and explicitly general may be applied after one occurrence. Dismissed findings are also passed to the synthesis step so they are not raised again.

## Use

Before reviewing, read the knowledge base entries for the changed paths and apply them as part of the project's review rules.
