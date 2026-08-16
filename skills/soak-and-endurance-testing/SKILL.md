---
name: soak-and-endurance-testing
description: Design long-running 24/7 soak and endurance tests that expose memory, goroutine, file-descriptor, connection, queue, timer, cache, WAL, retention, and latency drift. Use when a service must run continuously, when leaks are suspected, or when short load tests pass but operations degrade over hours or days.
---

# Soak and Endurance Testing

## Purpose

Prove that a system returns to a stable operating envelope after sustained realistic traffic, maintenance, and controlled disturbances. A soak test is not merely a long load test: it measures drift, periodic work, retention, restart behavior, and recovery.

## Protocol

1. Capture a clean baseline and freeze the image/configuration identity. Seed a realistic database and object-store population; note row counts and retention settings.
2. Run warm-up, steady-state, periodic workload variations, and a final recovery window. For a 24-hour test, sample every minute and retain raw data; for a shorter preflight, run at least 2–4 hours and label it preliminary.
3. Exercise scheduled work: compaction, cleanup, catalog refresh, token expiry, pool refresh, notification reconnect, log export, and certificate/key rotation where applicable.
4. Perform bounded lifecycle events: pod replacement, rolling upgrade, HPA scale-out/scale-in, provider failure/recovery, and database reconnect. Keep one disturbance active at a time and mark its interval.
5. End with a quiet recovery period. A run fails if the system is healthy only while traffic is high but cannot drain queues, close connections, or reclaim memory afterward.

## Drift Signals

Track absolute values and slopes for:

- RSS/heap, allocation and GC, goroutines, timers, file descriptors, sockets, and open database connections;
- p50/p95/p99 latency, error/timeout/cancellation rate, active streams, queue depth, admission wait, and dropped logs;
- PostgreSQL pool wait, idle-in-transaction sessions, locks, deadlocks, WAL volume, table/index growth, vacuum lag, outbox age, and notification reconnects;
- provider quotas/errors, MCP tool duration/results, retry/fallback rates, and retained session/receipt counts.

Use a control chart or compare hourly windows. A rising line, stepwise leak after each rollout, growing p99 with flat throughput, or a nonzero post-recovery queue is evidence even when the process has not crashed.

## Acceptance

- No monotonic resource growth after normalizing for workload and cache warm-up.
- No unbounded queue, retry, notification, receipt, or database-table growth under declared retention.
- Error and tail-latency rates remain inside the SLO, including after disturbances.
- Every replacement/upgrade leaves the fleet with the expected replica count, readiness, leases, cursors, and connection budget.
- A final quiet period returns resource and queue metrics to the baseline envelope.

## Triage

When drift appears, bisect by time and event: workload, scheduled job, deployment, dependency, or retention boundary. Capture goroutine/heap profiles, database activity snapshots, and logs at the first divergence. Do not restart before collecting evidence unless the abort policy requires it.

For Go, combine `pprof` heap/goroutine/block profiles with `runtime/metrics`; for PostgreSQL, capture `pg_stat_activity`, `pg_locks`, WAL and vacuum statistics; for Kubernetes, retain pod UID, restart, eviction, HPA, node, and event timelines.
