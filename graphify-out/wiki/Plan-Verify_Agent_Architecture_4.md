# Plan-Verify Agent Architecture

> 25 nodes

## Key Concepts

- **relay.py** (55 connections) — `ple-main/kit/relay.py`
- **urllib_parse** (14 connections)
- **RequestError** (6 connections) — `ple-main/kit/relay.py`
- **OutputOverrun** (4 connections) — `ple-main/kit/relay.py`
- **fit_output()** (4 connections) — `ple-main/kit/relay.py`
- **errno** (4 connections)
- **cut_trailer()** (3 connections) — `ple-main/kit/relay.py`
- **cutter_mark()** (3 connections) — `ple-main/kit/relay.py`
- **read_error()** (3 connections) — `ple-main/kit/relay.py`
- **read_result()** (3 connections) — `ple-main/kit/relay.py`
- **read_script()** (3 connections) — `ple-main/kit/relay.py`
- **wrap()** (3 connections) — `ple-main/kit/relay.py`
- **.__str__()** (1 connections) — `ple-main/kit/relay.py`
- **ValueError** (1 connections)
- **Evaluator-side relay for the serve protocol. Connects to the harness over…** (1 connections) — `ple-main/kit/relay.py`
- **Raised when a request itself is invalid and cannot be executed. Covers harness-…** (1 connections) — `ple-main/kit/relay.py`
- **Raised when a command writes past `MAX_EXEC_READ_BYTES` to `docker exec`. The…** (1 connections) — `ple-main/kit/relay.py`
- **Builds the in-container wrapper command that runs `command` with a timeout.…** (1 connections) — `ple-main/kit/relay.py`
- **Finds the byte offset of the in-container cutter's `mark` within `data`.…** (1 connections) — `ple-main/kit/relay.py`
- **Trims valid UTF-8 `data` to fit within `P.MAX_OUTPUT_BYTES`. Keeps a head and…** (1 connections) — `ple-main/kit/relay.py`
- **Builds the shell script used to execute a `read_file` request. Validates that…** (1 connections) — `ple-main/kit/relay.py`
- **Processes the base64 payload and size returned by `read_script`. If `payload`…** (1 connections) — `ple-main/kit/relay.py`
- **Extracts a human-readable error message from a failed `read_script` run. Strips…** (1 connections) — `ple-main/kit/relay.py`
- **Splits the in-container cutter's trailer line from `raw` command output. Only…** (1 connections) — `ple-main/kit/relay.py`
- **inspect** (1 connections)

## Relationships

- [Sample Submissions Local](Sample_Submissions_Local_4.md) (11 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (10 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_19.md) (6 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_3.md) (5 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_14.md) (3 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_2.md) (3 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (2 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging.md) (2 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_2.md) (2 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (2 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_9.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_48.md) (2 shared connections)

## Source Files

- `ple-main/kit/relay.py`

## Audit Trail

- EXTRACTED: 92 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*