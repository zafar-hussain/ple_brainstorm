# Usage Guide: Graphic Organizers Skill (`graphic-organizers`)

> **"Because graphic organizers present material through visual and spatial modalities, the use of graphic organizers helps students internalize what they are learning... Our minds naturally create structures to store newly acquired information and connect it to previous knowledge (Piaget, 1974; Vygotsky, 1962)."**  
> — *Katherine S. McKnight, Ph.D. (Chapter 1)*

```mermaid
flowchart TD
    Task["Complex Task / Learning Goal"] --> Select{"Select Organizer Type"}

    Select -->|Brainstorming & Prior Knowledge| O1["Ch 2: Idea Gen (#1 Power Thinking, #6 KWL, #21 Fishbone)"]
    Select -->|Vocabulary & Etymology| O2["Ch 3: Vocab Dev (#25 Vocab Slide, #26 Concept Map)"]
    Select -->|Note Taking & Study Skills| O3["Ch 4: Study Skills (#34 Cornell Notes, #36 T-Notes)"]
    Select -->|Reading & Metacognition| O4["Ch 5: Comprehension (#54 QAR, #57 SQ3R, #73 TPS)"]
    Select -->|Writing & Rhetoric| O5["Ch 6: Writing (#83 Story Map, #88 Persuasive, #100 RAFT)"]

    O1 & O2 & O3 & O4 & O5 --> Render["Render Mermaid.js Diagram & Present Framework"]
    Render --> Asset["Provide Direct Link to High-Res Printable Template (assets/)"]
    Asset --> Output["Accelerated Visual Intuition & Durable Mastery"]
```

This guide explains how educators, learners, and AI agents can leverage the **`graphic-organizers`** skill to replace dense, unstructured prose with visual frameworks that scaffold reading, writing, study skills, and problem solving.

---

## 1. Quick Overview

