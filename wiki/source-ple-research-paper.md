# Source: PLE Research Paper (page 1)

```mermaid
flowchart TD
classDef paper fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef finding fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef task fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef discipline fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    subgraph PLE_PAPER["Physical-Engineering's Last Exam (arXiv:2610.30537v2)"]
        direction TB
        F1["Finding 1: 85 Long-Horizon Tasks"]:::paper
        F2["Finding 2: 91% Soft / 41.3% Hard"]:::finding
        F3["Finding 3: Curation Methodology"]:::paper
        F4["Finding 4: Resource Consumption"]:::finding
    end

    subgraph TASK_BREAKDOWN["Task Distribution Across Disciplines"]
        discipline TB
        D1["Mechanical (30 tasks)"]:::task
        D2["Electrical (27 tasks)"]:::task
        D3["Civil (18 tasks)"]:::task
        D4["Structural (10 tasks)"]:::task
    end

    subgraph RESOURCE_STATS["Resource Consumption Stats"]
        direction TB
        TOKENS["Avg 27M tokens per task"]:::finding
        TIME["Avg 63 min runtime per task"]:::finding
        FILES["Avg 61 files per task"]:::task
    end

    F1 --> TASK_BREAKDOWN
    TASK_BREAKDOWN --> RESOURCE_STATS
    F2 --> RESOURCE_STATS
    F3 --> RESOURCE_STATS
    F4 --> RESOURCE_STATS
```
*(Reference: Graphic Organizers #26 Concept Map; source: `raw/2610.30537v2.pdf`, p. 1)*

**Summary**: Key findings and metrics from the PLE research paper (arXiv:2610.30537v2), introducing the 85-task benchmark, the soft/hard constraint scoring cliff, and the resource consumption characteristics that define the PLE Hackathon challenge.

**Sources**: `raw/2610.30537v2.pdf`

**Last updated**: 2026-12-09

---

## Key Findings from the PLE Research Paper

The PLE research paper (arXiv:2610.30537v2) introduces the Physical-Engineering's Last Exam benchmark and establishes the fundamental characteristics that make the Kaggle Hackathon both challenging and informative. Four key findings define the benchmark's design and difficulty.

### Finding 1: 85 Long-Horizon Tasks
- **Overview**: PLE consists of 85 expert-reviewed, long-horizon engineering tasks across four disciplines:
  - **Mechanical (30 tasks)**: Machine design, thermal systems, moving parts
  - **Electrical (27 tasks)**: Circuits, power distribution, control systems
  - **Civil (18 tasks)**: Buildings, bridges, infrastructure
  - **Structural (10 tasks)**: Frames, connections, load paths
- **Task Split**: 29 public development tasks (openly released with ground-truth verification scripts) + 56 hidden test tasks (used for Stage 2 live evaluation, 168 total container runs)
- **Significance**: The 85-task structure creates a comprehensive benchmark that spans the full range of engineering disciplines; no single discipline is sufficient on its own

### Finding 2: 91% Soft Constraint Satisfaction, but Only 41.3% Pass Hard Safety Checks
- **The Mathematical Cliff**: The benchmark scores designs via `s = 0.4*p + 0.6*G*O'`, where:
  - `p` = soft constraint satisfaction rate (baseline models achieve `p ≈ 0.91`)
  - `G` = hard safety gate (1 if all hard constraints pass, 0 if any fail)
  - `O'` = objective reward (normalized score)
- **The Cliff Effect**: While baseline models satisfy 91% of soft constraints, only 41.3% pass all hard safety checks (`G = 1`). This means:
  - **If G = 0**: Maximum possible score = 0.40, regardless of how well soft constraints are met
  - **If G = 1**: Full score possible = `0.4*p + 0.6*O'` (up to 1.00)
- **Significance**: This is the single most important finding for competition participants; it defines the strategy priority: `G = 1` confirmation before any objective optimization

### Finding 3: Curation Methodology
- **Expert-Authored Tasks**: Created end-to-end by practicing Professional Engineers (PEs); these tasks have ground-truth verification scripts and represent the "gold standard" of engineering problem design
- **Co-Authored Tasks**: Initial problem statements created by engineers, then synthesized into realistic project environments via an adversarial Creator-Solver pipeline; then difficulty-intensified and validated by expert engineers
- **Significance**: The curation methodology ensures that PLE tasks represent real-world engineering workflows that a licensed PE would sign off on; the adversarial Creator-Solver pipeline intensifies difficulty by creating environments where naive agent approaches fail

### Finding 4: Resource Consumption
- **Average 27M tokens** consumed per task (full task execution from context ingestion through solution generation)
- **Average 63 minutes** of agent runtime per task (within the 6-hour ceiling, but indicating significant per-task cost)
- **Average 61 project files** per task (∼5,170 files total across the 85-task benchmark)
- **File Types per Task**: 
  - 2D CAD (DWG/DXF drawings)
  - 3D BIM (IFC models)
  - Spreadsheets (Excel/CSV with material properties, load tables)
  - PDFs (design specifications, municipal codes, regulatory documents)
  - Code repositories (Python/MATLAB/Fortran solvers, configuration files)
- **Significance**: The resource consumption figures highlight three critical constraints for competition participants:
  1. **Token budget**: 27M tokens per task far exceeds typical model context windows; RAG pipeline compression is essential
  2. **Time budget**: 63 minutes average runtime per task; the 6-hour ceiling means only ∼5.7 average-duration tasks can be completed per run
  3. **File management**: 61 files per task requires systematic context selection and assembly (see `context-selection-and-assembly.md`)

---

## Task Distribution Detail

### Mechanical Engineering (30 tasks)
- **Focus**: Machine design, thermal systems, moving parts
- **File Types**: CAD assemblies, thermal analysis reports, material property tables, motor control diagrams
- **Example Tasks**: Pipeline system design, HVAC heat load calculation, powertrain component analysis

### Electrical Engineering (27 tasks)
- **Focus**: Circuits, power distribution, control systems
- **File Types**: Electrical schematics, power distribution tables, voltage drop calculations, signal flow diagrams
- **Example Tasks**: Motor control design, power distribution system analysis, signal processing circuit validation

### Civil Engineering (18 tasks)
- **Focus**: Buildings, bridges, infrastructure
- **File Types**: Grading plans, drainage maps, code compliance matrices, foundation design drawings
- **Example Tasks**: Bridge foundation design, site grading optimization, stormwater system validation

### Structural Engineering (10 tasks)
- **Focus**: Frames, connections, load paths
- **File Types**: Beam calculation drawings, connection detail diagrams, load path diagrams, seismic/wind load combinations
- **Example Tasks**: Multi-story moment frame analysis, cantilever truss design, foundation pile assessment

---

## Resource Consumption in Detail

### Token Consumption
- **Mean**: 27M tokens per task
- **Distribution**: Task-dependent; some tasks consume 10M tokens, others 50M+ tokens
- **RAG Implication**: The full 61-file project tree cannot be dumped into the LLM context; the RAG pipeline (see `retrieval-augmented-generation-for-engineering.md`) must compress to <1,000 tokens while preserving critical data

### Runtime
- **Mean**: 63 minutes per task
- **Distribution**: Task-dependent; some tasks complete in 10-15 minutes, others approach the 6-hour ceiling
- **Competition Implication**: The 6-hour ceiling means agents must complete context ingestion, verification, and submission within this window; efficient task execution is critical

### File Count
- **Mean**: 61 files per task
- **Total across 85 tasks**: ∼5,170 files
- **Competition Implication**: Each task requires systematic file selection and assembly; no agent can reasonably read all 61 files in full within 6 hours

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[kaggle-competition-overview|kaggle-competition-overview.md]] (page 1)
- [[evaluation-and-grading|evaluation-and-grading.md]] (page 1)