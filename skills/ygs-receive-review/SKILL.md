---
name: ygs-receive-review
description: "Use when review comments have arrived from ygs-review-pr, ygs-code-review, or a human, before implementing them, especially when feedback is unclear, questionable, or conflicts with the design."
argument-hint: "[paste review findings or PR URL]"
---

# Receive Review

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md` — you own the technical judgment, not just the implementation.
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Fix the root cause, test behavior, and do not accept a guard that hides the defect.

Code review is not a list of instructions to execute. It is a set of perspectives to evaluate. Your job is to implement what makes the code genuinely better, push back with reasoning on what doesn't, and ignore nothing.

## Step 0: Verify before categorising

**Before responding to any feedback item — before writing a single word of reply — verify it against the code.**

For each finding:
1. Run the relevant code path, grep the codebase, or re-read the cited file:line
2. Categorise the finding:
   - **(A) Correct + applicable** — the claim is factually accurate and the fix improves the code
   - **(B) Correct but not applicable here** — the claim is generally valid but doesn't apply in this context (different invariant, documented decision, out-of-scope)
   - **(C) Factually wrong** — the reviewer misread the code, the claim does not match what the code does

Only implement Category A. Raise Category B with evidence. Push back Category C with a code citation.

**Never acknowledge or implement before categorising.** The responses "You're right, I'll fix that" and "Great catch" are social signals, not technical ones. They demonstrate compliance, not understanding — and they result in implementing incorrect feedback.

## The Six-Step Pattern

Work through all feedback before acting on any of it.

**1. Read** — Read every comment before touching any code. The last comment may change how you interpret the first. Don't fix as you read.

**2. Understand** — For each finding: can you restate the concern in your own words without referencing the reviewer's exact phrasing? If not, ask for clarification before proceeding. Implementing something you don't understand produces code that doesn't fix what was intended.

**3. Verify** — Confirm the Step 0 categorisation for this specific item. You already ran the code path in Step 0 — this is confirmation, not a second pass. If anything changed (context shift, new information from a later comment), update the category before implementing.

**4. Evaluate** — Does implementing this suggestion make the code genuinely better? Apply YAGNI: reviewer suggestions for "future flexibility", "make it more extensible", or "professional standards" should be questioned unless there is evidence the flexibility will be needed. Complexity added for hypothetical future use is debt.

**5. Respond** — Write replies yourself in plain words; never paste tool output. For findings you'll implement: say what you're doing and why briefly. For findings you're skipping or pushing back on: explain the technical reasoning explicitly. Never just say "you're right, I'll fix that" without stating what you're fixing and why the change improves the code.

**6. Implement** — Fix in priority order (see below). Commit after each logical group.

## Reviewer Trust Levels

**Human partner / team reviewer:** High trust on domain context and intent. Still verify technical claims in the code — even trusted reviewers misread.

**AI reviewer (ygs-review-pr, ygs-code-review, etc.):** High confidence on structural patterns; lower confidence on intent and business logic. Verify before implementing. AI reviewers are good at "this looks wrong" and weaker at "this is wrong given your requirements."

**External / unfamiliar reviewer:** Skeptical but thorough. Check every factual claim. Reasonable to push back with evidence. Quality varies widely.

**Bot or third-party review findings:** Never apply blindly. Verify each against the code, then apply the same signal rules a reviewer must meet. Read `~/.claude/skills/you-got-skills/skills/shared/review-signal-rules.md`. A finding that fails them (unproven, style-only, already handled elsewhere) is dismissed with a one-line reason, not implemented.

## Forbidden Responses

No performative agreement: verify before agreeing, and when the code disagrees with the reviewer, push back with the technical reason. Do not write these — they are social padding that demonstrate no understanding:

- "You're absolutely right!"
- "Great point!"
- "I hadn't thought of that!"
- "That's a really good suggestion"
- "Thanks for catching that"
- "Let me implement that right now"

State what you're fixing and why. That demonstrates understanding.

## When and How to Push Back

**When to push back:**
- The reviewer is factually wrong about what the code does
- The suggestion introduces YAGNI complexity (flexibility with no identified consumer)
- The suggestion conflicts with a documented design decision
- The suggestion would regress performance, correctness, or security
- The suggestion would violate the project's established patterns

**How to push back:**
> "I checked `[specific file:line]` and the code actually does X because Y. I'm keeping the current approach because Z. If I'm misunderstanding the concern, please tell me which scenario you're worried about."

Push back requires evidence and an alternative. "I don't think so" is not a push back.

## Implementation Priority Order

1. **P1: correctness / data loss / security** — fix immediately, these block everything
2. **API contracts and public interfaces** — affects other code, fix before moving on
3. **Test coverage gaps** — add missing tests
4. **Design and structural cleanups** — improve once correctness is established
5. **Style, naming, formatting** — batch into one commit at the end

## Completion

After all findings are triaged and implemented:

- Commit each logical group separately
- For findings you're deferring: create a task in `tasks/backlog/` rather than leaving the comment hanging
- Report **DONE** with: N findings implemented, M deferred (with reasons), P pushed back (with reasons)

---

References:
- `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md`
