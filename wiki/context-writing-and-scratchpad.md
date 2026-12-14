# Context Writing and Scratchpad (page 1)

```mermaid
flowchart TD
classDef writer fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef scratch fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef capture fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef preserve fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph CONTEXT_WRITING["Context Writing Techniques"]
        direction TB
        FORMAL["Formal Specifications & Requirements"]:::writer
        INFERENCE["Inferred Constraints from Deliverables"]:::writer
        ABLATION["Controlled Ablations ('Added X, Score changed from A to B')"]:::writer
    end

    subgraph SCRATCHPAD_MANAGEMENT["Scratchpad Management"]
        direction TB
        CAPTURE["Capture Intermediate Results & Diagnostics"]:::scratch
        CLEAR["Clear Scratchpad Between Tasks"]:::scratch
        PRESERVE["Persist Only Essential Artifacts & Verification Evidence"]:::scratch
    end

    subgraph CONTEXT_FOR_LLM["Context Block for LLM Executor"]
        direction TB
        STRUCTURED["Structured, <1,000 Token Block"]:::capture
        ERRORS["Extracted Error Messages & Exit Codes"]:::capture
        SUMMARY["Task-Level Summary & Compliance Flag"]:::capture
    end

    CONTEXT_WRITING --> SCRATCHPAD_MANAGEMENT
    SCRATCHPAD_MANAGEMENT --> CONTEXT_FOR_LLM
```
*(Reference: Graphic Organizers #1 Power Thinking; Kevin Duncan #38 Process Cadence; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 1)*

**Summary**: Describes context writing conventions and scratchpad management patterns for PLE agent harnesses, ensuring deterministic, token-efficient, and reproducible execution across the 6-hour task runtime.

**Sources**: `raw/ple-main/sample_submissions/taskbridge.py`, `raw/ple_hackathon.md`, `raw/2610.30537v2.pdf`

**Last updated**: 2026-12-09

---

## Context Writing Conventions

Effective context writing is critical for PLE agent harnesses, where each task contains ~61 project files and a 6-hour execution limit. The way information is written to the scratchpad directly impacts both the agent's reasoning quality and the deterministic verifier's ability to pass the hard safety gate (`G = 1`).

### 1. Formal Specifications & Requirements
- **Purpose**: Document the hard constraints that must be satisfied for `G = 1`
- **Format**: Bullet-point lists of quantitative limits (e.g., "max stress <= yield / FOS", "max temperature <= 80°C")
- **Example**: "Beam deflection delta <= L/360", "Cable cross-section >= 3cmm for 20A current"
- **Verifier Impact**: Provides deterministic check targets for the FEA/solver tools in Phase 2

### 2. Inferred Constraints from Deliverables
- **Purpose**: Extract implicit constraints from the agent's own calculations and deliverable outputs
- **Format**: Derived rules based on observed results (e.g., "Since the model converged at 2.3 MPa, the material grade is at least Grade 3")
- **Example**: "Von Mises stress peaked at section 4; upsizing from W18x35 to W21x44 resolved the violation"
- **Verifier Impact**: Supplies initial conditions for the verification loop; if the inference was correct, the verifier passes on first try

### 3. Controlled Ablations
- **Purpose**: Document deliberate experimentations that changed agent behavior and performance
- **Format**: "Added X, dev score changed from A to B" — non-obvious failure modes and negative results
- **Example**: "Added thermal expansion terms to material model, dev score improved from 0.42 to 0.47 across 5 tasks"
- **Verifier Impact**: The ablations themselves are not verified deterministically, but they inform context selection and verification strategy for improved performance

## Scratchpad Management

### Capture Intermediate Results & Diagnostics
- When an FEA verification run fails, capture the exact diagnostic report (e.g., "Beam Member #4 exceeded allowable bending stress by 18.4%")
- Write the diagnostic report to `scratchpad.md` for the verification loop's feedback
- Include: failure mode, magnitude of violation, affected component, recommended fix

### Clear Scratchpad Between Tasks
- Each task runs in an isolated Docker container; scratchpad state must not persist across tasks
- Only artifacts directory (committed to repo) and verification evidence persist between runs
- Prevents hard-coded or seed-dependent results from affecting subsequent tasks

### Persist Only Essential Artifacts & Verification Evidence
- **Artifacts Directory**: Pre-computed outputs from all 29 public dev tasks; ≤512 MiB, ≤10,000 files, no Git LFS, no symlinks
- **Verification Evidence**: FEA solver output files, stress/convergence logs, pass/fail flags
- **Exclude**: Scratchpad.md, intermediate computation logs, non-reproducible experiment results

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-isolation-and-state-partitioning]] (page 41)