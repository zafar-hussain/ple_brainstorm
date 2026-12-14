# Google - Agent Harness on Physical-Engineering's Last Exam (Kaggle Hackathon)

```mermaid
flowchart TD
classDef prize fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef model fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef sandbox fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

class P prize;
class M model;
class E sandbox;

subgraph HACKATHON_MAP["Google - Agent Harness on PLE Hackathon"]
    direction TB
    P["$400,000 USD Prize Pool<br/>1st: $250k, 2nd: $100k, 3rd: $50k"]
    E["Evaluation Sandbox<br/>Zero Internet, 6h Limit, WebSocket Serve Protocol v1"]
    M["11 Google-Sponsored Frontier Models<br/>Gemini 4, Claude Opus 5.5, GPT-OSS-120B"]
    P --- E --- M
end
```
*(Reference: Graphic Organizers #1 Power Thinking; source: `raw/hackathon.md`)*


**Summary**: Details of the featured Kaggle hackathon hosted by Google with a \$400,000 prize pool to build autonomous agent harnesses.

**Sources**: `raw/Google - Agent Harness on Physical-Engineering's Last Exam _ Kaggle.pdf`, `raw/Introducing Physical-Engineering’s Last Exam for agents _ Google Cloud Blog.pdf`

**Last updated**: 2026-12-09

---

## Competition Summary

```mermaid
flowchart LR
classDef harness fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef evaluator fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef container fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

class H harness;
class E evaluator;
class C container;

Harness["Agent Harness (serve.py)"] -->|WebSocket Protocol| Eval["Evaluator / Harbor"]
Eval -->|Executes inside| Container["Isolated Task Container (2 vCPU, 4GB RAM, 6h)"]
Harness -->|Google Sponsored Model| Gemini["Gemini / Vertex AI Models"]
```
*(Reference: Kevin Duncan #38 Process Flow; source: `raw/hackathon.md`)*

- **Host**: Google (Google Cloud AI Research & Google Infrastructure) in collaboration with Mercor (source: Kaggle.pdf, p. 1).
- **Prize Pool**: \$400,000 USD (source: Kaggle.pdf, p. 1).
- **Core Challenge**: Build an open-source autonomous agent harness, pair it with one of 11 Google-sponsored foundation models (`google-cloud/<id>`), and solve real-world tasks on PLE.
- **Phases**:
  1. **Phase 1 (Development & Qualification)**: Run harness on 29 public dev tasks, submit reproducible code + `artifacts/` + Kaggle writeup.
  2. **Phase 2 (Hidden Evaluation)**: 56 hidden private test tasks, evaluated over 3 independent seeds inside isolated Docker containers (2 vCPUs, 4GB RAM, 6-hour time limit).

## Rules & Runtime Constraints

- **No Outbound Network**: Agent and task containers have no internet access during task execution. Only proxy access to the sponsored Google model API is allowed (source: ple-main/README.md).
- **Protocol Contract**: Agent must communicate via WebSocket JSON messages (`serve.py`) to run bash commands, read/write files, and interact with local MCP servers.

## Related pages

- [[source-hackathon-overview]] (page 1)

- [[kaggle-competition-overview]] (page 1)

- [[source-ple-research-paper]]
- [[evaluation-and-grading]]
- [[baseline-agent-architectures]]
- [[mvp-harness-architecture]]
