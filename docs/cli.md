# Command line

```text
miniflow [OPTIONS] <COMMAND>

Commands:
  run      Run a workflow
  check    Validate workflows and show their execution plan
  graph    Draw a workflow's dependency graph
  serve    Run workflows on their `[on] cron` schedules
  ui       Open the web UI: browse, preview and run workflows, and watch runs
  guide    Explain how to write a workflow file, step by step
  license  Show your plan (Free or Pro) and what each plan includes
  runs     List recorded runs, or show one run
```

## Global options

| Option | Effect |
|---|---|
| `-q`, `--quiet` | Hide command output. Status lines, `log` messages and errors still show, and a failed command's last 10 stderr lines are shown with its error. |
| `-v`, `--verbose` | Print each rendered command (`id $ ...`) and request (`id $ GET https://...`) before running it. |
| `--no-color` | Disable colors. Colors are also off when stderr isn't a terminal, or when `NO_COLOR` is set. |
| `--history LOCATION` | Where to record runs: a directory, `file://<dir>`, or `off`. See [Run history](#run-history). |
| `--no-history` | Don't record runs. |

## run

```console
$ miniflow run <file> [-i key=value]... [--json]
```

| Option | Effect |
|---|---|
| `-i`, `--input KEY=VALUE` | Set an input; repeat for more. Values are parsed as JSON when that doesn't change how they're written: `-i n=3` (number), `-i tags='["a","b"]'` (list), `-i v=1.10` (string). |
| (no `-i` for a [secret input](workflow-files.md#secrets)) | In a terminal, `run` asks for it and doesn't show what you type. Ctrl-C at the question stops before anything runs (exit code 130). |
| `--json` | Print the [run report](#the-run-report) as JSON on stdout when the run ends. |

### Exit codes

| Code | Meaning |
|---|---|
| 0 | The run succeeded (including runs ended by `stop`) |
| 1 | The run failed |
| 2 | The workflow is invalid, inputs are missing or unknown, or it uses a feature your plan doesn't include. Nothing ran. |
| 130 | Cancelled by Ctrl-C or SIGTERM. See [Stopping a run](#stopping-a-run). |

### Stopping a run

Ctrl-C or SIGTERM cancels the run gracefully: running steps get SIGTERM and the workflow's `grace_period` to exit, nothing new starts, cleanup (`always`) steps still run, and the run is recorded as `cancelled`. A second Ctrl-C stops everything immediately, including cleanup. A third exits at once. See [Cancelling a run](control-flow.md#cancelling-a-run).

### Output streams

Everything meant for people goes to **stderr**. **stdout** carries only the `--json` report, so this works:

```console
$ miniflow -q run deploy.toml --json | jq '.outputs.url'
```

### Reading the output

```text
▶ release                                   run started
build │ Compiling app v1.2.0                 output of step "build"
build $ cargo build --release               rendered command (-v)
✓ build 12.4s                               succeeded (duration, items, attempts)
↻ health attempt 2/6: HTTP 503 from GET https://… — retrying in 2.0s
                                            a failed attempt that will be retried
⑂ route → pro                               branch chosen by a switch/when/if-else
○ notify skipped: condition is false        skipped, with the reason
✗ upload exit code 1                        failed, with the error
⊘ deploy cancelled                          stopped by Ctrl-C (or a cancel request)
✓ release succeeded in 14.2s · 1 skipped    end of run
· url = https://example.com                 workflow outputs
```

Nested steps are labeled with their path: `rollout[2]/deploy` is the `deploy` step in the third `for_each` item of `rollout`, `route/pro/set` is an unnamed `set` step in the `pro` case of `route`, and `build/compile` is a step of the sub-workflow called by `build`.

## check

```console
$ miniflow check <files>...
✓ examples/pipeline.toml · pipeline · 5 steps in 4 stages
  1. build
  2. lint, test
  3. report
  4. alert
```

`check` validates each file without running anything. It catches TOML errors, unknown keys, invalid ids, steps with no action or several, template syntax errors, references to unknown steps, dependency cycles, invalid durations and cron expressions, and scoping mistakes in nested blocks. For valid files it prints:
- the inputs and the [secrets](workflow-files.md#secrets);
- the cron triggers;
- the **stages**: groups of steps that can run at the same time.

It also warns, with a line starting `!`, about a secret written into a `run` command or used in `[outputs]`. The exit code is 2 if any file is invalid, which makes `check` easy to use in CI.

## graph

```console
$ miniflow graph <file>                      # diagram in the terminal
$ miniflow graph <file> --format mermaid     # Mermaid source
$ miniflow graph <file> --format html > g.html
$ miniflow graph <file> --open               # write an HTML page to a private temp folder and open it
$ miniflow graph <file> --format json        # the workflow's outline, for other tools
```

- The **terminal** diagram shows top-level steps as boxes. Boxes for block steps list their branches or lanes (`├ pro: provision → set`).
- **Mermaid** output can be pasted into GitHub Markdown, which draws it. Branching steps are diamonds with a labeled edge into each branch, `parallel` steps are hexagons, `do` blocks are subgraphs, and the last step of each branch connects to whatever comes next. Conditional steps have dashed borders and `for_each` steps thick borders.
- **HTML** wraps the Mermaid graph in a page that follows your light/dark setting. It loads Mermaid from a CDN, so viewing it needs internet access.

- **JSON** is the workflow's *outline*: every step with its kind, a one-line summary, its options, the steps it waits for, and its nested blocks. It's what the [web UI](ui.md) draws.

Edges that are already implied by a longer path (`a → c` when `a → b → c` exists) are left out of every format.

For a graph you can move around in, that follows the file as you edit it and shows runs as they happen, use [`miniflow ui`](ui.md).

## serve

```console
$ miniflow serve [paths]...      # files or directories, default "."
```

`serve` needs miniflow Pro (see [Free and Pro](plans.md)). It runs every workflow that has an `[on] cron` trigger and keeps running until you stop it:

- Directories are searched for workflow files, without descending into subdirectories. Like the [web UI](ui.md), `serve` ignores other `.toml` and `.json` files, such as `Cargo.toml`. Workflows that fail to load are skipped with a warning; workflows without a trigger are ignored. A file named on the command line is always loaded.
- Each run uses the inputs' default values.
- The file is **reloaded before every run**, so edits take effect without restarting `serve`. Changes to the cron schedule itself need a restart. Whoever can change a file therefore decides what `serve` runs with your account: `serve` warns at startup when a workflow file, or its folder, can be written by other users.
- Runs of the same workflow **never overlap**: if the previous run is still going when the next one is due, the new run is skipped with a warning.
- **Stopping `serve`** with Ctrl-C or SIGTERM (what systemd, Docker and Kubernetes send) is graceful: scheduling stops, running workflows are cancelled gracefully (their cleanup steps run), they're recorded as `cancelled`, and `serve` exits with 0 once they've finished. A second signal stops them immediately. Allow enough time for this in your service manager (`TimeoutStopSec`, `stop_grace_period`, `terminationGracePeriodSeconds`).
- Every output line is prefixed with a timestamp, and the next run time is printed after each run.

To keep `serve` running in the background on Linux, use a systemd unit:

```ini
# /etc/systemd/system/miniflow.service
[Unit]
Description=miniflow scheduled workflows

[Service]
ExecStart=/usr/local/bin/miniflow --no-color serve /opt/flows
WorkingDirectory=/opt/flows
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Or, quickly, from a shell:

```console
$ nohup miniflow --no-color serve flows/ >> miniflow.log 2>&1 &
```

Scheduled runs are recorded in the [run history](#run-history) with the trigger `schedule`.

## ui

```console
$ miniflow ui [paths]... [--port PORT] [--no-open]
```

Starts the web UI and opens it in your browser (miniflow Pro; see [Free and Pro](plans.md)): your workflows as graphs, a form to run them, live runs, and the run history. It keeps running until you stop it with Ctrl-C, which cancels runs in progress gracefully, like `serve`. See [The web UI](ui.md).

## guide

```console
$ miniflow guide
```

Prints a short, step-by-step guide to writing a workflow file: steps, inputs, passing data, order, branching, loops, failure handling, outputs and sub-workflows. In a terminal it opens in a pager (`$PAGER`, or `less`). The same guide is the *Guide* page of `miniflow ui`. Every example in it is tested.

## license

```console
$ miniflow license                 # your plan and your key
$ miniflow license add <key>       # check a license key and save it (without <key>: read it from stdin)
$ miniflow license remove          # delete the saved key
```

Shows your plan, Free or Pro, the license key in use and where it comes from, and the features that need Pro, each marked ✓ (you can use it) or ✗. The key comes from the `MINIFLOW_LICENSE` environment variable, or else from `~/.config/miniflow/license`, the file `license add` writes. See [License keys](plans.md#license-keys).

## runs

```console
$ miniflow runs                          # the 20 most recent runs
$ miniflow runs --workflow deploy --limit 50
$ miniflow runs --status failure          # also: success, cancelled, interrupted, running
$ miniflow runs --before 20261123-101530-042-4f2a9c   # the next page: runs older than this one
$ miniflow runs last                     # replay the most recent run's output
$ miniflow runs 20261123-101530-042-4f2a9c
$ miniflow runs last --events            # the raw events, one JSON object per line
$ miniflow runs --json                   # the list as JSON
```

```text
ID                          STATUS       WORKFLOW    TRIGGER   STARTED              DURATION
20261123-101530-042-4f2a9c  success      onboarding  cli       2026-11-23 10:15:30  1.0s
20261123-093000-118-b81d03  failure      backup      schedule  2026-11-23 09:30:00  4.2s
20261122-180002-907-0c5e11  interrupted  deploy      cli       2026-11-22 18:00:02
```

Showing one run replays its recorded output exactly as it was printed while running, after a line with its trigger, start time and inputs.

## Run history

Every run is recorded: runs from `miniflow run`, scheduled runs from `serve`, and runs started from the [UI](ui.md). Each record holds the workflow, what started the run, the inputs actually used (defaults included), the status, the timing, the outputs, and every event of the run: each step starting and finishing, every output line, retries, and branch decisions.

**Where.** By default, history goes to `.miniflow/runs` in the current project. The project is the nearest directory, from the current one upwards, that already has a `.miniflow` folder or is the root of a git repository. Outside any project, it's the current directory. A folder that belongs to another user never counts as the project, and miniflow refuses to keep history in a place that belongs to someone else, where its owner could read your runs. Run `miniflow` from the same project and every command shares the same history. To change this:

| Setting | Effect |
|---|---|
| `--history DIR` or `--history file://DIR` | Use `DIR` |
| `--no-history` | Don't record |
| `MINIFLOW_HISTORY=DIR` | Use `DIR` (e.g. `~/.miniflow/runs` for one global history). `file://DIR` works too. |
| `MINIFLOW_HISTORY=off` | Don't record |

The flags win over the environment variable, which wins over the default. Nothing is written until the first run. The history folder contains a `.gitignore`, so it never shows up in git. Only your account can read it: miniflow creates its folders and files that way, and makes an existing history folder private the next time it records a run. [Secrets](workflow-files.md#secrets) are never recorded; they show as `***`.

The location is a URL-style setting so that other storage backends (a database or a document store) can be added later without changing how history is configured: a setting like `--history mongodb://host/db` would select that backend. Today the file system is the only backend.

History is written in the background and flushed when a run finishes, so a slow store never slows a run down and `miniflow runs` always sees finished runs completely.

**Format.** Each run is a folder named by its id, which sorts by start time:

```text
.miniflow/runs/20261123-101530-042-4f2a9c/
├── run.json        summary: workflow, trigger, inputs, status, timing, outputs
└── events.jsonl    every event, one JSON object per line
```

Both files are plain JSON (see [Events](#events)). Delete a run's folder to forget it, or the whole folder to clear the history.

**Statuses.** `running`, `success`, `failure`, `cancelled` (Ctrl-C, SIGTERM, **Cancel** in the web UI), and `interrupted`: the process running it stopped before it finished, for example after a crash, a power loss or `kill -9`. A run is detected as interrupted when it's still marked running but its process no longer exists.

### Events

Every event is a JSON object with a `type`, the run id, a sequence number (starting at 1, without gaps), and an RFC 3339 timestamp. The same format is used in the history's `events.jsonl` files, and is the contract for any client, like the [web UI](ui.md).

```json
{"run_id":"20261123-101530-042-4f2a9c","seq":4,"time":"2026-11-23T10:15:30.512Z","type":"output","step":{"id":"build","path":"build"},"stream":"stdout","text":"Compiling app v1.2.0"}
```

| `type` | Fields | When |
|---|---|---|
| `run_started` | `workflow`, `file`, `trigger`, `inputs`, `outline` | First event of a run. `inputs` are the values actually used, defaults included (secret inputs as `***`). `outline` is the workflow as it was at that moment (see [Outlines](#outlines)). |
| `step_started` | `step` | A step begins (after its dependencies finished) |
| `output` | `step`, `stream` (`stdout`, `stderr`, `log`, `command`), `text` | A line of output, a `log` message, or a rendered command (always emitted; the terminal shows commands only with `-v`) |
| `retry` | `step`, `attempt`, `attempts`, `error`, `delay_ms` | An attempt failed and will be retried |
| `routed` | `step`, `branch` | A branching step chose a branch (none if nothing matched), or a race was won |
| `item_finished` | `step`, `index`, `outcome`, `error` | One `for_each` item finished |
| `step_finished` | `step`, `outcome`, `error`, `reason`, `duration_ms`, `attempts`, `items`, `continued`, `output` | A step finished. `output` holds the step's output fields. |
| `notice` | `level` (`info`, `warn`, `error`), `message`, `step` | Anything else worth showing |
| `cancel_requested` | `force` | The run is being cancelled: gracefully (`false`) or immediately (`true`) |
| `run_finished` | `status`, `duration_ms`, `error`, `stopped`, `outputs`, `failed`, `skipped`, `cancelled` | Last event of a run. The counts are for top-level steps. |

`step` is `{ "id": ..., "path": ... }`. `id` is the step's id in the workflow file, which matches a node in the graph. `path` is its display label, which is unique in the run: `rollout[2]/deploy`, `route/pro/set`, `build/compile`. Outcomes are `success`, `failure`, `skipped` and `cancelled`. Run statuses are `running`, `success`, `failure`, `cancelled` and `interrupted` (the last one is only reported by history stores).

**What you can rely on.** Events arrive in `seq` order, and `run_finished` is the last one. Every `step_started` is followed by exactly one `step_finished` for the same step, also when the step's work is dropped mid-way: the loser of a race, a step inside a block that timed out, or anything running at a forced stop is reported as `cancelled`, and nothing more is reported from it. A step that is skipped before it starts only has a `step_finished`.

[Secrets](workflow-files.md#secrets) are masked as `***` in every event, before anything records or shows it.

**Compatibility.** `run.json` has a `format` number. New event types and fields can be added without changing it, so ignore what you don't recognise. `miniflow runs <id> --events` prints a run's events.

## The run report

`miniflow run --json` prints:

```json
{
  "id": "20261123-101530-042-4f2a9c",
  "name": "hello",
  "status": "success",
  "success": true,
  "duration_ms": 19,
  "outputs": { "cpus": 10 },
  "steps": {
    "greet": {
      "stdout": "Hello, world!",
      "stderr": "",
      "code": 0,
      "outcome": "success",
      "duration_ms": 5
    }
  }
}
```

| Field | Description |
|---|---|
| `id` | Run id, the same as in the [run history](#run-history) |
| `name` | Workflow name |
| `status` | `success`, `failure` or `cancelled` |
| `success` | `true` when `status` is `success` |
| `error` | Set when rendering `[outputs]` failed |
| `stopped` | The reason, when a `stop` step ended the run |
| `duration_ms` | Total run time |
| `outputs` | The rendered `[outputs]` (empty if the run failed) |
| `steps` | Every step by id, including nested steps (except those inside `for_each` blocks), with the same fields templates see as `steps.<id>` |
