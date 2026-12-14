# Submission Kit & Validation

> 13 nodes

## Key Concepts

- **_read_request()** (8 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **BadRequest** (7 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **_chunked()** (6 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **._handle()** (6 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **_fields()** (5 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **StreamReader** (4 connections)
- **StreamWriter** (2 connections)
- **.__init__()** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Raised when the relay rejects an HTTP request and closes the connection.** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Parses HTTP header or trailer lines into `(name, value)` pairs. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Reads and validates a single HTTP/1.x request from `reader`. Supports `Content-…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Reads an HTTP chunked-transfer body and validates any trailing headers. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Handles a single local HTTP connection from a subprocess client. Args: reader:…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (4 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_9.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_3.md) (1 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_2.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/custom-openai/taskbridge.py`

## Audit Trail

- EXTRACTED: 26 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*