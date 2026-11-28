# Free and Pro

miniflow comes in two plans: **Free** and **Pro**. Both are the same binary. Pro includes everything; Free includes everything except four features.

## What needs Pro

| Feature | What it is |
|---|---|
| `miniflow ui` | The [web UI](ui.md): workflows as graphs in your browser, running them, watching runs |
| `miniflow serve` | Running workflows on their [cron schedules](cli.md#serve) |
| `workflow` steps | Calling another workflow file ([sub-workflows](control-flow.md#sub-workflows)) |
| `needs` | Saying which steps a step waits for ([step order](workflow-files.md#step-order)) |

Everything else is in Free, including:

- every other action: `run`, `http`, `log`, `set`, `sleep`, `fail`, `stop`;
- every other block: `do`, `if`/`then`/`else`, `switch`, `when`, `parallel` and `race`;
- every other step option: `if`, `for_each`, `concurrency`, `retry`, `timeout`, `until`, `continue_on_error`, `always`, `secret`, `env`;
- templates, inputs, outputs and environment variables;
- [secrets](workflow-files.md#secrets), and a private run history;
- the `run`, `check`, `graph`, `guide`, `runs` and `license` commands, and the run history.

**Running steps at the same time in Free.** Without `needs`, steps run top to bottom. To run steps at the same time, put them in [`parallel` lanes](control-flow.md#parallel-lanes-and-races), or use `for_each` with `concurrency`.

## Which plan you have

```console
$ miniflow license
plan: miniflow Free
no license key

Free includes every feature except these, which need Pro:
  ✗ ui         the web UI (`miniflow ui`)
  ✗ serve      running workflows on schedules (`miniflow serve`)
  ✗ workflow   calling another workflow (`workflow` steps)
  ✗ needs      choosing what a step waits for (`needs`)

To add a key: miniflow license add <key>
```

## License keys

A license key turns on Pro. It's one line of text that starts with `MF1-`. There are two kinds:

- a **trial** key: Pro for 30 days, then back to Free;
- a **Pro** key: Pro for good, for every miniflow 1.x release.

Add your key once:

```console
$ miniflow license add MF1-eyJ2IjoxLC...
saved the license key to ~/.config/miniflow/license
trial for ada@example.com, ends 2026-12-27 (30 days left)
```

Without the key on the command line, `license add` reads it from stdin, so it doesn't end up in your shell history: run `miniflow license add`, paste the key, then press Enter and Ctrl-D.

`license add` checks the key before saving it. Keys are checked on your machine: miniflow never contacts a server for it. The file is readable only by you, and lives in `$XDG_CONFIG_HOME/miniflow/license` when that variable is set.

```console
$ miniflow license
plan: miniflow Pro (trial)
license: trial for ada@example.com, ends 2026-12-27 (30 days left)
from: ~/.config/miniflow/license
```

**In CI and containers**, put the key in the `MINIFLOW_LICENSE` environment variable instead, for example from your CI's secrets. It wins over the saved file. The steps of a workflow inherit the variable, so that `miniflow` works inside a step too; if a step prints it, the terminal and the run history show `***`.

**Before a trial ends**, miniflow warns you 7 days, 3 days and 1 day before, and once more when it has ended. Each warning is shown once, on the first command you run that day, and lists what stops working:

```console
$ miniflow run deploy.toml
! your miniflow Pro trial ends in 3 days (2026-12-27). Then miniflow becomes Free: the web UI (`miniflow ui`), running workflows on schedules (`miniflow serve`), calling another workflow (`workflow` steps) and choosing what a step waits for (`needs`) stop working. Run `miniflow license` for details
```

During a trial, `miniflow check` notes which Pro features a file uses (`uses miniflow Pro: needs (steps lint, test) (your trial ends 2026-12-27)`), so you know what a file needs before the trial ends. The web UI shows a notice under its header in the last week.

**When a trial ends**, miniflow is Free again. Nothing is deleted and your workflows don't change: those that use Pro features are refused until a Pro key is added. A run that has already started always finishes. A `miniflow serve` or `miniflow ui` that is still running keeps going, but refuses to start new runs; once stopped, it needs a Pro key to start again.

miniflow keeps a small `state.json` next to the key file. It remembers which warnings it has shown, and the latest day it has seen, so setting the clock back doesn't make a trial last longer.

`miniflow license remove` deletes the saved key.

## Using a Pro feature on Free

A run that uses a Pro feature is refused **before any step starts**, so nothing runs halfway. The message names each feature and the steps that use it, and the exit code is 2:

```console
$ miniflow run release.toml
error: this workflow uses features of miniflow Pro: workflow (step package); needs (step changelog). This is miniflow Free; run `miniflow license` to see your plan
```

`miniflow ui` and `miniflow serve` don't start on Free:

```console
$ miniflow ui
error: the web UI (`miniflow ui`) needs miniflow Pro. This is miniflow Free; run `miniflow license` to see your plan
```

`check` and `graph` work on every workflow, whatever your plan. `check` adds a line naming the Pro features a file uses:

```console
$ miniflow check pipeline.toml
✓ pipeline.toml · pipeline · 5 steps in 4 stages
  1. build
  2. lint, test
  3. report
  4. alert
  needs miniflow Pro: needs (steps lint, test, report)
```
