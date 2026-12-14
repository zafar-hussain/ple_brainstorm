# Submission Kit & Validation

> 14 nodes

## Key Concepts

- **Session** (20 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.send()** (8 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.usage()** (4 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.log()** (3 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **._send()** (3 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.time_left()** (2 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Returns remaining seconds before the task deadline, or `None`.** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Serializes `message` and sends it over the WebSocket. Args: message: Protocol…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Sends a pre-serialized JSON frame over the WebSocket under a lock. Args: frame:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Sends a progress log message (up to 20,000 characters) to the evaluator. Args:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Reports token usage for a model call to the evaluator. Args: model: Model…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Handles a single evaluator WebSocket connection from `task` to `done`. Args:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **One task session; requests may run concurrently and await their results.** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`

## Relationships

- [Hermes Agent Harness](Hermes_Agent_Harness_5.md) (8 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_13.md) (6 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_8.md) (1 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_6.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_9.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/pi-opus/taskbridge.py`

## Audit Trail

- EXTRACTED: 33 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*