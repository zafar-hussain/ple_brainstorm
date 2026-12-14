# Submission Kit & Validation

> 18 nodes

## Key Concepts

- **Session** (20 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.send()** (8 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **positive_int()** (4 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.read_file()** (4 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.usage()** (4 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.log()** (3 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **._send()** (3 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.time_left()** (2 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Returns remaining seconds before the task deadline, or `None`.** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Serializes `message` and sends it over the WebSocket. Args: message: Protocol…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Sends a pre-serialized JSON frame over the WebSocket under a lock. Args: frame:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Parses a positive integer from a tool argument, falling back to `default`.…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Reads the entire contents of `path` from the task container. Args: path: File…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Sends a progress log message (up to 20,000 characters) to the evaluator. Args:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Reports token usage for a model call to the evaluator. Args: model: Model…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Handles a single evaluator WebSocket connection from `task` to `done`. Args:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **One task session; requests may run concurrently and await their results.** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_6.md) (12 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_2.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_7.md) (1 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_7.md) (1 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_3.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/hermes-opus/taskbridge.py`

## Audit Trail

- EXTRACTED: 39 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*