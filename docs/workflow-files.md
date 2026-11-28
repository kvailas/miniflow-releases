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
| `secrets` | list of strings | Environment variables that hold secrets, shown as `***`. See [Secrets](#secrets). |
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
password = { secret = true }                      # a secret: never shown or recorded
```

A table counts as a spec only if its keys are limited to `default`, `description`, `required` and `secret`. Any other table is treated as a default value, for example `cfg = { region = "eu" }`.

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

For tokens and passwords, see [Secrets](#secrets).

## Secrets

Tokens, passwords and keys shouldn't end up in the terminal, the run history or the web UI. Mark them as secrets, and miniflow replaces them with `***` everywhere it shows or keeps a run:
- the terminal, including the commands `-v` prints;
- the run history and `miniflow runs`;
- the web UI;
- the `--json` report and error messages.

Your scripts and templates still get the real values.

```toml
secrets = ["API_TOKEN"]          # environment variables that hold secrets

[inputs]
password = { secret = true }     # an input that is a secret

[[steps]]
id = "token"
secret = true                    # everything this step outputs is a secret
run = "op read op://deploy/api/token"
```

- **`secrets`** lists environment variables that hold secrets. Each comes from miniflow's own environment (`export API_TOKEN=...`) or from the workflow's `[env]`. A run doesn't start if one of them isn't set.
- **Secret inputs** are asked for when you run the workflow:
  - In a terminal, `miniflow run` asks for each secret input you didn't pass, and doesn't show what you type.
  - In the web UI, they're password fields.
  - A sub-workflow gets them through `with`.
  - `-i password=...` works too, but other programs on the machine can read a command line while it runs, and your shell keeps it in its history. In scripts and CI, list an environment variable in `secrets` instead.
  - They're never recorded: the history shows `***`, and **Run again** in the web UI asks for them again.
  - A secret input can't have a default, because a workflow file isn't a safe place for a secret.
  - A secret input is always text: `-i pin=975310` is the text `975310`, not a number. In a list or a table, every value is a secret.
- **Secret steps** fetch a secret: from a password manager, a vault, a login request. Only `run` and `http` steps can be secret.
  - Their output isn't shown at all; the step shows `output hidden (secret step)` instead. Its result shows only the exit code or the HTTP status.
  - Every text and number it outputs (stdout, stderr, JSON fields, a response's body and headers) is masked from then on.
  - Later steps read it as usual, for example `{{ steps.token.stdout }}`.
  - Keep secret steps small. Everything they output counts as a secret, so the same text is masked wherever else it appears too. A secret step that outputs more than 1000 values (texts, numbers, lines) fails.
  - A block that ends in a secret step (a `do` block, a branch, a lane) hides its result the same way, because a block's result is its last step's.

A secret shorter than 4 characters stops the run before any step starts. Masking it would garble the output, and it wouldn't be a real secret anyway. In a secret step's output, values shorter than 4 characters aren't masked elsewhere, but the step's own output still hides them.

**What's masked:**
- each secret as written, whether it's text or a number;
- each line of a multi-line secret (a PEM key, say);
- the secret as miniflow's filters write it: `urlencode`, `tojson`, `shquote` and `e`;
- the secret as JSON and URLs usually encode it elsewhere (`%2F` or `/`, `+` or `%20` for a space, `%2f` in lower case).

Only what a run shows is masked: output, errors, inputs, results and the commands quoted from the file. The names of steps, inputs and outputs are never changed.

A license key in the `MINIFLOW_LICENSE` environment variable is masked the same way, without being listed.

**Passing secrets to commands.** Don't write a secret into a `run` command (`{{ env.API_TOKEN }}`): while the step runs, other programs on the machine can read its command line, with `ps` for example. Pass it through the environment instead. `miniflow check` warns about commands that contain a secret.

```toml
secrets = ["API_TOKEN"]

[inputs]
password = { secret = true }

[[steps]]
# A secret environment variable is already in the step's environment.
run = 'curl -fsS -H "Authorization: Bearer $API_TOKEN" https://api.example.com/deploy'

[[steps]]
# A secret input, or a secret step's output: pass it in the step's env.
env = { PGPASSWORD = "{{ inputs.password }}" }
run = "psql -h db.example.com -U admin -c 'select 1'"
```

`http` steps don't start a process, so a secret can go straight into a header: `headers = { authorization = "Bearer {{ env.API_TOKEN }}" }`.

**What masking can't do.** Masking is a safety net, not a guarantee.
- A script that prints part of a secret, or changes it (base64-encodes it, say), can't be recognised. That's why a secret step's output isn't shown at all.
- A secret written into the workflow file isn't protected. The file is shown in the web UI and recorded with each run, so keep secrets in the environment.

**The run history is private.** Its folder and files can be read only by your account. An existing history folder is made private the next time a run is recorded.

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
