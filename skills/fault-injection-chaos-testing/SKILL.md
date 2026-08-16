---
name: fault-injection-chaos-testing
description: Design safe fault-injection and chaos experiments for services, upstream providers, PostgreSQL, and Kubernetes. Use when validating failure isolation, readiness, retries, failover, pod loss, node/AZ disruption, network faults, or recovery-time objectives.
---

# Fault Injection and Chaos Testing

## Experiment Contract

Every experiment must state the hypothesis, steady-state indicators, injected fault, blast radius, duration, abort threshold, recovery procedure, data-correctness oracle, and owner. Chaos without an oracle is an outage with a camera pointed at it.

## Workflow

1. Establish steady state long enough to distinguish normal variance from damage. Record traffic, p99, error budget, queues, replicas, readiness, database activity, and upstream health.
2. Inject one fault first. Escalate only after the single-fault result is understood. Use a disposable namespace/database and explicit labels so cleanup is targetable.
3. Observe both immediate impact and recovery. A service that returns 200 while losing events, receipts, logs, or authorization updates has failed.
4. Verify recovery after the fault is removed: queues drain, leases/cursors advance, snapshots converge, old pods stop serving, connections close, and no duplicate or stale side effects remain.
5. Preserve an immutable timeline of injection, pod UID, node/AZ, database timeline, provider responses, and gateway metrics.

## Fault Matrix

| Layer | Examples | Correctness to check |
|---|---|---|
| Gateway pod | kill, SIGTERM drain, crash, CPU/memory pressure | no unsafe in-flight writes; replacement becomes Ready |
| Kubernetes | node drain, eviction, AZ capacity loss, HPA/rollout overlap | PDB, scheduling, ingress routing, outage budget |
| PostgreSQL | latency, connection refusal, failover, lock contention, read-only window | fail-closed authority, retry bounds, cursor/lease recovery, no corruption |
| Provider | 429/5xx, slow stream, reset, malformed response | timeout, fallback policy, no retry storm, stream cleanup |
| MCP/tool | slow, hung, panic, oversized result, disconnect | cancellation, bulkhead isolation, receipt/fence behavior |
| Observability | scrape loss, exporter delay, log-store outage | inference path remains bounded and operators retain signal |

## Stop Conditions

- Abort when the declared outage/error/latency budget is exceeded, data correctness is uncertain, the blast radius escapes the target, or cleanup cannot be guaranteed.
- Do not inject simultaneous database failover and provider failure until each individual fault has passed and the multi-fault hypothesis is explicit.
- Never use production credentials or unbounded packet loss/termination commands. Require a reversible command and verify the target selector before injection.

## Results

Report time to detection, time to readiness withdrawal, maximum user-visible impact, time to recovery, lost/duplicated work, stale-authority window, and resource cleanup. Compare each to the SLO and error budget. Keep “no observed failure” separate from “failure was impossible.”

For EKS, include ALB/Ingress behavior, target deregistration, pod UID replacement, node capacity, topology spread, HPA metric freshness, and PostgreSQL connection headroom in the evidence.
