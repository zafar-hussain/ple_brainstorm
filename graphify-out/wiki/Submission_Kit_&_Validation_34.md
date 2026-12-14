# Submission Kit & Validation

> 20 nodes

## Key Concepts

- **register()** (9 connections) — `ple-main/kit/stack.py`
- **private_env_file()** (9 connections) — `ple-main/kit/check.py`
- **Path** (9 connections)
- **kit_root()** (7 connections) — `ple-main/kit/stack.py`
- **private_root()** (6 connections) — `ple-main/kit/check.py`
- **egress_root()** (6 connections) — `ple-main/kit/stack.py`
- **registry_root()** (6 connections) — `ple-main/kit/stack.py`
- **unregister()** (6 connections) — `ple-main/kit/stack.py`
- **register_up()** (5 connections) — `ple-main/kit/check.py`
- **write_env_file()** (4 connections) — `ple-main/kit/stack.py`
- **gone()** (2 connections) — `ple-main/kit/check.py`
- **Registers this `kit up` process and its stack's `run` ID for cleanup. Because…** (1 connections) — `ple-main/kit/check.py`
- **Returns the private directory where temporary Docker env files are stored.…** (1 connections) — `ple-main/kit/check.py`
- **Writes `values` to a temporary `0600` Docker env file in a `0700` folder.…** (1 connections) — `ple-main/kit/check.py`
- **Returns the directory for the kit's internal bookkeeping. Starts with a dot so…** (1 connections) — `ple-main/kit/stack.py`
- **Writes `values` to a new user-only (`0600`) Docker env file at `path`.** (1 connections) — `ple-main/kit/stack.py`
- **Returns the base directory where per-stack copies of `egress.py` live. Each…** (1 connections) — `ple-main/kit/stack.py`
- **Returns the directory holding active process registrations for `kind`. Used by…** (1 connections) — `ple-main/kit/stack.py`
- **Registers `payload` under `kind` for the lifetime of the current process.…** (1 connections) — `ple-main/kit/stack.py`
- **Removes a process registration file created by `register()`.** (1 connections) — `ple-main/kit/stack.py`

## Relationships

- [Artifact Export & Packaging](Artifact_Export_&_Packaging_8.md) (8 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_5.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_50.md) (4 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_20.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_4.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_5.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_35.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_27.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (1 shared connections)

## Source Files

- `ple-main/kit/check.py`
- `ple-main/kit/stack.py`

## Audit Trail

- EXTRACTED: 53 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*