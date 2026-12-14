# Submission Kit & Validation

> 32 nodes

## Key Concepts

- **_main()** (30 connections) — `ple-main/eval/run.py`
- **replay()** (27 connections) — `ple-main/eval/run.py`
- **regrade()** (21 connections) — `ple-main/eval/run.py`
- **stage_for_run()** (11 connections) — `ple-main/eval/run.py`
- **need_judge()** (10 connections) — `ple-main/eval/run.py`
- **own_judge()** (9 connections) — `ple-main/eval/run.py`
- **preflight()** (9 connections) — `ple-main/eval/run.py`
- **reach_judge()** (9 connections) — `ple-main/eval/run.py`
- **default_trials()** (8 connections) — `ple-main/eval/run.py`
- **load_entry()** (8 connections) — `ple-main/eval/run.py`
- **judge_or_exit()** (7 connections) — `ple-main/eval/run.py`
- **judged()** (6 connections) — `ple-main/eval/run.py`
- **new_run_dir()** (5 connections) — `ple-main/eval/run.py`
- **out_problem()** (5 connections) — `ple-main/eval/run.py`
- **select_tasks()** (5 connections) — `ple-main/eval/run.py`
- **positive()** (3 connections) — `ple-main/eval/run.py`
- **Namespace** (1 connections)
- **Parses and validates the `--tasks` selection against the dev set. Args: arg:…** (1 connections) — `ple-main/eval/run.py`
- **Builds fallback `JUDGE_*` settings from the submission's own model and key.…** (1 connections) — `ple-main/eval/run.py`
- **Calculates default trial concurrency based on Docker daemon resources. Sizes…** (1 connections) — `ple-main/eval/run.py`
- **Creates and returns a unique `runs/<name>-<timestamp>` directory. Appends `-2`,…** (1 connections) — `ple-main/eval/run.py`
- **Checks whether `out` is a valid output directory for a run. Args: out:…** (1 connections) — `ple-main/eval/run.py`
- **Resolves judge environment variables or exits on configuration error. Args:…** (1 connections) — `ple-main/eval/run.py`
- **Filters `found` to tasks whose verifiers require an LLM judge. Reads each…** (1 connections) — `ple-main/eval/run.py`
- **Ensures a valid LLM judge is configured when any task in `found` needs one.…** (1 connections) — `ple-main/eval/run.py`
- *... and 7 more nodes in this community*

## Relationships

- [Sample Submissions Opus](Sample_Submissions_Opus_4.md) (21 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_8.md) (14 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_10.md) (11 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_23.md) (11 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner.md) (6 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_11.md) (3 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_2.md) (3 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_7.md) (3 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_6.md) (2 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_14.md) (1 shared connections)

## Source Files

- `ple-main/eval/run.py`

## Audit Trail

- EXTRACTED: 134 (96%)
- INFERRED: 5 (4%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*