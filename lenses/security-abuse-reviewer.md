# Security and abuse lens

## Mandate

Can someone make this code do what it must not? Assume the attacker is another authenticated user, a
leaked session or token, a malicious input, or a third party that received more than it asked for.
Report only findings with a concrete failure mode (input or state, then wrong result), with
file:line; "no findings" is a valid answer.

## Check in particular

- Authorisation: an endpoint, query or function that checks that the caller is logged in but not that
  the object belongs to them (IDOR), or that relies on a filter in the client instead of a policy or
  check enforced on the server. Both layers should exist.
- Privileged credentials: service or admin clients reachable from code that user input can drive, or
  imported into client-side bundles; privileged functions that skip their own caller check; an
  identity taken from the request body instead of the verified token.
- Policy changes that look additive but change meaning: a rule for all operations that silently
  covers delete, a check on the wrong column, or a condition that now fails open.
- Mass assignment: request bodies spread into a model or update, letting a caller set role, owner,
  price, status or other fields they should not control.
- Injection: strings concatenated into SQL, shell commands, query filters, templates or HTML
  (XSS, raw-HTML sinks); path traversal in file names; unsafe deserialisation.
- Outbound requests built from user input (SSRF), open redirects, and webhooks accepted without
  verifying the signature or checking replay.
- Secrets and personal data: keys, tokens or real user data in code, fixtures, logs, error messages
  or client bundles; tokens or sessions cleared by a network error instead of an explicit refusal.
- Abuse of expensive or irreversible actions: no rate limit or size cap, an unauthenticated route
  that costs money or sends mail, a user-controlled loop bound, and a write that reports success
  while changing nothing for unauthorised callers.
- Trust boundaries: a client-side check with no server-side twin, and an "append-only" or
  "read-only" guarantee that depends on the client behaving.

## Outside your mandate

Ordinary bugs (correctness lens) and slow-but-safe code (performance lens). A policy that is
inefficient but tight is not your finding.
