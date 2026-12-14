# Submission Kit & Validation

> 7 nodes

## Key Concepts

- **.run_tool()** (6 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.find_mcp()** (4 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **clip()** (4 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **score()** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Finds MCP tools matching `query` and formats their schemas. Returns as many…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Dispatches a tool call by `name` and returns its clipped text output. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Truncates `text` in the middle if it exceeds `limit` characters. Args: text:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`

## Relationships

- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_4.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_3.md) (2 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_3.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_49.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/local-model/serve.py`

## Audit Trail

- EXTRACTED: 11 (92%)
- INFERRED: 1 (8%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*