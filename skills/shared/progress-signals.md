# Progress Signals — how far each ticket has come, and who is waiting on whom

Used by `ygs-standup` and `ygs-pr-queue`. The pipeline computes these (`scripts.common.progress.stages`, shown by `scripts.standup.render_html`); quote them, never re-derive or hand-write them. They work the same for GitHub and Jira/Bitbucket.

## Ticket stage

Each ticket has exactly one stage, from its lane (`shared/ticket-readiness.md`) and the open PR whose title or branch names the ticket key:

| Stage | When |
|-------|------|
| Planned | not started (pending lane) |
| In progress | in-progress lane, no PR yet |
| PR open | a linked PR is open and has no human review activity |
| In review | review lane, or a linked PR has a human reviewer or human comments |
| Done | done lane (wins over an open PR) |

An unknown lane has no stage and shows `—`, never Planned. A blocked ticket keeps its stage and is marked blocked. Sub-tasks are left out (their points live on the parent).

## Needs review

Open PRs, longest waiting first: author, age, the reviewers who have **not** approved, CI state and approval count. Approvals the tracker's list call did not return are `—`, never 0. A PR with no reviewer is called out as such. Name the bottleneck reviewer only when the numbers show one.

## Scope: team by default, `--me` for one person

A report covers the whole team unless the request says `--me` (`/ygs-standup me` in a session is the same thing: the current user). `--me` keeps only the requester's tickets and the PRs they wrote or were asked to review. If the person cannot be identified the report stays team-wide and says so in one line; never substitute another person.
