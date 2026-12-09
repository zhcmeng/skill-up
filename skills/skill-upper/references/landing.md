# Landing a design

Turning an implementation specification — the seventh document, alongside six
general documents — into evaluation configuration on disk.

Landing writes files; it does not change the design. If something in the
specification turns out to be unworkable, record the deviation in the
specification (see Record deviations) rather than quietly loosening the
configuration.

## What to read

Four things, all needed:

1. **The six general documents.** Message text comes from the test case
   specification's input column, checks from its expected-result column, order
   and batching from the test procedure specification, sample content from the
   test data requirements, environment items from the test environment
   requirements, and models and coverage items from the test model specification.
2. **The seventh document.** Which procedures run in this setup, in what form,
   at which paths, and how identifiers are recorded on disk. It does not restate
   the six, and reading it alone is not enough.
3. **`references/runtime-behavior.md`.** How skill-up actually behaves — read its
   Corrections section first, because `cli.md` and `install.md` are wrong in a
   few places and this file is authoritative there.
4. **`references/cli.md` and `references/eval-yaml.md`.** Field names, layers, and
   required entries.

## Write the configuration

- Put `eval.yaml`, case files, and fixtures at the paths named in the
  specification's identifier-to-location table. One table row per identifier
  class; every identifier defined in the six documents must appear there.
- **Copy identifiers verbatim.** Where a hyphen cannot be written (a Python
  function name, say), use an underscore. Do not pad numbers and do not write a
  range; one identifier, one occurrence.
- **Values come from the specification's notes block**, not from a fresh
  decision here. If a value is missing, that is a gap in the design — raise it
  rather than inventing one.
- **Do not paste configuration into the specification.** It describes landing
  points and conventions; a pasted copy drifts without any error.
- **Compute relative paths against the layer skill-up actually falls back to.**
  When evaluation material and the skill live in different trees, the base is the
  `eval.yaml` parent, not the skill root — see `runtime-behavior.md`, Path
  resolution.

## Validate before anything else

Run validation on every `eval.yaml` you write, before going further:

```
skill-up validate <path to eval.yaml>
```

Expect `✓ eval.yaml is valid (loaded N case(s))`. A load-time or validation
error means the configuration is wrong; fix it and rerun. Do not proceed to the
remaining steps with a failing configuration, and do not treat a later check as
a substitute — nothing else verifies that the YAML is loadable.

## Fill the landing table

The seventh document's per-setup section ends with a landing table: one row per
artifact path, filled in after landing.

- **The path column holds the path alone.** Notes such as "13 `.yaml` files
  here" belong below the table; anything else in the cell is read as part of the
  path.
- **Paths are relative to the directory you run checks from**, which is not the
  same base as the identifier table.
- **Not landed yet** is a sentence in the block, not a table cell. Write it for
  the parts that remain; when nothing is landed, write only the sentence.
- **Several paths → several rows.** Artifacts often spread across the batch
  configuration, the case directory, and a test-code location; list each.
- **Do not point at the layer that holds run output** — reports, logs, judge
  artifacts are not artifacts. Name the real artifacts inside it instead.

## Check the landing

Two self-checks, both local:

1. **Every `eval.yaml` passes `skill-up validate`.**
2. **Every row in the landing table resolves to a file that exists on disk.**

Neither requires anything outside this skill and the files on disk.

## Record deviations

Anything that could not be landed as designed — fixtures merged into one set,
files that cannot reach the workspace, path-base fallback, checks that cannot be
graded as written — goes into the specification's notes block, one line each,
why it deviates, and what that costs. This is how the next reader tells a check
that failed because of the setup from one that failed because of the skill.

## Credentials

skill-up resolves provider credentials from `--api-key`, then environment
variables, then `~/.skill-up/credentials.yaml`. Never print, copy, or open that
file, and never put a raw key in evaluation YAML.

**Minimal credentials file** (lives at `~/.skill-up/credentials.yaml`, outside
every repository):

```yaml
providers:
  anthropic:
    api_key: <your API key>
```

For a self-hosted gateway, add a protocol-scoped `base_url`:

```yaml
providers:
  company_gateway:
    api_key: <gateway key>
    anthropic:
      base_url: https://gateway.example.com/anthropic
```

**Under `environment.agent_home: temporary`, the file is not read.** That mode
accepts credentials from process environment variables only:
`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or `OPENAI_API_KEY` (Codex uses
`OPENAI_API_KEY`). Set one before running, for example
`export ANTHROPIC_AUTH_TOKEN=<value>` in bash or
`setx ANTHROPIC_AUTH_TOKEN <value>` on Windows.

**With no explicit credentials**, skill-up uses the default `inherited` mode and
the machine's existing login session. The cost is that the judge and the agent
under test share session state.

**Do not:** put keys in a repository `.env`, or commit `credentials.yaml`
anywhere.

**Check that credentials resolved** by running `skill-up validate` on the
configuration and one minimal case, then looking for `model` under
`judge_context` in the resulting `result.json`. To check whether a variable is
set, test only whether it is non-empty; do not echo its value.
