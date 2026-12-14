# Retrieval-Augmented Generation for Engineering (page 1)

```mermaid
flowchart TD
classDef retriever fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef reranker fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef context fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef cache fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph RAG_ENGINEERING["RAG for Engineering Agents"]
        direction TB
        RETRIEVER["Retriever: File Selection from 61-Task Tree"]:::retriever
        RERANKER["Reranker: Relevance Ranking by Engineering Domain"]:::reranker
        CONTEXT_BUILD["Context Block Builder (<1,000 tokens)"]:::context
        CACHE["Cache: Persistent Across 3 Runs"]:::cache
    end

    subgraph PIPELINE["RAG Pipeline Stages"]
        direction TB
        STAGE1["Stage 1: Initial Retrieval (Dev Tasks)"]:::retriever
        STAGE2["Stage 2: Rerank by Discipline (Hidden Tasks)"]:::reranker
        STAGE3["Stage 3: Context Assembly (<500 tokens)"]:::context
        STAGE4["Stage 4: Cache Check (Run 2 & 3)"]:::cache
    end

    RETRIEVER --> RERANKER
    RERANKER --> CONTEXT_BUILD
    CONTEXT_BUILD --> CACHE
    CACHE --> STAGE1
```
*(Reference: Kevin Duncan #46 Bow Tie Ingestion / Retrieval Funnel; source: `raw/Retrieval_Augmented_Generation_Seminal_Papers.md`, p. 1)*

**Summary**: RAG pipeline design for PLE agent harnesses, enabling efficient context selection from 61-file project trees while preserving token budgets for the 6-hour execution limit and deterministic verification pipeline.

**Sources**: `raw/ple-main/kit/artifacts.py`, `raw/ple_hackathon.md`, `raw/2610.30537v2.pdf`, `raw/ple-main/sample_submissions/taskbridge.py`

**Last updated**: 2026-12-09

---

## RAG Pipeline for PLE Agent Harnesses

The Retrieval-Augmented Generation (RAG) pipeline is critical for managing the 61-file project tree challenge in the PLE Hackathon. Each task container averages 61 project files (CAD, BIM, spreadsheets, PDFs, code), and the agent has only 6 hours with 4GB RAM and no internet access. The RAG pipeline ensures that only the most relevant files are included in the LLM context, keeping total observations under 1,000 tokens.

### 1. Retriever: File Selection from 61-Task Tree
- **Input**: Task directory with 61 project files (mix of CAD, BIM, spreadsheets, PDFs, code)
- **Output**: Top-K most relevant files (target: <500 tokens)
- **Method**: 
  - Keyword & regex matching against engineering constraints (e.g., "yield stress", "clamp temperature")
  - ML-based relevance ranking using file embeddings vs. task description
  - Discipline-specific filtering (Mechanical vs. Electrical vs. Civil vs. Structural)
- **Output Format**: Structured file list with relevance scores and token estimates

### 2. Reranker: Relevance Ranking by Engineering Domain
- **Input**: Retrieved file list from Retriever (typically 20-30 files)
- **Output**: Reranked list of top-K files (target: <500 tokens total)
- **Method**:
  - Domain-specific reranking: Mechanical files ranked by stress/thermal criteria
  - Cross-discipline de-duplication: Remove files that overlap across domains
  - Constraint-aware ranking: Files that directly support hard safety checks (G = 1) ranked highest
- **Engineering Prioritization**: Files that support deterministic verification are ranked highest (e.g., FEA input files, material property tables, boundary condition specifications)

### 3. Context Block Builder (<1,000 tokens)
- **Input**: Reranked file list from Reranker
- **Output**: Structured context block (<1,000 tokens) for LLM executor
- **Method**:
  - Extract headers, error messages, summary tables from each file
  - Compress verbose solver convergence loops and mesh iterations
  - Preserve critical exit codes, stress values, and boundary condition specifications
  - Assemble into a consistent template (Task Description → Project Files → Constraints → Verification Loop)
- **Token Budget**: 
  - Task description: ~200 tokens
  - Selected files: ~800 tokens max
  - Reserved: ~100 tokens for verification loop instructions

### 4. Cache: Persistent Across 3 Runs
- **Input**: Context block from Context Block Builder
- **Output**: Cached context that persists across the 3 independent runs (168 total container runs)
- **Method**:
  - The 29 dev task artifacts are cached and reused across Stage 1 qualification
  - For Stage 2, the context from Run 1 is cached and checked for Runs 2 & 3
  - Only essential artifacts (≤512 MiB, ≤10,000 files) are persisted between runs
  - Scratchpad state is cleared between tasks, but persistent cache entries survive

---

## RAG Pipeline Stages

### Stage 1: Initial Retrieval (Dev Tasks)
- Uses all 29 publicly dev tasks for initial retrieval
- Full file tree exploration and indexing
- Builds the initial context selection model
- Artifacts saved for reuse in Stage 2

### Stage 2: Rerank by Discipline (Hidden Tasks)
- Uses the 56 hidden tasks for reranking
- Discipline-specific ranking (Mech/Elec/Civ/Struct)
- Constrains selection to files supporting hard safety checks
- Reduces token budget from full tree to <500 tokens

### Stage 3: Context Assembly (<500 tokens)
- Assembles the final context block from Stage 2
- Ensures <1,000 total tokens (including verification loop)
- Preserves deterministic verification inputs
- Output format consistent across all 168 container runs

### Stage 4: Cache Check (Run 2 & 3)
- Checks whether Run 1's context is effective for Runs 2 & 3
- If effective, reuses the cached context
- If not effective (non-deterministic behavior), re-runs Retriever with adjusted parameters
- Ensures statistical rigor: 3 independent runs per task penalize brittle/seed-dependent behavior

---

## Token Budget Management

The RAG pipeline is designed around a strict token budget:

| Component | Token Allocation | Purpose |
|---|---|---|
| Task Description | ~200 tokens | Engineering problem statement |
| Selected Files | ~800 tokens max | Top-K relevant project files |
| Verification Loop Instructions | ~100 tokens | FEA solver scripts, G = 1 checks |
| Reserved Buffer | ~100 tokens | Overflow, diagnostic extracts |
| **Total Maximum** | **~1,200 tokens** | Must fit within model context window |

**Critical Constraint**: The 6-hour execution ceiling (21,600 seconds) means that even with optimal RAG, the agent must complete context ingestion, verification, and submission within this window. Token budget mismanagement is a leading cause of failure.

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)
- [[hard-safety-gate-g-factor]] (page 1)