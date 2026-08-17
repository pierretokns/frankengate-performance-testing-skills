---
name: zero-downtime-upgrade-testing
description: Prove safe mixed-version rolling upgrades for PostgreSQL-backed, Kubernetes-hosted services with long-lived streams, active agents, schema migrations, rollback, readiness, and connection-budget constraints. Use when planning releases, expand/contract migrations, EKS rollouts, HPA surge, or three-nines availability.
---

# Zero-Downtime Upgrade Testing

## Define the Upgrade Contract

Freeze the old/new image digests, configuration, schema version, migration
owner, rollout strategy, surge/unavailable limits, PDB, readiness gates, and
rollback command. Define user-visible SLOs for unary requests, long streams,
agent/tool tasks, control-plane writes, and authority freshness.

An upgrade is successful only if the old and new versions can coexist for the
entire rollout window and the system can return to the old binary without data
loss. “Pods became Ready” is not sufficient evidence.

## Required Sequence

1. **Preflight:** verify image provenance, capacity for surge pods, PostgreSQL
   connection headroom, HPA/PDB behavior, migration timeout, and abort/rollback
   access. Start a representative mixed workload before changing anything.
2. **Expand:** add backward-compatible nullable columns/tables/indexes. Run
   large index builds asynchronously or concurrently where supported; never put
   an unbounded index build in the serving startup path. Make interrupted work
   restartable and remove invalid PostgreSQL index remnants safely.
3. **Mixed serving:** roll one pod at a time while old and new pods serve
   concurrently. Exercise reads, writes, notifications, leases, streams,
   agent tools, retries, and config reloads. Confirm both versions understand
   every persisted representation.
4. **Drain:** terminate an old pod during unary requests, long streams, tool
   calls, and queued work. Verify readiness withdrawal, ingress deregistration,
   graceful deadline, client retry behavior, no duplicate side effects, and no
   lost outbox/receipt/lease work.
5. **Contract:** only after all old pods are gone and evidence is stable, enforce
   constraints or remove legacy fields in a separately reversible step.
6. **Rollback:** restore the old image against the new schema and continue
   traffic. Verify authority, notifications, cursors, leases, and data remain
   correct. Then test re-upgrade after a failed or partial rollback.

## Fault and Timing Variants

Test migration failure and retry, pod crash during migration, database failover,
connection refusal, notification reconnect, HPA scale-out during rollout, node
drain, ALB target deregistration delay, provider timeout, and a client disconnect
during a stream. Inject one fault at a time before combining faults.

For every run capture rollout events, pod UIDs, node/AZ, desired/current/ready
counts, target health, HPA metrics, PostgreSQL sessions/locks/WAL, migration
logs, stream/tool outcomes, and the exact schema/image identity.

## Pass/Fail Oracles

- no unsafe DDL lock, schema mismatch, panic, or readiness lie;
- no user-visible outage beyond the declared error budget;
- active streams and agent tasks either finish or follow the declared drain
  policy, with no duplicate or lost side effects;
- old and new pods converge on authorization/configuration state and durable
  outbox/lease/cursor state;
- PostgreSQL connections remain below the budget, invalid indexes do not remain
  active, and migration/backfill work is bounded and restartable;
- rollback and re-upgrade both work, not merely forward deployment;
- after cool-down, queues, connections, retries, and resource use return to the
  pre-upgrade envelope.

Report the maximum user-visible impact, time to readiness withdrawal, time to
recovery, residual stale state, and whether the result is local-only or proven
on the intended EKS/Aurora topology. A passing rolling drill is evidence for an
upgrade SLO; it is not by itself proof of a multi-month three-nines objective.
