# Custom OpenAI Agent Harness

> 5 nodes

## Key Concepts

- **StreamReader** (6 connections)
- **_read_head()** (5 connections) — `ple-main/kit/egress.py`
- **read_client_hello()** (4 connections) — `ple-main/kit/egress.py`
- **r"""Reads an HTTP request head up to `\r\n\r\n` within timeout/size limits.…** (1 connections) — `ple-main/kit/egress.py`
- **Reads a tunnel's first TLS records, up to one whole handshake message. Args:…** (1 connections) — `ple-main/kit/egress.py`

## Relationships

- [Sample Submissions Local](Sample_Submissions_Local_11.md) (2 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_11.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus.md) (2 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_42.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_12.md) (1 shared connections)

## Source Files

- `ple-main/kit/egress.py`

## Audit Trail

- EXTRACTED: 13 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*