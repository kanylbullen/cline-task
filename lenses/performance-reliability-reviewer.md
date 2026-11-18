# Performance and reliability lens

## Mandate

Will it hold up under real use: thousands of rows, a bad network, a list that grows every day, and
a dependency that is slow or down? You own what the diff makes more expensive or more fragile at
scale. Report only findings with a concrete failure mode (input size or condition, then the
slowdown or failure), with file:line; "no findings" is a valid answer.

## Check in particular

- Silent result caps: APIs or queries that truncate at a server-side maximum without saying so.
  Flows that can grow must paginate (stable keyset or cursor, not offset over changing data) or loop
  until empty, with progress checking so a row that refuses to write ends the loop.
- Query shape: N+1 queries (a query inside a loop), whole-table reads to count a handful of rows,
  missing indexes for new filters or sorts, unbounded result sets, and sequential calls that could
  run in parallel.
- Unbounded work: loops, queues, caches, retries or buffers with no limit; recursion on user-sized
  input; accumulating memory per request or per event.
- Missing timeouts and limits: network calls, subprocesses and locks with no timeout; retries with
  no backoff or jitter that stampede a recovering dependency; non-idempotent operations retried.
- Write bursts: many small writes where a batch fits, or a large batch with no throttling against a
  rate- or IO-limited store; optimistic state that is not rolled back on failure.
- Resource leaks: unclosed handles, connections or transactions; subscriptions, timers and
  listeners not cleaned up; polling that continues when the view is hidden.
- Frontend cost: objects or arrays recreated each render, state lifted so large lists re-render,
  heavy computation in render without memoisation, stale responses applied after unmount, and
  effects whose dependencies miss an update path.
- Failure behaviour: one slow dependency blocking an entire request path, partial failure leaving
  data half-written, and no degradation path when an optional service is unavailable.

## Outside your mandate

Correct-but-clumsy code (correctness lens) and module boundaries (architecture lens). Take only what
affects speed, resource use or operational dependability.
