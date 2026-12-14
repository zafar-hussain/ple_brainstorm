# Artifact Export & Packaging

> 6 nodes

## Key Concepts

- **Policy** (7 connections) — `ple-main/kit/egress.py`
- **.decide()** (4 connections) — `ple-main/kit/egress.py`
- **._resolve()** (3 connections) — `ple-main/kit/egress.py`
- **Determines which `host:port` targets are allowed and resolves their IPs.** (1 connections) — `ple-main/kit/egress.py`
- **Resolves `host` and `port` into a deduplicated list of IP addresses. Args:…** (1 connections) — `ple-main/kit/egress.py`
- **Decides whether a connection to `host:port` is permitted. Args: host:…** (1 connections) — `ple-main/kit/egress.py`

## Relationships

- [Sample Submissions Local](Sample_Submissions_Local_11.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_9.md) (1 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus.md) (1 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_11.md) (1 shared connections)

## Source Files

- `ple-main/kit/egress.py`

## Audit Trail

- EXTRACTED: 10 (91%)
- INFERRED: 1 (9%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*