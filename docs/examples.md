# Examples

Each example is a small, complete workflow that shows one part of miniflow. They run on any Mac or Linux machine, need nothing installed besides miniflow, and finish in a few seconds. Most of them use short `sleep`s so you can watch the steps run in the [web UI](ui.md).

## Get them

The examples are in the [`examples/`](../examples) folder of the miniflow releases repository:

```console
$ git clone https://github.com/kvailas/miniflow-releases miniflow
$ cd miniflow
$ miniflow run examples/hello.toml
```

Without git, use **Code → Download ZIP** on the [repository page](https://github.com/kvailas/miniflow-releases).

Before running one, `miniflow check` shows what it will do, and `miniflow graph` draws it:

```console
$ miniflow check examples/demo.toml
$ miniflow graph examples/demo.toml
```

With Pro, `miniflow ui examples/` shows them all as graphs, and you can run each one from the page.

## The examples

| File | What it shows | Plan |
|---|---|---|
| [hello.toml](../examples/hello.toml) | The basics: an input, shell steps, templates, reading a step's JSON output, workflow outputs | Free |
| [demo.toml](../examples/demo.toml) | A tour of the step types: conditions, parallel lanes, `set`, `when` branches, a race, and a `for_each` deploy | Free |
| [fanout.toml](../examples/fanout.toml) | `for_each`: one step per item, two at a time with `concurrency` | Free |
| [onboarding.toml](../examples/onboarding.toml) | Branching: `if`/`else`, `switch`, `when`, parallel lanes and a race | Free |
| [rollout.toml](../examples/rollout.toml) | `do` blocks: several steps per host, a polling loop with `retry` and `until`, and an early `stop` | Free |
| [poll.toml](../examples/poll.toml) | Start a slow background job, then poll its status until it's done, with a `timeout` | Free |
| [github.toml](../examples/github.toml) | Call a JSON API with `http`, with retries and backoff, and summarise the answer. Needs internet access. | Free |
| [heartbeat.toml](../examples/heartbeat.toml) | A schedule: `[on] cron` runs it every minute under `miniflow serve`. `miniflow run` runs it once on any plan. | Pro for the schedule |
| [pipeline.toml](../examples/pipeline.toml) | Fan-out and fan-in with `needs`: lint and test run together after build | Pro |
| [release.toml](../examples/release.toml) | Sub-workflows: builds every target in parallel by calling [lib/build.toml](../examples/lib/build.toml) with `for_each`, then publishes unless it's a dry run | Pro |

## Try changing them

Every example has inputs with defaults. Change them with `-i`:

```console
$ miniflow run examples/hello.toml -i who=Ada
$ miniflow run examples/demo.toml -i target=prod -i risk=80
$ miniflow run examples/rollout.toml -i skip=true
$ miniflow run examples/release.toml -i version=2.0.0 -i dry_run=false
$ miniflow run examples/github.toml -i repo=tokio-rs/tokio
```

Lists are JSON: `-i 'regions=["eu"]'`. Each run is recorded, and `miniflow runs` lists them (see [Run history](cli.md#run-history)).

Next: [Workflow files](workflow-files.md) explains every part of a file, and [Recipes](recipes.md) has ready-made patterns for common tasks.
