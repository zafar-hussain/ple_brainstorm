# Simulation and Verification Strategy (page 1)

```mermaid
flowchart TD
classDef strategy fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef tier fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef gate fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef result fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph SIMULATION_VERIFICATION["Simulation & Verification Strategy"]
        direction TB
        STRATEGY["Overall Strategy"]:::strategy
        TIER1["Tier 1: Fast Python Solvers (<1s)"]:::tier
        TIER2["Tier 2: 3D Continuum FEA (ccx + Gmsh)"]:::tier
        TIER3["Tier 3: Multiphysics Solvers"]:::tier
        GATE["Hard Safety Gate (G) Check"]:::gate
        RESULT["Final Score Calculation"]:::result
    end

    STRATEGY --> TIER1 --> TIER2 --> TIER3 --> GATE --> RESULT
```
*(Reference: Kevin Duncan #7 The IF Triangle; Graphic Organizers #1 Hierarchy; source: `raw/ple_hackathon.md`, p. 1)*

**Summary**: Strategy for integrating stochastic LLM agents with deterministic physical verification in the PLE Hackathon, ensuring hard safety gate compliance while maximizing soft constraint satisfaction.

**Sources**: `raw/ple-main/kit/artifacts.py`, `raw/ple_hackathon.md`, `raw/hackathon.md`, `raw/2610.30537v2.pdf`, `raw/structural_simulation_open_source.md`

**Last updated**: 2026-12-09

---

## End-to-End Verification Strategy

The PLE Hackathon's unique scoring formula `s = 0.4*p + 0.6*G*O'` creates a "mathematical cliff": while frontier models satisfy ~91% of soft constraints (`p = 0.91`), only ~41.3% pass all hard safety checks (`G = 1`). This strategy describes how to bridge the gap between probabilistic LLM reasoning and deterministic physical verification.

### 1. Overall Strategy
The overarching approach combines **context engineering** (efficiently ingesting and reasoning over 61-file project trees) with **deterministic verification** (running local FEA solvers to guarantee `G = 1`). The two are not mutually exclusive — winning submissions must excel at both.

The strategy unfolds in four phases:

#### Phase 1: Context Ingestion & Selection
- **Goal**: Identify and select the most relevant files from 61 per task
- **RAG Pipeline** (see `retrieval-augmented-generation-for-engineering.md`): Retriever → Reranker → Context Block Builder → Cache
- **Output**: <1,000 token context block passed to the LLM executor
- **Hard Safety Link**: Context selection prioritizes files that support deterministic verification (FEA input files, material property tables, boundary condition specs)

#### Phase 2: Agent Execution with Verification Loop
- **Goal**: Execute the engineering task while continuously checking `G = 1`
- **Closed-Loop Protocol**:
  1. **GEN**: Verifier auto-synthesizes solver script based on task type
  2. **RUN**: Execute solver inside sandbox via Serve Protocol v1's `exec` tool
  3. **EVAL**: Check invariants: `sigma_max <= Fy / FOS & delta <= L/360`
  4. **REPAIR**: If violations found, patch geometry/cross-sections and re-run
  5. **Loop**: Max 5 repair iterations; after 5 failures, mark `G = 0`
- **Output**: Either `G = 1` confirmation or `G = 0` determination

#### Phase 3: Objective Optimization (Only if G = 1)
- **Goal**: Optimize for objective reward (`O'`) after hard safety is confirmed
- **Only enabled if**: Verification loop confirmed `G = 1`
- **Activities**: Cost minimization, material optimization, performance tuning
- **Impact**: Without `G = 1`, any optimization is wasted — the 0.40 ceiling applies

#### Phase 4: Final Score Calculation
- **Formula**: `s = 0.4*p + 0.6*G*O'`
- **Inputs**:
  - `p` (soft constraint satisfaction): Computed by evaluator from task outputs
  - `G` (hard safety gate): Computed by evaluator via deterministic verification
  - `O'` (objective reward): Normalized comparison against naive baseline
- **Output**: Final mean score across 3 independent runs (168 total container runs)

### 2. Tier 1: Fast Python-Native Frame Solvers (<1s)
- **Purpose**: Quick preliminary checks; flag obvious safety violations before expensive Tier 2/3 runs
- **Engines**: `anaStruct`, `SfePy`, `sympy.physics.continuum_mechanics`
- **Target Tasks**: 10 Structural engineering tasks (multi-story moment frames, cantilever trusses, foundation piles)
- **Execution**: 20-line Python script via Serve Protocol v1's `exec` tool; `<0.2` seconds per run
- **Verification Check**: 
  - Max bending moment causes yielding? → `G = 0` if yes
  - Max shear exceeds limits? → `G = 0` if yes
  - Nodal deflection exceeds `L/360`? → `G = 0` if yes
- **Role in Strategy**: First pass; if Tier 1 fails, no need to run Tier 2/3 (already `G = 0`)

### 3. Tier 2: 3D Continuum Solid FEA (CalculiX `ccx` + `Gmsh`)
- **Purpose**: Primary verification tier; most tasks require Tier 2 for `G = 1` confirmation
- **Engines**: **CalculiX CrunchiX** (`ccx`), **Gmsh**
- **Workflow**:
  1. Agent writes parametric Gmsh script (`mesh.py`) for 3D tetrahedral mesh generation
  2. Agent synthesizes CalculiX `.inp` deck (`*ELASTIC`, `*PLASTIC`, `*BOUNDARY`, `*DLOAD`)
  3. Invokes `ccx model_deck` via bash
  4. Parses `.dat`/`.frd` results; extract max von Mises stress: `σ_vM,max ≤ σ_yield / FOS`
- **Verification Check**: `σ_vM,max > σ_yield / FOS` → `G = 0`
- **Role in Strategy**: Main verification tier; most tasks reach `G = 1` confirmation here

### 4. Tier 3: Multiphysics and Advanced Mechanics
- **Purpose**: Complex coupled phenomena that Tier 2 cannot address alone
- **Engines**: `FEniCS`/`FEniCSx`, `Elmer`, `OpenFOAM`
- **Application**: 
  - Fluid pressure loads on facades
  - Conjugate heat transfer in cooling loops
  - Non-linear concrete cracking
  - Thermal-structural coupling
- **Verification Check**: Coupled system constraint violations → `G = 0`
- **Role in Strategy**: Used for tasks where Tier 2 is insufficient; lower frequency of use (∼10% of tasks)

### 5. Hard Safety Gate (G) Check
- **The Mathematical Cliff**: `s = 0.4*p + 0.6*G*O'`
  - `p` ∈ [0.0, 1.0]: Soft constraint satisfaction rate (baseline ~0.91)
  - `G` ∈ {0, 1}: Hard safety gate (1 = all constraints pass, 0 = any fail)
  - `O'` ∈ [0.0, 1.0]: Objective reward (normalized against naive baseline)
- **If G = 0**: Maximum possible score = 0.40, regardless of `p` or `O'`
- **If G = 1**: Full score possible: `s = 0.4*p + 0.6*O'`
- **Verification Process**: 
  - Tier 1 → Tier 2 → Tier 3 pipeline
  - Each tier checks specific invariant sets
  - All invariants must pass for `G = 1`
  - Any single failure sets `G = 0`

### 6. Final Score Calculation
- **3 Independent Runs**: Each run independently computes `p`, `G`, `O'`
- **Mean Score**: Mean across 3 runs; must be ≥ 0.138 to qualify for Pareto frontier
- **Pareto Frontier**: Performance vs. cost plot; top 3 by mean score win $250k/$100k/$50k
- **Example Scenarios**:
  - **Unverified Naive Design**: p = 0.95, G = 0, O' = 0.85 → s = 0.380 (score capped at 0.40 ceiling)
  - **Fully Verified Compliant Design**: p = 0.90, G = 1, O' = 0.80 → s = 0.840 (top leaderboard tier)

---

## Strategy Decision Tree

```mermaid
flowchart TD
    classDef startNode fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
    classDef decision fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
    classDef rag fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef exec fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef tier fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
    classDef passNode fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px;
    classDef failNode fill:#ffebee,stroke:#c62828,stroke-width:2px;

    A["Start Task"]:::startNode --> B{"Context Ingestion
< 1,000 tokens?"}:::decision
    B -->|No| C["RAG Retrieval & Reranking
(Select top-K files)"]:::rag
    B -->|Yes| D["Execute Agent
via Serve Protocol v1"]:::exec
    C --> D
    D --> E{"Verification Loop
Start (Tier 1)?"}:::decision
    E -->|Yes| F["Tier 1: anaStruct/SfePy/SymPy
(< 0.2s per run)"]:::tier
    E -->|No| G["Skip to Tier 2"]:::tier
    F -->|Pass| G["Tier 2: ccx + Gmsh
(2-15s per run)"]:::tier
    F -->|Fail| H["Closed-Loop Self-Repair"]:::failNode
    G -->|Pass| I["Tier 3: OpenFOAM/Elmer
(30-180s per run)"]:::tier
    G -->|Fail| H
    I -->|Pass| J["Compute Safety Margin G"]:::passNode
    I -->|Fail| H
    H --> D
    J -->|G = 1| K["Final Deliverable Submission"]:::passNode
    J -->|G = 0| H
```
*(Reference: Closed-Loop Verification Decision Tree; source: `raw/structural_simulation_open_source.md`, p. 1)*

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[retrieval-augmented-generation-for-engineering]] (page 1)
- [[open-source-simulation-tools]] (page 1)