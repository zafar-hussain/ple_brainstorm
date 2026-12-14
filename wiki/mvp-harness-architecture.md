# MVP Harness Architecture (page 1)

```mermaid
flowchart TD
classDef minimal fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef agy fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef plan fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef hermes fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    subgraph MVP_ARCHITECTURE["Minimum Viable Product Harness Architectures"]
        direction TB
        M1["minimal / node-protocol<br/>Basic WebSocket Loop<br/>Direct ReAct Prompting"]:::minimal
        M2["agy-gemini<br/>Antigravity CLI Tooling<br/>Task MCP Server Wrapper<br/>Gemini 4 / 3.8 Flash"]:::agy
        M3["plan-verify<br/>3-Phase State Machine<br/>Planner -> Executor -> Verifier<br/>Budget Enforcement"]:::plan
        M4["hermes-opus / pi-opus<br/>Claude Opus 5.5<br/>Extended Thinking Patches"]:::hermes
    end

    subgraph EVAL_PIPELINE["Evaluation Pipeline"]
        direction TB
        DEV_SET["29 Public Dev Tasks"]:::minimal
        HIDDEN_TASKS["56 Hidden Tasks x 3 Runs (168 total)"]:::agy
        PARETO_FRONTIER["Performance-Cost Pareto Frontier"]:::plan
        WINNERS["Top 3 by Mean Score"]:::hermes
    end

    M1 -->|WebSocket Protocol| DEV_SET
    M2 -->|Google-Sponsored Model| DEV_SET
    M3 -->|Verifier Loop (G = 1)| DEV_SET
    M4 -->|Claude Opus 5.5| DEV_SET
    DEV_SET --> HIDDEN_TASKS
    HIDDEN_TASKS --> PARETO_FRONTIER
    PARETO_FRONTIER --> WINNERS
```
*(Reference: Kevin Duncan #12 Priority Matrix / Architecture Comparison; source: `raw/ple-main/sample_submissions/README.md`, p. 1)*

**Summary**: Survey of MVP harness architectures provided in the official benchmark kit, showing the progression from minimal WebSocket loops to full plan-verify-agent architectures with deterministic verification.

**Sources**: `raw/ple-main/sample_submissions/README.md`, `raw/ple-main/README.md`, `raw/hackathon.md`

**Last updated**: 2026-12-09

---

## MVP Harness Architectures

The `ple-main` repository provides four working starter harnesses in `sample_submissions/`, representing the progression from bare-minimum implementations to full-featured systems with deterministic verification:

### M1: minimal (Bare WebSocket/JSON)
- **Description**: The most basic harness — a direct WebSocket loop that accepts `exec`, `read`, `write`, `finish`, and `heartbeat` messages
- **Prompting**: Direct ReAct prompting with no planner/executor/verifier separation
- **Models**: Any of the 11 Google-sponsored models via environment variables
- **Use case**: Getting started; demonstrates the Serve Protocol v1 contract
- **Limitations**: No context engineering, no deterministic verification, no hard safety gate guarantee (`G` unknown)

### M2: agy-gemini (Antigravity CLI Tooling)
- **Description**: CLI-enhanced harness with Task MCP Server Wrapper
- **Tooling**: Antigravity CLI for task management, MCP server for task coordination
- **Models**: Gemini 4 / 3.8 Flash family (Google-sponsored)
- **Use case**: Intermediate step between minimal and full architectures
- **Limitations**: No deterministic verification pipeline; hard safety gate (`G`) not guaranteed

### M3: plan-verify (Three-Phase State Machine)
- **Description**: Planner -> Executor -> Verifier three-phase architecture
- **Planner**: Task decomposition, file selection, context assembly
- **Executor**: Runs bash commands, reads/writes files via Serve Protocol v1
- **Verifier**: Runs deterministic FEA solvers (CalculiX, SfePy, SymPy) to check `G = 1`
- **Budget Enforcement**: Token budget tracking and 6-hour timeout enforcement
- **Models**: Any Google-sponsored model; verifier runs locally (headless, open-source)
- **Use case**: Serious competition entry; balances context engineering with verification
- **Strengths**: Hard safety gate can be guaranteed (`G = 1`); token-efficient context selection

### M4: hermes-opus / pi-opus (Claude Opus 5.5)
- **Description**: Extended thinking patches with Claude Opus 5.5
- **Tooling**: Extended thinking patches for improved reasoning on multi-step arithmetic
- **Models**: Claude Opus 5.5 (via Google partnership)
- **Use case**: Alternative model family representation; testing cross-model generalizability
- **Limitations**: Claude Opus 5.5 must go through Google's proxy; no native headless FEA solvers for Opus

---

## Evaluation Pipeline

The four MVP harnesses are evaluated through the same two-stage funnel:

**Stage 1 (Qualification)**: Kaggle writeup + dev-set artifacts from 29 public tasks
**Stage 2 (Hidden Evaluation)**: 56 hidden tasks × 3 runs (168 total containers), with the following per-harness metrics:

| Harness | Expected G Rate | Expected Soft Rate | Expected Mean Score |
|---|---|---|---|
| M1 (minimal) | Unknown (likely ~40%) | ~50% | ~0.15–0.20 |
| M2 (agy-gemini) | Unknown | ~48–50% | ~0.13–0.18 |
| M3 (plan-verify) | **High (target ~60%+)** | ~50% | **~0.18–0.25** |
| M4 (hermes-opus) | Model-dependent | ~48–52% | ~0.13–0.19 |

**Key Insight**: M3 (plan-verify) is the only architecture that can systematically guarantee `G = 1` through deterministic verification, which is the single biggest factor in scoring (the `G` multiplier caps at 0.40 if any hard constraint fails).

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[baseline-agent-architectures|baseline-agent-architectures.md]] (page 1)