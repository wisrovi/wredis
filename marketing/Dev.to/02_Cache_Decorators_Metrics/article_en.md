---
title: "Stop flying blind with Redis @cache decorators: per-function CacheMetrics in Python with wredis"
published: false
tags:
  - python
  - redis
  - caching
  - opensource
---

Adding a `@cache` decorator in Python is easy—until production slows down and cluster-wide Redis `INFO stats` cannot tell you which Python function has a 95% hit rate or a 5% hit rate.

## The Solution (`wredis` v1.1.1, MIT)

With 2 core dependencies (`redis>=5.0.0`, `loguru>=0.7.0`) and Python `>=3.9`, `wredis.decorators` pairs sync `@cache` and native `@async_cache` with per-function `CacheMetrics` (`wredis/decorators.py#L18-L45, L98-L170`):

1. **Sync & native `asyncio` parity:** `@cache` and `@async_cache` share identical `ttl`, `prefix`, `key_builder`, `redis_client`, and `metrics` parameters.
2. **Real-time `CacheMetrics`:** Tracks `hits`, `misses`, `errors`, and `hit_rate` per `CacheMetrics` instance.
3. **Explicit `CacheError` handling:** Surfaces serialization and connection failures instead of silently swallowing them.

### Install

```bash
pip install wredis
```

### Runnable Example

```python
from wredis.decorators import CacheMetrics, cache

metrics = CacheMetrics()

@cache(ttl=60, metrics=metrics)
def get_profile(user_id: int):
    return {"id": user_id, "role": "engineer"}

print(get_profile(42))
print(get_profile(42))
print("Hits:", metrics.hits, "Misses:", metrics.misses, "Hit rate:", metrics.hit_rate)
```

### Honest Boundaries

- Requires a reachable Redis server (`examples/environment/docker-compose.yml` included for local dev).
- `CacheMetrics` tracks in-process telemetry per `CacheMetrics` instance.
- Running `pytest` locally requires `fakeredis` (`pip install "wredis[dev]"`), while `pyproject.toml` enforces `fail_under = 95` with `mypy` and `ruff`.

Do you track Redis cache hit rates per decorator in your Python services?

**Repository (MIT, 13 sync + 12 async managers):** https://github.com/wisrovi/wredis
