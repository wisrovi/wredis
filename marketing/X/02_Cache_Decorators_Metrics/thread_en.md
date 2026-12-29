### Tweet 1/3
Redis INFO stats tells you cluster-wide cache hit rates, not which Python function has a 95% hit rate or a 5% hit rate when latency spikes.

### Tweet 2/3
wredis (v1.1.1, MIT, Python >=3.9, 2 core deps) pairs @cache and @async_cache with per-function CacheMetrics (hits, misses, errors, hit_rate) and explicit CacheError handling in wredis/decorators.py.

### Tweet 3/3
Requires a reachable Redis server (examples/environment/docker-compose.yml included); CacheMetrics is in-process, and pytest needs fakeredis (wredis[dev]). Do you track cache hit rates per function?

pip install wredis
https://github.com/wisrovi/wredis

#Python #Redis #OpenSource
