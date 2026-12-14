# Custom OpenAI Agent Harness

> 21 nodes

## Key Concepts

- **Any** (21 connections)
- **TaskError** (12 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.request()** (10 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.http()** (8 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **_text()** (8 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.exec()** (7 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **_frame()** (6 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **_seconds()** (6 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.read_result()** (6 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **.write_file()** (5 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **mcp_allows()** (4 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Sends one protocol request and awaits its matching result frame. Omits fields…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Runs `bash -c command` inside the task container in `workdir`. Args: command:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Sends a `read_file` request and returns the raw evaluator result. Args: path:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Writes `data` to `path` in the task container in `WRITE_CHUNK` parts. Args:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Performs an HTTP request inside the task container to an MCP server. Args: url:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Serializes `message` as JSON and checks that it fits within `MAX_FRAME`. Args:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Validates that `value` is a non-empty UTF-8 string without NUL bytes. Args:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Clamps a timeout value to `1..MAX_TIMEOUT_SEC` (or `120` when `None`). Compares…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Checks whether `url` is permitted by the evaluator's MCP server rules. Allows…** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`
- **Raised when the evaluator returns `ok: false` or a request is invalid.** (1 connections) — `ple-main/sample_submissions/hermes-opus/taskbridge.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_22.md) (12 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (5 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_2.md) (5 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_7.md) (5 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_7.md) (2 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_3.md) (2 shared connections)

## Source Files

- `ple-main/sample_submissions/hermes-opus/taskbridge.py`

## Audit Trail

- EXTRACTED: 67 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*