# Artifact Export & Packaging

> 9 nodes

## Key Concepts

- **_build()** (13 connections) — `ple-main/kit/__main__.py`
- **work_dir()** (8 connections) — `ple-main/kit/build.py`
- **require_local_daemon()** (7 connections) — `ple-main/kit/build.py`
- **remote_daemon()** (4 connections) — `ple-main/kit/build.py`
- **Path** (1 connections)
- **Returns the work directory for an entry's staged files, bundle, and logs. Uses…** (1 connections) — `ple-main/kit/build.py`
- **Returns the Docker endpoint URL if reached over the network, else None. The kit…** (1 connections) — `ple-main/kit/build.py`
- **Verifies that the active Docker daemon is local. Raises: stack.InfraError: If…** (1 connections) — `ple-main/kit/build.py`
- **Builds or reuses the submission bundle and serve Docker image. Args: a: Parsed…** (1 connections) — `ple-main/kit/__main__.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_44.md) (4 shared connections)
- [Serve Protocol RPC Interface](Serve_Protocol_RPC_Interface_3.md) (3 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_14.md) (3 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_5.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_45.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_4.md) (1 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_2.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_24.md) (1 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_5.md) (1 shared connections)

## Source Files

- `ple-main/kit/__main__.py`
- `ple-main/kit/build.py`

## Audit Trail

- EXTRACTED: 29 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*