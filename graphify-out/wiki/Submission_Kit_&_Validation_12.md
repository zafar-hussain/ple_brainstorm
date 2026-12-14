# Submission Kit & Validation

> 28 nodes

## Key Concepts

- **Relay** (11 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **_read_request()** (8 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **BadRequest** (7 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **_chunked()** (6 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **._handle()** (6 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **_fields()** (5 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **._route()** (5 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **mcp_target()** (4 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **._mcp()** (4 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **StreamReader** (4 connections)
- **.env()** (2 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **.mcp_url()** (2 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **StreamWriter** (2 connections)
- **.__aenter__()** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **.__init__()** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **.__aexit__()** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Raised when the relay rejects an HTTP request and closes the connection.** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Parses HTTP header or trailer lines into `(name, value)` pairs. Args:…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Reads and validates a single HTTP/1.x request from `reader`. Supports `Content-…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Reads an HTTP chunked-transfer body and validates any trailing headers. Args:…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Local HTTP relay giving subprocess agents access to the task container. Exposes…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Returns the local relay proxy URL for the task MCP server `name`. Args: name:…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Returns an environment dictionary with `TASK_RELAY_URL` and `NO_PROXY`. Args:…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- **Handles a single local HTTP connection from a subprocess client. Args: reader:…** (1 connections) — `ple-main/sample_submissions/agy-gemini/taskbridge.py`
- *... and 3 more nodes in this community*

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (6 shared connections)
- [Serve Protocol RPC Interface](Serve_Protocol_RPC_Interface.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_29.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_2.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_30.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/agy-gemini/taskbridge.py`

## Audit Trail

- EXTRACTED: 47 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*