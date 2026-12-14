# Submission Kit & Validation

> 14 nodes

## Key Concepts

- **run_harbor()** (14 connections) — `ple-main/eval/run.py`
- **guarded()** (5 connections) — `ple-main/eval/run.py`
- **wait_harbor()** (5 connections) — `ple-main/eval/run.py`
- **HarborFailed** (4 connections) — `ple-main/eval/run.py`
- **harbor()** (4 connections) — `ple-main/eval/run.py`
- **task_limits()** (4 connections) — `ple-main/eval/run.py`
- **RuntimeError** (1 connections)
- **Popen** (1 connections)
- **Locates the `harbor` CLI executable or exits if not installed. Returns: Path to…** (1 connections) — `ple-main/eval/run.py`
- **Raised when `harbor run` exits non-zero and leaves no trial result.** (1 connections) — `ple-main/eval/run.py`
- **Starts `cmd` under the `GUARD` process-group supervisor. The guard runs in its…** (1 connections) — `ple-main/eval/run.py`
- **Runs Harbor under `GUARD` and returns its exit code. Forwards a first…** (1 connections) — `ple-main/eval/run.py`
- **Builds the Docker Compose overlay for task container limits and labels. Applies…** (1 connections) — `ple-main/eval/run.py`
- **Executes a single `harbor run` invocation over `tasks` in `root`. Writes the…** (1 connections) — `ple-main/eval/run.py`

## Relationships

- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (6 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_10.md) (6 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_8.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_34.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_45.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_35.md) (1 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (1 shared connections)

## Source Files

- `ple-main/eval/run.py`

## Audit Trail

- EXTRACTED: 31 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*