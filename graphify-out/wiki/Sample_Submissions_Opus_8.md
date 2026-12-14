# Sample Submissions Opus

> 27 nodes

## Key Concepts

- **Path** (54 connections)
- **build_image()** (12 connections) — `ple-main/eval/run.py`
- **task_image()** (8 connections) — `ple-main/eval/run.py`
- **tasks_or_exit()** (8 connections) — `ple-main/eval/run.py`
- **locked()** (8 connections) — `ple-main/kit/build.py`
- **saved_result()** (7 connections) — `ple-main/eval/run.py`
- **harness_at_start()** (7 connections) — `ple-main/eval/run.py`
- **recorded_tasks()** (7 connections) — `ple-main/eval/run.py`
- **_record_rows()** (5 connections) — `ple-main/eval/run.py`
- **trial_path()** (4 connections) — `ple-main/eval/run.py`
- **attempt_logs()** (4 connections) — `ple-main/eval/run.py`
- **_grader_said()** (4 connections) — `ple-main/eval/run.py`
- **tree_sha256()** (4 connections) — `ple-main/eval/run.py`
- **_written_by_verifier()** (4 connections) — `ple-main/eval/run.py`
- **Builds the task's Docker image once and returns its tag. Builds…** (1 connections) — `ple-main/eval/run.py`
- **Checks whether `path` is a regular file (not a symlink) inside `trial`.…** (1 connections) — `ple-main/eval/run.py`
- **Returns the last non-empty line from `GRADER_FAILED.txt`, truncated. Args:…** (1 connections) — `ple-main/eval/run.py`
- **Returns `harbor.log` paths from `attempt<N>` folders in attempt order. Args:…** (1 connections) — `ple-main/eval/run.py`
- **Resolves task directories for `ids` or exits on error. Args: ids: Task IDs to…** (1 connections) — `ple-main/eval/run.py`
- **Resolves a trial path inside `run_dir` from its `attempt<N>` segment. Ensures a…** (1 connections) — `ple-main/eval/run.py`
- **Reconstructs a `Result` from a `results.json` task entry. Args: row: Dictionary…** (1 connections) — `ple-main/eval/run.py`
- **Merges updated task `rows` into existing `export.json` rows in `out`. Args:…** (1 connections) — `ple-main/eval/run.py`
- **Reads harness provenance metadata for the manifest before a run starts. Exits…** (1 connections) — `ple-main/eval/run.py`
- **Builds the submission's container image and records harness provenance.…** (1 connections) — `ple-main/eval/run.py`
- **Computes the SHA-256 digest of all regular files in a task folder. Hashes a…** (1 connections) — `ple-main/eval/run.py`
- *... and 2 more nodes in this community*

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_10.md) (17 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (14 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (13 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_5.md) (12 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_23.md) (8 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_11.md) (8 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_6.md) (3 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_6.md) (2 shared connections)
- [Serve Protocol RPC Interface](Serve_Protocol_RPC_Interface_3.md) (2 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (2 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_2.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_24.md) (1 shared connections)

## Source Files

- `ple-main/eval/run.py`
- `ple-main/kit/build.py`

## Audit Trail

- EXTRACTED: 118 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*