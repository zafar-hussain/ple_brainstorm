# Visual Problem Solving in Agent Harnesses (page 1)

**Summary**: Applies Kevin Duncan's visual thinking operating system (50 frameworks across 5 geometries) to agent harness engineering, trade-off negotiation, multi-source synthesis, and token budget management in the Google PLE Hackathon.

**Sources**: `raw/hackathon.md`, `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, `~/.agents/skills/visual-problem-solving/SKILL.md`

**Last updated**: 2026-12-10

---

## Memory Map: Visual Thinking in Engineering Agent Systems

```mermaid
flowchart TD
classDef triangle fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef square fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef circle fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef timeline fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef flow fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

subgraph DuncanGeometries["Duncan's 5 Geometries Applied to Agents"]
    G1["1. Triangles & Trilemmas<br/>(The IF Triangle #7: Cost vs Latency vs Physics Accuracy)"]
    G2["2. Squares & Matrices<br/>(Priority Matrix #12: Deterministic Solver Triage)"]:::square
    G3["3. Circles & Boundaries<br/>(The Target/Onion #21: Agent Influence vs Environment)"]:::circle
    G4["4. Timelines & Budgets<br/>(The Energy Line #38: 6-Hour Turn Allocation)"]:::timeline
    G5["5. Flows & Synthesis<br/>(The Bow Tie #46: 61-File Ingestion to 1 Action Plan)"]:::flow
end

subgraph AgentOutcomes["Harness Engineering Outcomes"]
    O1["Surviving Hard Safety Gates (G > 0)"]
    O2["Zero Token Blowups on 1M Context Windows"]
    O3["Decoupled Planner-Executor-Verifier Architecture"]
end

G1 & G2 & G3 & G4 & G5 --> AgentOutcomes
```
*(Reference: Kevin Duncan's 5 Foundational Geometries from The Diagrams Book; source: `~/.agents/skills/visual-problem-solving/SKILL.md`, p. 1)*

---

## 1. Triple Constraints & The IF Triangle (Diagram #7)

In physical-engineering benchmarks like PLE, agents operate under strict constraints: token budget, execution time (6-hour per-task limit), and numerical accuracy (FEA convergence tolerances).

```mermaid
flowchart TD
    classDef accuracy fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef latency fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    classDef cost fill:#f8d7da,stroke:#dc3545,stroke-width:2px;

    A["Physics Accuracy (FEA Mesh Density / G-Factor > 0)"]:::accuracy
    B["Latency & Runtime (6-Hour Per-Task Budget)"]:::latency
    C["Token & Inference Cost ($400k Model Usage Quotas)"]:::cost

    A <--> B
    B <--> C
    C <--> A
```
*(Reference: Kevin Duncan Diagram #7 The IF Triangle, p. 19; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`)*

![The IF Triangle](assets/diagram-07-the-if-triangle.png)

### The Mandatory 'IF' Rule in Autonomous Planning
When the Planner subagent adapts to failing verification:
- **IF** the finite element solver fails convergence tolerance $\epsilon < 10^{-4}$, **THEN** increase mesh refinement but reduce prompt sampling iterations.
- **IF** runtime approaches the 4-hour mark (66% of budget), **THEN** swap from 3D solid FEA (`CalculiX`) to fast 1D/2D beam mechanics (`anaStruct` / `PyNite`).

---

## 2. Ingestion Synthesis: The Bow Tie Framework (Diagram #46)

A major hurdle in PLE tasks is the "61-file project dump", where engineering repositories contain CAD files, Python scripts, material tables, and regulatory specifications. An agent that dumps all files into prompt context suffers from attention distraction and token exhaustion.

```mermaid
flowchart LR
    classDef input fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
    classDef knot fill:#ffeaa7,stroke:#d35400,stroke-width:3px;
    classDef action fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

    subgraph MultiInputs["Messy Inputs (61 Project Files)"]
        F1["mesh.inp / geometry"]:::input
        F2["material_specs.csv"]:::input
        F3["boundary_conditions.json"]:::input
        F4["legacy_solver.py"]:::input
        F5["regulatory_codes.pdf"]:::input
    end

    subgraph Knot["Central Knot (Synthesized State)"]
        State["Single Structured Scratchpad:<br/>• Governing Equations<br/>• Material Yield Strengths<br/>• Boundary Coordinates<br/>• Target Safety Margin"]:::knot
    end

    subgraph Activation["Targeted Execution Wings"]
        E1["Mesh Generation Tool"]:::action
        E2["CalculiX ccx Solver"]:::action
        E3["Deterministic G-Factor Validator"]:::action
        E4["Final Markdown Solution Writeup"]:::action
    end

    F1 & F2 & F3 & F4 & F5 --> State
    State --> E1 & E2 & E3 & E4
```
*(Reference: Kevin Duncan Diagram #46 The Bow Tie, p. 97; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`)*

![The Bow Tie](assets/diagram-46-the-bow-tie.png)

---

## 3. Cognitive Load & The Energy Line (Diagram #38)

Under Scott Belsky's Energy Line model, human and synthetic agents can sustain at most **2 Extreme Energy initiatives** simultaneously.

```mermaid
flowchart LR
    classDef extreme fill:#ffcdd2,stroke:#d32f2f,stroke-width:3px;
    classDef high fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
    classDef med fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
    classDef low fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef idle fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    E1["1. Extreme Energy (STRICT MAX: 2)<br/>• Non-linear FEA Simulation<br/>• Mathematical Optimization"]:::extreme
    E2["2. High Energy<br/>• Code Linting & Script Generation"]:::high
    E3["3. Medium Energy<br/>• Log Parsing & Unit Checks"]:::med
    E4["4. Low Energy<br/>• Directory File Listing"]:::low
    E5["5. Idle / Parked<br/>• Speculative Post-Processing"]:::idle

    E1 ==> E2 ==> E3 ==> E4 ==> E5
```
*(Reference: Kevin Duncan Diagram #38 The Energy Line, p. 81; source: `raw/hackathon.md`)*

![The Energy Line](assets/diagram-38-the-energy-line.png)

In [[mvp-harness-architecture]], this enforces a strict limit: the agent may not invoke multi-scale physics simulations in parallel with deep LLM reflection loops.

---

## Related pages

- [[graphic-organizers-in-context-engineering]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[context-selection-and-assembly]] (page 3)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[mvp-harness-architecture]] (page 1)
