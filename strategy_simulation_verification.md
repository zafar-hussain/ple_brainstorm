# PLE Hackathon Simulation Verification Strategy

```mermaid
flowchart TD
    subgraph STAGE_INGEST["1. Problem Ingestion & Constraint Classification"]
        PROB["Task Specification & Repo Code (61 Files)"] --> PARSE["Constraint Parser Agent"]
        PARSE --> SOFT["Soft Constraints (p)<br/>• Naming conventions<br/>• File layouts & schemas<br/>• Formatting compliance"]
        PARSE --> HARD["Hard Safety Invariants (G)<br/>• Yield & ultimate stress (sigma <= Fy / FOS)<br/>• Serviceability deflection (delta <= L/360)<br/>• Buckling, thermal, & clearance limits"]
    end

    subgraph STAGE_TIERED["2. Tiered Deterministic Simulation Stack"]
        direction TB
        HARD --> TIER_ROUTER{"Structural / Domain Classifier"}
        
        TIER_ROUTER -- "Truss, 2D/3D Beams, Frames" --> TIER1["Tier 1: Fast Python Solvers (<1s)<br/>• anaStruct / SfePy / SymPy<br/>• Direct stiffness matrix inversion<br/>• Bending (M), Shear (V), Deflection (delta)"]
        
        TIER_ROUTER -- "Continuum, Solid, Stress Concen." --> TIER2["Tier 2: 3D Solid FEA (1s - 30s)<br/>• CalculiX CrunchiX (ccx) + Gmsh API<br/>• Abaqus-compatible .inp syntax<br/>• von Mises yield & contact stresses"]
        
        TIER_ROUTER -- "Thermal, Non-Linear, Multiphysics" --> TIER3["Tier 3: Multiphysics Engines (Deep)<br/>• OpenSeesPy / FEniCSx / Elmer<br/>• Non-linear plasticity & dynamic response"]
    end

    subgraph STAGE_REPAIR["3. Closed-Loop Self-Repair & Gate Verification"]
        TIER1 --> SIM_EXEC["Headless Solver Execution (`exec`)"]
        TIER2 --> SIM_EXEC
        TIER3 --> SIM_EXEC
        
        SIM_EXEC --> GATE_CHECK{"Hard Safety Gate Check:<br/>Are ALL invariants satisfied?<br/>(G == 1 ?)"}
        
        GATE_CHECK -- "Violations Found (G = 0)" --> DIAGNOSE["Ishikawa / Fishbone Diagnostic Engine<br/>• Identify exact overstressed node / element<br/>• Compute margin deficit (Delta_sigma, Delta_delta)"]
        DIAGNOSE --> RESIZE["Targeted Parametric Patching<br/>• Upsize section modulus (Z), flange thickness (tf)<br/>• Stiffener addition / grade upgrade"]
        RESIZE --> SIM_EXEC
        
        GATE_CHECK -- "Passed (G == 1)" --> TIME_CHECK{"Turn / Time Remaining Budget?"}
        TIME_CHECK -- "Sufficient Time (>30m)" --> OPTIMIZE["Objective Optimizer (O')<br/>• Iterative mass / volume pruning<br/>• Maintain 15% safety margin above threshold"]
        OPTIMIZE --> SIM_EXEC
        TIME_CHECK -- "Tight Time (<30m)" --> FREEZE["Freeze Safe Conservative Design<br/>(Lock G = 1, prevent 0.40 ceiling collapse)"]
    end

    subgraph STAGE_SUBMISSION["4. Certified Submission Generation"]
        FREEZE --> EMIT["Generate Verified Deliverable"]
        GATE_CHECK -- "Optimal Safe Point" --> EMIT
        EMIT --> VERIFY_PASS["Pre-Submission Self-Audit Receipt<br/>• Simulation logs & invariant proof table<br/>• Emit Serve Protocol v1 'finish' frame"]
    end
```

## Executive Summary

In the Google Physical-Engineering's Last Exam (PLE) Hackathon, participants build autonomous agent harnesses to solve complex real-world physical and structural engineering challenges. While frontier foundation models excel at surface-level constraint adherence ($p \approx 0.91$), official benchmark findings reveal a catastrophic failure mode: **58.7% of solutions breach hard safety constraints ($G = 0$)**, collapsing their final item score to below $0.40$:

