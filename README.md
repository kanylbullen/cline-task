# cline-task

**Claude plans, Cline does the legwork, git keeps the receipt.**

`cline-task` lets Claude Code, or you, hand a bounded task to the [Cline CLI](https://github.com/cline/cline)
on any [OpenRouter](https://openrouter.ai) model. The task runs headless in a git worktree of its own,
behind a guard hook that decides what the agent may read, edit and run, and ends with what git says
changed. `cline-review` runs a fleet of independent review lenses the same way, each on the model
that suits it, and has one more task check every finding against the code.

It is the sibling of [agy-task](https://github.com/kanylbullen/agy-task), which does the same on
Google's Antigravity CLI. The difference that matters: Antigravity runs on a subscription quota,
OpenRouter on money. Every run here has a price, and the scripts say what it was.

> [!WARNING]
> **Your code is sent to OpenRouter and the model's provider.** Do not point it at secrets, `.env`
> files, production data or anything you would not paste into a chat. And a command you allow with
> `-a` runs the repository's own code on your machine, outside any sandbox.

## Try it

You need `cline` (3.0.74 was tested) logged in to OpenRouter (`cline auth`), or `OPENROUTER_API_KEY`
set, plus `git`, `jq`, `curl` and `flock`. A systemd user session makes the time limit hard.

**From Claude Code:**

```
/plugin marketplace add kanylbullen/cline-task
/plugin install cline-task@cline-task
```

Then `/cline-task:run <task>`, `/cline-task:review [PR | branch]`, or let Claude decide when a job
fits; the [skill](skills/cline-task/SKILL.md) tells it when to hand over and when not to.

**From your shell**, with the repository cloned somewhere:

```sh
ln -s "$PWD/bin/cline-task" "$PWD/bin/cline-review" ~/.local/bin/
cline-task -q                                    # what the key has spent today, and what is left
cline-task -C . -m haiku -p "Which source files have no tests? List them, most important first."
```

A read task like that costs a fraction of a cent on Haiku. A change:

```sh
cline-task -r ~/src/myapp -b origin/main -w -a "npm test" -n fix-pagination \
  -p "paginate() returns the wrong page for page 1. Fix it and run npm test."
```

That fetches `origin`, creates the branch `cline/fix-pagination` in
`~/worktrees/cline-fix-pagination`, and lets the agent edit files there and run `npm test`, nothing
else. It commits nothing. You read the diff, then commit and push it yourself.

## The guard

`cline -y` approves every tool call: it edits any file, outside the working directory too, and
runs any command. The only real control the CLI has is a `PreToolUse` hook, so cline-task brings
one, [lib/guard](lib/guard), and gives every run a config directory of its own with nothing else
in it: no MCP servers, plugins, skills or other hooks from `~/.cline`.

| Tool call | Read task | Write task (`-w`) |
|---|---|---|
| read a file | inside the working directory (and `-R` directories) | same |
| edit a file | refused | inside the working directory |
| shell command | `pwd`, `ls`, `wc`, `grep`, `git status`, plus `-a` prefixes | same |
| anything else | refused | refused |

A command is refused if it contains a shell operator, a substitution, a brace or a backslash, and
so is any word in it that names a path outside the working directory (`grep -r key ~/.ssh`, `git -C /other status`).
A refusal is soft: the agent sees `POLICY_DENIED: …` and carries on, and the receipt lists it.

## Seven things `cline -y` will not tell you

Measured on cline 3.0.74, November 2026.

1. **Plan mode is not read-only.** `-p` blocks commands on a denylist (`touch`, `rm`, `>` and so on),
   but `python3 -c "open('x','w').write('x')"` wrote its file.
2. **A hook that fails lets the call through.** Empty output, bad JSON, a crash or a timeout all
   mean "allowed". The guard turns anything unforeseen into a hard stop instead.
3. **`--hooks-dir` does nothing.** Hooks are read from `<config dir>/hooks`, from
   `~/Documents/Cline/Hooks`, and from the repository's own `.clinerules/hooks` and `.cline/hooks`.
4. **A repository can ship hooks that run on your machine.** They run beside yours, and the last
   one's answer wins. cline-task refuses a repository that has any.
5. **`-t` does not stop a headless run**, and killing `cline` leaves the commands it started
   running. cline-task runs it in a systemd scope with a hard limit and stops the scope afterwards,
   so nothing the agent started outlives the receipt.
6. **A run stopped by a hook exits 0**, and an error such as "requires more credits" goes to stderr.
   The scripts read the result line, stderr and the guard's own log instead of the exit code.
7. **Bring Your Own Key still needs credits.** With BYOK the provider bills the tokens and OpenRouter
   charges nothing, but it refuses a request unless the account's credits cover its largest possible
   answer at list price: cline asks for up to 38,400 tokens, about $0.80 on Opus. Keep a few dollars
   of credits; they are not spent. And BYOK applies only to keys allowed to use it.

## Reviews: the fleet

```sh
cline-review -r ~/src/myapp -b origin/my-branch -d origin/main      # a pull request's diff
cline-review -r ~/src/myapp -b origin/main -l all                   # the whole tree, every lens
```

Five core lenses run by default, each with a mandate, a checklist and a list of what is not its job:
**correctness**, **security-abuse**, **architecture**, **code-quality-conventions** and
**simplicity-scope**. Six specialists run on demand: product-ux-accessibility,
performance-reliability, testing-strategy, telemetry-observability, api-compatibility and
documentation-dx. Each lens reads the diff and the code around it and reports only findings with a
concrete trigger and outcome. One more task merges duplicates, opens every cited line, drops what
the code does not back, and ranks the rest.

Every lens has its own model, the way the review fleet this came from ran them:

| Task | Model and effort |
|---|---|
| correctness, security-abuse | Opus, high |
| aggregation | Opus, medium |
| code-quality-conventions, simplicity-scope | Haiku, low |
| everything else | Sonnet, medium |

`-m sonnet` puts one model on every task, `-M security-abuse=sonnet` changes one lens and `-g`
the aggregation. A repository with its own fleet in `.github/review-team/reviewers/<lens>-reviewer.md`
gets its own lens files instead of the generic ones in [lenses/](lenses/), and
`.cline-review/context.md` or `-x FILE` tells every lens what the project is.

Before any lens starts, every model is checked and the review's cost is estimated from earlier
reviews in the ledger. If that is more than the key's limit or the budget allows, nothing
starts. A review with the default models is a few dollars; all on Haiku, about a cent.

## Money

- `cline-task -q` prints what the key has spent today, split into OpenRouter credits and your own
  provider keys (BYOK), the account's credits and the key's limit. With BYOK for Anthropic, Claude
  tokens are billed on your Anthropic account and OpenRouter only takes its fee.
- The cost on each receipt is the model's list price, as cline computes it. With BYOK that is what
  your Anthropic account is billed; OpenRouter's own charge shows in `-q`.
- `cline-task -u 7` prints the last week's cost per model, from the ledger (`~/.cache/cline-task/ledger.tsv`).
- `CLINE_TASK_BUDGET=5` in `~/.config/cline-task/config` makes cline-task refuse runs once it has
  spent $5 in 24 hours. `-B` runs one anyway.

## Reference

```
cline-task [options] -p "<task>"      (or -f FILE, or the task on stdin)

  -r REPO -b REF   fresh worktree of REPO at REF (remote fetched first)
  -C DIR           run in DIR as it is
  -w               may edit files inside the working directory
  -a PREFIX        allow shell commands starting with PREFIX (repeatable)
  -R DIR           a directory the agent may also read (repeatable)
  -m MODEL         opus, sonnet, haiku with -none/-low/-medium/-high/-xhigh, or an OpenRouter id
  -e EFFORT        reasoning effort, overriding the one in -m
  -n NAME          job name; -t TIME time limit (default 30m); -k keep a read task's worktree
  -u DAYS          cost per model over the last DAYS days
  -q               what the key has spent today, the credits left and the key's limit
  -E               check the model, the budget and the credits as a run would, and exit
  -B               run although the 24-hour budget is spent
```

```
cline-review -r REPO -b REF [options]

  -d BASE          review only the diff BASE...REF
  -l LENSES        comma-separated lenses, or "all" (default: the core five)
  -x FILE          context for every lens (repeatable)
  -a PREFIX        extra command a lens may run
  -m MODEL         one model for every task; -M LENS=MODEL for one lens; -g MODEL the aggregation
  -n NAME          job name; -t TIME per task (default 20m); -A skip the aggregation
```

Exit codes of cline-task:

| Code | Meaning |
|---|---|
| 0 | done, nothing denied |
| 2 | bad invocation, setup failure, budget spent or no credits; the agent never ran |
| 3 | cline error, no result, or the guard stopped the run |
| 4 | something was denied, or the agent reported a `MISSING COMMAND` |
| 5 | empty answer |
| 6 | a read task changed files (the worktree is kept) |
| 124 | time limit |

cline-review exits 0 when every lens and the aggregation answered, 2 on a bad invocation or a review
that would be refused (nothing ran), and 3 when a task failed, no lens answered, or the reports were
too long to aggregate; the output says which and ends with the directory of every report.

Settings, from the environment or as `KEY=VALUE` lines in `~/.config/cline-task/config`:
`CLINE_TASK_MODEL` (default sonnet), `CLINE_TASK_BUDGET` (dollars per 24 hours, none by default),
`CLINE_TASK_WORKTREES` (default `~/worktrees`), `CLINE_TASK_HOME` (logs and ledger, default
`~/.cache/cline-task`), `CLINE_TASK_KEY_FILE` (default `~/.cline/data/secrets.json`;
`OPENROUTER_API_KEY` wins).

Each run leaves the prompt, cline's JSON events, its stderr, the guard's `denied.tsv` and git's
receipt in `~/.cache/cline-task/<run>/`. The key is written to the run's own secrets file and
removed when the run ends; it never enters the environment the agent's commands see.

## License

MIT. Not affiliated with or endorsed by Cline or OpenRouter.
