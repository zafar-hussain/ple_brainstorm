# Context Selection and Assembly (page 1)

```mermaid
flowchart TD
classDef selector fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef assembler fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef file fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef map fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph CONTEXT_SELECTION["Context Selection"]
        direction TB
        FILE_SCAN["Scan Project Files (61 avg per task)"]:::selector
        KEYWORD_MATCH["Keyword & Regex Matching"]:::selector
        ML_RANK["ML-Based Relevance Ranking"]:::selector
        TOP_K_SELECT["Select Top-K Most Relevant (<500 tokens)"]:::selector
    end

    subgraph CONTEXT_ASSEMBLY["Context Assembly"]
        direction TB
        STRUCTURE["Organize by Task Sub-section"]:::assembler
        HIERARCHY["Build File Hierarchy Tree"]:::assembler
        MAP_BUILD["Map to Task Requirements"]:::assembler
        FINAL_CONTEXT["Assemble Final Context Block"]:::assembler
    end

    subgraph REQUIREMENT_MAP["Task Requirement Mapping"]
        direction TB
        MECHANICAL["Mechanical: Beams, Loads, Thermal"]:::file
        ELECTRICAL["Electrical: Circuits, Power, Signal"]:::file
        CIVIL["Civil: Grading, Drainage, Foundations"]:::file
        STRUCTURAL["Structural: Connections, Seismic, Wind"]:::file
    end

    CONTEXT_SELECTION --> CONTEXT_ASSEMBLY
    CONTEXT_ASSEMBLY --> REQUIREMENT_MAP
    REQUIREMENT_MAP --> FINAL_CONTEXT
```
*(Reference: Kevin Duncan #12 Priority Matrix; Graphic Organizers #6 KWL Inquiry Scaffold; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 1)*

**Summary**: Describes the systematic process of selecting and assembling the most relevant project files from 61-file PLE task environments, optimizing for token efficiency while preserving critical engineering data.

**Sources**: `raw/ple-main/kit/artifacts.py`, `raw/ple-main/sample_submissions/node-protocol/serve.mjs`, `raw/hackathon.md`

**Last updated**: 2026-12-09

---

## The 61-File Context Challenge

Each PLE task container averages **61 project files** spanning multiple file types and engineering domains:

- **2D CAD**: DWG/DXF drawings of structural frames, piping, electrical schematics
- **3D BIM**: IFC models of building systems, equipment, and infrastructure
- **Spreadsheets**: Excel/CSV files with material properties, load tables, code references
- **PDFs**: Design specifications, municipal codes, regulatory documents
- **Code Repositories**: Python/MATLAB/Fortran solvers, configuration files

The context selection and assembly process must:

1. **Scan** all 61 files per task to identify content types
2. **Match** file contents to the specific engineering requirements of the task
3. **Rank** files by relevance using keyword matching and ML-based ranking
4. **Select** the top-K most relevant files (target: <500 tokens)
5. **Assemble** the selected files into a structured context block for the LLM executor

## Context Selection Strategies

### Keyword & Regex Matching
- Pattern-match against known engineering terms (e.g., "yield stress", "moment coefficient", "cable temperature")
- Flag files containing safety-critical information for deterministic verification

### ML-Based Relevance Ranking
- Use embeddings to compare task description against file contents
- Surface semantically relevant files that keyword matching might miss
- Rank and select top-K for the context block

### Task Requirement Mapping
- Map selected files to the 4 engineering disciplines (Mechanical, Electrical, Civil, Structural)
- Ensure coverage of all task requirements before submission
- Identify gaps where additional file analysis is needed

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)