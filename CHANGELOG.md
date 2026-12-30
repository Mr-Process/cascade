# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-30

### Added

- `parse_task(text)` — a JSON task of ordered steps (`name`, `command`, `args`, `retries`, `timeout_ms`).
- `exec_real(step)` — runs a step through the process layer and turns non-zero exits into records.
- `run_task(task, exec)` — runs steps in order with `retries + 1` attempts each; an exhausted step stops the task and marks the rest `skipped`.
- `log_text(log)` — JSONL step log: task, step, attempt, max_attempts, status, exit_code, elapsed_ms, stdout, stderr.
- CLI `run TASK.json [LOG.jsonl]`, `demo`.
- `blood check` ok, `blood test` 5 passed / 0 failed, `blood build` ok, real run retrying a failing build step and logging 4 attempts.
- MIT license (NovaTerra Ventures LLC), README, banner, logo, screenshot.
