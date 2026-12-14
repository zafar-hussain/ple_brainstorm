# Submission Kit & Validation

> 17 nodes

## Key Concepts

- **docker()** (31 connections) — `ple-main/kit/stack.py`
- **_ensure_egress_base()** (7 connections) — `ple-main/kit/stack.py`
- **remove_task_projects()** (5 connections) — `ple-main/eval/run.py`
- **remove_projects()** (5 connections) — `ple-main/kit/stack.py`
- **container_alive()** (4 connections) — `ple-main/kit/stack.py`
- **ensure_image()** (4 connections) — `ple-main/kit/stack.py`
- **_exists()** (4 connections) — `ple-main/kit/stack.py`
- **check()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **.exec()** (3 connections) — `ple-main/kit/stack.py`
- **CompletedProcess** (2 connections)
- **Removes Docker Compose projects for task containers belonging to `run`. Cleans…** (1 connections) — `ple-main/eval/run.py`
- **Removes all containers and networks belonging to `projects`. Args: projects:…** (1 connections) — `ple-main/kit/stack.py`
- **Runs a Docker CLI command and returns the completed process. Args: *args:…** (1 connections) — `ple-main/kit/stack.py`
- **Returns whether a Docker object of `kind` and `name` exists.** (1 connections) — `ple-main/kit/stack.py`
- **Checks whether `container` is still running or was OOM-killed. In either case,…** (1 connections) — `ple-main/kit/stack.py`
- **Ensures `image` is present locally for `PLATFORM`, pulling it if needed. Uses…** (1 connections) — `ple-main/kit/stack.py`
- **Ensures `EGRESS_IMAGE` is present and `EGRESS_NETWORK` exists. Raises:…** (1 connections) — `ple-main/kit/stack.py`

## Relationships

- [Artifact Export & Packaging](Artifact_Export_&_Packaging_8.md) (12 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_4.md) (5 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_35.md) (4 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_5.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_27.md) (1 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_3.md) (1 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_7.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_24.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_14.md) (1 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_6.md) (1 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_11.md) (1 shared connections)

## Source Files

- `ple-main/eval/run.py`
- `ple-main/kit/harbor_agent.py`
- `ple-main/kit/stack.py`

## Audit Trail

- EXTRACTED: 53 (98%)
- INFERRED: 1 (2%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*