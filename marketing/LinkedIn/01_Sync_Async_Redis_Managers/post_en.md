Stop writing raw redis-py boilerplate in Python: unified Sync & Async Redis managers with built-in @cache metrics

Writing separate sync and asyncio Redis wrappers, manual JSON serializers, cache hit/miss counters, and Sentinel/Cluster plumbing in every microservice slows teams down.

WRedis (MIT, Python >=3.10; pyproject.toml 0.9.5 / README v1.0.0 LTS) wraps redis>=5.0.0 and loguru>=0.7.0 into 13 synchronous managers (wredis.sync), 12 native asyncio managers (wredis.async_api), and @cache / @async_cache decorators:

from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))

Three verified capabilities out of the box:
1. Real asyncio parity across 12 Redis data structures (Hash, Stream, Queue, Pub/Sub, Bitmap, Geo, HyperLogLog, SortedSet, Set, Pipeline, Transaction, KeyValue) with zero thread wrappers.
2. High availability via SentinelRedisManager and ClusterRedisManager (wredis.ha) plus forensic mutation auditing into _forensic_audit_log (wredis.forensic).
3. Documented 95%+ test coverage target (800+ unit tests, 38 integration tests, 19 stress tests in README.md).

Honest engineering boundaries: WRedis requires a reachable Redis server (Docker Compose included in examples/environment/), and running the local pytest suite requires installing dev extras (fakeredis).

Swipe through the 7-slide technical guide below for the Sync/Async architecture, Sentinel/Cluster HA, and verified code patterns.

What Redis boilerplate would you delete first in your Python services?

Try it in 10s: pip install wredis
GitHub (MIT): https://github.com/wisrovi/wredis

#Python #Redis #AsyncIO #OpenSource #WisroviSuite
