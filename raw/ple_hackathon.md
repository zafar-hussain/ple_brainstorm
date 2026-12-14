# Google - Agent Harness on Physical-Engineering's Last Exam (PLE) Hackathon Blueprint

```mermaid
flowchart TD
    subgraph HACKATHON["Kaggle Featured Hackathon: Google - Agent Harness on PLE"]
        BENCH["Physical-Engineering's Last Exam (PLE)<br/>85 Expert Tasks: Structural, Civil, Electrical, Mechanical"]
        CONSTRAINTS["Evaluation Constraints<br/>• Zero Network Access<br/>• 6-Hour Timeout per Task<br/>• Serve Protocol v1 (WebSocket)<br/>• 11 Google-Sponsored Frontier Models"]
    end

    subgraph DUAL_ARCH["Core Architecture Breakdown"]
        direction TB
        PART1["Part 1: Context Engineering<br/>(Input & State Control)"]
        PART2["Part 2: Verification Engineering<br/>(Output & Quality Control)"]
    end

    subgraph PART1_DETAIL["Part 1: Context Engineering Strategy"]
        direction TB
        CE1["1. Context Selection: L1 Outlines & Surgical L2 Reads"]
        CE2["2. Context Writing: External Scratchpad & State Artifacts"]
        CE3["3. Context Compression: Observation Trimming of Heavy Logs"]
        CE4["4. Context Isolation: Structured Handoff Contracts"]
    end

    subgraph PART2_DETAIL["Part 2: Verification Engineering Strategy"]
        direction TB
        VE1["Tier 1: Analytical Frame Solvers (anaStruct, SfePy, SymPy)"]
        VE2["Tier 2: 3D Continuum Mechanics (CalculiX ccx, Gmsh)"]
        VE3["Tier 3: Closed-Loop Adversarial Auditor & Auto-Repair"]
    end

    HACKATHON --> DUAL_ARCH
    PART1 --> PART1_DETAIL
    PART2 --> PART2_DETAIL
    PART1_DETAIL --> PART2_DETAIL
```

## 1. Executive Summary & Hackathon Overview

The **Google - Agent Harness on Physical-Engineering's Last Exam (PLE)** is a premier Kaggle Featured Hackathon with a **$400,000 USD prize pool** ($250k for 1st, $100k for 2nd, $50k for 3rd), running through January 5, 2027.

The hackathon challenges participants to engineer an open-source, autonomous agent harness capable of solving complex, real-world physical engineering tasks drawn from four primary engineering domains:
1. **Structural Engineering** (e.g., steel/concrete frame designs under lateral wind/seismic and gravity loads).
2. **Civil Engineering** (e.g., site grading, stormwater runoff, utility layout).
3. **Electrical Engineering** (e.g., switchboard sizing, single-line diagrams, voltage drop, feeder routing).
4. **Mechanical Engineering** (e.g., chilled-water cooling loops, HVAC piping, thermal load dissipation).

State-of-the-art frontier models running on standard tool-calling harnesses achieve only **~50.7%** on this benchmark (Gemini 4 Neon on `agy`), highlighting massive headroom for improvement through disciplined agent architecture.

---

## 2. Competition Environment & Ground Rules

```mermaid
sequenceDiagram
    autonumber
    participant Eval as Evaluator Server
    participant Harness as Agent Serve Container
    participant Task as Task Container (Sandbox)
    participant Model as Model Gateway Proxy

    Eval->>Harness: WebSocket Connect (ws://server:port/ws)
    Eval->>Harness: Task Prompt & Session Metadata
    loop 6-Hour Autonomous Trajectory
        Harness->>Model: Generation Request (via HTTP/HTTPS Proxy)
        Model-->>Harness: Reasoning + Tool Invocations
        Harness->>Eval: Serve Protocol v1 Message (exec, read, write)
        Eval->>Task: Dispatch Command / Read / Write
        Task-->>Eval: Raw Output / File Payload / Exit Code
        Eval-->>Harness: Tool Observation Result
    end
    Harness->>Eval: Finish Command (Signals completion)
    Eval->>Task: Run Deterministic & LLM-as-a-Judge Graders
    Eval-->>Harness: Session Terminated
```

