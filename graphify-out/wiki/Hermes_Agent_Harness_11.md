# Hermes Agent Harness

> 14 nodes

## Key Concepts

- **egress.py** (35 connections) — `ple-main/kit/egress.py`
- **main()** (5 connections) — `ple-main/kit/egress.py`
- **argparse** (5 connections)
- **ipaddress** (5 connections)
- **hello_name()** (4 connections) — `ple-main/kit/egress.py`
- **logged_name()** (4 connections) — `ple-main/kit/egress.py`
- **sni_problem()** (4 connections) — `ple-main/kit/egress.py`
- **is_public()** (3 connections) — `ple-main/kit/egress.py`
- **Parses CLI arguments and runs the egress proxy event loop. Args: argv: Optional…** (1 connections) — `ple-main/kit/egress.py`
- **Returns whether `address` is a globally routable, non-multicast IP. Args:…** (1 connections) — `ple-main/kit/egress.py`
- **Egress proxy and port forwarder for a serve container. Runs in its own…** (1 connections) — `ple-main/kit/egress.py`
- **Reads the one server name (SNI) a TLS ClientHello carries. Args: message: The…** (1 connections) — `ple-main/kit/egress.py`
- **Checks that a TLS handshake message is a ClientHello naming `host`. A shared…** (1 connections) — `ple-main/kit/egress.py`
- **Returns the server name a tunnel's ClientHello carries, for the log. Args:…** (1 connections) — `ple-main/kit/egress.py`

## Relationships

- [Sample Submissions Local](Sample_Submissions_Local_11.md) (6 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus_9.md) (6 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_12.md) (5 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (4 shared connections)
- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_12.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_42.md) (2 shared connections)
- [Sample Submissions Opus](Sample_Submissions_Opus.md) (2 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_44.md) (2 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_9.md) (2 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_2.md) (1 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (1 shared connections)
- [Plan-Verify Agent Architecture](Plan-Verify_Agent_Architecture_4.md) (1 shared connections)

## Source Files

- `ple-main/kit/egress.py`

## Audit Trail

- EXTRACTED: 54 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*