# Context Isolation and State Partitioning (page 41)

```mermaid
flowchart TD
classDef isolation fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef partition fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;
classDef state fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;

    subgraph CONTEXT_ISOLATION["Context Isolation"]
        direction TB
        SESSION["Session Isolation via $\_._session$"]:::isolation
        SANDBOX["Docker Container Isolation (2 vCPU, 4GB RAM, 6h)"]:::isolation
        NETWORK["No-Outbound-Network Policy"]:::isolation
    end

    subgraph STATE_PARTITIONING["State Partitioning"]
        direction TB
        CONTEXT["Compact Context (<1,000 tokens)"]:::partition
        VERIFICATION["Deterministic Verification State"]:::partition
        RESULTS["Task Results & Scores"]:::partition
    end

    subgraph SESSION_STATE["Session State Management"]
        direction TB
        CAPTURE["Capture Intermediate Results"]:::state
        CLEAR["Clear Scratchpad Between Tasks"]:::state
        PERSIST["Persist Only Essential Artifacts"]:::state
    end

    CONTEXT_ISOLATION --> STATE_PARTITIONING
    STATE_PARTITIONING --> SESSION_STATE
    SESSION_STATE --> CONTEXT_ISOLATION
```
*(Reference: Kevin Duncan #21 Target/Onion Boundaries; Graphic Organizers #26 Concept Map; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 41)*

**Summary**: Describes the isolation and state management patterns required for PLE agent harnesses to operate within strict 6-hour execution limits, 4GB RAM constraints, and zero-outbound-network policies.

**Sources**: `raw/ple-main/kit/harness.py`, `raw/ple-main/docs/protocol.md`, `raw/ple_hackathon.md`

**Last updated**: 2026-12-09

---

## Isolation Requirements

The Google PLE Hackathon imposes strict runtime constraints that require careful context isolation and state partitioning:

1. **No Outbound Network**: Agent and task containers have no internet access during task execution. Only proxy access to the sponsored Google model API is allowed.
2. **6-Hour Execution Ceiling**: Each task has a hard timeout of 21,600 seconds (6 hours). Context must be compressed and verification must complete within this window.
3. **4GB RAM Limit**: Both the build environment (`/opt/harness <= 2 GiB compressed`) and runtime environment (4 GB RAM) constrain how much state can be maintained.
4. **Session Per Task**: Each task runs in an isolated Docker container with its own session state. Cross-task state persistence is prohibited.

## State Partitioning Strategy

### Context State (<1,000 tokens)
- Compact representation of the most relevant project files
- Extracted headers, error messages, summary tables
- Re-mapped to task-specific requirements

### Verification State
- FEA solver outputs (stress values, deflection results)
- Pass/fail flags for each hard safety invariant
- Diagnostic reports for failed checks

### Results State
- Task scores (soft constraint satisfaction rate `p`, hard safety gate `G`, objective reward `O'`)
- Mean scores across 3 independent runs (168 total container runs)
- Pareto frontier positioning (performance vs. cost)

### Session State
- Per-task scratchpad that is cleared between tasks
- Intermediate results captured only when they contribute to determinism
- Artifacts directory that is committed to repo (≤512 MiB, ≤10,000 files)

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[evaluation-and-grading]] (page 1)