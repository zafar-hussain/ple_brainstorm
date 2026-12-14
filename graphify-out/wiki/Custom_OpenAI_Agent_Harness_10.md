# Custom OpenAI Agent Harness

> 31 nodes

## Key Concepts

- **Any** (40 connections)
- **outcome()** (16 connections) — `ple-main/eval/run.py`
- **run_attempts()** (14 connections) — `ple-main/eval/run.py`
- **regrade_by_replay()** (13 connections) — `ple-main/eval/run.py`
- **never_started()** (8 connections) — `ple-main/eval/run.py`
- **read_json()** (8 connections) — `ple-main/eval/run.py`
- **trials_by_task()** (7 connections) — `ple-main/eval/run.py`
- **checkpoints()** (6 connections) — `ple-main/eval/run.py`
- **_ending()** (6 connections) — `ple-main/eval/run.py`
- **_has_content()** (6 connections) — `ple-main/eval/run.py`
- **trial_exception()** (6 connections) — `ple-main/eval/run.py`
- **finite()** (5 connections) — `ple-main/eval/run.py`
- **replay_folder()** (5 connections) — `ple-main/eval/run.py`
- **_seconds()** (4 connections) — `ple-main/eval/run.py`
- **_tokens()** (4 connections) — `ple-main/eval/run.py`
- **watch()** (3 connections) — `ple-main/eval/run.py`
- **keep()** (1 connections) — `ple-main/eval/run.py`
- **Computes elapsed seconds between `started_at` and `finished_at` timestamps.…** (1 connections) — `ple-main/eval/run.py`
- **Returns whether an ATIF message contains any non-whitespace text. Args:…** (1 connections) — `ple-main/eval/run.py`
- **Returns whether ATIF metrics report any positive token count. Args: metrics: A…** (1 connections) — `ple-main/eval/run.py`
- **Returns whether the harness failed before its model produced any output.…** (1 connections) — `ple-main/eval/run.py`
- **Returns the normalized exception type recorded in a trial's `result.json`.…** (1 connections) — `ple-main/eval/run.py`
- **Evaluates a single trial directory according to leaderboard grading rules.…** (1 connections) — `ple-main/eval/run.py`
- **Finds completed trial directories in `job` keyed by task ID. Trials with…** (1 connections) — `ple-main/eval/run.py`
- **Periodically checkpoints completed trial results while a Harbor job runs. Polls…** (1 connections) — `ple-main/eval/run.py`
- *... and 6 more nodes in this community*

## Relationships

- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (17 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (17 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (11 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_23.md) (10 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_27.md) (6 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_6.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_11.md) (2 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_7.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_5.md) (2 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_2.md) (1 shared connections)

## Source Files

- `ple-main/eval/run.py`

## Audit Trail

- EXTRACTED: 117 (98%)
- INFERRED: 2 (2%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*