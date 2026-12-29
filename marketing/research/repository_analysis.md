# Repository Analysis — WRedis

## Executive Summary
`wredis` (MIT, Python `>=3.10`, `pyproject.toml` `0.9.5`, `README.md` `v1.0.0 LTS`) wraps `redis>=5.0.0` and `loguru>=0.7.0` into 13 synchronous managers (`wredis.sync`), 12 native `asyncio` managers (`wredis.async_api`), `@cache` / `@async_cache` decorators with `CacheMetrics`, Sentinel & Cluster high availability (`wredis.ha`), and forensic Redis Stream auditing (`wredis.forensic`).

## Technical Stack & Boundaries
- **Build & Packaging:** `hatchling`, `requires-python = ">=3.10"`, 2 core deps (`redis>=5.0.0`, `loguru>=0.7.0`).
- **Quality Tooling:** `mypy`, `ruff`, `pytest>=8.0.0`, `pytest-asyncio>=0.24.0`, `fakeredis>=2.21.0`, coverage `fail_under = 95`.
- **Honest Boundaries:** Requires a reachable Redis / Sentinel / Cluster instance in production (Docker Compose provided in `examples/environment/docker-compose.yml`); running the local `tests/` suite requires `fakeredis` (`pip install wredis[dev]`).
