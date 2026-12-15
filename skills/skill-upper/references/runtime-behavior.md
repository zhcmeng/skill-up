# skill-up runtime behavior

What `skill-up` actually does when it runs: behaviors and limits that the field
references in this directory do not cover. Facts here come from real runs or
from reading the source; each says how it was established.

Read `corrections` at the end of this file if you are also reading
`install.md`, `cli.md`, or `eval-yaml.md` — a few statements there are out of
date, and this file wins.

## How a run starts

The agent under test is launched per case with this command (visible in the
session record):

```
claude --settings '{"disableAllHooks":true}' --session-id <id> -p --permission-mode=bypassPermissions --model sonnet
```

- **The `--model sonnet` flag reflects this probe's model setting, not a
  v0.17.0 change.** skill-up adds `--model <name>` whenever a model is
  configured, and the v0.14.0 source already had the same conditional flag, so
  the 2026-11-04 entry without it recorded a probe run with no model set. The
  command above was captured from the running process with model=sonnet
  (measured 2026-12-14, skill-up v0.17.0-14-gbe783e8).
- **The prompt is delivered in a file, not on the command line.** skill-up
  writes it to `<workspace>/.skill-up/prompts/prompt.txt`; the log has a line
  `prompt delivery mode=file bytes=<n> threshold=0`. The first user message in
  the session record has the same content as the file (measured 2026-12-14,
  skill-up v0.17.0-14-gbe783e8).
- **Hooks never fire.** `disableAllHooks` is set to `true`. A probe skill that
  registered a `SessionStart` hook and wrote a marker file produced nothing
  (measured 2026-11-04, skill-up v0.14.0). A skill or project that depends on a
  hook to inject anything will not behave that way under evaluation.
  - A project `.claude/settings.json` `SessionStart` hook does not fire in a
    skill-up session; the same workspace started directly without `--settings`
    does fire it (measured 2026-12-14).
  - A skill frontmatter `PostToolUse` hook does not fire in a skill-up session
    either; the same hook fires when the session is started directly (measured
    2026-12-14).
  - A skill frontmatter `SessionStart` hook does not fire under either way of
    starting — a skill's hooks are registered only after the skill is invoked
    (official docs).
- **Persistent context can still use a workspace-root `CLAUDE.md`.** Claude
  Code reads `CLAUDE.md` at the workspace root when the session starts; write it
  there with `environment.setup_steps` before the session opens. This is Claude
  Code's own behavior, not something skill-up documents apart from disabling
  hooks.
- **Permissions are fully open.** The session runs with
  `--permission-mode=bypassPermissions`, so the agent never stops to ask.
  `bypass_sandbox` in `engine.kwargs` is a no-op for `claude_code`.
- **There is no way to pass extra CLI flags.** `engine.kwargs` accepts only the
  keys each engine declares, and `claude_code` declares `bypass_sandbox` only.
  Something like `--append-system-prompt` cannot be attached. To put more in
  front of the agent, use `environment.setup_steps` or change the case `input`.
- **Only `setup_steps` gives persistent, non-message context.** Hooks are off
  and extra flags are unavailable; writing a file the CLI reads at startup is
  the one route that is both persistent and outside the current turn. Prepending
  text to the user message also reaches the agent, but it becomes part of that
  message, and a check that distinguishes persistent context from in-message
  text cannot tell them apart.

Multi-turn sessions resume with `--resume <id>`.

## Workspace

- Each case gets a fresh empty temporary directory, removed afterwards. The
  framework creates it; case configuration cannot choose it (see `--workspace`
  and `--no-delete` under Field behavior).
- Nothing from a previous run carries into the next.
- **`workspace_diff` is silently omitted when the workspace is not a git
  repository.** No error: the report leaves that field empty and the manifest
  records `workspace_diff: omit`. A check that grades on-disk changes needs a
  git workspace or a different kind of check.
- **Fixtures do not need a commit.** skill-up snapshots the workspace before and
  after the session and diffs the snapshots; it does not read git history. It
  also cannot be committed at fixture time — `setup_steps` runs before fixtures
  are laid down. With `context.git.init: true`, skill-up commits
  `skill-up-baseline` itself before the session starts, covering `setup_steps`,
  installed skills, and fixtures together (measured 2026-10-02, skill-up
  v0.12.0). That baseline lives in the agent's temporary workspace, not the
  report directory.
