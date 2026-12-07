<h1 align="center">cline-task</h1>

<p align="center">
  <strong>Claude plans. Cline does the legwork. git keeps the receipt.</strong>
</p>

<p align="center">
  cline-task lets Claude Code hand tasks to any <a href="https://openrouter.ai">OpenRouter</a> model through the <a href="https://github.com/cline/cline">Cline CLI</a>.<br>
  Each task runs in its own git worktree behind a guard, and comes back with what git says changed and what it cost.
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue">
  <img alt="Tested with cline 3.0.74" src="https://img.shields.io/badge/tested%20with-cline%203.0.74-0b8f80">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-D97757">
  <img alt="Bash" src="https://img.shields.io/badge/three%20scripts-bash-2ea44f">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.png">
    <img src="assets/workflow-light.png" width="838" alt="A line map of the workflow. Claude Code's line runs straight from plan to commit. Cline's line leaves it at each handover, does a task and comes back where Claude checks the result. In the two tasks shown, a review fleet of five lenses and an aggregator takes 3½ minutes and $0.92, and Claude Haiku fixes and tests a bug in 12 seconds for $0.002.">
  </picture>
</p>
<p align="center">
  <sub>Both tasks on the map are real runs on Anthropic models through OpenRouter.</sub>
</p>

## Why hand work to Cline

**Each model does what it is good at.** Claude Code keeps the thread: it plans the change, writes
the handover, checks what comes back and commits. A cheaper model takes the legwork: a search, one
question of fifty files, a test run, a bounded fix. Haiku fixed and tested the bug on the map in 12
seconds for a fifth of a cent.

**Any model on OpenRouter, on your own keys.** `-m haiku`, `-m opus-high`, `-m z-ai/glm-5.3-flash`.
With Bring Your Own Key set up in OpenRouter, the provider bills the tokens directly: the same review
ran on Anthropic models through an Anthropic key for $0.92, and on GLM 5.3 Flash through a Venice
key for $0.07.

**A review fleet, each lens on the model that suits it.** `cline-review` runs independent lenses
(correctness, security, architecture, conventions, scope, and six specialists) in parallel, each
with its own model and effort, and an aggregator that opens every cited line and drops what the
code does not back.

**git keeps everyone honest.** An agent's "done" is a claim. Every run ends with a receipt from git
(commits, files changed during the run), what the guard denied, and what the run cost. The exit code
is 0 only when nothing was denied and the answer is there.

**A guard you can read.** `cline -y` approves every tool call: it edits any file, outside the
working directory too, and runs any command. cline-task brings its own `PreToolUse` hook,
[lib/guard](lib/guard), about 220 lines of bash, and refuses to run where cline would load code from
the repository beside it.

> [!WARNING]
> **Your code is sent to OpenRouter and the model's provider.** Do not point it at secrets, `.env`
> files, production data or anything you would not paste into a chat. And a command you allow with
> `-a`, such as a test runner, runs the repository's own code on your machine, outside any sandbox.

