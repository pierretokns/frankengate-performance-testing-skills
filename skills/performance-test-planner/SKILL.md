---
name: performance-test-planner
description: Plan an evidence-driven performance, reliability, or scale-testing program and choose between load, capacity, soak, concurrency, profiling, fault-injection, and Kubernetes/PostgreSQL drills. Use when a team asks what to test at scale, whether it is over-optimizing, how to prove an SLO, or how to find bottlenecks before production.
---

# Performance Test Planner

## Objective

Turn a vague concern such as “will this handle 400 users and hundreds of agents?” into a small sequence of falsifiable experiments. Produce a test matrix, measurement contract, safety limits, and an evidence-backed decision. Do not recommend a tool or an optimization before defining the workload and success criteria.

## Workflow

1. **Inventory the system boundary.** Record request types, synchronous and asynchronous work, upstream providers, persistence stores, queues, admission limits, and deployment topology. Mark which paths are correctness-critical and which are optional.

2. **Write the measurement contract.** Specify the workload, SLOs, resources, scale points, artifact location, git revision, image digest, environment fingerprint, and pass/fail thresholds. Include users, agents, requests/sec, payload sizes, stream duration, tool latency, arrival model, p50/p95/p99/p99.9, time-to-first-token, completion, and recovery limits.

3. **Select the smallest useful test set.**

   | Question | First test |
   |---|---|
   | What is throughput/capacity? | load, stress, and breakpoint |
   | Does it degrade over 24/7 operation? | soak/endurance |
   | Do cancellation and shared state stay correct? | concurrency/contention |
   | Where is CPU, memory, I/O, or tail time spent? | profiling |
   | What happens when dependencies fail? | fault injection |
   | Can pods, migrations, and the database survive rollout? | PostgreSQL/Kubernetes drill |

4. **Preserve causality.** Establish a baseline, test one variable, capture the same metrics, then add one failure or scale dimension. Do not mix an optimization, a new image, and a new workload in one comparison.

5. **Interpret scaling laws, not just pass/fail.** Compare throughput, tail latency, error rate, resource slope, and queue growth between scale points. A test passes only if it remains within the declared envelope and has sufficient samples.

6. **Record a decision.** State the observed bottleneck, the scale at which it matters, confidence limits, and the next experiment. If the result is local-only, label it local-only; never turn a small fixture into a production capacity promise.

## Guardrails

- Prefer real PostgreSQL and real Kubernetes behavior for control-plane, connection, migration, and lifecycle claims. Mocks are acceptable for pure unit invariants, not for pool, lock, failover, or rollout claims.
- Keep production traffic and credentials out of experiments. Use a disposable namespace/database, explicit blast-radius limits, and an abort command.
- Treat three nines as a measured 30-day service objective, not as the outcome of one load test. A drill can demonstrate an outage budget; it cannot prove the full SLO alone.
- Distinguish gateway overhead from provider latency. Test the gateway with a deterministic local upstream and separately test realistic provider/tool latency.
- Keep load generation distributed enough that the generator is not the bottleneck; measure generator CPU, network, and dropped samples.

## Required Output

Return:

```text
scenario:
workload_model:
scale_points:
test_types:
SLOs_and_abort_limits:
metrics_and_dimensions:
environment_fingerprint:
artifacts:
observed_result:
bottleneck_and_scale:
decision:
next_experiment:
```

Use the specialist skills in this suite for the selected experiments; keep their artifacts linked to the same run ID and git/image identity.
