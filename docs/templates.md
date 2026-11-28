# Templates and expressions

miniflow uses [minijinja](https://docs.rs/minijinja), an implementation of the Jinja2 template language. Two forms appear in workflow files:

- **Templates**, in action fields such as `run`, `log`, `url`, `set` values, `env` values and `with` values. Text with `{{ expression }}` and `{% tag %}` parts:

  ```toml
  run = "deploy --env {{ inputs.target }} --version {{ steps.build.json.version }}"
  ```

- **Expressions**, in `if`, `until`, `switch` and the values of `when`. A bare expression, optionally wrapped in `{{ }}`:

  ```toml
  if = "steps.tests.code == 0 and inputs.target != 'prod'"
  ```

Template syntax is checked by `miniflow check`, so a missing `}}` is reported before anything runs.

## Available variables

| Variable | Contents |
|---|---|
| `inputs.<name>` | Workflow inputs |
| `env.<NAME>` | Environment: miniflow's own environment, workflow `[env]`, and step `env` |
| `steps.<id>.<field>` | Output of a finished step (see [what a step exposes](steps.md#what-a-finished-step-exposes)) |
| `item`, `index` | Current element and its position (from 0), inside `for_each` |
| `output` | Output of the current attempt, inside `until` |
| `workflow.name`, `workflow.dir`, `workflow.file` | The workflow's name, directory and file path |
| `run.id`, `run.trigger` | This run's id (as in the run history) and what started it: `cli`, `ui`, `schedule` or `library` |
| `run.failed`, `run.cancelled` | Whether a step has failed (without `continue_on_error`), and whether the run is being cancelled. Mostly for cleanup steps. |

A step that references `steps.<id>` automatically waits for that step. See [Step order](workflow-files.md#step-order).

## Typed values

Rendering a template normally produces a string. When a value is **exactly one expression**, `"{{ ... }}"` and nothing else, miniflow keeps the expression's type instead:

```toml
set = { n = "{{ inputs.count * 2 }}" }          # number
set = { hosts = "{{ steps.list.stdout | lines }}" }  # list
set = { label = "count: {{ inputs.count }}" }   # string (text around the expression)
```

This applies wherever a value can be structured: `set`, `for_each`, `with`, `http.json` and `[outputs]`. It's what lets you pass lists and objects between steps without converting them to text.

## How values are printed

When a value is inserted into text:

| Value | Printed as |
|---|---|
| string | as-is |
| number | `42`, `1.5` |
| boolean | `true` / `false` |
| null | nothing (empty) |
| list, map | compact JSON: `["a","b"]`, `{"k":1}` |

This makes `--flag={{ inputs.enabled }}` produce `--flag=true`, and lists printed into a command are valid JSON.

## Missing values

Referencing a variable or step that doesn't exist is an error, so typos fail loudly:

- `{{ steps.biuld.stdout }}` → `check` reports `references unknown step 'biuld'`.
- `{{ inputs.nmae }}` → the step fails with `undefined value`.

For data that may legitimately be missing, such as an optional JSON field:

```toml
log = "{{ steps.api.json.next_page | default('none') }}"
if  = "steps.api.json.next_page is defined"
```

A missing key on an object that exists is treated as false in `if`, so `if = "steps.api.json.next_page"` also works.

## Filters and tests

All of minijinja's [built-in filters](https://docs.rs/minijinja/latest/minijinja/filters/index.html) are available. Some useful ones:

| Filter | Example | Result |
|---|---|---|
| `trim`, `upper`, `lower`, `title` | `{{ steps.x.stdout \| trim }}` | |
| `lines` | `{{ steps.ls.stdout \| lines }}` | list of lines |
| `split(sep)` | `{{ "a,b" \| split(",") }}` | `["a","b"]` |
| `join(sep)` | `{{ inputs.hosts \| join(" ") }}` | `a b` |
| `length`, `first`, `last`, `sort`, `unique`, `reverse` | `{{ inputs.hosts \| length }}` | |
| `map(attribute=...)` | `{{ steps.each.results \| map(attribute="stdout") \| list }}` | list of fields |
| `select`, `reject` | `{{ items \| select("odd") \| list }}` | filtered list |
| `default(v)` | `{{ x.maybe \| default("n/a") }}` | fallback for missing values |
| `int`, `float`, `string` | `{{ steps.count.stdout \| int }}` | conversions |
| `tojson` | `{{ steps.api.json \| tojson }}` | JSON text |
| `urlencode` | `{{ inputs.query \| urlencode }}` | `a%20b` |

miniflow adds two filters:

| Filter | Description |
|---|---|
| `fromjson` | Parse a JSON string: `{{ (steps.x.stdout \| fromjson).items }}` |
| `shquote` | Quote a value as a single shell word: `{{ inputs.file \| shquote }}` → `'my file.txt'`. A value that doesn't exist is an error, not an empty word. The quoting is for POSIX shells (`sh`, `bash`, `zsh`): with another `shell`, pass values through `env` instead. |

Useful tests: `is defined`, `is none`, `is number`, `is string`, `in` (`'@' in inputs.email`).

## Control structures

Jinja's statements work inside templates:

```toml
log = '''
{% for r in steps.check.results -%}
{{ r.item }}: {{ r.outcome }}
{% endfor %}'''
```

`{%-` and `-%}` remove the whitespace before or after a tag. A `{% if %}` statement is handy for optional flags:

```toml
run = "deploy {% if inputs.force %}--force{% endif %} {{ inputs.target }}"
```

## Shell safety

Templates are inserted into `run` scripts as plain text. A value containing spaces, quotes or `;` changes the meaning of the command. For any value you don't control (inputs, API responses, file names), either:

- quote it: `run = "grep {{ inputs.pattern | shquote }} app.log"`, or
- pass it in the environment and quote the variable in the script:

  ```toml
  env = { PATTERN = "{{ inputs.pattern }}" }
  run = 'grep "$PATTERN" app.log'
  ```
