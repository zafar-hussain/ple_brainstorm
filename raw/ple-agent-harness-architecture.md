# Physical-Engineering's Last Exam (PLE): Agent Harness Architecture & Brainstorming

## 1. Executive Summary & Competition Constraints

This document outlines the production architecture for **Google's Physical-Engineering's Last Exam (PLE)** competition (85 real-world engineering tasks across Mechanical, Electrical, Civil, and Structural disciplines; submission deadline: **January 5, 2027**).

### Core Runtime & Rubric Constraints
* **Container Runtime:** `debian:bookworm` container with **2 vCPUs, 4 GB RAM**, read-only `/opt/harness` (**<= 2 GiB compressed**), 6-hour task timeout, **no internet access**, and WebSocket JSON-RPC communication between the harness container (`serve.py` + `harness.py`) and the isolated task container.
* **Supported Models (11 sponsored):** `claude-opus-5-5`, `gemini-4-argon`, `gemini-4-carbon`, `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-3.8-flash`, `gemini-3.1-pro-preview`, `gemma-4-26b`, `gpt-oss-120b`, `glm-5.2`, and `llama-4-maverick`.
* **Stage 1 Gate (Top 100 Qualifiers):** Kaggle Writeup (<= 2,000 words, 3 required figures) + GitHub commit SHA containing `submission.yaml`, `serve.py`, `harness.py`, MIT/Apache-2.0 license, and unpacked `artifacts/` from the 29 public dev tasks.
* **Stage 1 Scoring Rubric (100 pts total):**
  * Insight & Failure Analysis: **25 pts**
  * Engineering Reasoning: **25 pts**
  * Efficiency & Scaling: **20 pts**
  * Cross-Model Generalizability (>= 2 models): **15 pts**
  * Clarity & Visuals: **15 pts**
* **Stage 2 Ranking:** Top 3 mean scores (>= 0.138 floor) on the **performance-cost Pareto frontier** across 3 runs of 56 hidden test tasks (168 evaluation runs total).

---

## 2. Development Workflow vs. Submission Harness (Spec-Driven Development)

A fundamental design principle is the strict separation of concerns between the **Development Meta-Harness** used by human engineers to build, test, and refine the agent, and the **Headless Submission Harness** packaged inside `/opt/harness`.

```mermaid
flowchart TD
classDef dev fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
classDef spec fill:#ede7f6,stroke:#512da8,stroke-width:2px;
classDef run fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef verify fill:#fff3e0,stroke:#f57c00,stroke-width:2px;

    subgraph LOCAL_DEV["Local Development Meta-Harness (OpenCode + SDD)"]
        D1["OpenCode Environment & AGENTS.md"]:::dev
        D2["Spec-Driven Development: /spec (plan.md & tasks.md)"]:::spec
        D3["Read-Only Reviewer Subagent & Strict Tool Permissions"]:::dev
        D1 --> D2 --> D3
    end

    subgraph SUBMISSION_RUN["Containerized Submission Runtime (/opt/harness)"]
        R1["Hermes Agent Loop (hermes-opus)"]:::run
        R2["Unified Model API Gateway (11 Sponsored Models)"]:::run
        R3["Track 1: Context Engineering Engine"]:::run
        R4["Track 2: Open-Source Deterministic Solvers (verify.py)"]:::verify
        R1 --> R2 --> R3 --> R4
    end

    D3 -->|Compile & Package| SUBMISSION_RUN
```

### Tooling Comparison Matrix

| Layer | Tooling Choice | Role & Strategic Advantages |
| :--- | :--- | :--- |
| **Development Meta-Harness** | **OpenCode + Spec-Driven Development (SDD)** | - Strict prompt contracts and phase isolation (`plan` -> `execute` -> `review`).<br/>- Workspace permission fences (`opencode.jsonc`) prevent accidental edits.<br/>- Multi-subagent code reviews ensure rigorous math/physics validation before landing. |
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

---

## 4. Track 1: Context Engineering (4-Stage Pipeline)

Each PLE workspace contains an average of **61 heterogeneous files** (PDFs, spreadsheets, emails/RFIs, 2D CAD, 3D IFC/BIM models, and revisions). Raw ingestion wastes context and leads to obsolete design states.

