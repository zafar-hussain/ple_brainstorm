# Minimal Tool-Loop Harness

> 15 nodes

## Key Concepts

- **Relay** (10 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **._route()** (5 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **mcp_target()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **._mcp()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.env()** (2 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.mcp_url()** (2 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.__aenter__()** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.__aexit__()** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Local HTTP relay giving subprocess agents access to the task container. Exposes…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Returns the local relay proxy URL for the task MCP server `name`. Args: name:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Returns an environment dictionary with `TASK_RELAY_URL` and `NO_PROXY`. Args:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Routes a parsed HTTP request to a container tool or MCP server. Args: method:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Proxies an HTTP request to one of the task container's MCP servers. Args:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Builds the destination MCP server URL from `server_url`, `tail`, and query.…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`

## Relationships

- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (2 shared connections)
- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_2.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_16.md) (2 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_5.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/minimal/taskbridge.py`

## Audit Trail

- EXTRACTED: 22 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*