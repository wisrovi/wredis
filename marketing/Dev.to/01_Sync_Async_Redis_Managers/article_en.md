---
title: "Stop writing raw redis-py boilerplate in Python: unified Sync & Async Redis managers with @cache metrics"
published: false
tags:
  - python
  - redis
  - asyncio
  - opensource
---

Maintaining separate sync and `asyncio` Redis wrappers, manual JSON codecs, blind `@cache` helpers, and duplicated Sentinel/Cluster setup across Python microservices slows teams down.

## The Solution (`wredis` v1.1.1, MIT)

`wredis` (Python `>=3.9`, 2 core dependencies: `redis>=5.0.0` and `loguru>=0.7.0`) unifies 13 synchronous managers (`wredis.sync`), 12 native `asyncio` managers (`wredis.async_api`), `@cache` / `@async_cache` with `CacheMetrics`, Sentinel/Cluster HA (`wredis.ha`), and forensic auditing (`_forensic_audit_log`).

### Install

```bash
pip install wredis
```

### Runnable Example

```python
from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))
```

## 4 Architectural Differentiators

1. **Real `asyncio` parity across 12 structures:** `wredis.async_api` uses native `asyncio` (no thread wrappers) matching `wredis.sync`, with `.set()` / `.get()` on `RedisKeyValueManager` / `AsyncRedisKeyValueManager` and top-level helpers (`publish`, `subscribe`, `enqueue`, `xadd`).
2. **Observable caching (`@cache` + `CacheMetrics`):** Tracks `hits`, `misses`, `errors`, and `hit_rate` alongside explicit exceptions (`CacheError`).
3. **High availability & forensic audit trail:** Ships `SentinelRedisManager`, `ClusterRedisManager`, and `record_forensic_entry()` writing structured events to `_forensic_audit_log`.
4. **Honest infrastructure & test boundaries:** Requires a reachable Redis / Sentinel / Cluster server (`examples/environment/docker-compose.yml` included), and running `pytest` locally requires `fakeredis` (`pip install "wredis[dev]"`). `pyproject.toml` enforces `fail_under = 95` with `mypy` and `ruff`.

What Redis boilerplate would you delete first in your Python services?

**Repository (MIT):** https://github.com/wisrovi/wredis
