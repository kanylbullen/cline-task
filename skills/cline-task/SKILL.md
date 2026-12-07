---
name: cline-task
description: Offload a bounded coding task, or a multi-lens code review, to the Cline CLI on an OpenRouter model, headless in its own git worktree, behind a guard hook, and read the result from git. Use when the work has an answer you can check and would otherwise spend this session's tokens — searching a codebase, asking one question of many files, running a test suite and reporting, a small mechanical change with a test command — or for a fleet review of a pull request. Costs real money per run. Not for secrets, production data, security-critical decisions or design choices.
---

# Offloading work to Cline with cline-task

`cline-task` runs one task through the Cline CLI (`cline -y`) in a fresh git worktree, on a model
from OpenRouter, and prints git's receipt beside the agent's answer. A PreToolUse hook (the guard)
refuses edits in a read task, edits outside the working directory, file reads and command arguments
outside it, and every shell command not on the allow list.

Run it as `${CLAUDE_PLUGIN_ROOT}/bin/cline-task`. `${CLAUDE_PLUGIN_ROOT}/bin/cline-task -h` lists
every option.

**Every run is paid for** on the user's OpenRouter key: a Haiku read is a fraction of a cent, a
Sonnet task some cents, an Opus task tens of cents, and a default five-lens review a few dollars.

## When to offload

Work with an answer you can check, where the checking is cheaper than the doing:

- searching a codebase, or asking the same question of N files
- reading and summarising logs or a long file
- running a test suite and reporting what failed
- a bounded mechanical change with a command that proves it

## When not to

- **Anything that must not leave the machine.** The code the agent reads is sent to OpenRouter and
  the model's provider. No secrets, `.env` files, credentials, customer or production data.
- Changes to access control, permissions, payments or migrations, and design decisions.
- Anything whose result you need to weigh with this conversation's context.
- A write task with a test command on a repository whose content you do not trust: the commands you
  allow run the repository's own code, outside any sandbox.

## Writing the task

The prompt is the whole handover; the agent starts cold. Include the goal and what is out of scope,
the files you already found, the trap, how to test (verbatim, and pass the same command with `-a`),
and what done looks like in terms you can check from git.

## Running it

```sh
# Read task: detached worktree at the remote's branch, removed afterwards
${CLAUDE_PLUGIN_ROOT}/bin/cline-task -r /abs/path/to/repo -b origin/main -m haiku -n short-name -p "<task>"

# Write task: branch cline/<name> in ~/worktrees/cline-<name>, kept for review
${CLAUDE_PLUGIN_ROOT}/bin/cline-task -r /abs/path/to/repo -b origin/main -w -a "npm test" -n short-name -p "<task>"
```

- `-b` is required with `-r`; use the remote ref.
- `-m`: `haiku` for searches and reads, `sonnet` (the default) for changes, `opus` only when the
  user asks. Add `-low`/`-high` for the reasoning effort.
- `-a PREFIX` allows commands starting with PREFIX. No shell operators: one plain command at a time,
  and `env -C DIR CMD` for another directory. Always allowed: `pwd`, `ls`, `wc`, `grep`,
  `git status`.
- A long prompt goes in a file with `-f FILE`. Past about 120 KB it is refused.
- Run anything longer than a quick read in the background and wait for it rather than polling.
- `${CLAUDE_PLUGIN_ROOT}/bin/cline-task -q` shows today's spend on the key and its limit;
  `-u 7` the week's cost per model.
- **Respect the budget.** If cline-task refuses a run because `CLINE_TASK_BUDGET` is spent (exit 2),
  do not pass `-B` on your own: pick a cheaper model, do it yourself, or ask the user.
- A repository that ships cline hooks or plugins (`.clinerules/hooks`, `.cline/hooks`,
  `.cline/plugins`), or a symlink pointing out of the tree, is refused: cline would run that code
  beside the guard, or a permitted command could read through the link.
- Commands run with a small environment (PATH, HOME, locale, temp and XDG directories, proxies).
  If a test command needs a variable, pass it with `-v NAME`; never pass a secret that way.

## Reading the result

**Exit code 0 is the only finished outcome.**

| Code | Meaning | What to do |
|---|---|---|
| 0 | done | check the receipt |
| 2 | bad invocation, setup failure or budget spent | fix the flags or the repo; the agent never ran |
| 3 | cline error, no result, or the guard stopped the run | read `stderr` and `denied.tsv` in the log directory |
| 4 | denied, or `MISSING COMMAND` | the answer may be incomplete; rerun with the right `-a` |
| 5 | empty answer | rerun or rephrase |
| 6 | read task changed files | inspect the kept worktree |
| 8 | agent changed the git metadata | do not run git in that directory; tell the user, who inspects it by hand. The `clean up:` line deletes it without git |
| 124 | time limit | raise `-t` or split the task |

**The receipt is git, not the agent's answer.** For a write task, read the diff in the worktree
before reporting anything as done. The agent does not commit unless an `-a` prefix covers
`git commit`; committing, pushing and opening a PR are yours to do after review, and only if the
user wants them. Clean up with the command on the receipt's `clean up:` line.

## Reviewing code

For a review, use `cline-review`: it runs a fleet of independent lenses in parallel, each a read
task on its own model, and an aggregation that checks every finding against the code.

```sh
# A pull request: the diff from the base, read in the context of the branch
${CLAUDE_PLUGIN_ROOT}/bin/cline-review -r /abs/path/to/repo -b origin/the-branch -d origin/main -n review-pr-123
```

- The core five lenses run by default: correctness, security-abuse, architecture,
  code-quality-conventions, simplicity-scope. `-l` picks others, `-l all` runs all eleven.
- Default models: Opus (high effort) on correctness and security-abuse, Haiku on the two checklist
  lenses, Sonnet on the rest, Opus on the aggregation. A review is a few dollars; `-m sonnet` or
  `-m haiku` makes it cheaper, `-M LENS=MODEL` and `-g MODEL` set single tasks.
- A repository with its own fleet in `.github/review-team/reviewers/<lens>-reviewer.md` gets its own
  lenses. Pass what the lenses cannot know with `-x FILE` (repeatable).
- Before any lens starts, every model is checked and the estimated cost is held against the budget.
- It takes a few minutes; run it in the background.
- **The output is a list of claims, not a verdict.** Check every finding you report against the
  code.
- Exit 0: every lens and the aggregation answered. Exit 2: bad invocation, or the review would be
  refused. Exit 3: a task failed, no lens answered, or the reports were too long to aggregate; the output
  says which.
