# Kaggle Competition Overview: Google - Agent Harness on Physical-Engineering's Last Exam

```mermaid
flowchart TD
classDef stage1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef stage2 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef winner fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef threshold fill:#ffebee,stroke:#c62828,stroke-width:2px;

subgraph KAGGLE_MAP["Kaggle Competition Rules & Milestones"]
    R1["Stage 1: 5-Part Rubric<br/>Writeup, Pareto Plot, Repo, Artifacts"]:::stage1
    R2["Stage 2: 168 Containerized Runs across 56 Hidden Tasks"]:::stage2
    R3["Pareto Selection: Top Mean Score with Min Score >= 0.138"]:::threshold
    R1 --> R2 --> R3
end
```
*(Reference: Kevin Duncan #38 The Energy Line / Milestone Cadence; source: `raw/www_kaggle_com_competitions_physical-engineerings-last-exam_overview.md`)*


**Summary**: Comprehensive synthesis of the official Kaggle competition overview, including prize distribution, Stage 1 rubric, Stage 2 hidden evaluation execution, sponsored models, and submission rules.

**Sources**: [Kaggle Competition Overview](https://www.kaggle.com/competitions/physical-engineerings-last-exam/overview), local snapshot `Google - Agent Harness on Physical-Engineering's Last Exam _ Kaggle.html`

**Last updated**: 2026-12-09

---

## High-Level Competition Architecture

```mermaid
flowchart TD
classDef build fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef smoke fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef dev_check fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;
classDef hidden fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef pareto fill:#ffebee,stroke:#c62828,stroke-width:2px;
classDef winners fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;

subgraph Stage1 ["Stage 1: Qualification Gate (100 Points)"]
    W["Kaggle Writeup (<2,000 words)<br/>3 Required Figures + 5 Rubric Criteria"]:::build
    GH["GitHub Repo (Apache-2.0 / MIT)<br/>submission.yaml + serve.py + artifacts/"]:::build
    KC["kit check & kit artifacts Verification"]:::build
    W & GH & KC --> F100["Top 100 Finalists Selected"]:::build
end

subgraph Stage2 ["Stage 2: Live Hidden Evaluation ($400,000)"]
    F100 --> BUILD["Debian Bookworm Build Container<br/>install script, /opt/harness <= 2 GiB"]:::build
    BUILD --> SMOKE["Smoke Test (0.0.0.0:$PORT within 120s)"]:::smoke
    SMOKE --> DEV_CHECK["Dev Artifacts Verification & Live Dev Sample"]:::dev_check
    DEV_CHECK --> HIDDEN["56 Hidden Tasks x 3 Independent Runs (168 runs total)<br/>2 vCPUs, 4 GB RAM, 6-hr ceiling, no internet"]:::hidden
    HIDDEN --> PARETO["Performance-Cost Pareto Frontier<br/>Minimum score >= 0.138 to qualify"]:::pareto
    PARETO --> WINNERS["Top 3 Pareto Systems Ranked by Mean Score<br/>1st: $250k | 2nd: $100k | 3rd: $50k"]:::winners
end
```
*(Reference: Kevin Duncan #46 Bow Tie / Two-Stage Funnel; source: `raw/hackathon.md`)*

## Key Competition Facts & Parameters

| Item | Details |
| :--- | :--- |
| **Competition Name** | Google - Agent Harness on Physical-Engineering's Last Exam |
| **Total Prize Pool** | **\$400,000 USD** (1st: \$250,000, 2nd: \$100,000, 3rd: \$50,000) |
| **Timeline** | - **Launch**: November 9, 2026<br/>- **Final Submission Deadline**: January 5, 2027 (11:59 PM UTC)<br/>- **Stage 1 Judging Complete**: January 19, 2027 (Top 100 advance)<br/>- **Stage 2 Hidden Evaluation & Winners**: January 26, 2027 |
| **Benchmark Structure** | 85 tasks total: 29 public dev tasks, 56 hidden test tasks (6 Structural, 9 Civil, 18 Electrical, 23 Mechanical) |
| **Stage 1 Deliverables** | 1 Kaggle Writeup (max 2,000 words) + GitHub Repo URL with 40-char commit SHA + committed `artifacts/` from 29 dev tasks |
| **Stage 2 Execution** | 3 independent runs across all 56 hidden tasks (168 runs total); evaluated via automated tests and LLM judge (Claude Opus 5.5) |
| **Pareto Threshold** | Finalists must achieve a mean Stage 2 score of **>= 0.138** to qualify for Pareto frontier prizes |

---

## Stage 1 Writeup Rubric (100 Points)

Stage 1 is strictly a qualification gate to select the Top 100 finalists:

```mermaid
pie title Stage 1 Rubric Breakdown (100 Points)
    "Insight & Failure Analysis" : 25 #ff6f00
    "Engineering Reasoning" : 25 #1976d2
    "Efficiency & Scaling" : 20 #666666
    "Cross-Model Generalizability" : 15 #7b1fa2
    "Clarity & Visuals" : 15 #c62828
```
*(Reference: Stage 1 Evaluation Rubric Breakdown; source: `raw/www_kaggle_com_competitions_physical-engineerings-last-exam_overview.md`)*

| Criterion | Points | Key Evaluation Criteria |
| :--- | :--- | :--- |
| **1. Insight & Failure Analysis** | **25** | Non-obvious failure modes on dev tasks (misreading CAD callouts, wrong code clauses, unit dropped, early termination), controlled ablations ("added X, dev score changed from A to B"), and negative results. |
| **2. Engineering Reasoning** | **25** | Deep dive into a concrete dev task comparing agent trajectory against a licensed PE's workflow (reading CAD/PDF drawings, checking code tables, running solvers, avoiding shortcuts). |
| **3. Cross-Model Generalizability** | **15** | Tested across at least 2 model families on 29 dev tasks; report universal vs model-specific improvements; comparison table included. |
| **4. Efficiency & Scaling** | **20** | Score vs compute budget (calls, tokens, runtime, parallel verification attempts); Pareto curve marking plateau and remaining headroom. |
| **5. Clarity & Visuals** | **15** | Under 2,000 words; accessible to ML researchers without engineering background; must include 3 mandatory figures + cover image. |

### 3 Mandatory Figures for Writeup

1. **Architecture Diagram**: Clear visual showing agent flow, tools, routing, and verification loop.
2. **Score-vs-Cost Plot**: Dev-set accuracy vs token cost / compute budget.
3. **Dev-Set Failure Breakdown**: Categorical breakdown of errors across the 29 public tasks.

---

## Sponsored Foundation Models (Stage 2)

During Stage 2, all external API keys, internet access, and custom model endpoints are blocked. The agent harness communicates exclusively through the evaluator's proxy environment variables (`MODEL_BASE_URL`, `OPENAI_BASE_URL`, `ANTHROPIC_BASE_URL`, `GOOGLE_GEMINI_BASE_URL`).

Currently, **11 Google-sponsored models** are supported:

| `model_api` Identifier | Model Name | Family |
| :--- | :--- | :--- |
| `google-cloud/gemini-4-carbon` | Gemini 4 Carbon (New) | Gemini |
| `google-cloud/gemini-4-neon` | Gemini 4 Neon (New) | Gemini |
| `google-cloud/gemini-4-hydrogen` | Gemini 4 Hydrogen (New) | Gemini |
| `google-cloud/gemini-4-argon` | Gemini 4 Argon | Gemini |
| `google-cloud/gemini-3.8-flash` | Gemini 3.8 Flash | Gemini |
| `google-cloud/gemini-3.1-pro-preview` | Gemini 3.1 Pro (Preview) | Gemini |
| `google-cloud/gemma-4-26b` | Gemma 4 26B A4B | Gemma (Open-Weight) |
| `google-cloud/claude-opus-5-5` | Claude Opus 5.5 | Claude |
| `google-cloud/gpt-oss-120b` | gpt-oss 120B | Open-Weight |
| `google-cloud/glm-5.2` | GLM 5.2 | GLM (Open-Weight) |
| `google-cloud/llama-4-maverick` | Llama 4 Maverick 17B 128E | Llama (Open-Weight) |

---

## Submission & Verification Rules

1. **Validation Tooling**: Harnesses must pass `uv run python -m kit check` and `uv run python -m kit artifacts`.
2. **Artifact Directory**: Committed `artifacts/` must be unpacked in the repo root (<= 512 MiB, <= 10,000 files, no Git LFS, no symlinks).
3. **Container Constraints**:
   - Build environment: `debian:bookworm` container (30 min timeout, `/opt/harness` <= 2 GiB compressed).
   - Runtime environment: 2 vCPUs, 4 GB RAM, 6 hours per task, writable 1 GB `/tmp` and `$HOME`.
   - Network: No outbound internet; proxy-only connection to sponsored models.
4. **Reproducibility**: Stage 2 evaluator checks committed artifacts and re-runs a random dev sample. Non-reproducible or hard-coded results face disqualification.

---

## Related pages

- [[google-agent-harness-hackathon]]
- [[competition-deliverables-and-submission-process]]
- [[evaluation-and-grading]]
- [[ple-bench-platform]]
- [[mvp-harness-architecture]]
- [[baseline-agent-architectures]]
- [[open-source-simulation-tools]]
