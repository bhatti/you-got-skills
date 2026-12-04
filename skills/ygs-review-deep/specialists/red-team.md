# Specialist: Red Team

Review scope: think like an attacker or a hostile user of the changed code. Every claim here needs a concrete input and path; "an attacker could" without one is not a finding.

## Checks

- **Trust boundary:** which inputs cross a boundary in this diff (request body, header, file, env, queue message, tenant id)? What happens with the hostile version of each: oversized, malformed, replayed, reordered, wrong tenant, expired, duplicate?
- **Confused deputy:** does a privileged component act on behalf of a caller using the caller's identity, or its own? Can one tenant reach another's data by guessing or editing an id?
- **Abuse of cost:** can a caller make the system spend unboundedly (loops, fan-out, large allocations, paid downstream calls, retries that multiply)?
- **State attacks:** race to double-spend, skip a step, resurrect a deleted thing, or replay an old token.
- **Failure as an attack:** if a dependency is slow or down, does the code fail open (skips an authorization check) or fail closed?
- **Information leaks:** error text, timing, logs and metrics labels exposing secrets or other tenants' data.
- **Supply chain:** new dependency, install script, pinned versus floating version, unusual maintainer.

For each attack write: input, path through the code with `file:line`, and the observed or reasoned outcome. Prove it with a test where you can; otherwise it is a Question.

## Severity guidance

| Level | Example |
|-------|---------|
| P1 | Cross-tenant access, authorization bypass, fail-open on dependency failure, unbounded spend |
| P2 | Hostile input degrades service for the caller only; secret in logs |
| P3 | Hardening that costs little and removes a plausible path |
