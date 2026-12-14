# Plan-Verify Agent Architecture

> 16 nodes

## Key Concepts

- **minimal/serve.py** (14 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **solve()** (5 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **recover()** (4 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **run_tool()** (4 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **clip()** (3 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **marked()** (3 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **shorten()** (3 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **tool()** (2 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **Truncates `text` in the middle if it exceeds `RESULT_CHARS` characters. Args:…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **Returns the messages a model call sends. For Claude, this is a copy whose…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **A minimal harness: one model, three tools, one loop. The model gets the task…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **Executes a single tool call in the task container and returns its output.…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **Handles a failed model call and returns whether to retry. On a 400 context-…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **Truncates the older half of long tool results to `CUT_KEEP` characters.…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **Runs the minimal tool-calling loop on `session` until completion. Args:…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`
- **Builds an OpenAI function-tool definition dictionary. Args: name: Tool function…** (1 connections) — `ple-main/sample_submissions/minimal/serve.py`

## Relationships

- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_2.md) (1 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (1 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_10.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/minimal/serve.py`

## Audit Trail

- EXTRACTED: 26 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*