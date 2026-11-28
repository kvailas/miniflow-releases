# Control flow

- [Conditions](#conditions)
- [When steps fail](#when-steps-fail)
- [Cancelling a run](#cancelling-a-run)
- [Retries, timeouts and polling](#retries-timeouts-and-polling)
- [Fan-out with for_each](#fan-out-with-for_each)
- [Branching](#branching): `if`/`else`, `switch`, `when`
- [Parallel lanes and races](#parallel-lanes-and-races)
- [Grouping steps with do](#grouping-steps-with-do)
- [Ending a run early](#ending-a-run-early)
- [How nested steps are scoped](#how-nested-steps-are-scoped)
- [Sub-workflows](#sub-workflows) (Pro)

## Conditions

`if` skips a step when its expression is false:

```toml
[[steps]]
id = "notify"
if = "inputs.target == 'prod' and steps.deploy.outcome == 'success'"
http = { url = "https://hooks.slack.com/...", method = "POST", json = { text = "deployed" } }
```

A skipped step has `outcome = "skipped"`. Steps after it still run: being skipped doesn't block the steps that wait for it.

## When steps fail

A step fails when its action fails (non-zero exit code, HTTP status ≥ 400, `fail`, a template error, a timeout, ...) and its retries, if any, are used up. Then:

- **No new steps start** in the run. They're reported as skipped ("an earlier step failed").
- **Steps already running finish.** miniflow doesn't kill a deploy halfway through because an unrelated step failed.
- **`always = true` steps still run** once the steps they wait for have finished.
- The run **fails** and `miniflow run` exits with code 1.

Use `always` steps for cleanup and alerts, and check what happened with `outcome`:

```toml
[[steps]]
id = "deploy"
run = "./deploy.sh"

[[steps]]
id = "alert"
always = true
if = "steps.deploy.outcome == 'failure'"
log = "deploy failed: {{ steps.deploy.error }}"

[[steps]]
id = "cleanup"
always = true
needs = ["deploy"]
run = "rm -rf ./tmp-build"
```

**`continue_on_error = true`** marks a failure as acceptable: the step's outcome is `failure`, but the run carries on and can still succeed.

```toml
[[steps]]
id = "lint"
run = "cargo clippy -- -D warnings"
continue_on_error = true

[[steps]]
log = "lint {{ steps.lint.outcome }}"
```

Cleanup steps can check how the run is going through `run.failed` (some step has failed) and `run.cancelled`:

```toml
[[steps]]
always = true
if = "run.failed or run.cancelled"
run = "./rollback.sh"
```

## Cancelling a run

A run is cancelled by Ctrl-C or SIGTERM on `miniflow run`, by stopping `miniflow serve`, or with **Cancel** in the [web UI](ui.md#running-a-workflow). Cancelling is graceful:

1. **No new steps start**, except `always` steps. Skipped steps get the reason "run cancelled".
2. **Running `run` steps get SIGTERM**, sent to every process the step started, and up to the workflow's [`grace_period`](workflow-files.md#top-level-keys) (default 10 seconds) to exit. Processes still running after that are killed with SIGKILL. Other running steps (`http`, `sleep`, waits between retries) stop at once.
3. **Cleanup (`always`) steps run** as usual, and a cancel doesn't interrupt them. `run.cancelled` is true inside them.
4. The run finishes with status **`cancelled`**, and `miniflow run` exits with code 130.

A **second** Ctrl-C (or **Stop now** in the web UI) stops everything immediately: processes are killed, and cleanup steps that haven't finished are cancelled too.

```text
▶ deploy
upload │ uploading
! cancelling: running steps are asked to stop, cleanup (always) steps still run — press Ctrl-C again to stop immediately
upload │ got SIGTERM, flushing
⊘ upload cancelled (stopped with SIGTERM)
○ verify skipped: run cancelled
cleanup │ cleanup (cancelled=true)
✓ cleanup 10ms
⊘ deploy was cancelled in 613ms · 1 skipped, 1 cancelled
```

To let a script clean up after itself when it's stopped, trap the signal:

```toml
[[steps]]
id = "upload"
run = "trap 'echo got SIGTERM, flushing; ./flush.sh; exit 1' TERM; ./upload.sh"
```

A step's `timeout` stops it the same way: SIGTERM, then SIGKILL after `grace_period`. The error then reads `timed out after 30s (stopped with SIGTERM)`, or `(killed after the 10s grace period)`.

## Retries, timeouts and polling

```toml
[[steps]]
http = "https://api.example.com/health"
retry = { times = 5, delay = "2s", backoff = 2 }   # waits 2s, 4s, 8s, 16s, 32s between attempts
timeout = "10s"                                    # per attempt
```

| Option | Meaning |
|---|---|
| `retry = 3` | Up to 3 retries after the first attempt (4 attempts in total), 1 second apart |
| `retry = { times, delay, backoff }` | `delay` (default `1s`) is the first wait, and each later wait is multiplied by `backoff` (default 1, must be ≥ 1) |
| `timeout` | Limit for **each attempt**. When it expires, the attempt fails. A `run` step's processes get SIGTERM and `grace_period` to exit before they're killed. |
| `until` | Expression checked after each attempt, with the attempt's result available as `output`. If it's false, the attempt counts as failed. |

`retry` + `until` makes a **polling loop**: keep checking until something is true.

```toml
[[steps]]
id = "wait_ready"
http = "https://api.example.com/jobs/{{ steps.submit.json.id }}"
retry = { times = 60, delay = "5s" }
until = "output.json.state == 'done'"
```

If `until` itself errors (for example because `output.json` doesn't exist yet), the attempt fails and is retried as well. Retry messages show progress: `↻ wait_ready attempt 3/61: until condition not met — retrying in 5.0s`.

## Fan-out with for_each

`for_each` runs a step's action once per item:

```toml
[[steps]]
id = "ping"
for_each = ["web-1", "web-2", "web-3"]   # or a template: "{{ inputs.hosts }}"
concurrency = 3                           # default 1: one item at a time
run = "ping -c1 {{ item }}.internal"
```

- `item` is the current element and `index` its position (from 0).
- The template must evaluate to a list. A map works too: each item is then `{ key, value }`.
- Items start in order. With `concurrency = N`, up to N items run at the same time.
- `retry`, `timeout` and `until` apply to **each item**.
- When an item fails, no new items start (unless the step has `continue_on_error`). Items already running finish, and the step fails with "N of M items failed".

The step's output is `results`, a list with one entry per item. Each entry holds `item`, `outcome`, `error` (if it failed) and the action's output fields:

```toml
[[steps]]
log = "{{ steps.ping.results | selectattr('outcome', 'eq', 'success') | map(attribute='item') | join(', ') }} are up"
```

To run **several steps per item**, use `for_each` on a [`do` block](#grouping-steps-with-do).

## Branching

A step can contain nested steps, a **block**, instead of an action. Blocks are written as nested TOML tables under the step: `[[steps.then]]`, `[[steps.case.<name>]]`, and so on. Indenting them is optional but makes the structure easier to read.

### if / then / else

```toml
[[steps]]
id = "gate"
if = "steps.tests.code == 0"
  [[steps.then]]
  run = "./deploy.sh"
  [[steps.then]]
  log = "deployed"
  [[steps.else]]
  fail = "tests failed, not deploying"
```

Without `else`, `if` + `then` is a conditional block: when the condition is false, the whole step is skipped.

### switch: choose by value

```toml
[[steps]]
id = "plan"
switch = "inputs.plan"           # an expression
  [[steps.case.pro]]
  set = { seats = 25 }
  [[steps.case.team]]
  set = { seats = 10 }
  [[steps.default]]              # optional: runs when no case matches
  set = { seats = 1 }
```

The case whose name equals the value runs. Numbers and booleans match their text form (`case.1`, `case.true`). With no match and no `default`, nothing runs and the step still succeeds, with `branch` set to none.

### when: first true condition

```toml
[[steps]]
id = "lead"
when = { hot = "inputs.score >= 80", warm = "inputs.score >= 50" }
  [[steps.case.hot]]
  run = "./alert-sales.sh"
  [[steps.case.warm]]
  run = "./add-to-nurture.sh"
  [[steps.default]]
  log = "cold lead"
```

Conditions are checked **in the order they're written**, and the first true one wins. Every `when` key needs a matching `case`, and every `case` needs a `when` key.

### What a branching step outputs

| Field | Description |
|---|---|
| `branch` | The branch that ran: `then`/`else`, the case name, `default`, or none |
| *(other fields)* | The output of the **last step** of the branch that ran |

So, if every branch ends with a `set` producing the same keys, later steps can read the result without knowing which branch ran:

```toml
[[steps]]
log = "{{ steps.plan.branch }} plan with {{ steps.plan.seats }} seats"
```

Steps in branches that didn't run are reported as skipped, with the reason "branch not taken". The terminal shows the decision as `⑂ plan → pro`.

## Parallel lanes and races

`parallel` runs several named lanes at the same time. Each lane is a list of steps that runs top to bottom.

```toml
[[steps]]
id = "notify"
  [[steps.parallel.slack]]
  http = { url = "https://hooks.slack.com/...", method = "POST", json = { text = "done" } }
  [[steps.parallel.email]]
  run = "./send-mail.sh"
  [[steps.parallel.email]]
  log = "mail sent"
```

- The step finishes when **every lane** has finished. It fails if any lane failed, after all lanes are done.
- Output: one entry per lane, holding that lane's last step's output, e.g. `steps.notify.slack.status`.

With **`race = true`**, the first lane to *succeed* wins, and the other lanes are cancelled at once, including their running processes:

```toml
[[steps]]
id = "fetch"
race = true
  [[steps.parallel.primary]]
  run = "curl -sf https://primary.example.com/data.json"
  [[steps.parallel.mirror]]
  run = "curl -sf https://mirror.example.com/data.json"
# → steps.fetch.winner ("primary" or "mirror") and the winner's output, e.g. steps.fetch.json
```

Failed lanes don't end the race; the step fails only if every lane fails. Steps that were still running in the other lanes are reported as cancelled (`⊘ fetch/mirror/run cancelled: another lane finished first`), which doesn't affect the run's result.

## Grouping steps with do

`do` groups steps so that a step option applies to the whole group:

```toml
# several steps per item
[[steps]]
id = "rollout"
for_each = "{{ inputs.hosts }}"
concurrency = 2
  [[steps.do]]
  id = "drain"
  run = "./drain {{ item }}"
  [[steps.do]]
  run = "./deploy {{ item }}"
  [[steps.do]]
  set = { host = "{{ item }}", drained_at = "{{ steps.drain.stdout }}" }
# → steps.rollout.results[i].host, .drained_at
```

```toml
# a loop over several steps: repeat the whole block until the condition holds
[[steps]]
id = "warmup"
retry = { times = 10, delay = "1s" }
until = "output.ready"
  [[steps.do]]
  id = "probe"
  run = "curl -s localhost:8080/ready"
  [[steps.do]]
  set = { ready = "{{ steps.probe.stdout == 'yes' }}" }
```

```toml
# one time limit for a whole sequence
[[steps]]
timeout = "5m"
  [[steps.do]]
  run = "./migrate.sh"
  [[steps.do]]
  run = "./verify.sh"
```

A `do` step's output is its last step's output.

## Ending a run early

| Action | Effect |
|---|---|
| `fail = "message"` | The step fails with the message, and the run fails like it would for any other failure. |
| `stop = "reason"` | No new steps start except `always` ones. The run **succeeds** and the report includes `stopped`. |

```toml
[[steps]]
id = "changes"
run = "git diff --name-only HEAD~1"

[[steps]]
if = "steps.changes.stdout == ''"
stop = "no changes since the last commit"
```

## How nested steps are scoped

- **Step ids are unique across the whole file.** Nested steps without an `id` get one from their position, such as `plan_pro_1` or `rollout_2`. In the terminal, unnamed nested steps are labeled by their action instead: `plan/pro/set`.
- **Inside a block**, a step can use the outputs of its siblings that finished before it, and of any step that finished before the block started.
- **Outside a block**, later steps can use nested steps' outputs (`steps.provision.stdout`). A reference to a nested step makes the referencing step wait for the whole block.
- **Not allowed** (reported by `check`):
  - a step referencing the step that contains it (that step hasn't finished yet);
  - referencing a step in a different branch of the same `switch` or `if`;
  - referencing a step inside a `for_each` block from outside it. Those steps belong to one iteration; read their values through `results`.
- Inside `until`, use `output` to read the block's result rather than referencing the block's own nested steps.

## Sub-workflows

A step can run another workflow file, passing inputs through `with` and receiving its `[outputs]`. Sub-workflows need miniflow Pro (see [Free and Pro](plans.md)).

```toml
# lib/build.toml
[inputs]
target = { required = true }

[[steps]]
id = "compile"
run = "cargo build --release --target {{ inputs.target }}"

[outputs]
artifact = "target/{{ inputs.target }}/release/app"
```

```toml
# release.toml
[[steps]]
id = "build"
for_each = ["x86_64-unknown-linux-gnu", "aarch64-apple-darwin"]
concurrency = 2
workflow = "lib/build.toml"
with = { target = "{{ item }}" }

[[steps]]
log = "{{ steps.build.results | map(attribute='artifact') | join(', ') }}"
```

A sub-workflow is a separate run: it has its own inputs, env and step ids, and a `stop` inside it only ends that sub-workflow. Use sub-workflows for logic you reuse in several places, and `do` blocks for structure within one file.
