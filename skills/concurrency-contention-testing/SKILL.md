---
name: concurrency-contention-testing
description: Find races, deadlocks, starvation, cancellation leaks, queueing failures, unfair admission, and lifecycle edge cases in concurrent services. Use when code uses goroutines, channels, mutexes, pools, leases, callbacks, streaming, agent fan-out, or shutdown/reload paths.
---

# Concurrency and Contention Testing

## Model the Invariants

Write the state transition and safety properties before generating load. Typical properties are: no send on a closed channel, no work after cancellation, every acquired slot is released exactly once, no stale owner can commit, no request is admitted after shutdown begins, and concurrent readers never observe a partial snapshot.

## Test Families

1. **Race and schedule tests:** run `go test -race`, repeat with `-count`, vary `GOMAXPROCS`, and force small buffers/timeouts. Use barriers/channels to create the interleaving instead of relying on luck.
2. **Contention tests:** saturate one lock, queue, pool, provider, database row, or per-client bulkhead while unrelated work runs. Measure wait time, fairness, and unrelated-request latency.
3. **Cancellation tests:** cancel before admission, while waiting, after partial work, during stream delivery, during retry, and during shutdown. Assert prompt return and capacity recovery.
4. **Lifecycle tests:** overlap add/remove/reload/close/restart with reads and requests. Assert generation fencing and that old callbacks/transports cannot republish state.
5. **Stateful model tests:** generate operation sequences against a simple reference model; compare ownership, leases, cursors, receipts, and snapshots after every step.
6. **Stress tests:** repeat the schedule under CPU pressure and realistic fan-out. Monitor goroutines, blocked stacks, mutex/block profiles, and race reports.

## Go Techniques

```bash
go test -race ./path/to/package -run TestLifecycle -count=50 -timeout=10m
go test -run TestStateMachine -count=100 -shuffle=on
go test -run TestContention -blockprofile=block.out -mutexprofile=mutex.out
go test -run TestContention -trace=trace.out
```

Use `-race` as evidence of detected data races, not proof that no race exists. Run invariant tests with the race detector, fuzz/state-sequence generation, and a real PostgreSQL backend when row locks, transactions, notification, or leases are part of the claim.

## Admission and Backpressure

Instrument each boundary separately: top-level request, agent lane, aggregate slot, client bulkhead, provider queue, database pool, and upstream request. A passing test must show that cancellation returns capacity, a large batch cannot starve small work, and a non-cooperative child cannot retain the request forever.

## Failure Criteria

- race/deadlock/panic, send-on-closed-channel, double release, stale publication, or leaked goroutine;
- canceled waiters remain queued, capacity does not return, or fairness is violated beyond the declared bound;
- unrelated traffic misses its latency SLO because one tenant/client/provider is saturated;
- shutdown returns while work can still touch closed storage or transport;
- a model/reference comparison diverges without an explicitly permitted nondeterministic result.

Save the seed, schedule/barriers, race report, profiles, logs, and final state for every failure. Convert each real failure into a deterministic regression before changing the test to be less stressful.
