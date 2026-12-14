# Minimal Tool-Loop Harness

> 11 nodes

## Key Concepts

- **KitDockerEnvironment** (5 connections) — `ple-main/kit/harbor_docker.py`
- **harbor_docker.py** (4 connections) — `ple-main/kit/harbor_docker.py`
- **._docker_compose_paths()** (3 connections) — `ple-main/kit/harbor_docker.py`
- **._compose_infra_env_vars()** (2 connections) — `ple-main/kit/harbor_docker.py`
- **DockerEnvironment** (1 connections)
- **Path** (1 connections)
- **Harbor Docker environment configured for PLEBench evaluation trials. Harbor…** (1 connections) — `ple-main/kit/harbor_docker.py`
- **Harbor Docker environment that overrides the egress sidecar timeout.** (1 connections) — `ple-main/kit/harbor_docker.py`
- **Returns Docker Compose file paths, adding the egress gost override.** (1 connections) — `ple-main/kit/harbor_docker.py`
- **Returns compose environment variables including the gost config path.** (1 connections) — `ple-main/kit/harbor_docker.py`
- **harbor_environments_docker_docker** (1 connections)

## Relationships

- [Artifact Export & Packaging](Artifact_Export_&_Packaging_5.md) (1 shared connections)

## Source Files

- `ple-main/kit/harbor_docker.py`

## Audit Trail

- EXTRACTED: 11 (100%)
- INFERRED: 0 (0%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*