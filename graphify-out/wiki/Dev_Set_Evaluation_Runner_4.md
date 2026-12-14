# Dev Set Evaluation Runner

> 28 nodes

## Key Concepts

- **Agent** (32 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.remedy()** (12 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.output_limit()** (5 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.path()** (5 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.room()** (4 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.bash()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.drop_effort()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.edit_file()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.learn_context()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.read_file()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.shrink_output()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.use_max_tokens()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.use_responses()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.write_file()** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Adjusts request parameters for the next call after a bad request. Args: error:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Switches to the Responses API if a Chat Completions 400 points there. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Switches to `max_tokens` if `error` rejects `max_completion_tokens`. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Stops sending `reasoning_effort` once an endpoint refuses it. A model without…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Lowers `output_ceiling` when `error` indicates a smaller output limit. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Extracts context window and prompt token counts from `error`. Args: error:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Returns remaining output token capacity in the known context window. Returns:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Computes the max output tokens to request on the next completion call. Returns:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Resolves `path` relative to `self.session.workdir` if not absolute. Args: path:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Executes `command` with bash in the task container. Args: command: Shell…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Reads a UTF-8 text file from `path` in the task container. Args: path: File…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- *... and 3 more nodes in this community*

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_49.md) (9 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_3.md) (4 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_8.md) (3 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_3.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_41.md) (2 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_2.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_10.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/local-model/serve.py`

## Audit Trail

- EXTRACTED: 61 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*