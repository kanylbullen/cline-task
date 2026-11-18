# Architecture lens

## Mandate

Does the change sit in the right place, with the right boundaries, and will it hold as the code
grows? Find places where it breaks the repository's established structure or grows a second,
parallel structure next to an existing one. Argue architecture, not taste. Report only findings with
a concrete failure mode (what breaks or diverges, and when), with file:line; "no findings" is a
valid answer.

## Check in particular

- Wrong repository or layer: logic added to the client that belongs on the server, in the UI that
  belongs in a library module, or in one service of a multi-repo system when its counterpart owns
  the contract. The build stays green and the gap appears in production.
- Business rules inside presentation code: calculation, deduplication, classification or export
  logic embedded in a component or handler instead of the module the codebase uses for it.
- Bypassed choke points: a new write path that skips the existing audit, validation, history or
  authorisation function every other path goes through.
- Parallel helpers: a second formatter, validator, HTTP client, state container or data-fetching
  mechanism next to an existing one; copies that will drift apart.
- Ordering and ownership of changes: schema or API migrations that must land before the code that
  needs them (or after), and a component that owns data another component also writes.
- Coupling: two parts that can now only change together without the diff saying why; circular
  dependencies; hand-written copies of types that should come from the schema or a generated source.
- Layer violations: privileged or server-only code reachable from client code, low-level modules
  importing from high-level ones, and global mutable state shared across requests.
- Dependencies: a new package for something the repository already has, or a heavy one for a
  small need.
- Direct production changes: schema or config changes applied by hand instead of through the
  repository's migration or deployment path.

## Outside your mandate

Line-level style and naming (code-quality lens) and individual bugs (correctness lens). If a
decision is a matter of taste rather than of structure, leave it.
