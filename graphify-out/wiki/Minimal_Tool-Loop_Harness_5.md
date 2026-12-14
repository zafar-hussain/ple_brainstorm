# Minimal Tool-Loop Harness

> 15 nodes

## Key Concepts

- **Session** (20 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.send()** (8 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **positive_int()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.usage()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.log()** (3 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **._send()** (3 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.time_left()** (2 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Returns remaining seconds before the task deadline, or `None`.** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Serializes `message` and sends it over the WebSocket. Args: message: Protocol…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Sends a pre-serialized JSON frame over the WebSocket under a lock. Args: frame:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Parses a positive integer from a tool argument, falling back to `default`.…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Sends a progress log message (up to 20,000 characters) to the evaluator. Args:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Reports token usage for a model call to the evaluator. Args: model: Model…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Handles a single evaluator WebSocket connection from `task` to `done`. Args:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **One task session; requests may run concurrently and await their results.** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_16.md) (11 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (3 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_3.md) (2 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_7.md) (1 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_4.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/minimal/taskbridge.py`

## Audit Trail

- EXTRACTED: 35 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*