**Title:** [P] Per-function CacheMetrics and sync/async @cache decorators for Redis in Python (wredis v1.1.1, MIT)

Adding a `@cache` decorator in Python is easy—until latency spikes and cluster-wide Redis `INFO stats` cannot tell you which Python function has a 95% hit rate or a 5% hit rate.

I built `wredis` (`v1.1.1`, MIT, Python `>=3.9`, 2 core dependencies: `redis>=5.0.0`, `loguru>=0.7.0`) so per-function cache telemetry and explicit error handling work identically in sync and `asyncio` services.

**Three architectural details (`wredis/decorators.py#L18-L45, L98-L170`):**
1. **Sync & native `asyncio` parity:** `@cache` and `@async_cache` share identical `ttl`, `prefix`, `key_builder`, `redis_client`, and `metrics` parameters.
2. **Real-time `CacheMetrics`:** Tracks `hits`, `misses`, `errors`, and `hit_rate` per `CacheMetrics` instance instead of relying solely on global `INFO stats`.
3. **Explicit `CacheError` handling:** Surfaces serialization and connection failures rather than silently swallowing errors.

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

Install with `pip install wredis`.

**Honest limitations:**
- Requires a reachable Redis server (`examples/environment/docker-compose.yml` included for local development).
- `CacheMetrics` tracks in-process telemetry per `CacheMetrics` instance.
- Running `pytest` locally requires `fakeredis` (`pip install "wredis[dev]"`), while `pyproject.toml` enforces `fail_under = 95` with `mypy` and `ruff`.

Do you track Redis cache hit rates per decorator in your Python services?

Repo (MIT, 13 sync + 12 async managers): https://github.com/wisrovi/wredis
