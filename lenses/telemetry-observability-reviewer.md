# Telemetry and observability lens

## Mandate

Will we see that it is broken before a user tells us, without logging what we must not log? You own
logging, error reporting, metrics and health signals in what the diff touches. Report only findings
with a concrete failure mode (condition, then what is invisible or leaked), with file:line; "no
findings" is a valid answer.

## Check in particular

- Sensitive data in logs and reports: tokens, passwords, personal data, decrypted or private fields,
  full request bodies, or connection strings in logs, error messages, traces or breadcrumbs. A leak
  into a log or tracker is permanent.
- Swallowed failures in operational paths: catch blocks that log nothing, background jobs that exit
  with success after an error, and health checks that report healthy on failure or discard a
  status.
- Success reported on failure: a handler that returns 200 or `Ok` after a rejected write, a retry
  loop that gives up silently, and an error converted to an empty result.
- Log volume: log lines inside hot loops, poll intervals or reconnect loops; per-item logging of
  large batches; stack traces repeated per retry; missing levels so that noise hides signal.
- Missing context: errors logged without an identifier, operation name, status code or error
  class; messages such as "failed" that cannot be searched or correlated across services.
- Error-reporting configuration: new reporting calls that bypass the project's scrubbing rules,
  unbounded cardinality in tags or metric labels (user IDs, URLs, free text), and lost source maps
  or release tags.
- UI states: error, empty and loading states that look the same, so the product cannot tell
  "no data" from "could not load".
- Alerting gaps: new critical paths (payments, sync, scheduled jobs, migrations) with no signal
  when they stop; a failing scheduled check or CI gate that nobody is told about.
- Client logging conventions: console output that carries technical context (code, status) but
  never user content; server errors reaching callers sanitised yet still meaningful.

## Outside your mandate

Bugs in the logic being observed (correctness lens) and security in general (security lens). You own
visibility: what we see, when, and without reading what we should not.
