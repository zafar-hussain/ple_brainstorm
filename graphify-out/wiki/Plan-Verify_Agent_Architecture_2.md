# Plan-Verify Agent Architecture

> 11 nodes

## Key Concepts

- **run_process()** (10 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **lines()** (5 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **_stop()** (4 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Finished** (3 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **pump_err()** (2 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **pump_out()** (2 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **feed()** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Exit status and captured stderr tail of a finished agent subprocess.** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Yields lines from `stream` without line breaks, skipping oversized lines.…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Runs an agent subprocess until exit, cancellation, or `stop_before_sec`.…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Stops `proc`'s process group with `SIGTERM`, escalating to `SIGKILL`. Waits up…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (4 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_13.md) (2 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_7.md) (1 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/custom-openai/taskbridge.py`

## Audit Trail

- EXTRACTED: 20 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*