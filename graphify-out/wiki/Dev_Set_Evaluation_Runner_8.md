# Dev Set Evaluation Runner

> 16 nodes

## Key Concepts

- **MCPClient** (8 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.rpc()** (8 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **MCPError** (4 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.call_tool()** (4 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.initialize()** (4 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.list_tools()** (4 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.messages()** (4 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **.__init__()** (2 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **RuntimeError** (1 connections)
- **Sends a JSON-RPC request or notification to the MCP server. Args: method: JSON-…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Extracts JSON-RPC message objects from a JSON or SSE response body. Args: body:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Performs the MCP `initialize` handshake and records the protocol version.…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Lists all named tools exposed by the MCP server across paginated results. Args:…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Invokes tool `name` on the MCP server with `arguments`. Args: name: Tool name…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Raised when an MCP server returns an HTTP/JSON-RPC error or bad reply.** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`
- **Streamable-HTTP MCP client calling a task's MCP server via `Session.http`.…** (1 connections) — `ple-main/sample_submissions/pi-opus/taskbridge.py`

## Relationships

- [Submission Kit & Validation](Submission_Kit_&_Validation_13.md) (7 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_28.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/pi-opus/taskbridge.py`

## Audit Trail

- EXTRACTED: 27 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*