### 2.1 The Two Datasets

- **Dev Set (29 tasks)**: Fully open, with grading scripts and reference rubrics included in the benchmark repository. Runs locally using `eval/run.py` to generate the required `artifacts/` folder committed to the submission repository.
- **Test Set (56 tasks)**: Completely held-out and hidden. Used for final ranking and evaluation on the leaderboard.

### 2.2 Critical Sandbox Constraints

- **Strict Network Isolation**: The task execution container has zero internet connectivity. No remote APIs, remote code sandboxes, or search engines are accessible during grading.
- **6-Hour Execution Budget**: The harness has up to 6 hours (`limits.agent_timeout_sec = 21600`) per task. Exceeding this limit results in a score of 0 for unfinished deliverables.
- **Serve Protocol v1**: The harness operates as a WebSocket server handling JSON-RPC-style protocol frames: `exec` (bash execution), `read` (file fetch), `write` (file commit), and `finish` (deliverable completion signal).
- **Google-Sponsored Models**: Competitors must declare one of 11 Google-sponsored models in `submission.yaml` (e.g., `gemini-4-neon`, `gemini-4-argon`, `gemini-3.8-flash`, `claude-opus-5-5`, `gpt-oss-120b`). API credentials and proxies are injected automatically by the evaluation infrastructure.

### 2.3 Scoring Rubric

Tasks are scored between `0` and `1.0`. For tasks with measurable design objectives and constraints:

$$s = 0.4 \cdot p + 0.6 \cdot G \cdot O'$$

- $p$: Fraction of soft constraints satisfied.
- $G$: Binary gate ($1$ if all hard safety/feasibility constraints are met, $0$ otherwise). Any violation of a hard constraint caps the item score at $0.4$.
- $O'$: Normalized objective score measuring optimality relative to an unoptimized baseline ($O_{\text{naive}}$) and the certified theoretical optimum.

---

## 3. High-Level Architectural Breakdown

To build a high-scoring harness, the development effort is divided into two specialized engineering pillars:

```mermaid
graph LR
    subgraph INPUT_MGMT["Part 1: Context Engineering"]
        direction TB
        CE_IN["Workspace Ingestion"]
        CE_STATE["State Partitioning"]
        CE_TRIM["Observation Pruning"]
    end

    subgraph OUTPUT_MGMT["Part 2: Verification Engineering"]
        direction TB
        VE_SIM["Local FEA / Solvers"]
        VE_AUDIT["Adversarial Auditor"]
        VE_REPAIR["Closed-Loop Patching"]
    end

    INPUT_MGMT ==>|Clean, Unbloated State| OUTPUT_MGMT
    OUTPUT_MGMT ==>|Feedback & Corrections| INPUT_MGMT
```

---

## 4. Part 1: Context Engineering Blueprint

Physical engineering problems present massive context traps: 1,000-line specification documents, 3D CAD geometries, long simulation solver traces, and iterative design code. Without disciplined context management, frontier models suffer from distraction, dropped constraints, and context window exhaustion.

Grounding our strategy in **Boni García's Context Engineering Framework** (*The Context Engineering Blueprint*, Manning 2027), Part 1 implements four operational mechanisms:

```mermaid
flowchart TD
    subgraph PILLARS["4 Context Engineering Pillars (Boni García)"]
        direction TB
        P1["1. Context Selection (Assembly)<br/>• Deliver high-utility tokens only<br/>• Progressive L1 Outlines -> L2 Surgical Reads"]
        P2["2. Context Writing (Offloading)<br/>• Externalize state to scratchpad.md<br/>• Preserve assumptions, constants, unit checks"]
        P3["3. Context Compression & Trimming<br/>• Head/tail observation truncation<br/>• Filter noisy progress bars & mesh logs"]
        P4["4. Context Isolation (Partitioning)<br/>• Clean handoff contracts between phases<br/>• Isolate Planning from Execution and Verification"]
    end
```

### 4.1 Context Selection (Progressive L1/L2 Exploration)
- Rather than dumping the entire repository or directory contents into the prompt, the harness automatically generates an **L1 structural manifest** (file hierarchy, symbol index, entry scripts, file sizes).
- The model uses targeted `read` calls with line ranges to inspect only the required L2 code sections.

