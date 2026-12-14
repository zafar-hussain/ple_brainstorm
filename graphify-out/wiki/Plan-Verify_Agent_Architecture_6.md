# Plan-Verify Agent Architecture

> 15 nodes

## Key Concepts

- **Session** (20 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **.send()** (8 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **positive_int()** (4 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **.usage()** (4 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **.log()** (3 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **._send()** (3 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **.time_left()** (2 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **Returns remaining seconds before the task deadline, or `None`.** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **Serializes `message` and sends it over the WebSocket. Args: message: Protocol…** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **Sends a pre-serialized JSON frame over the WebSocket under a lock. Args: frame:…** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **Parses a positive integer from a tool argument, falling back to `default`.…** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **Sends a progress log message (up to 20,000 characters) to the evaluator. Args:…** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **Reports token usage for a model call to the evaluator. Args: model: Model…** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **Handles a single evaluator WebSocket connection from `task` to `done`. Args:…** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`
- **One task session; requests may run concurrently and await their results.** (1 connections) — `ple-main/sample_submissions/plan-verify/taskbridge.py`

## Relationships

- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_5.md) (11 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_17.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_25.md) (1 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_7.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_10.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/plan-verify/taskbridge.py`

## Audit Trail

- EXTRACTED: 35 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*