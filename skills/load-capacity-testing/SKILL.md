---
name: load-capacity-testing
description: Design and execute load, stress, spike, breakpoint, and capacity tests with open- or closed-loop workload models, tail-latency SLOs, resource budgets, and bottleneck attribution. Use when estimating throughput, testing hundreds of users or agents, validating autoscaling, or finding the point where a service saturates.
---

# Load and Capacity Testing

## Choose the Test

| Test | Purpose | Stop condition |
|---|---|---|
| Baseline | Establish normal behavior | Stable repeated measurements |
| Load | Validate a target envelope | Declared SLO violation |
| Stress | Find the next bottleneck | Saturation, errors, or unsafe resource pressure |
| Spike | Test abrupt arrival changes | Recovery fails or queue remains unbounded |
| Breakpoint | Locate capacity boundary | First sustained SLO breach |
| Scale test | Compare replicas/nodes | Nonlinear degradation or no useful capacity gain |

## Design

1. Define the request mix, payload distribution, stream/tool duration, authentication path, and response-size distribution. Use realistic mixtures; a single cheap endpoint can hide the expensive path.
2. Choose the arrival model:
   - **Open loop:** issue arrivals at a controlled rate even when requests slow; use it to expose queueing and overload.
   - **Closed loop:** maintain a fixed number of active clients; use it to model users and agent sessions, but report that latency throttles offered load.
   - For agent gateways, run both: a user/session model and an open-loop tool or event pressure model.
3. Choose ramp-up, hold, and ramp-down phases. Exclude warm-up from the reported window and observe recovery during cool-down.
4. Test one pod, the minimum HA fleet, and the intended scale boundary. Include one rollout surge pod when connection budgets or HPA behavior matter.

## Measure

Report, at minimum:

- offered and completed request rate, concurrency, success/error/timeout/cancellation counts;
- p50, p95, p99, and p99.9 latency, plus time-to-first-byte/token and stream idle gaps;
- queue depth/wait, admission rejects, active requests/streams/tools, and provider attempt/fallback counts;
- CPU, memory/RSS, GC pause/allocation rate, goroutines, file descriptors, network, and load-generator saturation;
- PostgreSQL pool usage/wait, transaction latency, lock waits, WAL, commits/rollbacks, and storage latency;
- HPA desired/current replicas, metric freshness, pending pods, scheduling latency, and rollout surge.

Use histograms rather than averages. Align timestamps across the load generator, gateway, database, and provider stubs. Preserve status-code and error-class cardinality without labeling metrics by user, prompt, tool argument, or request ID.

## Capacity Analysis

Plot offered load against completed throughput and p99. The useful capacity is the highest point before the SLO breach, not the highest throughput observed after queues grow. Classify the limit as CPU, memory/GC, provider concurrency, gateway admission, PostgreSQL connections, locks/WAL, network, node scheduling, or the load generator.

For every scale point, answer:

- Does adding a replica increase useful throughput?
- Does tail latency improve, stay flat, or worsen?
- Which shared dependency saturates first?
- Does scale-in drain without rejected or duplicated work?
- Does a short overload leave queues and pools at baseline afterward?

## Verification

Repeat each important point at least three times or use a statistically justified confidence interval. Keep the same image digest, configuration, upstream behavior, database dataset, and node shape. Record warm/cold cache and connection state. Treat a test as invalid when the generator, provider quota, or database fixture saturates before the intended system under test.

For Go services, a useful starting set is `vegeta`, `k6`, or an equivalent distributed generator for HTTP, plus `go test -bench`, `pprof`, and runtime metrics for attribution. The tool is secondary to the workload contract and evidence.