1. **Workspace Manifest & Revision Override Detector:**
   * Run a fast Python manifest scan at turn 0 over the WebSocket bridge.
   * Index all files by format, timestamp, version header, and email chronology.
   * Identify superseded drawings (e.g., `Rev_A.pdf` superseded by `Rev_C.pdf` or RFI #12) and place a strict override warning at the top of the working prompt.
2. **Normalized Constraint Ledger (`spec_sheet.json`):**
   * Extract governing parameters into a structured JSON:
     * Governing Codes & Standards (e.g., ASCE 7-22, ACI 318-19, NEC 2023, ASHRAE 90.1)
     * Design criteria, material yield strengths ($f_y, f'_c$), load combinations ($1.2D + 1.6L$), boundary conditions
     * Required unit systems (SI / Imperial) and strict numerical precision
     * Exact deliverable file names, cell ranges, and formats
3. **Discipline-Specific Skill Routing:**
   * Classify the task into Mechanical (30), Electrical (27), Civil (18), or Structural (10).
   * Inject only relevant code formulas, lookup tables, and tool recipes into the prompt context to prevent prompt bloat.
4. **Progressive Tool Output Offloading:**
   * Write raw finite-element mesh outputs, IFC geometry trees, and raw time-series CSVs to `/tmp/work/`.
   * Return only succinct summaries, extremal values ($M_{\max}, V_{\max}$), and pass/fail constraint vectors to the LLM.

---

## 5. Track 2: Deterministic Verification Matrix (All 85 Tasks)

Bundled inside `/opt/harness` (~550 MiB compressed, well below the 2 GiB limit):

| Discipline (Tasks) | Deliverable Scope | Bundled Open-Source Solvers | Deterministic Verification Rules (`verify.py`) |
| :--- | :--- | :--- | :--- |
| **Mechanical (30)** | Cooling/HVAC, clash-free MEP, equipment equivalency, service life, fire test validation | `ifcopenshell`, `trimesh`, `CoolProp`, `fluids`, `scipy` | - 3D IFC4 AABB & triangle-mesh clash detection ($0\text{ mm}$ tolerance)<br/>- Darcy-Weisbach head loss & pump duty point validation<br/>- Psychrometric sensible/latent heat balance verification |
| **Electrical (27)** | Load/capacity calcs, plan review, energization, cable sizing, specs, drawing records | `pandapower`, `numpy`, `scipy`, NEC lookup tables | - NEC 310 ampacity & ambient/conduit derating checks<br/>- Feeder voltage drop $\Delta V < 3\%$ (branch) and $< 5\%$ (total)<br/>- Symmetrical short-circuit fault current & breaker trip coordination |
| **Civil (18)** | Settlement & bearing, foundation strategy, site layout, grading/drainage, temporary works | `scipy`, `numpy`, `shapely`, `ezdxf` | - Terzaghi/Meyerhof bearing capacity factor ($FS \ge 3.0$)<br/>- 1D consolidation settlement & earthwork cut/fill mass balance<br/>- Manning open-channel/swale hydraulic capacity & setback geometry |
| **Structural (10)** | Gravity, wind & seismic load checks, member & connection checks, drawing revisions | `OpenSeesPy`, `anastruct`, `sectionproperties` | - ASCE 7-22 load combination envelopes<br/>- Demand-to-Capacity ratio $D/C \le 1.0$ on all members<br/>- Elastic interstory drift limit $\Delta \le 0.015h$ and base shear equilibrium |
| **Cross-Domain (85)** | Calculation packages, spreadsheets, memos, drawings, IFC4 models | `pint`, `openpyxl`, `pypdf` | - Strict dimensional unit consistency (Pint dimensionality checks)<br/>- Excel formula verification with `openpyxl(data_only=True)`<br/>- Non-empty deliverable path and schema verification |

### Hard Safety Gate ($G = 1$)
The agent cannot submit until `verify.py` exits with code `0`. If verification fails, the harness injects the exact failing constraint delta (e.g., `Beam W16x31 D/C = 1.14 > 1.0 under 1.2D + 1.6L`) into a targeted repair turn.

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
1. **Writeup (<= 2,000 words):**
   * **Figure 1 (Architecture):** Complete Spec-Solve-Verify-Repair state diagram.
   * **Figure 2 (Pareto Frontier):** Benchmark score vs. token cost across tested models (`gemini-4-argon`, `claude-opus-5-5`, `gpt-oss-120b`).
   * **Figure 3 (Failure Modes):** Error category distribution on the 29 dev tasks (superseded drawing adherence, unit mismatches, geometry clashes, physics convergence).
2. **Artifacts Directory:** Pre-computed deliverables for the 29 public dev tasks packaged in `artifacts/`.
3. **Public Repository:** Tagged GitHub repository with Apache-2.0 or MIT license.
