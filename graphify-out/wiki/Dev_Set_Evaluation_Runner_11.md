# Dev Set Evaluation Runner

> 10 nodes

## Key Concepts

- **_git()** (12 connections) — `ple-main/kit/build.py`
- **repository_root()** (7 connections) — `ple-main/kit/build.py`
- **_version()** (6 connections) — `ple-main/kit/build.py`
- **competition_clone()** (5 connections) — `ple-main/kit/build.py`
- **flagged()** (5 connections) — `ple-main/kit/build.py`
- **Runs git in `src` and returns its decoded output, or None on failure. Uses…** (1 connections) — `ple-main/kit/build.py`
- **Returns files in `src` marked `assume-unchanged` or `skip-worktree`. These…** (1 connections) — `ple-main/kit/build.py`
- **Returns the root of the git work tree containing `src`, or None.** (1 connections) — `ple-main/kit/build.py`
- **Returns the competition repository root if `src` is inside a clone of it. A…** (1 connections) — `ple-main/kit/build.py`
- **Computes the git history component of the build key for `src`. Returns the last…** (1 connections) — `ple-main/kit/build.py`

## Relationships

- [Serve Protocol RPC Interface](Serve_Protocol_RPC_Interface_3.md) (8 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_14.md) (7 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (5 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_6.md) (1 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_5.md) (1 shared connections)

## Source Files

- `ple-main/kit/build.py`

## Audit Trail

- EXTRACTED: 31 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*