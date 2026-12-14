# Source: Hackathon Overview & Blueprint (page 1)

```mermaid
flowchart TD
classDef prize fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef discipline fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef protocol fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef scoring fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

subgraph HACKATHON_SOURCE["Source File: raw/hackathon.md"]
    direction TB
    S1["Section 1: $400k Prize Pool & PLE Scope"]:::prize
    S2["Section 2: 85 Tasks Across 4 Engineering Disciplines"]:::discipline
    S3["Section 3: Two-Stage Competition Architecture"]:::protocol
    S4["Section 4: Isolated Evaluation Sandbox & Serve Protocol v1"]:::protocol
    S5["Section 5: Scoring Formula & Binary Hard Safety Gate G"]:::scoring
    S6["Section 6: Repository & Submission Kit Requirements"]:::protocol
    S7["Section 7: Strategic Implications for Context & Verification"]:::protocol
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
end
```
*(Reference: Graphic Organizers #1 Power Thinking; source: `raw/hackathon.md`, p. 1)*

**Summary**: Full architectural breakdown and source summary of `raw/hackathon.md`, synthesizing the Google PLE Kaggle hackathon rules, two-stage evaluation funnel, 11 sponsored models, and scoring mechanics.

**Sources**: `raw/hackathon.md`, `raw/ple_hackathon.md`, `raw/Google - Agent Harness on Physical-Engineering's Last Exam _ Kaggle.pdf`

**Last updated**: 2026-12-09

---

## Document Overview & Strategic Context

The source document `raw/hackathon.md` serves as the consolidated ground truth for the **Google - Agent Harness on Physical-Engineering's Last Exam** competition hosted on Kaggle (source: raw/hackathon.md, p. 1). 

It aligns data from three primary references:
1. The official Kaggle hackathon overview page.
2. The Google AI & Infrastructure technical announcement blog (`raw/Introducing Physical-Engineering’s Last Exam for agents _ Google Cloud Blog.pdf`).
3. The official PLE benchmark evaluation kit (`raw/ple-main/kit/` and `raw/ple-main/docs/`).

---

## Core Pillars Detailed in the Document

### 1. Benchmark Reality & Baseline Headroom
- 85 expert-reviewed, long-horizon tasks across Structural (10), Civil (18), Electrical (27), and Mechanical (30) engineering.
- Each task container averages **61 project files** (CAD drawings, BIM models, spreadsheets, PDFs, code).
- Current frontier models plateau at **~50.7%** (Gemini 4 Neon on `agy`) and **~48.3%** (Claude Opus 5.5 on `claude-code`).

### 2. Two-Stage Competition Funnel
- **Stage 1 (Kaggle Pre-Screening)**: 
  - 2,000-word writeup.
  - 3 mandatory figures: Architecture diagram, dev-set score-vs-cost Pareto plot, failure mode breakdown across 29 dev tasks.
  - Open-source GitHub repository (Apache-2.0 or MIT) with valid `artifacts/` from `eval/run.py`.
  - Top finalists (up to 100 teams) advance.
- **Stage 2 (Live Evaluation on Hidden Tasks)**:
  - 56 hidden test tasks executed across **3 independent runs** (168 container runs total).
  - Evaluated on the performance-cost Pareto frontier with a minimum qualifying score threshold of **0.138**.

### 3. Evaluation Sandbox Invariants
- Zero network access (strictly no external web search or remote APIs).
- 6-hour execution timeout per task (`limits.agent_timeout_sec = 21600`).
- Communication governed strictly by **Serve Protocol v1** over WebSocket (`ws://server:port/ws`) supporting `exec`, `read`, `write`, `finish`, and `heartbeat`.
- Models injected via the Google competition gateway (`google-cloud/gemini-4-neon`, `google-cloud/claude-opus-5-5`, etc.).

### 4. Mathematical Cliff: The Hard Safety Gate ($G$)
The benchmark scores designs via:
$$s = 0.4 \cdot p + 0.6 \cdot G \cdot O'$$
While baseline models satisfy 91% of soft constraints ($p = 0.91$), only **41.3%** pass all hard safety checks ($G = 1$). Failing any hard physical constraint immediately eliminates the 60% objective reward ($O'$), capping the score at $0.40$.

---

## Strategic Synthesis

`raw/hackathon.md` demonstrates that a winning submission must unite two specialized halves:
1. **Context Engineering**: Ingesting and indexing 61-file project trees without model distraction ([[context-selection-and-assembly]], [[context-writing-and-scratchpad]]).
2. **Deterministic Verification Engineering**: Deploying local, headless open-source FEA and calculation solvers inside the sandbox to guarantee $G = 1$ before emitting `finish` ([[deterministic-verification-fea-toolchain]], [[hard-safety-gate-g-factor]]).

---

## Related pages

- [[google-agent-harness-hackathon]] (page 1)
- [[kaggle-competition-overview]] (page 1)
- [[competition-deliverables-and-submission-process]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[serve-protocol-v1]] (page 1)
