# Why I unified 13 sync and 12 native asyncio Redis managers into one Python package

When building Python services with Redis, teams rarely get slowed down by Redis itself—they get slowed down by glue code.

Across microservices, you end up maintaining separate sync and `asyncio` wrappers, repeating JSON serialization helpers, writing blind `@cache` decorators with zero hit-rate visibility, and duplicating Sentinel or Cluster setup.

To remove that friction, I built `wredis` (`v1.1.1`, MIT, Python `>=3.9`) with only two core dependencies (`redis>=5.0.0` and `loguru>=0.7.0`):

```bash
pip install wredis
```

```python
from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))
```

**What made daily development faster:**
- **13 sync + 12 native `asyncio` managers:** `wredis.async_api` runs directly on `redis.asyncio` (no thread wrappers), matching `wredis.sync` across hashes, sets, sorted sets, streams, pub/sub, geo, bitmaps, HyperLogLog, and transactions—plus `.set()` / `.get()` on `RedisKeyValueManager` / `AsyncRedisKeyValueManager` and top-level helpers (`publish`, `subscribe`, `enqueue`, `xadd`).
- **Observable caching (`@cache` / `@async_cache` + `CacheMetrics`):** Tracks `hits`, `misses`, `errors`, and `hit_rate` alongside explicit `CacheError` handling.
- **High availability & forensic audit trail:** Ships `SentinelRedisManager`, `ClusterRedisManager`, and `record_forensic_entry()` logging structured events to `_forensic_audit_log`.

**The honest trade-off:** You still need a reachable Redis, Sentinel, or Cluster server (`examples/environment/docker-compose.yml` is included for local dev), running `pytest` locally requires `fakeredis` (`pip install "wredis[dev]"`), and `pyproject.toml` enforces `fail_under = 95` with `mypy` and `ruff`.

For builders running Python on Redis: which piece of Redis glue code do you end up rewriting most often?

https://github.com/wisrovi/wredis
