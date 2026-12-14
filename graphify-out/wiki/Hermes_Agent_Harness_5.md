# Hermes Agent Harness

> 20 nodes

## Key Concepts

- **TaskError** (12 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.request()** (10 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.http()** (8 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **_text()** (8 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.exec()** (7 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **_frame()** (6 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **_seconds()** (6 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.read_result()** (6 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.write_file()** (5 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.read_file()** (4 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Sends one protocol request and awaits its matching result frame. Omits fields…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Runs `bash -c command` inside the task container in `workdir`. Args: command:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Reads the entire contents of `path` from the task container. Args: path: File…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Sends a `read_file` request and returns the raw evaluator result. Args: path:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Writes `data` to `path` in the task container in `WRITE_CHUNK` parts. Args:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Performs an HTTP request inside the task container to an MCP server. Args: url:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Serializes `message` as JSON and checks that it fits within `MAX_FRAME`. Args:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Validates that `value` is a non-empty UTF-8 string without NUL bytes. Args:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Clamps a timeout value to `1..MAX_TIMEOUT_SEC` (or `120` when `None`). Compares…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Raised when the evaluator returns `ok: false` or a request is invalid.** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_13.md) (12 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_28.md) (8 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_6.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_9.md) (2 shared connections)

## Source Files

- `ple-main/sample_submissions/pi-opus/taskbridge.py`

## Audit Trail

- EXTRACTED: 53 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*