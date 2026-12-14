# Submission Kit & Validation

> 18 nodes

## Key Concepts

- **Any** (9 connections)
- **._trial()** (7 connections) — `ple-main/kit/harbor_agent.py`
- **._agent_timeout()** (6 connections) — `ple-main/kit/harbor_agent.py`
- **._collect_hooks()** (6 connections) — `ple-main/kit/harbor_agent.py`
- **_toml()** (5 connections) — `ple-main/kit/harbor_agent.py`
- **._baseline()** (5 connections) — `ple-main/kit/harbor_agent.py`
- **task_collect_hooks()** (5 connections) — `ple-main/kit/harbor_agent.py`
- **agent_timeout()** (4 connections) — `ple-main/kit/harbor_agent.py`
- **task_agent_timeout()** (4 connections) — `ple-main/kit/harbor_agent.py`
- **Path** (1 connections)
- **Computes the agent phase time limit matching Harbor 0.20.0's `Trial`. Since…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Returns the standard `tomllib` module, falling back to `tomli` on 3.10.…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Records the pre-run deliverable listing for the trial's task. If listing fails,…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Reads the task's collect hooks (`task_collect_hooks`). Args: environment: The…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Parses `[agent].timeout_sec` from `task.toml` content. Args: text: Raw TOML…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Reads the trial's `config.json` and resolves its task directory. Falls back to…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Computes the agent phase timeout from `config.json` and `task.toml`. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Parses the `[verifier]` collect hooks for the task's own container. Harbor runs…** (1 connections) — `ple-main/kit/harbor_agent.py`

## Relationships

- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_7.md) (6 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_38.md) (2 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_6.md) (1 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_10.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_39.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_3.md) (1 shared connections)

## Source Files

- `ple-main/kit/harbor_agent.py`

## Audit Trail

- EXTRACTED: 38 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*