### 4.2 Context Writing (Persisted Scratchpad & State Artifacts)
- Physical engineering requires persistent tracking of design parameters, load cases, material properties (yield strength, elastic modulus), and safety factors.
- The harness maintains an active, recoverable `scratchpad.md` in the working environment. The system message dynamically injects the latest scratchpad state, decoupling reasoning from conversation length.

### 4.3 Context Compression & Observation Trimming
- Heavy command outputs (e.g., Python tracebacks, compiler builds, FEA solver iterations) quickly pollute conversation history.
- The harness applies deterministic observation filtering:
  - Captures exit codes reliably.
  - Retains head (first 30 lines) and tail (last 50 lines) of command outputs.
  - Strips carriage returns, progress bars, and repetitive convergence logs.

### 4.4 Context Isolation & Phase Partitioning
- The trajectory is split into three decoupled phases: **Architect/Planner**, **Engineer/Executor**, and **Verifier**.
- Rather than passing hundreds of messy debugging turns across phases, phase transitions use strict **handoff contracts** (e.g., passing only the specification, the current file diffs, and the verification status).

---

## 5. Part 2: Deterministic Verification Engineering

The primary failure mode in autonomous engineering benchmarks is **premature completion**: models declare success without validating that calculations, stress limits, and design codes are satisfied.

Part 2 introduces a multi-tiered **Verification Toolchain** combining open-source engineering solvers with an adversarial verification loop:

```mermaid
flowchart TD
    subgraph VERIFICATION_STACK["Deterministic Verification Stack"]
        direction TB
        subgraph T1["Tier 1: Analytical Frame Solvers (<1s)"]
            T1_LIB["anaStruct / SfePy / SymPy Mechanics"]
            T1_USE["• 2D/3D beam, column, truss frames<br/>• Moment, shear, deflection diagrams<br/>• Closed-form equilibrium verification"]
        end

        subgraph T2["Tier 2: 3D Continuum Mechanics (1s - 30s)"]
            T2_LIB["CalculiX (ccx) + Gmsh API"]
            T2_USE["• 3D solid continuum FEA<br/>• von Mises stress concentration & yield checks<br/>• Thermal-structural expansion & thermal stress"]
        end

        subgraph T3["Tier 3: Multiphysics / Non-Linear (Deep)"]
            T3_LIB["FEniCSx / Elmer / Code_Aster"]
            T3_USE["• Non-linear elastoplasticity & buckling<br/>• Coupled heat transfer & fluid boundary loads"]
        end
    end

    subgraph VERIFY_LOOP["Autonomous Verification Protocol"]
        V_GEN["Auto-Generate Verification Harness<br/>(Extract constraints from task prompt)"]
        V_SOLVE["Run Headless Solver inside Container"]
        V_CHECK{"Constraints Satisfied?<br/>(Safety Factor >= Required)"}
        V_REPAIR["Targeted Parametric Repair<br/>(Upsize member cross-sections, adjust routing)"]
        V_DONE["Emit 'finish' Protocol Frame"]

        V_GEN --> V_SOLVE --> V_CHECK
        V_CHECK -- No --> V_REPAIR --> V_SOLVE
        V_CHECK -- Yes --> V_DONE
    end

    T1 --> V_SOLVE
    T2 --> V_SOLVE
```

### 5.1 Open-Source Solver Ecosystem
- **CalculiX (`ccx`)**: Standalone, lightweight C binary matching Abaqus input syntax. Executes headless in seconds. Ideal for 3D solid mechanics, contact problems, and static stress fields.
- **anaStruct & SfePy**: Python-native linear frame solvers. Fast, pip-installable, and scriptable directly within Python test runs.
- **Gmsh**: Lightweight mesh generator with a Python API (`gmsh`) for generating FEA meshes from parametric geometry.

### 5.2 Verification Workflow
1. **Constraint Ingestion**: The verifier parses hard constraints from the problem prompt (maximum allowable deflection $\delta_{\text{max}}$, minimum safety factor $n_{\text{safe}}$, maximum allowable stress $\sigma_{\text{allow}}$).
2. **Simulation Deck Generation**: The verifier synthesizes a self-contained solver script or `.inp` deck.
3. **Headless Execution**: The script executes inside the isolated sandbox via the WebSocket `exec` tool.
4. **Automated Assertion**: Output results are parsed against tolerances:
   $$\sigma_{\text{max}} \le \frac{\sigma_{\text{yield}}}{n_{\text{safe}}}$$
