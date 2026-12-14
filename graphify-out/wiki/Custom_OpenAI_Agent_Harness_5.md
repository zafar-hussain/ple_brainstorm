# Custom OpenAI Agent Harness

> 26 nodes

## Key Concepts

- **Agent** (32 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.remedy()** (12 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.output_limit()** (5 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.path()** (5 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.room()** (4 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.drop_effort()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.edit_file()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.learn_context()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.read_file()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.shrink_output()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.use_max_tokens()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.use_responses()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.write_file()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Adjusts request parameters for the next call after a bad request. Args: error:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Switches to the Responses API if a Chat Completions 400 points there. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Switches to `max_tokens` if `error` rejects `max_completion_tokens`. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Stops sending `reasoning_effort` once an endpoint refuses it. A model without…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Lowers `output_ceiling` when `error` indicates a smaller output limit. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Extracts context window and prompt token counts from `error`. Args: error:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Returns remaining output token capacity in the known context window. Returns:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Computes the max output tokens to request on the next completion call. Returns:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Resolves `path` relative to `self.session.workdir` if not absolute. Args: path:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Reads a UTF-8 text file from `path` in the task container. Args: path: File…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Writes or appends `content` to `path` in the task container. Args: path:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Replaces `old_text` with `new_text` in `path` inside the task container. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- *... and 1 more nodes in this community*

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_36.md) (7 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_7.md) (4 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_8.md) (3 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_5.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_40.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_5.md) (2 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture.md) (2 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_9.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/custom-openai/serve.py`

## Audit Trail

- EXTRACTED: 59 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*