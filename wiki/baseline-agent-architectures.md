# Baseline Agent Harness Architectures

```mermaid
flowchart TD
classDef minimal fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef agy fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef plan fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef hermes fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

subgraph BASELINES["PLE Starter Harness Taxonomy"]
    direction TB
    M1["minimal / node-protocol<br/>Basic WebSocket Loop<br/>Direct ReAct Prompting"]:::minimal
    M2["agy-gemini<br/>Antigravity CLI Tooling<br/>Task MCP Server Wrapper<br/>Gemini 4 / 3.8 Flash"]:::agy
    M3["plan-verify<br/>3-Phase State Machine<br/>Planner -> Executor -> Verifier<br/>Budget Enforcement"]:::plan
    M4["hermes-opus / pi-opus<br/>Claude Opus 5.5<br/>Extended Thinking Patches"]:::hermes
end
```
*(Reference: Kevin Duncan #12 Priority Matrix / Taxonomy; Graphic Organizers #1 Power Thinking Hierarchy; source: `raw/ple-main/sample_submissions/README.md`)*


**Summary**: Survey of existing agent harnesses provided in the official benchmark kit and community baselines.

**Sources**: `raw/ple-main/sample_submissions/README.md`, `raw/ple-main/README.md`

**Last updated**: 2026-12-09

---

## Starter Harness Taxonomy

The official `ple-main` repository provides eight working starter harnesses in `sample_submissions/`:

```mermaid
flowchart TD
classDef minimal fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef agy fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef plan fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef hermes fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

Starters["ple-main Sample Submissions"]:::minimal
Starters --> Compact["Compact Starters"]:::minimal
Starters --> Full["Full Custom Harnesses"]:::agy
Starters --> Adapters["Agent Adapters"]:::plan

Compact --> M["minimal (Bare WebSocket/JSON)"]:::minimal
Compact --> PV["plan-verify (Two-Phase Plan -> Act -> Check)"]:::plan
```
*(Reference: Kevin Duncan #46 Bow Tie / Funnel Model; source: `raw/ple-main/sample_submissions/README.md`)*
    Compact --> NP["node-protocol (Node.js variant)"]

    Full --> CO["custom-openai (OpenAI client format)"]
    Full --> LM["local-model (Local weights for testing)"]

    Adapters --> AGY["agy-gemini (Antigravity CLI Agent)"]
    Adapters --> HO["hermes-opus (Hermes adapter)"]
    Adapters --> PO["pi-opus (Pi adapter)"]
```

### 1. `plan-verify`
- Separates the agent run into three sequential phases:
  1. High-level planning and code requirement extraction.
  2. Iterative tool execution and deliverable authoring.
  3. Pre-completion sanity check and constraint validation.
- Significantly outperforms single-loop ReAct baselines on engineering tasks by catching omitted units and missed files.

### 2. `agy-gemini`
- Integrates Google Antigravity CLI (`agy`) directly with Gemini models via tool-calling and local MCP server bridges (`task_mcp.py`).

### 3. `minimal`
- Clean boilerplate implementing the exact WebSocket evaluation protocol (`serve.py`) with zero framework dependencies.

## Related pages

- [[source-ple-agent-harness-architecture]] (page 1)

- [[google-agent-harness-hackathon]]
- [[mvp-harness-architecture]]
- [[source-ple-research-paper]]
