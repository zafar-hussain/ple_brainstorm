# Sample Submissions Opus

> 11 nodes

## Key Concepts

- **Proxy** (6 connections) — `ple-main/kit/egress.py`
- **.handle_proxy()** (6 connections) — `ple-main/kit/egress.py`
- **.handle_forward()** (5 connections) — `ple-main/kit/egress.py`
- **StreamWriter** (5 connections)
- **_refuse()** (4 connections) — `ple-main/kit/egress.py`
- **.__init__()** (3 connections) — `ple-main/kit/egress.py`
- **Writes a plain-text HTTP error response to `writer`. Args: writer: Client…** (1 connections) — `ple-main/kit/egress.py`
- **HTTP egress proxy and inbound WebSocket port forwarder.** (1 connections) — `ple-main/kit/egress.py`
- **Initializes the proxy with an egress policy and optional port forwarder. Args:…** (1 connections) — `ple-main/kit/egress.py`
- **Handles a single outbound proxy connection from the serve container. Args:…** (1 connections) — `ple-main/kit/egress.py`
- **Forwards an inbound evaluator connection to the serve WebSocket. Args: reader:…** (1 connections) — `ple-main/kit/egress.py`

## Relationships

- [Sample Submissions Local](Sample_Submissions_Local_11.md) (3 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_11.md) (2 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_12.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_12.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_9.md) (1 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_4.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_42.md) (1 shared connections)

## Source Files

- `ple-main/kit/egress.py`

## Audit Trail

- EXTRACTED: 23 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*