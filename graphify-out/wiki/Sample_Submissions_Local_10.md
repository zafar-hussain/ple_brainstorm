# Sample Submissions Local

> 15 nodes

## Key Concepts

- **Session** (20 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.send()** (8 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **positive_int()** (5 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.usage()** (4 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.log()** (3 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **._send()** (3 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.time_left()** (2 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Returns remaining seconds before the task deadline, or `None`.** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Serializes `message` and sends it over the WebSocket. Args: message: Protocol…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Sends a pre-serialized JSON frame over the WebSocket under a lock. Args: frame:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Parses a positive integer from a tool argument, falling back to `default`.…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Sends a progress log message (up to 20,000 characters) to the evaluator. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Reports token usage for a model call to the evaluator. Args: model: Model…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Handles a single evaluator WebSocket connection from `task` to `done`. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **One task session; requests may run concurrently and await their results.** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`

## Relationships

- [PLE Benchmark Paper & Curation](PLE_Benchmark_Paper_&_Curation.md) (11 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_8.md) (4 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_5.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_9.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_8.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_4.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/local-model/taskbridge.py`

## Audit Trail

- EXTRACTED: 36 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*