# Sample Submissions Taskbridge

> 15 nodes

## Key Concepts

- **Session** (20 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.send()** (8 connections) — `ple-main/sample_submissions/taskbridge.py`
- **positive_int()** (4 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.usage()** (4 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.log()** (3 connections) — `ple-main/sample_submissions/taskbridge.py`
- **._send()** (3 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.time_left()** (2 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Returns remaining seconds before the task deadline, or `None`.** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Serializes `message` and sends it over the WebSocket. Args: message: Protocol…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Sends a pre-serialized JSON frame over the WebSocket under a lock. Args: frame:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Parses a positive integer from a tool argument, falling back to `default`.…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Sends a progress log message (up to 20,000 characters) to the evaluator. Args:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Reports token usage for a model call to the evaluator. Args: model: Model…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Handles a single evaluator WebSocket connection from `task` to `done`. Args:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **One task session; requests may run concurrently and await their results.** (1 connections) — `ple-main/sample_submissions/taskbridge.py`

## Relationships

- [Hermes Agent Harness](Hermes_Agent_Harness_4.md) (11 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_4.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_26.md) (1 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_7.md) (1 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/taskbridge.py`

## Audit Trail

- EXTRACTED: 35 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*