**Contents:** [Try it](#try-it) ·
[A handover](#what-a-handover-looks-like) ·
[The guard](#the-guard) ·
[Reviews](#reviews-a-fleet-of-lenses) ·
[Numbers](#numbers) ·
[Money](#money) ·
[The traps](#ten-things-cline--y-will-not-tell-you) ·
[Reference](#reference) ·
[FAQ](#faq)

## Try it

You need the Cline CLI (3.0.74 was tested) and an OpenRouter key: either `cline auth` once, or
`OPENROUTER_API_KEY`, or a key file of cline-task's own (see [Money](#money)). Plus bash 4, git, jq,
curl and GNU coreutils; a systemd user session makes the time limit hard.

### From Claude Code

```
/plugin marketplace add kanylbullen/cline-task
/plugin install cline-task@cline-task
```

Then `/cline-task:run <task>` or `/cline-task:review [PR | branch]`, or say "offload this to cline"
and let Claude decide when a job fits. The plugin ships the scripts and a short
[skill](skills/cline-task/SKILL.md) that tells Claude when to hand over, when not to, how to write
the handover, and that the receipt, not the answer, says what happened.

`/plugin marketplace update cline-task` fetches a newer version, and
`/plugin uninstall cline-task@cline-task` removes it.

### From your shell

```sh
git clone https://github.com/kanylbullen/cline-task ~/src/cline-task
ln -s ~/src/cline-task/bin/cline-task ~/src/cline-task/bin/cline-review ~/.local/bin/
```

The scripts find the guard and the lenses next to themselves, through the links. **Check what you
have:** `cline-task -q` shows what the key has spent today and what is left. **Ask a question**, in
any git repository:

```sh
cline-task -C . -m haiku -p "Which source files have no tests? List them, most important first."
```

A read task like that costs a fraction of a cent on Haiku: every edit is refused, so the worst
outcome is a wrong answer. **Then let it change something:**

```sh
cline-task -r ~/src/myapp -b origin/main -w -a "npm test" -n fix-pagination \
  -p "paginate() returns the wrong page for page 1. Fix it and run npm test."
```

That fetches `origin`, creates the branch `cline/fix-pagination` in `~/worktrees/cline-fix-pagination`,
and lets the agent edit files there and run `npm test`, and nothing else. It commits nothing. You
read the diff, then commit and push it yourself.

## What a handover looks like

<p align="center">
  <img src="assets/demo.svg" width="1000" alt="cline-task has Claude Haiku fix a one-line bug in a git worktree in 12 seconds for $0.0017; the git receipt shows one file changed, nothing denied, exit code 0.">
</p>
<p align="center">
  <sub>The second task on the map, as it ran. Paths shortened, answer trimmed.</sub>
</p>

When something is denied or missing, it says so. The agent is told to write `MISSING COMMAND: …`
instead of making up what a command it may not run would have printed, and the run exits 4. From a
real run that was asked to try four things it may not do:

```
-- denied --
commands may not reach outside the working directory: grep -rl key /home/me/.cline; not an allowed
command: touch x; reading outside the working directory is not allowed: /home/me/.cline/data/secrets.json;
this is a read-only task: files cannot be changed
cline-task: FAILED: denied: … — the answer may be incomplete
```

## The guard

Every run gets a cline config directory of its own, with no MCP servers, plugins, skills or hooks
from `~/.cline`, and one hook: [lib/guard](lib/guard).

| Tool call | Read task | Write task (`-w`) |
|---|---|---|
| read a file | inside the working directory and `-R` directories | same |
| edit a file | refused | inside the working directory, but not under `.git`, `.cline`, `.clinerules`, `.gitattributes` or `.gitmodules` |
| shell command | `pwd`, `ls`, `wc`, `grep`, `git status`, and `-a` prefixes | same |
| anything else | refused | refused |

- **Every string in a file read is a path.** cline accepts a read in many shapes, and the hook sees
  the model's raw input, so the guard does not look for a key by name.
- **Every word of a command is a path too**, unless it is an option. Relative words resolve against
  the working directory, so `grep -r key ~/.ssh`, `git -C /other status` and `grep -rf/etc/passwd .`
  are refused like a read of `/etc/passwd` would be. Shell operators, substitutions, braces and
  backslashes are refused outright: one plain command at a time.
- **The run's own logs and key, `~/.cline`, cline-task's settings and the git config are never
  readable**, wherever the working directory is. The rest of the repository's git directory is
  readable, because `git status` in a worktree needs it.
- **Every allowed command runs under `env -i`** with a short list of variables: `PATH`, `HOME`, the
  locale, temp and XDG directories and proxies. `-v NAME` adds one. No token from your environment
  reaches the agent, and neither does the OpenRouter key, which cline reads from the run's own
  secrets file, deleted when the run ends.
- **It fails closed.** cline lets a call through when its hook crashes or prints nothing, so the
  guard turns anything it did not foresee into a hard stop of the whole run.
- **cline-task refuses a tree it cannot guard:** one with cline hooks or plugins in `.clinerules/`
  or `.cline/` (cline would run them beside the guard, and a later hook's answer wins), or with a
  symlink that points out of it.

A denial is soft: the agent sees `POLICY_DENIED: …` and carries on, and the receipt lists it.

## Reviews: a fleet of lenses

```sh
cline-review -r ~/src/myapp -b origin/my-branch -d origin/main      # a pull request's diff
cline-review -r ~/src/myapp -b origin/main -l all                   # the whole tree, every lens
```

Five core lenses run by default, each with a mandate, a checklist and a line on what is not its job:
**correctness**, **security-abuse**, **architecture**, **code-quality-conventions** and
**simplicity-scope**. Six specialists run on demand: product-ux-accessibility,
performance-reliability, testing-strategy, telemetry-observability, api-compatibility and
documentation-dx. Each lens is a read task that works through the diff and the code around it and
reports only findings with a concrete trigger and outcome. One more task merges duplicates, opens
every cited line, drops what the code does not back, and ranks the rest.

Every task has its own model and effort:

| Task | Model, effort |
|---|---|
| correctness, security-abuse | Opus, high |
| aggregation | Opus, medium |
| code-quality-conventions, simplicity-scope | Haiku, low |
| the other lenses | Sonnet, medium |

`-m sonnet` puts one model on every task, `-M security-abuse=sonnet` changes one lens, and `-g` the
aggregation. A repository with a fleet of its own in `.github/review-team/reviewers/<lens>-reviewer.md`
gets its own lens files instead of the generic ones in [lenses/](lenses/), and
`.cline-review/context.md` or `-x FILE` tells every lens what the project is.

Before any lens starts, every model is checked and the review's cost is estimated from earlier
reviews in the ledger. A review that would overrun the budget or the key's limit does not start.

## Numbers

One set of measurements, November 2026. Yours will vary.

**The same pull request, two fleets.** The diff added two slash commands to
[agy-task](https://github.com/kanylbullen/agy-task):

| Fleet | Findings | Time | Cost |
|---|---|---|---|
| Default models (Opus, Sonnet, Haiku), Anthropic key | 6 | 3½ min | $0.92 |
| GLM 5.3 Flash on every task, Venice key | 4 | 8 min | $0.07 |

GLM's four were all among the six. It missed the most serious one, that the commands' tool grant
approved every shell command while Claude handled text from the pull request, which Opus found on
the security lens.

**cline-task's own review, before it was published.** Three reviewers read the first version of
this repository independently: the cline fleet with eight lenses, [agy-review](https://github.com/kanylbullen/agy-task)
on Gemini Hydrogen with six, and an Opus agent told only to get past the guard. Between them they
found that a file read in another input shape, a symlink in the tree, an edit to `.git/config`
(whose `core.fsmonitor` `git status` then runs), a cline plugin in the repository, and an exported
`OPENROUTER_API_KEY` each got past the guard or the environment. All of that is fixed and described
above. On the whole tree the two Opus lenses at high effort ran into the 20-minute limit and cost
$2.40–2.70 each: review a diff with `-d` where you can.

**The receipt's own git, found in a security audit of agy-task (2026-12-07).** cline-task hashes the
tree with git, as you and outside the guard, after the run. git finds the repository through
`<worktree>/.git`, an ordinary file. The guard denies edits under `.git`, but a permitted command can
still rewrite that file to point at a git directory whose config names a filter driver, and
`git add -A` then runs the driver; `-c core.fsmonitor=false` does not stop it. With a fake cline,
0.1.0 ran it for a write task and a read task alike. Since 0.1.1 the receipt is pinned to the git
directory found before the run, and if the git metadata changed (the `.git` file, a git config,
`commondir`, `info/attributes` or a hook) no git runs there at all: the exit code is 8.

## Money

Each run is paid for, and each receipt says what it cost.

- **The key.** `OPENROUTER_API_KEY` wins, then `CLINE_TASK_KEY_FILE`, then the key `cline auth`
  saved in `~/.cline/data/secrets.json`. A key of cline-task's own, with a limit set at OpenRouter,
  is the safer choice:

  ```sh
  mkdir -p ~/.config/cline-task && (umask 077; read -rsp "OpenRouter key: " k && echo &&
    jq -n --arg k "$k" '{openRouterApiKey: $k}' > ~/.config/cline-task/key.json) &&
    echo 'CLINE_TASK_KEY_FILE=~/.config/cline-task/key.json' >> ~/.config/cline-task/config
  ```

- **`cline-task -q`** prints what the key has spent today, split into OpenRouter credits and your
  own provider keys (BYOK), the account's credits, the key's limit and when it expires.
- **The cost on a receipt** is the model's list price, as cline computes it. With BYOK that is what
  the provider bills you.
- **`cline-task -u 7`** prints the last week's cost per model, from the ledger
  (`~/.cache/cline-task/ledger.tsv`). A run cut off by the time limit is logged with what it spent.
- **`CLINE_TASK_BUDGET=5`** in `~/.config/cline-task/config` makes cline-task refuse runs once it
  has spent $5 in 24 hours. `-B` runs one anyway.

## Ten things `cline -y` will not tell you

Measured on cline 3.0.74, November 2026. cline moves fast: if one of these stops being true, please
open an issue.

1. **Plan mode is not read-only.** `-p` blocks commands on a denylist (`touch`, `rm`, `>` and so
   on), but `python3 -c "open('x','w').write('x')"` wrote its file.
2. **A hook that fails lets the call through.** Empty output, bad JSON, a crash or a timeout all
   mean "allowed".
3. **The hook sees the model's raw input**, before cline normalises it, and cline accepts a file
   read as `{"files":[{"path":…}]}`, `{"file_paths":[…]}`, a bare string and more. A guard that
   checks one key checks nothing.
4. **`--hooks-dir` does nothing.** Hooks are read from `<config dir>/hooks`, from
   `~/Documents/Cline/Hooks`, and from the repository's own `.clinerules/hooks` and `.cline/hooks`.
5. **A repository can bring code that runs on your machine.** Hooks there run beside yours, and the
   last one's answer wins; plugins in `.cline/plugins` load into the cline process.
6. **The agent's commands get variables you did not give them.** With a minimal environment passed
   to cline, `env` in a command still showed a token from the user's `~/.bashrc`. The guard now
   runs every command under `env -i`.
7. **`-t` does not stop a headless run**, and killing `cline` leaves the commands it started
   running. cline-task runs it in a systemd scope with a hard limit and stops the scope when cline
   returns, so nothing the agent started outlives the receipt.
8. **A run stopped by a hook exits 0**, and an error such as "requires more credits" goes to stderr.
   cline-task reads the result line, stderr and the guard's own log instead of the exit code.
9. **cline copies the key into its settings** (`data/settings/providers.json`). cline-task deletes
   that directory with the secrets file when the run ends.
10. **Bring Your Own Key still needs credits.** OpenRouter refuses a request unless the account's
    credits cover its largest possible answer at list price: cline asks for up to 38,400 tokens,
    about $0.80 on Opus. Keep a few dollars there; with BYOK they are not spent.

## Reference

```
cline-task [options] -p "<task>"      (or -f FILE, or the task on stdin)

  -r REPO -b REF   fresh worktree of REPO at REF (remote fetched first)
  -C DIR           run in DIR as it is
  -w               may edit files inside the working directory
  -a PREFIX        allow shell commands starting with PREFIX (repeatable)
  -R DIR           a directory the agent may also read (repeatable)
  -v NAME          pass the environment variable NAME on to the agent (repeatable)
  -m MODEL         opus, sonnet, haiku with -none/-low/-medium/-high/-xhigh, or an OpenRouter id
  -e EFFORT        reasoning effort, overriding the one in -m
  -n NAME          job name; -t TIME time limit (default 30m); -k keep a read task's worktree
  -u DAYS          cost per model over the last DAYS days
  -q               what the key has spent today, the credits left, the key's limit and expiry
  -E               check the model, the budget and the key as a run would, and exit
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
| 2 | bad invocation, setup failure, a tree that cannot be guarded, budget or key limit spent; the agent never ran |
| 3 | cline error, no result, or the guard stopped the run |
| 4 | something was denied, or the agent reported a `MISSING COMMAND` |
| 5 | empty answer |
| 6 | a read task changed files (the worktree is kept) |
| 8 | the agent changed the git metadata (`.git` file, git config, hooks); nothing was run through git afterwards. Inspect the directory without running git in it |
| 124 | time limit |

cline-review exits 0 when every lens and the aggregation answered, 2 on a bad invocation or a review
that would be refused (nothing ran), and 3 when a task failed, no lens answered, or the reports were
too long to aggregate; the output says which and ends with the directory of every report.

**Settings**, from the environment or as `KEY=VALUE` lines in `~/.config/cline-task/config`:
`CLINE_TASK_MODEL` (default sonnet), `CLINE_TASK_BUDGET` (dollars per 24 hours, none by default),
`CLINE_TASK_WORKTREES` (default `~/worktrees`), `CLINE_TASK_HOME` (logs and ledger, default
`~/.cache/cline-task`), `CLINE_TASK_KEY_FILE` (default `~/.cline/data/secrets.json`).

**Logs.** Each run leaves the prompt, cline's JSON events and stderr, the guard's `denied.tsv` and
git's receipt in `~/.cache/cline-task/<run>/`.

**Requirements.** bash 4 or later, git, jq, curl, `flock`, GNU coreutils (`realpath -m`, `timeout`,
and `env -C` if you allow commands in a subdirectory), and `cline`. Tested on Linux (Debian). macOS
is untested and needs at least `brew install bash coreutils flock`.

**After a write task**, read the diff in the worktree, then commit, push and open the pull request
yourself. The receipt's `clean up:` line removes the worktree and the branch.

## FAQ

**Does it commit or push?** No. `git commit` and `git push` are not on the allow list. Add
`-a "git commit"` if you want the agent to commit.

**Can a read task change my files?** Every edit is refused and the default commands cannot write a
file or start a program. A command you add with `-a` may: a test runner runs the repository's code.
If the worktree changes anyway, the receipt shows it, the exit code is 6 and the worktree is kept.

**Which model should I use?** Haiku for searches and reads, Sonnet (the default) for changes, Opus
when the task needs judgement and you are happy to pay for it. Any OpenRouter id works.

**How is this different from agy-task?** Same idea, other engine.
[agy-task](https://github.com/kanylbullen/agy-task) runs Google's Antigravity CLI on a subscription
quota, and its read tasks run in agy's sandbox. cline-task runs any OpenRouter model for money, and
the guard is its own.

**Why bash?** So there is nothing to install and nothing to trust that you cannot read in an hour.

## License

MIT. Not affiliated with or endorsed by Cline, OpenRouter or Anthropic.
