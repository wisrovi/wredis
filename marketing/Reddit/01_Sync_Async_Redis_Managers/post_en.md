**Title:** [P] Unified Sync & native Asyncio Redis managers with @cache metrics and HA in Python (wredis v1.1.1, MIT)

Maintaining separate sync and `asyncio` Redis wrappers, manual JSON serialization, blind `@cache` decorators, and duplicated Sentinel/Cluster setup across Python services creates a lot of repetitive plumbing.

I built `wredis` (`v1.1.1`, MIT, Python `>=3.9`, 2 core dependencies: `redis>=5.0.0` and `loguru>=0.7.0`) so teams get one consistent API across sync and `asyncio`.

**Three architectural details:**
1. **13 sync + 12 native `asyncio` managers:** `wredis.async_api` runs directly on `redis.asyncio` (no thread wrappers), matching `wredis.sync` across hashes, sets, sorted sets, streams, pub/sub, geo, bitmaps, HyperLogLog, and transactions—plus `.set()` / `.get()` on `RedisKeyValueManager` / `AsyncRedisKeyValueManager` and top-level `publish`, `subscribe`, `enqueue`, `xadd`.
2. **Observable caching (`@cache` / `@async_cache` + `CacheMetrics`):** Tracks `hits`, `misses`, `errors`, and `hit_rate` alongside explicit `CacheError` handling.
3. **HA & forensic auditing:** Includes `SentinelRedisManager`, `ClusterRedisManager`, and `record_forensic_entry()` logging structured events to `_forensic_audit_log`.

```python
from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))
```

**Honest limitations:**
- Requires a reachable Redis, Sentinel, or Cluster server (`examples/environment/docker-compose.yml` is included for local testing).
- Running the local `pytest` suite requires `fakeredis` (`pip install "wredis[dev]"`), while `pyproject.toml` enforces `fail_under = 95` with `mypy` and `ruff`.

Which Redis boilerplate pattern in Python do you end up rewriting most often?

Repo (MIT): https://github.com/wisrovi/wredis
