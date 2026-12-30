# you-got-skills

Production-grade SDLC skills for Claude Code. Full lifecycle from requirements through deployment — built for teams that ship real software.

These skills encode battle-tested engineering practices into repeatable AI workflows: structured refinement sessions, deep-module architecture principles, execution discipline with scope guardrails, and multi-dimensional reviews covering code, security, SRE, API, and UI concerns.

## Why

AI agents accelerate coding but also accelerate entropy. Without discipline, you get misaligned implementations, shallow architectures, and bugs that slip through. These skills fix that by embedding engineering fundamentals into every phase of the SDLC:

1. **Misalignment** — Refine skills question relentlessly until shared understanding. No building until both sides agree.
2. **Shallow design** — Architecture skills use deep-module principles (small interface, rich implementation) to prevent pass-through layers.
3. **Scope creep** — Implementation skill has guardrails: pause at 3+ unplanned files, checkpoints every 5 files.
4. **Missed bugs** — Reviews are multi-dimensional (code + security + SRE + API + UI) with proven P1/P2/P3 findings (reproduced or quoted, steelmanned, claim ledger).
5. **No root cause** — Investigation skill enforces feedback loops and ranked hypotheses before any fix.

## Install

```bash
git clone https://github.com/bhatti/you-got-skills.git && cd you-got-skills && ./setup
```

Or install directly into `~/.claude/skills/`:

```bash
curl -fsSL https://raw.githubusercontent.com/bhatti/you-got-skills/main/setup | bash
```

### Update

Pull latest changes and refresh symlinks:

```bash
~/.claude/skills/you-got-skills/setup update
```

### Uninstall

```bash
~/.claude/skills/you-got-skills/setup uninstall
```

The setup script symlinks each skill into `~/.claude/skills/` where Claude Code discovers them automatically.

## Skill Pipeline

Recommended flow for a feature from idea to ship:

```
too foggy for a PRD?  →  /ygs-wayfinder
                               ↓
      intent unclear?  →  /ygs-interview
                               ↓
      design unclear?  →  /ygs-brainstorm
                               ↓ (architectural path)
            /ygs-refine-prd  →  /ygs-refine-trd
                               ↓ (all paths)
      /ygs-estimate   /ygs-wbs   /ygs-spike   /ygs-prototype
                               ↓
                    /ygs-enrich-ticket  →  /ygs-sprint-ready
                               ↓
                       /ygs-sprint-plan
                               ↓
    /ygs-worktree  →  /ygs-plan  →  /ygs-implement (/ygs-tdd)  →  /ygs-qa
                               ↓
   /ygs-code-review / /ygs-review-pr / /ygs-receive-review
                               ↓
                    /ygs-review-ready  →  /ygs-ship
```

Cross-cutting (use any time): `/ygs-investigate`, `/ygs-triage`, `/ygs-observe`, `/ygs-parallel`, `/ygs-guard`
Ops procedures: `/ygs-wizard` (human-in-loop setup scripts)
CI/CD (use with merge queue): `/ygs-test-impact`, `/ygs-build-optimize`, `/ygs-contract-test`, `/ygs-fuzz-test`

## Skills

### Requirements & Design

| Skill | Purpose |
|-------|---------|
| `/ygs-refine-prd` | Refine product requirements: structured questioning, code cross-reference, inline glossary |
| `/ygs-review-prd` | Critique a PRD for completeness, clarity, and feasibility |
| `/ygs-refine-trd` | Refine technical design: challenges architecture against code, inline glossary/ADRs |
| `/ygs-review-trd` | Critique a TRD for soundness, testability, and operational readiness |
| `/ygs-refine-architecture` | Evolve system architecture: deep-module principles, Design It Twice, inline glossary/ADRs |
| `/ygs-review-architecture` | Critique architecture for depth, scalability, and proportionality |

### Grooming & Sprint Readiness

| Skill | Purpose |
|-------|---------|
| `/ygs-enrich-ticket` | Enrich a GitHub or Jira ticket with missing ACs and/or an implementation plan — converts partial specs without discarding them, researches the code base within bounds, writes idempotent generated sections only with `--apply`; batch mode |
| `/ygs-sprint-ready` | Pre-planning ticket validator for GitHub and Jira — grades each ticket Pass/Partial/Missing with quoted evidence, computes the status and report with `scripts.tickets.readiness`, reports story points per lane, carry-over and hidden rollover, enriches what an agent can fix, lists what needs a person |

### Team Intelligence

Ambient awareness skills — gather signals across tracker and Slack, synthesize for the team.
Requires `.ygs/tracker.yml` (copy from `skills/shared/tracker-config-example.yml`).
Supports GitHub (`gh`) and JIRA/Bitbucket (`acli`) interchangeably. Slack optional.

