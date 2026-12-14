# Agent Mermaid Diagram Guidelines

## Define Classes Before Using Them

When creating Mermaid.js diagrams that use `classDef` and `class` declarations, **always define `classDef` blocks at the top of the diagram block, before any node definitions**. This ensures proper rendering and avoids lexical errors.

### Required Pattern

```mermaid
graph TD

classDef soft fill:#ffdddd,stroke:#ff0000,stroke-width:2px;
classDef hard fill:#ddddff,stroke:#0000ff,stroke-width:2px;
classDef obj fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray:5 5;

A["Soft Score (p)"]
B["Hard Safety Gate (G)"]
C["Objective Reward (O)"]

class A soft;
class B hard;
class C obj;

A -->|40%| S1["0.4 * p"]
B -->|60%| S2["0.6 * G * O"]
C --> S3["Final Score = 0.4p + 0.6GO"]
```

### Why This Matters

- Mermaid.js processes `classDef` declarations in order; nodes referenced by `class` must be defined after `classDef` blocks
- Defining classes after node definitions causes `Lexical error: Unrecognized text` because the class references point to nodes that Mermaid hasn't parsed yet
- This pattern ensures consistent rendering across all Mermaid diagram types (`flowchart`, `graph`, `pie`, etc.)

### Applied to PLE Hackathon Summary

All Mermaid diagrams in `/home/h/Downloads/hello-worlds/ple-hackathon-layman.md` follow this pattern, with `classDef` blocks placed immediately after the opening ```mermaid block and before any node definitions (e.g., the "Safety Gate" scoring diagram and the AI models tree diagram).