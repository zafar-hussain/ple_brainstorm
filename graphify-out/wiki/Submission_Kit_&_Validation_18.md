# Submission Kit & Validation

> 21 nodes

## Key Concepts

- **TaskEnvironmentProvider** (8 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **TaskEnvironment** (7 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **register()** (3 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **._run_bash()** (3 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **.create_environment()** (3 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **.env_description()** (2 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **.name()** (2 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **.cleanup()** (2 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **.is_available()** (2 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **.__init__()** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **BaseEnvironment** (1 connections)
- **TerminalEnvironmentProvider** (1 connections)
- **Hermes terminal environment backed by the task container relay.** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Runs a bash command in the task container on a background thread. Args:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Cleans up environment resources (no-op for the remote container).** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Registers the `task` terminal environment provider with Hermes.** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Returns the backend identifier (`task`).** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Returns a short description of the task container environment.** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Returns whether the task relay URL is configured in the environment.** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Creates a `TaskEnvironment` for the current task container. Args: cwd: Fallback…** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`
- **Registers `TaskEnvironmentProvider` with the Hermes plugin context. Args: ctx:…** (1 connections) — `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`

## Relationships

- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_8.md) (4 shared connections)

## Source Files

- `ple-main/sample_submissions/hermes-opus/task_env/__init__.py`

## Audit Trail

- EXTRACTED: 24 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*