| Skill | Purpose |
|-------|---------|
| `/ygs-standup` | Daily standup brief: per-person status and story points by lane (pending / in progress / review / done), ticket stage and review queue (`shared/progress-signals.md`), silence signals, dependency risks, discussion questions; `--me` for your own work only |
| `/ygs-risk-scan` | Ranked sprint risk report: stale work, review bottlenecks, dependency chains, capacity gaps |
| `/ygs-sprint-plan` | Sprint planning: propose scope from backlog, flag blockers and dependency conflicts before they enter sprint |

**Setup:**
```bash
cp ~/.claude/skills/you-got-skills/skills/shared/tracker-config-example.yml .ygs/tracker.yml
# edit .ygs/tracker.yml with your project details

# Required env vars (add to shell profile or secrets manager):
export JIRA_BASE_URL=https://yourorg.atlassian.net
export JIRA_EMAIL=you@company.com
export JIRA_API_TOKEN=ATATT3x...          # from id.atlassian.com/manage/api-tokens
export SLACK_BOT_TOKEN=xoxb-...           # optional, see skills/shared/slack.md
```

### Discovery

| Skill | Purpose |
|-------|---------|
| `/ygs-interview` | One-question-at-a-time intent extraction for underspecified asks — closes the want-vs-stated-want gap before any spec or code |
| `/ygs-brainstorm` | Design gate before writing code — classifies work (spike/bounded/architectural), explores approach, requires approval before any implementation |
| `/ygs-wayfinder` | Decision-map planning for fog-bound efforts — charts decision tickets and resolves one per session until the path to a PRD is clear |
| `/ygs-prototype` | Build something concrete to settle a design question: interactive state machine (logic mode) or side-by-side UI variants (ui mode) |

### Planning & Execution

| Skill | Purpose |
|-------|---------|
| `/ygs-estimate` | Complexity-based estimation: t-shirt sizing, story points, capacity planning with KTLO buffers |
| `/ygs-wbs` | Work Breakdown Structure: vertical-slice tasks with HITL/AFK classification and dependency waves |
| `/ygs-spike` | Time-boxed spike to validate a hypothesis — feasibility, performance, or integration proof |
| `/ygs-plan` | Turn a decided task into an ordered, verifiable plan with scope lockdown, then execute it step by step |
| `/ygs-tdd` | Test-first loop: one failing test, minimal code, refactor on green |
| `/ygs-implement` | Implement a task with scope guardrails, checkpoints, and deviation tracking |
| `/ygs-guard` | Guard rail for autonomous or risky work: a PreToolUse hook that blocks destructive commands, secret and `.git` writes, and edits outside frozen or allowed paths; policy in a human-only `.ygs/guard.json` |
| `/ygs-git` | Atomic commits, save-point pattern, semantic versioning, changelog hygiene |
| `/ygs-worktree` | Git worktree management — isolate feature work in a linked worktree before implementing |
| `/ygs-sync` | Bidirectional sync: keep design docs accurate as implementation evolves |
| `/ygs-parallel` | Dispatch independent parallel subagents for 2+ tasks with no shared state or sequential dependencies |

### Reviews

| Skill | Purpose |
|-------|---------|
| `/ygs-review-pr` | Full PR review: fetch diff, four-domain analysis (correctness/security/API/SRE), ranked findings by severity, verdict (APPROVE/REQUEST_CHANGES/COMMENT) |
| `/ygs-review-deep` | Deep PR review: thirteen specialist dimensions (logic, security, red team, architecture, simplification, performance, testing, observability, maintainability, conventions, API contract, state machines, data migration), discard log, verdict and P1-P3 ranking. |
| `/ygs-code-review` | Two-pass code review (critical/informational) with testing discipline |
| `/ygs-security-review` | Security audit + red-team adversarial analysis |
| `/ygs-sre-review` | Operational review: failure modes, observability, capacity, rollback, deploy gate |
| `/ygs-ui-review` | UI/UX review: accessibility, consistency, responsiveness |
| `/ygs-api-review` | API review: breaking changes, conventions, backwards compatibility |
| `/ygs-receive-review` | Receive and evaluate code review feedback — evaluate technically before implementing, push back with reasoning when warranted |

### Testing & Quality

