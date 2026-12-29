Versión en español para la comunidad hispanohablante (autor: Wisrovi / u/wisrovirodriguez):

Mantener wrappers separados para Redis síncrono y `asyncio`, serialización JSON manual, decoradores `@cache` sin métricas y configuración duplicada de Sentinel o Cluster en microservicios Python añade mucha fricción innecesaria.

Construí `wredis` (`v1.1.1`, licencia MIT, Python `>=3.9`, solo 2 dependencias core: `redis>=5.0.0` y `loguru>=0.7.0`) para unificar todo bajo una misma API.

**Tres detalles arquitectónicos clave:**
1. **13 managers síncronos + 12 managers `asyncio` nativos:** `wredis.async_api` usa `redis.asyncio` directamente (sin wrappers sobre hilos), en paridad con `wredis.sync` para hashes, sets, sorted sets, streams, pub/sub, geo, bitmaps, HyperLogLog y transacciones, además de `.set()` / `.get()` en `RedisKeyValueManager` / `AsyncRedisKeyValueManager` y helpers de nivel superior (`publish`, `subscribe`, `enqueue`, `xadd`).
2. **Caché observable (`@cache` / `@async_cache` + `CacheMetrics`):** Registra `hits`, `misses`, `errors` y `hit_rate` junto con excepciones explícitas (`CacheError`).
3. **Alta disponibilidad y auditoría forense:** Incluye `SentinelRedisManager`, `ClusterRedisManager` y `record_forensic_entry()` registrando eventos estructurados en `_forensic_audit_log`.

```python
from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))
```

**Limitaciones honestas:**
- Requiere un servidor Redis, Sentinel o Cluster accesible (se incluye `examples/environment/docker-compose.yml` para pruebas locales).
- Ejecutar `pytest` localmente requiere `fakeredis` (`pip install "wredis[dev]"`), y `pyproject.toml` exige `fail_under = 95` con `mypy` y `ruff`.

¿Qué patrón repetitivo de Redis en Python terminas reescribiendo más a menudo?

Repo (MIT): https://github.com/wisrovi/wredis
