# Submission Kit & Validation

> 13 nodes

## Key Concepts

- **Cancelled** (6 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **_session()** (6 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **serve_forever()** (5 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **run()** (4 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **_final()** (3 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **._read()** (3 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Exception** (3 connections)
- **on_connect()** (2 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Reads evaluator frames and dispatches results to waiting futures. Skips frames…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Truncates `text` to `MAX_FINAL_CHARS` so `done` fits in one frame. Args: text:…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Listens for evaluator WebSocket connections on `port` indefinitely. Args:…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Serves `handler(session)` on `$PORT` until interrupted. Args: handler: Async…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Raised when the evaluator cancels the task or closes the connection.** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`

## Relationships

- [Serve Protocol RPC Interface](Serve_Protocol_RPC_Interface.md) (7 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (5 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_12.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/agy-gemini/taskbridge.py`

## Audit Trail

- EXTRACTED: 24 (96%)
- INFERRED: 1 (4%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*