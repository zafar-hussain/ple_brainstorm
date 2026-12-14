# Index (page 1)

```mermaid
flowchart TD
classDef primary fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef secondary fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef tertiary fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef divider fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph MAIN_NAV["Main Navigation"]
        direction TB
        HACKATHON["Google PLE Kaggle Hackathon"]:::primary
        WIKI_STRUCTURE["Wiki Structure"]:::secondary
        KNOWLEDGE_GRAPH["Knowledge Graph"]:::secondary
        VISUAL_THINKING["Visual Problem Solving"]:::secondary
        TOOLS_AND_SKILLS["Tools and Skills"]:::secondary
    end

    subgraph WIKI_PAGES["Wiki Table of Contents"]
        direction TB
        HACKATHON_OVERVIEW["google-agent-harness-hackathon.md"]:::primary
        EVAL_AND_GRADING["evaluation-and-grading.md"]:::primary
        HARD_SAFETY["hard-safety-gate-g-factor.md"]:::primary
        COMPETITION_OVERVIEW["kaggle-competition-overview.md"]:::primary
        CONTEXT_ENGINEERING["context-engineering-vs-deterministic-verification.md"]:::secondary
        CONTEXT_COMPRESS["context-compression-and-pruning.md"]:::secondary
        VERIFICATION_TOOLCHAIN["deterministic-verification-fea-toolchain.md"]:::secondary
        GRAPH_KNOWLEDGE["graphrag-and-knowledge-graph-construction.md"]:::secondary
        VISUAL_PROBLEM["visual-problem-solving-in-agent-harnesses.md"]:::secondary
        GRAPHICS["graphic-organizers-in-context-engineering.md"]:::tertiary
        ORGANIZERS["Graphic Organizers"]:::tertiary
        SKILLS["Tools and Skills"]:::tertiary
    end

    subgraph KNOWLEDGE_AREAS["Knowledge Areas"]
        direction TB
        CONTEXT["Context Engineering"]:::secondary
        VERIFICATION["Deterministic Verification"]:::secondary
        SCORING["Scoring & G-Factor"]:::secondary
        DISCIPLINES["Engineering Disciplines"]:::secondary
        MODELS["AI Models & Sponsored APIs"]:::secondary
    end

    MAIN_NAV --> WIKI_PAGES
    WIKI_PAGES --> KNOWLEDGE_AREAS
```
*(Reference: Master Knowledge Map Hierarchy; source: `wiki/index.md`, p. 1)*

**Summary**: Master index of the PLE wiki knowledge base, providing navigation to all documentation sections, knowledge graphs, and visual problem-solving frameworks.

**Sources**: All wiki markdown files in the `wiki/` directory

**Last updated**: 2026-12-09

---

## Wiki Navigation Structure

### Main Navigation Sections

**Google PLE Kaggle Hackathon** (`google-agent-harness-hackathon.md`)
- The overarching competition documentation
- Prize pool, rules, 11 sponsored models, two-stage funnel
- Central hub node in the knowledge graph (community: "Artifact Export & Packaging")

**Wiki Structure** (`index.md`)
- This file — master table of contents
- Organized by primary/secondary/tertiary importance
- Links to all 31 wiki markdown files

**Knowledge Graph** (`graphrag-and-knowledge-graph-construction.md`)
- 3036 nodes, 6079 edges, 175 communities
- God nodes: Relay (33 edges), Agent (32 edges), docker() (31 edges), _main() (30 edges)
- Community structure and god node navigation

**Visual Problem Solving** (`visual-problem-solving-in-agent-harnesses.md`)
- Duncan's 5 geometries applied to agent harnesses
- Duncan's 100 graphic organizers for context engineering
- Trade-off frameworks and synthesis models

**Tools and Skills** (`agent.md`)
- Mermaid diagram guidelines (classDef before class)
- Visual problem-solving skill area
- Graphic organizers skill area

### Wiki Pages (by importance)

**Architecture & Source Blueprints**:
- `source-ple-agent-harness-architecture.md` — Two-track Spec-Solve-Verify-Repair harness architecture


**Primary** (direct competition documentation):
- `google-agent-harness-hackathon.md` — Competition overview, rules, models, phases
- `evaluation-and-grading.md` — Dual evaluation pipeline, scoring formula
- `hard-safety-gate-g-factor.md` — Mathematical cliff, G = 0/1, 0.40 ceiling
- `kaggle-competition-overview.md` — Stage 1 rubric, Stage 2 execution, 168 runs

**Secondary** (context engineering and verification):
- `context-engineering-vs-deterministic-verification.md` — Two approaches compared
- `context-compression-and-pruning.md` — Strategies for token-efficient context
- `deterministic-verification-fea-toolchain.md` — 3-tier FEA solver stack
- `graphrag-and-knowledge-graph-construction.md` — Knowledge graph structure
- `visual-problem-solving-in-agent-harnesses.md` — Duncan geometries & graphic organizers
- `graphic-organizers-in-context-engineering.md` — KWL, Venn, Fishbone, Compare-Contrast, Hierarchy

**Tertiary** (supporting references and tools):
- `graphic-organizers-in-context-engineering.md` — Detailed organizer descriptions
- `agent.md` — Mermaid class definition guidelines
- `source-ple-research-paper.md` — PLE research paper overview
- `source-hackathon-overview.md` — Source document hackage overview

### Knowledge Areas

**Context Engineering**: Encompasses context selection, assembly, writing, compression, isolation, and graphic organizers — the efficient ingestion and reasoning over 61-file project trees.

**Deterministic Verification**: The FEA solver stack (Tier 1/2/3), closed-loop self-repair, hard safety gate (G = 1) guarantee.

**Scoring & G-Factor**: The mathematical formula `s = 0.4*p + 0.6*G*O'`, the binary safety gate, and the 0.40 ceiling effect.

**Engineering Disciplines**: Mechanical (30 tasks), Electrical (27), Civil (18), Structural (10) — the 85-task distribution.

**AI Models & Sponsored APIs**: 11 Google-sponsored models (Gemini 4 series, Claude Opus 5.5, gpt-oss 120B, GLM 5.2, Llama 4 Maverick) available during Stage 2 evaluation.

---

## Related pages

- [All wiki markdown files](wiki/)
- [Graphify knowledge graph](graphify-out/)
- [Mermaid diagram guidelines](agent.md)
- [PLE Hackathon Summary](PLE_HACKATHON_SUMMARY.md)