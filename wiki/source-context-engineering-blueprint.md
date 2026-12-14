# Source: Context Engineering Blueprint (page 1)

```mermaid
flowchart TD
classDef module fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef phase fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef technique fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef principle fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph CONTEXT_BLUEPRINT["Context Engineering Blueprint"]
        direction TB
        M1["Module 1: Foundations"]:::module
        M2["Module 2: Ingestion"]:::module
        M3["Module 3: Assembly"]:::module
        M4["Module 4: Compression"]:::module
        M5["Module 5: Isolation"]:::module
        M6["Module 6: State Partitioning"]:::module
    end

    subgraph PHASES["Engineering Phases"]
        direction TB
        P1["Phase 1: Context Ingestion"]:::phase
        P2["Phase 2: Deterministic Verification"]:::phase
        P3["Phase 3: Hybrid Optimization"]:::phase
    end

    subgraph TECHNIQUES["Engineering Techniques"]
        direction TB
        T1["KWL Organizers"]:::technique
        T2["Venn Diagrams"]:::technique
        T3["Fishbone Diagrams"]:::technique
        T4["Compare & Contrast"]:::technique
        T5["Role Assignment"]:::technique
        T6["Delimiter Separation"]:::technique
    end

    subgraph PRINCIPLES["Core Principles"]
        direction TB
        P1["Context is 80% of the Work"]:::principle
        P2["Verification is 20% but Critical"]:::principle
        P3["G = 1 Before Optimization"]:::principle
        P4["Token Budget is Bounded"]:::principle
    end

    CONTEXT_BLUEPRINT --> PHASES
    PHASES --> TECHNIQUES
    TECHNIQUES --> PRINCIPLES
```
*(Reference: Graphic Organizers #1 Power Thinking Hierarchy; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 1)*

**Summary**: Blueprint for context engineering in the PLE Hackathon, outlining the six modules, three engineering phases, six core techniques, and four governing principles that together enable efficient agent harness design with deterministic verification guarantees.

**Sources**: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, `raw/ple-hackathon.md`, `raw/2610.30537v2.pdf`, `raw/ple-main/kit/artifacts.py`

**Last updated**: 2026-12-09

---

## Context Engineering Blueprint Overview

The Context Engineering Blueprint provides a structured six-module framework for efficiently ingesting, organizing, and reasoning over the 61-file project trees that characterize each PLE task. The blueprint is designed to work in concert with deterministic verification (see `deterministic-verification-fea-toolchain.md`) to ensure both efficient context usage and hard safety gate (`G = 1`) compliance.

### Module 1: Foundations
**Purpose**: Establish the foundational concepts and patterns that all subsequent modules build upon.
- **Key Concepts**: 
  - The 61-file problem: Each PLE task averages 61 project files across CAD, BIM, spreadsheets, PDFs, and code
  - The scoring formula: `s = 0.4*p + 0.6*G*O'` — the mathematical cliff created by the hard safety gate
  - The two-complement nature of PLE success: Context engineering + deterministic verification
- **Techniques**: Role Assignment (Pattern 1), Delimiter Separation (Pattern 2) from `prompt-patterns-for-engineering-agents.md`
- **Output**: Foundations document that guides all subsequent modules

### Module 2: Ingestion
**Purpose**: Systematically ingest and index all 61 project files per task.
- **Input**: Task directory with 61 files (DWG/DXF, IFC, spreadsheets, PDFs, code)
- **Output**: Raw file index with content-type classification and relevance flags
- **Techniques**: 
  - KWL Organizers (Graphic Organizer #6 from `graphic-organizers-in-context-engineering.md`)
  - Venn Diagrams for cross-discipline file categorization (Graphic Organizer #23 from `graphic-organizers-in-context-engineering.md`)
  - File content scanning and type detection (CAD vs. BIM vs. spreadsheet vs. PDF vs. code)
- **Output**: Raw file index used by Module 3 (Assembly)

### Module 3: Assembly
**Purpose**: Assemble the selected files into a structured context block for the LLM executor.
- **Input**: Raw file index from Module 2; task requirement mapping from Module 4
- **Output**: Structured context block (<1,000 tokens) for LLM executor
- **Techniques**: 
  - Compare & Contrast organizers (Graphic Organizer #5 from `graphic-organizers-in-context-engineering.md`) to differentiate file types
  - Hierarchy building (Graphic Organizer #100 from `graphic-organizers-in-context-engineering.md`) to organize files by task sub-section
  - Task requirement mapping (Mechanical/Electrical/Civil/Structural) to ensure all requirements are covered
- **Output**: Assembled context block passed to the LLM executor, with verification loop instructions

### Module 4: Compression
**Purpose**: Compress the context block to fit within token budgets while preserving critical engineering data.
- **Input**: Assembled context block from Module 3
- **Output**: Compressed context (<1,000 tokens) with critical data preserved
- **Techniques**: 
  - Head/Tail preservation: Retain first 30 lines and last 50 lines of solver outputs (see `context-compression-and-pruning.md`)
  - Controlled ablation documentation: Record "Added X, score changed from A to B" (see `context-writing-and-scratchpad.md`)
  - Error message extraction: Preserve exit codes and error messages; discard verbose convergence loops
  - Token budget management: Goal of <1,000 tokens total (200 task description + 800 selected files + 100 verification instructions)
- **Output**: Compressed context block passed to the LLM executor

### Module 5: Isolation
**Purpose**: Ensure context and verification state are isolated between tasks, as required by the PLE Hackathon's zero-outbound-network and per-task sandbox policies.
- **Input**: Context and verification state from Modules 1-4
- **Output**: Isolated state ready for task execution
- **Techniques**: 
  - Per-task scratchpad that is cleared between runs (see `context-writing-and-scratchpad.md`)
  - Artifacts directory that persists only essential outputs (≤512 MiB, ≤10,000 files, no Git LFS, no symlinks)
  - No cross-task state persistence; each task runs in an isolated Docker container
  - Heartbeat & timeout policy (see `serve-protocol-v1.md`): heartbeat every 30 minutes; 6-hour ceiling
- **Output**: Isolated state ready for task execution within PLE constraints

### Module 6: State Partitioning
**Purpose**: Partition context and verification state into logical categories that optimize both reasoning efficiency and deterministic check execution.
- **Input**: Context and verification state from Modules 1-5
- **Output**: Partitioned state with three categories:
  - **Context State** (<1,000 tokens): Relevant project files, task requirements map, compression artifacts
  - **Verification State**: FEA solver outputs, pass/fail flags for each hard safety invariant, diagnostic reports for failed checks
  - **Results State**: Task scores (p, G, O'), mean scores across 3 runs, Pareto frontier positioning
- **Techniques**: 
  - State category separation for optimized LLM attention (context gets dedicated token budget)
  - Persistent vs. per-task state distinction (artifacts persist; scratchpad clears between tasks)
  - Mean score computation: Mean across 3 independent runs (168 total container runs) for statistical rigor

---

## Engineering Phases

### Phase 1: Context Ingestion
**Goal**: Efficiently ingest and structure the 61-file project tree for the LLM executor.
- **Input**: Task directory with 61 project files
- **Output**: Context block (<1,000 tokens) passed to the LLM executor
- **Key Activities**:
  1. Module 2 (Ingestion): Scan and index all 61 files
  2. Module 3 (Assembly): Select and assemble top-K most relevant files
  3. Module 4 (Compression): Compress to <1,000 tokens
  4. Output: Context block + verification loop instructions

### Phase 2: Deterministic Verification
**Goal**: Run local FEA solvers to guarantee `G = 1` (hard safety pass) before submission.
- **Input**: Context block from Phase 1; task-specific solver scripts
- **Output**: `G = 1` confirmation or `G = 0` determination
- **Key Activities**:
  1. Tier 1: Fast Python frame solvers (<1s) — flag obvious violations
  2. Tier 2: 3D continuum FEA (ccx + Gmsh) — primary verification tier
  3. Tier 3: Multiphysics solvers (FEniCSx, Elmer, OpenFOAM) — complex phenomena
  4. Closed-loop self-repair: Max 5 iterations if violations found
  5. Output: `G = 1` confirmation or `G = 0` determination

### Phase 3: Hybrid Optimization
**Goal**: After `G = 1` is confirmed, optimize for objective reward (`O'`) without risking the 0.40 ceiling.
- **Input**: `G = 1` confirmation from Phase 2
- **Output**: Optimized submission with both `G = 1` and maximized `O'`
- **Key Activities**:
  1. Objective reward optimization: Cost minimization, material optimization, performance tuning
  2. Token budget rebalancing: Shift from context engineering to objective optimization
  3. Pareto frontier positioning: Plot performance vs. cost; target mean score ≥ 0.138
  4. Submission: Include both verification evidence and optimized deliverables

---

## Core Principles

### Principle 1: Context is 80% of the Work
- **Statement**: Of the total effort required to succeed in the PLE Hackathon, approximately 80% should be devoted to context engineering — efficiently ingesting, indexing, and reasoning over the 61-file project trees.
- **Rationale**: Without effective context engineering, the agent cannot find the relevant engineering data among 61 files; the LLM attends to low-utility noise; soft constraint satisfaction (`p`) drops significantly.
- **Implementation**: 
  - Devote ~4.8 of 6 hours to context ingestion, selection, and compression
  - Use RAG pipeline (see `retrieval-augmented-generation-for-engineering.md`)
  - Keep context block <1,000 tokens; reserve remaining tokens for verification and objective optimization

### Principle 2: Verification is 20% but Critical
- **Statement**: Although context engineering comprises ~80% of the work, deterministic verification is the critical 20% that determines whether the score caps at 0.40 or achieves the full range.
- **Rationale**: The scoring formula `s = 0.4*p + 0.6*G*O'` creates a mathematical cliff: even with `p = 0.91` (91% soft constraint satisfaction), if `G = 0` (any hard constraint fails), the maximum score is 0.40. The difference between scoring 0.40 and scoring ~0.84 is entirely determined by `G`.
- **Implementation**:
  - Devote ~1.2 of 6 hours to deterministic verification
  - Run the closed-loop verification pipeline (GEN → RUN → EVAL → REPAIR → RUN)
  - Prioritize `G = 1` confirmation before any objective optimization
  - If `G = 0` after 5 repair iterations, accept the 0.40 ceiling and focus on documenting lessons learned

### Principle 3: G = 1 Before Optimization
- **Statement**: The hard safety gate (`G = 1`) must be confirmed before any objective optimization (`O'`) is attempted. Optimization without `G = 1` is wasted effort because the 0.40 ceiling applies regardless of how well the objective is optimized.
- **Rationale**: The scoring formula `s = 0.4*p + 0.6*G*O'` multiplies the objective reward by `G`. If `G = 0`, the entire second half of the formula is zeroed, regardless of how well `O'` is optimized.
- **Implementation**:
  - Run the full verification pipeline (Tier 1 → Tier 2 → Tier 3) before any optimization
  - Only after `G = 1` is confirmed, shift focus to objective optimization
  - Document the `G = 1` confirmation in the scratchpad and the final submission

### Principle 4: Token Budget is Bounded
- **Statement**: The total token budget for each 6-hour task execution is bounded, and efficient use of this budget is critical for success. The total allocation is ~1,200 tokens maximum: ~200 for task description, ~800 for selected files, ~100 for verification loop instructions.
- **Rationale**: The 6-hour execution ceiling (21,600 seconds) combined with the 4GB RAM limit and no-internet policy means that token budget mismanagement is a leading cause of failure. Even with state-of-the-art models, exceeding the token budget causes attention head flooding and performance drops.
- **Implementation**:
  - Track token usage across the 6-hour execution window
  - Use the RAG pipeline to keep context <1,000 tokens
  - Reserve ~100 tokens for verification loop instructions
  - After 6 hours, any unfinished work is scored as `Cancelled` (score = 0)

---

## Module Interconnectivity Diagram

```mermaid
flowchart TD
    classDef module fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
    classDef phase fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef tech fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
    classDef solver fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
    classDef score fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    M1_Foundations["Module 1: Foundations"]:::module --> M2_Ingestion["Module 2: Ingestion"]:::module
    M2_Ingestion --> M3_Assembly["Module 3: Assembly"]:::module
    M3_Assembly --> M4_Compression["Module 4: Compression"]:::module
    M4_Compression --> M5_Isolation["Module 5: Isolation"]:::module
    M5_Isolation --> M6_State_Partitioning["Module 6: State Partitioning"]:::module
    
    %% Phase connections
    M6_State_Partitioning -->|Phase 1: Context Ingestion| P1_Context["Phase 1: Context Ingestion"]:::phase
    M6_State_Partitioning -->|Phase 2: Deterministic Verification| P2_Verification["Phase 2: Deterministic Verification"]:::phase
    M6_State_Partitioning -->|Phase 3: Hybrid Optimization| P3_Optimization["Phase 3: Hybrid Optimization"]:::phase
    
    %% Technique connections
    P1_Context -->|KWL Organizers| T1_KWL["T1: KWL Organizers"]:::tech
    P1_Context -->|Venn Diagrams| T2_Venn["T2: Venn Diagrams"]:::tech
    P1_Context -->|Fishbone Diagrams| T3_Fishbone["T3: Fishbone Diagrams"]:::tech
    P1_Context -->|Compare & Contrast| T4_Compare["T4: Compare & Contrast"]:::tech
    
    P2_Verification -->|Tier 1| T1_FastSolvers["Tier 1: Fast Python Solvers"]:::solver
    P2_Verification -->|Tier 2| T2_CalculiX["Tier 2: ccx + Gmsh"]:::solver
    P2_Verification -->|Tier 3| T3_Multiphysics["Tier 3: Multiphysics Solvers"]:::solver
    P2_Verification -->|Closed-Loop| CL_Repair["Closed-Loop Self-Repair"]:::solver
    
    P3_Optimization -->|Post-G=1| Obj_Optimization["Objective Optimization (O')"]:::score
    Obj_Optimization -->|s = 0.4p + 0.6G·O'| Final_Score["Final Score Calculation"]:::score
```
*(Reference: Module Interconnectivity Diagram; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 1)*

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[prompt-patterns-for-engineering-agents]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)