# The Hard Safety Gate (G-Factor) & Scoring Mechanics (page 1)

```mermaid
flowchart TD
classDef eval fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef calc fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef zero fill:#ffebee,stroke:#c62828,stroke-width:2px;
classDef one fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef score fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

EVAL["Benchmark Grader Runs on Deliverable"]:::eval
CALC_P["Compute Constraint Compliance (p)"]:::calc
CALC_G{"Evaluate Hard Constraints (G)"}:::calc
    -->|Any Hard Broken| G_ZERO["G = 0<br/>Objective reward ZEROED"]:::zero
    -->|All Hard Met| G_ONE["G = 1<br/>Eligible for Objective Bonus"]:::one
    
G_ZERO --> SCORE_CAPPED["Score capped at: s = 0.4 * p<br/>(Maximum possible score: 0.40)"]:::zero
G_ONE --> CALC_O["Evaluate Optimization Objective (O')<br/>s = 0.4 * p + 0.6 * G * O'<br/>(Potential score up to 1.00)"]:::score
```
*(Reference: Kevin Duncan #7 The IF Triangle; Graphic Organizers #1 Power Thinking Hierarchy; source: `raw/ple-main/docs/rules.md`, p. 1)*

**Summary**: Mathematical analysis of the PLE benchmark scoring formula, detailing how the binary hard safety gate ($G$) penalizes unverified agent solutions and how to architect harnesses to maximize competitive scores.

**Sources**: `raw/ple-main/docs/rules.md`, `raw/ple_hackathon.md`, `raw/hackathon.md`

**Last updated**: 2026-12-09

---

## The Official Scoring Formula

In the [[google-agent-harness-hackathon]], all tasks are evaluated on deliverables produced inside the container. For tasks with quantitative engineering design objectives, the item score $s \in [0.0, 1.0]$ is defined as (source: ple-main/docs/rules.md):

$$s = 0.4 \cdot p + 0.6 \cdot G \cdot O'$$

Where:
- **$p \in [0.0, 1.0]$**: The fraction of individual soft design constraints met (e.g., component labeling, formatting, minor clearances).
- **$G \in \{0, 1\}$**: The **Hard Safety Gate**. Evaluates whether all critical physical, feasibility, and code compliance checks pass. If **any** hard constraint is breached, $G = 0$.
- **$O' \in [0.0, 1.0]$**: The normalized objective score comparing design performance or material cost against the unoptimized baseline:
  $$O' = \text{clip}\left(\frac{O - O_{\text{naive}}}{1 - O_{\text{naive}}}, 0, 1\right)$$

---

## The 0.40 Ceiling Trap

The binary multiplier $G$ creates a sharp cliff in benchmark performance:

| Condition | $p$ | $G$ | $O'$ | Total Score ($s$) | Outcome Assessment |
|---|---|---|---|---|---|
| **Unverified Naive Design** | 0.95 | **0** | 0.85 | **0.380** | **Catastrophic Drop**: Minor stress overload zeros the 60% objective reward. |
| **Fully Verified Compliant Design** | 0.90 | **1** | 0.80 | **0.840** | **Top Leaderboard Tier**: Passing the safety gate captures both soft and objective points. |

In the published benchmark baseline, top frontier models satisfied **91% of constraints ($p = 0.91$)**, but their deliverables only passed the hard safety checks **41.3% of the time ($G = 1$)** (source: hackathon.md). 

This proves that harnesses attempting to optimize material cost ($O'$) without mathematically verifying $G = 1$ are penalized heavily.

---

## Strategic Implications for Harness Design

To conquer the G-factor cliff, the agent harness must enforce three design rules:

1. **Gate Prioritization Over Optimization**:
   The agent must never spend tokens optimizing material volume or cost until the base design passes all hard structural, electrical, or thermal safety invariants ($G = 1$).
2. **Pre-Submission Deterministic Assertion**:
   Before emitting Serve Protocol v1's `finish` message, the verifier must execute local deterministic scripts ([[deterministic-verification-fea-toolchain]]) replicating the grading criteria.
3. **Graceful Fallback**:
   If time is running out (e.g., $>5.5$ hours elapsed), the harness should select a conservative, over-engineered member size (ensuring $G = 1$) rather than a risky minimal section that might marginally fail under edge-case loading.

---

## Related pages

- [[deterministic-verification-fea-toolchain]] (page 1)
- [[evaluation-and-grading]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-writing-and-scratchpad]] (page 37)
