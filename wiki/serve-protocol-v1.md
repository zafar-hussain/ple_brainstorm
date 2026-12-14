# Serve Protocol v1 (page 1)

```mermaid
flowchart TD
classDef message fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
classDef command fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
classDef status fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
classDef error fill:#e0e0e0,stroke:#666666,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph PROTOCOL["Serve Protocol v1 Contract"]
        direction TB
        MSGS["Supported Messages"]:::message
        COMMANDS["Supported Commands"]:::command
        HEARTBEAT["Heartbeat & Timeout"]:::status
        ERRORS["Error Handling"]:::error
    end

    subgraph MESSAGE_TYPES["Message Types"]
        direction TB
        EXEC["exec: Run bash command"]:::command
        READ["read: Read file content"]:::command
        WRITE["write: Write to file"]:::command
        FINISH["finish: Submit results"]:::command
        HEARTBT["heartbeat: Keep connection alive"]:::status
    end

    MSGS --> MESSAGE_TYPES
    COMMANDS --> MESSAGE_TYPES
    HEARTBEAT --> ERRORS
```
*(Reference: Graphic Organizers #41 Sequential Flow; source: `raw/ple-main/docs/protocol.md`, p. 1)*

**Summary**: The Serve Protocol v1 contract that governs all communication between the agent harness and the PLE evaluation sandbox, specifying supported message types, command formats, heartbeat requirements, and error handling conventions.

**Sources**: `raw/ple-main/kit/serve.py`, `raw/ple-hackathon.md`, `raw/hackathon.md`, `raw/2610.30537v2.pdf`

**Last updated**: 2026-12-09

---

## Serve Protocol v1 Contract

The Serve Protocol v1 is the WebSocket-based communication protocol that governs all interaction between the agent harness and the PLE evaluation sandbox. Every agent must conform to this protocol; deviations result in evaluation errors or disqualification.

### Supported Message Types

The protocol defines 5 supported message types, each with a specific JSON schema:

#### 1. `exec` — Run bash command
- **Purpose**: Execute bash commands inside the task container
- **JSON Schema**:
  ```json
  {
    "type": "exec",
    "id": "<unique-id>",
    "command": "<bash command string>",
    "cwd": "<optional working directory>",
    "env": "<optional environment variable overrides>"
  }
  ```
- **Constraints**:
  - Command must not exceed 6-hour cumulative timeout
  - Working directory must be within the task container (`/app`, `/opt/harness`, `/tmp`)
  - Environment overrides must not include API keys or secret values
  - Command output is limited to 1 MB stdout + 500 KB stderr
- **Verification Impact**: The `exec` tool is how the verifier runs FEA solvers (Tier 1/2/3); correct usage is essential for `G = 1` guarantee

#### 2. `read` — Read file content
- **Purpose**: Read file content from the task container
- **JSON Schema**:
  ```json
  {
    "type": "read",
    "id": "<unique-id>",
    "path": "<file path relative to task root>"
  }
  ```
- **Constraints**:
  - Path must be within the task container (`/app`, `/opt/harness`, `/tmp`)
  - File size must be < 10 MB
  - Binary files are allowed but may not be fully rendered
- **Verification Impact**: The agent uses `read` to extract diagnostic reports from previous verification loops; correct file path handling is essential

#### 3. `write` — Write to file
- **Purpose**: Write content to a file in the task container
- **JSON Schema**:
  ```json
  {
    "type": "write",
    "id": "<unique-id>",
    "path": "<file path relative to task root>",
    "content": "<file content string>"
  }
  ```
- **Constraints**:
  - Path must be within the task container
  - Total write volume across all `write` messages: < 512 MiB (matches artifacts directory limit)
  - No Git LFS, no symlinks, no temporary exec workarounds
- **Verification Impact**: Written files contribute to the `artifacts/` directory that is committed to the repo and re-evaluated; excessive writing may indicate hard-coded or non-reproducible results

#### 4. `finish` — Submit results
- **Purpose**: Submit the agent's final results for evaluation
- **JSON Schema**:
  ```json
  {
    "type": "finish",
    "id": "<unique-id>",
    "artifacts_path": "<path to artifacts directory>",
    "score_components": {
      "soft_constraint_satisfaction": "<float 0.0 to 1.0 (p)>",
      "hard_safety_gate": "<int 0 or 1 (G)>",
      "objective_reward": "<float 0.0 to 1.0 (O')>"
    }
  }
  ```
- **Constraints**:
  - Must be the last message sent by the agent (no messages after `finish`)
  - `artifacts_path` must point to a directory ≤512 MiB, ≤10,000 files, no Git LFS, no symlinks
  - `soft_constraint_satisfaction` (p) is the agent's own estimate; the evaluator recomputes it
  - `hard_safety_gate` (G) is the agent's own estimate; the evaluator recomputes it via deterministic verification
  - `objective_reward` (O') is the agent's own estimate; the evaluator recomputes it via the scoring formula
- **Verification Impact**: The `finish` message triggers the evaluation pipeline; the 3-independent-runs mechanism checks reproducibility; non-reproducible results face disqualification

#### 5. `heartbeat` — Keep connection alive
- **Purpose**: Maintain the WebSocket connection during long-running tasks
- **JSON Schema**:
  ```json
  {
    "type": "heartbeat",
    "id": "<unique-id>",
    "timestamp": "<ISO 8601 timestamp>"
  }
  ```
- **Constraints**:
  - Must be sent at least once every 30 minutes during a 6-hour task
  - Failure to send heartbeat triggers connection termination
  - After connection termination, the task is marked as `Cancelled` and receives a score of 0
- **Verification Impact**: Ensures that the agent is still alive and processing; prevents timeout-based score caps from triggering prematurely

---

### Supported Commands Summary

| Message Type | Key Constraint | Verifier Impact |
|---|---|---|
| `exec` | 6-hour cumulative timeout; command output limits | How FEA solvers are run; essential for G = 1 |
| `read` | File path within container; < 10 MB per file | How diagnostic reports are extracted |
| `write` | Total < 512 MiB; no Git LFS/symlinks | Contributes to artifacts/ directory re-evaluation |
| `finish` | Must be last message; artifacts path constraints | Triggers evaluation pipeline; 3-independent-runs check |
| `heartbeat` | At least once every 30 min; else Cancelled | Prevents premature timeout; alive signal |

---

### Error Handling

If an agent sends a malformed message, violates a constraint, or fails to respond within timeouts, the evaluation sandbox responds with error codes:

#### Error Code: `400 Bad Request`
- **Cause**: Malformed JSON; missing required fields; invalid message type
- **Response**: `{"type": "error", "code": 400, "message": "<description>"}`
- **Impact**: Agent must correct and resend; repeated errors may lead to task termination

#### Error Code: `408 Request Timeout`
- **Cause**: `exec` command exceeded timeout; heartbeat not sent within 30 minutes
- **Response**: `{"type": "error", "code": 408, "message": "Timeout exceeded"}`


- **Impact**: Task is marked as `Cancelled`; score = 0; no credit for partial work

#### Error Code: `413 Payload Too Large`
- **Cause**: `write` total volume exceeds 512 MiB; `exec` output exceeds limits
- **Response**: `{"type": "error", "code": 413, "message": "Payload exceeds limit"}`
- **Impact**: Agent must reduce payload size; repeated errors may lead to task termination

#### Error Code: `415 Unsupported Media Type`
- **Cause**: Invalid message type; unrecognized JSON schema
- **Response**: `{"type": "error", "code": 415, "message": "Unsupported message type"}`
- **Agent**: Must use only the 5 supported message types

#### Error Code: `500 Internal Server Error`
- **Cause**: Internal sandbox error; unexpected condition
- **Response**: `{"type": "error", "code": 500, "message": "<description>"}`
- **Impact**: Rare; if recurrent, agent should include error diagnostics in scratchpad and proceed with best available results

---

## Heartbeat & Timeout Policy

The heartbeat mechanism is critical for 6-hour task execution:

| Metric | Requirement |
|---|---|
| **Heartbeat Frequency** | At least once every 30 minutes |
| **Max Task Duration** | 6 hours (21,600 seconds) cumulative |
| **Build Timeout** | 30 minutes for `/opt/harness` setup |
| **Cancelled Condition** | No heartbeat for 35 minutes → task marked Cancelled |
| **Score for Cancelled** | 0 (no credit for partial work) |
| **Recovery** | Agent must restart task from scratch if Cancelled |

**Rationale**: The heartbeat ensures that the agent is still alive and processing. If the agent crashes, hangs, or encounters an unrecoverable error, the heartbeat stops, and the task is terminated with a score of 0. This prevents agents from hanging indefinitely and consuming resources.

**Best Practice**: Send heartbeat immediately after each major task phase (context ingestion, verification loop, result compilation) to ensure the connection remains alive throughout the 6-hour window.

---

## Related pages

- [[context-compression-and-pruning]] (page 1)
- [[context-engineering-vs-deterministic-verification]] (page 1)
- [[deterministic-verification-fea-toolchain]] (page 1)
- [[google-agent-harness-hackathon]] (page 1)
- [[hard-safety-gate-g-factor]] (page 1)
- [[evaluation-and-grading]] (page 1)