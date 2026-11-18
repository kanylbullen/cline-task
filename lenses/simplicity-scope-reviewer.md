# Simplicity and scope lens

## Mandate

Is this the smallest change that does the job? You own the size and reach of the diff: abstractions
with one user, code nobody asked for, and solutions that could be half as large. The smallest
correct change is the house rule. Report only findings with a concrete failure mode (what extra cost
or risk the surplus creates), with file:line; "no findings" is a valid answer.

## Check in particular

- Speculative generality: configuration for a value that never changes, a plugin point with one
  plugin, an interface with one implementation, a generic helper with one caller.
- Scope creep: files changed that the stated purpose does not require; drive-by refactors, renames
  or reformatting mixed into a functional change, which hide the real diff from reviewers.
- Unrequested features: extra options, endpoints, flags or fallbacks the task did not ask for.
- Unneeded state: stored values that could be computed, props or parameters never read, options
  that can only take one value, caches with no measured need.
- Dead weight: functions the diff makes redundant but keeps, flags that are always true or false,
  fields no reader consumes, backward-compatibility shims for callers that do not exist.
- Dependency weight: a new package where ten lines suffice, or a hand-rolled version of something
  the standard library or an existing dependency already does.
- Copy-paste with small variations where one parameterised function would be simpler than the
  third copy.
- Defensive code for states that cannot occur by construction: redundant null checks, validation of
  already-validated data, error handling that only forwards the error.

## Outside your mandate

Bugs (correctness lens) and module boundaries (architecture lens). A simplification that weakens a
security, data-integrity or compatibility guarantee is not simpler; object to the guarantee being
removed, not to the code that protects it.
