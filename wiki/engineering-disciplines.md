# Engineering Disciplines in PLE

```mermaid
flowchart TD
classDef structural fill:#ffe0b2,stroke:#ff6f00,stroke-width:2px;
classDef electrical fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef civil fill:#e3f2fd,stroke:#1976d2,stroke-width:2px;
classDef mechanical fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    subgraph DISCIPLINES["PLE 85 Engineering Tasks"]
        direction TB
        D1["Structural Engineering (10 tasks)<br/>Steel/concrete frames, seismic/wind loads, connections"]:::structural
        D2["Civil Engineering (18 tasks)<br/>Site grading, stormwater runoff, excavation shoring"]:::civil
        D3["Electrical Engineering (27 tasks)<br/>Switchboards, feeder sizing, voltage drop, single-lines"]:::electrical
        D4["Mechanical Engineering (30 tasks)<br/>Chilled water loops, HVAC heat loads, ductwork"]:::mechanical
    end
```
*(Reference: Graphic Organizers #4 Venn / Domain Partition; source: `raw/2610.30537v2.pdf`, p. 3)*


**Summary**: Detailed breakdown of the four engineering domains tested in Physical-Engineering's Last Exam.

**Sources**: `raw/2610.30537v2.pdf`, `raw/Introducing Physical-Engineering’s Last Exam for agents _ Google Cloud Blog.pdf`

**Last updated**: 2026-12-09

---

## Discipline Breakdown

```mermaid
pie title Task Distribution Across 85 Tasks
    "Mechanical Engineering" : 30 #f3e5f5
    "Electrical Engineering" : 27 #e8f5e9
    "Civil Engineering" : 18 #e3f2fd
    "Structural Engineering" : 10 #ffe0b2
```
*(Reference: Pie Chart Task Distribution; source: `raw/2610.30537v2.pdf`, p. 4)*

### 1. Mechanical Engineering (30 Tasks)
- Focuses on HVAC sizing, fluid flow dynamics, thermal balance, fire protection sprinkler layout, and clash-free spatial routing in 3D BIM models (source: Blog.pdf, p. 3).
- Tools involved: IFCOpenShell, EnergyPlus, thermal simulation scripts, and spreadsheet calculation workbooks.

### 2. Electrical Engineering (27 Tasks)
- Sizing distribution panels, high-voltage switchgear, transformer sizing, feeder cable routing, voltage drop mitigation ($\le 3\%$), and utility-scale solar interconnection plans (source: 2610.30537v2.pdf, p. 4).
- Critical standards: National Electrical Code (NEC), IEEE guidelines.

### 3. Civil Engineering (18 Tasks)
- Site grading, cut-and-fill earthwork balance, stormwater runoff retention systems, trenching, utility routing, and excavation shoring (source: Blog.pdf, p. 3).
- Data inputs: Geotechnical borehole logs, topographic contour maps, municipal zoning bylaws.

### 4. Structural Engineering (10 Tasks)
- Gravity load tracing, dead/live load calculations, lateral seismic and wind shear resistance, beam and column sizing (AISC / ACI codes), connection detailing, and foundation pad sizing (source: 2610.30537v2.pdf, p. 5).

## Related pages

- [[source-ple-research-paper]]
- [[evaluation-and-grading]]
- [[mvp-harness-architecture]]
