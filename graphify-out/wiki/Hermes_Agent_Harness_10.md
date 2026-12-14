# Hermes Agent Harness

> 23 nodes

## Key Concepts

- **plan-verify/serve.py** (16 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **agent()** (6 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **solve()** (6 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **recover()** (4 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **run_tool()** (4 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **openai** (4 connections)
- **clip()** (3 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **conversation()** (3 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **marked()** (3 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **shorten()** (3 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **tool()** (2 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **time_for()** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **until()** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Builds an OpenAI function-tool definition dictionary. Args: name: Tool function…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Plan-work-verify harness running three specialized agent roles per task. 1. The…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Truncates `text` in the middle if it exceeds `RESULT_CHARS` characters. Args:…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Returns the messages a model call sends. For Claude, this is a copy whose…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Executes a single tool call in the task container and returns its output.…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Handles a failed model call and returns whether to retry. On a 400 context-…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Truncates the older half of long tool results to `CUT_KEEP` characters.…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Creates the initial `[system, user]` message list for a role. Args: system:…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Runs the tool-calling loop on `messages` until the model answers. Prompts the…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`
- **Executes the planner, worker, and verifier loop for `session`. Args: session:…** (1 connections) — `ple-main/sample_submissions/plan-verify/serve.py`

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_2.md) (1 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (1 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_17.md) (1 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_5.md) (1 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_3.md) (1 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_8.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/plan-verify/serve.py`

## Audit Trail

- EXTRACTED: 37 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*