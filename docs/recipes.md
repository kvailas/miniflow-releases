# Recipes

Short, complete patterns you can copy. Each one can be checked with `miniflow check`.

- [Wait for a service to become healthy](#wait-for-a-service-to-become-healthy)
- [Run a step for every line of a command's output](#run-a-step-for-every-line-of-a-commands-output)
- [Clean up and alert, even on failure](#clean-up-and-alert-even-on-failure)
- [Deploy only when tests pass](#deploy-only-when-tests-pass)
- [Rolling deploy, a few hosts at a time](#rolling-deploy-a-few-hosts-at-a-time)
- [Page through an API](#page-through-an-api)
- [Use the fastest of several sources](#use-the-fastest-of-several-sources)
- [Pass structured data to a script](#pass-structured-data-to-a-script)
- [Inline Python (or any interpreter)](#inline-python-or-any-interpreter)
- [Skip the rest when there's nothing to do](#skip-the-rest-when-theres-nothing-to-do)
- [Reusable building blocks](#reusable-building-blocks)
- [Nightly job](#nightly-job)
- [Use miniflow in CI](#use-miniflow-in-ci)

## Wait for a service to become healthy

```toml
[[steps]]
id = "start"
run = "docker compose up -d"

[[steps]]
id = "healthy"
http = "http://localhost:8080/health"
retry = { times = 30, delay = "2s" }
timeout = "5s"
until = "output.json.status == 'ok'"
```

Connection errors, error statuses and an unmet `until` all count as failed attempts, so this keeps polling for up to a minute.

## Run a step for every line of a command's output

```toml
[[steps]]
id = "files"
run = "git diff --name-only HEAD~1 -- '*.md'"

[[steps]]
id = "lint"
if = "steps.files.stdout != ''"
for_each = "{{ steps.files.stdout | lines }}"
concurrency = 4
run = "markdownlint {{ item | shquote }}"
```

## Clean up and alert, even on failure

```toml
[[steps]]
id = "tmp"
run = "mktemp -d"

[[steps]]
id = "work"
run = "./process.sh --workdir {{ steps.tmp.stdout }}"

[[steps]]
id = "cleanup"
always = true
run = "rm -rf {{ steps.tmp.stdout | shquote }}"

[[steps]]
always = true
if = "steps.work.outcome == 'failure'"
http = { url = "{{ env.SLACK_WEBHOOK }}", method = "POST", json = { text = "process failed: {{ steps.work.error }}" } }
```

## Deploy only when tests pass

```toml
[[steps]]
id = "tests"
run = "cargo test"
continue_on_error = true        # record the failure, decide below

[[steps]]
id = "gate"
if = "steps.tests.outcome == 'success'"
  [[steps.then]]
  run = "./deploy.sh"
  [[steps.else]]
  fail = "tests failed (exit {{ steps.tests.code }}), not deploying"
```

## Rolling deploy, a few hosts at a time

```toml
[inputs]
hosts = ["web-1", "web-2", "web-3", "web-4"]

[[steps]]
id = "rollout"
for_each = "{{ inputs.hosts }}"
concurrency = 2
  [[steps.do]]
  run = "./lb.sh drain {{ item }}"
  [[steps.do]]
  run = "./deploy.sh {{ item }}"
  [[steps.do]]
  http = "http://{{ item }}:8080/health"
  retry = { times = 10, delay = "3s" }
  [[steps.do]]
  run = "./lb.sh enable {{ item }}"
```

If a host fails, no new hosts start, and the hosts already in progress finish.

## Page through an API

Repeat a block until the API reports no next page, collecting results in a file:

```toml
[env]
OUT = "{{ env.TMPDIR | default('/tmp') }}/items.jsonl"

[[steps]]
run = 'rm -f "$OUT"; echo 1 > "$OUT.page"'

[[steps]]
id = "pages"
retry = { times = 100, delay = "200ms" }
until = "output.done"
  [[steps.do]]
  id = "page"
  run = 'curl -sf "https://api.example.com/items?page=$(cat "$OUT.page")"'
  [[steps.do]]
  id = "save"
  stdin = "{{ steps.page.json | tojson }}"
  run = '''jq -c '.items[]' >> "$OUT"; echo $(( $(cat "$OUT.page") + 1 )) > "$OUT.page"'''
  [[steps.do]]
  set = { done = "{{ steps.page.json.next is none }}" }
```

## Use the fastest of several sources

```toml
[[steps]]
id = "download"
race = true
timeout = "30s"
  [[steps.parallel.eu]]
  run = "curl -sfO https://eu.mirror.example.com/release.tar.gz && echo eu"
  [[steps.parallel.us]]
  run = "curl -sfO https://us.mirror.example.com/release.tar.gz && echo us"

[[steps]]
log = "downloaded from {{ steps.download.winner }}"
```

The slower download is cancelled as soon as one finishes successfully.

## Pass structured data to a script

```toml
[[steps]]
id = "users"
http = "https://api.example.com/users"

[[steps]]
stdin = "{{ steps.users.json | tojson }}"
run = "./import-users.py"           # reads JSON from stdin
```

`stdin` avoids quoting problems and command-line length limits.

## Inline Python (or any interpreter)

```toml
[[steps]]
id = "stats"
shell = "python3 -c"
run = '''
import json, statistics
data = [3, 1, 4, 1, 5, 9, 2, 6]
print(json.dumps({"mean": statistics.mean(data), "max": max(data)}))
'''

[[steps]]
log = "mean {{ steps.stats.json.mean }}, max {{ steps.stats.json.max }}"
```

The same works with `node -e`, `ruby -e`, `bash -c`, and so on.

## Skip the rest when there's nothing to do

```toml
[[steps]]
id = "changes"
run = "git fetch -q && git log --oneline HEAD..origin/main"

[[steps]]
if = "steps.changes.stdout == ''"
stop = "already up to date"

[[steps]]
run = "git pull && ./rebuild.sh"
```

The run ends successfully, with the stop reason in the report.

## Reusable building blocks (Pro)

Put shared logic in a workflow with inputs and outputs:

```toml
# lib/notify.toml
[inputs]
text = { required = true }

[[steps]]
id = "post"
http = { url = "{{ env.SLACK_WEBHOOK }}", method = "POST", json = { text = "{{ inputs.text }}" } }

[outputs]
status = "{{ steps.post.status }}"
```

and call it from other workflows:

```toml
[[steps]]
workflow = "lib/notify.toml"
with = { text = "backup finished" }
```

## Nightly job (Pro)

```toml
name = "backup"

[on]
cron = "30 2 * * *"           # 02:30 every night

[[steps]]
id = "dump"
run = "pg_dump mydb | gzip > backup-$(date +%F).sql.gz && echo backup-$(date +%F).sql.gz"
timeout = "30m"

[[steps]]
run = "aws s3 cp {{ steps.dump.stdout }} s3://backups/"
retry = { times = 3, delay = "1m" }
```

```console
$ miniflow serve flows/
```

## Use a token from a password manager

Fetch the token in a secret step, then pass it to the step that needs it through its environment. The token never shows in the terminal, the history or the web UI.

```toml
[[steps]]
id = "token"
secret = true
run = "op read op://deploy/api/token"     # 1Password; or: vault kv get -field=token secret/deploy

[[steps]]
env = { API_TOKEN = "{{ steps.token.stdout }}" }
run = 'curl -fsS -H "Authorization: Bearer $API_TOKEN" https://api.example.com/deploy'
```

When the token is already in the environment (`export API_TOKEN=...`, or a CI secret), list it instead: `secrets = ["API_TOKEN"]`. See [Secrets](workflow-files.md#secrets).

## Use miniflow in CI

```yaml
# .github/workflows/ci.yml (excerpt)
- run: miniflow check flows/*.toml
- run: miniflow -q --no-color run flows/release.toml -i version=${{ github.ref_name }} --json > report.json
```

`check` exits with 2 on invalid files and `run` exits with 1 on failure, so the CI job fails as it should. The JSON report can be kept as a build artifact.
