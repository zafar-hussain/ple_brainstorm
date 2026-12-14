# Minimal Tool-Loop Harness

> 11 nodes

## Key Concepts

- **.run()** (11 connections) — `ple-main/kit/harbor_agent.py`
- **_bounded_output()** (5 connections) — `ple-main/kit/harbor_agent.py`
- **bound_reads()** (4 connections) — `ple-main/kit/harbor_agent.py`
- **._workdir()** (4 connections) — `ple-main/kit/harbor_agent.py`
- **collect()** (2 connections) — `ple-main/kit/harbor_agent.py`
- **read()** (1 connections) — `ple-main/kit/harbor_agent.py`
- **ExecResult** (1 connections)
- **Reads up to `P.MAX_EXEC_READ_BYTES` from `process` stdout with a timeout.…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Wraps `environment._collect_buffered_output` to bound stdout reads. Commands…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Connects to the serve container, relays the task, and captures outputs. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Resolves the task container's initial working directory via `pwd`. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_4.md) (2 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_7.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_3.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_4.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_19.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_31.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_38.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_39.md) (1 shared connections)

## Source Files

- `ple-main/kit/harbor_agent.py`

## Audit Trail

- EXTRACTED: 21 (95%)
- INFERRED: 1 (5%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*