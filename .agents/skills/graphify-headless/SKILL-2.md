---
name: graphify-headless
description: Procedure for running Graphify in environments without external LLM API keys by leveraging local AST extraction, agent semantic synthesis, and Python API graph building.
---

# Graphify Headless & Non-API-Key Execution Guide

## Overview
When running `/graphify` in environments where `GEMINI_API_KEY` or `OPENAI_API_KEY` is not present, automated CLI semantic extraction will exit with an error. This skill provides the exact programmatic fallback sequence using Graphify's Python API to generate the full graph, Louvain communities, `GRAPH_REPORT.md`, and interactive `graph.html`.

## Step-by-Step Procedure

### 1. File Detection & AST Extraction
Run file detection and extract code files via AST:
```python
from pathlib import Path
import json
from graphify.detect import detect
from graphify.extract import extract, collect_files

root = Path('.')
detect_result = detect(root)
# Extract code AST
code_files = [Path(f) for f in detect_result['files'].get('code', [])]
ast_result = extract(code_files, cache_root=root, root=root) if code_files else {'nodes': [], 'edges': []}
```

### 2. Semantic Node Synthesis (Agent-Driven)
For documentation, HTML, and markdown files, construct the semantic nodes and edges dictionary conforming to the Graphify schema:
- Each node requires: `id`, `label`, `type`, `source_file`, and `description`.
- Each edge requires: `source`, `target`, `relation`, `source_file`, and `confidence`.

### 3. Unified Merge
Merge AST and semantic nodes/edges into `.graphify_extract.json`:
```python
merged = {
    'nodes': ast_result.get('nodes', []) + semantic_nodes,
    'edges': ast_result.get('edges', []) + semantic_edges,
    'hyperedges': [],
    'input_tokens': 0,
    'output_tokens': 0
}
```

### 4. Build, Cluster & Export
Use Graphify's core modules to construct the graph, cluster, and export outputs:
```python
from graphify.build import build_from_json
from graphify.cluster import cluster, score_all
from graphify.analyze import god_nodes, surprising_connections, suggest_questions
from graphify.report import generate
from graphify.export import to_json, to_html

G = build_from_json(merged, root='.', directed=False)
communities = cluster(G)
cohesion = score_all(G, communities)
labels = {cid: f'Community {cid}' for cid in communities}
gods = god_nodes(G)
surprises = surprising_connections(G, communities)
questions = suggest_questions(G, communities, labels)

# 1. Export graph.json
to_json(G, communities, 'graphify-out/graph.json', force=True)

# 2. Export GRAPH_REPORT.md
report = generate(
    G=G, communities=communities, cohesion_scores=cohesion,
    community_labels=labels, god_node_list=gods, surprise_list=surprises,
    detection_result=detect_result, token_cost={'input': 0, 'output': 0},
    root='.', suggested_questions=questions
)
Path('graphify-out/GRAPH_REPORT.md').write_text(report, encoding='utf-8')

# 3. Export interactive graph.html
to_html(G, communities, 'graphify-out/graph.html', community_labels=labels)
```