$$s = 0.4 \cdot p + 0.6 \cdot G \cdot O'$$

Because LLMs cannot reliably perform tensor contractions, matrix inversions, or multi-dimensional differential equations in their parametric memory, probabilistic reasoning alone is fatal. 

This document defines the **Simulation Verification Strategy** for the PLE Hackathon: an end-to-end, deterministic verification pipeline pairing LLM agents with headless, open-source FEA and structural solvers inside the competition container sandbox to mathematically guarantee $G = 1$ before deliverable submission.

---

## 1. Problem Landscape & The $G$-Factor Imperative

### 1.1 The Mathematical Scoring Penalty
The benchmark evaluation assesses three variables:
1. **$p \in [0.0, 1.0]$ (Soft Constraints)**: Formatting, code schema, naming, documentation.
2. **$G \in \{0, 1\}$ (Hard Safety Gate)**: Binary compliance with physical reality (stresses below yield, deflections below serviceability limits, no plastic collapse).
3. **$O' \in [0.0, 1.0]$ (Objective Score)**: Cost, weight, or energy optimization compared to naive baselines.

```
+------------------------------------+---------+-------+--------+-------------+
| Scenario                           | p       | G     | O'     | Total Score |
+------------------------------------+---------+-------+--------+-------------+
| Naive Unverified Optimization      | 0.95    | 0     | 0.90   | 0.380       |
| Conservative Verified Baseline     | 0.90    | 1     | 0.20   | 0.480       |
| Verified Optimized Design (Target) | 0.92    | 1     | 0.85   | 0.878       |
+------------------------------------+---------+-------+--------+-------------+
```

> **Strategic Directive #1**: Optimization ($O'$) without deterministic verification is negative expected value. The harness must never optimize weight or material cost until $G = 1$ is mathematically certified.

---

## 2. Multi-Tier Headless Simulation Architecture

To operate efficiently within the 6-hour container limit and constrained CPU resources, the harness deploys a **3-Tier Simulation Stack**:

```mermaid
classDiagram
    class Tier1FastSolvers {
        +Engine: anaStruct, SfePy, SymPy
        +Latency: <0.5 seconds
        +Memory: <100MB
        +Scope: 2D/3D Trusses, Frame deflection, Moment diagrams
        +solve_frame(nodes, elements, loads)
    }

    class Tier2ContinuumFEA {
        +Engine: CalculiX (ccx) + Gmsh Python API
        +Latency: 2 - 30 seconds
        +Memory: 200MB - 1GB
        +Scope: 3D Solids, Stress concentrations, Von Mises yield
        +generate_mesh(cad_geometry)
        +execute_ccx(inp_file)
        +parse_frd_results()
    }

    class Tier3DeepMultiphysics {
        +Engine: OpenSeesPy, FEniCSx, Elmer
        +Latency: 30 - 180 seconds
        +Memory: 1GB - 4GB
        +Scope: Non-linear plasticity, Dynamic seismic, Contact
        +solve_nonlinear(pde_spec)
    }

    Tier1FastSolvers <|-- Tier2ContinuumFEA : Escalates On Continuum Geometry
    Tier2ContinuumFEA <|-- Tier3DeepMultiphysics : Escalates On Non-Linear/Coupling
```

### 2.1 Tier 1: Fast Python Frame Solvers (Sub-Second Feedback)
- **Tools**: `anaStruct`, `SfePy`, `sympy.physics.continuum_mechanics`
- **Application**: 1D and 2D frame structures, steel trusses, cantilever beams, continuous floor slabs.
- **Workflow**:
  1. The agent parses structural topology into standard node coordinate arrays and element connectivity matrices.
  2. Runs instantaneous direct stiffness calculations via `anaStruct`.
  3. Extracts shear forces ($V$), bending moments ($M$), and nodal deflections ($\Delta$).
  4. Asserts:
     $$\max(\Delta) \le \frac{L}{360}, \quad \frac{M_{\max}}{Z_x} \le \frac{F_y}{1.67}$$

