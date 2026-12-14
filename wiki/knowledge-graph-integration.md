# Knowledge Graph Integration (page 1)

```mermaid
flowchart TD
classDef integration fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef bridge fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef community fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef isolated fill:#ffebee,stroke:#c62828,stroke-width:2px;

    subgraph KNOWLEDGE_INTEGRATION["Knowledge Graph Integration"]
        direction TB
        BIDIRECTIONAL["Bidirectional Links"]:::integration
        CROSS_REF["Cross-Page References"]:::bridge
        COMMUNITY_MAP["Community Structure Map"]:::community
        ISOLATED_NODES["Isolated Nodes Detector"]:::isolated
    end

    subgraph GRAPH_CONNECTIVITY["Graph Connectivity Metrics"]
        direction TB
        NODES["3036 Nodes"]:::community
        EDGES["6079 Edges"]:::community
        COMMUNITIES["175 Communities"]:::community
        GOD_NODES["4 God Nodes"]:::bridge
    end

    subgraph ISOLATED_ANALYSIS["Isolated Node Analysis"]
        direction TB
        PLEBENCH["plebench"]:::isolated
        ANNOUNCEMENT["PLE Announcement Blog Post"]:::isolated
        GUIDELINES["PLE Contribution Guidelines"]:::isolated
        COVENANT["Contributor Covenant"]:::isolated
        DELIVERABLES["Multi-Format Engineering Deliverables"]:::isolated
        PLUS_16["+16 more isolated nodes"]:::isolated
    end

    BIDIRECTIONAL --> CROSS_REF
    CROSS_REF --> COMMUNITY_MAP
    COMMUNITY_MAP --> GRAPH_CONNECTIVITY
    GRAPH_CONNECTIVITY --> ISOLATED_ANALYSIS
```
*(Reference: Kevin Duncan #21 Target/Boundary Integration; source: `graphify-out/GRAPH_REPORT.md`, p. 1)*

**Summary**: Describes the bidirectional knowledge graph integration patterns across the PLE wiki, including community structure, god node bridges, and isolated node analysis for documentation gap identification.

**Sources**: `raw/ple-bench_com.md`, `raw/2610.30537v2.pdf`, `graphify-out/GRAPH_REPORT.md`, `graphify-out/graph.json`

**Last updated**: 2026-12-09

---

## Knowledge Graph Integration Patterns

The PLE knowledge graph integrates documentation across 31 wiki markdown files, 59 code/documents/paper files, and 175 communities. The integration follows bidirectional linking patterns that ensure strong connectivity across the knowledge base.

### 1. Bidirectional Links
Links that go both ways between wiki pages, ensuring:
- **Forward reference**: Page A links to Page B
- **Backward reference**: Page B links back to Page A
- **Cycle detection**: Automatic detection of link cycles that could cause rendering issues

Examples of bidirectional link pairs:
- `google-agent-harness-hackathon` ↔ `evaluation-and-grading`
- `hard-safety-gate-g-factor` ↔ `deterministic-verification-fea-toolchain`
- `context-engineering-vs-deterministic-verification` ↔ `context-compression-and-pruning`

### 2. Cross-Page References
The wiki uses a consistent reference pattern:
- ````page-name```` — internal wiki link (creates a bidirectional reference)
- ````page-name``` (page N)` — links with page number reference
- `raw/filename.md` — links to source files in the repository

Cross-page references are extracted by graphify and appear as edges in the knowledge graph, with confidence scores indicating extraction reliability.

### 3. Community Structure Map
The 175 communities in the knowledge graph group related concepts:
- **Community 8** ("Artifact Export & Packaging"): PLE Kaggle Hackathon hub, with 36 nodes and cohesion 0.06
- **God node communities**: Relay (33 edges), Agent (32 edges), docker() (31 edges), _main() (30 edges) bridge across communities
- **Thin communities** (63 communities with ≤3 nodes): Explored via `graphify query` for documentation gaps

### 4. Isolated Node Analysis
21 nodes have ≤1 connection to the main graph, indicating possible documentation gaps:

| Isolated Node | Likely Topic |
|---|---|
| `plebench` | PLE benchmark baseline system |
| `PLE Announcement Blog Post` | Google Cloud blog announcement |
| `PLE Contribution Guidelines` | Contribution policies |
| `Contributor Covenant` | Code of conduct |
| `Multi-Format Engineering Deliverables` | Mixed-file type deliverables |
| +16 more | Various documentation topics |

These isolated nodes are detected when running `graphify query "isolated"` or when the graph shows nodes with edge count ≤ 1.

---

## Graphify Integration Commands

### Community Exploration
- `graphify community 8` — explore Artifact Export & Packaging community
- `graphify query "PLE Kaggle Hackathon"` — query hackathon role in graph
- `graphify def Relay` — define Relay god node
- `graphify def Agent` — define Agent god node

### Isolated Node Detection
- `graphify query "isolated"` — find all isolated nodes (≤1 connection)
- `graphify section "Knowledge Gaps"` — print the "Knowledge Gaps" section from GRAPH_REPORT.md
- `graphify path "plebench" "Relay"` — find path between isolated node and god node

### Knowledge Gap Repair
When isolated nodes are detected, the recommended workflow is:
1. **Identify** the missing documentation or edges via `graphify query "isolated"`
2. **Create** new wiki markdown files or update existing ones
3. **Add** bidirectional links to/from the new content
4. **Run** `graphify update .` to rebuild the graph
5. **Verify** that isolated nodes have been connected or documented

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)
- [[hard-safety-gate-g-factor]] (page 1)
- [Graphify skill](find-skills)