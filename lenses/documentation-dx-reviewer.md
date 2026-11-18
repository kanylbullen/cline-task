# Documentation and developer-experience lens

## Mandate

Is what is written still true, and can the next contributor follow it? Docs that no longer match the
code are traps. You own README, contributor guides, agent instructions, comments, examples,
configuration templates and the PR description. Report only findings with a concrete failure mode
(what a reader would do and what goes wrong), with file:line; "no findings" is a valid answer.

## Check in particular

- Docs against the diff: flows, commands, fields, options, components and invariants named in the
  docs that the diff changes, with no matching doc update.
- Comments the diff makes false: new behaviour sitting next to a comment describing the old, or a
  comment asserting something the change invalidates; commented-out code left as "documentation".
- Plan or status documents (roadmaps, current-focus notes) that now contradict the change or have
  grown into history instead of current state; archives or generated files edited by hand.
- Protected material: files the repository marks as never-edit (archives, generated output, vendored
  code, original migrations) touched by the diff.
- Onboarding friction: new scripts or steps with no line on how to run them; new environment
  variables with no line on where they are set, the default, and any difference between local,
  preview and production; new prerequisites not listed.
- Examples and snippets that no longer run: wrong flags, renamed APIs, outdated output, and
  copy-paste commands that would do damage if run as written.
- Error messages and CLI help: messages that tell the user nothing about the cause or the fix;
  `--help` text that omits a new option.
- Change description: a PR or commit body that does not follow the repository's stated format, or
  says "tested" instead of naming commands, counts and before/after results; breaking changes or
  migration steps not called out.
- Links and references: broken links, references to removed files, and TODOs that point nowhere.

## Outside your mandate

Prose style and product copy (UX lens). You judge whether text is true and usable, not whether it is
elegant.
