# PLE Hackathon Summary

*Compiled from graphify knowledge graph and wiki documentation (2026-12-09)*

## Google - Agent Harness on Physical-Engineering's Last Exam (Kaggle Hackathon)

### Overview
- **Host**: Google (Google Cloud AI Research & Google Infrastructure) in collaboration with Mercor
- **Platform**: Kaggle competition
- **Prize Pool**: $400,000 USD
  - 1st place: $250,000
  - 2nd place: $100,000
  - 3rd place: $50,000

### Competition Structure (Two-Stage Funnel)

**Stage 1: Qualification Gate**
- 2,000-word Kaggle writeup with 3 mandatory figures:
  1. Architecture diagram
  2. Score-vs-Cost/Pareto plot
  3. Dev-set failure breakdown across 29 public tasks
- GitHub repository (Apache-2.0 or MIT) with `serve.py`, `submission.yaml`, and `artifacts/` directory
- Top 100 finalists advance

**Stage 2: Hidden Evaluation**
- 56 hidden test tasks × 3 independent runs = **168 container runs total**
- Isolated Docker containers: 2 vCPU, 4GB RAM, 6-hour timeout
- **Zero internet access** — proxy-only connection to sponsored models
- Performance-Cost Pareto Frontier selection
- Minimum qualifying mean score: **≥ 0.138**

### Benchmark Details
- **85 total tasks** across 4 engineering disciplines:
  - Mechanical: 30 tasks
  - Electrical: 27 tasks
  - Civil: 18 tasks
  - Structural: 10 tasks
- **29 public dev tasks** + **56 hidden test tasks**
- Average **61 project files per task** (~5,170 files total)
- File types: 2D CAD (DWG/DXF), 3D BIM (IFC), spreadsheets, PDFs, code, municipal codes

### Evaluation & Scoring
- **Scoring formula**: `s = 0.4*p + 0.6*G*O'`
  - `p` = soft constraint satisfaction rate (baseline models achieve ~91%)
  - `G` = hard safety gate (1 if all hard constraints pass, 0 otherwise)
  - `O'` = objective reward (normalized score)
- **Hard Safety Gate**: Failing any hard physical constraint immediately caps score at 0.40
- **Dual grading system**:
  - Deterministic physics/math solvers (code compliance, geometric tolerances, numerical formula accuracy)
  - LLM-as-a-Judge (Claude Opus 5.5) grading engineering memo quality, assumption justification, drawing annotation completeness

### 11 Google-Sponsored Foundation Models
| Model | Family |
|---|---|
| `google-cloud/gemini-4-carbon` | Gemini 4 Carbon |
| `google-cloud/gemini-4-neon` | Gemini 4 Neon |
| `google-cloud/gemini-4-hydrogen` | Gemini 4 Hydrogen |
| `google-cloud/gemini-4-argon` | Gemini 4 Argon |
| `google-cloud/gemini-3.8-flash` | Gemini 3.8 Flash |
| `google-cloud/gemini-3.1-pro-preview` | Gemini 3.1 Pro |
| `google-cloud/gemma-4-26b` | Gemma 4 26B |
| `google-cloud/claude-opus-5-5` | Claude Opus 5.5 |
| `google-cloud/gpt-oss-120B` | gpt-oss 120B |
| `google-cloud/glm-5.2` | GLM 5.2 |
| `google-cloud/llama-4-maverick` | Llama 4 Maverick |

### Key Challenges
1. **Context Engineering**: Ingesting/indexing 61-file project trees without model distraction
2. **Deterministic Verification**: Deploying local headless FEA/solvers to guarantee `G=1` (hard safety pass)
3. **Strict Isolation**: No outbound network during task execution
4. **6-hour timeout**: Per-task execution limit
5. **Statistical rigor**: 3 independent runs per task to verify determinism and penalize seed-dependent behavior

### Submission Requirements
- Kaggle writeup (max 2,000 words) with 3 required figures
- Open-source GitHub repo (Apache-2.0 or MIT license)
- `artifacts/` directory (pre-computed outputs on 29 dev tasks; ≤512 MiB, ≤10,000 files, no Git LFS, no symlinks)
- `serve.py` conforming to WebSocket protocol contract
- Target one of 11 Google-sponsored models via environment variables (no hardcoded API keys)

### Graph Context
The PLE Kaggle Hackathon is a central hub node in the knowledge graph (community: "Artifact Export & Packaging"), conceptually related to:
- PLE Benchmark Research Paper
- PLE Kaggle Competition Structure
- PLE Evaluation Protocol Architecture
- PLE Sample Submission Agent Architectures
- PLE Benchmark Web Ecosystem

*Summary compiled from: wiki/google-agent-harness-hackathon.md, wiki/source-hackathon-overview.md, wiki/kaggle-competition-overview.md, wiki/competition-deliverables-and-submission-process.md, wiki/evaluation-and-grading.md, wiki/source-ple-research-paper.md, and graphify-out/GRAPH_REPORT.md*