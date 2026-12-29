Observable Redis Caching in Python with @cache, @async_cache, and CacheMetrics

Adding a quick Redis cache decorator in Python is easy—until production slows down and you have no idea whether your hit rate is 95% or 5%.

In wredis (v1.1.1, MIT, Python >=3.9, 2 core dependencies), @cache and @async_cache pair directly with CacheMetrics so sync and asyncio services expose hits, misses, errors, and hit_rate out of the box.

Key verified capabilities:
- Sync & native asyncio parity: Use @cache for synchronous functions and @async_cache for coroutines with identical ttl, prefix, and key_builder options.
- Built-in CacheMetrics telemetry: Pass metrics = CacheMetrics() to track hits, misses, errors, and hit_rate in real time without bolting on separate counters.
- Explicit error boundaries: Cache operations surface structured CacheError exceptions instead of silently swallowing serialization or connection issues.

Install & run:
pip install wredis

from wredis.decorators import CacheMetrics, cache

metrics = CacheMetrics()

@cache(ttl=60, metrics=metrics)
def get_profile(user_id: int):
    return {"id": user_id, "role": "engineer"}

print(get_profile(42))
print(get_profile(42))
print("Hits:", metrics.hits, "Misses:", metrics.misses, "Hit rate:", metrics.hit_rate)

Honest boundaries: Requires a reachable Redis server (examples/environment/docker-compose.yml included for local testing), local pytest requires fakeredis via wredis[dev], and pyproject.toml enforces fail_under = 95 with mypy and ruff.

Do you track Redis cache hit rates per decorator in your Python services, or only at the Redis server level?

https://github.com/wisrovi/wredis

#Python #Redis #Caching #OpenSource #WisroviSuite
