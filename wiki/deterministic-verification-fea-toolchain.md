# Deterministic Verification & FEA Toolchain (page 1)

```mermaid
flowchart TD
classDef tier1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef tier2 fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef tier3 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef closed fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;
classDef pass fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px;

subgraph VERIFICATION_TIERS["Deterministic Verification Toolchain"]
    direction TB
    subgraph T1["Tier 1: Fast Python Frame Solvers (<1s)"]
        T1_ENG["anaStruct / SfePy / SymPy"]
        T1_APPL["• 2D/3D steel & timber beam/column frames<br/>• Bending moments (M), shear (V), deflection (delta)<br/>• Closed-form analytical equilibrium checks"]
    end

    subgraph T2["Tier 2: 3D Continuum Mechanics & Stress (1s - 30s)"]
        T2_ENG["CalculiX (ccx) + Gmsh Python API"]
        T2_APPL["• 3D solid continuum finite element analysis<br/>• von Mises stress concentration & yield validation<br/>• Thermal-structural coupling & deformation"]
    end

    subgraph T3["Tier 3: Non-Linear & Multiphysics Solvers (Deep)"]
        T3_ENG["FEniCSx / Elmer / Code_Aster"]
        T3_APPL["• Plastic deformation, contact mechanics, buckling<br/>• Fluid-structure interaction & thermal dissipation"]
    end

    T1 --> T2 --> T3
end

subgraph CLOSED_LOOP["Closed-Loop Self-Repair Cycle"]
    GEN["Verifier: Auto-Synthesize Solver Script"]:::pass
    RUN["Execute Solver inside Sandbox (`exec`)"]
    EVAL{"Check Invariants:<br/>sigma_max <= Fy / FOS & delta <= L/360"}
    REPAIR["Patch Geometry / Cross-Sections"]
    PASS["Emit 'finish' Protocol Frame"]:::pass

    GEN --> RUN --> EVAL
    EVAL -- "Violation Found" --> REPAIR --> RUN
    EVAL -- "All Invariants Pass" --> PASS
end

T1 -.-> RUN
T2 -.-> RUN
```
*(Reference: Kevin Duncan #12 Priority Matrix / Tiered Triage; Graphic Organizers #41 Process Flow; source: `raw/structural_simulation_open_source.md`, p. 1)*

**Summary**: Specification of open-source structural simulation, finite element analysis (FEA), and mathematical verification engines integrated into the PLE agent harness to guarantee physical compliance.

**Sources**: `raw/structural_simulation_open_source.md`, `raw/ple_hackathon.md`, `raw/hackathon.md`

**Last updated**: 2026-12-09

---

## Why Deterministic Verification is Essential

In the [[google-agent-harness-hackathon]], frontier LLMs achieve a 91% soft constraint satisfaction rate ($p = 0.91$), yet fail the hard safety check ($G = 0$) on **58.7% of tasks** (source: hackathon.md).

LLMs struggle with reliable multi-step arithmetic, matrix inversion, and spatial stress tensors in their internal attention weights. By pairing the agent with headless, open-source FEA solvers, the harness moves from probabilistic guessing to **deterministic proof** before signaling deliverable completion.

---

## The Three-Tier Solver Stack

### Tier 1: Fast Python-Native Frame Solvers (Sub-Second)
- **Engines**: `anaStruct`, `SfePy`, `sympy.physics.continuum_mechanics`
- **Installation**: Pre-installed in `/opt/harness/venv` via `uv pip install anastruct sfepy sympy` in `submission.yaml`.
- **Target Tasks**: 10 Structural engineering tasks (multi-story moment frames, cantilever trusses, foundation piles).
- **Execution**: The verifier writes a concise 20-line Python script that models nodes, beam elements, and load combinations, executing via Serve Protocol v1's `exec` tool. It extracts max bending moments ($M_{\text{max}}$), shear forces ($V_{\text{max}}$), and nodal deflections ($\delta_{\text{max}}$) in $<0.2$ seconds.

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

### Tier 3: Multiphysics and Advanced Mechanics
- **Engines**: `FEniCS / FEniCSx`, `Elmer`, `OpenFOAM`
- **Application**: Complex coupled phenomena (fluid pressure loads on facades, conjugate heat transfer in cooling loops, non-linear concrete cracking).

---

## Closed-Loop Self-Repair Protocol

When an FEA verification run detects an invariant violation:

1. **Diagnostic Extraction**: The verifier extracts the exact failure mode (e.g., `Beam Member #4 exceeded allowable bending stress by 18.4%`).
2. **Parametric Feedback**: The verifier writes the diagnostic report to `scratchpad.md`.
3. **Automated Upsizing**: The executor is prompted to adjust section sizes (e.g., incrementing from `W18x35` to `W21x44`) and re-run the verification script until all constraints satisfy $G = 1$.

---

## Related pages

- [[source-ple-agent-harness-architecture]] (page 1)

- [[hard-safety-gate-g-factor]] (page 1)
- [[open-source-simulation-tools]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)
- [[serve-protocol-v1]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)