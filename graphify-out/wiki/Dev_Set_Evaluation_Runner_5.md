# Dev Set Evaluation Runner

> 26 nodes

## Key Concepts

- **Stack** (22 connections) — `ple-main/kit/stack.py`
- **cmd_up()** (21 connections) — `ple-main/kit/__main__.py`
- **_until_stopped()** (11 connections) — `ple-main/kit/__main__.py`
- **.state()** (9 connections) — `ple-main/kit/stack.py`
- **exit_wording()** (6 connections) — `ple-main/kit/stack.py`
- **.start()** (6 connections) — `ple-main/kit/stack.py`
- **exit_note()** (5 connections) — `ple-main/kit/stack.py`
- **._container()** (5 connections) — `ple-main/kit/stack.py`
- **.gone()** (5 connections) — `ple-main/kit/stack.py`
- **.stop()** (5 connections) — `ple-main/kit/stack.py`
- **Any** (5 connections)
- **.url()** (3 connections) — `ple-main/kit/stack.py`
- **.running()** (3 connections) — `ple-main/kit/stack.py`
- **.__init__()** (1 connections) — `ple-main/kit/stack.py`
- **Builds and starts the submission's server stack until stopped. Args: a: Parsed…** (1 connections) — `ple-main/kit/__main__.py`
- **Polls `st` until the serve or egress container stops or is removed. If Docker…** (1 connections) — `ple-main/kit/__main__.py`
- **Returns the container name for `"serve"` or `"egress"`.** (1 connections) — `ple-main/kit/stack.py`
- **Checks whether the `which` container is currently running. Args: which: Either…** (1 connections) — `ple-main/kit/stack.py`
- **Checks whether the `which` container has been removed outside the kit. Args:…** (1 connections) — `ple-main/kit/stack.py`
- **Returns Docker's `.State` dictionary for the `which` container. Args: which:…** (1 connections) — `ple-main/kit/stack.py`
- **Removes the serve container, egress proxy, network, and egress script. Attempts…** (1 connections) — `ple-main/kit/stack.py`
- **Describes how a stopped container exited from its `.State` dictionary. Args:…** (1 connections) — `ple-main/kit/stack.py`
- **Formats an exit note if `st`'s serve container has stopped. Used to enrich the…** (1 connections) — `ple-main/kit/stack.py`
- **One task's serve container, egress proxy and internal network. `run` labels…** (1 connections) — `ple-main/kit/stack.py`
- **Starts the internal network, egress proxy, and serve container. Cleans up all…** (1 connections) — `ple-main/kit/stack.py`
- *... and 1 more nodes in this community*

## Relationships

- [Artifact Export & Packaging](Artifact_Export_&_Packaging_8.md) (7 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_4.md) (6 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_44.md) (5 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_45.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_34.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_39.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_50.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_20.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (1 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_2.md) (1 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (1 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_6.md) (1 shared connections)

## Source Files

- `ple-main/kit/__main__.py`
- `ple-main/kit/stack.py`

## Audit Trail

- EXTRACTED: 71 (89%)
- INFERRED: 9 (11%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*