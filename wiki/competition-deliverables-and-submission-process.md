# Competition Deliverables & Submission Process

```mermaid
flowchart LR
classDef stage1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef gate fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef stage2 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    subgraph STAGE1["Stage 1: Kaggle Qualification"]
        W["Kaggle Writeup (max 2,000 words)<br/>3 Required Figures"]
        R["GitHub Repository (Apache-2.0 / MIT)<br/>Pinned Commit SHA"]:::stage1
        A["Dev Set artifacts/<br/>Generated via eval/run.py"]:::stage1
    end
    subgraph GATE["Qualification Gate"]
        T["Top Finalists (Up to 100)"]:::gate
    end
    subgraph STAGE2["Stage 2: Live Hidden Evaluation"]
        H["56 Hidden Tasks (3 runs each = 168 runs)<br/>Zero Internet, 6h Limit, Pareto Ranking"]:::stage2
    end
    STAGE1 --> GATE --> STAGE2
```
*(Reference: Kevin Duncan #38 The Energy Line / Process Flow; Graphic Organizers #41 Sequential Flow; source: `raw/www_kaggle_com_competitions_physical-engineerings-last-exam_overview.md`)*


**Summary**: Details the mandatory submission requirements for the Google PLE Hackathon, distinguishing between the Kaggle writeup and executable agent container evaluation.

**Sources**: Discussion, `raw/Google - Agent Harness on Physical-Engineering's Last Exam _ Kaggle.pdf`, `raw/ple-main/README.md`, `raw/ple-main/docs/artifacts.md`

**Last updated**: 2026-12-09

---

## Two-Stage Submission & Evaluation Funnel

```mermaid
flowchart TD
    classDef stage1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef gate fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
    classDef stage2 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef leaderboard fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;

    subgraph Stage1 ["Stage 1: Public Submission & Qualification"]
        W["1. Kaggle Writeup (Max 2,000 words: architecture, ablations, failure analysis, score-vs-cost)"]:::stage1
        R["2. Open-Source Code Repository (serve.py, harness.py, submission.yaml)"]:::stage1
        A["3. Artifacts Directory (Pre-computed outputs on 29 public dev tasks)"]:::stage1
    end

    subgraph QualificationGate ["Qualification Gate Verification"]
        Q["Offline Artifact Regrading (eval/run.py --artifacts) & Static Checks"]:::gate
    end

    subgraph Stage2 ["Stage 2: Hidden Test Evaluation"]
        H["56 Hidden Engineering Tasks"]:::stage2
        C["Isolated Docker Sandbox: 2 vCPU, 4GB RAM, 6-Hour Ceiling, No Internet"]:::stage2
        S["3 Independent Runs per Task (Stability & Determinism)"]:::stage2
        G["Dual Grading: Deterministic Verifiers + Claude Opus 5.5 Judge"]:::stage2
    end

    W & R & A --> QualificationGate
    QualificationGate --> Stage2
    H & C & S --> G --> FinalLeaderboard["$400,000 Prize Leaderboard"]:::leaderboard
```
*(Reference: Kevin Duncan #46 The Bow Tie / Qualification Funnel; source: `raw/hackathon.md`)*

## Mandatory Submission Components

To qualify for the competition, participants must provide both documentation and executable code:

1. **Kaggle Writeup (Up to 2,000 words)**:
   - Detailed breakdown of the agent harness design (context management, tool execution, verification).
   - Quantitative evaluation across the **29 public development tasks**.
   - Comprehensive failure analysis and error taxonomy.
   - A **Score-vs-Cost / Latency curve** demonstrating token and compute efficiency.
2. **Reproducible Code Repository**:
   - The full agent harness conforming to the WebSocket protocol contract (`serve.py`, `harness.py`).
   - Standard container configuration (`submission.yaml`, `requirements.txt`).
   - Must target one of the 11 Google-sponsored foundation models via environment variables without hardcoded API keys.
3. **Dev Set `artifacts/`**:
   - The actual design packages, calculation sheets, drawings, and memos generated across all 29 public development tasks.
   - Evaluated by the organizers using `eval/run.py --artifacts` to ensure reproducibility.

## Stage 2: Autonomous Execution on Hidden Tasks
- Qualified entries are executed automatically by Google/Kaggle's evaluation infrastructure against **56 hidden, unreleased tasks**.
- Each hidden task is executed across **3 independent seeds** in isolated Linux containers (2 vCPUs, 4 GB RAM, 6-hour timeout) to evaluate reliability and determinism.

## Related pages

- [[google-agent-harness-hackathon]]
- [[mvp-harness-architecture]]
- [[context-engineering-vs-deterministic-verification]]
- [[open-source-simulation-tools]]
- [[evaluation-and-grading]]
