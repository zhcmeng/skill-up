# Run discipline

How a batch is run, what counts as passing, and what to do when a run comes back
wrong. `cli.md` documents what each flag means; this file says which values this
project uses and why.

## What counts as passing

**Run three passes. A batch passes only when every pass has every case PASS with
every criterion holding.**

- **Score per criterion, and write `pass_threshold: 1.0` explicitly.** Set it on
  both the batch-level `judge` and the case-level judge. When neither is written,
  the default `0.7` applies, which lets criteria fail and still report PASS —
  that is not a pass here. A `0.7` written on purpose is the same problem.
- **The field only affects `agent_judge`.** `script` and `rule_based` judges
  ignore it. In a `judges` array, every `agent_judge` entry carries its own
  `1.0`.
- **Three passes are not a flakiness sample.** "Two of three passed" says nothing
  about the skill under test; it says the criteria are not settled yet. Do not
  report it as a pass rate.

## Configuring for the run

**Configuration is final once the design is written. Do not change configuration
files while running.**

- Command-line flags are fine — they do not rewrite what is on disk.
- **Editing `eval.yaml` or `cases/*.yaml` during a run is not.** If a value turns
  out wrong after a pass, the batch is void: fix the design, regenerate the
  configuration, and start over. `pass_threshold` has no command-line override,
  so this is the only route.
- **`cases.parallelism` takes the largest number of cases that can run at once.**
  Do not drop to 1 for cases that do not interact; serial cost multiplies by the
  case count. Cases that genuinely interfere — sharing a hard-coded path, an
  environment, or one fixture set — count as one concurrency slot. Record for
  those why they interfere, what the value was lowered to, and on what basis.
  skill-up's scheduler does not know about dependencies between cases.
- **Set `environment.agent_home: temporary`.** It gives every case its own home,
  so user settings, installed skills, and session state do not leak between
  cases. It requires `runtime none`, a local Claude Code or Codex install, and
  explicit credentials in environment variables (`ANTHROPIC_API_KEY`,
  `ANTHROPIC_AUTH_TOKEN`, or `OPENAI_API_KEY`). Without them skill-up falls back
  to `inherited`; say so in the report and explain why `temporary` was not used.
  The field does not exist before 0.17.0.
- **Clear review findings before the first run.** Order: review → fix findings →
  run. Findings often touch the skill or the evaluation configuration, which is
  exactly what the run reads; running first means the version graded is not the
  final one, and the conclusion cannot be delivered.

## Debugging runs

**While fixing a failing case or changing the skill under test, do not rerun the
whole batch.** Run only the failed or changed cases as a debugging run:

```
skill-up run <path to eval.yaml> --include-case-name <case-id> --iteration 0 --output-dir evals/<skill>/runs/<yyyy-MM-dd-HHmm>-debug
```

- **Select cases by `id`.** A failed case's `case_id` in the latest
  `result.json` is the case's `id` in its YAML file. `--include-case-name` takes
  a Go `path.Match` glob and can be repeated: pass one flag per failed or changed
  case, or a pattern that covers them. `--dry-run` lists the selected cases
  before an agent starts.
- **Keep debugging runs out of the acceptance batch.** Give them their own
  `-debug` output directory. They are not part of a batch and do not count
  toward the three passes.
- **Run only the failed or changed cases first, whichever side changed.** This
  holds whether the fix changes a case's criteria or configuration, or the skill
  under test. If a change plainly affects every case, going straight to an
  acceptance batch is allowed; the acceptance runs are what recheck the full set.
- **Debugging runs do not pass or fail a batch.** Any `status` other than
  `PASS` in a debugging run is not a pass; keep fixing and rerun the relevant
  cases. `--iteration 0` appends `iteration-N/` inside the `-debug` directory as
  usual.

## Acceptance runs

**One pass at a time**, each with `--iteration 0` and the same `--output-dir`
across the three passes of one batch:

```
skill-up run <path to eval.yaml> --iteration 0 --output-dir evals/<skill>/runs/<yyyy-MM-dd-HHmm>
```

- **Take one timestamp per batch** and share it across the commands, so the
  passes land in `iteration-1` through `iteration-3` under one directory.
- **Do not use `--iteration 3`.** That form returns only after all three passes
  finish, so a failure in the first pass cannot stop the batch. `--iteration 0`
  appends one pass after the last existing `iteration-N/`; a single pass prints
  no summary line, and the conclusion lives in `result.json`.
- **Look at the result before starting the next pass.** Read `case_results` in
  the `iteration-N/result.json` with the highest N. Any `status` other than
  `PASS` means the batch has not passed: stop, do not run the next pass.
- **A failed acceptance batch stays as it is.** After fixing a case, its
  configuration, or the skill, start a new acceptance batch in a new timestamp
  directory and run three fresh passes from the first. Do not append the rerun
  to the failed batch directory, and do not mix debugging runs into it.

## Reading results and handling them

- **Criterion-level detail is in `grading.assertion_results`.** When a case runs
  several judges, each judge's own detail is under
  `judge_results[].result.assertion_results`; `judge_results` itself appears only
  in that multi-judge case.
- **Telling several runs of one batch apart**: `result.json` records `start_time`
  and `requested_configuration`, and each case directory name carries the
  procedure number and case number.
- **One failed pass means the batch has not passed.** Record which case, which
  pass, which criterion. Whether to change the criterion or the skill is a
  separate decision for the user; after they decide, fix and start a new
  acceptance batch with three fresh passes.
- **ERROR is a result, not a cause.** It means the pass produced no conclusion —
  the judge's reply did not parse, or the case hit its timeout. It is not "the
  skill under test failed", and it does not count as a pass.
- **Decide who owns an ERROR before deciding what to do.** Errors caused by the
  model's own work (a bug in a script, a wrong flag or path, output that does not
  match its own checker) are fixed in place; ones it cannot fix within scope go
  to the report. Errors from upstream or the user (a service outage, run
  configuration, the test design, the user's machine) go to the user with the
  original message, the evidence collected, and the options — and wait for their
  decision. Do not pre-authorize follow-up changes.
- **Upstream rate limiting belongs to the user's side.** Lowering concurrency or
  serializing does not work around it and wastes time.
- **FAIL and SKIP do not follow the ERROR rule.** Changing a criterion or the
  skill under test is a decision for the user.
