# Artifact Export & Packaging

> 10 nodes

## Key Concepts

- **.complete()** (10 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.run()** (10 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.finish()** (6 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **visible()** (6 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **time_share()** (4 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`
- **Streams one model completion with retries and context-limit recovery. Stops…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Strips `<think>...</think>` reasoning blocks from `text`. Args: text: Assistant…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Runs the agent tool-calling loop until the task is complete. Returns: The final…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Prompts the model for a final summary without tools when time is up. Args: why:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Computes how much of `left` seconds to spend while reserving `reserve`. When…** (1 connections) — `ple-main/sample_submissions/custom-openai/taskbridge.py`

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_5.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_5.md) (3 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_5.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_36.md) (3 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_8.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_40.md) (1 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_2.md) (1 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/custom-openai/serve.py`
- `ple-main/sample_submissions/custom-openai/taskbridge.py`

## Audit Trail

- EXTRACTED: 30 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*