# Review Environment Matrix

A change that is right in one deployment mode can break another. For every behavior the diff changes, decide which modes it reaches and what happens in each. Modes the repository defines in `.ygs/review-rules.md` or its docs take priority over this generic list.

| Axis | Ask |
|------|-----|
| Topology | single node, multi-node or HA, leader and follower, multi-region |
| Hosting | cloud, on-prem, embedded or ephemeral, air-gapped |
| Flags and config | flag on and off, default and non-default config, missing config |
| Lifecycle | upgrade from the previous version, rollback, partial rollout with old and new running together |
| Scale | one request versus millions per second; one record versus millions; many workers |
| Concurrency | two writers, retries, reordering, reconnects |
| Failure | dependency down, slow, partial success, restart in the middle |
| Tenancy | cross-tenant access, per-tenant limits |

Report only modes the change really reaches, and name the code path that reaches them. A mode you only suspect is a Question.
