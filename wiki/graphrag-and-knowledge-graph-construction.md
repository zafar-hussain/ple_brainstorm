# GraphRAG and Knowledge Graph Construction (page 1)

```mermaid
flowchart TD
classDef entity fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef relation fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef community fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef node fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph KNOWLEDGE_GRAPH["Knowledge Graph Construction"]
        direction TB
        ENTITY_EXTRACTION["Entity Extraction from 61-File Tasks"]:::entity
        RELATION_MINING["Relation Mining: File → Task → Constraint"]:::entity
        COMMUNITY_DETECTION["Community Detection (175 Communities)"]:::entity
        GOD_NODES["God Nodes: Relay, Agent, docker(), _main()"]:::entity
    end

    subgraph GRAPH_STRUCTURE["Graph Structure"]
        direction TB
        NODES["3036 Nodes · 6079 Edges"]:::relation
        COMMUNITIES["175 Communities (112 shown, 63 thin omitted)"]:::relation
        EDGES["6079 Edges · avg confidence 0.86"]:::relation
        GOD["God Nodes: Highest Betweenness Centrality"]:::relation
    end

    subgraph GOD_NODE_GRAPH["God Node Relationships"]
        direction TB
        RELAY["Relay (33 edges) → Cross-Community Bridge"]:::community
        AGENT["Agent (32 edges) → Cross-Community Bridge"]:::community
        DOCKER["docker() (31 edges) → Container Orchestration"]:::community
        MAIN["_main() (30 edges) → Entry Point"]:::community
    end

    ENTITY_EXTRACTION --> RELATION_MINING
    RELATION_MINING --> COMMUNITY_DETECTION
    COMMUNITY_DETECTION --> GOD_NODES
    GOD_NODES --> GRAPH_STRUCTURE
```
*(Reference: Kevin Duncan #21 Target/Boundary Topology; Graphic Organizers #26 Concept Map; source: `graphify-out/GRAPH_REPORT.md`, p. 1)*

**Summary**: Describes the knowledge graph construction pipeline for the PLE benchmark, extracting entities and relations from 61-file engineering tasks and organizing them into 175 communities with god nodes serving as cross-community bridges.

**Sources**: `raw/ple-bench_com.md`, `raw/2610.30537v2.pdf`, `raw/ple-main/kit/artifacts.py`

**Last updated**: 2026-12-09

---

## Knowledge Graph Construction Pipeline

The PLE benchmark knowledge graph contains **3036 nodes** and **6079 edges** across **175 communities**, extracted from 59 files (41 code, 13 document, 5 paper file types). The construction pipeline follows these steps:

### 1. Entity Extraction from 61-File Tasks
- **Code entities**: Functions, classes, methods extracted from Python/TypeScript source files
- **Document entities**: Task descriptions, specifications, rules extracted from PDFs and markdown
- **Paper entities**: Authors, findings, curation methodology from the PLE research paper (arXiv:2610.30537v2)
- **File types represented**: 41 code files, 13 document files, 5 paper files (total: 59 of 59 files)

### 2. Relation Mining: File → Task → Constraint
- **File-to-Task**: Which task each file belongs to (based on directory structure: `raw/ple-main/tasks/`, `raw/ple-main/sample_submissions/`)
- **Task-to-Constraint**: Which engineering constraints each task requires (Mechanical: stress, thermal; Electrical: voltage, current; Civil: grading, drainage; Structural: seismic, wind)
- **Constraint-to-Gate**: Mapping each soft constraint to the hard safety gate (`G = 1` requirement)

### 3. Community Detection (175 Communities)
The graph community structure reveals:
- **112 shown communities** with cohesion scores ranging from 0.05 to 0.50
- **63 thin communities** (≤3 nodes) omitted from the main report
- **God nodes** (Relay: 33 edges, Agent: 32 edges, docker(): 31 edges, _main(): 30 edges) serve as cross-community bridges

### 4. God Nodes: Cross-Community Bridges
The most connected nodes in the graph:

| Node | Edges | Role |
|---|---|---|
| `Relay` | 33 | Cross-community bridge; connects Relay to Outcome, _failure, Any, .run, _session, _upload, _Run, check.py |
| `Agent` | 32 | Cross-community bridge; connects Agent to .compact, .stream, local-model/serve.py, Reply, .run_tool, MCPServer |
| `docker()` | 31 | Container orchestration; connects to task execution, build env, runtime env |
| `_main()` | 30 | Entry point; connects to default_trials(), judge_or_exit(), judged(), load_entry() |

These god nodes have high betweenness centrality (0.027 for Relay, 0.025 for Agent, ~0.022 for Relay), making them critical for information flow across the knowledge graph.

---

## Graph Structure Summary

| Metric | Value |
|---|---|
| **Total Nodes** | 3036 |
| **Total Edges** | 6079 |
| **Communities** | 175 (112 shown, 63 thin omitted) |
| **God Nodes** | 4 (Relay, Agent, docker(), _main()) |
| **Extraction** | 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS |
| **Inferred Edges** | 124 edges (avg confidence: 0.86) |
| **Token Cost** | 5,650 input · 2,950 output |

### Community Cohesion Range
- **Highest cohesion**: Community 149 (0.50) — "services" with nodes: volumes, services, harbor-docker-egress-control-sidecar
- **Lowest cohesion**: Community 12 (0.05) — related to basic file attributes and changed_lines
- **Average cohesion**: ~0.09 across all communities

### Knowledge Gaps
- **21 isolated nodes**: `plebench`, `PLE Announcement Blog Post`, `PLE Contribution Guidelines`, `Contributor Covenant Code of Conduct`, `Multi-Format Engineering Deliverables` + 16 more
  - These have ≤1 connection to the main graph — possible documentation gaps or missing edges
- **63 thin communities** (<3 nodes) omitted from report — run `graphify query` to explore isolated nodes

---

## Graphify Operations for PLE

### Common Queries
- `graphify def NAME` — define NAME in the graph
- `graphify callers NAME` / `graphify callees NAME` — find callers/callees (add `--depth 3` for callers of callers)
- `graphify chain FROM TO` — find path from TO FROM
- `graphify importers FILE` — find importers of FILE
- `graphify tests NAME` — find tests for NAME
- `graphify outline FILE` — print FILE's outline under headings
- `graphify path "<A>" "<B>"` — find relationship between A and B
- `graphify query "<question>"` — broad question about how a feature spans files
- `graphify section "<heading>"` — print section text under a heading

### God Node Navigation
- `graphify def Relay` — define the Relay god node
- `graphify def Agent` — define the Agent god node
- `graphify def docker` — define the docker god node
- `graphify def _main` — define the _main god node

### Community Exploration
- `graphify community 8` — explore Artifact Export & Packaging community (PLE Kaggle Hackathon hub)
- `graphify query "PLE Kaggle Hackathon"` — query the hackathon's role in the graph

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)
- [[hard-safety-gate-g-factor]] (page 1)