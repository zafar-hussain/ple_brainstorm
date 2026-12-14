---
name: llm-wiki
description: >-
  Maintains and interacts with a personal LLM-Wiki knowledge base based on Andrej Karpathy's LLM Wiki pattern.
  Use when the user wants to initialize a wiki, ingest raw source documents, query knowledge from the wiki,
  lint or audit wiki consistency and link integrity, or update wiki pages, index.md, and log.md.
---

# LLM-Wiki Skill for Antigravity

This skill enables Antigravity to maintain, grow, query, and audit a personal knowledge base based on **Andrej Karpathy's LLM Wiki pattern**.

In this pattern:
- **The Human** curates source documents, directs inquiry, and guides analysis.
- **Antigravity** maintains the wiki structure, extracts concepts, synthesizes pages, interlinks cross-references, keeps indexes up to date, answers questions grounded in wiki pages, and audits consistency.

---

## Folder Structure

The workspace follows this required layout:

```text
raw/          -- Source documents (immutable -- NEVER modify or delete files here)
wiki/         -- Markdown pages created and maintained by the agent
wiki/assets/  -- High-resolution visual extractions of diagrams and figures
wiki/index.md -- Table of contents for the entire wiki with descriptions
wiki/log.md   -- Append-only record of all operations and edits
```

If these folders or files do not yet exist when starting a wiki in a workspace, initialize them:
1. Create `raw/` and `wiki/` directories.
2. Initialize `wiki/index.md` with an `# Index` header and an empty catalog table/list.
3. Initialize `wiki/log.md` with an `# Operation Log` header.

---

## Workflows

### 1. Ingest Workflow

When the user adds a new source file to `raw/` and requests ingestion:

1. **Read the Full Source Document**: Thoroughly examine the source file in `raw/`.
2. **Discuss Key Takeaways First**: Summarize and discuss the core insights with the user *before* creating or editing pages. Solicit feedback or clarification on focus areas.
3. **Create Source Summary Page**: In `wiki/`, create a dedicated summary page named after the source (e.g. `wiki/<source-name>.md`).
4. **Create or Update Concept Pages**: Extract major ideas, entities, methods, and terminology. Create new concept pages or update existing ones. *Note: Ingesting a single rich source commonly touches 10–15 wiki pages.*
5. **Add Wiki-Links**: Connect concepts using standard `[[page-name]]` syntax throughout the text.
6. **Update `wiki/index.md`**: Add all new pages to the table of contents along with concise one-line descriptions.
7. **Append to `wiki/log.md`**: Record the timestamp (YYYY-MM-DD), source name, pages created/modified, and summary of changes.

---

### 2. Page Format Standard

Every page in `wiki/` must strictly follow this structure:

```markdown
# Page Title

**Summary**: One to two sentences describing this page.

**Sources**: List of raw source files this page draws from (e.g. `raw/paper.pdf`, `raw/notes.txt`).

**Last updated**: YYYY-MM-DD

---

Main content goes here. Use clear headings and short paragraphs.

Link to related concepts using [[wiki-links]] (e.g. [[neural-networks]], [[attention-mechanism]]) plus page or section references where appropriate.

## Related pages

- [[related-concept-1]]
- [[related-concept-2]]
```

---

### 3. Citation and Evidence Rules

- **Source attribution**: Every factual assertion or data point must cite its source file, formatted as `(source: filename.ext)` or `(source: filename.pdf, p. X)` directly after the claim.
- **Handling contradictions**: If multiple sources disagree, document the divergence explicitly (e.g., *"Source A states X while Source B reports Y"*).
- **Unverified claims**: Mark any speculative or unsourced assertion clearly as needing verification: `[Needs verification]`.

---

### 4. Question Answering Workflow

When the user asks a question about topics in the wiki:

1. **Consult `wiki/index.md` first**: Search the table of contents to locate relevant wiki pages.
2. **Read the relevant pages**: Retrieve the contents of matching pages in `wiki/`.
3. **Synthesize the answer**: Provide a clear, grounded response citing specific `[[wiki-pages]]` and sources.
4. **Identify gaps**: If the answer is not present in the wiki or source documents, state this transparently.
5. **Compound knowledge**: If the answered query produces novel synthesis or valuable insights, offer to file it into `wiki/` as a new or updated concept page.