- **Global Skill Path**: [`~/.agents/skills/graphic-organizers/`](file:///home/h/.agents/skills/graphic-organizers/)
- **Claude Code Symlink**: [`~/.claude/skills/graphic-organizers/`](file:///home/h/.claude/skills/graphic-organizers/)
- **Workspace Usage Guide**: [`usage.md`](file:///home/h/Downloads/hello-worlds/usage.md)
- **High-Res Assets (100 Templates)**: [`assets/`](file:///home/h/.agents/skills/graphic-organizers/assets/)

---

## 2. Natural Language Trigger Prompts

You can invoke this skill whenever you need to teach, study, brainstorm, or organize thought visually:

- *"How should I introduce a complex historical topic to high school students using a graphic organizer?"*
- *"Help me design a vocabulary study routine that goes deeper than dictionary definitions."*
- *"Show me how to structure Cornell Notes for an engineering lecture on distributed consensus."*
- *"How do I scaffold persuasive writing for struggling writers who freeze when looking at a blank page?"*
- *"Explain the visual intuition behind Taffy Raphael's QAR framework."*
- *"What organizer should we use for root-cause analysis of a software production outage?"*

---

## 3. End-to-End Walkthrough Examples

This section provides concrete examples divided into **Visual Intuition** (illuminating how visual schemas encode knowledge) and **Visual Problem Solving** (breaking cognitive deadlocks and structuring complex work).

---

### Category A: Visual Intuition Examples (Making Complex Concepts Click)

#### Visual Intuition Example 1: Question-Answer-Relationship (QAR, Organizer #55)

* **User Prompt**: *"Students keep trying to search for answers in the textbook when the question asks them for their own opinion. How do I give them visual intuition for question types?"*
* **Visual Intuition Objective**: Clarify the distinction between text-bound questions and inference-based thinking.
* **Geometry**: 2x2 Matrix / Quadrant Chart.
* **Render Mermaid.js Diagram**:

```mermaid
flowchart TD
    subgraph InTheBook["IN THE BOOK (Explicit Textual Evidence)"]
        RT["1. Right There<br/>Answer is in a single sentence;<br/>words match directly."]
        TS["2. Think and Search<br/>Answer is across multiple sentences,<br/>paragraphs, or chapters."]
    end

    subgraph InMyHead["IN MY HEAD (Metacognitive Inference)"]
        AY["3. Author and You<br/>Combine author's clues with<br/>your own background knowledge."]
        OMO["4. On My Own<br/>Answer comes entirely from<br/>your own values and experience."]
    end

    Q["Any Test or Homework Question"] --> Decide{"Where is the source?"}
    Decide -->|Literal Fact| InTheBook
    Decide -->|Interpretation / Synthesis| InMyHead

    style RT fill:#d4edda,stroke:#28a745
    style TS fill:#c3e6cb,stroke:#155724
    style AY fill:#fff3cd,stroke:#ffc107
    style OMO fill:#f8d7da,stroke:#dc3545
```

* **Visual Intuition Breakdown**:
  * **The Visual Scaffold**: Questions are divided across two primary realms: **In the Book** vs. **In My Head**.
  * **The Cognitive Shift**: Readers instantly see that looking at the text for an "On My Own" question is a category error; conversely, guessing an answer to a "Right There" question without verifying text evidence causes failure.
* **Original Asset Template**: [QAR Template (assets/organizer-055-question-answer-relationship-qar.png)](file:///home/h/.agents/skills/graphic-organizers/assets/organizer-055-question-answer-relationship-qar.png)

---

#### Visual Intuition Example 2: Dual-Coded Lexical Mastery (Concept/Vocabulary Map, Organizer #26)

* **User Prompt**: *"Why do students forget vocabulary words two days after passing the weekly spelling test?"*
* **Visual Intuition Objective**: Illustrate why single-line definitions fail to build durable mental schemas.
* **Geometry**: Satellite / Radial Map.
* **Render Mermaid.js Diagram**:

```mermaid
flowchart TD
    Center["TARGET WORD<br/>'Photosynthesis'"]

    Q1["1. What is it?<br/>(Formal Definition & Part of Speech)"]
    Q2["2. What is it like?<br/>(Key Characteristics & Synonyms)"]
    Q3["3. Authentic Examples<br/>(Plant leaves converting sunlight)"]
    Q4["4. Non-Examples<br/>(Cellular respiration, eating an apple)"]

    Q1 --> Center
    Q2 --> Center
    Center --> Q3
    Center --> Q4

    style Center fill:#e1bee7,stroke:#8e24aa,stroke-width:3px
```

* **Visual Intuition Breakdown**:
  * **The Non-Example Lever**: Traditional education tests only quadrant 1 (definition). True conceptual boundaries require quadrant 4: understanding what something is *not*.
  * **Dual-Coding**: Pairing characteristics with concrete non-examples forces the brain to construct a multi-dimensional schema rather than a temporary memory trace.
* **Original Asset Template**: [Concept Map Template (assets/organizer-026-concept-or-vocabulary-map-i.png)](file:///home/h/.agents/skills/graphic-organizers/assets/organizer-026-concept-or-vocabulary-map-i.png)

---

### Category B: Visual Problem Solving Examples (Resolving Deadlocks & Structuring Output)

#### Visual Problem Solving Example 1: Root-Cause Outage Analysis (Fishbone / Ishikawa, Organizer #21)

* **User Prompt**: *"Our engineering team suffered a major database failover outage. Everyone is arguing about who is to blame. How do we visually investigate the systemic root causes?"*
* **Problem Solving Objective**: Structure multi-variable fault analysis into standard categories to prevent finger-pointing.
* **Geometry**: Relational Net / Fishbone.
* **Render Mermaid.js Diagram**:

```mermaid
flowchart LR
    P["CENTRAL PROBLEM<br/>35-Minute Database Outage"]

    subgraph People["People & Training"]
        R1["On-call engineer lacked failover runbook"]
    end

    subgraph Process["Process & Runbooks"]
        R2["No automated chaos test scheduled"]
    end

    subgraph Technology["Technology & Infra"]
        R3["Disk I/O latency spiked on replica"]
    end

    subgraph Environment["Environment & Config"]
        R4["Timeout set too low (200ms vs 2000ms)"]
    end

    R1 --> P
    R2 --> P
    R3 --> P
    R4 --> P

    style P fill:#ffcdd2,stroke:#d32f2f,stroke-width:3px
```

* **Visual Problem Solving Protocol**:
  1. Place the defect at the fish's head.
  2. Map contributing causes along distinct ribs (People, Process, Technology, Environment).
  3. Move from blame to remediation: identify which rib lacked defense-in-depth and implement systemic guardrails.
* **Original Asset Template**: [Fishbone Template (assets/organizer-021-fishbone.png)](file:///home/h/.agents/skills/graphic-organizers/assets/organizer-021-fishbone.png)

---

#### Visual Problem Solving Example 2: Structuring Persuasive Writing Under Cognitive Overload (Persuasive Writing III, Organizer #90)

* **User Prompt**: *"Our students freeze when asked to write an argumentative essay. How do we scaffold the thinking before they write a single sentence?"*
* **Problem Solving Objective**: Deconstruct rhetorical argument formulation into sequential cognitive blocks.
* **Geometry**: Flowchart / Funnel.
* **Render Mermaid.js Diagram**:

```mermaid
flowchart TD
    Claim["1. The Core Claim (Thesis)<br/>'Remote work increases software developer throughput'"]

    R1["Reason 1: Fewer physical interruptions"]
    R2["Reason 2: Asynchronous documentation culture"]
    R3["Reason 3: Elimination of commute fatigue"]

    E1["Evidence: Telemetry shows 22% more PRs merged"]
    E2["Evidence: Comprehensive RFCs replace hallway meetings"]
    E3["Evidence: Sleep logs show 1.2 hrs more rest"]

    Counter["Counter-Argument: 'Junior engineers feel isolated'"]
    Rebuttal["Rebuttal: Mandatory virtual pairing sessions solve isolation"]

    Conclusion["Restated Claim & Call to Action"]

    Claim --> R1 & R2 & R3
    R1 --> E1
    R2 --> E2
    R3 --> E3
    E1 & E2 & E3 --> Counter
    Counter --> Rebuttal
    Rebuttal --> Conclusion

    style Claim fill:#bbdefb,stroke:#1976d2
    style Conclusion fill:#c8e6c9,stroke:#388e3c
```

* **Visual Problem Solving Protocol**:
  1. Students fill out the visual organizer boxes *first*.
  2. Verify that every Reason has matched Evidence before opening a document editor.
  3. Pre-empt the counter-argument with a concrete rebuttal box.
* **Original Asset Template**: [Persuasive Writing Template (assets/organizer-090-persuasive-writing-iii.png)](file:///home/h/.agents/skills/graphic-organizers/assets/organizer-090-persuasive-writing-iii.png)

---

#### Visual Problem Solving Example 3: Unlocking Creative Rhetoric with RAFT (Organizer #100)

* **User Prompt**: *"Our students write boring, dry history reports. How do we force them into creative voice and critical synthesis?"*
* **Problem Solving Objective**: Force perspective-taking by manipulating the four levers of communication.
* **Geometry**: 4-Pillar Matrix.
* **Render Mermaid.js Diagram**:

```mermaid
flowchart LR
    R["ROLE<br/>Galileo Galilei"]
    A["AUDIENCE<br/>The Inquisitor General"]
    F["FORMAT<br/>Formal Plea & Star Log Excerpt"]
    T["TOPIC<br/>The Moons of Jupiter & Heliocentrism"]

    R --> SyntheticOutput["Compelling Historical Artifact<br/>(Rich Voice, Deep Context, High Engagement)"]
    A --> SyntheticOutput
    F --> SyntheticOutput
    T --> SyntheticOutput

    style SyntheticOutput fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
```

* **Visual Problem Solving Protocol**:
  1. Define **Role** (Who are you?), **Audience** (Who are you speaking to?), **Format** (What medium?), and **Topic** (What is the core issue?).
  2. Decouple academic recitation from rhetorical performance.
* **Original Asset Template**: [RAFT Template (assets/organizer-100-raft.png)](file:///home/h/.agents/skills/graphic-organizers/assets/organizer-100-raft.png)
