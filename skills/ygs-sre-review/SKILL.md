---
name: ygs-sre-review
description: "Use when a production-bound change needs review of failure modes, observability, stateful components, rollback safety, and on-call impact."
---

# SRE Review

Read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md`. It sets the stance, the P1/P2/P3 scale, the finding format and the verdict.
Read `~/.claude/skills/you-got-skills/skills/shared/review-env-matrix.md`. Check each change against the deployment modes and failure cases it reaches.

For detailed checklists, read:
- `references/production-readiness.md` — Deployment, resilience, observability, DR
- `references/testing-reliability.md` — Test pyramid, chaos, property-based, caching scenarios

## Step 1: Get scope

Follow the diff protocol in the scaffold and pin the base and head commits. Read the ticket for the intended behavior and rollout plan. Identify changes to: infrastructure, configuration, stateful services, deployment configs, database schemas, background jobs, queues, caches.

## Step 2: Failure mode analysis

For each changed component:

1. **What happens when it fails?** — Crash, hang, corrupt data, silent degradation?
2. **Blast radius** — Does failure cascade? What other services are affected?
3. **Recovery path** — Auto-recovers? Requires manual intervention? How long?
4. **Data durability** — Can data be lost during failure? Is it recoverable?
5. **Partial failure** — What if it half-succeeds? Inconsistent state possible?

## Step 3: Observability

1. **Logging** — Are failures logged with enough context to diagnose? Structured key-value pairs?
2. **Metrics** — Are key operations instrumented (latency, error rate, throughput)?
3. **Alerting** — Would on-call be paged for failures? Are thresholds appropriate?
4. **Tracing** — Can a request be traced end-to-end through this change?
5. **Health checks** — Updated to reflect new dependencies?

If a new critical path cannot be seen failing (no log, metric or alert), that is a P1; if instrumentation is thin, a P2. Recommend `/ygs-observe` for the feature author to add structured logging, RED metrics, and tracing before deploy. Use `~/.claude/skills/you-got-skills/skills/ygs-observe/references/observability-checklist.md` as the acceptance gate.

## Step 4: Operational risk

1. **Stateful changes** — New persistent state? Migration path? Backwards-compatible schema?
2. **Resource consumption** — Memory growth? Connection pool exhaustion? Disk usage?
3. **Concurrency** — Race conditions under load? Thundering herd? Hot keys?
4. **Dependencies** — New external dependencies? Timeout/retry/circuit-breaker configured?
5. **Capacity** — Can this handle 10x current load, and millions of requests or records? Where does it break first? A capacity, latency or memory claim needs a measurement against the base (at least three runs on realistic data size), not an estimate.
6. **Failure cases** — Dependency slow, down or returning partial results; retries and retry storms; restart in the middle of an operation.

## Step 5: Deployment safety

1. **Rollback** — Can this be rolled back without data loss? Does rollback require migration?
2. **Feature flags** — Should this be behind a flag for gradual rollout?
3. **Backwards compatibility** — Can old and new versions coexist during deploy?
4. **Database migrations** — Online-safe? Locks tables? Backwards-compatible?
5. **Configuration changes** — Can old config format still be read by new code?

## Step 6: On-call impact

- Does this change what on-call needs to know?
- New runbook entries needed?
- New alerts that will fire?
- Changed behavior that existing dashboards won't show?

## Step 7: Report

Apply the proof standard from the scaffold to each finding (quote it, steelman the author, unproven claims become Questions). Use the scaffold finding format and add a Category: Failure mode, Observability, Capacity or Deployment. P1 blocks deploy. Write `reports/sre-review.md`.

Report **DONE** or **DONE_WITH_CONCERNS**.

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "We can add observability after launch" | The first incident is the most expensive time to discover you're blind. Instrument before deploy. |
| "Manual testing in staging is enough" | Staging traffic patterns differ from production. Instrumentation and alerting must be verified before prod. |
| "Rollback is always possible" | Rollback that requires manual migration or coordination is not a rollback — it's a recovery. Verify the actual steps. |
| "It's stateless, so failure modes are simple" | Stateless services still fail: memory leaks, thread exhaustion, downstream timeouts, cache stampede. |
| "On-call already knows how this works" | On-call at 2am has limited memory. New runbook entries for new failure modes are not optional. |

---

## Deploy gate (optional — invoke with `--gate`)

When invoked with `--gate`, act as a deploy safety gate:

### Pre-deploy checklist
1. All tests pass. Read `~/.claude/skills/you-got-skills/skills/shared/test-runner.md`.
2. No P1 findings from Steps 2-6 above
3. Rollback path verified (Step 5.1)
4. Monitoring/alerting covers new code paths (Step 3)

### Freeze/unfreeze
- If `--freeze` flag: create `.deploy-freeze` marker with reason and expiry date. All `/ygs-ship` invocations will check this file and block.
- If `--unfreeze` flag: remove `.deploy-freeze` after confirming with user.
- If `.deploy-freeze` exists: report **BLOCKED** with freeze reason.

### Gate verdict
- **CLEAR** — Safe to deploy
- **HOLD** — Fix issues first (list blockers)
- **FROZEN** — Deploy freeze active (show reason + expiry)
