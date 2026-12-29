# Stop Writing Raw `redis-py` Boilerplate in Python: Unified Sync & Async Redis Managers with Built-in `@cache` Metrics

## How `wredis` wraps `redis>=5.0.0` into 13 synchronous managers, 12 real `asyncio` managers, Sentinel/Cluster HA, and forensic Redis Streams with only 2 core dependencies

Every Python microservice talking to Redis eventually accumulates the same scaffolding: separate sync and `asyncio` connection wrappers, hand-rolled JSON serialization, ad-hoc `@cache` decorators with no hit/miss visibility, and duplicated Sentinel/Cluster setup.

---

## 1. The Technical Problem

Teams using raw `redis-py` across sync workers and FastAPI `asyncio` endpoints hit three recurring friction points:

1. **Split Sync & Async APIs:** Maintaining consistent patterns between synchronous background jobs and `asyncio` web handlers requires duplicating pool and retry logic.
2. **Blind Caching:** Custom cache wrappers rarely track `hits`, `misses`, `errors`, and `hit_rate` out of the box.
3. **Inconsistent HA & Auditing:** Sentinel failover, Redis Cluster routing, and mutation audit trails are often bolted on differently in every service.

---

## 2. Architectural Decisions

`wredis` (MIT, Python `>=3.10`, built with `hatchling`; `pyproject.toml` declares `0.9.5`, `README.md` labels `v1.0.0 LTS`) keeps only **2 core dependencies** (`redis>=5.0.0`, `loguru>=0.7.0`) and organizes Redis around four decisions:

- **13 Synchronous Managers (`wredis.sync`):** `BaseManager`, `RedisBitmapManager`, `RedisGeoManager`, `RedisHashManager`, `RedisHyperLogLogManager`, `RedisKeyValueManager`, `RedisPipelineManager`, `RedisPubSubManager`, `RedisQueueManager`, `RedisSetManager`, `RedisSortedSetManager`, `RedisStreamManager`, and `RedisTransactionManager`.
- **12 Native Async Managers (`wredis.async_api`):** Real `asyncio` parity with zero thread wrappers, plus `@async_cache`.
- **`@cache` + `CacheMetrics`:** Built-in hit/miss/error counters (`wredis/decorators.py`) and explicit exceptions (`CacheError`).
- **High Availability & Forensic Auditing:** `SentinelRedisManager` and `ClusterRedisManager` (`wredis.ha`), plus `record_forensic_entry()` writing structured audit entries to `_forensic_audit_log` (`wredis.forensic`).

---

## 3. Implementation & Real Code

Install the package:

```bash
pip install wredis
```

Here is a verified hash + `@cache` example using `RedisHashManager.create_hash` and `read_hash`:

```python
from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))
```

For simple key-value operations, `RedisKeyValueManager` and `AsyncRedisKeyValueManager` expose `.set()` and `.get()`, while top-level helpers (`publish()`, `subscribe()`, `enqueue()`, `xadd()`) live in `wredis/__init__.py`.

---

## 4. Trade-offs & Honest Boundaries

- **Redis infrastructure required:** `wredis` wraps `redis>=5.0.0` and requires a reachable Redis, Sentinel, or Cluster instance (Docker Compose is included in `examples/environment/docker-compose.yml`).
- **Local test suite dependency:** Running `pytest` locally requires `fakeredis` (`pip install "wredis[dev]"`), as `tests/conftest.py` imports `fakeredis` directly.

---

## 5. Verification & Observed Results

- **Documented test & coverage metrics (`README.md` & `pyproject.toml`):** **95%+ coverage target** (`fail_under = 95`), **800+ unit tests**, **38 integration tests** against real Redis, and **19 stress tests**, alongside `mypy` and `ruff` checks.
- **Example suites:** Reproducible `sync/`, `async/`, `basic/`, and `18_ghost_table_audit` examples in `examples/`.

---

## 6. Conclusions

If your Python services use Redis across both sync workers and `asyncio` APIs, unifying them behind `wredis.sync` and `wredis.async_api` eliminates boilerplate while adding `CacheMetrics`, Sentinel/Cluster HA, and forensic streams.

What Redis boilerplate would you delete first in your Python stack?

---

## Resources

- **GitHub Repository (MIT):** https://github.com/wisrovi/wredis
