# PLE Hackathon Summary

*Extracted from graphify knowledge graph (graphify-out/GRAPH_REPORT.md, graph.json) and wiki documentation (2026-12-09)*

## Google - Agent Harness on Physical-Engineering's Last Exam (Kaggle Hackathon)

### Core Identifiers (from graph.json)
- **Node ID**: `raw_google_agent_harness_on_physical_engineering_s_last_exam_kaggle_kaggle_hackathon`
- **Label**: `Google PLE Kaggle Hackathon`
- **Community**: Artifact Export & Packaging (community 8)
- **Description**: "Open competitive hackathon with $400,000 prize pool challenging entrants to develop autonomous agent harnesses for physical engineering tasks."
- **Source**: `raw/Google - Agent Harness on Physical-Engineering's Last Exam _ Kaggle.pdf`
- **File type**: document
- **Degree**: 2 (connected to PLE Kaggle Competition Structure and Artifact Export & Packaging)

### Graph Relationships (from GRAPH_REPORT.md)
- `--conceptually_related_to--> PLE Kaggle Competition Structure` [INFERRED]
- Part of **PLE Benchmark Methodology Triad** hyperedge (with expert_authored_tasks, co_authored_tasks) [EXTRACTED 0.95]
- Part of **PLE Evaluation Protocol Architecture** hyperedge [EXTRACTED 0.95]
- Part of **PLE Sample Submission Agent Architectures** hyperedge [EXTRACTED 0.95]
- Part of **PLE Benchmark Web Ecosystem** hyperedge [EXTRACTED 0.95]
- Conceptually related to `ple_bench_com_kaggle_prize_pool` and `ple_bench_com_leaderboard` [INFERRED]
- Conceptually related to sample submission readmes (plan_verify, agy_gemini, custom_openai, minimal) [INFERRED]

### Key Graph Metrics
- **3036 nodes**, **6079 edges**, **175 communities** in the full graph
- **God Nodes**: `Relay` (33 edges), `Agent` (32 edges), `docker()` (31 edges), `_main()` (30 edges), `Entry` (30 edges)
- The PLE hackathon nodes are in community 8 ("Artifact Export & Packaging") with 36 nodes and cohesion 0.06

### Knowledge Gaps (from GRAPH_REPORT.md)
- 21 isolated nodes related to PLE: `plebench`, `PLE Announcement Blog Post`, `PLE Contribution Guidelines`, `Contributor Covenant Code of Conduct`, `Multi-Format Engineering Deliverables` — possible documentation gaps or missing edges
- These have ≤1 connection to the main graph