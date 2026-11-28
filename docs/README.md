# miniflow documentation

miniflow runs automation workflows described in TOML files. A workflow is a list of steps. miniflow works out which steps depend on which, runs independent steps in parallel, and passes data between steps through templates.

## Start here

- [Getting started](getting-started.md): install miniflow, try Pro, then write and run your first workflow.
- [Examples](examples.md): ready-to-run workflows, one per feature.

## Guides

| Page | What it covers |
|---|---|
| [Workflow files](workflow-files.md) | The parts of a workflow file (inputs, env, secrets, outputs, triggers) and how miniflow decides the order of steps |
| [Steps and actions](steps.md) | Every step option and action, and the output each action produces |
| [Templates and expressions](templates.md) | Using inputs and step outputs in templates, typed values, filters, shell safety |
| [Control flow](control-flow.md) | Conditions, failures, retries, polling, `for_each`, branching, parallel lanes, loops, sub-workflows |
| [Command line](cli.md) | Commands, flags, exit codes, the JSON report, graphs, scheduled runs |
| [The web UI](ui.md) | Workflows as graphs in your browser: preview them while you edit, run them, watch runs live (Pro) |
| [Free and Pro](plans.md) | What each plan includes, and what happens when Free meets a Pro feature |

## Reference

| Page | What it covers |
|---|---|
| [Recipes](recipes.md) | Ready-made solutions to common automation tasks |
| [Troubleshooting](troubleshooting.md) | Error messages and how to fix them |

## The model in one minute

1. A workflow file declares **inputs** and a list of **steps**.
2. Every step has exactly one **action** (`run`, `http`, `log`, `set`, ...) or a **block** of nested steps (`do`, `then`/`else`, `case`, `parallel`).
3. Steps run **top to bottom by default**. `needs` (Pro), and references to other steps' outputs, change the order. Steps that don't have to wait for each other run **in parallel**, and so do `parallel` lanes.
4. A finished step's output is available to later steps as **`steps.<id>`**, for example `{{ steps.build.stdout }}`.
5. When a step fails, no new steps start except those marked `always`, and the run fails.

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
