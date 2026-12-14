# Minimal Tool-Loop Harness

> 11 nodes

## Key Concepts

- **._artifact_keys()** (6 connections) — `ple-main/kit/check.py`
- **._key_scan()** (6 connections) — `ple-main/kit/check.py`
- **key_lines()** (6 connections) — `ple-main/kit/check.py`
- **_generated()** (4 connections) — `ple-main/kit/check.py`
- **key_rules()** (3 connections) — `ple-main/kit/check.py`
- **Match** (1 connections)
- **Scans regular files under the artifacts folder for suspected keys. Args: rv:…** (1 connections) — `ple-main/kit/check.py`
- **Scans staged files in `source` for suspected API or private keys. Caches per-…** (1 connections) — `ple-main/kit/check.py`
- **Returns the SHA-256 fingerprint of the active key-scan detection rules.…** (1 connections) — `ple-main/kit/check.py`
- **Returns True if a `KEY_RE` match looks like a generated secret or PEM key.…** (1 connections) — `ple-main/kit/check.py`
- **Returns 1-based line numbers in `path` containing suspected keys, or None.…** (1 connections) — `ple-main/kit/check.py`

## Relationships

- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner_3.md) (4 shared connections)
- [Hermes Agent Harness](Hermes_Agent_Harness_3.md) (3 shared connections)
- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (1 shared connections)
- [Dev Set Evaluation Runner](Dev_Set_Evaluation_Runner.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_24.md) (1 shared connections)
- [Submission Kit & Validation](Submission_Kit_&_Validation_20.md) (1 shared connections)

## Source Files

- `ple-main/kit/check.py`

## Audit Trail

- EXTRACTED: 21 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*