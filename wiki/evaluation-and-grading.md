# Evaluation and Grading in PLE

```mermaid
flowchart TD
classDef soft fill:#ffdddd,stroke:#ff0000,stroke-width:2px;
classDef hard fill:#ddddff,stroke:#0000ff,stroke-width:2px;
classDef det fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef judge fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef score fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

subgraph EVAL_SYSTEM["Dual Evaluation & Scoring Pipeline"]
    D["Deliverables in /app/deliverables/"]
    subgraph GRADERS["Evaluation Mechanisms"]
        DET["Deterministic Physics Solvers<br/>Simulations, tolerances, unit tests"]:::det
        JUDGE["LLM-as-a-Judge<br/>Rubric inspection, code formatting"]:::judge
    end
    SCORE["Scoring Formula:<br/>s = 0.4*p + 0.6*G*O'"]:::score
    D --> DET --> SCORE
    D --> JUDGE --> SCORE
end
```
*(Reference: Kevin Duncan #7 The IF Triangle; Graphic Organizers #5 Compare & Contrast; source: `raw/ple-main/docs/rules.md`)*


**Summary**: Explains the dual evaluation pipeline combining deterministic solver checks with expert LLM rubric judging.

**Sources**: `raw/2610.30537v2.pdf`, `raw/ple-main/docs/protocol.md`

**Last updated**: 2026-12-09

---

## Dual Grading System

```mermaid
flowchart TD
    classDef input fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
    classDef det fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef judge fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
    classDef score fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    Deliverables["Agent Deliverables (PDFs, DXF, XLSX, Reports)"]:::input
    Deliverables --> Det["Deterministic Verifiers (Physics & Math)"]:::det
    Deliverables --> LLM["LLM Rubric Judge (Claude Opus 5.5)"]:::judge
    
    Det --> V1["Code Compliance (NEC, AISC, ASCE 7)"]:::det
    Det --> V2["Geometric Tolerances & IFC Clashes"]:::det
    Det --> V3["Numerical Formula Accuracy"]:::det
    
    LLM --> J1["Engineering Memo Quality"]:::judge
    LLM --> J2["Justification of Assumptions"]:::judge
    LLM --> J3["Drawing Annotation Completeness"]:::judge
    
    V1 & V2 & V3 & J1 & J2 & J3 --> Score["Combined Final Score (0.0 to 1.0)"]:::score
```
*(Reference: Kevin Duncan #46 Bow Tie Synthesis; Graphic Organizers #41 Sequential Flow; source: `raw/ple_hackathon.md`)*

### Deterministic Verifiers
- Deliverables like spreadsheets or CAD files are evaluated programmatically.
- Automated tests inspect cell formulas, physical stress values, voltage drop percentages, and boundary condition limits (source: 2610.30537v2.pdf, p. 7).
- If a hard safety constraint is violated (e.g., beam stress exceeding yield or cable temperature overheating), the safety check fails completely.

### LLM Rubric Judge
- For written design memorandums, executive summaries, and client recommendations, an LLM judge (Claude Opus 5.5) grades submissions on specific criteria graded from `0.0` to `1.0` (source: 2610.30537v2.pdf, p. 8).
- Rubrics penalize unsupported assumptions, unstated safety margins, or omitted design standards.

### Statistical Rigor
- In the hidden test set, top submissions undergo **3 independent runs per task** to verify determinism and penalize brittle seed-dependent behavior.

## Related pages

- [[source-ple-research-paper]]
- [[google-agent-harness-hackathon]]
- [[mvp-harness-architecture]]
