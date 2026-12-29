# Por qué unifiqué 13 managers síncronos y 12 asyncio nativos de Redis en un paquete Python

Al construir servicios Python con Redis, los equipos rara vez pierden tiempo por Redis en sí—lo pierden por el código pegamento.

Entre microservicios terminas manteniendo wrappers separados para sync y `asyncio`, repitiendo helpers de serialización JSON, escribiendo decoradores `@cache` ciegos sin visibilidad de aciertos y duplicando la configuración de Sentinel o Cluster.

Para eliminar esa fricción, construí `wredis` (`v1.1.1`, licencia MIT, Python `>=3.9`) con solo dos dependencias core (`redis>=5.0.0` y `loguru>=0.7.0`):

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

**Lo que aceleró el desarrollo diario:**
- **13 managers síncronos + 12 `asyncio` nativos:** `wredis.async_api` corre directamente sobre `redis.asyncio` (sin wrappers sobre hilos), en paridad con `wredis.sync` para hashes, sets, sorted sets, streams, pub/sub, geo, bitmaps, HyperLogLog y transacciones—además de `.set()` / `.get()` en `RedisKeyValueManager` / `AsyncRedisKeyValueManager` y helpers de nivel superior (`publish`, `subscribe`, `enqueue`, `xadd`).
- **Caché observable (`@cache` / `@async_cache` + `CacheMetrics`):** Registra `hits`, `misses`, `errors` y `hit_rate` junto con manejo explícito de `CacheError`.
- **Alta disponibilidad y auditoría forense:** Incluye `SentinelRedisManager`, `ClusterRedisManager` y `record_forensic_entry()` registrando eventos estructurados en `_forensic_audit_log`.

**El trade-off honesto:** Sigues necesitando un servidor Redis, Sentinel o Cluster accesible (`examples/environment/docker-compose.yml` incluido para desarrollo local), ejecutar `pytest` localmente requiere `fakeredis` (`pip install "wredis[dev]"`), y `pyproject.toml` exige `fail_under = 95` con `mypy` y `ruff`.

Para quienes operan Python sobre Redis: ¿qué fragmento de código pegamento terminas reescribiendo más a menudo?

https://github.com/wisrovi/wredis
