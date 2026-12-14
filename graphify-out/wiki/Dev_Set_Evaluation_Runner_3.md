# Dev Set Evaluation Runner

> 29 nodes

## Key Concepts

- **Checker** (25 connections) — `ple-main/kit/check.py`
- **Submission** (24 connections) — `ple-main/kit/spec.py`
- **._files()** (15 connections) — `ple-main/kit/check.py`
- **._running()** (12 connections) — `ple-main/kit/check.py`
- **._serve()** (12 connections) — `ple-main/kit/check.py`
- **.run()** (11 connections) — `ple-main/kit/check.py`
- **._stages()** (11 connections) — `ple-main/kit/check.py`
- **._start()** (9 connections) — `ple-main/kit/check.py`
- **._model()** (9 connections) — `ple-main/kit/check.py`
- **Runtime** (8 connections) — `ple-main/kit/check.py`
- **._artifacts()** (8 connections) — `ple-main/kit/check.py`
- **._mcp()** (8 connections) — `ple-main/kit/check.py`
- **._cancel()** (6 connections) — `ple-main/kit/check.py`
- **._refusal()** (4 connections) — `ple-main/kit/check.py`
- **._first()** (3 connections) — `ple-main/kit/check.py`
- **Validates repository structure, git state, submodules, and secrets. Args: sub:…** (1 connections) — `ple-main/kit/check.py`
- **Reviews the entry's `artifacts/` directory under evaluation server rules.…** (1 connections) — `ple-main/kit/check.py`
- **Returns the first `limit` of `lines`, then a line counting the rest. Args:…** (1 connections) — `ple-main/kit/check.py`
- **Starts a serve stack and registers it in `self.stacks`. Args: sub: Parsed…** (1 connections) — `ple-main/kit/check.py`
- **Manages a serve stack for a single stage and tears it down afterward. Ensures…** (1 connections) — `ple-main/kit/check.py`
- **Runs the model, listen, smoke, MCP, and cancel stages against `image`. Args:…** (1 connections) — `ple-main/kit/check.py`
- **Runs the model connectivity probe inside an isolated serve container. Probes…** (1 connections) — `ple-main/kit/check.py`
- **Formats the egress proxy's last refused or failed connection log line. Args:…** (1 connections) — `ple-main/kit/check.py`
- **Runs the MCP stage using `MCP_STUB` in a fresh stack and task container. Args:…** (1 connections) — `ple-main/kit/check.py`
- **Runs the optional `cancel` stage to verify graceful task cancellation. Args:…** (1 connections) — `ple-main/kit/check.py`
- *... and 4 more nodes in this community*

## Relationships

- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (9 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_20.md) (8 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_24.md) (6 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_11.md) (5 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_7.md) (4 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_11.md) (4 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_2.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_44.md) (3 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_2.md) (3 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_10.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (2 shared connections)

## Source Files

- `ple-main/kit/check.py`
- `ple-main/kit/spec.py`

## Audit Trail

- EXTRACTED: 116 (95%)
- INFERRED: 6 (5%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*