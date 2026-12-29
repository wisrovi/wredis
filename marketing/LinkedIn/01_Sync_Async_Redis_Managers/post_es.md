Deja de escribir boilerplate de redis-py en Python: managers Sync y Async unificados con métricas en @cache

Escribir wrappers separados para código síncrono y asyncio en Redis, serializadores JSON manuales, contadores de caché y configuración de Sentinel/Cluster en cada microservicio frena a cualquier equipo.

WRedis (MIT, Python >=3.10; pyproject.toml 0.9.5 / README v1.0.0 LTS) envuelve redis>=5.0.0 y loguru>=0.7.0 en 13 managers síncronos (wredis.sync), 12 managers asyncio nativos (wredis.async_api) y decoradores @cache / @async_cache:

from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))

Tres capacidades verificadas desde el primer minuto:
1. Paridad real con asyncio en 12 estructuras de Redis (Hash, Stream, Queue, Pub/Sub, Bitmap, Geo, HyperLogLog, SortedSet, Set, Pipeline, Transaction, KeyValue) sin wrappers con hilos.
2. Alta disponibilidad mediante SentinelRedisManager y ClusterRedisManager (wredis.ha) más auditoría forense de mutaciones en _forensic_audit_log (wredis.forensic).
3. Objetivo documentado de cobertura >=95% (800+ unit tests, 38 integration tests y 19 stress tests en README.md).

Alcance técnico transparente: WRedis requiere una instancia Redis accesible (Docker Compose incluido en examples/environment/), y ejecutar la suite local de pytest requiere instalar los extras dev (fakeredis).

Desliza la guía técnica de 7 diapositivas adjunta para ver la arquitectura Sync/Async, Sentinel/Cluster HA y los patrones verificados.

¿Qué boilerplate de Redis eliminarías primero en tus servicios Python?

Pruébalo en 10s: pip install wredis
GitHub (MIT): https://github.com/wisrovi/wredis

#Python #Redis #AsyncIO #OpenSource #WisroviSuite