| Skill | Purpose |
|-------|---------|
| `/ygs-qa` | QA testing with health scoring. Local diff by default; given a PR/issue it derives test cases from the acceptance criteria, runs API (curl) and UI (Playwright) checks against a URL, container or built ref, and, when a baseline is supplied (`--baseline-url`, `--baseline-image` or `--baseline-ref`), compares baseline vs candidate; without one it only verifies; `--repro` proves a reported bug on one baseline (REPRODUCED / NOT REPRODUCED / INCONCLUSIVE) and never posts to the tracker |
| `/ygs-flaky-test` | Flaky-test detect + prove + diagnose: smart reruns with Wilson-interval verdicts, order-pollution bisection, runtime/static cause signatures. Works for GitHub and Bitbucket/Jira tickets; never changes code |
| `/ygs-analyze` | Deep analysis: issue/bug archaeology (root cause, PR blame, gaps) or code analysis (flaky tests, perf, static analysis, coverage); detects mode from input |
| `/ygs-uat` | User acceptance testing from customer perspective |
| `/ygs-test-impact` | Test impact analysis: map changed files to affected tests via naming conventions and import graphs, partition into balanced shards, report coverage gaps |
| `/ygs-build-optimize` | CI pipeline optimization: detect platform, profile step timings, suggest concrete config changes for parallelization, caching, sharding, sparse checkout |
| `/ygs-contract-test` | API contract testing: record interactions via api-mock-service, validate producer/consumer contracts, run 11-strategy mutation testing, export JUnit results |
| `/ygs-fuzz-test` | API fuzz testing: 7 field-level + 4 sequence-level mutation strategies, 8-class CWE security injection testing, delta-debugging failure shrinking |
| `/ygs-perf-optimize` | Structured performance optimization: baseline, one change at a time, Welch t-test proof, regression guard |

### Pre-Ship & Ship

| Skill | Purpose |
|-------|---------|
| `/ygs-review-ready` | Pre-PR gate: hygiene + tests + quick review in one pass/fail signal — lighter than ygs-ship, runs from hooks or CI |
| `/ygs-ship` | Ship workflow: calls review-ready as a gate, then exercises the feature, bumps version, updates changelog, creates PR |

### Operations & Learning

| Skill | Purpose |
|-------|---------|
| `/ygs-observe` | Production instrumentation: structured logging, RED metrics, OpenTelemetry tracing, symptom-based alerting |
| `/ygs-wizard` | Generate a guided interactive bash setup script for procedures only a human can complete: credentials, OAuth flows, CI secrets, third-party dashboards |
| `/ygs-investigate` | Disciplined debugging: feedback loop, hypotheses, root-cause enforcement, backward tracing, architectural handoff |
| `/ygs-triage-ci` | CI/pipeline failure investigation: classify failure type, reproduce locally, fix or escalate with a structured brief |
| `/ygs-write-skill` | Create or improve YGS skills — SDO-optimized descriptions, DRY shared modules, skill verification |
| `/ygs-ask` | General-purpose assistant: answer questions, fetch live Jira/GitHub data, Slack-friendly output |
| `/ygs-triage` | Issue triage state machine: classify, reproduce, write agent briefs, track out-of-scope rejections |
| `/ygs-deprecate` | Deprecation and migration: Expand/Contract schema migrations, Strangler pattern, zombie code removal |
| `/ygs-learn` | Capture and surface operational learnings across sessions. When invoked post-merge (with PR data), also runs a single-PR health check (spec coverage, design decisions, security/SRE, review quality, CI churn, sloppiness signals) and produces a combined report posted to the PR and issue. |
| `/ygs-retro` | Retrospective on recent work: keep/start/stop recommendations, git commit-type ratios, hotspot files |
| `/ygs-handoff` | Compress session into a handoff doc for the next session |
| `/ygs-changelog` | Generate changelog from git history and task files |

### Codebase Intelligence

Long-horizon analysis skills that look across many commits to detect patterns that per-PR review misses.

| Skill | Purpose |
|-------|---------|
| `/ygs-codebase-audit` | Post-merge codebase archaeology: analyze last N commits (default 1000) across 8 dimensions — hotspots, temporal coupling, duplicate abstractions, architecture drift, security, test coverage gaps, commit health, knowledge silos, and **sloppiness** (verbosity ratio, erosion score, churn × complexity hotspots). Metrics dashboard includes benchmark-calibrated thresholds (established repos vs. AI-generated baselines). |
| `/ygs-pr-audit` | Merged PR gap analysis: audit last N PRs (default 50) for spec gaps (missing acceptance criteria), design gaps (undocumented architecture decisions), skills gaps (findings human reviewers caught that bots missed), and industry practice gaps (oversized PRs, rubber-stamp reviews). Produces a findings report with metrics dashboard (spec coverage %, skill catch rate, human review burden) and a skill_improvements.json proposing concrete skill/doc updates. Includes a verification phase that re-examines every finding against cited PR evidence before reporting. |
| `/ygs-merge-queue` | Read-only merge queue analysis: group open PRs by scope lane, score blast-radius and risk, flag PRs needing human review. Produces a condensed Slack summary (~600 chars) and a full HTML report artifact. Works for GitHub and Bitbucket repos. |
| `/ygs-pr-risk` | Single-PR risk review: problem/solution analysis, code quality assessment, risk dimensions (security, data, API, SRE), blast radius, and structured findings. Read-only — no PR mutations. `@bot pr-risk <pr>` (alias `@bot scope <pr>`) runs it; the report carries one metrics table (scope, risk, human vs bot comments, tasks, reviewers, commits, major/critical issues). |

