# Submission Kit & Validation

> 20 nodes

## Key Concepts

- **_Run** (11 connections) — `ple-main/kit/check.py`
- **._task()** (8 connections) — `ple-main/kit/check.py`
- **outcome_record()** (7 connections) — `ple-main/kit/check.py`
- **.connect()** (6 connections) — `ple-main/kit/check.py`
- **Path** (6 connections)
- **.save_relay_log()** (5 connections) — `ple-main/kit/check.py`
- **crlf_scripts()** (5 connections) — `ple-main/kit/check.py`
- **.log()** (4 connections) — `ple-main/kit/relay.py`
- **.__init__()** (3 connections) — `ple-main/kit/check.py`
- **.save_log()** (3 connections) — `ple-main/kit/check.py`
- **Any** (3 connections)
- **Relay** (1 connections)
- **Runs the smoke or MCP task over `ws` and verifies the output file. Task errors…** (1 connections) — `ple-main/kit/check.py`
- **Holds one stage's serve stack, lazy task container, and relay state. `suffix`…** (1 connections) — `ple-main/kit/check.py`
- **Writes the relay's log of `o` to `relay<suffix>.log`; returns its path. Args:…** (1 connections) — `ple-main/kit/check.py`
- **Writes the serve container's output so far to `self.log` and returns it.…** (1 connections) — `ple-main/kit/check.py`
- **Connects a `relay.Relay` to the serve container for `stage`. Starts the task…** (1 connections) — `ple-main/kit/check.py`
- **Returns the scripts that `install` and `serve` name with CRLF line endings. A…** (1 connections) — `ple-main/kit/check.py`
- **Serializes a `relay.Outcome` into a JSON-compatible dictionary. Includes all…** (1 connections) — `ple-main/kit/check.py`
- **Returns the run's log lines, bounded at the head and tail.** (1 connections) — `ple-main/kit/relay.py`

## Relationships

- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (8 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_19.md) (4 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_34.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_2.md) (1 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_11.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_4.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_3.md) (1 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_8.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_5.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_44.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_10.md) (1 shared connections)

## Source Files

- `ple-main/kit/check.py`
- `ple-main/kit/relay.py`

## Audit Trail

- EXTRACTED: 45 (94%)
- INFERRED: 3 (6%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*