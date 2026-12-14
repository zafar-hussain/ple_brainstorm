# Custom OpenAI Agent Harness

> 8 nodes

## Key Concepts

- **_remove_task()** (6 connections) — `ple-main/kit/check.py`
- **._task_container()** (5 connections) — `ple-main/kit/check.py`
- **._teardown()** (5 connections) — `ple-main/kit/check.py`
- **.abort()** (4 connections) — `ple-main/kit/check.py`
- **Starts an isolated task container and returns `(container_name, word)`. Runs…** (1 connections) — `ple-main/kit/check.py`
- **Saves the stage's logs and removes its stack and task container. Args: run:…** (1 connections) — `ple-main/kit/check.py`
- **Removes the task container `name` without raising on error. Any container that…** (1 connections) — `ple-main/kit/check.py`
- **Removes active stacks and task containers unless `--keep` is set. Cleans up any…** (1 connections) — `ple-main/kit/check.py`

## Relationships

- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_44.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_39.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_4.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_20.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_45.md) (1 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (1 shared connections)

## Source Files

- `ple-main/kit/check.py`

## Audit Trail

- EXTRACTED: 14 (82%)
- INFERRED: 3 (18%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*