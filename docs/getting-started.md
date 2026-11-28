# Getting started

## Install

```console
$ brew install kvailas/tap/miniflow
$ miniflow --version
```

Homebrew works on macOS and Linux, and `brew upgrade miniflow` gets new versions.

### Without Homebrew

Every [release](https://github.com/kvailas/miniflow-releases/releases) has an archive for Apple Silicon Macs (`aarch64-apple-darwin`), Intel Macs (`x86_64-apple-darwin`) and Linux on x86-64 (`x86_64-unknown-linux-gnu`). Download the archive for your system and its `.sha256` file into one folder, then check it and install the binary:

```console
$ shasum -a 256 -c miniflow-v*.tar.gz.sha256
$ tar -xzf miniflow-v*.tar.gz
$ sudo install miniflow-v*/miniflow /usr/local/bin/
$ miniflow --version
```

On macOS, a binary downloaded with a web browser can be blocked the first time it runs. Homebrew avoids this; with an archive, download it with `curl -LO <link>` instead.

## Try Pro for 30 days

Everything in this guide works in miniflow Free, except where a page says **Pro**: the web UI, schedules, sub-workflows and `needs`. To try them, email **products@thebitterkiwi.eu** for a trial key. It arrives as one line starting with `MF1-`. Add it:

```console
$ miniflow license add
```

Paste the key, then press Enter and Ctrl-D. `miniflow license` shows your plan at any time. After 30 days miniflow goes back to Free; nothing is deleted. See [Free and Pro](plans.md).

## Your first workflow

Create `hello.toml`:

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

Run it:

```console
$ miniflow run hello.toml
▶ hello
greet │ Hello, world!
✓ greet
step2 │ The greeting was: Hello, world!
✓ step2
✓ hello succeeded in 9ms
```

Here is what happened:

- `[inputs]` declared an input `who` with the default value `"world"`.
- The `greet` step ran a shell command. `{{ inputs.who }}` was replaced before the command ran.
- The second step has no `id`, so miniflow named it `step2`. It reads the first step's output through `steps.greet.stdout`.
- Lines like `greet │ ...` are output from the step. `✓` marks a step that finished successfully.

Pass a different input with `-i`:

```console
$ miniflow run hello.toml -i who=Ada
```

## Validate and visualise

`check` validates a workflow without running it, and prints the order steps will run in:

```console
$ miniflow check hello.toml
✓ hello.toml · hello · 2 steps in 2 stages
  inputs: who="world"
  1. greet
  2. step2
```

`graph` draws the dependency graph:

```console
$ miniflow graph hello.toml               # in the terminal
$ miniflow graph hello.toml --open        # in your browser
```

## Run steps in parallel

By default each step waits for the step above it. Use `needs` to say what a step really waits for:

```toml
name = "pipeline"

[[steps]]
id = "build"
run = "sleep 1; echo built"

[[steps]]
id = "lint"
needs = ["build"]
run = "sleep 1; echo lint ok"

[[steps]]
id = "test"
needs = ["build"]          # lint and test both wait only for build, so they run together
run = "sleep 1; echo tests ok"

[[steps]]
id = "report"
needs = ["lint", "test"]
log = "{{ steps.lint.stdout }}, {{ steps.test.stdout }}"
```

This runs in about 2 seconds instead of 3. `needs = []` means "start right away".

`needs` is part of miniflow Pro. On Free, put steps that should run together in `parallel` lanes:

```toml
name = "pipeline"

[[steps]]
id = "build"
run = "sleep 1; echo built"

[[steps]]
id = "checks"
  [[steps.parallel.lint]]
  run = "sleep 1; echo lint ok"
  [[steps.parallel.test]]
  run = "sleep 1; echo tests ok"

[[steps]]
log = "{{ steps.checks.lint.stdout }}, {{ steps.checks.test.stdout }}"
```

See [Free and Pro](plans.md) for everything each plan includes.

## When something fails

If a step fails, steps that haven't started yet are skipped and the run fails:

```console
$ miniflow run broken.toml
▶ broken
build │ error: missing semicolon
✗ build exit code 101
○ deploy skipped: an earlier step failed
✗ broken failed in 7ms · 1 failed, 1 skipped
$ echo $?
1
```

Steps marked `always = true` still run, which makes them a good place for cleanup and notifications. See [Control flow](control-flow.md#when-steps-fail).

## See it in your browser

```console
$ miniflow ui
```

This opens a page with your workflows as graphs (miniflow Pro; on Free, `miniflow graph` draws them in the terminal). Keep it next to your editor: the graph follows the file as you save. Run a workflow from the page and watch each step as it happens. See [The web UI](ui.md).

## Where to go next

- `miniflow guide` prints a step-by-step guide to writing workflows, right in your terminal.
- [Examples](examples.md): a runnable workflow for every feature, and what each one shows.
- [Workflow files](workflow-files.md) explains the whole file format.
- [Recipes](recipes.md) has ready-made patterns.
