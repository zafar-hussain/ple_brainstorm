# PLE Benchmark Paper & Curation

> 24 nodes

## Key Concepts

- **Any** (21 connections)
- **TaskError** (12 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.request()** (10 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.http()** (8 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **_text()** (8 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.exec()** (7 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **_frame()** (6 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **_seconds()** (6 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.read_result()** (6 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.write_file()** (5 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **mcp_allows()** (4 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.read_file()** (4 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Sends one protocol request and awaits its matching result frame. Omits fields…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Runs `bash -c command` inside the task container in `workdir`. Args: command:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Reads the entire contents of `path` from the task container. Args: path: File…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Sends a `read_file` request and returns the raw evaluator result. Args: path:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Writes `data` to `path` in the task container in `WRITE_CHUNK` parts. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Performs an HTTP request inside the task container to an MCP server. Args: url:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Serializes `message` as JSON and checks that it fits within `MAX_FRAME`. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Validates that `value` is a non-empty UTF-8 string without NUL bytes. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Clamps a timeout value to `1..MAX_TIMEOUT_SEC` (or `120` when `None`). Compares…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Checks whether `url` is permitted by the evaluator's MCP server rules. Allows…** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`
- **Raised when the evaluator returns `ok: false` or a request is invalid.** (1 connections) — `ple-main/sample_submissions/local-model/taskbridge.py`

## Relationships

- [Sample Submissions Local](Sample_Submissions_Local_10.md) (11 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_8.md) (10 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_5.md) (5 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_9.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_8.md) (2 shared connections)

## Source Files

- `ple-main/sample_submissions/local-model/taskbridge.py`

## Audit Trail

- EXTRACTED: 70 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*