# Steps and actions

A step is one `[[steps]]` table. It has exactly one **action** (or one [block](control-flow.md#branching)) plus any number of **options**.

## Step options

| Option | Value | Description |
|---|---|---|
| `id` | identifier | Name used to reference the step (`steps.<id>`). Default: `step<N>`. |
| `needs` | list of ids, or one id | Steps to wait for. See [Step order](workflow-files.md#step-order). Pro. |
| `if` | expression | Skip the step when false. See [Conditions](control-flow.md#conditions). |
| `for_each` | list, or template | Run the action once per item. See [for_each](control-flow.md#fan-out-with-for_each). |
| `concurrency` | integer | Maximum number of `for_each` items running at once. Default 1. |
| `retry` | `N` or `{ times, delay, backoff }` | Retry a failed attempt. See [Retries](control-flow.md#retries-timeouts-and-polling). |
| `timeout` | duration | Time limit for each attempt. |
| `until` | expression | Condition checked against `output` after each attempt; if false, the attempt fails. |
| `continue_on_error` | boolean | Record a failure without stopping the workflow. |
| `always` | boolean | Cleanup step: runs even after an earlier step failed, the run was stopped, or the run is being cancelled (and a graceful cancel doesn't interrupt it). |
| `env` | table | Extra environment variables for this step and its nested steps. |
| `secret` | boolean | `run` and `http` steps: everything the step outputs is a secret. Its output isn't shown, and its values show as `***` everywhere. See [Secrets](workflow-files.md#secrets). |

**Durations** are written like `"500ms"`, `"2s"`, `"1.5m"`, `"1h30m"` or `"1d"`, or as a number of seconds (`timeout = 30`).

## What a finished step exposes

Later steps read a finished step through `steps.<id>`. That holds the action's output fields (listed per action below) plus:

| Field | Description |
|---|---|
| `outcome` | `"success"`, `"failure"` or `"skipped"` |
| `error` | Error message, when the step failed |
| `reason` | Why the step was skipped, when it was skipped |
| `duration_ms` | How long the step took (not set for skipped steps) |
| `attempts` | Number of attempts, when the step was retried |

When an action fails, its output is still recorded. For example, a failed `run` step still has `stdout`, `stderr` and `code`, and a failed `http` step still has `status` and `body`.

---

## Actions

### run: shell commands

```toml
[[steps]]
id = "build"
run = "cargo build --release"
```

| Option | Description |
|---|---|
| `run` | The script (a template). Multi-line strings (`'''...'''`) are fine. |
| `shell` | Overrides the workflow's `shell` for this step. |
| `dir` | Working directory, relative to the workflow file's directory. |
| `stdin` | Text (a template) written to the process's standard input. |

**Output**

| Field | Description |
|---|---|
| `stdout` | Standard output, with trailing whitespace trimmed |
| `stderr` | Standard error, with trailing whitespace trimmed |
| `code` | Exit code (`-1` if the process was killed by a signal) |
| `json` | `stdout` parsed as JSON. Only set when stdout is a JSON object or array. |

The step **fails** when the exit code isn't 0.

**How the command is started.** The `shell` value is split on spaces and the script is appended as the last argument. The default `sh -c` runs the script with `sh -c "<script>"`. Any interpreter that takes code as an argument works:

```toml
[[steps]]
shell = "python3 -c"
run = '''
import json, platform
print(json.dumps({"python": platform.python_version()}))
'''
# → steps.<id>.json.python
```

Use `shell = "bash -eo pipefail -c"` (per step or at the top of the file) to stop a script at its first failing command.

**Returning structured data.** Print JSON and read it through `json`:

```toml
[[steps]]
id = "meta"
run = '''echo "{\"version\": \"$(git describe --tags)\", \"dirty\": $(git diff --quiet && echo false || echo true)}"'''

[[steps]]
if = "not steps.meta.json.dirty"
log = "releasing {{ steps.meta.json.version }}"
```

**Passing data in.** For anything more than a word, pass it on standard input or in an environment variable instead of pasting it into the command:

```toml
[[steps]]
stdin = "{{ steps.fetch.json | tojson }}"
run = "jq '.items | length'"
```

**Processes.** Output is shown live (prefixed with the step id) and captured at the same time. Each `run` step gets its own process group, which is how miniflow stops everything a script started. When the step's `timeout` expires or the run is cancelled, the group gets SIGTERM and up to `grace_period` to exit, then SIGKILL (see [Cancelling a run](control-flow.md#cancelling-a-run)). When a `race` is lost or a run is force-stopped, the group is killed at once. Background processes that a *successful* step leaves running are not killed. Redirect their output (`> /dev/null 2>&1 &`), or miniflow waits for them to close it.

### http: HTTP requests

```toml
[[steps]]
http = "https://api.github.com/repos/rust-lang/rust"      # GET shorthand

[[steps]]
http = { url = "https://api.example.com/items", method = "POST", headers = { authorization = "Bearer {{ env.TOKEN }}" }, json = { name = "{{ inputs.name }}", tags = "{{ inputs.tags }}" } }
```

| Option | Description |
|---|---|
| `url` | Request URL (a template) |
| `method` | `GET` (default), `POST`, `PUT`, `PATCH`, `DELETE`, ... |
| `headers` | Table of header values (templates) |
| `json` | Request body as a JSON value (templates inside keep their types). Sets `content-type: application/json` unless you set it yourself. |
| `body` | Raw request body (a template). Ignored when `json` is set. |
| `redirects` | What to do when the server redirects: `"auto"` (default), `"follow"` or `"none"`. See [Redirects](#redirects). |

**Output**

| Field | Description |
|---|---|
| `status` | HTTP status code |
| `ok` | `true` for 2xx |
| `body` | Response body as text |
| `json` | Response body parsed as JSON, when it's a JSON object or array |
| `headers` | Response headers (lower-case names) |

The step **fails** on status 400 or above, and on connection errors. To inspect error responses instead of failing, add `continue_on_error = true` and check `steps.<id>.status`.

**Time limits.** Connecting times out after 30 seconds. After that, a step without a `timeout` fails when nothing arrives for 10 minutes. With a `timeout`, only the `timeout` counts: it limits the whole request.

**Size limit.** A response larger than 64 MB fails the step, and so does a `run` step that puts out more than that on stdout or stderr: everything a step outputs is kept in memory for the steps after it. Write large data to a file instead (`curl -o`, a redirect in the script) and pass the file's name on. `MINIFLOW_MAX_OUTPUT_MB` changes the limit.

#### Redirects

By default (`redirects = "auto"`), redirects are followed, up to 10 in a row, with one exception that protects your credentials. When the request has a body, or a header other than the plain ones (`accept`, `content-type`, `user-agent` and the like), a redirect to **another site** isn't followed: the step fails and names the site. Otherwise an API key in a header, or the data you post, would be sent to a server you didn't choose.

- "Another site" means another host or port. `http` to `https` on the same host counts as the same site.
- `redirects = "follow"` follows every redirect and sends the headers and the body along. Use it when you know where the redirect leads, for example a download that an API hands over to its storage service.
- `redirects = "none"` follows none: the step succeeds with the redirect itself (`status` 301, 302, 307..., and `headers.location`).

miniflow never sends a `Referer` header, so the address of one request (and a token in its query) isn't passed on to the next site.

Long tables are easier to read written out in full:

```toml
[[steps]]
id = "create"
retry = { times = 3, delay = "1s", backoff = 2 }

  [steps.http]
  url = "https://api.example.com/items"
  method = "POST"
  json = { name = "{{ inputs.name }}" }

  [steps.http.headers]
  authorization = "Bearer {{ env.TOKEN }}"
```

### log: print a message

```toml
[[steps]]
log = "deployed {{ steps.build.json.version }} to {{ inputs.target }}"
```

Output: `message`. Messages are printed even in quiet mode (`-q`). Each line is prefixed with the step id.

### sleep: wait

```toml
[[steps]]
sleep = "30s"            # or a number of seconds, or a template: "{{ inputs.delay }}"
```

No output fields.

### set: compute values

`set` evaluates a table of values. It's useful for naming intermediate results and for giving every branch of a `switch` the same output fields.

```toml
[[steps]]
id = "cfg"
set = { tag = "v{{ inputs.version }}", replicas = "{{ inputs.replicas * 2 }}", hosts = "{{ steps.list.stdout | lines }}" }
# → steps.cfg.tag (string), steps.cfg.replicas (number), steps.cfg.hosts (list)
```

Output: the keys of the table.

### workflow: call another workflow (Pro)

```toml
[[steps]]
id = "build"
workflow = "lib/build.toml"           # relative to this file's directory
with = { target = "linux", tag = "{{ steps.cfg.tag }}" }
# → steps.build.<output name> for each of lib/build.toml's [outputs]
```

| Option | Description |
|---|---|
| `workflow` | Path to the workflow file (a template) |
| `with` | Inputs for that workflow (templates keep their types) |

`workflow` steps need miniflow Pro (see [Free and Pro](plans.md)).

Output: the called workflow's `[outputs]`. The step fails if the called workflow fails. The called workflow runs with its own inputs, env and step ids, so ids don't clash with the caller's, and its steps' output lines are prefixed with the calling step's id (`build/compile │ ...`). Calls can nest up to 16 levels deep.

### fail: stop with an error

```toml
[[steps]]
if = "steps.tests.code != 0"
fail = "tests failed with code {{ steps.tests.code }}"
```

The step fails with the rendered message, which then fails the workflow like any other failure.

### stop: end the run successfully

```toml
[[steps]]
if = "steps.changes.stdout == ''"
stop = "nothing changed"
```

No new steps start after a `stop` step finishes, except `always` steps. Steps already running finish. The run **succeeds**, and the report includes `stopped` with the reason. Output: `reason`.

### Blocks

Instead of an action, a step can contain nested steps: `do`, `if`/`then`/`else`, `switch`, `when`, or `parallel`. See [Control flow](control-flow.md#branching).