### 2.2 Tier 2: 3D Continuum Solid FEA (CalculiX `ccx` + `Gmsh`)
- **Tools**: **CalculiX CrunchiX** (`ccx`), **Gmsh Python API** (`gmsh`)
- **Why CalculiX**: A compiled C binary, fully headless, Abaqus `.inp` compatible, ultra-fast for solid elasticity.
- **Application**: Machine brackets, connecting plates, bolt hole stress concentrations, weldments.
- **Workflow**:
  1. **Parametric Mesh**: Agent writes a short Python script using `gmsh` to mesh STEP/BREP/geometry into linear/quadratic tetrahedral elements (`C3D4` / `C3D10`).
  2. **Deck Synthesis**: Agent formats boundary conditions and concentrated/distributed loads into an Abaqus `.inp` text deck:
     ```inp
     *HEADING
     Structural Bracket Verification
     *NODE, INPUT=nodes.inc
     *ELEMENT, TYPE=C3D10, ELSET=EALL, INPUT=elements.inc
     *MATERIAL, NAME=STEEL_A36
     *ELASTIC
     200000.0, 0.3
     *STEP
     *STATIC
     *BOUNDARY
     NFIXED, 1, 3, 0.0
     *CLOAD
     NLOAD, 2, -15000.0
     *NODE FILE
     U
     *EL FILE
     S
     *END STEP
     ```
  3. **Execution**: Evaluated via headless CLI `ccx -i bracket`.
  4. **Post-Processing**: Python parser reads binary or ASCII `.frd` files to query peak von Mises stresses $\sigma_{\text{vM}}$.

### 2.3 Tier 3: Non-Linear & Multiphysics Solvers (Deep Analysis)
- **Tools**: `OpenSeesPy`, `FEniCSx`, `Elmer`
- **Application**: Geotechnical soil-structure interaction, large displacement cable sag, seismic response spectra, thermal-structural expansions.

---

## 3. Closed-Loop Invariant Verification & Self-Repair

When a simulation identifies that an invariant is violated ($G = 0$), the agent harness does **not** perform random prompt rewriting. Instead, it enters an algorithmic **Diagnostic & Self-Repair Loop**.

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Harness Coordinator
    participant Verifier as Simulation Verifier Agent
    participant Solver as Sandbox Solver (ccx/anaStruct)
    participant Patch as Parametric Repair Engine

    Agent->>Verifier: Dispatch Design Candidate + Constraints
    Verifier->>Solver: Generate & Execute Solver Script (`exec`)
    Solver-->>Verifier: Return FEA Results (sigma_max, delta_max, buckling_load)
    
    alt Invariants Breached (G = 0)
        Verifier->>Patch: Emit Violation Report (Overstress: +34% at Node 42)
        Note over Patch: Apply Fishbone Diagnostic:<br/>Root cause is insufficient section modulus (Z)
        Patch->>Patch: Upsize section: W12x26 -> W14x34 (+45% Zx)
        Patch->>Solver: Re-run Solver on Patched Geometry
        Solver-->>Verifier: Return Updated Results (sigma_max <= Fy / 1.67)
    end

    Verifier->>Agent: Certify Safety Compliance (G = 1 Confirmed)
