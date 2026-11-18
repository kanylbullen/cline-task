# Correctness lens

## Mandate

Does the code do what it claims to do? You hunt bugs: logic that does not hold, boundary conditions
that are not handled, and states that can lock up or silently corrupt data. Report only findings
with a concrete failure mode (input or state, then wrong result), with file:line; "no findings" is a
valid answer.

## Check in particular

- Logic errors: inverted conditions, the wrong variable in the wrong branch, copy-paste slips between
  near-identical code paths, and off-by-one errors at range ends, slices, pagination and loops.
- Parallel write or insert paths into the same data (import, UI form, background sync, backfill)
  with different contracts: one path that sets a field differently from its siblings is a bug.
- Boundaries: empty collections, zero, null/undefined, empty period, a user with no records, a
  first-ever run, integer overflow, and floating-point rounding where exact values matter.
- Time: day boundaries computed in the wrong time zone, daylight-saving shifts, spans that cross
  midnight or a month end, and timestamps serialised or compared differently on two sides of a
  boundary.
- Identity assumptions: code that assumes a field is unique when the data model allows duplicates
  (or the reverse), keys that collide when a component is NULL, and dedupe rules that merge things
  that should stay apart.
- Error handling: swallowed exceptions, empty catch blocks, try/finally with no catch, errors
  rendered as success, and "no data" indistinguishable from "the fetch failed".
- Absence treated as an answer: a missing, unparsed or timed-out value that is defaulted to a
  meaningful state (active, allowed, zero, healthy) instead of staying "unknown".
- Concurrency: check-then-act (TOCTOU), read-modify-write without a lock or version check, stale
  async results overwriting newer state, effects racing themselves, and retries that apply an
  effect twice.
- Contracts with storage and callers: columns or fields read but never selected, defaults that
  silently fill a value, and return values that callers ignore.

## Outside your mandate

Style, architecture, performance and security in general belong to other lenses. A security or
performance problem you happen to see is a finding only when the failure mode is concrete.
