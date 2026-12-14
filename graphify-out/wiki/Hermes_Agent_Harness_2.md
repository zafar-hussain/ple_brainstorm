# Hermes Agent Harness

> 10 nodes

## Key Concepts

- **.stream()** (13 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **stream_error()** (9 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **StreamBadRequest** (4 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **CutOff** (3 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **field()** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **OpenAIError** (1 connections)
- **Streams a single chat completion call up to `reserve` seconds before end. If…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Raised when a streamed reply is cut off by its per-call deadline.** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Raised when an SSE stream reports a non-retryable bad request error. OpenAI…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`
- **Classifies an in-stream error object as a bad request or a truncated stream.…** (1 connections) — `ple-main/sample_submissions/local-model/serve.py`

## Relationships

- [Sample Submissions Opus](Sample_Submissions_Opus_3.md) (9 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_3.md) (3 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_4.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_49.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/local-model/serve.py`

## Audit Trail

- EXTRACTED: 24 (96%)
- INFERRED: 1 (4%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*