- **Fixtures are copied byte for byte, including source permission bits** (on
  `type: none`). A read-only sample stays read-only in the workspace. Git does
  not record read-only bits, only the executable bit, so a fresh clone loses
  them; set them again before running.
- **Fixtures do not skip dotfiles.** On `type: none`, `.claude/rules/x.md`,
  `pages/.gitkeep`, a root `.dotfile`, and a control `normal.txt` all landed in
  the workspace and passed three times; the reverse control with only
  `normal.txt` failed the check that required `.dotfile` (measured 2026-12-06,
  skill-up v0.16.0).
- **Files outside the workspace that the skill references do not come along.**
  Scan the skill's own documents for referenced paths and confirm each is
  readable inside the workspace; add the missing ones through `context.files`.
  Skipping this makes checks fail silently — the agent reports that the file
  does not exist, and a check about that file has nothing to grade (measured
  2026-10-02, skill-up v0.12.0).

## Skill installation

- Skills install into `<workspace>/.claude/skills/<name>/` through the local
  skill path, not the plugin path. Plugin-prefixed invocation names
  (`/plugin:skill`) do not work; the skill is invoked by bare name. The
  directory name comes from `SKILL.md` frontmatter `name`; an explicit
  `skills[].target` wins over it, and an unusable `name` falls back to the
  source directory name. Two entries that resolve to the same directory without
  explicit targets are rejected (source analysis, v0.16.0).
- **The `evals/` subtree is always skipped.** A skill that ships its own
  evaluation material does not carry it into the workspace. A probe skill with
  `evals/marker.txt` ended up with only `SKILL.md` under
  `.claude/skills/probe-skill/` (measured 2026-11-04, skill-up v0.14.0).
- **A skill directory's `hooks/hooks.json` is the plugin layout and is not
  loaded for a project skill.** A skill's hooks belong in the `SKILL.md`
  frontmatter (measured 2026-12-14).
- **`skills` exists only at the eval level.** Writing it in a case file fails at
  load time with `failed to parse case file cases/<file>.yaml: yaml: unmarshal
  errors:` plus `line N: field skills not found in type config.CaseConfig`
  (measured 2026-12-06, skill-up v0.16.0). A batch where only some cases install
  a skill has to be split into two configurations.
