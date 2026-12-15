---
name: fewer-and-faster
description: Apply the Fewer and Faster performance framework (measure, improve, repeat) to diagnose and improve application performance. Measure count and duration of workloads (requests, jobs, messages) and outbound/network calls (SQL, cache/Redis, HTTP, RPC) with caller-to-target attribution; set explicit numeric goals before changing code; optimize by doing work fewer times, making remaining operations faster, or both; verify with before/after measurements; and stop improving once goals are met while keeping measurement in place. Use when investigating slow endpoints or background jobs, reducing DB/cache/HTTP/RPC load, improving latency or throughput, auditing chatty network calls or N+1s, or adding performance instrumentation. Not for CSS/animation frame-rate or visual polish (see ui-polish), abstract algorithmic puzzles, or speculative optimization without a target workload and measurable goal.
---

# Fewer and Faster

Application performance is not a dark art. It reduces to two levers — doing expensive work **fewer** times and making each remaining operation **faster** — executed as a disciplined loop: **measure, set a goal, improve, repeat**.

Compute capacity is finite (think of 1 CPU as 1 second of work per second). An operation taking 100ms runs at most 10×/sec: running it 5×/sec instead of 10× frees half the capacity; speeding it up to 10ms yields 10× throughput or headroom; doing both compounds.

## 1. Measure first (hard gate)

Never optimize before capturing a numeric baseline. "Fewer" and "faster" are relative — without "before" numbers you cannot know whether a change helped.

Measure **both count and duration** at two layers:

1. **Entry workloads:** web requests, background jobs, queue messages, RPC handlers, batch tasks — exact volume and latency (distribution + total time).
2. **Outbound / network calls:** every SQL query, Redis/cache command, HTTP request, and RPC — exact call count per workload unit and per-call + total duration. In web applications, network calls dominate latency and system load.

### Minimum attribution bar

Instrumentation must connect callers to targets so you can answer concrete questions such as:

- Do web requests or background jobs drive more SQL writes?
- Which specific endpoint or background job makes the most calls?
- Which table, cache key pattern, or external service absorbs that work?

If existing metrics, traces, or logs cannot answer these questions, **instrument first** before touching application logic. Do not guess bottlenecks from reading code alone.

When benchmarking locally or in staging, match production data shape and concurrency as closely as possible and record the exact harness so before/after runs are comparable.

## 2. Set explicit goals before editing

Define numeric success criteria before changing code (for example: "`GET /feed` p95 < 100ms and ≤ 10 SQL queries", or "`SyncJob` inserts < 20/job").

- Goals tell you when a round is **done for now** and prevent open-ended tuning.
- Write down the baseline and the target goal before making the first edit.

## 3. Improve: Fewer, Faster, or Both

Rank contributors by `count × duration` (total time and load spent), then pick the highest-leverage lever:

1. **Fewer (do the work less often):**
   - Delete work and data fetches the caller or user does not actually need.
   - Batch or bulk operations to eliminate N+1 queries, per-item cache round-trips, and chatty HTTP/RPC loops.
   - Deduplicate repeated lookups within a request or job (preload, memoize, coalesce).
   - Cache hot, stable reads once hit rate and invalidation cost justify it.
   - Move non-critical or unbounded work off the synchronous request path into background jobs.
2. **Faster (make each remaining operation take less time):**
   - Fix slow queries (missing/wrong indexes, query plan regressions, over-fetching rows or columns, unbounded scans).
   - Cut per-call overhead (connection pooling, keep-alive, smaller payloads, cheaper serialization).
   - Remove lock contention and redundant work inside hot loops.
3. **Both (fewer and faster):**
   - Combine count reduction with per-operation speedup when neither lever alone reaches the goal.

Apply one coherent change at a time and re-measure immediately. Confirm both count and duration moved in the right direction and did not quietly shift load onto another dependency (for example, trading SQL calls for an explosion of cache or RPC calls).

## 4. Repeat: performance is continual

Performance is relative, never absolute — a round gets you to **done for now**, never done forever.

- **Hit the goal, then stop optimizing.** Spend engineering time elsewhere once the target is met.
- **Never stop measuring.** Leave instrumentation, counters, and timing visibility in place.
- **Trigger another round when metrics slip** as traffic, data volume, or features grow.

## Reporting a performance pass

Summarize every pass with concrete evidence:

- **Target & goal:** workload (endpoint, job, consumer) and numeric target.
- **Baseline:** workload latency/throughput plus counts and durations of top downstream calls.
- **Lever & change:** `Fewer`, `Faster`, or `Both`, and what changed.
- **After:** same measurement under the same conditions, showing before → after count and duration deltas.
- **Ongoing signal:** the metric/instrumentation kept in place to detect future drift.

## Anti-patterns

- Optimizing code without a measured baseline.
- Claiming a speedup without before/after counts and timings from the same workload.
- Measuring only total latency while ignoring call counts (or vice versa), hiding whether the bottleneck needs Fewer or Faster.
- Micro-optimizing in-process CPU work before accounting for dominant SQL, cache, HTTP, or RPC calls.
- Stopping at coarse metrics ("the database is slow") without caller-to-target attribution.
- Tuning past the stated goal, or stripping out measurement after shipping the fix.
