# PLE Benchmark Platform (page 1)

```mermaid
flowchart TD
classDef platform fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef discipline fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef task fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef submission fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    subgraph PLE_PLATFORM["PLE Benchmark Platform"]
        direction TB
        ARCH["Platform Architecture"]:::platform
        DISCIPLINES["4 Engineering Disciplines"]:::discipline
        TASKS["85 Engineering Tasks (29 Dev + 56 Hidden)"]:::task
        SUBMISSIONS["Agent Submissions & Evaluation"]:::submission
    end

    subgraph TASK_STRUCTURE["Task Structure"]
        direction TB
        DEV_SET["29 Public Development Tasks"]:::task
        HIDDEN_TASKS["56 Private Hidden Tasks"]:::task
        SPLIT["Dev / Hidden Split"]:::discipline
    end

    subgraph SUBMISSION_PROCESS["Submission Process"]
        direction TB
        STAGE1["Stage 1: Kaggle Qualification"]:::submission
        STAGE2["Stage 2: Hidden Evaluation"]:::submission
        PARETO["Pareto Frontier Selection"]:::submission
        WINNERS["Top 3 Winners ($250k / $100k / $50k)"]:::submission
    end

    ARCH --> DISCIPLINES
    DISCIPLINES --> TASKS
    TASKS --> SPLIT
    SPLIT --> DEV_SET
    SPLIT --> HIDDEN_TASKS
    DEV_SET --> STAGE1
    HIDDEN_TASKS --> STAGE2
    STAGE1 --> STAGE2
    STAGE2 --> PARETO
    PARETO --> WINNERS
```
*(Reference: Graphic Organizers #1 Power Thinking; source: `raw/ple-bench_com.md`, p. 1)*

**Summary**: Overview of the PLE benchmark platform architecture, task structure, and two-stage submission process for the Google Kaggle Hackathon.

**Sources**: `raw/ple-main/README.md`, `raw/ple-main/kit/README.md`, `raw/hackathon.md`, `raw/Google - Agent Harness on Physical-Engineering's Last Exam _ Kaggle.pdf`

**Last updated**: 2026-12-09

---

## Platform Architecture

The PLE benchmark platform consists of four main components that work together to evaluate autonomous agent harnesses on physical engineering tasks:

### 1. Platform Architecture
The overall system design that orchestrates task execution, evaluation, and scoring:

- **Task Container**: Docker-based isolated environment (2 vCPU, 4GB RAM, 6-hour ceiling)
- **Serve Protocol v1**: WebSocket-based communication (`ws://server:port/ws`) supporting `exec`, `read`, `write`, `finish`, and `heartbeat` messages
- **Google-Sponsored Models**: 11 AI models available via proxy environment variables (`GOOGLE_GEMINI_BASE_URL`, etc.)
- **Hard Safety Gate (`G`)**: Binary gate that evaluates all physical, feasibility, and code compliance checks; `G = 0` caps score at 0.40

### 2. Four Engineering Disciplines
The 85 engineering tasks are distributed across 4 disciplines, each with distinct file types and verification requirements:

| Discipline | Tasks | Focus | File Types |
|---|---|---|---|
| **Mechanical (30)** | 30 | Machine design, thermal systems, moving parts | CAD, FEA models, thermal specs |
| **Electrical (27)** | 27 | Circuits, power distribution, control systems | schematics, power tables, signal flows |
| **Civil (18)** | 18 | Buildings, bridges, infrastructure | grading plans, drainage maps, codes |
| **Structural (10)** | 10 | Frames, connections, load paths | beam calcs, connection details, load diagrams |

### 3. Task Structure
- **85 total tasks**: 29 public development tasks + 56 hidden test tasks
- **29 Public Dev Tasks**: Openly released with ground-truth verification scripts; used for Stage 1 qualification
- **56 Hidden Test Tasks**: Unreleased; used for Stage 2 live evaluation (168 container runs across 3 seeds)
- **Dev / Hidden Split**: After qualifying through Stage 1, teams gain access to hidden tasks

### 4. Submission Process
The two-stage submission process that all teams must follow:

**Stage 1: Kaggle Qualification**
- 2,000-word writeup with 3 mandatory figures (architecture diagram, score-vs-cost Pareto plot, dev-set failure breakdown)
- GitHub repository (Apache-2.0 or MIT) with `serve.py`, `submission.yaml`, and `artifacts/` directory
- `artifacts/` must be pre-computed outputs from all 29 dev tasks; ≤512 MiB, ≤10,000 files, no Git LFS, no symlinks
- `uv run python -m kit check` and `uv run python -m kit artifacts` must pass
- Top 100 finalists advance (judging complete: January 19, 2027)

**Stage 2: Hidden Evaluation**
- 56 hidden tasks × 3 independent runs = 168 container runs total
- Isolated Docker containers: 2 vCPU, 4GB RAM, 6-hour timeout, no internet
- Performance-Cost Pareto Frontier ranking
- Minimum qualifying mean score: ≥ 0.138
- Top 3 by mean score win: $250,000 (1st), $100,000 (2nd), $50,000 (3rd)
- Winners announced: January 26, 2027

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[kaggle-competition-overview|kaggle-competition-overview.md]] (page 1)