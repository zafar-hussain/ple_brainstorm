# Custom OpenAI Agent Harness

> 15 nodes

## Key Concepts

- **MCPServer** (6 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.connect_mcp()** (5 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **solve()** (4 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **unique_name()** (4 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.call()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.__init__()** (3 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Session** (3 connections)
- **.__init__()** (2 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **.start()** (2 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Runs `Agent` on `session` and returns the final answer. Args: session: Active…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Truncates `name` to 64 chars and appends `_2`, `_3`, ... if in `taken`. Args:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Client wrapper for a single task MCP server and its discovered tools.** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Initializes the MCP session and fetches the server's tool list.** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Calls tool `name` on the MCP server and formats the result as text. Args: name:…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`
- **Connects to the task's MCP servers and registers their tools. Exposes a small…** (1 connections) — `ple-main/sample_submissions/custom-openai/serve.py`

## Relationships

- [Antigravity Gemini Agent Harness](Antigravity_Gemini_Agent_Harness_5.md) (6 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_5.md) (3 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_7.md) (1 shared connections)

## Source Files

- `ple-main/sample_submissions/custom-openai/serve.py`

## Audit Trail

- EXTRACTED: 24 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*