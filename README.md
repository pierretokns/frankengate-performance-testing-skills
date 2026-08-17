# FrankenGate Performance Testing Skills

Reusable Codex skills for finding scalability, latency, concurrency, endurance,
failure-recovery, and PostgreSQL/Kubernetes rollout problems before production.

The suite is intentionally evidence-first. It treats a benchmark as a measured
experiment with a workload contract, observable resources, safety limits, and a
decision artifact—not as a single throughput number.

## Skills

- `performance-test-planner` — choose the smallest useful set of experiments.
- `load-capacity-testing` — baseline, load, stress, spike, breakpoint, and capacity.
- `soak-and-endurance-testing` — 24/7 drift, leaks, retention, and recovery.
- `concurrency-contention-testing` — races, deadlocks, backpressure, cancellation, and fairness.
- `fault-injection-chaos-testing` — controlled provider, database, pod, node, and network faults.
- `profiling-and-tail-latency` — Go CPU/heap/block/mutex/trace and p99 attribution.
- `postgresql-kubernetes-scale-testing` — EKS/Aurora scaling, upgrades, failover, and connection budgets.
- `agent-gateway-performance-testing` — user sessions, agent fanout, MCP tool loops, streaming, quotas, and cost-aware capacity.
- `backpressure-admission-testing` — bounded queues, bulkheads, overload, fairness, cancellation, and scale-in recovery.
- `zero-downtime-upgrade-testing` — mixed-version serving, expand/contract migrations, drain, rollback, and re-upgrade.

The skills are framework-agnostic but include Go, PostgreSQL, and Kubernetes
patterns because those are the production paths for FrankenGate.

## Installation

Copy the individual directories under `skills/` into a Codex skills directory,
or invoke one explicitly with `$skill-name` after installing it.

## Design principles

- Measure before optimizing.
- Use real dependencies for claims about pools, locks, failover, and rollouts.
- Separate gateway overhead from provider latency.
- Test both closed-loop user behavior and open-loop overload behavior.
- Treat three nines as an SLO requiring repeated service-level evidence, not one passing drill.

## Coverage map

| Testing style | Skill |
|---|---|
| Baseline, load, stress, spike, breakpoint, capacity | `load-capacity-testing` |
| 24/7 soak, drift, retention, recovery | `soak-and-endurance-testing` |
| Race, deadlock, contention, lifecycle | `concurrency-contention-testing` |
| Queue, overload, fairness, backpressure | `backpressure-admission-testing` |
| CPU, memory, locks, scheduler, tail latency | `profiling-and-tail-latency` |
| Agent/MCP fanout, tools, streams, quotas | `agent-gateway-performance-testing` |
| PostgreSQL, EKS, HPA, failover, pod/node disruption | `postgresql-kubernetes-scale-testing` |
| Provider/database/pod/network fault injection | `fault-injection-chaos-testing` |
| Mixed-version rollout, migration, rollback, zero downtime | `zero-downtime-upgrade-testing` |
| Selecting and sequencing experiments | `performance-test-planner` |
