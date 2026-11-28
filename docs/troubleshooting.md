# Troubleshooting

Run `miniflow check <file>` first. It reports most problems without running anything.

## Errors from `check` and `run`

| Message | Cause and fix |
|---|---|
| `references unknown step 'x'` | A template, condition or `needs` names a step that doesn't exist. Check the spelling. Remember that steps without an `id` are named `step1`, `step2`, ... |
| `dependency cycle between steps: a, b` | The steps wait for each other. Usually a step references a step *below* it while also waiting for the step above it (steps without `needs` wait for the previous one). Add `needs` to the step to say exactly what it waits for. |
| `has no action` / `has multiple actions (run, log)` | Every step needs exactly one of `run`, `http`, `log`, `sleep`, `set`, `workflow`, `fail`, `stop`, or a block (`do`, `then`, `switch`, `when`, `parallel`). |
| `unknown field 'x', expected one of ...` | A typo in a key, or a key at the wrong level. A common case: keys written after a `[steps.http]` sub-table belong to that sub-table, not to the step. Put step options before sub-tables. |
| `invalid step id 'my-step'` | Ids may contain letters, digits and `_`, and must not start with a digit (`my_step`). |
| `duplicate step id 'x'` | Ids are unique across the whole file, including nested blocks. |
| `references itself (use output inside until)` | Inside `until`, read the current result as `output.<field>`, not `steps.<own id>`. |
| `references its enclosing step 'x'` | A nested step referenced the step that contains it. That step's output only exists once its block has finished. |
| `references its own nested step 'x'` | A block step's own options (`until`, `if`, ...) referenced a step inside it. Use `output`: a block's output is its last step's output. |
| `references 'x' in a different branch of 'y'` | Only one branch of `y` runs, so a step can't depend on a step in another branch. Move the shared step before `y`. |
| `references 'x' inside the for_each step 'y'` | Steps inside a `for_each` block belong to one iteration. Read their values through `steps.y.results`. |
| `env.X references steps.Y` | Workflow-level `[env]` is rendered before any step runs. Use a step-level `env` instead. |
| `when.x has no matching [[steps.case.x]] block` / `case 'x' has no condition in when` | Every `when` key needs a `case` with the same name, and the other way round. |
| `` `else` needs a `then` block `` / `` `then` needs an `if` condition `` / `` `case` and `default` blocks need a `switch` or `when` `` | A block is missing the key that selects it. |
| `invalid duration '5x'` | Use `ms`, `s`, `m`, `h` or `d`, e.g. `"500ms"`, `"1m30s"`, or a number of seconds. |
| `invalid cron '...'` | See [Triggers](workflow-files.md#triggers) for the supported syntax. |
| `missing required input 'x' (pass -i x=...)` | The input has no default. Pass it with `-i`, or in `with` when calling a sub-workflow. |
| `this workflow uses features of miniflow Pro: needs (step b)` | The workflow uses a feature that isn't in miniflow Free. Nothing ran. `miniflow check` lists them too. See [Free and Pro](plans.md) for what Free offers instead, such as `parallel` lanes in place of `needs`. |
| ``the web UI (`miniflow ui`) needs miniflow Pro`` | `miniflow ui` and `miniflow serve` need Pro. Run `miniflow license` to see your plan. |
| `workflow 'w' has no input 'x'` | A misspelled `-i` key, or an input the workflow doesn't declare in `[inputs]`. |
| `the secret X isn't set` | The workflow lists `X` in `secrets`, but it isn't in miniflow's environment or the workflow's `[env]`. Set it (`export X=...`) before running. Nothing ran. |
| `the secret X is shorter than 4 characters` / `the secret input 'x' is shorter than 4 characters` | Secrets that short can't be masked without garbling the output. Use the real secret. |
| `inputs.x is secret, so it can't have a default` | A secret doesn't belong in a workflow file. Remove the default and pass the value with `-i`, or list an environment variable in `secrets`. |
| `` `secret` only applies to `run` and `http` steps `` | Only the steps that bring data in can be secret. Values made from a secret are masked anyway. |
| `missing required input 'x', a secret` | Run `miniflow run` in a terminal and it asks for the secret without showing it. In scripts, list an environment variable in `secrets` instead, or pass `-i x=...` where a visible command line is acceptable. |
| `the secret input 'x' is empty` / `a part of the secret input 'x' is shorter than 4 characters` | Every value in a secret input must be at least 4 characters. Keep what isn't secret (a user name, a port) in a separate input. |
| `duration '...' is longer than a year` | A `sleep`, `timeout` or `retry.delay` is too long to wait for. If the value comes from a template, check what it rendered to. |

## Failures while running

| Message | Cause and fix |
|---|---|
| `undefined value` | A template used something that doesn't exist, often a misspelled input or a JSON field the response doesn't have. For optional data use `{{ x.field \| default('...') }}`, or check `x.field is defined`. |
| `shquote: the value is undefined` | The value passed to `shquote` doesn't exist (a misspelled name, a field an API didn't return). It's an error because an empty word could change what the command means: `rm -rf ''/cache` is `rm -rf /cache`. Give it a default: `{{ x \| default('...') \| shquote }}`. |
| `exit code N` | The command exited with a non-zero code. Its output is above the error line. With `-q`, the last 10 lines of stderr are added to the error. |
| `the redirect to https://... wasn't followed` | The server redirected the request to another site, and the request has headers or a body that would be sent there too. If that site may have them, add `redirects = "follow"` to the step's `http` table. See [Redirects](steps.md#redirects). |
| `nothing received for 10m00s` | The server accepted the request and then sent nothing. If it really needs longer, give the step a `timeout`: then only that limit applies. |
| `its output (stdout or stderr) is larger than 64 MB` / `the answer to GET ... is larger than 64 MB` | A step's output is kept in memory. Write large data to a file and pass the file's name on, or raise the limit with `MINIFLOW_MAX_OUTPUT_MB`. |
| `HTTP 404 from GET https://...` | The server answered with status 400 or above. Add `continue_on_error = true` to handle error responses yourself (`steps.x.status`, `steps.x.body`). |
| `` `until` condition not met `` | The last attempt's result didn't satisfy `until`. Increase `retry.times` or `retry.delay`, or print the result with a `log` step to see what came back. |
| `until: ...` | The `until` expression errored, often because `output.json` is missing while the service isn't ready yet. These attempts are retried too. |
| `timed out after 10.0s` | An attempt took longer than `timeout`. Its processes were killed. |
| `for_each must evaluate to a list` | The `for_each` template produced something else, often a string. Use a filter such as `lines` or `split(',')`, or `fromjson` for JSON text. |
| `cannot start 'bash' in ...` | The `shell` program doesn't exist, or `dir` points to a missing directory. |
| `invalid peer certificate` | HTTPS certificate verification failed. miniflow uses the operating system's trust store, so certificates trusted by your system (including corporate CAs) work. Check the URL, and whether a proxy intercepts TLS. |
| `sub-workflows nested more than 16 levels deep` | A workflow calls itself, directly or through others. |

