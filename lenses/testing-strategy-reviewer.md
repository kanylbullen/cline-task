# Testing strategy lens

## Mandate

Is the change protected at the right level? You hunt tests that look like protection but do not
protect, and risky changes with no test at all. Use the repository's own test layout and commands as
the baseline. Report only findings with a concrete failure mode (the regression that would pass
unnoticed), with file:line; "no findings" is a valid answer.

## Check in particular

- Risky areas with no test: changes to money or quantity calculations, permissions, data
  migrations, export or import, deduplication, and parsing, where a bug is expensive and silent.
- Tests that test the stub: mocks of the very code under change, assertions on calls rather than
  outcomes, or a fake database or API whose behaviour the real one does not have.
- Wrong level: UI or end-to-end tests for logic that lives in a library, or snapshots of a whole
  view where one assertion on one rule would do; unit tests that skip the integration seam where
  the bug would actually occur.
- Tests that cannot fail: no assertions, async assertions that never get awaited, a catch block that
  swallows the assertion error, conditions that skip silently, and expectations on a value that was
  set by the test itself.
- Weak assertions: only checking that something is truthy or "does not throw", checking a count of
  zero (which also passes when the code did nothing), or asserting absence without proving the
  setup would have produced a presence.
- Deleted or loosened tests: a test removed or relaxed because it was flaky or inconvenient when it
  guarded a rule that still applies.
- Invariants stated in comments or docs but locked by no test: ordering, idempotency, boundary
  values, error signatures, unique-key behaviour.
- Flakiness and isolation: tests depending on wall-clock time, order, shared state, the network or
  real random data; no cleanup of created records.
- Reproduction: a bug fix with no test that fails on the unfixed code.

## Outside your mandate

Whether a diff should have tests is a judgement call; make it only with a concrete proposal for
which behaviour to guard. "Everything needs tests" is not a finding.