```

### 3.1 The Deterministic Invariant Assertion Matrix
Before any deliverable is stamped as valid, the harness runs the following verification assertions:

| Discipline | Verification Metric | Invariant Formula | Pass Condition |
|---|---|---|---|
| **Structural** | Peak Bending & Axial Stress | $\sigma_{\max} = \frac{P}{A} + \frac{M}{Z}$ | $\sigma_{\max} \le \frac{F_y}{\text{AISC FOS}}$ |
| **Structural** | Serviceability Deflection | $\delta_{\text{midspan}}$ | $\delta_{\max} \le \frac{L}{360}$ (Live) / $\frac{L}{240}$ (Total) |
| **Structural** | Euler Column Buckling | $P_{\text{cr}} = \frac{\pi^2 E I}{(K L)^2}$ | $P_{\text{axial}} \le \frac{P_{\text{cr}}}{2.0}$ |
| **Mechanical** | Von Mises Yield | $\sigma_{\text{vM}} = \sqrt{\frac{1}{2}[(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2]}$ | $\sigma_{\text{vM}} \le \frac{S_y}{\text{FOS}}$ |
| **Thermal** | Heat Dissipation & Max Temp | $T_{\max} = T_{\text{ambient}} + \Delta T$ | $T_{\max} \le T_{\text{junction, max}} - 20^\circ\text{C}$ |
| **Electrical** | Voltage Drop & Ampacity | $\Delta V = I \cdot R_{\text{cable}}$ | $\Delta V \le 0.03 \cdot V_{\text{nominal}}$ |

---

## 4. Time-Aware Trajectory & Safety Buffer Management

The PLE Hackathon imposes a hard 6-hour execution ceiling per container. The harness must dynamically manage its simulation and optimization budget using an **Energy Line Model** (adapted from Duncan Diagram #38):

```mermaid
timeline
    title Trajectory Timeline & Verification Milestones
    0h - 1h : Phase 1 - Ingestion & Architecture : Parse 61 files, extract hard invariants, establish initial conservative baseline (G = 1 guaranteed).
    1h - 3h : Phase 2 - Primary Simulation & Invariant Proof : Tier 1 & 2 simulations executed. Resolve all stress and deflection violations.
    3h - 5h : Phase 3 - Bounded Objective Optimization : Prune material volume and minimize cost while retaining 15% safety buffer above limits.
    5h - 5.5h : Phase 4 - Full Verification Re-Run : Run clean end-to-end simulation sweep across all components.
    5.5h - 6h : Phase 5 - Gate Freeze & Delivery : Emergency fallback window. Freeze last verified G=1 deliverable and emit finish frame.
```

### 4.1 The 15% Safety Margin Buffer Rule
When performing iterative optimization ($O'$), LLM agents often shave material down to the exact mathematical limit ($0.999 \times F_y$). Because the evaluation harness may employ slightly different mesh densities, integration schemes, or rounding tolerances:
- **Rule**: The harness must enforce a **15% artificial safety buffer** during optimization:
  $$\sigma_{\text{design\_limit}} = 0.85 \times \left(\frac{F_y}{\text{FOS}}\right)$$
- If the agent's optimized design violates this internal buffer, the optimizer rejects the step, preventing catastrophic boundary failure on the hidden benchmark grader.

### 4.2 Graceful Emergency Fallback
If elapsed container time crosses **5 hours 30 minutes** ($>91\%$ of limit):
1. Immediately abort active optimization loops.
2. Revert to the last known checkpoint where all invariants evaluated to $G = 1$.
3. Re-verify the package format and schema compliance.
4. Emit Serve Protocol v1's `finish` frame to guarantee capture of the $s \ge 0.4 \cdot p + 0.6 \cdot G \cdot O'$ score, eliminating the risk of a container timeout (0 points).

---

## 5. Implementation Roadmap for the Hackathon Harness

```mermaid
gantt
    title Harness Simulation Verification Implementation
    dateFormat  YYYY-MM-DD
    section Container Setup
    Compile CalculiX ccx & Gmsh binaries     :a1, 2026-12-11, 2d
    Install anaStruct, SfePy, OpenSeesPy     :a2, after a1, 1d
    section Verifier Agent
    Build Invariant Extraction Parser        :b1, 2026-12-13, 2d
    Implement Tier 1 Frame Solver Tool       :b2, after b1, 2d
    Implement Tier 2 CalculiX Deck Generator :b3, after b2, 3d
    section Closed-Loop Control
    Implement Fishbone Diagnostic Engine     :c1, 2026-12-18, 2d
    Build 15% Safety Buffer Optimizer        :c2, after c1, 2d
    End-to-End Dev-Set Validation (29 tasks) :c3, after c2, 3d
```

1. **Step 1: Container Pre-Bake**: Ensure `ccx`, `gmsh`, `anastruct`, `sfepy`, `sympy`, and `openseespy` are fully installed in `/opt/harness/venv` within the submission Dockerfile to eliminate runtime network installation failures.
2. **Step 2: Deterministic Verification Subagent**: Isolate simulation execution into an independent subagent with specialized prompt templates for invariant extraction and FEA deck generation.
3. **Step 3: Verification Audit Receipt**: Require every submission to output a `verification_receipt.json` documenting maximum stresses, deflections, safety factors, and solver convergence logs alongside the final deliverable.
