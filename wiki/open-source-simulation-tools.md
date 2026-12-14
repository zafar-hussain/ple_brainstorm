# Open-Source Simulation Tools (page 1)

```mermaid
flowchart TD
classDef tier1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef tier2 fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef tier3 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef tool fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph SIMULATION_TOOLS["Open-Source FEA and Simulation Tools"]
        direction TB
        T1["Tier 1: Fast Python-Native Frame Solvers (<1s)<br/>• anaStruct / SfePy / SymPy"]:::tier1
        T2["Tier 2: 3D Continuum FEA (CalculiX + Gmsh)<br/>• CalculiX CrunchiX (ccx) + Gmsh Python API"]:::tier2
        T3["Tier 3: Multiphysics and Advanced Mechanics<br/>• FEniCSx / Elmer / Code_Aster"]:::tier3
        CLOSED_LOOP["Closed-Loop Self-Repair Cycle<br/>• GEN → RUN → EVAL → REPAIR → RUN"]:::tool
    end

    T1 --> T2 --> T3
    T1 -.-> CLOSED_LOOP
    T2 -.-> CLOSED_LOOP
```
*(Reference: Kevin Duncan #12 Priority Matrix / 3-Tier Toolchain; source: `raw/structural_simulation_open_source.md`, p. 1)*

**Summary**: Catalog of open-source FEA and simulation tools integrated into PLE agent harnesses for deterministic verification, guaranteeing hard safety gate (`G = 1`) compliance.

**Sources**: `raw/structural_simulation_open_source.md`, `raw/ple_hackathon.md`, `raw/hackathon.md`, `raw/ple-main/kit/artifacts.py`

**Last updated**: 2026-12-09

---

## Three-Tier Solver Stack

### Tier 1: Fast Python-Native Frame Solvers (Sub-Second)
- **Engines**: `anaStruct`, `SfePy`, `sympy.physics.continuum_mechanics`
- **Installation**: Pre-installed in `/opt/harness/venv` via `uv pip install anastruct sfepy sympy` in `submission.yaml`.
- **Target Tasks**: 10 Structural engineering tasks (multi-story moment frames, cantilever trusses, foundation piles).
- **Execution**: The verifier writes a concise 20-line Python script that models nodes, beam elements, and load combinations, executing via Serve Protocol v1's `exec` tool. It extracts max bending moments ($M_{\text{max}}$), shear forces ($V_{\text{max}}$), and nodal deflections ($\delta_{\text{max}}$) in $<0.2$ seconds.
- **Verification Check**: $M_{\text{max}}$ causes yielding? $\delta_{\text{max}}$ exceeds $L/360$? → If yes, $G = 0$.

### Tier 2: 3D Continuum Solid FEA (CalculiX `ccx` + `Gmsh`)
- **Engines**: **CalculiX CrunchiX** (`ccx`), **Gmsh**
- **Why CalculiX**: A standalone, compiled C binary that uses native Abaqus-compatible `.inp` syntax. It runs completely headless, consumes minimal RAM, and solves linear and non-linear 3D continuum mechanics in seconds (source: structural_simulation_open_source.md).
- **Target Tasks**: Mechanical parts, structural brackets, stress concentrations, and thermal expansion problems.
- **Workflow**:
  1. The agent writes a parametric Gmsh script (`mesh.py`) to generate a 3D tetrahedral mesh.
  2. Synthesizes a CalculiX `.inp` deck declaring material properties (`*ELASTIC`, `*PLASTIC`), boundary conditions (`*BOUNDARY`), and pressure loads (`*DLOAD`).
  3. Invokes `ccx model_deck` via bash.
  4. Parses the generated `.dat` or `.frd` results to extract maximum von Mises stress:
     $$\sigma_{\text{vM, max}} \le \frac{\sigma_{\text{yield}}}{\text{FOS}}$$
- **Verification Check**: $\sigma_{\text{vM, max}} > \sigma_{\text{yield}} / \text{FOS}$ → $G = 0$.

### Tier 3: Multiphysics and Advanced Mechanics
- **Engines**: `FEniCS / FEniCSx`, `Elmer`, `OpenFOAM`
- **Application**: Complex coupled phenomena (fluid pressure loads on facades, conjugate heat transfer in cooling loops, non-linear concrete cracking).
- **Verification Check**: Coupled system constraint violations → $G = 0$.

---

## Closed-Loop Self-Repair Protocol

When an FEA verification run detects an invariant violation:

1. **Diagnostic Extraction**: The verifier extracts the exact failure mode (e.g., `Beam Member #4 exceeded allowable bending stress by 18.4%`).
2. **Parametric Feedback**: The verifier writes the diagnostic report to `scratchpad.md`.
3. **Automated Upsizing**: The executor is prompted to adjust section sizes (e.g., incrementing from `W18x35` to `W21x44`) and re-run the verification script until all constraints satisfy $G = 1$.
4. **Loop Limit**: Maximum 5 repair iterations per task; after 5 failures, the harness marks $G = 0$ and proceeds with diminished soft-constraint score only.

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)
- [[hard-safety-gate-g-factor]] (page 1)