---

### 5. Lint & Audit Protocol

When the user asks to lint, audit, or health-check the wiki:

1. **Cross-Check Contradictions**: Compare assertions across pages to surface conflicting facts or definitions.
2. **Identify Orphan Pages**: Find pages in `wiki/` that have no incoming `[[wiki-links]]` from any other page or from `wiki/index.md`.
3. **Find Missing Concept Pages**: Detect concepts frequently referenced in `[[wiki-links]]` or throughout text that do not yet have their own `.md` file in `wiki/`.
4. **Flag Stale Claims**: Highlight facts that may be superseded by newer ingested sources.
5. **Validate Formatting**: Ensure every page conforms to the Standard Page Format (Summary, Sources, Last updated, Related pages).
6. **Output Findings**: Present an organized, numbered list of issues alongside concrete suggested fixes.

---

### 6. Diagram Handling Protocol (3-Tier Approach)

To handle diagrams with maximum fidelity and utility, use a **3-tier approach**:

#### 1. High-Resolution Visual Extractions (`wiki/assets/`)
* **Source Extraction**: Each diagram illustration from the original source document should be extracted and saved as a high-resolution image in `wiki/assets/` (e.g., `wiki/assets/01-the-pyramid.jpg`, `wiki/assets/12-the-priority-matrix.jpg`).
* **In-Page Embedding**: Embedded directly in the markdown page (`![The Pyramid](assets/01-the-pyramid.jpg)`) so the reader can instantly see the exact original layout, annotations, and visual style.

#### 2. Native, Editable Mermaid Code Blocks
* **Live Vector Diagrams**: Beside the original image, implement diagrams in native **Mermaid.js** syntax (`flowchart`, `graph`, `quadrantChart`, `journey`, etc.).
* **Customizability**: Unlike static images, Mermaid diagrams render directly in any modern Markdown viewer and allow users to copy, modify labels, adjust values, and paste them into their own presentations, notes, or documentation.

##### Example: Diagram 1 (*The Pyramid*, p. 13) in Mermaid
```mermaid
graph TD
    classDef top fill:#f97316,stroke:#ea580c,stroke-width:2px,color:#fff;
    classDef mid fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff;
    classDef base fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff;

    A["Peak: The Pinnacle / Core Objective"]:::top
    B["Middle: Transition / Action Area"]:::mid
    C["Base: Foundational Platform / Evidence"]:::base

    A --> B
    B --> C
```

#### 3. Structural Mechanics & Practical Application
For every diagram, the page must document:
* **Anatomy & Variables**: The axes, tiers, flow directions, or quadrants.
* **Step-by-Step Instructions**: The author's specific "How to use it" instructions and exercises.
* **Citations & Cross-References**: Explicit page numbers `(source: filename.pdf, p. X)` and bidirectional `[[wiki-links]]` to complementary diagrams.

#### 4. Add a memory map at the start of each new document
* implement memory map in native **Mermaid.js** syntax (`flowchart`, `graph`, `quadrantChart`, `journey`, etc.).
* these memory maps shoould help build reader's visual intuition for the document

---

## Core Rules & Invariants

- **Immutability of `raw/`**: NEVER edit, rename, overwrite, or delete files inside `raw/`.
- **Atomic updates**: Whenever any page is created or edited, always update `wiki/index.md` and append to `wiki/log.md`.
- **Naming convention**: All page filenames in `wiki/` must be lowercase and hyphen-separated (e.g. `wiki/transformer-architecture.md`).
- **Clarity and tone**: Write in clear, concise, informative language.
- **Human collaboration**: When classification, taxonomy, or ambiguous concepts arise, ask the user for guidance rather than guessing.
- **cross references**: When you create a page, add the page number where the concept appears in the source document at the end of the page title, in the format `(page X)` and add the same page number to the "Related pages" section of the page where the concept appears.
- **Diagrams using 3-Tier Protocol & Mermaid**: Adhere strictly to the 3-Tier Approach for all diagrams (high-resolution asset extraction in `wiki/assets/`, live editable Mermaid code blocks, and structured mechanics with practical application steps). Only use Mermaid if the agent is able to properly display the diagram, otherwise do not use Mermaid.
