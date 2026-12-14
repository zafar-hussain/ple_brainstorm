# Source: PLE Agent Harness Architecture & Brainstorming (page 1)

```mermaid
flowchart TD
classDef dev fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
classDef spec fill:#ede7f6,stroke:#512da8,stroke-width:2px;
classDef run fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef verify fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
classDef fail fill:#ffebee,stroke:#c62828,stroke-width:2px;
classDef pass fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;

    subgraph SDD_LAYER["Development Layer: OpenCode Meta-Harness (Spec-Driven Development)"]
        D1["Human Engineer + OpenCode CLI"]:::dev
        D2["Spec Planning: /spec mode (plan.md & tasks.md)"]:::spec
        D3["Strict Directory Fencing & Tool Sandboxing (opencode.jsonc)"]:::dev
        D4["Read-Only Reviewer Subagent (Math & Code Review)"]:::dev
        D1 --> D2 --> D3 --> D4
    end

    subgraph RUNTIME_LAYER["Submission Runtime: Headless Hermes Container (/opt/harness)"]
        R1["Turn 0: Track 1 Context Engineering Pre-Pass"]:::run
        R2["Hermes Agent Loop (Multi-Model Gateway: 11 Sponsored Models)"]:::run
        R3["Track 2: Open-Source Deterministic Solvers (verify.py)"]:::verify
        R1 --> R2 --> R3
    end

    D4 -->|Compile, Test & Package Image| RUNTIME_LAYER

    R3 -->|FAIL: Delta Injected into Repair Turn| R2
    R3 -->|PASS: Exit Code 0 / Gate G = 1| SUBMIT["Final Verified Submission Artifacts"]:::pass
```
*(Reference: Katherine S. McKnight Graphic Organizers #41 Sequential Flow; Kevin Duncan #46 Bow Tie Synthesis / Process Split; source: `raw/ple-agent-harness-architecture.md`, p. 1)*

**Summary**: Comprehensive architectural specification of the dual-track agent harness design for Google's Physical-Engineering's Last Exam (PLE), detailing the Spec-Driven Development (SDD) meta-harness workflow in OpenCode, the headless Hermes runtime container in `/opt/harness`, the 4-stage Track 1 Context Engineering engine, the 85-task Track 2 open-source deterministic solver matrix, and Stage 1 / Stage 2 Pareto frontier optimization.

**Sources**: `raw/ple-agent-harness-architecture.md`, `raw/hackathon.md`, `raw/ple-bench_com.md`

**Last updated**: 2026-12-12

---

## 1. Executive Summary & Competition Constraints

The PLE Agent Harness Architecture document establishes a competitive engineering strategy for the **Google Physical-Engineering's Last Exam (PLE)** benchmark (85 tasks across Mechanical, Electrical, Civil, and Structural engineering; submission deadline: **January 5, 2027**).

### Runtime & Infrastructure Boundaries
- **Container Environment**: `debian:bookworm` container with **2 vCPUs, 4 GB RAM**, read-only `/opt/harness` ($\le$ **2 GiB compressed**), 6-hour task timeout, and **zero outbound internet access** (source: `raw/ple-agent-harness-architecture.md`, p. 1).
- **Communication Protocol**: WebSocket JSON-RPC bridge (`serve.py` + `harness.py`) connecting the harness container to the isolated task container.
- **Model Support**: Universal execution across all 11 sponsored models (`claude-opus-5-5`, `gemini-4-argon`, `gemini-4-carbon`, `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-3.8-flash`, `gemini-3.1-pro-preview`, `gemma-4-26b`, `gpt-oss-120b`, `glm-5.2`, `llama-4-maverick`).
- **Stage 1 Qualification Gate**: Kaggle Writeup ($\le$ 2,000 words, 3 required figures), public GitHub repo (MIT/Apache-2.0), `submission.yaml`, and pre-computed `artifacts/` on the 29 public dev tasks.
- **Stage 2 Hidden Evaluation**: Top 3 mean scores ($\ge 0.138$ qualifying floor) along the **performance-cost Pareto frontier** across 168 evaluation runs (3 runs $\times$ 56 hidden tasks).

---

## 2. Development Workflow vs. Submission Runtime (Spec-Driven Development)

A fundamental design principle is the strict separation of concerns between the **Development Meta-Harness** used by human engineers to build, test, and refine the agent, and the **Headless Submission Harness** packaged inside `/opt/harness`.

```mermaid
flowchart LR
classDef opencode fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
classDef hermes fill:#ede7f6,stroke:#512da8,stroke-width:2px;
classDef agy fill:#f5f5f5,stroke:#757575,stroke-width:2px;

    subgraph COMPARISON["Agent Harness Tooling Matrix"]
        OC["OpenCode + SDD<br/>Role: Development Meta-Harness<br/>Target: Local Dev & Spec Design"]:::opencode
        HE["Hermes (hermes-opus)<br/>Role: Submission Runtime<br/>Target: /opt/harness (11 Models)"]:::hermes
        AG["Antigravity (agy-gemini)<br/>Role: Benchmark Ceiling<br/>Target: Gemini 4 Baseline"]:::agy
    end
```
*(Reference: Katherine S. McKnight Graphic Organizers #5 Compare-Contrast Matrix; source: `raw/ple-agent-harness-architecture.md`, p. 2)*

### Tooling Comparison & Tradeoff Matrix

| Layer | Tooling Choice | Role & Strategic Advantages |
| :--- | :--- | :--- |
| **Development Meta-Harness** | **OpenCode + Spec-Driven Development (SDD)** | - Strict prompt contracts and phase isolation (`plan` $\rightarrow$ `execute` $\rightarrow$ `review`).<br/>- Workspace permission fences (`opencode.jsonc`) prevent accidental edits.<br/>- Multi-subagent code reviews ensure rigorous math/physics validation before landing. |
| **Submission Runtime Harness** | **Hermes (`hermes-opus`)** | - MIT-licensed, ultra-lean Python agent loop tailored for `/opt/harness`.<br/>- Single `submission.yaml` configuration to switch across all 11 sponsored models.<br/>- Direct programmatic control over tool-output truncations and token budgets.<br/>- Built-in multi-model evaluation harness for the Stage 1 Pareto frontier. |
| **Benchmark Ceiling Baseline** | **Antigravity (`agy-gemini`)** | - Proprietary Google agent benchmark used for zero-shot baseline comparison on dev tasks.<br/>- Not portable across non-Gemini models (violating the 15 pt cross-model generalizability rubric). |

---

## 3. Closed-Loop Execution Architecture: Spec -> Solve -> Verify -> Repair

Inside the harness container, Track 1 (Context Engineering) and Track 2 (Deterministic Verification) operate in a gated closed-loop pipeline:

```mermaid
flowchart TD
classDef start fill:#f5f5f5,stroke:#616161,stroke-width:2px;
classDef track1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef solver fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef track2 fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef fail fill:#ffebee,stroke:#c62828,stroke-width:2px;
classDef pass fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;

    IN["Task Workspace (~61 heterogeneous files)"]:::start --> T1
    
    subgraph STAGE1["Track 1: Context Engineering (Turn 0 Pre-Pass)"]
        T1["1. File Manifest & Revision Chronology Scan"]:::track1
        T2["2. Constraint Ledger Extraction (spec_sheet.json)"]:::track1
        T3["3. Discipline Skill Router (Mech / Elec / Civ / Struc)"]:::track1
        T1 --> T2 --> T3
    end

    subgraph STAGE2["Agent Solver Loop (Hermes)"]
        S1["Prompt Injection with Structured Constraints"]:::solver
        S2["Generate Deliverables (Calc sheets, IFC, DXF, XLSX)"]:::solver
        S3["Offload High-Volume Tool Logs to /tmp/work/"]:::solver
        S1 --> S2 --> S3
    end

    subgraph STAGE3["Track 2: Deterministic Verification (verify.py)"]
        V1["Execute Domain Solvers (OpenSeesPy, pandapower, etc.)"]:::track2
        V2["Pint Unit Checks & Governing Code Limit Assertions"]:::track2
        V3["Hard Safety Gate Evaluation (G = 1)"]:::track2
        V1 --> V2 --> V3
    end

    T3 --> S1
    S3 --> V1

    V3 -->|Assertion Fail / Delta > 0| REPAIR["Targeted Repair Turn (Inject violated limit only)"]:::fail
    REPAIR --> S1

    V3 -->|All Pass / Exit Code 0| SUCCESS["Final Submission Artifacts Sealed (Exit 0)"]:::pass
```
*(Reference: Katherine S. McKnight Graphic Organizers #41 Sequential Flow; Kevin Duncan #46 Bow Tie Synthesis; source: `raw/ple-agent-harness-architecture.md`, p. 3)*

---

## 4. Track 1: Context Engineering (4-Stage Pipeline)

Each PLE workspace contains an average of **61 heterogeneous project files** (PDFs, DXF/DWG, IFC4 BIM, CSV/XLSX, emails/RFIs). Passing raw files directly into chat context causes token spikes and missed revisions.

1. **Workspace Manifest & Revision Override Detector**:
   - Turn 0 Python scan over WebSocket bridge indexing files by extension, size, timestamp, revision number, and email chronology.
   - Detects superseded drawings (e.g., `Rev_A.pdf` superseded by `Rev_C.pdf` or RFI #12) and places an explicit override assertion at the top of the working prompt.
2. **Normalized Constraint Ledger (`spec_sheet.json`)**:
   - Extracted JSON combining PDF text/tables and high-DPI crops for drawing callouts.
   - Encapsulates governing codes (ASCE 7, ACI 318, NEC, ASHRAE), material yield strengths ($f_y, f'_c$), load combinations ($1.2D + 1.6L$), boundary conditions, unit systems, and exact deliverable paths.
3. **Discipline-Specific Skill Routing**:
   - Classifies task into Mechanical (30), Electrical (27), Civil (18), or Structural (10).
   - Injects only relevant engineering formulas, lookup tables, and tool recipes into the prompt context.
4. **Progressive Tool Output Offloading**:
   - High-volume tool outputs (IFC hierarchies, FEA meshes, time-series CSVs) are written to `/tmp/work/`.
   - Returns only compact summaries, extremal values ($M_{\max}, V_{\max}$), and pass/fail constraint vectors to the LLM.

---

## 5. Track 2: Deterministic Verification Matrix (All 85 Tasks)

Lightweight open-source Python solvers (~550 MiB compressed) packaged into `/opt/harness` provide instant closed-loop physics verification:

| Discipline (Tasks) | Deliverables | Bundled Open-Source Solvers | Deterministic Checks (`verify.py`) |
|---|---|---|---|
| **Mechanical (30)** | Cooling/HVAC, clash-free MEP, equipment equivalency, service life, fire tests | `ifcopenshell`, `trimesh`, `CoolProp`, `fluids`, `scipy` | - 3D IFC4 AABB & triangle-mesh clash detection ($0\text{ mm}$ tolerance)<br/>- Darcy-Weisbach head loss & pump duty point validation<br/>- Psychrometric sensible/latent heat balance verification |
| **Electrical (27)** | Load calcs, cable sizing, single-line diagrams, energization checks | `pandapower`, `numpy`, `scipy`, NEC lookup tables | - NEC 310 ampacity & ambient/conduit derating checks<br/>- Feeder voltage drop $\Delta V < 3\%$ (branch) and $< 5\%$ (total)<br/>- Symmetrical short-circuit fault current & breaker trip coordination |
| **Civil (18)** | Settlement & bearing, foundation strategy, site layout, grading/drainage, temporary works | `scipy`, `numpy`, `shapely`, `ezdxf` | - Terzaghi/Meyerhof bearing capacity factor ($FS \ge 3.0$)<br/>- 1D consolidation settlement & earthwork cut/fill mass balance<br/>- Manning open-channel/swale hydraulic capacity & setback geometry |
| **Structural (10)** | Gravity/wind/seismic load checks, member & connection checks, drawing revisions | `OpenSeesPy`, `anastruct`, `sectionproperties` | - ASCE 7-22 load combination envelopes<br/>- Demand-to-Capacity ratio $D/C \le 1.0$ on all members<br/>- Elastic interstory drift limit $\Delta \le 0.015h$ and base shear equilibrium |
| **Cross-Domain (85)** | Calculation packages, spreadsheets, memos, drawings, IFC4 models | `pint`, `openpyxl`, `pypdf` | - Strict dimensional unit consistency (Pint dimensionality checks)<br/>- Excel formula verification with `openpyxl(data_only=True)`<br/>- Non-empty deliverable path and schema verification |

### Hard Safety Gate Enforcement ($G = 1$)
- The harness blocks task conclusion until `verify.py` exits with code `0`.
- On assertion failure, only the failing constraint (e.g., `Beam B4 flexural D/C = 1.14 > 1.0`) is fed into the repair turn.

---

## 6. Repository Layout & Container Packaging

```text
ple-agent-harness/
├── AGENTS.md                  # OpenCode meta-harness rules & subagent definitions
├── opencode.jsonc             # Tool permissions and directory sandboxing
├── submission.yaml            # PLE entrypoint definition (model_api switch)
├── Dockerfile                 # Debian:bookworm base with /opt/harness (< 2 GiB)
├── /opt/harness/
│   ├── serve.py               # WebSocket JSON-RPC server (PLE protocol v1)
│   ├── harness.py             # Hermes agent loop orchestration
│   ├── config.py              # Model API keys, timeouts, token budgets
│   ├── track1/
│   │   ├── manifest.py        # Workspace scanner & revision override detector
│   │   ├── extract_spec.py    # Structured constraint ledger generator
│   │   └── router.py          # Discipline skill & checklist selector
│   ├── track2/
│   │   ├── verify.py          # Master verification entrypoint (Gate G = 1)
│   │   ├── mech_solver.py     # IFC clash, fluids, CoolProp checks
│   │   ├── elec_solver.py     # Pandapower, NEC voltage drop, derating
│   │   ├── civil_solver.py    # Terzaghi, Manning, Shapely setback checks
│   │   ├── struct_solver.py   # OpenSeesPy, anastruct D/C limit checks
│   │   └── unit_checker.py    # Pint dimensional verification
│   └── skills/                # Domain-specific engineering guidance & prompts
│       ├── mechanical.md
│       ├── electrical.md
│       ├── civil.md
│       └── structural.md
└── tests/                     # 29 public dev task validation test suite
```

---

## 7. Stage 1 Submission Deliverables & Telemetry

To secure qualification in the Top 100 Stage 1 gate:
1. **Writeup ($\le$ 2,000 words):**
   - **Figure 1 (Architecture):** Complete Spec-Solve-Verify-Repair state diagram.
   - **Figure 2 (Pareto Frontier):** Benchmark score vs. token cost across tested models (`gemini-4-argon`, `claude-opus-5-5`, `gpt-oss-120b`).
   - **Figure 3 (Failure Modes):** Error category distribution on the 29 dev tasks (superseded drawing adherence, unit mismatches, geometry clashes, physics convergence).
2. **Artifacts Directory:** Pre-computed deliverables for the 29 public dev tasks packaged in `artifacts/`.
3. **Public Repository:** Tagged GitHub repository with Apache-2.0 or MIT license.

---

## Related pages

- [[google-agent-harness-hackathon]] (page 1)
- [[kaggle-competition-overview]] (page 1)
- [[baseline-agent-architectures]] (page 1)
- [[mvp-harness-architecture]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[open-source-simulation-tools]] (page 1)
- [[context-selection-and-assembly]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[simulation-verification-strategy]] (page 1)
