# Submission Kit & Validation

> 8 nodes

## Key Concepts

- **asks_judge()** (9 connections) — `ple-main/eval/run.py`
- **_task_data()** (8 connections) — `ple-main/eval/run.py`
- **reward_scale()** (7 connections) — `ple-main/eval/run.py`
- **TaskError** (6 connections) — `ple-main/eval/run.py`
- **Raised when a task's `task.toml`, `reward_scale` or grading is invalid.** (1 connections) — `ple-main/eval/run.py`
- **Reads `task.toml` and its `[metadata]` table. Args: task: Path to the task…** (1 connections) — `ple-main/eval/run.py`
- **Returns the reward scale for a perfect result from `task.toml`. Reads…** (1 connections) — `ple-main/eval/run.py`
- **Returns whether the task's verifier uses an LLM judge. Reads `[metadata]…** (1 connections) — `ple-main/eval/run.py`

## Relationships

- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (5 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_10.md) (4 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_11.md) (2 shared connections)

## Source Files

- `ple-main/eval/run.py`

## Audit Trail

- EXTRACTED: 25 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*