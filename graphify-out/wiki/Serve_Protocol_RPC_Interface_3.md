# Serve Protocol RPC Interface

> 18 nodes

## Key Concepts

- **Path** (28 connections)
- **stage()** (17 connections) — `ple-main/kit/build.py`
- **BuildError** (12 connections) — `ple-main/kit/build.py`
- **_stage_git()** (9 connections) — `ple-main/kit/build.py`
- **_check_places()** (8 connections) — `ple-main/kit/build.py`
- **_refuse_inside()** (5 connections) — `ple-main/kit/build.py`
- **_mark()** (4 connections) — `ple-main/kit/build.py`
- **_copy()** (4 connections) — `ple-main/kit/build.py`
- **_copy_objects()** (4 connections) — `ple-main/kit/build.py`
- **_is_toplevel()** (4 connections) — `ple-main/kit/build.py`
- **_tree_bytes()** (4 connections) — `ple-main/kit/build.py`
- **Validates that `src` and `dest` do not overlap and `dest` is replaceable. Args:…** (1 connections) — `ple-main/kit/build.py`
- **Raised when a submission build fails due to a user-fixable issue.** (1 connections) — `ple-main/kit/build.py`
- **Copies `src` to a new file `out` and returns the SHA-256 hex digest. Computes…** (1 connections) — `ple-main/kit/build.py`
- **Stages a clean copy of the submission in `src` into `dest`. In a git…** (1 connections) — `ple-main/kit/build.py`
- **Returns the total byte size of regular files under `root`. Args: root:…** (1 connections) — `ple-main/kit/build.py`
- **Clones the repository's `.git` history into `dest/.git`. Provides the…** (1 connections) — `ple-main/kit/build.py`
- **Copies objects from one repository into another as a single pack. The pack is…** (1 connections) — `ple-main/kit/build.py`

## Relationships

- [Sample Submissions Local](Sample_Submissions_Local_14.md) (12 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_5.md) (8 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_11.md) (8 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_24.md) (5 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_6.md) (3 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_7.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (2 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_8.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_7.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_5.md) (1 shared connections)

## Source Files

- `ple-main/kit/build.py`

## Audit Trail

- EXTRACTED: 77 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*