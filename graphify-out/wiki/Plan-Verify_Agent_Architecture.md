# Plan-Verify Agent Architecture

> 11 nodes

## Key Concepts

- **Reply** (11 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.record()** (6 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.add_call()** (6 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.report()** (5 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **._another_call()** (4 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.__init__()** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Updates `prompt_tokens` from `reply` and reports token usage. Args: reply:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Reports token usage from `reply` to the evaluator session if present. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Accumulates a streamed chat-completion response and its tool calls.** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Adds one streamed tool-call delta to the accumulated calls. Groups deltas by…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Checks whether a nameless-ID delta for `name` starts a new tool call. Returns…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`

## Relationships

- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_5.md) (7 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_7.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_36.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_5.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_5.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/custom-openai/serve.py`

## Audit Trail

- EXTRACTED: 26 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*