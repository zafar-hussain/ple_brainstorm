# The Google Physical-Engineering Last Exam (PLE) Hackathon — Explained in Plain English

*Using visual problem-solving frameworks and graphic organizers for clear intuition*


## 🎯 The Big Picture in One Diagram

```mermaid
flowchart TD
    subgraph HACKATHON["Google PLE Hackathon"]
        direction TB
        PRIZE["💰 $400,000 Prize Pool"] 
        MODELS["🤖 11 Google-Sponsored AI Models"]
        CONTAINERS["📦 Isolated Docker Containers"]
        TASKS["🎯 85 Engineering Tasks"]
        EVAL["📊 Dual Scoring: Soft Pass + Hard Safety Gate"]
    end

    PRIZE -->|Drives participation| MODELS
    MODELS -->|Power the agents| CONTAINERS
    CONTAINERS -->|Solve| TASKS
    TASKS -->|Graded by| EVAL
    EVAL -->|Determines| WINNERS["🏆 Top 3 Winners\n$250k / $100k / $50k"]
```

**What this means:** Imagine a competition where Google gives teams $400,000 total to build autonomous "brains" that can solve 85 real-world engineering problems. Each problem has about 60 files (CAD drawings, spreadsheets, code). The teams' creations are locked in isolated test boxes with no internet, and run on one of 11 specialized AI models provided by Google. At the end, the models are graded on two things: how well they solved the soft problems (partial credit), AND whether they violated any hard physical safety rules (all-or-nothing). The combination of these two scores decides the winners.


## 📐 The Scoring "Safety Gate" — Why One Mistake Drops Your Score to 0%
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

**Layman's explanation:**

- **Soft constraints (p):** Like "did the agent mostly do what it was supposed to?" Models typically score ~91% here. Think of this as a "mostly good" grade.
- **Hard safety gate (G):** Like "did the agent do anything dangerous?" This is **all-or-nothing**. If the agent even *one time* violates a hard physical constraint (e.g., a beam bends too far, a cable overheats), G = 0 immediately.
- **The mathematical cliff:** Because G multiplies the whole second half, if G = 0, your maximum possible final score is **0.40** (40 points) — regardless of how well you did on the soft stuff.

**Analogy:** You're driving a car. The "soft score" is like staying between the lines and following traffic most of the time. The "hard safety gate" is like: *did you ever run a red light or crash?* If the answer is "yes," your trip grade gets capped at a C-, no matter how well you drove otherwise.


## 🏁 The Two-Stage Competition Funnel (Flow Layout)

```mermaid
flowchart TD
    subgraph STAGE1["Stage 1: Qualification Gate"]
        W["Kaggle Writeup (2,000 words)\n3 mandatory figures"]
        R["GitHub Repo (code + artifacts)"]
        A["Artifacts Directory (29 dev tasks)"]
        W & R & A -->|Top 100 selected| F100["Top 100 Finalists"]
    end

    subgraph STAGE2["Stage 2: Hidden Evaluation"]
        F100 -->|Advance to| BUILD["Build Container\ninstall script, /opt/harness"]
        BUILD --> SMOKE["Smoke Test (120s)"]
        SMOKE --> HIDDEN["56 Hidden Tasks × 3 Runs\n(168 total container runs)"]
        HIDDEN --> PARETO["Performance-Cost Pareto Frontier\nMinimum mean score ≥ 0.138"]
        PARETO --> WINNERS["Top 3 Winners\n$250k / $100k / $50k"]
    end
```

**Layman's explanation:**

**Stage 1 (The "Qualifying Round"):**
- Teams submit a written report (max 2,000 words) with 3 specific figures/diagrams
- They also push code to GitHub that runs on 29 public "practice" tasks
- Top 100 teams advance (like making a sports playoff)

**Stage 2 (The "Finals"):**
- The 100 qualifying teams get access to 56 **secret** tasks (never seen before)
- Each secret task runs 3 times in isolated containers (168 total runs)
- Teams' AI agents solve as many as they can within 6 hours each
- Scores are plotted on a graph: **performance vs. compute cost**
- Only teams above a **minimum score line (0.138 mean)** get prizes
- Top 3 by score win $250k, $100k, $50k


## 📚 The 4 Engineering Disciplines (Task Types)

```mermaid
pie title "85 Tasks Across 4 Engineering Disciplines"
    "Structural (10 tasks)" : 12%
    "Civil (18 tasks)" : 21%
    "Electrical (27 tasks)" : 32%
    "Mechanical (30 tasks)" : 35%
```

**Layman's explanation:**

The 85 engineering problems break down into 4 types, like different kinds of homework:

1. **Mechanical (30 tasks) — hardest category** 🏗️
   - Think: designing machines, pressure vessels, moving parts
   - Examples: piping systems, load-bearing structures, thermal systems

2. **Electrical (27 tasks)** ⚡
   - Think: circuits, power distribution, control systems
   - Examples: motor control, power electronics, signal processing

3. **Civil (18 tasks)** 🏢
   - Think: buildings, bridges, infrastructure
   - Examples: foundation design, structural framing, traffic systems

4. **Structural (10 tasks)** 🏗️
   - Think: the "skeleton" of things
   - Examples: beam design, column connections, load paths

**Each task comes with ~60 files** of project data: CAD drawings, spreadsheets with calculations, PDF specs, code repositories. The AI has to read all of them and produce engineering deliverables (reports, calculations, drawings).


## 🤖 The 11 AI Models (Think of them as "Specialized Engines")

