# Minimal Tool-Loop Harness

> 16 nodes

## Key Concepts

- **.complete()** (10 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.run()** (10 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.finish()** (6 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **visible()** (6 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **parse_arguments()** (5 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **OutOfTime** (4 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **StreamCut** (4 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **reject()** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Exception** (1 connections)
- **Streams one model completion with retries and context-limit recovery. Stops…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Parses a tool call's arguments into a dict or returns an error string. Rewrites…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Strips `<think>...</think>` reasoning blocks from `text`. Args: text: Assistant…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Raised when retrying a failed model call would exceed the time budget.** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Raised when an SSE stream ends before reporting a finish reason. Indicates a…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Runs the agent tool-calling loop until the task is complete. Returns: The final…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Prompts the model for a final summary without tools when time is up. Args: why:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`

## Relationships

- [Sample Submissions Opus](Sample_Submissions_Opus_3.md) (6 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_49.md) (4 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_4.md) (4 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_2.md) (3 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_8.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_8.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_41.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/local-model/serve.py`

## Audit Trail

- EXTRACTED: 36 (97%)
- INFERRED: 1 (3%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*