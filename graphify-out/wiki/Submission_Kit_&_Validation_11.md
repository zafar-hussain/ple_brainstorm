# Submission Kit & Validation

> 28 nodes

## Key Concepts

- **stage_tasks()** (12 connections) — `ple-main/eval/run.py`
- **replay_staged()** (9 connections) — `ple-main/eval/run.py`
- **task_toml()** (9 connections) — `ple-main/eval/run.py`
- **_built()** (6 connections) — `ple-main/eval/run.py`
- **task_resources()** (6 connections) — `ple-main/eval/run.py`
- **ImageNotBuilt** (5 connections) — `ple-main/eval/run.py`
- **fresh_copy()** (5 connections) — `ple-main/eval/run.py`
- **with_setting()** (5 connections) — `ple-main/eval/run.py`
- **agent_limited()** (4 connections) — `ple-main/eval/run.py`
- **allowlisted()** (4 connections) — `ple-main/eval/run.py`
- **without_collect()** (4 connections) — `ple-main/eval/run.py`
- **_brackets()** (3 connections) — `ple-main/eval/run.py`
- **close()** (1 connections) — `ple-main/eval/run.py`
- **.__init__()** (1 connections) — `ple-main/eval/run.py`
- **whole()** (1 connections) — `ple-main/eval/run.py`
- **close()** (1 connections) — `ple-main/eval/run.py`
- **Rewrites `task.toml` content so verifier networks allow only `host`. Args:…** (1 connections) — `ple-main/eval/run.py`
- **Returns the net count of unclosed `[` brackets on a TOML line. Args: line: One…** (1 connections) — `ple-main/eval/run.py`
- **Removes `[verifier]` collect hooks from `task.toml` content. Used during replay…** (1 connections) — `ple-main/eval/run.py`
- **Sets `timeout_sec` in the `[agent]` table of `task.toml` content. Args: text:…** (1 connections) — `ple-main/eval/run.py`
- **Sets `key = value` in table `[name]` of `task.toml` content. Args: text:…** (1 connections) — `ple-main/eval/run.py`
- **Builds `tag` from `env_dir` if not already present in Docker. Args: task: Path…** (1 connections) — `ple-main/eval/run.py`
- **Copies `src` to `target` with fresh modification times on all files. Excludes…** (1 connections) — `ple-main/eval/run.py`
- **Prepares staged task directories for replay grading. Tasks with `[verifier]`…** (1 connections) — `ple-main/eval/run.py`
- **Copies tasks into the run's staging directory and configures judge access. Sets…** (1 connections) — `ple-main/eval/run.py`
- *... and 3 more nodes in this community*

## Relationships

- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (12 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (8 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_5.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_33.md) (3 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_10.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_6.md) (2 shared connections)

## Source Files

- `ple-main/eval/run.py`

## Audit Trail

- EXTRACTED: 58 (98%)
- INFERRED: 1 (2%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*