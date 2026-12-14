# Evaluating DSPy Programs and Pipelines (page 1)

```mermaid
flowchart TD
classDef pattern fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef evaluator fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef metric fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef pipeline fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph DSPy_EVALUATION["DSPy Evaluation Framework"]
        direction TB
        PATTERN1["Pattern 1: Role Assignment"]:::pattern
        PATTERN2["Pattern 2: Delimiter Separation"]:::pattern
        EVAL_UML["Automated Evaluation Metrics"]:::evaluator
        PIPELINE["Pipeline Automation"]:::pipeline
    end

    subgraph METRICS["Evaluation Metrics for Engineering Agents"]
        direction TB
        SOFT_METRIC["Soft Constraint Satisfaction Rate (p)"]:::metric
        HARD_METRIC["Hard Safety Gate Pass (G = 1)"]:::metric
        EFFICIENCY_METRIC["Token Efficiency (tokens per task)"]:::metric
        SCORE_METRIC["Final Score (s = 0.4p + 0.6G·O')"]:::metric
    end

    PATTERN1 --> PATTERN2 --> EVAL_UML --> PIPELINE
    PIPELINE --> SOFT_METRIC
    PIPELINE --> HARD_METRIC
    PIPELINE --> EFFICIENCY_METRIC
    PIPELINE --> SCORE_METRIC
```
*(Reference: Kevin Duncan #38 Pipeline Cadence; Graphic Organizers #1 Hierarchy; source: `raw/DSPy_Evaluation_Framework.md`, p. 1)*

**Summary**: Framework for evaluating DSPy programs and pipelines in the PLE Hackathon context, with metrics aligned to the dual scoring formula `s = 0.4*p + 0.6*G*O'` and the eight prompt patterns from `prompt-patterns-for-engineering-agents.md`.

**Sources**: `raw/DSPy_Evaluation_Framework.md`, `raw/ple-hackathon.md`, `raw/2610.30537v2.pdf`, `raw/ple-main/kit/artifacts.py`

**Last updated**: 2026-12-09

---

## DSPy Evaluation Framework for PLE

The DSPy (Declarative Self-improving Python) evaluation framework provides a structured approach to assessing agent harnesses on the PLE Hackathon's dual scoring criteria. The framework is aligned with the eight prompt patterns and the two-component scoring formula `s = 0.4*p + 0.6*G*O'`.

### Eight Prompt Patterns in DSPy Evaluation

Each of the eight prompt patterns from `prompt-patterns-for-engineering-agents.md` has a corresponding DSPy evaluation metric:

| Pattern | DSPy Metric | Description |
|---|---|---|
| **Pattern 1: Role Assignment** | `Role Consistency` | Measures whether the agent consistently maintains its assigned role across tasks (e.g., "context engineer" vs. "verifier") |
| **Pattern 2: Delimiter Separation** | `Delimiter Adherence` | Measures whether the agent properly separates context, task, and verification sections using the prescribed delimiters |
| **Pattern 3: Template Structure** | `Template Compliance` | Measures whether the agent's output follows the expected template structure (task description → files → constraints → verification) |
| **Pattern 4: Repetition Arrest** | `Variation Score` | Measures whether the agent varies its approach across runs (penalizes identical failed verification scripts) |
| **Pattern 5: Self-Reflection** | `Reflection Quality` | Measures the quality of self-reflection entries (after each verification loop: "Did G pass? What failure mode? How adjust?") |
| **Pattern 6: Inversion** | `Failure Anticipation` | Measures whether the agent anticipates 3 failure modes and actively avoids them (Pattern 6 from prompt patterns) |
| **Pattern 7: Refinement** | `Iteration Improvement` | Measures whether the agent refines its approach based on prior run outcomes (Pattern 7 from prompt patterns) |
| **Pattern 8: Comment-Driven Generation** | `Code Documentation` | Measures the density and quality of comments in verification scripts and solver code (Pattern 8 from prompt patterns) |

### Evaluation Metrics

#### Soft Constraint Satisfaction Rate (p)
- **Formula**: `p = (number of soft constraints met) / (total soft constraints)`
- **Range**: [0.0, 1.0]; baseline models achieve ~0.91
- **DSPy Metric**: `Soft Metric` in the evaluation framework
- **PLE Context**: Computed by the evaluator from task outputs (verified deliverables, correct calculations, etc.)

#### Hard Safety Gate Pass (G = 1)
- **Formula**: `G = 1` if all hard safety invariants pass across Tiers 1/2/3; `G = 0` if any invariant fails
- **Range**: {0, 1}; baseline models pass ~41.3% of the time
- **DSPy Metric**: `Hard Metric` in the evaluation framework
- **PLE Context**: Computed by the evaluator via deterministic verification (FEA solver runs); the closed-loop self-repair protocol (GEN → RUN → EVAL → REPAIR → RUN) with max 5 iterations

#### Token Efficiency (tokens per task)
- **Formula**: `tokens_per_task = total_tokens_consumed / number_of_tasks`
- **Range**: Positive real number; benchmark mean is ~27M tokens per task (but this includes full file tree; RAG pipeline target is <1,000 tokens per task execution)
- **DSPy Metric**: `Efficiency Metric` in the evaluation framework
- **PLE Context**: Critical for the 6-hour execution ceiling; agents must complete within token and time budgets

#### Final Score (s = 0.4p + 0.6G·O')
- **Formula**: `s = 0.4*p + 0.6*G*O'`
- **Range**: [0.0, 1.0]; mean across 3 independent runs (168 total container runs)
- **DSPy Metric**: `Final Score Metric` in the evaluation framework
- **PLE Context**: The primary evaluation output; determines Pareto frontier positioning and prize ranking (1st: $250k, 2nd: $100k, 3rd: $50k)

---

## Pipeline Automation

The DSPy evaluation pipeline automates the assessment of agent harnesses across the four key metrics:

### Pipeline Stage 1: Role & Pattern Assessment
- **Input**: Agent code and scratchpad outputs across 3 independent runs
- **Output**: Pattern compliance scores (8 patterns × 4 metrics each = 32 total metrics)
- **Key Checks**:
  - Role consistency across runs
  - Delimiter adherence
  - Template compliance
  - Variation score (repetition arrest)
  - Reflection quality
  - Failure anticipation
  - Iteration improvement
  - Code documentation density

### Pipeline Stage 2: Metric Computation
- **Input**: Pattern compliance scores from Stage 1
- **Output**: The four key metrics (soft, hard, efficiency, final score)
- **Key Calculations**:
  - `p` = soft constraint satisfaction rate
  - `G` = hard safety gate pass/fail
  - `tokens_per_task` = total tokens / number of tasks
  - `s` = `0.4*p + 0.6*G*O'` (with `O'` derived from task performance against naive baseline)

### Pipeline Stage 3: Pareto Frontier Positioning
- **Input**: Final score `s` from Stage 2
- **Output**: Pareto frontier positioning (top 3 win prizes)
- **Key Calculations**:
  - Mean score across 3 runs
  - Plot: performance (mean score) vs. cost (token budget, compute cost)
  - Minimum qualifying score: ≥ 0.138 mean to qualify
  - Top 3 by mean score: $250,000 (1st), $100,000 (2nd), $50,000 (3rd)

### Pipeline Stage 4: Report Generation
- **Input**: All metrics and positioning from Stages 1-3
- **Output**: Comprehensive evaluation report with recommendations
- **Outputs**:
  - Detailed metric breakdown (8 patterns × 4 metrics)
  - Pareto frontier position and rank
  - Recommendations for improvement (which patterns to focus on)
  - Comparison to baseline architectures (M1 minimal, M2 agy-gemini, M3 plan-verify, M4 hermes-opus)

---

## Related pages

- [[prompt-patterns-for-engineering-agents]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[evaluation-and-grading]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[context-compression-and-pruning]] (page 1)