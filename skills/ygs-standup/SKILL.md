---
name: ygs-standup
description: "Use when preparing a daily standup and you want an evidence-backed per-person status from the tracker and Slack, with silence, dependency risks, and discussion questions flagged."
argument-hint: "[@person | --me] [--date <YYYY-MM-DD>]"
---

# Standup Brief

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md`.
Read `~/.claude/skills/you-got-skills/skills/shared/pr-metrics.md`.
Read `~/.claude/skills/you-got-skills/skills/shared/progress-signals.md`. Stage per ticket, review queue and the `--me` scope are computed by the tools; quote them.
Read `~/.claude/skills/you-got-skills/skills/shared/flow-metrics.md`. Ticket cycle-time chart: discuss special-cause tickets only.

**Principle:** The meeting is not where you collect information — it's where you make decisions.

## Step 1: Init

Read `~/.claude/skills/you-got-skills/skills/shared/init.md`. It covers config load + credential verify + Slack check.

## Step 2: Gather signals (run in parallel — failures degrade gracefully)

Read `~/.claude/skills/you-got-skills/skills/shared/tracker.md`. Use its queries:
- Issues updated last 24h **per team member in `team:` list from `.ygs/tracker.yml`**
- Issues with no activity > 2 days (silence signal)
- Open PRs: age, review status, no reviewer activity > 1 day
- Blocked issues (label or status)
- Story points per lane and per person (see "Story points" below); never add points yourself
- ONLY include issues/PRs assigned to team members in `team:` list AND in the configured sprint (board_id)
- NEVER show issues from other teams, boards, or unrelated assignees

If `slack_messages` in signals.json is non-empty, read `~/.claude/skills/you-got-skills/skills/shared/slack.md`. Use its queries:
- Blocker/help/stuck keywords in standup channel, last 24h
- Team members with no standup channel message in 2+ days
- **If `slack_messages` is empty or absent: skip all Slack analysis entirely — do NOT mention Slack, lack of Slack activity, or ask people to post to the channel.**

Cross-signals (derive after both):
- Issue B blocked on stale Issue A owned by someone else → dependency risk
- PR open > 2 days with no review → identify bottleneck reviewer

### Story points

Every issue has one lane: **pending** (not started, or blocked), **in progress**, **review** (In Review, Code Complete, QA, ...) or **done**. The tracker's status category decides pending / in progress / done and the status name splits review out of in progress; a project with other names lists them once (`SPRINT_LANES` (JSON) for the standup; sprint-ready also reads `lanes:` in `.ygs/readiness.yml`). `scripts.standup.gather_*` (ai-dev-tools) tags each issue in `signals.json` with its lane and points, and the synthesis prompt carries the computed totals as a "STORY POINTS" block: quote those figures, never add or estimate points yourself.

- Sub-tasks are left out of the totals (their points live on the parent); an issue without points is named, not counted as zero. Say "N issues have no points" when the figures undercount.
- Points the tracker could not return are unknown, not zero: write "points unavailable" and show issue counts only.
- Without the tooling, read the story-point field (`shared/tracker.md`), group by status category, and show the same four lanes. Do not mix statuses into "active".

## Step 3: Synthesize per-person

For each team member (2-3 sentences, evidence-backed):

```
**Alice:** Closed PROJ-42 (auth fix). Working on PROJ-51 (rate limiter, High priority) — PR open
28h, no review yet. [Slack: "waiting on infra cert renewal"]
Points: pending 3 · in progress 5 · review 0 · done 2.
```

- Every claim traces to a ticket, PR, or Slack message
- No data → "No tracker activity in last 24h" (never fabricate)
- Silence → "No updates since Monday (3 days)"
- **NO hedging**: never write "likely", "probably", "might be" — if you can't confirm it from data, omit it
- End each person's entry with their points by lane from the STORY POINTS block (always the four lanes, so a missing lane is visible)
- Show priority (Blocker/Critical/High) and release labels when present — skip Medium/Low/empty

## Step 4: Call to Action (write AFTER steps 5-6, place BEFORE per-person status)

2-3 sentences of plain English that a busy manager reads first. Pattern:
- "We have N PRs that need help getting across the finish line — [specifics]. If you can review or resolve tasks on any of these today, it'll clear the backlog."
- "KEY is unassigned P2 — who's closest to this area and has capacity?"
- "N pts are in review and only N pts are done with N days left — who can pick up reviews today?"
- "We're running high on WIP. Before picking up new work, check if there's something in-flight you can finish or unblock first."
- "PR #NNN has been open Nd with no reviewers. Should we close it, or does someone have 15 min to review? (N lines, N files)"

## Step 5: Identify risks

Read `~/.claude/skills/you-got-skills/skills/shared/risk-criteria.md`. Apply it. Produce ranked list.
Use `<url|PROJ-NNN>` link format for ALL Jira and PR references (see `shared/output-format.md`):

```
🔴 <url|PROJ-51> PR no reviewer — bob is only approver, unresponsive (Slack)
🟡 <url|PROJ-38> stale 4 days — blocks <url|PROJ-44> (alice) and <url|PROJ-47> (charlie)
🟡 <url|PROJ-41> shows "In Review" but PR is still draft — update status to reflect reality
```

## Step 6: Generate discussion questions

2-3 items requiring human judgment — frame as questions with evidence:

```
1. PROJ-38 stale 4d blocks two people — descope or reassign?
2. Bob has 3 PRs queued — redistribute review load?
3. PR #412 open 59 days, no reviewers — close it or 15 min to review? (56 lines, 1 file)
```

## Step 7: Deliver

Format using `references/brief-format.md` (which enforces `<url|KEY>` links and team filtering).
Read `shared/output-format.md` for the exact row templates.
Post to Slack if `SLACK_BOT_TOKEN` set. Always print to stdout.

Exit JSON for Formicary:
```json
{"status": "DELIVERED", "risk_count": N, "discussion_questions": N, "silence_count": N}
```

## Invocation modes

- `/ygs-standup` — full brief for everyone in `team:` list in `.ygs/tracker.yml`
- `/ygs-standup @alice` — single person by tracker username
- `/ygs-standup @alice @bob` — subset of team
- `/ygs-standup me` or `--me` — the requester only (in a session the current git user, `git config user.email` matched against the team list; from Slack the Slack user's tracker account)
- Formicary cron: reads `.ygs/tracker.yml`, posts brief, exits with JSON

When a target is given, Steps 2-5 scope to that person only: their issues, their PRs,
their Slack messages. Risks and discussion questions that involve them (as assignee,
reviewer, or blocker) are still included even if another person owns the blocking item.
