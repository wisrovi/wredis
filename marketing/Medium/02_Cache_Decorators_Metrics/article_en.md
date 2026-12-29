# Observable Redis Caching in Python with @cache, @async_cache, and CacheMetrics

## How per-decorator hit/miss telemetry and explicit CacheError handling eliminate blind caching in sync and asyncio Python services

Adding a `@cache` decorator in Python is trivial—until production slows down and you have no idea whether a hot endpoint has a 95% hit rate or a 5% hit rate.

Server-wide Redis `INFO stats` tells you total keyspace hits across an entire cluster, not which Python function is thrashing keys, failing serialization, or silently missing due to a misconfigured key prefix.

This article walks through how **wredis** (`v1.1.1`, MIT, Python `>=3.9`, 2 core dependencies: `redis>=5.0.0`, `loguru>=0.7.0`) solves blind caching across synchronous and native `asyncio` services.

---

## 1. Architectural Decisions in `wredis.decorators`

1. **Unified sync & native `asyncio` decorators (`wredis/decorators.py#L98-L170`):** `@cache` (for synchronous functions using `redis.StrictRedis`) and `@async_cache` (for coroutines using `redis.asyncio.Redis`) share the exact same interface: `ttl`, `prefix`, `key_builder`, `redis_client`, and `metrics`.
2. **Per-function `CacheMetrics` (`wredis/decorators.py#L18-L45`):** Passing a `CacheMetrics()` instance tracks `hits`, `misses`, `errors`, and computed `hit_rate` in real time.
3. **Explicit `CacheError` boundaries:** Instead of silently swallowing serialization or connection issues, cache failures surface structured `CacheError` exceptions while incrementing `metrics.errors`.

---

## 2. Implementation & Runnable Example

```bash
pip install wredis
```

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

---

## 3. Honest Infrastructure & Test Boundaries

- **Live Redis required:** Running `@cache` and `@async_cache` against real keys requires a reachable Redis server (`examples/environment/docker-compose.yml` is included for local dev).
- **In-process telemetry:** `CacheMetrics` aggregates `hits`, `misses`, `errors`, and `hit_rate` per `CacheMetrics` instance inside the Python worker process.
- **Test dependencies & quality gate:** Running `pytest` locally requires `fakeredis` (`pip install "wredis[dev]"`), while `pyproject.toml` enforces `fail_under = 95` coverage alongside `mypy` and `ruff`.

---

## 4. Conclusions

Pairing `@cache` and `@async_cache` with per-function `CacheMetrics` gives Python teams immediate visibility into cache efficiency without duplicating custom Redis wrappers across sync and `asyncio` services.

Do you measure Redis cache hit rates per decorator in your Python services, or only at the Redis server level?

**Resources:**
- Source code (13 sync + 12 native asyncio managers, MIT): https://github.com/wisrovi/wredis
