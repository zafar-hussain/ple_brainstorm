# Submission Kit & Validation

> 13 nodes

## Key Concepts

- **live()** (9 connections) — `ple-main/kit/stack.py`
- **sweep_leftovers()** (8 connections) — `ple-main/kit/check.py`
- **sweep_secrets()** (6 connections) — `ple-main/kit/check.py`
- **sweep_dead_ups()** (5 connections) — `ple-main/kit/check.py`
- **_alive()** (4 connections) — `ple-main/kit/stack.py`
- **_process_started()** (4 connections) — `ple-main/kit/stack.py`
- **gone()** (3 connections) — `ple-main/kit/check.py`
- **Removes stacks belonging to `kit up` processes that are no longer running.…** (1 connections) — `ple-main/kit/check.py`
- **Removes temporary env-file directories left by dead kit processes. Only…** (1 connections) — `ple-main/kit/check.py`
- **Removes leftover secret env files, dead `kit up` stacks, and stale stacks.…** (1 connections) — `ple-main/kit/check.py`
- **Reads the kernel start time for `pid` from `/proc/<pid>/stat`. Distinguishes…** (1 connections) — `ple-main/kit/stack.py`
- **Checks whether `pid` is still running and matches its `started` timestamp. On…** (1 connections) — `ple-main/kit/stack.py`
- **Returns payloads registered under `kind` by processes that are still alive. For…** (1 connections) — `ple-main/kit/stack.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_34.md) (4 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_8.md) (4 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_35.md) (2 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_5.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_44.md) (1 shared connections)

## Source Files

- `ple-main/kit/check.py`
- `ple-main/kit/stack.py`

## Audit Trail

- EXTRACTED: 29 (94%)
- INFERRED: 2 (6%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*