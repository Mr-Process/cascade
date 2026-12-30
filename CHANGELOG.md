# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - 2026-12-30

### Fixed

- A step whose child hits `timeout_ms` is now logged as `status: timeout` with `timed_out: true`. Blood reports a killed child as `IoError.TimedOut`; `exec_real` had mapped every IoError to `status: failed` / "could not run", so the timeout status never appeared on the real path.

## [0.2.0] - 2026-12-30

### Added

- Step timeout is now surfaced: `Exec.timed_out` and a `timeout` status in the step log (with `timed_out` on each record); a timed-out step is retried like any failed step.
- `run_task` marks a step `timeout` instead of `failed` when the command hit its `timeout_ms`.
- Test: a timed-out step is logged as `timeout` and retried to success (6 passed / 0 failed).

## [0.1.0] - 2026-12-30

### Added

- `parse_task(text)` — a JSON task of ordered steps (`name`, `command`, `args`, `retries`, `timeout_ms`).
- `exec_real(step)` — runs a step through the process layer and turns non-zero exits into records.
- `run_task(task, exec)` — runs steps in order with `retries + 1` attempts each; an exhausted step stops the task and marks the rest `skipped`.
- `log_text(log)` — JSONL step log: task, step, attempt, max_attempts, status, exit_code, elapsed_ms, stdout, stderr.
- CLI `run TASK.json [LOG.jsonl]`, `demo`.
- `blood check` ok, `blood test` 5 passed / 0 failed, `blood build` ok, real run retrying a failing build step and logging 4 attempts.
- MIT license (NovaTerra Ventures LLC), README, banner, logo, screenshot.