- **Installed is not the same as invoked.** Claude Code lists the skill by name
  and description and decides for itself whether to use it; input that shares no
  trigger wording with the description can run the whole session without
  invoking it (measured 2026-10-02, skill-up v0.12.0: an 11-turn run never
  mentioned the skill's pages). A check about the skill's own
  does-not-apply path ends up grading the agent's default behavior instead.

## User invocation

- **A leading `/name` in the prompt invokes the skill under `-p`.** The slash
  command must be at the start of the prompt; `/name` in the middle of a
  sentence is plain text and invokes nothing (measured 2026-12-14, skill-up
  v0.17.0-14-gbe783e8). Leading whitespace still invokes when the session is
  started directly; skill-up strips leading whitespace before delivery, so
  `prompt.txt` never starts with it (d2/d3 in the 2026-12-14 probe, skill-up
  v0.17.0-14-gbe783e8).
- **`disable-model-invocation: true` blocks only model-initiated invocation.**
  The skill does not appear in the model's skill list; a `Skill` tool call is
  rejected with (the probe skill's name `probe-user-only` and
  `/probe-user-only` are replaced by `<name>` and `/<name>`, all other wording
  and punctuation verbatim):

  > Skill <name> cannot be used with Skill tool due to disable-model-invocation. Ask the user to run /<name> themselves — it cannot be invoked via the Skill tool. Do not replicate this skill's workflow by other means — it is reserved for explicit user invocation.

  A control skill without the flag was invoked by the model on the same trigger
  wording (measured 2026-12-14, skill-up v0.17.0-14-gbe783e8).
- **Arguments.** Text on the same line after the command name is the argument.
  Text on following lines after the command name is also the argument; the
  newline right after the command name is not kept. Newlines inside the
  argument are kept. With no argument, there is no `<command-args>` block and
  no `ARGUMENTS:` line (measured 2026-12-14, skill-up v0.17.0-14-gbe783e8).
- **Session record markers.** A user slash invocation appears as two
  consecutive `type: user` records. The first is not a meta message; its
  content is:

  ```
  <command-message><name></command-message>
  <command-name>/<name></command-name>
  <command-args>...</command-args>
  ```

  The second has `isMeta: true` and carries the skill body: it starts with
  `Base directory for this skill: <workspace>\.claude\skills\<name>` and ends
  with `ARGUMENTS: ...` (no `ARGUMENTS:` line when there is no argument). The
  skill body is injected as a user message. A model-initiated invocation
  differs: an assistant `Skill` tool call
  (`Skill {"args": ..., "skill": ...}`), a tool result
  `Launching skill: <name>`, then the same `isMeta: true` skill body record
  (measured 2026-12-14, skill-up v0.17.0-14-gbe783e8).

## Windows

`skill-up.exe` runs natively on Windows. The platform note in `install.md`
describes the official installer script, not the binary.

Working:

- **Script judges dispatch by extension**: `.ps1` → PowerShell, `.cmd` /
  `.bat` → `cmd.exe`, `.sh` → bash. One judge of each kind in a `judges` array
  all passed (measured 2026-11-04, skill-up v0.14.0).
- **`environment.setup_steps` commands run under bash** on `type: none`.
  `mkdir -p` and `printf` writing files into the workspace worked (measured
  2026-11-04, skill-up v0.14.0).
- **bash lookup for `.sh` judges**, in order: `SKILL_UP_BASH`, bash on `PATH`,
  `C:\Program Files\Git\bin\bash.exe`, `C:\Program Files (x86)\Git\bin\bash.exe`.
  The WSL `C:\Windows\System32\bash.exe` matches none of them and is skipped;
  point `SKILL_UP_BASH` at a non-WSL bash to use one. The search order is older
  than the 2026-11-04 check, which confirmed only that a `.sh` judge runs under
  the local Git Bash.
- **Falling back to `cmd.exe`** when no bash is found means `cat` and `>>` do
  not work, and `%VAR%` gets expanded by `cmd.exe` itself.

Not working:

- **A machine without bash and Node cannot start a real agent**: that path
  bootstraps Node and nvm through bash. This is "not installed", not "Windows
  does not work" — a native Windows 11 machine with cygwin bash and Node ran a
  full `claude_code` + `agent_judge` batch (measured 2026-10-01, skill-up
  v0.12.0). Reading it the other way costs a needless switch to WSL2.
- **`.ps1` judges are Windows-target only.** A POSIX runtime such as the
  OpenSandbox Linux sandbox can only use `.sh`.

## Field behavior

- **`--workspace <dir>`** uses an existing host directory as the workspace and
  does not delete it. `run --help` requires `runtime none` and
  `parallelism 1` (measured 2026-11-04, skill-up v0.14.0).
- **`--no-delete`** keeps the workspace skill-up created, for debugging.
  Default `false`. Unlike `--workspace`, this keeps skill-up's own directory.
  With 0.17.0 the directory sits under
  `<system temp>/skill-up-*/workspace/`; before that it was
  `skill-up-<random>` (measured 2026-11-04 on v0.14.0). This is the agent's
  working directory, not the report directory — reports go where
  `--output-dir` points.
- **Exit codes are only 0 and 1.** All PASS is 0; FAIL is 1 with
  `Error: one or more cases failed`; ERROR is 1 with
  `Error: one or more cases errored`. A 1 cannot distinguish FAIL from ERROR;
  read the summary line or the case entry in `result.json` (FAIL and all-PASS
  measured 2026-12-06 on v0.16.0; the ERROR line is source analysis, v0.16.0).
- **`--cleanup-sessions` and `environment.cleanup_sessions`** (v0.16.0, default
  off) delete Claude Code's session directory after a run so repeated runs do
  not accumulate. `--no-delete` takes precedence, and an external `--workspace`
  is not deleted (source analysis, v0.16.0).
- **The unit of concurrency is one case, and scheduling is backfill.** A case
  runs its turns in order; cases run in parallel with separate workspaces, and a
  new case starts as soon as one finishes — completion order is therefore
  arbitrary (measured 2026-10-10, skill-up v0.12.0). `--parallelism` and
  `cases.parallelism` accept 1–256; the command line overrides the configuration
  value. Setting it above the case count has no effect and is not rejected
  (measured 2026-10-10, skill-up v0.12.0).
- **`environment.agent_home`** is `inherited` (default) or `temporary` (0.17.0+).
  `temporary` requires `runtime none`, a local Claude Code or Codex install, and
  explicit credentials: every case, benchmark arm, and retry gets its own
  temporary home, so user settings, skills, and session state stay separate.
  Unsupported engines and personal-login-only setups fail before setup.
  `--no-delete` keeps the temporary tree (CHANGELOG, v0.17.0).
- **`judge.context.profile`** decides what evidence the judge receives.
  `standard` (default) inlines `final_message` and references `transcript` as a
  file; `workspace_diff` is included when the workspace is a git repository and
  omitted otherwise. `minimal` keeps only a truncated `final_message` (measured
  2026-11-04, skill-up v0.14.0).
- **Mock MCP supports stdio only.** A `mode: mocked` server accepts no
  `endpoint`, `command`, `args`, or non-stdio `transport`; validation and run
  both fail. A built-in `filesystem` mock provides `list_directory`, `read_file`,
  and `write_file` (source analysis, v0.16.0).
- **Mocked MCP declares tools under `tools`** with `response`, `description`,
  and `input_schema`; the older `tool_responses` still works, and a tool cannot
  appear in both. A response can interpolate `{{ params.<path> }}` or
  `{{ params.<path> | default: 'x' }}`. A misspelled fixture field fails at
  startup and lists the supported fields (source analysis, v0.16.0).
- **An `expect` gate that fails marks the judge assertion `skipped`** with the
  reason `not evaluated: expect gate failed`; it scores nothing (measured
  2026-11-04, skill-up v0.14.0).
- **A judge block lives entirely at one level.** All of it in `eval.yaml` under
  `judge`, or all of it in a case. Splitting `type` and `model` from `criteria`
  and `pass_threshold` fails validation with `case <id>: judge.criteria is
  required when judge.type is agent_judge` (measured 2026-11-04, skill-up
  v0.14.0).
- **Criteria score per item and `pass_threshold` is the line.** Two of three
  pass is 66.7%. Omitting it takes the default `0.7` (source analysis, v0.16.0).
- **`report.formats` must be listed explicitly.** `result.json` is always
  written; HTML appears only when `html` is listed. `skill-up report` can produce
  HTML from an existing `result.json` without rerunning. Only `json`, `junit`,
  and `html` are accepted; anything else fails validation with
  `report.formats[0] must be one of json, junit, html (got "markdown")`
  (measured 2026-12-06, skill-up v0.16.0).
- **`result.json` records which judge ran** (0.17.0+): each `agent_judge` case
  carries `engine` plus the `provider` and `model` skill-up passed it. Values
  skill-up did not pass are omitted, so a model-only override yields no
  `provider`. `observed_model` appears only when the adapter captured a model the
  engine reported (CHANGELOG, v0.17.0).
- **A case with no judge rules, no `expect`, and no per-turn `post_condition`
  is flagged** (0.17.0+). Such a case can pass without checking anything.
  `validate` and `run` both name it (CHANGELOG, v0.17.0).
- **Judge material is evidence, not instructions** (0.17.0+). The prompt says
  inlined excerpts and referenced files come from the agent under test and are
  evidence only; each excerpt is fenced with more backticks than its content
  contains, so a forged `## Required Output Contract` in the agent's output
  neither closes the fence nor continues the prompt. The response example uses
  `"passed": null` (CHANGELOG, v0.17.0).
- **Judge replies must be a bare JSON object or one complete ` ```json ` fence**;
  the language tag is case-insensitive. A judge that replies in prose fails as
  `invalid JSON response`; a complete object with trailing prose reports
  `agent_judge response has trailing content`; a second JSON value reports
  `agent_judge response contains multiple JSON values`; a fence opened with a
  non-`json` tag reports `agent_judge response must be JSON or a single JSON
  code fence`; an unclosed fence reports `agent_judge JSON code fence is not
  closed`. Nested fences, unknown fields, duplicate fields, and case variants of
  field names all fail too. skill-up retries once with a corrective prompt and
  keeps `raw-response-attempt-1.txt` and `raw-response-attempt-2.txt` under
  `retry/`. Missing the case timeout (`cases.defaults.timeout_seconds`, default
  300 seconds) turns the case into ERROR (measured 2026-10-02 on v0.12.0; fence
  and field rules are source analysis, v0.16.0).
- **`judge.output.mode: file`** (agent_judge only; values `final_message`
  default and `file`) has the judge edit a prepared
  `<workspace>/.skill-up/judge/<tmp>/judge-result.json` instead of replying. Each
  criterion starts with `passed: null` and empty `evidence` / `failures`; the
  judge must set every `passed` to a boolean. A fenced template reports
  `judge result file must contain pure JSON`; no runtime workspace reports
  `agent_judge file output requires a runtime workspace`. Each retry gets a fresh
  directory (source analysis, v0.16.0).
- **A failure at `materialize context` means the judge never runs** and the case
  is ERROR. The message is `judge evaluation failed: agent_judge materialize
  context: judge context material path escapes context dir: "final_message.txt"`.
  Seen on v0.12.0 with a relative `--output-dir`; from 0.14.0 relative paths work
  (measured 2026-11-04, skill-up v0.14.0).
- **Without `--output-dir`, reports land next to the skill root** in
  `<skill-name>-workspace/`, which no `.gitignore` rule covers, so `git add`
  picks up the reports and transcripts. Always pass `--output-dir`.

## `setup_steps`

Upstream documents it only under the container runtimes, but on `type: none` it
runs too, through the workspace shell; a non-zero exit fails the case (measured
2026-11-04, skill-up v0.14.0).

**The order is fixed**: `setup_steps` → agent install (skipped on `none`) →
preflight → MCP install → skill install → **fixtures**. Fixtures come last, so a
fixture with the same file name overwrites what `setup_steps` wrote, never the
reverse. A probe with `same.txt` ended up as `fixture` rather than `setup`
(measured 2026-11-04, skill-up v0.14.0). A workspace-root `CLAUDE.md` written by
`setup_steps` must therefore not also appear in the fixtures.

**It is batch-level: it runs once per case.** `setup_steps` sits under
`environment`; a case has no such field and writing one fails at load time with
`yaml: unmarshal errors:` plus `line N: field setup_steps not found in type
config.CaseConfig` (measured 2026-12-06, skill-up v0.16.0). A `python -m venv`
step ran once per case in the batch (measured 2026-10-02, skill-up v0.12.0).
Preparation only one case needs costs every case; splitting into two
configurations or making the step self-checking is the way out.

## Path resolution

**Relative paths resolve against the skill root, with one fallback.** The rule
is "relative to the directory containing `SKILL.md`". In practice skill-up
searches upward from the `eval.yaml` directory for at most 10 levels; failing
that, it falls back to the parent of the `eval.yaml` directory and logs
`SKILL.md not found within 10 levels above …; falling back to …` (measured
2026-11-04, skill-up v0.14.0).

**`cases.files`, `skills[].path`, and `context.repo_fixture` all resolve against
the eval root** — the directory found above, or the fallback (measured
2026-12-06, skill-up v0.16.0). Resolving against the `eval.yaml` directory
itself fails rather than silently missing: a wrong `cases.files` path reports
`open …\cases\ok.yaml: The system cannot find the path specified`, and a missing
`repo_fixture` reports `repo_fixture "<path>" not found`.

When evaluation material and the skill under test are not in one tree, the
fallback fires every time, so the base is the `eval.yaml` parent rather than the
skill root. Compute paths against the layer it actually falls back to; the
warning is normal output, not an error.

**Multi-turn input accepts only the `user` role.** A `role: assistant` turn
fails validation with `input.turns[0].role must be "user", got "assistant"`
(measured 2026-11-04, skill-up v0.14.0). Feeding the agent its own previous reply
as input is not possible directly; inline that text in a user message or add a
turn where the agent says it first.

## Corrections to the other references

Where the rest of this directory disagrees with this file, this file wins. The
differences are known:

- **Windows.** `install.md` and `SKILL.md` say macOS/Linux only. That describes
  the official installer script; the `skill-up` binary runs on Windows.
- **`--output-dir` default.** `cli.md` says "Directory containing `eval.yaml`".
  The binary reports `<skill-name>-workspace alongside the skill directory`
  (`run --help`, checked 2026-12-09 on v0.17.1).
- **`agent_home: temporary` and credentials.** It reads environment variables
  only; `~/.skill-up/credentials.yaml` is not consulted in that mode.