5. **Auto-Repair Loop**: If constraints fail, diagnostic error logs are fed back into the executor to resize members or adjust geometry before declaring the task complete.

---

## 6. Key Decisions & Clarifying Questions Matrix

The following decision points have been addressed or remain active in shaping the harness implementation:

| Domain | Question / Decision Area | Proposed Options | Current Status / Working Direction |
|---|---|---|---|
| **Foundation Model** | Primary model selection in `submission.yaml` | 1. `gemini-4-neon` (Highest leaderboard score: 0.507)<br/>2. `claude-opus-5-5` (Strongest reasoning / code: 0.483)<br/>3. `gemini-3.8-flash` (Fastest, cost/token efficient) | **Active Question**: Recommend `gemini-4-neon` or `claude-opus-5-5` for maximum benchmark score. |
| **Context Strategy** | Part 1 workspace inspection and memory model | 1. Progressive L1 Outline -> L2 Source reads<br/>2. Persistent scratchpad artifact (`scratchpad.md`)<br/>3. Full hybrid (L1/L2 + Scratchpad + Observation Trimming) | **Resolved**: Full hybrid strategy incorporating Boni García's 4 context pillars. |
| **Verification Scope** | Breadth of open-source simulation tools in harness | 1. Lightweight Python-first (`anaStruct` + `SfePy` + `SymPy`)<br/>2. Full Hybrid (`anaStruct` + `CalculiX ccx` + `Gmsh`) | **Active Question**: Hybrid suite recommended for covering both 1D/2D structural frames and 3D solid stress analysis. |
| **Harness Architecture** | Execution engine structure | 1. Custom WebSocket Server + ReAct Tool Loop<br/>2. Plan-Execute-Verify Phase Machine<br/>3. Antigravity (`agy`) / MCP-backed harness | **Resolved**: Plan-Execute-Verify Phase Machine adhering to PLE Serve Protocol v1. |

---

## 7. Submission Kit & Packaging Specifications

The submission must adhere to the official PLE kit requirements:

```
ple-harness-submission/
├── submission.yaml          # Evaluator manifest declaring model_api, install, serve
├── serve.py                 # WebSocket server handling Serve Protocol v1
├── harness/
│   ├── context/             # Ingestion, L1 outline generator, scratchpad manager
│   ├── verifier/            # Simulation deck synthesizers, CalculiX/anaStruct wrappers
│   └── agent/               # Phase state machine (Plan -> Execute -> Verify)
├── bin/
│   └── ccx                  # Statically compiled CalculiX solver binary
├── requirements.txt         # anastruct, sfepy, sympy, pydantic, websockets
└── artifacts/               # Required dev-set run evaluation artifacts
```

### `submission.yaml` Specification

```yaml
name: ple-agent-hybrid
model_api: google-cloud/gemini-4-neon
install: >-
  uv venv --python 3.12 /opt/harness/venv
  && uv pip install --python /opt/harness/venv/bin/python -r {src}/requirements.txt
serve: /opt/harness/venv/bin/python {src}/serve.py
env:
  LOG_LEVEL: "info"
  VERIFICATION_ENABLED: "true"
```

---

## 8. Next Steps & Implementation Roadmap

1. **Spec Sign-off**: Confirm selection of foundation model (`gemini-4-neon` vs. `claude-opus-5-5`) and verification solver bundle.
2. **Implementation Plan (`plan.md`)**: Generate comprehensive, test-driven implementation plan in workspace root.
3. **Harness Core (`serve.py` + `taskbridge.py`)**: Implement Serve Protocol v1 WebSocket client.
4. **Context Engine Module**: Build L1 workspace outliner, observation trimmer, and scratchpad manager.
5. **Verification Engine Module**: Implement automated Python FEA/frame verification harnesses.
6. **Local Evaluation**: Run `python -m kit check` and test against the 29 dev set tasks.
