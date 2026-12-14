# Submission Kit & Validation

> 23 nodes

## Key Concepts

- **__main__.py** (26 connections) — `ple-main/kit/__main__.py`
- **check()** (15 connections) — `ple-main/kit/check.py`
- **main()** (12 connections) — `ple-main/kit/__main__.py`
- **kit/__init__.py** (10 connections) — `ple-main/kit/__init__.py`
- **stops_on_signals()** (6 connections) — `ple-main/kit/check.py`
- **cmd_validate()** (6 connections) — `ple-main/kit/__main__.py`
- **read_env_file()** (5 connections) — `ple-main/kit/check.py`
- **cmd_build()** (5 connections) — `ple-main/kit/__main__.py`
- **tolerant_output()** (4 connections) — `ple-main/kit/check.py`
- **cmd_check()** (4 connections) — `ple-main/kit/__main__.py`
- **.kept()** (3 connections) — `ple-main/kit/check.py`
- **cmd_models()** (3 connections) — `ple-main/kit/__main__.py`
- **Configures `stdout` and `stderr` to backslash-escape unencodable chars.…** (1 connections) — `ple-main/kit/check.py`
- **Converts `SIGTERM` and `SIGHUP` into `KeyboardInterrupt` for cleanup. Restores…** (1 connections) — `ple-main/kit/check.py`
- **Runs `kit check` on `src`, writes `check.json`, and returns an exit code. Args:…** (1 connections) — `ple-main/kit/check.py`
- **Parses `--env-file` settings for a local run using `python-dotenv`. Reads local…** (1 connections) — `ple-main/kit/check.py`
- **Returns the `docker` command to remove containers kept with `--keep`. Returns:…** (1 connections) — `ple-main/kit/check.py`
- **Builds the submission bundle and serve image. Args: a: Parsed CLI arguments.…** (1 connections) — `ple-main/kit/__main__.py`
- **CLI entry point for the PLEBench submission kit. Runs a submission entry…** (1 connections) — `ple-main/kit/__main__.py`
- **Runs the full submission check (build, smoke test, and artifact review). Args:…** (1 connections) — `ple-main/kit/__main__.py`
- **Lists the available `google-cloud` models and supported custom providers. Args:…** (1 connections) — `ple-main/kit/__main__.py`
- **Parses CLI arguments and dispatches the selected kit subcommand. Args: argv:…** (1 connections) — `ple-main/kit/__main__.py`
- **Validates `submission.yaml` without Docker. An entry on a model of your own…** (1 connections) — `ple-main/kit/__main__.py`

## Relationships

- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_2.md) (6 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (6 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_5.md) (5 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_6.md) (4 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (3 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (3 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (3 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_2.md) (3 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (3 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_9.md) (2 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_11.md) (2 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner.md) (2 shared connections)

## Source Files

- `ple-main/kit/__init__.py`
- `ple-main/kit/__main__.py`
- `ple-main/kit/check.py`

## Audit Trail

- EXTRACTED: 74 (89%)
- INFERRED: 9 (11%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*