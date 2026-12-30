# cascade — a multi-step task runner with retries in Blood

<div align="center">

<img src="docs/banner.svg" alt="cascade — a multi-step task runner with retries in Blood." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-f472b6?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-f472b6?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-f472b6?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-5%20passed-2ea043?style=flat-square)](#tests)

**Run a task's steps in order, retry what fails, log every attempt.**

</div>

`cascade` is a task runner written in [Blood](https://github.com/anomalyco/blood). It reads a JSON
task of ordered shell steps, runs each one for real, retries a failing step up to its `retries`
count, stops the task when a step is still failing, marks the untouched steps as skipped, and writes
one JSONL record per attempt — a step log you can read back line by line.

## What it does

- `parse_task(text)` — reads a task JSON: `{name, steps:[{name, command, args, retries, timeout_ms}]}`.
- `exec_real(step)` — runs the command through the process layer; a non-zero exit or missing program
  becomes an `Exec` record instead of failing the runner.
- `run_task(task, exec)` — runs the steps in order, `retries + 1` attempts each. A step that
  exhausts its retries ends the task and marks the following steps as `skipped`.
- `log_text(log)` — the step log as JSONL: `task, step, attempt, max_attempts, status, exit_code,
  elapsed_ms, stdout, stderr`.
- `run_task` takes the step executor as an argument, so tests drive it with a scripted closure and
  the CLI passes `exec_real`.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood pkg lock
blood check
blood test
blood build blood_task_runner_cli.main
```

`blood build` writes `./blood_task_runner_cli`.

## Usage

A task file, `demo-task.json`:

```json
{
  "name": "cascade-demo",
  "steps": [
    { "name": "prepare", "command": "/bin/sh", "args": ["-c", "echo preparing workspace"] },
    { "name": "flaky-build", "command": "/bin/sh", "args": ["-c", "if [ -f /tmp/marker ]; then echo cache-hit; exit 0; else touch /tmp/marker; echo cache-miss; exit 3; fi"], "retries": 2, "timeout_ms": 5000 },
    { "name": "verify", "command": "/bin/sh", "args": ["-c", "echo all green"] }
  ]
}
```

Offline demo (scripted executor, no processes):

```sh
$ ./blood_task_runner_cli demo
build attempt 1/3: exit 7 (4 ms) retrying
build attempt 2/3: exit 0 (2 ms) ok
test attempt 1/1: exit 0 (2 ms) ok
result: ok
```

Real run:

```sh
$ ./blood_task_runner_cli run demo-task.json demo-steps.jsonl
prepare attempt 1/1: exit 0 (20 ms) ok
flaky-build attempt 1/3: exit 3 (30 ms) retrying
flaky-build attempt 2/3: exit 0 (17 ms) ok
verify attempt 1/1: exit 0 (11 ms) ok
result: ok  steps logged: 4
log: demo-steps.jsonl
```

The step log written by that run:

```json
{"task":"cascade-demo","step":"prepare","attempt":1,"max_attempts":1,"status":"ok","exit_code":0,"elapsed_ms":20,"stdout":"preparing workspace\n","stderr":""}
{"task":"cascade-demo","step":"flaky-build","attempt":1,"max_attempts":3,"status":"failed","exit_code":3,"elapsed_ms":30,"stdout":"cache-miss\n","stderr":""}
{"task":"cascade-demo","step":"flaky-build","attempt":2,"max_attempts":3,"status":"ok","exit_code":0,"elapsed_ms":17,"stdout":"cache-hit\n","stderr":""}
{"task":"cascade-demo","step":"verify","attempt":1,"max_attempts":1,"status":"ok","exit_code":0,"elapsed_ms":11,"stdout":"all green\n","stderr":""}
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=5 executed=5 passed=5 failed=0 skipped=0 refused=0

$ blood build blood_task_runner_cli.main
ok: built blood_task_runner_cli.main -> blood_task_runner_cli
```

The suite covers task JSON parsing with defaults, retry-until-success with attempt counts, exhausted
retries stopping the task and skipping the rest, ordered success, and the JSONL step log.

![cascade running in a terminal](docs/screenshot.png)

## Originality

No Blood tool reviewed (`blood`, `blood-agents`, `blood-mcp`, `blood-agent-journal`,
`blood-eval-harness`) runs a JSON task of ordered steps with per-step retries, a skipped-step
tail and a JSONL step log per attempt — this is the first.

## Site

[novaterraventures.digital/cascade](https://novaterraventures.digital/cascade/)

## License

MIT © NovaTerra Ventures LLC. See [LICENSE](LICENSE).
