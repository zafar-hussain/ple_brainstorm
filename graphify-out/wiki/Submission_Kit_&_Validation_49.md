# Submission Kit & Validation

> 14 nodes

## Key Concepts

- **.compact()** (10 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.cut_unread()** (7 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.record()** (6 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.compact_at()** (5 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.estimate_prompt_tokens()** (5 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.report()** (5 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **.unread()** (5 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Returns the prompt token threshold at which to trigger compaction. Returns:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Estimates prompt token count at four JSON characters per token. Skips…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Updates `prompt_tokens` from `reply` and reports token usage. Args: reply:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Reports token usage from `reply` to the evaluator session if present. Args:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Returns tool result messages appended after the last assistant turn. Returns:…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Compacts conversation history without modifying unread tool results. First…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Truncates unread tool results as a last resort when context is full. Clips each…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`

## Relationships

- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_4.md) (9 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_3.md) (4 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_3.md) (3 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_2.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_41.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/local-model/serve.py`

## Audit Trail

- EXTRACTED: 34 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*