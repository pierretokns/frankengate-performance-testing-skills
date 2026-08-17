---
name: backpressure-admission-testing
description: Find overload, queueing, bulkhead, admission, cancellation, fairness, and capacity-recovery failures in concurrent services. Use when queues, worker pools, channels, rate limits, semaphores, provider pools, database pools, agent fanout, streaming, or autoscaling can amplify work or retain resources.
---

# Backpressure and Admission Testing

## Define the Contract

Map every boundary where work can wait or be rejected: ingress, tenant/client
bulkhead, agent slot, tool slot, provider queue, retry loop, database pool,
notification worker, and response writer. For each boundary specify capacity,
queue limit, timeout, cancellation policy, fairness rule, and whether rejection
is safe to retry.

State the invariant before loading the system:

```text
admitted = completed + failed + canceled + explicitly_rejected
```

Adjust the accounting for retries and fanout, but never hide them. Every
acquired slot, connection, timer, goroutine, and lease must have exactly one
release path.

## Experiment Families

1. **Saturation:** fill one boundary while sending a small protected workload
   through every unrelated boundary. Measure wait, rejection, and fairness.
2. **Overload:** use open-loop arrivals above capacity. Verify queues are bounded,
   overload is visible, and recovery drains without a retry storm.
3. **Cancellation:** cancel before admission, while queued, after partial
   fanout, during a stream, during retry, and during shutdown. Verify prompt
   return and no late side effects.
4. **Amplification:** combine retries, fallbacks, tool loops, stream reconnects,
   and notification replay. Compare logical requests with physical upstream
   attempts.
5. **Fairness:** mix cheap/expensive work and tenants with different rates.
   Prove a large batch cannot starve small work or a protected control-plane
   request.
6. **Scale-in:** reduce workers/pods while work is queued and while streams and
   tools are active. Verify drain, handoff, rejection, and no duplication.

Use barriers and deterministic fakes for unit tests; use real PostgreSQL and
Kubernetes when claims involve connections, locks, notifications, readiness,
or pod scheduling.

## Observe the Queueing System

Capture offered and completed rate, queue depth and age, admission wait,
active/available slots, rejection reasons, cancellation age, retry/fallback
counts, and post-cooldown residual work. Correlate with CPU, RSS/heap,
goroutines, file descriptors, sockets, database pool wait, locks, WAL,
provider quota, HPA metrics, pending pods, and load-generator saturation.

Measure distributions, not averages. The useful capacity is the highest offered
load whose tail latency and error budget remain inside the contract and whose
queues return to baseline after cool-down.

## Failure Criteria

Fail on send-on-closed-channel, double release, leaked slot/connection/goroutine,
unbounded queue or retry growth, starvation beyond the declared fairness bound,
late work after cancellation, unsafe admission after shutdown, or a protected
workload missing its SLO because another class saturated.

Do not “fix” a failure by increasing every queue. Larger buffers move the
failure into memory, latency, or shutdown. Prefer explicit bounded admission,
load shedding, per-tenant fairness, and a documented retry policy.

Preserve seeds, barriers, arrival schedule, profiles, queue samples, and final
resource counts. Convert every real failure into a focused regression and keep
the overload test as a bounded capacity guard.
