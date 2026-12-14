# Antigravity Gemini Agent Harness

> 23 nodes

## Key Concepts

- **ServeAgent** (22 connections) — `ple-main/kit/harbor_agent.py`
- **._write()** (6 connections) — `ple-main/kit/harbor_agent.py`
- **._late_teardown()** (5 connections) — `ple-main/kit/harbor_agent.py`
- **._log_files()** (5 connections) — `ple-main/kit/harbor_agent.py`
- **._populate()** (5 connections) — `ple-main/kit/harbor_agent.py`
- **.__init__()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **.populate_context_post_run()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **._teardown()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **._trajectory()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **.version()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **.name()** (2 connections) — `ple-main/kit/harbor_agent.py`
- **BaseAgent** (1 connections)
- **Harbor agent that manages a submission's serve stack and relays a trial.** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Initializes ServeAgent with container stack or external server settings. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Returns the registered Harbor agent name.** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Returns the agent version string combining harness and image or URL.** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Collects serve and egress container logs and stops the stack. Never raises so…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Builds the ATIF trajectory JSON string from `self.outcome`. Returns: Formatted…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Populates `context` with token counts, metadata, and log files. Never raises so…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Writes token usage, metadata, console output, and logs for `context`. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Tears down a stack that `run()` never reached and writes its logs.** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Returns a mapping of log filenames to lazy UTF-8 decoder callables.** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Writes each file in `files` to `self.logs_dir` without following links. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_31.md) (6 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_38.md) (2 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_6.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_39.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_19.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_15.md) (1 shared connections)

## Source Files

- `ple-main/kit/harbor_agent.py`

## Audit Trail

- EXTRACTED: 43 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*