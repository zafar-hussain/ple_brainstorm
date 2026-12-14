# Hermes Agent Harness

> 24 nodes

## Key Concepts

- **Any** (21 connections)
- **TaskError** (12 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.request()** (10 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.http()** (8 connections) — `ple-main/sample_submissions/taskbridge.py`
- **_text()** (8 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.exec()** (7 connections) — `ple-main/sample_submissions/taskbridge.py`
- **_frame()** (6 connections) — `ple-main/sample_submissions/taskbridge.py`
- **_seconds()** (6 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.read_result()** (6 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.write_file()** (5 connections) — `ple-main/sample_submissions/taskbridge.py`
- **mcp_allows()** (4 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.read_file()** (4 connections) — `ple-main/sample_submissions/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Sends one protocol request and awaits its matching result frame. Omits fields…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Runs `bash -c command` inside the task container in `workdir`. Args: command:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Reads the entire contents of `path` from the task container. Args: path: File…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Sends a `read_file` request and returns the raw evaluator result. Args: path:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Writes `data` to `path` in the task container in `WRITE_CHUNK` parts. Args:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Performs an HTTP request inside the task container to an MCP server. Args: url:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Serializes `message` as JSON and checks that it fits within `MAX_FRAME`. Args:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Validates that `value` is a non-empty UTF-8 string without NUL bytes. Args:…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Clamps a timeout value to `1..MAX_TIMEOUT_SEC` (or `120` when `None`). Compares…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Checks whether `url` is permitted by the evaluator's MCP server rules. Allows…** (1 connections) — `ple-main/sample_submissions/taskbridge.py`
- **Raised when the evaluator returns `ok: false` or a request is invalid.** (1 connections) — `ple-main/sample_submissions/taskbridge.py`

## Relationships

- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_4.md) (11 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (5 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_4.md) (5 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_26.md) (5 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_7.md) (2 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness.md) (2 shared connections)

## Source Files

- `ple-main/sample_submissions/taskbridge.py`

## Audit Trail

- EXTRACTED: 70 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*