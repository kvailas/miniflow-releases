# The web UI

`miniflow ui` opens a page in your browser where you can browse your workflows, see each one as a graph, run it, and watch runs as they happen. It runs on your machine, from the same binary: there's nothing else to install. The UI needs miniflow Pro (see [Free and Pro](plans.md)). In the last week of a trial, a notice under the header says when it ends.

```console
$ miniflow ui                 # workflows in the current folder
$ miniflow ui flows/ deploy.toml
miniflow ui: http://127.0.0.1:4800/?token=3f9c…
workflows: 9 found in .
run history: /home/ada/project/.miniflow/runs
press Ctrl-C to stop
```

The page opens by itself. If it doesn't, open the printed link.

| Option | Effect |
|---|---|
| `[paths]...` | Workflow files, or folders to search for them (default: the current folder). Folders are searched recursively, skipping hidden folders, `target` and `node_modules`. A `.toml` or `.json` file counts as a workflow when its `steps` use miniflow's keys, so other tools' files (`Cargo.toml`, `package.json`, an outline from `miniflow graph --format json`) aren't listed. A workflow with mistakes is listed, with its error. |
| `--port PORT` | Port to listen on. Without it, 4800 is used, or the next free port after it. |
| `--no-open` | Don't open the browser. |
| `--host ADDRESS` | Address to listen on (default `127.0.0.1`). See [Access](#access) before changing it. |
| `--history`, `--no-history` | Where runs are recorded, as for every command (see [Run history](cli.md#run-history)). With history off, the UI keeps runs in memory until it stops. |
| `-v`, `-q` | The terminal prints one line when a run starts and one when it ends. `-v` prints everything, as `serve` does; `-q` prints nothing. |

## What's on the page

**Workflows** lists every workflow file found, with its latest run. A file that doesn't load is listed as *invalid* with the reason. To look at files somewhere else, type a path into *Add a file or folder*.

**A workflow** has three tabs:

- **Graph**: the workflow as a graph (see below), next to a panel with its inputs and a *Run workflow* button.
- **Source**: the file as it is on disk.
- **Runs**: the recorded runs of this workflow.

The page follows the file. Keep it open next to your editor: when you save, the graph redraws. If the file stops being valid, the page shows the error until it's fixed.

**Runs** is the run history, newest first, with a filter by status. It includes runs started from the command line and by `miniflow serve`, as long as they record to the same history.

**Guide** explains how to write a workflow file, step by step, with examples you can copy. It's the same guide that `miniflow guide` prints.

**A run** shows the workflow's graph with the run's progress on it, next to the run's log. It updates live while the run is in progress, including for runs started in a terminal.

## Reading the graph

The graph reads top to bottom. A step is drawn below every step it waits for, and steps on the same row can run at the same time.

- A **card** is a step: an icon for what kind of step it is, its id, a one-line summary (the command, the URL, the condition), and its options as small icons, with their values (`retry 3` shows as ↻ 3). Hover over a card for the kind and the options in words.
- A step that contains other steps (`switch`, `when`, `if`/`else`, `parallel`, `race`, `do`) is drawn as a **box around them**: its own card on top, its branches side by side below, each under a label with the branch's name. The lines come back together at the bottom of the box, where the workflow continues.
- **Hover** over a step to highlight what it waits for and what waits for it. **Click** it to open its panel: what kind of step it is, a **Flow** strip with the steps it waits for and the steps that wait for it (click one to go to it, hover to find it in the graph), and its **Definition**: the full command, and its options as chips. A step that contains others lists them by branch or lane. Press Esc to close the panel.
- **Drag** or scroll to move around, **pinch** or Ctrl + scroll to zoom (or press `+` and `-`). *Fit*, or `f`, shows the whole graph again.
- **Follow** (next to the zoom buttons, on at first) glides the step you pick, on the graph or in a panel, to the middle. During a run, it moves to each step as it starts, and frames steps that run at the same time together, zooming out only if they don't fit.
- The graph keeps your view: a workflow's runs, and running it again, open where you left its graph. The first time you see a workflow, it's shown whole.
- **Auto zoom** (on at first) keeps steps readable. The first run of a workflow you haven't viewed yet opens at full size, at the top of the graph, rather than showing the whole graph. The steps Follow moves to are shown at full size, or a little smaller to fit steps that run at the same time. A step you pick with Follow off is zoomed into where it is. A closer zoom is kept.
- Both stay on until you press them again, and the page remembers them. You can still move and zoom the graph as you like: they act again at the next step you pick, or the next step a run starts. A step that starts while you drag is shown when you let go.

The page is black and white. Color only appears during a run, and only says how a step went:

| On the graph | Meaning |
|---|---|
| Thick black outline, dashed lines moving into it | The step is running |
| Green bar | It succeeded. The time it took is shown on the card. |
| Red outline | It failed |
| Amber bar | It was cancelled |
| Dashed outline | It was skipped |
| Black branch label, black lines | The branch that was taken, and the path the run followed |
| Faded | Branches that weren't taken, and steps inside a step that was skipped |

A step inside a `for_each` block runs once per item: its card shows how many times it ran (`×3`). A step being retried shows the attempt (`attempt 2/4`).

## Running a workflow

Fill in the inputs and press **Run workflow**. Inputs start with their default values. What you type is read the way `-i key=value` is on the command line: `3` is a number, `["a","b"]` is a list, `true` is a boolean, anything else is text. Inputs you leave untouched keep their declared defaults. [Secret inputs](workflow-files.md#secrets) are password fields, and you type them each time: they're never recorded.

The page moves to the run. There you can:

- **Click a step** to see only its part. Its error comes first, then tiles with how long it took, its attempts, items or exit code, and when it started. Its **Output** follows, grouped by attempt when it was retried, then its **Result** (what later steps read as `steps.<id>`) as a tree you can fold and copy. For a step that contains others, the output of the steps inside it is included.
- **Cancel** the run. This is the same graceful cancel as Ctrl-C in a terminal: running steps are asked to stop, cleanup (`always`) steps still run, and the run ends as `cancelled`. After that the button becomes **Stop now**, which stops everything immediately, cleanup included. See [Cancelling a run](control-flow.md#cancelling-a-run).
- **Run again** with the same inputs, once it has finished. If the workflow has secret inputs, the button reads **Run again…**. It opens the workflow's page with the other inputs filled in, so you can type the secrets again.
- **Delete** the run from the history.

A run started somewhere else (a terminal, `miniflow serve`) can be watched but not cancelled from the page: stop it where it was started.

Stopping `miniflow ui` with Ctrl-C works like stopping `serve`: runs in progress are cancelled gracefully, the page keeps showing them until they're done, then the UI exits. A second Ctrl-C stops them immediately.

## Access

The UI can run commands on your machine, so it's careful about who can use it:

- It listens on `127.0.0.1`, which only programs on your machine can reach, and it only answers requests addressed to `localhost` or a loopback address.
- Every start creates a new **access token**. It's in the link that `miniflow ui` prints, after the `#`: the part of an address that a browser keeps to itself and sends to no server.
  - The page stores the token where only pages from that address and port can read it, and removes it from the address bar. It isn't kept in a cookie, because a browser sends a cookie to every port of a host: any other local server you open would receive it.
  - Without the token, the page says it isn't connected, and every request for your workflows or runs is refused. Open the printed link again.
  - The link stops working when `miniflow ui` stops. Until then it also works in another browser, so treat it like a password.
- `miniflow ui` opens your browser without putting the link on a command line, where other users of the machine could read it.
- Only workflow files inside the paths the UI was started with (or added on the page) can be read or run. Paths added on the page must be folders or ordinary `.toml` and `.json` files of at most 1 MB.

`--host 0.0.0.0` makes the UI reachable from other machines, for example when miniflow runs in a container or on a remote development machine. Anyone who can reach the port *and* has the link can then run commands as you, and the connection isn't encrypted. Prefer an SSH tunnel: `ssh -L 4800:127.0.0.1:4800 host`, then open the link on your own machine.

## For scripts

The page talks to a small JSON API, which scripts can use too. Send the token as a bearer token:

```console
$ curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:4800/api/workflows
$ curl -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
       -d '{"workflow": "flows/deploy.toml", "inputs": {"target": "staging"}}' \
       http://127.0.0.1:4800/api/runs
{"id":"20261123-101530-042-4f2a9c"}
```

| Request | Answer |
|---|---|
| `GET /api/workflows` | The workflow files, each with its latest run |
| `POST /api/workflows` `{"path"}` | Also show the workflows of that file or folder |
| `GET /api/workflow?id=<file>` | One workflow: its outline (steps, options, connections), source, and whether it's valid |
| `POST /api/runs` `{"workflow", "inputs"}` | Start a run: `{"id"}` |
| `GET /api/runs?workflow=&status=&before=&limit=` | Recorded runs, newest first |
| `GET /api/runs/<id>` | One run's summary |
| `GET /api/runs/<id>/events` | The run's [events](cli.md#events) as server-sent events: everything so far, then live, then an `end` message |
| `POST /api/runs/<id>/cancel` `{"force"}` | Cancel a run started from this UI |
| `DELETE /api/runs/<id>` | Delete a finished run |

Errors are `{"error": "..."}` with a 4xx or 5xx status. The API exists for the page and may change between versions.

## How it works

The page is compiled into the miniflow binary and loads nothing from the internet, so it works offline. The graph is laid out and drawn in the browser as SVG from the workflow's *outline*, the same data `miniflow graph --format json` prints. Every run records the outline of the workflow it ran, so a past run is drawn as the workflow was then, even if the file has changed since.
