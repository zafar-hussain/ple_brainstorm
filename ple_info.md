# Physical-Engineering's Last Exam (PLE) & Google Agent Harness

```mermaid
flowchart TD
    subgraph Organization & Partners
        G[Google Cloud AI Research / Google Infrastructure]
        M[Mercor]
        A[Stanford, Harvard, UW, NYU, Columbia, UNC]
    end

    subgraph Benchmark ["Physical-Engineering's Last Exam (PLE)"]
        D1[Structural Engineering]
        D2[Civil Engineering]
        D3[Electrical Engineering]
        D4[Mechanical Engineering]
    end

    subgraph Environment ["Realistic Engineering Workspace"]
        Files[~61 Files / Task: CAD, BIM, Codes, Geotech Reports, Excel]
        Runtime[Container: 2 CPUs, 4GB RAM, 6-Hour Limit, Isolated]
    end

    subgraph Evaluation ["Evaluation & Verification Pipeline"]
        Dev[29 Public Tasks]
        Hidden[56 Hidden Tasks: 3 Runs Per Task]
        V1[Deterministic Quantitative Scripts: Physics, CAD/IFC]
        V2[LLM Rubric Judge: Claude Opus 5.5]
    end

    G --> Benchmark
    M --> Benchmark
    A --> Benchmark
    Benchmark --> D1 & D2 & D3 & D4
    D1 & D2 & D3 & D4 --> Environment
    Environment --> Evaluation
```

---

## 1. What is Physical-Engineering's Last Exam (PLE)?

**Physical-Engineering's Last Exam (PLE)** is an evaluation benchmark developed by **Google Cloud AI Research**, **Google Infrastructure**, **Mercor**, and academic collaborators from Stanford, Harvard, UW, NYU, Columbia, and UNC Chapel Hill.

Unlike standard LLM benchmarks (which focus on single-turn trivia, simple Python functions, or isolated textbook problems), PLE evaluates whether autonomous AI agents can execute **long-horizon, real-world engineering workflows** that licensed Professional Engineers (PEs) perform before physical construction breaks ground (e.g., data centers, hospitals, power facilities, semiconductor fabs).

### Core Engineering Disciplines

1. **Structural Engineering:** Calculating dead/live/wind/seismic loads, sizing steel/concrete framing members, verifying structural connections, and designing roof diaphragms.
2. **Civil Engineering:** Earthwork grading, storm runoff drainage, retention basins, utility routing, and foundation/excavation shoring.
3. **Electrical Engineering:** Power distribution networks, transformer and switchgear sizing, feeder calculations, voltage drop mitigation, and solar interconnection designs.
4. **Mechanical Engineering:** HVAC sizing, thermal heat rejection loops, fluid/pipe flow dynamics, fire protection simulations, and clash-free MEP (mechanical, electrical, plumbing) spatial routing.

---

## 2. The Kaggle Competition: "Google - Agent Harness on Physical-Engineering's Last Exam"

- **Prize Pool:** \$400,000 USD
- **Objective:** Design, build, and optimize open-source **autonomous agent harnesses** paired with Google-sponsored frontier models (Gemini) capable of navigating, reasoning across, and solving end-to-end engineering tasks.
- **Environment & Constraints:**
  - Each task environment provides a project workspace averaging **~61 files** (CAD drawings, IFC BIM models, local building/energy codes, geotechnical soil reports, specification sheets, and calculation spreadsheets).
  - Agents run inside an isolated Linux container (2 vCPUs, 4 GB RAM, 6-hour runtime ceiling per task, no external internet access).
  - Interaction occurs via WebSocket / local tooling scripts (CLI, CAD converters, calculation engines).

---

## 3. Evaluation & Verification Architecture

The benchmark uses a two-tiered evaluation structure:

| Evaluation Tier | Scope & Rules |
| :--- | :--- |
| **Development Set** | **29 Public Tasks** released openly on [ple-bench.com](https://ple-bench.com) with ground-truth verification scripts for iterative development and benchmarking. |
| **Hidden Evaluation Set** | **56 Private Tasks** held in secret to test out-of-distribution generalization across disciplines. |
| **Verification Gate** | **Hybrid Evaluation:**<br>1. *Deterministic Solvers & Parsers:* Automatically evaluate physical law compliance, geometric tolerances, CAD/IFC model accuracy, and spreadsheet formula validity.<br>2. *LLM Rubric Judge:* An expert LLM judge (Claude Opus 5.5) grades design memorandums and technical reports against strict engineering rubrics. |
| **Robustness & Stability** | Final evaluation runs **3 independent seeds per hidden task** to penalize brittle or non-deterministic agent workflows. |

---

## 4. Key Findings from the PLE Leaderboard (`ple-bench.com/leaderboard`)

- **The Frontier Ceiling:** Current top frontier agent setups achieve baseline overall scores of roughly **~48% to 52%** on the hidden test set, demonstrating that physical engineering is significantly harder for AI than pure software engineering (SWE-bench).
- **The "Single Failure = Total Failure" Bottleneck:** In physical engineering, meeting 95% of project specifications is insufficient if a single structural beam exceeds yield stress or a cable runs over-temperature. While frontier models satisfy many soft constraints, only **~41%** pass all hard safety and code compliance constraints.

---

## 5. Ingestion of Related Community Resources

- **Kaggle Discussion (`/discussion/766231`):** Serves as the central forum for harness architecture design (hierarchical subagents vs. single-agent loops), token budget management, CAD/IFC file parsing strategies, and handling container resource limits.
- **Code & Notebooks (`/code`):** Participant baseline templates demonstrating container interaction, tool use, prompt formatting, and local sandbox verification.
- **Writeups (`/writeups`):** Submissions detailing methodology, score-vs-cost trade-offs, ablation studies across planning methods, failure analyses, and reproducible repository links required for competition qualification.
