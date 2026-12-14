# Submission Kit & Validation

> 7 nodes

## Key Concepts

- **.run_tool()** (6 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.find_mcp()** (4 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **clip()** (4 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **score()** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Finds MCP tools matching `query` and formats their schemas. Returns as many…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Dispatches a tool call by `name` and returns its clipped text output. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Truncates `text` in the middle if it exceeds `limit` characters. Args: text:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_5.md) (2 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_5.md) (2 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_7.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_36.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/custom-openai/serve.py`

## Audit Trail

- EXTRACTED: 11 (92%)
- INFERRED: 1 (8%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*