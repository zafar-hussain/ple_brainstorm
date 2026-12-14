# Sample Harness Code Analysis (page 1)

```mermaid
flowchart TD
classDef minimal fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef agy fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef plan fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef hermes fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    subgraph HARNESS_ANALYSIS["Sample Harness Code Analysis"]
        direction TB
        M1["minimal / node-protocol<br/>Basic WebSocket Loop"]:::minimal
        M2["agy-gemini<br/>Antigravity CLI Tooling<br/>Task MCP Server Wrapper"]:::agy
        M3["plan-verify<br/>3-Phase State Machine<br/>Planner -> Executor -> Verifier"]:::plan
        M4["hermes-opus / pi-opus<br/>Claude Opus 5.5<br/>Extended Thinking Patches"]:::hermes
    end

    subcode ANALYSIS_ZONE["Code Analysis Zone"]
    A1["Static Analysis: imports, venv, submission.yaml"]:::minimal
    A2["Dynamic Analysis: exec tool usage, Serve Protocol v1 compliance"]:::agy
    A3["Verification Integration: FEA solver calls, G = 1 checks"]:::plan
    A4["Model Target: Google-sponsored models via proxy"]:::hermes

    A1 --> A2 --> A3 --> A4
```
*(Reference: Kevin Duncan #5 Compare & Contrast; source: `raw/ple-main/sample_submissions/README.md`, p. 1)*

**Summary**: Analysis of the four sample harness architectures provided in the official benchmark kit, focusing on WebSocket protocol compliance, context engineering patterns, and deterministic verification integration.

**Sources**: `raw/ple-main/sample_submissions/README.md`, `raw/ple-main/sample_submissions/taskbridge.py`, `raw/ple-main/kit/artifacts.py`, `raw/hackathon.md`

**Last updated**: 2026-12-09

---

## Sample Harness Architectures

The `ple-main/sample_submissions/` directory provides four working harnesses that represent the progression from minimal implementations to full-featured systems with deterministic verification. Each harness is analyzed below for protocol compliance, context engineering integration, and verification pipeline readiness.

### M1: minimal / node-protocol (Bare WebSocket/JSON)
- **Core Structure**: Direct WebSocket loop that accepts and routes `exec`, `read`, `write`, `finish`, and `heartbeat` messages
- **Protocol Compliance**: Full Serve Protocol v1 compliance; every message conforms to the JSON schema
- **Context Engineering**: None — all 61 project files would need to be dumped into the prompt without selection
- **Deterministic Verification**: None — no FEA solver integration; `G` status unknown
- **Model Target**: Any of the 11 Google-sponsored models via `GOOGLE_GEMINI_BASE_URL`
- **Strengths**: Minimal code; easiest to understand and modify; perfect for getting started
- **Limitations**: No context engineering, no deterministic verification; cannot guarantee `G = 1`; score capped at 0.40 if hard constraints fail

### M2: agy-gemini (Antigravity CLI Tooling / Task MCP Server Wrapper)
- **Core Structure**: CLI-enhanced harness with Task MCP Server Wrapper for task coordination and management
- **Protocol Compliance**: Full Serve Protocol v1 compliance; MCP server adds task lifecycle management
- **Context Engineering**: MCP server provides task file indexing; basic keyword-based file selection
- **Deterministic Verification**: None integrated; verification would need to be added as a separate phase
- **Model Target**: Gemini 4 / 3.8 Flash family (Google-sponsored)
- **Strengths**: CLI tooling for task management; MCP server for coordination; basic context indexing
- **Limitations**: No deterministic verification pipeline; hard safety gate (`G`) not guaranteed; adds complexity over M1

### M3: plan-verify (3-Phase State Machine: Planner -> Executor -> Verifier)
- **Core Structure**: Three distinct phases with clear separation of concerns
  - **Planner**: Task decomposition, file selection via context engineering, budget enforcement
  - **Executor**: Runs bash commands via Serve Protocol v1 `exec` tool; writes intermediate results to scratchpad
  - **Verifier**: Runs deterministic FEA solvers (anaStruct, CalculiX, SfePy) to check `G = 1`; writes diagnostic reports to scratchpad
- **Protocol Compliance**: Full Serve Protocol v1 compliance across all three phases
- **Context Engineering**: Planner handles file selection from 61-file project trees using KWL/Fishbone organizers
- **Deterministic Verification**: Full integration — Verifier runs local FEA solvers; closed-loop self-repair protocol (GEN → RUN → EVAL → REPAIR → RUN)
- **Model Target**: Any Google-sponsored model; verifier runs independently (headless, open-source)
- **Strengths**: Can guarantee `G = 1`; token-efficient context selection; budget enforcement (6-hour ceiling); loop limit (max 5 repair iterations)
- **Limitations**: More code to maintain; three-phase architecture adds complexity; verifier must fit within 6-hour window

### M4: hermes-opus / pi-opus (Claude Opus 5.5 / Extended Thinking Patches)
- **Core Structure**: harness with extended thinking patches for Claude Opus 5.5
- **Protocol Compliance**: Serve Protocol v1 compliance; Opus 5.5 goes through Google's proxy (`GOOGLE_GEMINI_BASE_URL` or equivalent)
- **Context Engineering**: Extended thinking patches improve multi-step reasoning; basic file selection
- **Deterministic Verification**: None integrated; would need to add FEA solver pipeline as separate phase
- **Model Target**: Claude Opus 5.5 (via Google Cloud partnership)
- **Strengths**: Improved reasoning on multi-step arithmetic and matrix operations; extended thinking for complex problem solving
- **Limitations**: Claude Opus 5.5 must go through Google's proxy (no direct API); no native headless FEA solvers; hard safety gate (`G`) not guaranteed; score capped at 0.40 if any hard constraint fails

---

## Code Analysis Zone

The Code Analysis Zone evaluates each harness across four dimensions:

### A1: Static Analysis — imports, venv, submission.yaml
- **Checks**: 
  - `uv pip install` commands in submission.yaml
  - venv path (`/opt/harness/venv`)
  - Key imports (anaStruct, sfepy, sympy, ccx, gmsh)
  - Serve Protocol v1 references (`serve.py`, websocket handlers)
- **Pass Criterion**: All required packages pre-installed; correct venv path; protocol references present

### A2: Dynamic Analysis — exec tool usage, Serve Protocol v1 compliance
- **Checks**:
  - `exec` tool usage frequency and correctness
  - Message format conformance (JSON schema for exec/read/write/finish/heartbeat)
  - Timeout handling (6-hour ceiling, 30-min build timeout)
  - Error handling (non-zero return codes, progress bar stripping)
- **Pass Criterion**: `exec` tool used correctly; protocol messages well-formed; timeouts handled; log noise stripped

### A3: Verification Integration — FEA solver calls, G = 1 checks
- **Checks**:
  - Presence of verification script in `/opt/harness/verifier/`
  - FEA solver calls (anaStruct, ccx, SfePy, SymPy)
  - Hard safety gate checks (stress <= yield, temp <= limit, formula correctness)
  - Closed-loop repair protocol (max 5 iterations)
- **Pass Criterion**: Verification script present and executable; FEA solvers install and run; G = 1 checks implemented; repair loop functional

### A4: Model Target — Google-sponsored models via proxy
- **Checks**:
  - `GOOGLE_GEMINI_BASE_URL` or equivalent environment variable set
  - No hardcoded API keys (prohibited; disqualification)
  - Model proxy configuration in submission.yaml
  - Fallback model selection if primary model unavailable
- **Pass Criterion**: Environment variable correctly configured; no hardcoded keys; proper proxy setup; fallback configured

---

## Harness Readiness Score

| Harness | Protocol Compliance | Context Engineering | Deterministic Verification | G = 1 Guarantee | Expected Score |
|---|---|---|---|---|---|
| M1 (minimal) | ✅ Full | ❌ None | ❌ None | ❌ Unknown | 0.10–0.15 |
| M2 (agy-gemini) | ✅ Full | ⚠️ Basic | ❌ None | ❌ Unknown | 0.12–0.18 |
| M3 (plan-verify) | ✅ Full | ✅ Integrated | ✅ Full | ✅ Target ~60%+ | **0.18–0.25** |
| M4 (hermes-opus) | ✅ Full | ⚠️ Basic | ❌ None | ❌ Unknown | 0.12–0.18 |

**Key Insight**: M3 (plan-verify) is the only architecture that can systematically guarantee `G = 1` through deterministic verification, which is the single biggest factor in scoring (the `G` multiplier caps the maximum score at 0.40 if any hard constraint fails).

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[baseline-agent-architectures|baseline-agent-architectures.md]] (page 1)