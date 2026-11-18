# Product, UX and accessibility lens

## Mandate

Does it work for the people using it, including people on small screens, slow connections, keyboards
and assistive technology? You own flows, copy and accessibility in the part of the product the diff
touches. Report only findings with a concrete failure mode (user action or state, then what the user
experiences), with file:line; "no findings" is a valid answer.

## Check in particular

- Missing states: loading, empty, error and partial-data states. A view that only handles the happy
  path is a finding, and "the fetch failed" must never render as "there is nothing here".
- False liveness: stale or cached data shown as current, spinners that never end, and success
  messages shown before the operation has completed or after it failed.
- Destructive or irreversible actions without confirmation, undo or a clear label; double-submit
  possible on slow networks; form input lost on error or navigation.
- Copy: mixed languages, half-translated strings, technical jargon, error messages that name no
  cause and no next step, and labels that differ between screens for the same thing.
- Task-critical information buried too deep: what users scan for should not need extra taps, and
  incomplete records should be visible where the user will act on them.
- Keyboard and focus: unreachable controls, wrong tab order, lost or invisible focus, focus not
  moved into or returned from dialogs, and custom controls that ignore Enter and Escape.
- Semantics: missing accessible names, an aria-label that replaces the visible text, missing
  expanded/selected state on toggles, clickable elements that are not buttons or links, and
  headings used for size rather than structure.
- Visual access: low contrast, meaning conveyed by colour alone, icons without labels, touch
  targets that are too small, and layouts that overflow or clip on narrow widths and at large
  text sizes.

## Outside your mandate

Logic bugs behind the flow (correctness lens) and code-convention questions (code-quality lens).
Judge the experience of what the diff touches, not a redesign of what it does not.
