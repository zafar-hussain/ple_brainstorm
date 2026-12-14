# Artifact Export & Packaging

> 32 nodes

## Key Concepts

- **stack.py** (65 connections) — `ple-main/kit/stack.py`
- **serve_image()** (13 connections) — `ple-main/kit/stack.py`
- **docker_env()** (8 connections) — `ple-main/kit/stack.py`
- **.logs()** (8 connections) — `ple-main/kit/stack.py`
- **prune_images()** (7 connections) — `ple-main/kit/stack.py`
- **build_env()** (6 connections) — `ple-main/kit/stack.py`
- **_held_images()** (5 connections) — `ple-main/kit/stack.py`
- **image_id()** (5 connections) — `ple-main/kit/stack.py`
- **_used_images()** (5 connections) — `ple-main/kit/stack.py`
- **hold_image()** (4 connections) — `ple-main/kit/stack.py`
- **output_tail()** (4 connections) — `ple-main/kit/stack.py`
- **_capped()** (3 connections) — `ple-main/kit/stack.py`
- **entry_label()** (3 connections) — `ple-main/kit/stack.py`
- **_last_line()** (3 connections) — `ple-main/kit/stack.py`
- **_unread()** (3 connections) — `ple-main/kit/stack.py`
- **datetime** (2 connections)
- **Fetches combined stdout and stderr logs for the `which` container. Preserves…** (1 connections) — `ple-main/kit/stack.py`
- **Returns the last `lines` of container output, indented for messages.** (1 connections) — `ple-main/kit/stack.py`
- **Manages serve container stacks and egress proxies for PLEBench evaluation. Runs…** (1 connections) — `ple-main/kit/stack.py`
- **Returns the environment for Docker CLI calls pinned to `linux/amd64`. Overrides…** (1 connections) — `ple-main/kit/stack.py`
- **Returns the environment for `docker build` using the daemon's builder. Sets…** (1 connections) — `ple-main/kit/stack.py`
- **Returns the local Docker image ID for `tag`, or `""` if not present.** (1 connections) — `ple-main/kit/stack.py`
- **Returns the IDs of all images referenced by any existing container. Includes…** (1 connections) — `ple-main/kit/stack.py`
- **Registers `tag` as held by the current process until it exits. Prevents…** (1 connections) — `ple-main/kit/stack.py`
- **Returns the set of image tags currently held by live processes. Drops…** (1 connections) — `ple-main/kit/stack.py`
- *... and 7 more nodes in this community*

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_45.md) (12 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_34.md) (8 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_5.md) (7 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_35.md) (6 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (5 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_50.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_24.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_4.md) (3 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_14.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_39.md) (2 shared connections)

## Source Files

- `ple-main/kit/stack.py`

## Audit Trail

- EXTRACTED: 115 (99%)
- INFERRED: 1 (1%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*