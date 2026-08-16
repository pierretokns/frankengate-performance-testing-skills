---
name: postgresql-kubernetes-scale-testing
description: Validate PostgreSQL-backed Kubernetes services under replica scaling, connection pressure, pod loss, HPA/rollout surge, migrations, failover, and node/AZ disruption. Use when preparing EKS production, proving zero/minimal-downtime upgrades, or testing a three-nines availability contract.
---

# PostgreSQL and Kubernetes Scale Testing

## Topology Contract

Test the production topology, not a single-process approximation: multiple pods across failure domains, external PostgreSQL/Aurora, real ingress/load balancing, HPA/PDB, metrics, and the same image/config identity. Keep SQLite or an in-memory database outside the production evidence claim.

## Connection Budget

Derive and record a conservative peak, rather than trusting defaults:

```text
peak PostgreSQL connections =
  serving pods × runtime pool
  + one shared LISTEN/NOTIFY session
  + rollout surge and verification sessions
  + config-pool refresh overlap
  + migration/maintenance pool
  + operator reserve
```

Use the actual `max_connections`, pool settings, reserved connections, and concurrent startup schedule. Measure `sql.DB` wait counts/durations, active/idle sessions, transaction age, locks, WAL, and query latency. Test failed pool creation and database refusal; a graceful fallback must not silently bypass authority.

## Scale and Disruption Matrix

Run at 3, 10, and the planned fleet boundary before attempting larger fleets. Include:

- cold start/bootstrap storm and synchronized reload;
- HPA scale-out and scale-in with active streams and agent/tool work;
- one-pod termination, node drain, and AZ capacity loss;
- PostgreSQL latency, connection refusal, lock contention, failover, and recovery;
- rolling upgrade with one surge pod, readiness withdrawal, ALB deregistration, and rollback;
- compaction/retention/vacuum while writes and reads continue.

## Migration and Upgrade Rules

Use expand/contract changes: add nullable columns/tables/indexes, deploy readers/writers that understand both versions, backfill in bounded restartable batches, then enforce constraints or remove legacy fields only after old pods are drained. Large existing indexes use `CREATE INDEX CONCURRENTLY`; retry logic must remove invalid remnants left by interrupted builds.

Run migrations once in a pinned pre-deploy Job. Serving pods verify the recorded schema contract and do not race each other to mutate DDL. Exercise N → N+1, mixed N/N+1 serving, failed migration retry, rollback image against a newer schema, and re-upgrade. Verify data correctness, lock waits, WAL, migration duration, readiness, and user-visible outage.

## Readiness and Correctness

Readiness must include authority freshness and lifecycle state, not merely process health. During a database partition, test that authorization and governance fail closed within the declared lease, while stateless inference behavior follows its explicit policy. After recovery, verify outbox replay, cursors, leases, snapshots, notifications, and post-restart convergence on every pod.

For each disruption record: pod UID, node/AZ, desired/current/ready counts, HPA/PDB events, ingress target state, outage duration, active streams/tools, database sessions/locks/WAL, and lost/duplicated/stale work. A local cluster or loose binary can validate logic; it cannot prove Aurora failover, EKS scheduling, or three-nines availability.
