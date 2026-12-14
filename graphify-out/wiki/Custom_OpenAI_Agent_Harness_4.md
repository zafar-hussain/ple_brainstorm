# Custom OpenAI Agent Harness

> 13 nodes

## Key Concepts

- **Cancelled** (6 connections) — `ple-main/sample_submissions/taskbridge.py`
- **_session()** (6 connections) — `ple-main/sample_submissions/taskbridge.py`
- **serve_forever()** (5 connections) — `ple-main/sample_submissions/taskbridge.py`
- **run()** (4 connections) — `ple-main/sample_submissions/taskbridge.py`
- **_final()** (3 connections) — `ple-main/sample_submissions/taskbridge.py`
- **._read()** (3 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Exception** (3 connections)
- **on_connect()** (2 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Reads evaluator frames and dispatches results to waiting futures. Skips frames…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Truncates `text` to `MAX_FINAL_CHARS` so `done` fits in one frame. Args: text:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Listens for evaluator WebSocket connections on `port` indefinitely. Args:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Serves `handler(session)` on `$PORT` until interrupted. Args: handler: Async…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Raised when the evaluator cancels the task or closes the connection.** (1 connections) — `ple-main/sample_submissions/taskbridge.py`

## Relationships

- [Hermes Agent Harness](Hermes_Agent_Harness_4.md) (5 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (5 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_4.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_3.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/taskbridge.py`

## Audit Trail

- EXTRACTED: 24 (96%)
- INFERRED: 1 (4%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*