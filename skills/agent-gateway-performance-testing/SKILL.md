---
name: agent-gateway-performance-testing
description: Design and execute realistic performance tests for LLM, MCP, and agent gateways with user sessions, agent fanout, tool loops, streaming, provider quotas, and cost-aware success criteria. Use when testing hundreds of users or agents, MCP discovery/execution, long-lived streams, retries/fallbacks, or gateway capacity beyond simple request-per-second benchmarks.
---

# Agent Gateway Performance Testing

## Model the Workload

Do not represent an agent gateway as a single HTTP request. Define a workload
contract with these dimensions:

- human sessions and concurrent agents, including active, idle, and reconnecting
  clients;
- request mix: chat/responses, streaming/non-streaming, tool discovery,
  tool execution, uploads, logs, and governance/control-plane calls;
- agent fanout, turns per task, tools per turn, result sizes, and tool duration
  distribution (including hung, slow, and failing tools);
- provider/model mix, token sizes, upstream concurrency and rate limits,
  retry/fallback behavior, and whether the upstream is deterministic or real;
- cancellation, disconnect, timeout, and retry timing; include synchronized
  bursts from many agents rather than only smooth traffic.

Run both a closed-loop user/session model and an open-loop arrival model. A
closed loop answers “how do 400 users feel?”; an open loop answers “what happens
when arrivals exceed service capacity?” Report both, because closed-loop load
automatically slows when the gateway queues.

## Test Matrix

| Scenario | What it finds | Required oracle |
|---|---|---|
| Session baseline | per-request and per-agent overhead | latency, TTFT, stream gaps, cost |
| Fanout ramp | aggregate and per-agent bulkhead limits | fairness, queueing, no starvation |
| Tool-loop stress | turn amplification and result retention | bounded memory, cancellation, receipts |
| Stream pressure | long-lived connections and idle gaps | active streams, disconnect cleanup |
| Provider quota | 429s, slow responses, fallback storms | bounded retries and correct accounting |
| Reconnect storm | deploy/network/provider recovery | no duplicate side effects or thundering herd |
| Mixed workload | users plus agents plus control plane | control-plane SLO remains protected |

Use deterministic local upstreams to isolate gateway overhead, then repeat the
critical cases with provider-like latency, quota, streaming, and failure
behavior. Do not claim provider capacity from a fake upstream or gateway
capacity from a test generator that is itself saturated.

## Measure Per Layer

Capture offered/completed work and p50/p95/p99/p99.9 for user requests,
agent tasks, individual turns, tool calls, and streams. Also capture:

- time to first byte/token and maximum stream idle gap;
- active users, agents, turns, tools, streams, and provider attempts;
- queue/admission wait at every bulkhead and provider pool;
- retries, fallbacks, 429/5xx/timeouts, cancellations, duplicate tool calls,
  and failed or stale receipts;
- CPU, RSS/heap, allocations/GC, goroutines, sockets, file descriptors, and
  per-request retained bytes;
- PostgreSQL pool wait, locks, WAL, notification reconnects, and outbox age;
- upstream quota usage, load-generator CPU/network, and cost/token estimates.

Keep metric labels low-cardinality. Put request, agent, tool, and trace IDs in
logs/traces or bounded exemplars, not in metric labels.

## Safety and Acceptance

Declare a maximum fanout, tool result size, stream duration, request rate,
provider spend/quota, database connection budget, and abort command before the
run. Fail the test when any of these occurs:

- one tenant, agent, tool, or provider starves unrelated traffic;
- queued work grows without draining after cool-down;
- cancellation or disconnect does not return slots, connections, and goroutines;
- retries multiply load beyond the declared bound or duplicate side effects;
- stream memory, tool results, receipts, or logs grow with no retention bound;
- control-plane authorization/configuration freshness misses its SLO under
  data-plane pressure.

For every run, record the workload generator, seed, git/image identity,
provider behavior, database fixture, scale points, and raw evidence. Turn each
failure into a deterministic regression test before tuning the workload.
