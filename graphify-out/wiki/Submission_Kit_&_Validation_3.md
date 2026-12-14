# Submission Kit & Validation

> 35 nodes

## Key Concepts

- **HarborExecutor** (11 connections) — `ple-main/kit/harbor_agent.py`
- **DockerExecutor** (8 connections) — `ple-main/kit/relay.py`
- **ExecutorError** (6 connections) — `ple-main/kit/relay.py`
- **.exec()** (6 connections) — `ple-main/kit/harbor_agent.py`
- **._stop()** (6 connections) — `ple-main/kit/harbor_agent.py`
- **.exec()** (6 connections) — `ple-main/kit/relay.py`
- **docker_failure()** (5 connections) — `ple-main/kit/relay.py`
- **._stop()** (4 connections) — `ple-main/kit/relay.py`
- **_read_both()** (4 connections) — `ple-main/kit/relay.py`
- **stop_command()** (4 connections) — `ple-main/kit/relay.py`
- **.healthy()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **.stop_all()** (3 connections) — `ple-main/kit/harbor_agent.py`
- **.healthy()** (3 connections) — `ple-main/kit/relay.py`
- **.__init__()** (2 connections) — `ple-main/kit/harbor_agent.py`
- **.upload()** (2 connections) — `ple-main/kit/harbor_agent.py`
- **.upload()** (2 connections) — `ple-main/kit/relay.py`
- **.__init__()** (1 connections) — `ple-main/kit/relay.py`
- **.__init__()** (1 connections) — `ple-main/kit/relay.py`
- **take()** (1 connections) — `ple-main/kit/relay.py`
- **Adapts a Harbor task environment to the `relay.Relay` executor interface. The…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Initializes HarborExecutor with a Harbor task environment. Args: environment:…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Executes `command` in the task container and returns `(rc, output)`. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Stops all background processes left running by relay commands.** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Stops processes started by the command tagged `tag` inside the container. When…** (1 connections) — `ple-main/kit/harbor_agent.py`
- **Uploads a local file at `local` to `remote` inside the task container. Args:…** (1 connections) — `ple-main/kit/harbor_agent.py`
- *... and 10 more nodes in this community*

## Relationships

- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_4.md) (5 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_32.md) (4 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_38.md) (1 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_6.md) (1 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_20.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_45.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_31.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (1 shared connections)

## Source Files

- `ple-main/kit/harbor_agent.py`
- `ple-main/kit/relay.py`

## Audit Trail

- EXTRACTED: 53 (96%)
- INFERRED: 2 (4%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*