## Unexpected behavior

**A step runs before the step it needs.** Dependencies are detected from references written as `steps.<id>...`. A reference built any other way, such as `steps[name]`, isn't detected. Add the step to `needs`.

**A step doesn't run in parallel.** Steps without `needs` wait for the step above them. Add `needs = []`, or list only what the step really waits for. `miniflow check` shows the resulting stages.

**A step hangs after its command has finished.** A background process started by the step still holds its output open. Redirect it: `./server > server.log 2>&1 &`.

**A command behaves differently than in my terminal.** Steps run in the workflow file's directory, with `sh -c` by default (not your login shell), and your shell profile isn't loaded. Set `shell = "bash -c"` (or `"zsh -c"`) and use absolute paths if needed.

**A value with spaces or quotes breaks the command.** Quote it with `| shquote`, or pass it through `env`. See [Shell safety](templates.md#shell-safety).

**`serve` didn't pick up a schedule change.** The file is reloaded before each run, but the schedule is read only when `serve` starts. Restart `serve`.

**Cancelling takes a while.** Running `run` steps get SIGTERM and up to `grace_period` (default 10 seconds) to exit, and cleanup steps then run to completion. A command that ignores SIGTERM is killed when the grace period ends. Lower `grace_period` for commands that don't need time to shut down, or press Ctrl-C a second time to stop at once.

**A script doesn't clean up when it's cancelled.** Trap the signal: `trap './cleanup.sh; exit 1' TERM`. The signal goes to every process the step started, so both the shell and its current command receive it. For cleanup that should happen however the run ends, use an `always` step instead.

**A run shows as `interrupted`.** The process running it stopped before the run finished and couldn't record that: it crashed, or was killed by `kill -9`, a reboot, or a service manager that didn't wait long enough for a graceful stop. Ctrl-C and SIGTERM are handled, and those runs are recorded as `cancelled`. The events of an interrupted run up to that point are still there: `miniflow runs <id>`.

**`miniflow: cannot record run history in ...`.** The history folder isn't writable. The run itself still works. Fix the permissions, choose another folder with `--history DIR` or `MINIFLOW_HISTORY`, or turn history off with `--no-history`.

**Runs don't show up in `miniflow runs`.** Each project has its own history (see [Run history](cli.md#run-history)). Run the command from the same project, or point both at the same folder with `MINIFLOW_HISTORY`.

## Secrets

| Symptom | Cause and fix |
|---|---|
| `***` where you didn't expect it | Some text there is also a secret. Everything a secret step outputs counts as a secret, so a word it printed (`Bearer`, `ok`) is masked elsewhere too. Keep secret steps small: have them print only the secret. |
| A secret shows in the output | It wasn't marked as one, or a script changed it before printing it (masking only recognises it as written, line by line, JSON-escaped or URL-encoded). See [Secrets](workflow-files.md#secrets). |
| `this secret step put out more than 1000 values, too many to hide` | A secret step should print the secret and little else. Fetch only the field you need (`op read`, `vault kv get -field=...`, `jq -r .token`), or split the work: one secret step for the secret, another step for the rest. |
| `check` warns that a step puts a secret in its command | Other programs can read a running command's line. Read the secret from the environment (`$API_TOKEN`), or pass it in the step's `env`. |

## The web UI

| Message or symptom | Cause and fix |
|---|---|
| `This page is no longer connected to miniflow` (in the browser), or `Open the link printed by miniflow ui` (from a script) | There's no valid access token: `miniflow ui` was restarted (every start creates a new token), the address was typed by hand, or the page was opened as `localhost` when the link says `127.0.0.1` (browsers keep the two apart). Open the link from the terminal. |
| The link opens in an editor instead of the browser (Linux) | `miniflow ui` opens a small private page that leads to the link, and your system opens `.html` files with an editor. Copy the link from the terminal into your browser, or start with `--no-open`. |
| `This miniflow UI only answers requests made to localhost` | The UI was reached through another name or address. Use the printed link. To use the UI from another machine, see [Access](ui.md#access). |
| `cannot listen on 127.0.0.1:4800: ...` | The port can't be used. Without `--port`, the next free port is chosen automatically, so this usually means `--port` names a port that's taken, or the environment doesn't allow listening on local ports (some sandboxes). |
| A workflow isn't listed | The UI lists `.toml` and `.json` files that have a `steps` list, in the paths it was started with. Hidden folders, `target` and `node_modules` are skipped, and so are files larger than 1 MB. Pass the file or folder to `miniflow ui`, or add it on the Workflows page. |
| A run shows `running elsewhere` and has no Cancel button | It was started by another process (`miniflow run` in a terminal, or `serve`). Stop it there, with Ctrl-C. |
| The page says `connection lost, retrying…` | `miniflow ui` was stopped. Runs it had started were cancelled gracefully. Start it again and open the new link. |
| An old run has no graph | It was recorded by a version that didn't store the workflow's outline with the run. Its log is still shown. |