```mermaid
graph BT
    style Google fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style Claude fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
    style Open fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px

    Google -->|Gemini 4 Neon| A1[google-cloud/gemini-4-neon]
    Google -->|Gemini 4 Carbon| A2[google-cloud/gemini-4-carbon]
    Google -->|Gemini 4 Hydrogen| A3[google-cloud/gemini-4-hydrogen]
    Google -->|Gemini 4 Argon| A4[google-cloud/gemini-4-argon]
    Google -->|Gemini 3.8 Flash| A5[google-cloud/gemini-3.8-flash]
    Google -->|Gemini 3.1 Pro| A6[google-cloud/gemini-3.1-pro-preview]
    Google -->|Gemma 4 26B| A7[google-cloud/gemma-4-26b]
    Claude -->|Claude Opus 5.5| A8[google-cloud/claude-opus-5-5]
    Open -->|gpt-oss 120B| A9[google-cloud/gpt-oss-120b]
    Open -->|GLM 5.2| A10[google-cloud/glm-5.2]
    Open -->|Llama 4 Maverick| A11[google-cloud/llama-4-maverick]
```

**Layman's explanation:**

Google provides 11 different AI "engines" for teams to use. It's like being given 11 different calculators — some are better at algebra, some at geometry, some at statistics. Teams choose whichever engine best fits their approach:

- **Gemini 4 series (Neon, Carbon, Hydrogen, Argon):** Google's newest, most capable models
- **Gemini 3.8 Flash & 3.1 Pro:** Older but still powerful Google models
- **Gemma 4 26B:** An open-weight model Google made public
- **Claude Opus 5.5:** Anthropic's most advanced model (included via Google partnership)
- **gpt-oss 120B, GLM 5.2, Llama 4 Maverick:** Open-weight models from other companies

**Crucial rule:** During the final evaluation, teams **cannot** use their own AI models or internet access. They must use one of these 11 provided models, connected through a proxy. It's like being told: "You can only use these specific lab instruments — no bringing your own gear."


## 🏗️ The Real Challenge: Two Kinds of Thinking

```mermaid
flowchart TB
    subgraph ContextEngineering["Context Engineering\n~(80% of the work)"]
        direction TB
        ICE["Ingest 61-file project trees\nRead CAD, PDFs, codes, spreadsheets"]
        INDEX["Index & organize without\ndistracting the AI model"]
        MAP["Map task requirements\nto project files"]
    end

    subgraph VerificationEngineering["Deterministic Verification\n~(20% of the work)"]
        direction TB
        SOLVE["Run local open-source\nFEA/solver tools inside sandbox"]
        CHECK["Check: stress < yield?\nclamp temp < limit?\nformulas correct?"]
        ENSURE["Ensure G = 1 (hard safety\npasses) BEFORE submitting"]
    end

    AI["AI Agent\n(chooses tools, writes code)"] -->|Uses| ContextEngineering
    AI -->|Relies on| VerificationEngineering
    ContextEngineering -->|Provides| AI
    VerificationEngineering -->|Provides| AI
```

**Layman's explanation:**

Winning this competition requires **two completely different skill sets** working together:

**Part A: Context Engineering (~80% of effort)**
- The AI has to "read" and understand about 60 files per task
- These files include: CAD drawings (visual designs), PDF specifications, Excel spreadsheets with calculations, code repositories
- The AI must index these, find what's relevant, and plan its approach — *without* getting distracted by irrelevant information
- **Analogy:** Like being given a 60-chapter technical manual and having 6 hours to find the 3 pages relevant to your design problem, then summarize them concisely

**Part B: Deterministic Verification (~20% of effort)**
- The AI must also run **local calculation tools** inside the sandbox
- These tools check hard physical constraints:
  - "Is this beam's stress below the yield limit?"
  - "Is this cable's temperature below the melting point?"
  - "Do these circuit formulas produce physically valid results?"
- If **any** of these checks fail, the hard safety gate G = 0, and the score caps at 40%
- **Analogy:** Like having a safety inspector who reviews every single step. If the inspector finds *one* violation, the whole project gets a failing grade, no matter how elegant the design is

**The winning formula:** Teams must be excellent at BOTH. The AI needs strong context engineering to solve the problems, AND deterministic verification to guarantee no safety violations occur.


## ✅ Key Takeaways (The "Layman's Summary")

1. **It's a $400k competition** to build autonomous AI engineering agents
2. **Two-stage process:** Writeup + dev-set proof → secret tasks in isolated containers
3. **Two kinds of scoring:**
   - **Soft constraints** (~91% baseline): "Did you mostly solve the problem?"
   - **Hard safety gate** (all-or-nothing): "Did you violate any physical law?"
   - **Formula:** `Final Score = 0.4 × soft + 0.6 × hard × objective` — **fail any hard constraint, max score = 40%**
4. **85 engineering tasks** across 4 disciplines (mechanical, electrical, civil, structural), each with ~60 files
5. **11 AI models** provided by Google; no internet, no bringing your own AI
6. **Two complementary skill sets needed:**
   - Context engineering: ingesting and making sense of 60-file project trees
   - Deterministic verification: guaranteeing no hard safety violations
7. **Timeline:** Launch Nov 2026, submissions due Jan 2027, winners announced late Jan 2027

**The bottom line:** This competition is hard because it mirrors real engineering work: you need both the *ability to understand a complex project* AND the *ability to guarantee nothing goes wrong physically*. Most AI systems are good at one or the other, but rarely both — which is why even the best frontier models only score ~50%.

---
*Visual frameworks from: graphic-organizers (McKnight) & visual-problem-solving (Duncan)*
*Diagrams rendered in Mermaid.js per workspace development protocol*