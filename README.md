# miniflow

miniflow runs automation workflows written in TOML. You list the steps; miniflow works out which ones depend on each other, runs the independent ones in parallel, passes data between them, and records every run. One binary, no services to set up.

```toml
name = "hello"

[inputs]
who = "world"

[[steps]]
id = "greet"
run = "echo Hello, {{ inputs.who }}!"

[[steps]]
log = "The greeting was: {{ steps.greet.stdout }}"
```

```console
$ miniflow run hello.toml -i who=Ada
```

## Install

```console
$ brew install kvailas/tap/miniflow
```

Or download the archive for your system from [Releases](https://github.com/kvailas/miniflow-releases/releases) (macOS on Apple Silicon or Intel, Linux on x86-64). See [Getting started](docs/getting-started.md#install).

## Try Pro for 30 days

miniflow Free has every action, block and option, plus the run history. Pro adds the web UI, schedules, sub-workflows and `needs`. For a trial key, email **products@thebitterkiwi.eu**, then run `miniflow license add`. See [Free and Pro](docs/plans.md).

## Documentation

- [Getting started](docs/getting-started.md): install, your first workflow, the web UI
- [Examples](docs/examples.md): a runnable workflow for every feature, in [examples/](examples)
- [All guides](docs/README.md): workflow files, steps, templates, control flow, the command line, the web UI, recipes, troubleshooting

`miniflow guide` prints a short guide to writing workflows in your terminal.

The documentation here matches the latest release. For an older version, pick its tag on GitHub (the branch menu, under **Tags**).

---

miniflow is proprietary software. All rights reserved.