**ygs-codebase-audit arguments:** `[<repo-url>] [--commits 1000] [--focus all|architecture|security|tests|duplicates|health|sloppiness] [--target <branch>]`

**Usage:**
```bash
/ygs-codebase-audit                                          # analyze codebase in CWD
/ygs-codebase-audit https://github.com/org/repo             # audit a specific repo
/ygs-codebase-audit --commits 500 --focus architecture      # focused audit
/ygs-codebase-audit --target feature/xyz                    # audit specific branch
```

Via Slack (with Formicary integration): `@bot code-audit` or `@bot codebase-audit [--target <branch>]`

**ygs-pr-audit arguments:** `[--n-prs 50] [--focus all|spec|design|skills|practices|learnings] [--state merged|declined|open|all] [--reviewers a,b] [--dry-run] [--no-changelog] [--breaking-diffs 60]`

**Usage:**
```bash
/ygs-pr-audit                                                # audit PRs in CWD repo (merged+declined)
/ygs-pr-audit --n-prs 30 --focus skills                     # focused skills gap audit
/ygs-pr-audit --state all                                    # include open PRs
/ygs-pr-audit --reviewers alice,bob --n-prs 40 --dry-run     # learn what these reviewers look for; reports only, no PR
```

Via Slack (with Formicary integration): `@bot pr-audit` or `@bot pr-audit <repo-url> [--state all]`

**ygs-merge-queue / ygs-pr-risk arguments:** `[<pr-url-or-number>]`

**Usage:**
```bash
@bot mq [<repo-url>]                      # merge queue analysis for a repo
@bot pr-risk <pr-url-or-number>           # deep single-PR risk review
@bot scope <pr-url-or-number>             # alias for pr-risk
```

### Generic Skill Invocation (via Formicary)

Any skill can be run against any repo from Slack using the `skill` command:

```
@bot skill ygs-analyze myapp --branch release/4.20 -- focus on test coverage
@bot skill ygs-review-pr myapp 4444
@bot skill ygs-security-review --repo https://github.com/org/repo --branch release-2.0
@bot skill ygs-investigate -- investigate flaky test JIRA-123
@bot skill ygs-qa myapp -- run E2E tests
@bot skill ygs-qa myapp --branch main --dind -- spin up containers and run tests
@bot skill ygs-qa https://github.com/org/repo/pull/12 --url https://staging.example.com
@bot skill ygs-qa https://bitbucket.org/ws/repo/pull-requests/12 --baseline-url https://prod.example.com --url https://pr-12.example.com
@bot skill ygs-flaky-test https://github.com/org/repo/issues/42
```

A GitHub PR/issue URL or a Bitbucket PR URL as the first argument names the repository (no `--repo` needed). A bare Jira key (`ABC-123`) becomes the identifier; a test path or ticket text without a URL goes after `--` or with `--repo`. `ygs-qa --image/--compose` needs `--dind`.

