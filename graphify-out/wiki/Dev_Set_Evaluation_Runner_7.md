# Dev Set Evaluation Runner

> 16 nodes

## Key Concepts

- **MCPClient** (8 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.rpc()** (8 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **MCPError** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.call_tool()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.initialize()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.list_tools()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.messages()** (4 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **RuntimeError** (1 connections)
- **Sends a JSON-RPC request or notification to the MCP server. Args: method: JSON-…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Extracts JSON-RPC message objects from a JSON or SSE response body. Args: body:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Performs the MCP `initialize` handshake and records the protocol version.…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Lists all named tools exposed by the MCP server across paginated results. Args:…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Invokes tool `name` on the MCP server with `arguments`. Args: name: Tool name…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Raised when an MCP server returns an HTTP/JSON-RPC error or bad reply.** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`
- **Streamable-HTTP MCP client calling a task's MCP server via `Session.http`.…** (1 connections) — `ple-main/sample_submissions/minimal/taskbridge.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_16.md) (5 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (2 shared connections)
- [Minimal Tool-Loop Harness](Minimal_Tool-Loop_Harness_5.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/minimal/taskbridge.py`

## Audit Trail

- EXTRACTED: 27 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*