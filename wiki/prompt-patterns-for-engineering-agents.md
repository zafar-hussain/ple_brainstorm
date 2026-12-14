# Prompt Patterns for Engineering Agents (page 1)

```mermaid
flowchart TD
classDef pattern fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef anti fill:#ffebee,stroke:#c62828,stroke-width:2px;
classDef apply fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph PROMPT_PATTERNS["Engineering Prompt Patterns"]
        direction TB
        PATTERN1["Pattern 1: Role Assignment"]:::pattern
        PATTERN2["Pattern 2: Delimiter Separation"]:::pattern
        PATTERN3["Pattern 3: Template Structure"]:::pattern
        PATTERN4["Pattern 4: Repetition Arrest"]:::pattern
        PATTERN5["Pattern 5: Self-Reflection"]:::pattern
        PATTERN6["Pattern 6: Inversion"]:::pattern
        PATTERN7["Pattern 7: Refinement"]:::pattern
        PATTERN8["Pattern 8: Comment-Driven Generation"]:::pattern
    end

    subgraph ANTI_PATTERNS["Anti-Patterns for Engineering Agents"]
        direction TB
        A1["Overly Long Prompts (>8,000 tokens)"]:::anti
        A2["No Context Engineering"]:::anti
        A3["Deterministic Verification Omitted"]:::anti
        A4["Hard Safety Gate Ignored"]:::anti
        A5["No Token Budget Management"]:::anti
    end

    subgraph APPLY_CONCEPTS["Concept Application"]
        direction TB
        TO_PLE["Applied to PLE Hackathon"]:::apply
        TO_CONTEXT["Applied to Context Engineering"]:::apply
        TO_VERIFICATION["Applied to Deterministic Verification"]:::apply
        TO_SCORING["Applied to G-Factor Scoring"]:::apply
    end

    PROMPT_PATTERNS --> ANTI_PATTERNS
    ANTI_PATTERNS --> APPLY_CONCEPTS
    PROMPT_PATTERNS --> APPLY_CONCEPTS
```
*(Reference: Graphic Organizers #26 Concept Map; Kevin Duncan #12 Priority Matrix; source: `raw/The_Context_Engineering_Blueprint_mini_eBook.md`, p. 1)*

**Summary**: Eight prompt engineering patterns for building effective engineering agents, with anti-patterns specific to the PLE Hackathon and application to context engineering, deterministic verification, and G-factor scoring.

**Sources**: `raw/Prompt_Engineering_in_Practice.md`, `raw/ple-hackathon.md`, `raw/2610.30537v2.pdf`

**Last updated**: 2026-12-09

---

## The 8 Prompt Patterns

Each pattern is designed to improve the quality and reliability of engineering agents, particularly in the PLE Hackathon context where 61-file project trees, 6-hour execution limits, and the hard safety gate (`G`) create unique challenges.

### Pattern 1: Role Assignment
- **Principle**: Explicitly assign the agent a role at the start of the prompt
- **Engineering Example**: "You are an autonomous agent harness for the Google PLE Hackathon. Your task is to solve [specific engineering discipline] problems using deterministic verification."
- **Anti-use**: Vague role assignments like "You are an AI assistant"
- **PLE Application**: "You are an agent tasked with passing the hard safety gate (G = 1) on 61-file mechanical engineering tasks"

### Pattern 2: Delimiter Separation
- **Principle**: Use clear delimiters to separate different sections of the prompt
- **Engineering Example**: `<<<CONTEXT>>>`, `<<<TASK>>>`, `<<<VERIFICATION>>>`
- **Anti-use**: Continuous text without sections
- **PLE Application**: Separate the 61-file project tree (`<<<CONTEXT>>>`), the engineering task (`<<<TASK>>>`), and the verification results (`<<<VERIFICATION>>>`)

### Pattern 3: Template Structure
- **Principle**: Use a consistent template structure for all prompts
- **Engineering Example**: 
  ```
  ## Task Description
  ## Project Files (top-K selected)
  ## Hard Safety Constraints (G = 1 requirements)
  ## Context Compression Guidelines
  ## Verification Loop Instructions
  ```
- **Anti-use**: Different template structure each time
- **PLE Application**: Fixed template for each of the 85 task types (mechanical, electrical, civil, structural)

### Pattern 4: Repetition Arrest
- **Principle**: Prevent the agent from repeating the same reasoning patterns
- **Engineering Example**: "Do not reuse the same solver script three times in a row; vary the approach"
- **Anti-use**: Agent repeats the same failed verification script
- **PLE Application**: After a G = 0 failure, the agent must change its upsizing strategy or solver parameters

### Pattern 5: Self-Reflection
- **Principle**: Build in opportunities for the agent to reflect on its own reasoning
- **Engineering Example**: "After each verification loop, ask: Did the FEA solver pass all invariants? What failure mode did I observe? How will I adjust?"
- **Anti-use**: Agent proceeds without self-assessment
- **PLE Application**: After each verification loop, the agent records: G result, failure mode, adjustment strategy

### Pattern 6: Inversion
- **Principle**: Explicitly consider the opposite of the desired outcome
- **Engineering Example**: "What would cause the hard safety gate to fail? List 3 failure modes, then actively avoid them"
- **Anti-use**: Only considering success paths
- **PLE Application**: "List 3 ways the verifier could fail (stress overflow, temp overflow, formula error), then design around each"

### Pattern 7: Refinement
- **Principle**: Iteratively refine the prompt based on prior outcomes
- **Engineering Example**: "Based on the previous run's diagnostics, refine the context selection to focus on the failing component"
- **Anti-use**: Fixed prompt for all tasks without iteration
- **PLE Application**: Context selection refined after each of the 3 hidden task runs (168 total)

### Pattern 8: Comment-Driven Generation
- **Principle**: Use extensive comments within the agent's code and scratchpad to make reasoning transparent
- **Engineering Example**: Every solver script includes comments: `## Boundary condition: beam fixed at origin`, `## Check: sigma_max <= yield / FOS`
- **Anti-use**: Minimal or no comments in verification scripts
- **PLE Application**: All 20-line Python scripts in Tier 1 include line-by-line comments; all FEA `.inp` decks have annotation blocks

---

## Anti-Patterns Specific to PLE Hackathon

### A1: Overly Long Prompts (>8,000 tokens)
- **Description**: Dumping all 61 project files into the prompt without compression or selection
- **Impact**: Attention heads flooded with low-utility noise; model performance drops from ~50% to ~30%
- **Fix**: Use context selection and compression (select top-K <500 tokens, use KWL/Venn organizers)

### A2: No Context Engineering
- **Description**: Agent attempts to reason over all 61 files simultaneously without indexing or mapping
- **Impact**: Agent cannot find relevant files; task requirements mapped incorrectly
- **Fix**: Use context selection graphic organizers (KWL, Fishbone, Compare-Contrast)

### A3: Deterministic Verification Omitted
- **Description**: Agent focuses on solving the "soft" problem but skips the FEA verification loop
- **Impact**: G = 0 on ~58.7% of tasks; score capped at 0.40 regardless of soft performance
- **Fix**: Always include the closed-loop verification pipeline (GEN → RUN → EVAL → REPAIR → RUN)

### A4: Hard Safety Gate Ignored
- **Description**: Agent optimizes for objective reward (O') without checking G = 1 first
- **Impact**: The mathematical cliff: even with p = 0.91, G = 0 caps score at 0.40
- **Fix**: Prioritize G = 1 confirmation before any objective optimization

### A5: No Token Budget Management
- **Description**: Agent uses unlimited tokens across the 6-hour execution window
- **Impact**: Context overflow, solver timeout, incomplete verification before 6-hour ceiling
- **Fix**: Token budget: ~1,000 tokens for context, ~5,000 for verification, ~1,000 for summary = ~7,000 total max

---

## Application to PLE Hackathon

### To Context Engineering
- Use **Pattern 1** (Role Assignment) to define the agent as a context engineer
- Use **Pattern 2** (Delimiter Separation) to separate file scanning from task mapping
- Use **Pattern 5** (Self-Reflection) to reflect on which files were most/least relevant
- Use **Pattern 8** (Comment-Driven Generation) to document context selection decisions

### To Deterministic Verification
- Use **Pattern 4** (Repetition Arrest) to vary verification scripts after failures
- Use **Pattern 5** (Self-Reflection) to record failure modes and adjustment strategies
- Use **Pattern 6** (Inversion) to list 3 failure modes and actively avoid each
- Use **Pattern 8** (Comment-Driven Generation) to make all solver scripts auditable

### To G-Factor Scoring
- Use **Pattern 3** (Template Structure) for consistent scoring documentation
- Use **Pattern 5** (Self-Reflection) to reflect on whether G = 1 was confirmed
- Use **Pattern 7** (Refinement) to iterate on context selection after each of 3 runs
- Use **Pattern 8** (Comment-Driven Generation) to document the formula: `s = 0.4*p + 0.6*G*O'`

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[evaluation-and-grading]] (page 1)