Positional shorthand: first word after skill = repo, first number = PR/issue ID. Flags: `--repo`, `--branch`, `--tracker`, `--model`, `--service`, `--dind`, `-- <instructions>`. Repo names are expanded using org config. See [ai-dev-tools](https://github.com/bhatti/ai-dev-tools) for details.

**Flags reference:**

| Flag | Description |
|------|-------------|
| `--repo <url\|name>` | Repo URL or short name (expanded via org config) |
| `--branch <name>` | Branch to check out (default: `main`, or `BB_REPO_BRANCH` / `GH_REPO_BRANCH` from org config) |
| `--tracker github\|jira` | Force tracker type |
| `--model <alias\|id>` | Override Claude model: an alias from ai-dev-tools `scripts/common/models.json` (`haiku`, `sonnet`, `opus`, `low`, `high`, `default`, ...) or a full model ID; a typo fails the job with the alias list |
| `--turns <n>` | Max Claude turns (default: MAX_TURNS_ADHOC) |
| `--service <image:tag>` | Start a sidecar container; skill accesses it at `localhost:$SERVICE_PORT` |
| `--service-port <port>` | Port for the service sidecar (default: 9000) |
| `--service-cmd <cmd>` | Override sidecar entrypoint command |
| `--service-args <args>` | Extra args appended to the sidecar command |
| `--dind` | Enable Docker-in-Docker: start a Docker daemon sidecar, set `DOCKER_HOST=tcp://localhost:2375`. Use for skills that build or run containers (e.g. `ygs-qa --image`, integration tests); the job is BLOCKED early when no daemon is reachable. |
| `-- <text>` | Additional instructions passed verbatim to the skill |

## Shared Modules

Reusable protocols in `skills/shared/` referenced by individual skills. Not invoked directly — skills pull them in as needed.

| Module | Purpose |
|--------|---------|
| `shared/ac-format.md` | Given/when/then AC template with `Test:` lines, DoD checklist fields, out-of-scope block format — referenced by enrich-ticket, sprint-ready |
| `shared/ticket-readiness.md` | Ticket grading (Pass/Partial/Missing + evidence rule), the single status table, optional `.ygs/readiness.yml`, the lane model, sprint load and carry-over flags, questions with recommendations, idempotent write rules for Jira (ADF) and GitHub, report and JSON — referenced by sprint-ready, enrich-ticket |
| `shared/confidence-rubric.md` | 0–100 implementation plan confidence scoring (repo evidence + ticket fit − blast radius) with HIGH/MEDIUM/LOW decision thresholds — referenced by enrich-ticket |
| `shared/hygiene-checks.md` | Pre-PR mechanical checklist: BLOCKER violations (debug artifacts, hardcoded credentials, logic mixed with cleanup) and WARN violations (stale TODOs, commented-out code) — referenced by review-ready, ship |
| `shared/gate-integrity.md` | Scan for diffs that weaken their own proof (skipped tests, loosened assertions, relaxed thresholds, suppressions, pipeline bypasses, swallowed failures); findings are ASK, never auto-fixed — referenced by code-review, review-pr, review-deep, review-ready, ship, qa |
| `shared/completion-signals.md` | Canonical DONE/DONE_WITH_CONCERNS/BLOCKED signals |
| `shared/condition-based-waiting.md` | Replace sleep/timeouts with condition polling — polyglot patterns |
| `shared/definition-of-done.md` | Project-wide quality bar: Correctness / Quality / Integration / Ship-readiness |
| `shared/dep-audit.md` | Polyglot dependency audit commands |
| `shared/docs-discovery.md` | Canonical PRD/TRD/ADR discovery commands |
| `shared/ears-patterns.md` | EARS requirement patterns reference (six temporal forms) |
| `shared/functional-design.md` | Functional design principles and anti-patterns checklist |
| `shared/init.md` | Step 1 bootstrap for team-intelligence skills: config load + credential verify |
| `shared/evidence-rules.md` | Evidence bar for QA and flaky-test work: outcome vocabulary, zero-tests-is-never-pass, infra vs product failures, citation and redaction rules |
| `shared/pr-context.md` | Fetch a PR + linked issues + acceptance criteria + diff for GitHub and Bitbucket/Jira, with untrusted-input rules — referenced by review-pr, qa, flaky-test |
| `shared/pr-metrics.md` | PR metrics defined once (comments human/bot, tasks, P1 ("major") issues, reviewers incl. bots, commits) and the one-table rendering rule — referenced by pr-risk, pr-audit, merge-queue, review-pr, review-deep, pr-queue, standup |
| `shared/progress-signals.md` | Ticket stage (Planned → In progress → PR open → In review → Done), needs-review queue and the team-vs-`--me` scope rule, computed by the pipeline — referenced by standup, pr-queue |
| `shared/output-format.md` | Slack-compatible bullet-row format enforced by standup/risk-scan |
| `shared/ownership-principles.md` | Senior engineer mindset: trust nothing, verify everything, judgment over obedience |
| `shared/refine-scaffold.md` | Common one-question-at-a-time protocol for all refine skills |
| `shared/review-scaffold.md` | The one review protocol: reviewer stance, diff gather, P1/P2/P3 + Question scale, finding format (`file:line at head <sha7>`, comment to the author), verdict; pulls in signal rules and proof standard |
| `shared/review-signal-rules.md` | What a finding must be (real, introduced by the PR, worth a senior engineer's time) and what is never reported (pre-existing, linter-caught, style, speculative) |
| `shared/flow-metrics.md` | DORA and flow metrics defined once: cycle time and change lead time, the ship-date ladder, bands, and how to read XmR control charts (common vs special cause, three signals, no calendar recalculation) — referenced by pr-audit, merge-queue, standup, retro |
| `shared/empirical-method.md` | Trusting a number and running experiments: explain the number, benchmark checklist, preregistered controls and ablation, hill-climb loop with a decision log — referenced by perf-optimize, spike, write-skill, retro |
| `shared/engineering-principles.md` | The 24 working rules (root cause, type-system and boundary discipline, subtract before add, prove it works, sequence verifiable units, ...) each with a signal and where it applies, plus the enforcement ladder and shift-left rule; reviews cite a rule by id (P2 by default) — read once by `review-scaffold.md`, and by the builder skills |
| `shared/prior-art.md` | The three history questions (who would care, has anyone solved this, where is this already written and by whom) answered from the repository by `scripts/common/prior_art.py`, how to turn the facts into reuse, abstraction and over-engineering findings, and the computed code-health metrics |
| `shared/project-goals.md` | Goals file (`.ygs/goals.md`: ordered goals, verification bars, non-goals), the status file and the goal-fit check — referenced by review-intent, wbs, plan, enrich-ticket, interview, sprint-ready, sprint-plan, merge-queue, pr-audit |
| `shared/review-proof.md` | Proof standard: pin base/head SHAs, reproduce or it is a Question, steelman the author first, at least 3 benchmark runs, claim ledger |
| `shared/review-intent.md` | Intent discovery before reading code: ticket, acceptance criteria, linked design docs, existing comments; PR-body-vs-code disagreements |
| `shared/review-synthesis.md` | Merging specialist output: discard log (`reports/findings_discarded.md`), dismissed-findings memory, adjacent issues outside the PR (`in_pr:false`), monotonic routing |
| `shared/review-env-matrix.md` | Deployment-mode, scale, concurrency and failure-case checklist, extended by a repo's `.ygs/review-rules.md` |
| `shared/review-feedback-loop.md` | Recording human dispositions (agreed, missed by us, dismissed) in `review-knowledge` and promoting repeats to rules |
| `shared/findings-schema.md` | The single `findings.json` schema shared by review-pr, pr-risk and the scripts that post or gate on it |
| `shared/tdd-loop.md` | RED, GREEN, REFACTOR loop and test hygiene — referenced by implement, tdd, parallel |
| `shared/task-plan.md` | Plan format: bite-sized steps each with a test and verification command, plus an Out of scope list — referenced by plan, implement |
| `shared/ai-failure-modes.md` | Catalogue of patterns where AI-generated code characteristically fails review, for self-audit while implementing and as a review specialist's checklist |
| `shared/design-metrics-table.md` | The one canonical table every design-quality report must emit |
| `shared/design-principles.md` | SOLID, package cohesion, stability metrics, hotspot coupling and readability: the single reference |
| `shared/nfr-checklist.md` | Non-functional requirements checklist for each SDLC stage (PRD, TRD, review) |
| `shared/merge-queue-metrics.md` | Merge-queue scope keys, lanes, blast radius and defect-origin signals; DORA definitions live in `flow-metrics.md` |
| `shared/risk-criteria.md` | HIGH/MEDIUM/LOW risk severity rules used by standup and risk-scan |
| `shared/slack.md` | Slack bot token setup and query patterns for team-intelligence signals |
| `shared/subagent-dispatch.md` | Patterns for crafting isolated, self-contained subagent prompts |
| `shared/test-runner.md` | Polyglot test runner: auto-detect and run Makefile/npm/cargo/pytest/go suites |
| `shared/testing-discipline.md` | Testing rules: no flaky tests, no sleeps, iron law, rationalization table |
| `shared/tracker.md` | DRY query patterns for GitHub (`gh`) and JIRA/Bitbucket (`acli`) |
| `shared/tracker-config-example.yml` | Starter config for GitHub/JIRA tracker integration |
| `shared/breaking-change-signals.md` | What breaks consumers (contracts, enums, data, behaviour behind an unchanged contract), blast radius (external/internal, always-large areas) and the tests that fit each; used by pr-audit's changelog, api-review and review-pr |
| `shared/review-knowledge-format.md` | Categories and checklist-item format for review learnings (what senior reviewers look for) used by pr-audit and the generated `review-knowledge` skill |
| `shared/pr-audit-context.md` | PR data schema, bot detection rules, issue-linking conventions, skill-to-bot mapping for pr-audit |
| `shared/verification-gate.md` | Iron law: no completion claims without fresh verification evidence |
| `shared/sloppiness-metrics.md` | Single source of truth for sloppiness metrics: Verbosity/Mass/Erosion formulas, benchmark numbers (AI-gen vs. established repos), CC thresholds, verbosity anti-pattern catalogue, and tooling (lizard, jscpd). Referenced by codebase-audit, review-deep, code-review, and learn skills. |
| `shared/quality-checklist.md` | Master quality checklist applied across all implement/review/audit skills at appropriate depth. Covers: sloppiness, CC thresholds, cyclic dependencies, modular boundaries, test coverage, observability, security basics, SRE basics. Includes a depth guide (deep for implement/review, aggregate for audit). Skills reference this instead of duplicating rules. |

## Typical Workflow

```
/ygs-wayfinder               → (optional) Chart decision map for fog-bound efforts before speccing
/ygs-interview               → (optional) Extract confirmed intent before speccing
/ygs-brainstorm              → Design gate: classify work, explore approach, get approval
/ygs-prototype               → (optional) Build throwaway artifact to answer a design question
/ygs-refine-prd              → Question until requirements are precise
/ygs-review-prd              → Independent critique
/ygs-refine-trd              → Question until design is sound
/ygs-refine-architecture     → For larger changes: define system architecture
/ygs-review-trd              → Validate design
/ygs-estimate                → T-shirt sizing + story points + capacity planning
/ygs-wbs                     → Hierarchical work breakdown into vertical-slice tasks (PRD or ticket-first)
/ygs-spike                   → Time-boxed experiment to validate risky unknowns
/ygs-enrich-ticket           → Write ACs and/or codebase-grounded impl plan for a ticket
/ygs-sprint-ready            → Grade ticket readiness (GitHub or Jira) before planning; enrich what an agent can fix
/ygs-worktree                → Isolate feature work in a linked worktree
/ygs-plan                    → Ordered, verifiable plan with scope lockdown (execute with --execute)
/ygs-tdd                     → Build test-first: red, green, refactor
/ygs-implement               → Build with discipline (invariants pre-flight in step 1.5)
/ygs-git                     → Commit with discipline (save-point pattern, atomic commits)
/ygs-parallel                → Dispatch independent tasks to parallel subagents
/ygs-guard                   → Block destructive commands and out-of-scope writes during autonomous work
/ygs-triage                  → Classify issues, write agent briefs
/ygs-review-pr               → Full PR review (five domains, proven P1-P3 findings, verdict)
/ygs-review-ready            → Pre-PR gate: hygiene + tests + quick review before opening PR
/ygs-receive-review          → Evaluate and respond to review feedback (verify before implementing)
/ygs-code-review             → Two-pass review
/ygs-security-review         → Security + red-team
/ygs-sre-review              → Operational readiness
/ygs-qa                      → Test with health scoring
/ygs-uat                     → Customer perspective validation
/ygs-sync                    → Sync design docs with implementation reality
/ygs-ship                    → Test, version, PR (checks deploy freeze)
/ygs-observe                 → Instrument: logging, metrics, tracing, alerting
/ygs-wizard                  → Generate interactive bash wizard for human-in-loop ops procedures
/ygs-deprecate               → Retire features and APIs safely
/ygs-learn                   → Capture atomic learnings as they happen
/ygs-retro                   → Learn and improve
/ygs-test-impact             → Map changed files to affected tests, partition into shards
/ygs-build-optimize          → CI pipeline optimization: caching, sharding, sparse checkout
/ygs-contract-test           → API contract testing via api-mock-service + mutation testing
/ygs-fuzz-test               → API fuzz testing: mutations, injection, failure shrinking
/ygs-codebase-audit          → Post-merge archaeology (hotspots, drift, silos, test gaps)
/ygs-pr-audit                → Merged PR gap analysis (spec, design, skills, practices)
```

## Project Conventions

When you use these skills in a project, they create:

```
your-project/
├── CONTEXT.md            # Domain glossary (created lazily by refine skills)
├── .out-of-scope/        # Rejected feature knowledge base (concept-slug.md)
├── docs/
│   ├── intent/           # Confirmed intent docs (ygs-interview output)
│   ├── prd/              # Product requirements (YYYY-MM-DD-slug.md)
│   ├── trd/              # Technical designs (YYYY-MM-DD-slug.md)
│   ├── adr/              # Architecture decision records (NNN-slug.md)
│   ├── architecture/     # System architecture / design docs
│   ├── spikes/           # Spike findings
│   ├── learnings/        # Operational learnings (YYYY-MM-DD-slug.md)
│   └── threat-models/    # Security threat models
└── tasks/
    ├── backlog/          # Not started (task-NNN.md)
    ├── in-progress/      # Being worked on
    └── done/             # Completed
```

**Multi-product hierarchy:** For organizations with multiple products/projects, docs support nesting: `docs/prd/{product}/{project}/YYYY-MM-DD-slug.md`. Skills auto-detect which convention is in use.

Tasks use **directory-as-status**: moving a file changes its status. All git-tracked, no database.

## Engineering Principles

These principles are embedded throughout the skills:

- **Deep modules over shallow** — Small interfaces with rich implementation. Pass-throughs are a smell.
- **Testability as design signal** — If you can't test without mocking internal code, the design is wrong.
- **Stubs at boundaries only** — Real implementations for owned code; stubs only at 3rd-party/OS edges.
- **Vertical slices** — Tasks cut through all layers end-to-end, not horizontal layer-by-layer.
- **Proportionality** — Complexity must be justified with data, not hypothetical future needs.
- **P1/P2/P3 severity** — One scale for every review: P1 blocks merge, P2 is a real defect or risk, P3 is optional; an unproven claim is a Question, never a severity (`shared/review-scaffold.md`).
- **EARS notation** — Behavioral requirements use one of six temporal patterns (Ubiquitous, Event-driven `When`, State-driven `While`, Optional feature `Where`, Unwanted behaviour `If/Then`, Complex `While`+`When`). Every MUST requirement needs an `If/Then` failure mode. See [EARS reference](skills/shared/ears-patterns.md).
- **Scope guardrails** — Pause and ask when scope exceeds plan. No silent creep.
- **Deviation tracking** — "Design said X, did Y because Z" is captured explicitly.
- **Feedback loops first** — Debugging starts with a fast, deterministic pass/fail signal.
- **Design It Twice** — When an interface feels forced, explore 3+ radically different designs before committing.
- **HITL/AFK classification** — Every task is classified by whether an agent can complete it autonomously.
- **Inline glossary maintenance** — Domain terms resolved during refinement update CONTEXT.md immediately.
- **Durable over precise** — Agent briefs use behavioral contracts, not file paths that go stale.

## Design

- **Convention over configuration** — No config files, just directory conventions
- **Each skill is independent** — Use any subset, no required ordering
- **DRY shared scaffolding** — Common protocols (review, refine, test-run) in `skills/shared/`, referenced by individual skills
- **Compact** — Skills are 40-100 lines of markdown, scannable in 30 seconds
- **No external deps** — Just Claude Code + optionally `git` and `gh`
- **Strongly-typed language focus** — Interfaces + DI, clean seams, type safety
- **Extensible** — Add new skills by creating `skills/<name>/SKILL.md`
- **Organized by concern** — Skills use `references/` subdirectories for detailed checklists, keeping SKILL.md focused and scannable

## Optional CLI Tools

Skills use these when available (graceful fallback if missing):
- `git` — diff-based reviews, branch detection
- `gh` — GitHub CLI for PR workflows

## Credits

Inspired by and borrowing best practices from:
- [gstack](https://github.com/garrytan/gstack) — Comprehensive AI engineering workflow system
- [mattpocock/skills](https://github.com/mattpocock/skills) — Engineering skills with deep-module principles and structured refinement
- [OpenSpec](https://github.com/fission-ai/openspec) — Specification-driven development with RFC 2119 requirements and Given/When/Then scenarios
- [OpenSPDD](https://github.com/gszhangwei/open-spdd) — REASONS Canvas structured prompts and bidirectional design-code synchronization
- [BMAD-METHOD](https://github.com/bmadcode/BMAD-METHOD) — Scale-adaptive rigor, skill chaining, and ceremony-proportional-to-risk
- [Kiro](https://kiro.dev/docs/specs/) — dependency waves for parallel task execution
- [EARS (Easy Approach to Requirements Syntax)](https://alistairmavin.com/ears/) — six temporal patterns (Ubiquitous, Event-driven, State-driven, Optional feature, Unwanted behaviour, Complex) for unambiguous, testable requirements
- [Shahzad Bhatti's engineering blog](https://shahbhat.medium.com) — API design patterns, microservice security, fault tolerance, transaction boundaries, production readiness, and post-mortem practices
- ["Measuring Code Sloppiness"](https://earendil.com/posts/measuring-code-sloppiness/) — Verbosity ratio and Erosion score formulas, benchmark data showing AI-generated code is ~2× more verbose and eroded than established repos; basis for `shared/sloppiness-metrics.md` and the `[SLOP]` audit dimension
- **[Superpowers](https://github.com/jessevictors/superpowers)** — Complementary skills with deep execution-time discipline: subagent-driven development, strict TDD, systematic debugging, and worktree isolation. Pairs well with YGS's planning and team-intelligence coverage.

## License

MIT
