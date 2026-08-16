---
name: profiling-and-tail-latency
description: Attribute CPU, allocation/GC, I/O, lock, scheduler, and p99/p99.9 latency costs in Go services under a representative workload. Use when investigating a bottleneck, high tail latency, memory growth, queue wait, or whether an optimization is justified.
---

# Profiling and Tail Latency

## Rule

Collect a ranked evidence table before changing performance-sensitive code. “Feels slow,” average latency, or a single flamegraph is not sufficient. Keep workload, build, host, image digest, and profiler settings stable between comparisons.

## Workflow

1. Define the scenario, target SLO, sample count, payload mix, and whether latency includes upstream/provider time. Separate gateway overhead from dependency latency with a deterministic local upstream.
2. Capture a baseline: p50/p95/p99/p99.9/max, throughput, CPU, RSS/heap, allocations, goroutines, file descriptors, queue/pool wait, and error rate. Repeat enough times to quantify variance.
3. Profile under the same steady-state load. Collect CPU, heap/alloc, goroutine, block, mutex, and execution trace artifacts as appropriate; keep expensive profiles time-bounded.
4. Decompose tail latency into admission, queue, lock, database, network, provider, serialization, tool, and response-write intervals. Use trace/span IDs or low-cardinality exemplars, not high-cardinality metric labels.
5. Rank hotspots by cumulative cost and tail contribution. Record hypotheses as supported or rejected with artifact paths.
6. Change one lever, rerun the identical scenario, and report effect size with variance. Stop if the target was not a top contributor or if the change worsens another SLO.

## Go Toolkit

```bash
go test -bench=. -benchmem -cpuprofile=cpu.out -memprofile=mem.out ./path/to/package
go tool pprof -http=:0 cpu.out
go tool pprof -http=:0 mem.out
go tool trace trace.out
```

For a running service, expose pprof only on an authenticated/internal endpoint, sample for a bounded interval, and disable or reduce expensive profiles after collection. Use mutex/block profiles to find waiting, not just CPU profiles to find running work. Use `runtime/metrics`, `GODEBUG=gctrace=1` in controlled runs, and container RSS/PSS to distinguish Go heap from process/container memory.

## Interpretation

- A p99 change with flat average is real if the sample count and workload are stable; inspect queueing and contention first.
- A CPU hotspot is not automatically worth optimizing if it is proportional to useful throughput.
- A memory profile does not explain kernel buffers, mmap, stacks, or cgo allocations; reconcile heap with RSS/PSS.
- A blocked goroutine is not a leak until its owner, lifetime, and cancellation path are understood.
- Do not compare Rust, Go, or release builds by language reputation. Compare the same scenario, protocol, payload, and service boundary.

## Artifact

```markdown
| Rank | Component | Signal | Value | Tail contribution | Evidence |
|---:|---|---|---:|---:|---|
```

Add a baseline fingerprint containing git SHA, image digest, Go version, CPU/memory/node shape, kernel/runtime, build flags, workload generator, cache state, start/end time, and profile settings. Include a hypothesis ledger and the exact rerun command.
