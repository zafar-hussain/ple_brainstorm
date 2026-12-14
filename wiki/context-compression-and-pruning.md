# Context Compression and Observation Pruning (page 38)

```mermaid
flowchart TD
classDef raw fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef rule fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef clean fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph RAW_OUTPUT["Raw Tool Observation (e.g. 5,000 Lines)"]
        HEAD["Head (Lines 1-30): Compilation command & start info"]
        MID["Middle (Lines 31-4950): Verbose solver convergence loops, mesh iterations"]
        TAIL["Tail (Lines 4951-5000): Final stress summary or fatal Python traceback"]
    end

    subgraph PRUNER["Deterministic Observation Filter (Harness Proxy)"]
        direction TB
        RULE1["1. Capture returncode & duration"]
        RULE2["2. Retain Head (30 lines) + Tail (50 lines)"]
        RULE3["3. Strip carriage returns (\r), progress bars & repetitive log noise"]
        RULE4["4. Insert omission tag: [... 4,920 lines truncated ..."]
        RULE1 --> RULE2 --> RULE3 --> RULE4
    end

    subgraph CLEAN_CONTEXT["Clean Context Passed to LLM"]
        COMPACT["Structured, Low-Token Observation (<1,000 tokens)<br/>Critical exit codes & error messages fully preserved"]
    end

    RAW_OUTPUT --> PRUNER
    PRUNER --> CLEAN_CONTEXT
```
*(Reference: Kevin Duncan #46 The Bow Tie / Filter Funnel; Graphic Organizers #1 Hierarchy; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 38)*

**Summary**: Strategies for compressing agent context, distinguishing summarization from deterministic trimming, and filtering verbose simulation outputs in physical engineering workflows.

**Sources**: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, `raw/ple_hackathon.md`, `raw/ple-main/sample_submissions/taskbridge.py`

**Last updated**: 2026-12-09

---

## Why Context Compression Matters

In the Google PLE Hackathon, agent tasks average **61 project files** per task, including CAD drawings, BIM models, spreadsheets, PDFs, and code. Dumping these files indiscriminately into prompt history exhausts token budgets and floods attention heads with low-utility noise.

Context compression addresses this by:

1. **Selective Extraction**: Identifying and retaining only the most relevant information (headers, error messages, summary tables) while discarding verbose intermediate outputs.
2. **Deterministic Trimming**: Using rule-based filtering (return codes, duration, head/tail preservation) rather than probabilistic summarization, ensuring reproducible results.
3. **Token Budget Management**: Keeping compressed observations under 1,000 tokens to fit within the 6-hour execution limit and model context windows.

Without compression, even state-of-the-art frontier models plateau at ~50% mean scores due to context overload.

---

## Related pages

- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)