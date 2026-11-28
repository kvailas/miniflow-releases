# Workflow files

A workflow is a TOML file. Files ending in `.json` are read as JSON with the same structure.

```toml
name = "deploy"                       # optional, defaults to the file name
description = "Build and ship"        # optional, shown by `graph --format html`
shell = "bash -eo pipefail -c"        # optional, default shell for `run` steps
grace_period = "30s"                  # optional, time to exit after SIGTERM (default 10s)

[inputs]                              # values the caller can set
target = "staging"

[env]                                 # environment variables for every process
REGION = "eu-west-1"

[on]                                  # triggers used by `miniflow serve`
cron = "0 9 * * MON-FRI"

[outputs]                             # values returned when the run succeeds
url = "{{ steps.deploy.json.url }}"

[[steps]]                             # the steps, in order
id = "deploy"
run = "./deploy.sh {{ inputs.target }}"
```

## Top-level keys

| Key | Type | Description |
|---|---|---|
| `name` | string | Display name. Defaults to the file name without its extension. |
| `description` | string | Free text. |
| `shell` | string | Command prefix for `run` steps; the script is passed as the last argument. Default: `sh -c` (`cmd /C` on Windows). |
| `grace_period` | duration | How long `run` steps get to exit after SIGTERM, on a cancel or a timeout, before they're killed. Default: `"10s"`. |
| `inputs` | table | Parameters of the workflow. See [Inputs](#inputs). |
| `env` | table | Environment variables. See [Environment](#environment). |
| `outputs` | table | Values the workflow returns. See [Outputs](#outputs). |
| `on` | table | Triggers. See [Triggers](#triggers). |
| `steps` | array of tables | The steps. See [Steps](#steps). |

Unknown keys are errors, both at the top level and in steps, so typos are caught before anything runs.

## Inputs

An input is declared with either a plain default value or a table:

```toml
[inputs]
target = "staging"                                # default "staging"
replicas = { default = 3, description = "pods" }  # default 3
hosts = ["web-1", "web-2"]                        # any TOML value can be a default
token = { required = true }                       # no default: the caller must pass it
```

A table counts as a spec only if its keys are limited to `default`, `description` and `required`. Any other table is treated as a default value, for example `cfg = { region = "eu" }`.

Inputs are available in templates as `inputs.<name>`.

**Passing inputs.** On the command line, use `-i key=value`, repeated for each input:

```console
$ miniflow run deploy.toml -i target=prod -i replicas=5 -i hosts='["a","b"]'
```

A value is parsed as JSON when that doesn't change how it's written. `5` becomes a number, `true` a boolean and `["a","b"]` a list, while `1.10` and `007` stay strings. When the workflow is a sub-workflow, inputs come from the calling step's `with` table.

**Validation.** A required input that wasn't passed, or an input the workflow doesn't declare, stops the run before any step starts (exit code 2).

## Environment

Every process miniflow starts inherits miniflow's own environment, plus:

1. **Workflow `[env]`**, rendered once at the start of the run. Values can use `inputs`, `workflow` and `env`, including keys defined earlier in the same table:

   ```toml
   [env]
   STAGE = "{{ inputs.target }}"
   URL = "https://{{ env.STAGE }}.example.com"
   ```

   Workflow env can't reference `steps`, because no step has run yet when it's rendered.

2. **Step `env`**, rendered when the step starts. It can use everything, including earlier steps' outputs. It applies to that step and to any steps nested inside it.

   ```toml
   [[steps]]
   env = { VERSION = "{{ steps.build.json.version }}" }
   run = "./publish.sh"     # sees $VERSION
   ```

Templates see the combined environment as `env.<NAME>`, for example `{{ env.HOME }}`. Values must be strings, numbers or booleans.

> **Secrets:** keep secrets in miniflow's own environment (`export API_TOKEN=...`) and read them in the script as `$API_TOKEN`. Don't use `{{ env.API_TOKEN }}` for them: `-v` prints rendered commands, and anything you `log` is shown.

## Outputs

`[outputs]` are rendered after every step has finished, and only if the run succeeded. They're printed at the end of the run, included in the `--json` report, and returned to the caller when the workflow runs as a sub-workflow.

```toml
[outputs]
version = "{{ steps.build.json.version }}"   # keeps its type (see Templates)
summary = "built {{ steps.build.json.version }} in {{ steps.build.duration_ms }}ms"
```

## Triggers

```toml
[on]
cron = "*/15 * * * *"                       # one expression
# cron = ["0 9 * * MON-FRI", "0 17 * * FRI"] # or several
```

Cron expressions use 5 fields (minute, hour, day of month, month, day of week). An optional 6th field at the start adds seconds (`*/10 * * * * *` runs every 10 seconds). Names (`MON-FRI`, `JAN`), `L`, `W`, `#` and shortcuts such as `@daily` and `@hourly` are supported. Times are in the machine's local time zone.

Triggers only take effect under [`miniflow serve`](cli.md#serve), which needs miniflow Pro. `miniflow run` ignores them.

## Steps

Each `[[steps]]` table is one step. A step has:

- an optional **`id`**: letters, digits and `_`, not starting with a digit, and unique in the whole file (nested steps included). Steps without an `id` get one automatically: `step1`, `step2`, ... at the top level, and names like `route_pro_1` inside blocks.
- **exactly one action** (`run`, `http`, `log`, `sleep`, `set`, `workflow`, `fail`, `stop`) **or one block** (`do`, `then`/`else`, `switch`/`when` with cases, `parallel`).
- any number of **options** (`if`, `needs`, `retry`, `timeout`, `for_each`, ...).

The options and actions are described in [Steps and actions](steps.md). Blocks are described in [Control flow](control-flow.md#branching).

## Step order

Three rules decide when a step starts:

1. **A step without `needs` waits for the step directly above it.** A workflow with no `needs` at all therefore runs strictly top to bottom.
2. **`needs` replaces rule 1.** `needs = ["a", "b"]` waits for `a` and `b` only. `needs = []` starts immediately. `needs = "a"` is shorthand for `["a"]`.
3. **A step waits for every step it references.** If a template or condition mentions `steps.build`, the step waits for `build`, whether or not `build` is listed in `needs`.

A step starts as soon as everything it waits for has finished, so independent steps run in parallel.

`needs` needs miniflow Pro (see [Free and Pro](plans.md)). On Free, rules 1 and 3 decide the order, so steps run top to bottom. To run steps at the same time on Free, use [`parallel` lanes](control-flow.md#parallel-lanes-and-races) or `for_each` with `concurrency`.

```toml
[[steps]]
id = "a"              # starts immediately (first step)
run = "..."

[[steps]]
id = "b"              # waits for a (rule 1)
run = "..."

[[steps]]
id = "c"
needs = []            # starts immediately, in parallel with a (rule 2)
run = "..."

[[steps]]
id = "d"              # waits for c (rule 1) and for a (rule 3)
log = "{{ steps.a.stdout }}"
```

`miniflow check` prints the resulting **stages**: groups of steps that can run together.

```text
  1. a, c
  2. b, d
```

**Cycles.** If the rules create a loop, `check` and `run` report a dependency cycle. A common cause is a step that references a step *below* it while also waiting for the step above it (rule 1). Add `needs` to say exactly what the step waits for.

**References are detected only in the dotted form `steps.<id>...`.** If you build a reference another way, for example `steps[name]`, add the dependency to `needs` yourself.

Steps inside blocks follow the same rules within their block. See [Control flow](control-flow.md#how-nested-steps-are-scoped) for how references across blocks work.

## Working directory

`run` steps execute in the **directory that contains the workflow file**, not the directory you run miniflow from. Relative paths in `dir` and in `workflow` (sub-workflow paths) are resolved from there too. This way a workflow behaves the same wherever it's started from, including under `serve`. `{{ workflow.dir }}` holds that directory.
