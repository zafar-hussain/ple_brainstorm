# Context Engineering vs Deterministic Verification (page 1)

```mermaid
flowchart TD
classDef context fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef verification fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef hybrid fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;

    subgraph CONTEXT_ENGINEERING["Context Engineering"]
        direction TB
        ICE["Ingest & Index 61-File Project Trees"]:::context
        MAP["Map Task Requirements to Relevant Files"]:::context
        FILTER["Filter Noise, Preserve Signals"]:::context
    end

    subgraph DETERMINISTIC_VERIFICATION["Deterministic Verification"]
        direction TB
        SOLVE["Run FEA/Solver Tools Inside Sandbox"]:::verification
        CHECK["Verify: sigma <= Fy, Temp <= Limit, Formulas Correct"]:::verification
        ENSURE["Ensure G = 1 (Hard Safety Pass)"]:::verification
    end

    subgraph HYBRID_ARCHITECTURE["Context + Verification Hybrid"]
        direction TB
        SYNTHESIS["Combine Context Index with Verification Results"]:::hybrid
        FEEDBACK["Loop: Failures Feed Back into Context Selection"]:::hybrid
        OPTIMIZE["Optimize Token Allocation Across Phases"]:::hybrid
    end

    CONTEXT_ENGINEERING --> HYBRID_ARCHITECTURE
    DETERMINISTIC_VERIFICATION --> HYBRID_ARCHITECTURE
    HYBRID_ARCHITECTURE --> OPTIMIZE
```
*(Reference: Kevin Duncan #5 Compare & Contrast; Graphic Organizers #4 Venn Diagram; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 1)*

**Summary**: Contrasts two complementary approaches to PLE agent harness design: context engineering for efficient problem understanding, and deterministic verification for guaranteed physical compliance.

**Sources**: `raw/ple-main/README.md`, `raw/ple-main/docs/protocol.md`, `raw/hackathon.md`

**Last updated**: 2026-12-09

---

## Why Both Approaches Are Essential

The PLE benchmark creates a "mathematical cliff" in scoring: `s = 0.4*p + 0.6*G*O'`. While frontier models satisfy ~91% of soft constraints (`p = 0.91`), only ~41.3% pass all hard safety checks (`G = 1`). This means:

- **Context Engineering alone** enables agents to understand and navigate complex project structures, but cannot guarantee physical law compliance.
- **Deterministic Verification alone** can prove safety pass/fail, but without context engineering, the agent cannot efficiently ingest and reason over 61-file project trees.
- **The Hybrid Approach** combines both: context engineering identifies relevant project files and maps task requirements, while deterministic verification runs FEA solvers to guarantee `G = 1` before submission.

Winning submissions must excel at **both**: efficient context ingestion and indexing, AND guaranteed hard safety pass through local solver verification.

---

## The Three-Phase Hybrid Architecture

### Phase 1: Context Ingestion
- The agent uses context engineering techniques to ingest and index 61-file project trees
- Relevant files are mapped to task requirements; noise is filtered
- Output: a compact, structured context map (<1,000 tokens) passed to the executor

### Phase 2: Deterministic Verification
- The executor runs local open-source FEA solvers (CalculiX, SfePy, SymPy) inside the sandbox
- Hard safety invariants are checked: stress <= yield, temp <= limit, formulas correct
- If any check fails (G = 0), the harness loops back to Phase 1 with revised context
- Output: G = 1 confirmation, ready for submission

### Phase 3: Hybrid Optimization
- The system optimizes token allocation between context engineering and verification phases
- Failures from verification feed back into context selection for more efficient future runs
- Final submission includes both the compressed context and the verification evidence

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)